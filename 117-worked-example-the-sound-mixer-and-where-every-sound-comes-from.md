# 117. Worked example: the sound mixer: distance, pan, the budget, and where every sound comes from

**Question:** issue #22. The port played every cue flat at a fixed volume ([document 100](100-worked-example-the-sound-levels-and-the-music-balance) left "positional gain and pan", the mixer's budget and the voice limit as untraced), eight cues had no call site, and nothing but the player's own vehicle ever made a sound. What does the original's sound engine do with a voice, and who asks for each sound? Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## The answer in a paragraph

A sound is a **voice**: at most **15** exist at once (a 16th request is dropped). A voice has an optional **source object**. With none it is heard flat; with one, each of two **ears** (the listener's position minus and plus 10 units in x) hears it with a linear distance falloff (full within 40 units, silent at 424), and the difference between the ears is the pan. Each frame the voices are sorted by priority, a **budget of 0x7fff a side** is dealt out in that order, and the DirectSound buffer gets `min(level / 3 - 2200, 0)` hundredths of a dB and a pan that attenuates the *opposite* ear by `|pan| / 100` dB. Who is the source decides everything audible about a sound: the call sites ([Step 5](#step-5-who-asks-for-each-sound)) show that the player's own vehicle sounds are at distance 0 (flat), and everything else (impacts, explosions, mines, gates, enemy vehicles and their engines) is heard by distance and side.

## Step 1: the voice list has 15 entries

`FUN_004089a0` builds the lists at start-up (`DecompileMany.java 0x004089a0`):

```c
iVar2 = 0xf;                                   // 15 voices
piVar1 = (int *)&DAT_00457248;                 // each 0x58 bytes
do { ... FUN_00429570(&DAT_0048cac0, piVar1); iVar2--; piVar1 += 0x16; } while (iVar2 != 0);
DAT_0048cacc = 0x7fff;                         // the two level budgets
DAT_0048ca3c = 0x7fff;
```

and, for the mixer channels, a second loop of `0x14` = 20 entries (`DAT_0048ca40` counts them). `FUN_00408170`, the command that starts a sound, begins with:

```c
piVar2 = (int *)FUN_004294f0((uint *)&DAT_0048cac0);   // take a free voice
if (piVar2 == (int *)0x0) return (int *)0x0;           // none: the sound is lost
```

So there are 15 voices and 20 channels: the "loudest 20 get a channel" cut of document 100 can never bite (15 < 20), and what limits a crowd of sounds is the voice count and the level budget below.

## Step 2: a voice's gains: the listener, the two ears and the falloff

The per-tick stepper of an ordinary voice is `FUN_004082b0` (`FUN_00408170` stores it in the voice, `piVar2[0x12]`). Its two halves, left gain (`voice+0x38`) and right (`+0x3c`):

```c
if (voice->source == 0 && !(voice->flags & 0x80)) {        // no source: a flat sound
    left = right = (flags & 0x40) ? 0 : 0x10000;
    if (flags & 2) right = 0;                              // descriptor flag 2: left only
    if (flags & 4) left = 0;                               // flag 4: right only
    return;
}
// a source (or the last known position, flag 0x80)
w = *(int *)PTR_DAT_00442ec8;                              // the left side's weight (16.16)
if (w < 1) left = 0; else {
    d = FUN_0042cd30(source + 0x40, ear0) >> 16;           // whole units
    avail = 0x1a8 - d;
    g = (avail > 0x180) ? 0x10000 : (avail < 1) ? 0 : avail * 0x10000 / 0x180;
    if (w < 0x10000) g = FUN_00410b70(g, w);               // weight applies only below 1.0
    left = g;
}
// the right gain is the same with the second weight (PTR_DAT_00442ecc) and the second ear
```

`FUN_0042cd30(a, b)` (`DisasmForce.java 0x42cd30 0x42cd70`) is the 3D distance: each coordinate difference shifted down 16 (whole units), squared, summed, `FUN_00410df0` (a square root), shifted back up. The falloff is therefore **1.0 up to 40 units, a straight line down to 0 at 424**.

The **ears** are set by commands 6 and 7 (`FUN_00408770`, `FUN_004087b0`: they store a position pointer and an x offset; the jump table is at `0x442ed8`) and the **weights** by command 8 (`FUN_004087f0`). `FUN_00409420`, the one-player setup, sends (the `PUSH` operands read straight from the disassembly):

```
FUN_004232d0(7, 0, 0x48b724, 0);           // right ear: offset 0, the second view's position (unused in one player)
FUN_004232d0(6, -DAT_00442fd0, 0x48b4d8, 0);   // left ear:  view 0's position, x - 0xa0000  (DAT_00442fd0 = 0xa0000 = 10 units)
FUN_004232d0(7,  DAT_00442fd0, 0x48b4d8, 0);   // right ear: the same position, x + 10 units
FUN_004232d0(8, 0, 0x48b5a0, 0);  FUN_004232d0(8, 1, 0x48b5a0, 1);   // both weights: DAT_0048b5a0
```

and the two-player setup `FUN_004096f0` gives each ear its own view (left = player 0's view at offset 0, right = player 1's) and weight (`0x48b5a0`, `0x48b7ec`): **in two-player the left speaker is the first player's screen and the right speaker the second's**. The listener is the view's camera position (`view + 0x18`, initialised to `0x200000, 0x200000` and then kept by the camera rig). The weights are `DAT_0048b5a0` / `DAT_0048b7ec`; `FUN_00429de0` sets both to 0 while a level is entered or left (silencing the *positional* sounds only; flat ones ignore them) and restores them afterwards.

## Step 3: the budget and the buffer's volume and pan

`FUN_00407ec0` (`DecompileMany.java 0x407ec0`) walks the voices **in priority order** (`FUN_00407ba0` keeps the list sorted with `FUN_00407b60`: higher priority first, then louder; a voice's priority is its descriptor's `+8` byte until `+0xa` ticks have passed and then `+9`, document 100):

```c
iVar4 = voice->gain_left * voice->level >> 16;       // the gain times the descriptor's level
if (iVar2 <= iVar4) iVar4 = iVar2;                   // no more than is left of the side's budget
channel->left = iVar4;                               //   iVar2 starts at DAT_0048ca3c = 0x7fff
iVar2 -= channel->left;                              //   and each voice uses its share up
// the same on the right with DAT_0048cacc
```

then each buffer (`FUN_00423af0`, type 1 `SetVolume`, type 3 `SetPan`):

```c
m = max(left, right);   pan = (right - left) * 10000 / m;   pan = clamp(pan, -10000, 10000);
volume = min(m / 3 - 0x898, 0);                      // hundredths of a dB (0x898 = 2200)
FUN_00423af0(ch, volume, 1);   FUN_00423af0(ch, -pan, 3);   // type 3 negates again: SetPan(buffer, pan)
```

DirectSound's pan attenuates the opposite channel (a positive pan silences the left by `pan / 100` dB), so a right-heavy source has pan > 0 and the **left side is lowered by `|pan|/100` dB**: physically right. The scale is steep: a right gain 5% below the left is already -5 dB on that side (a source 200 units to the side of the listener has gains 0.61 and 0.56 for the two ears, a pan of about 850 and so about -8.5 dB on the far ear), a half is -50 dB.

## Step 4: the looping stepper (the answer to "the looping stepper" of document 82)

`FUN_00408450`, chosen when the descriptor flags have bit `0x20`, is the same maths with the two ears' **own source positions**: `voice+0x4c` and `+0x50` are pointers to a left and a right source position (zero = that side silent). The Drone's hum (`Sound/Drone.SDT`, descriptor `0x44b568`, flags `0x21`, a loop) is the one user: `FUN_0040a7b0`, the Drone's spawner, starts it with no source object and then points both pointers at the Drone's own position words (in two-player the right one at a second word), so the hum is heard from where the Drone is, and stops it with command 9 when the last Drone is gone. **The descriptor has no loop window**: `+0x10` is the level (document 100), a looping sample simply restarts (the port's `AudioStreamWAV` loop covers the whole sample). The engine loops (`Tread`, `JeepIdle`, `Heli`) are ordinary voices (flag 1) whose pitch a completion callback updates (document 97) and whose source is their vehicle.

## Step 5: who asks for each sound

`FindCallContext.java 4232d0` lists every call of the command queue with the bytes before it; the pushes (right to left: the fourth operand, the source object, the descriptor, the command) read:

| cue | call site | source |
|---|---|---|
| `GClick` (menus, the hangar), `Laugh` | `0x417c5f`, `0x417cd8`, `0x418276`, `0x429e11`, `0x4188b0` | **none**: flat |
| `Ding` (rearm), `DumbDirect` | `0x40e0b5`, `0x42ed21`, `0x40db30` | none |
| `Button` (the mine's beep) | `0x409d6f` | the mine |
| `OutAmmo`, `HeliClick`, `Heli`, `Servo` | `0x40e667`, `0x40df5d`, `0x40e7b7`, `0x40e8fb`, `0x40ed7a` | the vehicle |
| `GateMove`, `GateClose` | `0x432410`, `0x432354` | the gate object |
| `Reload` | `0x40d6fa` | the vehicle |
| `TireIn`, `TireOut` | `0x40e04a`, `0x40e017` | the vehicle |
| `ManCrush` | `0x433c95`, `0x433cf1` | the man |
| a projectile's launch sound | `0x414a64` (in `FUN_004148f0`) | the projectile |
| impacts and explosions | the effect object's `SOUND` op (`FUN_0042d360`) | the effect object |

**Three previously open cues are now traced:**

- **`Reload`** (the label is `Reload`, the sample `Servo.SDT`, document 82's surprise) is played by `FUN_0040d520`, the **MSV's rocket salvo** (document 58): after the third rocket, if ammunition is left, `FUN_004232d0(1, 0x44b658, vehicle, 1)` and the launcher's reload delay starts. Not after the last rocket of the stock.
- **`TireIn` / `TireOut`** are the **Jeep's swim button**, `FUN_0040dfe0` (`ForceDecompile.java 0x40dfe0`; the button is input bit `0x20`): in water and not swimming it plays `0x44b958` (**TireOut**) and sets swim mode; out of deep water and swimming it plays `0x44b940` (**TireIn**) and clears it. Document 82's port choice (a sound on every land/water transition of any hull) was wrong in both trigger and direction; issue #35 is answered.
- **A projectile's launch sound** is not the weapon handler's: `FUN_004148f0`, the projectile's init, does `FUN_004232d0(1, *(record + 0x18), projectile, 0)`. The 12 rows of the table at `0x4489a0` name (`+0x18`): types 0, 5, 7, 11 `Cannon` (`0x44b730`: the Tank's shell **and the Heli's gun**), types 1, 4, 6 `Missle` (`0x44b5e0`, Missile.SDT at a different pitch: **the Heli's bomb is type 6**), types 2, 8, 9, 10 `LargeMissle` (`0x44b5f8`: **the MSV's rockets**, and the submarine's), type 3 none. `0x44b730` is referenced by nothing but those rows, so the Tank's turret handler plays nothing of its own. The Jeep's lobbed missile (class `0x12`) has a different init and no launch sound was found.

**Never played in gameplay:** `ExplDebris`, `ExplLow`, `PanelUp` (and `Bubbles`, `TestSndL/R`) are table entries read only by the **debug sound-test menu** (`FUN_00405720` plays `table[selected]`, `FindPointerRefsMulti.java 44b9a0`); no explosion record's `SOUND` op uses their indices (`explosion_records.json`: the indices used are 1, 2, 13, 14, 28-37) and no code reads them otherwise. `ManCrush` is played by the two collision callbacks of the on-foot "man" object ([issue #74](https://github.com/alexdia25/openfire/issues/74)); `Drone` by the Drone ([#76](https://github.com/alexdia25/openfire/issues/76)). Sample files with **no resource entry in RFIRE.BIN at all**: `AR1.SDT` (a 51 s sample), `AR2`, `AR3`, `METALH0`; `RELOAD.SDT` has a resource struct (`0x44b164`) but no descriptor points at it. The game never plays them.

## Applied in the port

`game/sound_mixer.gd` (the maths, pure) and `game/sound_manager.gd` (15 voices, each with a pool player and a bus carrying an `AudioEffectPanner`):

```c
avail = 0x1a8 - d;   g = (avail > 0x180) ? 1.0 : (avail < 1) ? 0 : avail / 0x180;       // FUN_004082b0
```
```gdscript
# SoundMixer.falloff
var avail := SILENT_AT - d
var g := 1.0
if avail <= SPAN:
    if avail < 1.0:
        return 0.0
    g = avail / SPAN
```
```c
iVar4 = gain * level >> 16;  if (left_budget <= iVar4) iVar4 = left_budget;  left_budget -= iVar4;   // FUN_00407ec0
```
```gdscript
# SoundMixer.allocate (the voices in priority order)
var cl := minf(floorf(g.x * lv), left)
var cr := minf(floorf(g.y * lv), right)
left -= cl
right -= cr
```
```c
volume = min(m / 3 - 0x898, 0);   pan = (right - left) * 10000 / m;                                // FUN_00407ec0
```
```gdscript
# SoundMixer.volume_db / pan_hundredths / output_gains: the louder side at the buffer volume, the other |pan| / 100 dB lower
```

Godot's `AudioEffectPanner` is **linear** (measured here with a capture bus: pan -1, -0.5, 0, 0.5, 1 on a 0.5-amplitude source gave left 1.0, 0.75, 0.5, 0.25, 0 and right 0, 0.25, 0.5, 0.75, 1.0, i.e. left = volume x (1 - pan), right = volume x (1 + pan)), so `SoundMixer.panner_for(gains)` inverts it exactly: the bus pan is `(r - l) / (l + r)` and the player's volume `(l + r) / 2`. Every voice is a pool slot with its own bus, so each gets its own pan.

`SoundManager.play(cue, source)` takes the object that makes the sound (a flat sound has none); `connect_vehicle(v)` binds `Vehicle.sound_cue` with the vehicle as the source and gives the vehicle an **engine loop voice of its own** (so the enemy vehicles' engines are heard by distance too); `play_at(cue, position, z)` is a sound from a place (`MatchController.sound_at`: impacts, explosions, a mine's beep, a gate, a crushed tile, a projectile's launch); `start_loop(cue, source)` / `stop_loop` are the looping voices an object owns (the Drone's hum). The cues' `priority_later`, `priority_ticks` and `flags` come from `audio.json`. The projectile types carry their launch cue (`vehicles/projectile_types.json` `sound`, from `+0x18`); `MatchController._launch_sound` plays it; the Tank's own `Cannon` emit is gone, the Heli's gun and bomb and the MSV's rockets now sound; the MSV salvo plays `Reload`; the Jeep's swim button plays `TireOut` / `TireIn`.

Checks: `tests/sound_mixer_check.gd` (the engine's: the maths at the traced values, the budget, pan direction, falloff with distance, the 15-voice limit, a loop that follows its source), `tools/tests/launch_sound_check.gd` (the four weapons' cues), `tools/tests/reload_sound_check.gd` (33 Reloads in a stock of 100), and the existing `impact`, `destroy`, `gate`, `crush`, `mine_beep` checks now listen for the positional signal. **Not listened to**: the machine here plays nothing; the numbers are the original's, and only a listening pass can say whether it sounds right.

## Port choices and what is not traced

- **The listener's height.** The original's listener is the view's position (`view + 0x18..0x20`), whose z is the camera's, not mapped to the port's camera (document 90). The port puts the listener at the tracked vehicle's own position and height, so its own sounds are at distance 0 (full, centred), as the traced falloff would give them for the camera it presumably has right above it.
- **The side weights** (`DAT_0048b5a0`, 0 while a level opens or closes) are 1.0 in the port; what sets them to their running value was not traced, so the silence of world sounds during a level change is not reproduced.
- **Two players** would need the second ear on the second view's position (Step 2); the port has one view.
- **The 20-channel priority cut** never applies (Step 1) and is not modelled; priorities only order the budget.
- **Fade envelopes:** there are none: what document 82 read as a fade envelope is the voice priority (document 100).
- **The Jeep missile's launch sound:** none found.

## Addendum (issue #80): the side weight, the listener's height, and the throw sounds

**The side weight is the game view's fade.** Command 8 stores a pointer, and the pointers are `0x48b5a0` / `0x48b7ec`: `view + 0xe0` of the two view structs (`0x48b4c0 + player * 0x24c`). `FindDispOps.java 0x416000 0x41b000 "+ 0xe0],"` finds four writers, all the view's fade handlers: `0x4183e0` (fade in: `+0xbc += dt * 4587`, capped at `0x10000`, then `+0xe0 = +0xbc` and the view is drawn by `FUN_00408d60`), `0x4183a0` and `0x418840` (fade out; below 0 the view is rebuilt with `FUN_00418290`), and `FUN_00418290` itself (it sets `+0xbc = +0xe0 = 0`). So **every sourced voice is multiplied by the view's fade level**: black screen, silent world sounds; the death darkening and the dock's fade take them down with the picture. (Flat voices ignore it.) The port's equivalent is `MatchController.view_fade` (document 95, `0x4183e0`). **Wired** (issue #80, the second half): `SoundManager.weight = MatchController.view_fade` each frame. Two consequences were traced first. (1) **The creation sound plays when the rise ends, not at the choice's confirm**: `FUN_0040b1c0`, which makes the real vehicle, has one caller, `0x42edfc`, the undock object's tail (document 89: the rising handler `0x42ef20` answers 0 at z >= 0, then the object restores the pad art, creates the vehicle and removes itself), and its first tick (`FUN_0040b980`'s first-tick block, which plays `+0x240` with `FUN_004232d0(1, ..., vehicle, 1)`) is where `JeepStart` / `Servo` start; by then the view has faded in (`0x4183e0`, about 14 ticks after the rise starts, the rise lasts 107). The port created the vehicle at the confirm and played it there, with the view dark; `Vehicle.announce_created` now holds it back and `MatchController` plays it at the rise's end (`created_sound_check.gd`: 250 ticks after the confirm, fade 1.0). (2) **Flat sounds are not scaled**: the choice's own sounds (`GClick`, the script's `PreRaise` / `Raise`: `0x417851` has source 0), `Laugh` (`0x4188b0`) and `DumbDirect` (`0x40db30`) name no source, so the weight must not apply to them; they now come on `MatchController.sound_flat` instead of through the vehicle (a sourced path), so the black screen of the choice and of the loss sequence does not mute them. Everything else a vehicle emits is sourced and fades with the picture (the death darkening takes the world's sounds down with it).

**The listener is the camera, and its height is the camera's.** `FUN_00416fa0`, the camera update (its tail, `DisasmForce.java 0x417210 0x417290`) writes the view's `+0x20` = the eased camera height (`+0x114`, document 90: 250.0 at the swoop's start, then -170.0 for the Tank, Jeep and MSV and -100.0 for the Heli), and `+0x18` / `+0x1c` = the tracked position minus `+0x1c4` / `+0x1c8`; the ears' position pointers are `view + 0x18`. The sound code reads those three words as x, y, z with the source's real z, so **a ground source directly under the camera is 170 units away**: `(424 - 170) / 384` = **0.66**, and the player's own vehicle never reaches full level (the Cannon's 5461 becomes 3604, -10 dB instead of -3.8). Port: `SoundManager.listener_z` is the camera's eased height, set each frame by `terrain_view_3d.gd` (`CameraSwoop.height()` during a swoop, the vehicle's `camera.swoop_height` otherwise). The sign of the camera's height is taken literally (a ground source gives the same 170 either way; a Heli at altitude 50 would be 220 or 120 away).

```gdscript
# terrain_view_3d._process
_sound.listener_z = _swoop.height() if _swoop != null else float(pack.vehicle_value(controller.vehicle.vehicle_type, "camera.swoop_height", -170.0))
# SoundManager._remix
if listener_z != null:
    ear_centre.z = float(listener_z)
```

**The Jeep's missile has a launch sound after all, and the mine drop has none.** `FUN_004159a0` creates a lobbed missile (class `0x12`, descriptor `0x448c70`) and then `FUN_004232d0(1, (&PTR_PTR_0044b9ec)[rand(3)], missile, 0)`: one of the three descriptors at `0x44b9ec` (`Throw1`-`Throw3`, our `ThrowGrenade1_a/b/c`), uniformly, sourced from the missile. It has two callers: `0x415c65` (the Jeep's launch) and `0x434306` (a soldier's grenade, document 116). The MSV's mine drop, `FUN_00409e30`, makes **no** sound (decompiled in full: it only creates the object `0x4430c8`), so the port's throw sound on a mine drop (issue #36, "which one plays") never existed in the original: removed. The Jeep's launch now plays one of the three at the missile (`MatchController.THROW_CUES`).
