# 100. Worked example: the sound levels: why the effects were far too loud and the music buried

**Question:** in the port the sound effects are "crazy loud" and the music is "buried". The port played every effect at full volume and the music at a volume I had picked (-6 dB). What does the original do? Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## Step 1: what is on disk

`ffmpeg -af volumedetect` over the pack's samples: the 32 effect wavs (converted `.SDT`, 8-bit 11025 Hz) are **normalised**: 22 of them peak at exactly 0 dBFS and their means are -5 to -22 dBFS. The music (`SCORE.WAV` cut into `track_NN.ogg`, document 98) has peaks around -3 dBFS and means around -20 dBFS or lower. Played at the same gain, the effects are 10 or more dB louder than the music. The original must attenuate them somewhere.

## Step 2: the "volume" bytes are not volumes: they are priority

Document 82 read the descriptor's `+8` / `+9` bytes as "fade-in volume" / "fade-out volume" and `+0x10` as a "length / loop-count override". `FUN_00408170` copies them into the voice (`DecompileMany.java 0x408170`):

```c
piVar2[7] = (uint)*(byte *)(param_1 + 8);       // voice +0x1c
piVar2[8] = (uint)*(byte *)(param_1 + 9);       // voice +0x20
piVar2[6] = *(byte *)(param_1 + 10) + DAT_0048ca48;   // the deadline: now + ticks
...
piVar2[0x11] = *(int *)(param_1 + 0x10);        // voice +0x44
```

Every reader of voice `+0x1c` and `+0x20` in the sound engine (`FindDispOps.java 0x407000 0x409000 "+ 0x1c]"`) is one of: this copy, the "drop to the second value once the deadline has passed" (`if (piVar2[7] != piVar2[8] && piVar2[6] < DAT_0048ca48) piVar2[7] = piVar2[8];`, in `FUN_00408170`, `FUN_00407ba0` and `FUN_00408690`), or the voice list's sort, `FUN_00407b60`:

```c
bool __cdecl FUN_00407b60(int param_1,int param_2) {
  if (*(int *)(param_2 + 0x1c) == *(int *)(param_1 + 0x1c))
    return *(int *)(param_1 + 0x38) + *(int *)(param_1 + 0x3c) < *(int *)(param_2 + 0x38) + *(int *)(param_2 + 0x3c);
  return *(int *)(param_2 + 0x1c) <= *(int *)(param_1 + 0x1c);
}
```

So `+8` / `+9` / `+0xa` are a **voice priority** that starts high (the engine loops: 210) and falls after a few ticks (100); voices are sorted by it (then by loudness), and only the first 20 get a mixer channel (`FUN_00407d40` walks the list while `DAT_0048ca40`, set to 20 by `FUN_004089a0`, is positive). Document 97's "volume envelope 210 -> 100" was a priority, and the port's `byte / 255` volume was a misreading.

## Step 3: `+0x10` is the level

`FUN_00407ec0` turns the voices holding a channel into channel levels (`DecompileMany.java 0x407ec0`):

```c
iVar4 = *(int *)(iVar3 + 0x38) * *(int *)(iVar3 + 0x44) >> 0x10;    // iVar3 = the voice: left gain * voice[0x11] >> 16
if (iVar2 <= iVar4) iVar4 = iVar2;                                   // no more than what is left of the side's budget
piVar1[9] = iVar4;   ...   the same for the right gain into piVar1[10]
```

`voice +0x38` / `+0x3c` are the left and right gains, 16.16, written each tick by the steppers `FUN_004082b0` / `FUN_00408450` (document 97): `0x10000` (1.0) with no source object, else the linear falloff `(0x1a8 - distance) / 0x180`, full within 40 units and none at 424. `voice +0x44` is the descriptor's `+0x10`. **So `+0x10` is the sound's level, a 16.16 fraction**, not a length. The two budgets are `0x7fff` each (`FUN_004089a0` sets `DAT_0048cacc = DAT_0048ca3c = 0x7fff`), spent by the channels in priority order.

The second half of `FUN_00407ec0` sets each DirectSound buffer (`FUN_00423af0`, type 1 is `SetVolume`, type 3 `SetPan`):

```c
iVar3 = max(left, right);                    // the channel's larger side (the code branches on which is bigger)
iVar5 = ((right - left) * 10000) / iVar3;    // the pan, clamped to +-10000
iVar3 = iVar3 / 3 + -0x898;                  // the volume in hundredths of a dB
if (0 < iVar3) iVar3 = 0;
FUN_00423af0(channel, iVar3, 1);
FUN_00423af0(channel, -iVar5, 3);
```

`0x898` is 2200. **The volume is `min(level / 3 - 2200, 0)` hundredths of a dB.** A level of 6600 or more is full volume; level 0 is -22 dB.

## Step 4: the table

`tools/extract_sound_levels.py` reads `+0x10` (and the pitch and priority bytes) of every descriptor in `tools/data/sound_cues.json`. Some of the values (`level`, dB):

| cue | level | volume |
|---|---|---|
| Cannon, ExplLarge, GateMove, TireIn/Out, Servo | `0x1555` | -3.8 dB |
| Boom | `0x1777` | -2.0 dB |
| Ding, Button, BushCrush, Splash, OutAmmo, ManCrush, ExplDebris/Low | `0x1111` | -7.4 dB |
| MetalHit 1-4 | `0x0eee` | -9.3 dB |
| Raise, PreRaise, SmConcrete/SmDirtHit, SmallBoom | `0x0ccc` | -11.1 dB |
| DumbDirect | `0x0aaa` | -12.9 dB |
| PanelUp | `0x0005` | -22 dB |
| JeepStart, Laugh | `0x2000`, `0x2ccc` | 0 dB |
| the engine loops: Tread `0xd55`, JeepIdle `0xccc`, Heli `0x10a3` | | -10.6, -11.1, -7.8 dB |

Almost everything is 4 to 11 dB down. The port played them at 0 dB.

## Step 5: the music's own volume

`FUN_00423af0` with channel `-1` is the music stream (`FUN_00403870`, an `IDirectSoundBuffer`-style `SetVolume` on the stream `DAT_0048ccd4`):

```c
if (param_1 == -1) {
    iVar1 = (param_2 + -0x7fff) / 10;      // the mixer's volume word 0x7fff is the maximum
    if (iVar1 < -10000) iVar1 = -10000;
    if (0 < iVar1) iVar1 = 0;
    FUN_00403870(iVar1, 1);
```

The music director's mixer volume is `0x7fff` (document 98), so the music plays at **0 dB**. The port's -6 dB was my own choice.

## Step 6: the pitch is the same table's `+0xc`

`FUN_00408170` (the code in Step 2's listing; document 82 already lists the field): `pitch < 0` is `-(sample rate * pitch) >> 16`, `pitch > 0` an explicit rate, `0` the sample's own; the loop callbacks (document 97) send the same kind of value to `FUN_00423af0` type 2 (`SetFrequency`, in Hz). Many one-shots are played at a different rate: ExplLarge at 0.5, Boom at 0.28, SmallBoom at 0.56, GateClose 0.24, Servo an explicit 3932 Hz. The port played them all at the recorded rate; it now uses the descriptor's.

## Applied in the port

```gdscript
# game/sound_level.gd
static func db(level: float, gain: float = 1.0) -> float:
	var l := level * gain
	if l <= 0.0:
		return FLOOR_DB
	return maxf(minf(l / 3.0 - 2200.0, 0.0), -10000.0) / 100.0

static func pitch_scale(pitch: int) -> float:
	if pitch == 0:
		return 1.0
	if pitch > 0:
		return float(pitch) / SAMPLE_RATE
	return float(-pitch) / 65536.0
```
```gdscript
# game/sound_manager.gd, play(): each cue's own level and pitch, read from audio.json
	var entry := pack.get_sound(cue_id)
	player.volume_db = SoundLevel.db(float(entry.get("level", 0x10000)))
	player.pitch_scale = SoundLevel.pitch_scale(int(entry.get("pitch", 0)))
# the engine loop:
	_loop_player.volume_db = EngineLoop.volume_db(l)     # SoundLevel.db(l["level"])
```
```gdscript
# game/music_manager.gd
const VOLUME_DB := 0.0         ## the original's music mixer volume is 0x7fff = 0 dB
```

`tools/build_pack.py` writes `level`, `pitch` and the starting priority into each cue's `audio.json` entry and the loops' `level` into the vehicle definitions (`sounds.engine_loop`); `tools/extract_sound_levels.py` and `tools/extract_engine_loops.py` read them from RFIRE.BIN (through `tools/rfexe.py`). `tools/tests/sound_level_check.gd` (12 checks: the formula at the traced levels, the pitch cases, the music volume, the pack's entries, a one-shot's player set to its cue's level and pitch). The engine-loop, sound-manager, music and vehicle-behaviour checks still pass.

The net effect: every effect is 2 to 22 dB quieter (most 4 to 11) and the music 6 dB louder, so the effects-to-music ratio moves by 10 to 17 dB toward the original's. **Not listened to** (the machine here plays nothing): the balance is what the original's numbers give, and only a listening pass can say whether it sounds right.

## Corrections to earlier documents

- Document 82: `+8` / `+9` are priority bytes and `+0x10` is the level; `FUN_00408050` is not positional volume, it only links the voice to its source object (or, when the source is gone, keeps the source's last position).
- Document 97: the "volume envelope" 210 -> 100 is the priority; the volume is the level (Tread `0xd55`, JeepIdle `0xccc`, Heli `0x10a3`); there is no `length` loop window in the descriptor (the field is the level).
- Document 98: the music volume is 0 dB (0x7fff), not a port choice of -6 dB.

## Not done / untraced

- **The mixer's budget:** two `0x7fff` sums shared by the voices in priority order (a loud pile-up of effects would push the later voices down or out); the port has no budget and eight players.
- **Positional gain and pan:** the steppers' gains for a voice with a source object (the distance function `FUN_00410df0`, which side each gain belongs to) are read only as far as the falloff; the port plays every cue at gain 1.0 and centre.
- **The 20-voice priority cut and the priority itself** (the port's pool of 8 steals the oldest).
- Whether the balance sounds right: nobody has listened.

## Addendum: crushing a plant played its sound twenty times over

A tank driving over a bush was "super loud and strange". The pick was right; the trigger was not.

**The pick.** The bush's tile callback `FUN_00436640` (`DisasmForce.java 0x436640 0x4366f0`) plays no sound itself: once the vehicle is faster than `0x8000` and is not a Jeep it starts the entry's second effect record (`CALL 0x0042e8c0` with `[EBX + 0x28]`, the crush record, document 54). That record's script (`explosion_records.json`, `0x4451b8`) is `WAIT 1, DRAW_LIST 7, SOUND 13, TILE_STATE, END`. `SOUND 13` goes through the master index table: `0x44b9a0 + 13 * 4 = 0x44b9d4`, whose value is `0x44b6b8`: **BushCrush**, level `0x1111` (-7.4 dB), pitch 0. One sound, once per crush.

**The bug.** The port started that sound in the tile callback, `_tile_blocks_vehicle`, which the drive code runs up to three times a tick for as long as the tank overlaps the bush's shape. `_crush_tile` returned early on the second call, but the emit after it did not, so the sample restarted every call until the effect cleared the tile: copies of the same sound stacked on top of each other (the pool of eight voices steals the oldest), far louder than one and phased. `tools/tests/crush_sound_check.gd` reproduced it: twenty collision tests against one bush gave 20 cues.

```gdscript
			if v.speed > crush_speed:
				if _crush_tile(t, id):   # true only for the call that starts the crush
					v.sound_cue.emit("BushCrush")
				return false
```

`_crush_tile` now returns whether this call started the crush. The crate callback (`0x436a50`, ids 47 and 48) crushes with the ordinary destroy record, whose first sound is `BushCrush` (`DESTROY_SOUND_CUES`, document 84): it was silent in the port and now plays that cue, once. The check now gives one cue for twenty tests. The other emit sites in `game/` were read for the same pattern (a gate, the rotor's landing `Servo`, the fuel warning, the rearm `Ding`, the compass chime): each is guarded by an edge or a timer.

## Update (document 117)

The mixer's open details are traced and built in [document 117](117-worked-example-the-sound-mixer-and-where-every-sound-comes-from): positional gain and pan (an ear 10 units either side of the listener, a linear falloff from 40 to 424 units), the 0x7fff budget, the 15-voice limit, the looping stepper, and every cue's call site (Reload, TireIn/TireOut and the projectiles' launch sounds are now traced; ExplDebris, ExplLow, PanelUp are only in the debug sound-test menu).
