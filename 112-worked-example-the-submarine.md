# 112. Worked example: the submarine: what it is for, when it appears, and what it does

**Question:** the original has an object named `SUB` (name at `0x44e43c`), the music has a "Sub" line for it ([document 98](98-worked-example-the-music)), and the art has a 25-frame sequence nobody could place. What is it *for*? Issue [#68](https://github.com/alexdia25/openfire/issues/68). Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## The answer in one paragraph

**The submarine is the map-edge guard, and it guards against the helicopter.** Only the Heli's movement function checks whether the vehicle has left the map; once it is more than one tile past an edge, a submarine object is created. If the Heli is still off the map 4 seconds later the submarine teleports under it, surfaces (1.6 s), waits 2.9 s, and launches one 400-damage homing rocket at it ("Death Missle" in the original's own object name). Then it dives when the rocket is gone and, if the Heli is still out there, starts the cycle again. Nothing else in the game makes it appear, it never appears on a normal map, and one rocket kills any vehicle (the Heli has 15 hit points). It is not an enemy you can meet by playing inside the map, and it is not a unit a level places.

**A correction to document 98 and the issue text:** "the type held at `0x449644`" is *not* a vehicle type. `0x449644` holds `0x47aa30`, the address of the **off-map cell**: the map's cells are an array of 128 x 128 dwords at `0x46aa30` (`0x4000` of them, `0x10000` bytes), and `0x47aa30` is the one dword just past its end. `FUN_0042c830` (the generic "move an object" function) gives an object that ends up outside the map that cell as its cell pointer (`+0x1c`):

```c
if (x < 0 || 0xfffffff < x || y < 0 || 0xfffffff < y) {   // 0x10000000 = 128 cells * 32 units
    _DAT_0046a7ac = 1;
    puVar5 = (uint *)PTR_DAT_00449644;                      // the off-map cell
} else {
    ...                                                      // &DAT_0046aa30 + (x >> 19 ...) + (y >> 21) * 0x200
}
```

So `obj->+0x1c == PTR_DAT_00449644` reads "this object is outside the map". Every use of `0x449644` in the code (17 hits, `FindPointerRefsMulti.java 449644`) is that test, plus the terrain test `FUN_0042bb10` that treats the off-map cell as having no terrain at all (nothing blocks you out there).

## Step 1: who creates it: only the Heli's movement

`FUN_00434e80` has exactly one caller (`FindCallRel.java 434e80`: `0x40e19a`, inside `FUN_0040e0e0`). `FUN_0040e0e0` is the Heli's drive function: `FindPointerRefsMulti.java 40e0e0` finds it at `0x445f88` = the Heli record (`0x4456b8 + 3 * 0x2e8 = 0x445f70`) `+0x18`, and the only direct call is at `0x40eb74`. The Jeep's record has a different function there (`0x40db80`), the Tank's and MSV's slot is empty. The check inside it:

```c
if ((*(undefined **)(param_2 + 0x1c) == PTR_DAT_00449644) &&
    (((*(int *)(param_2 + 0x40) < -0x200000 || (*(int *)(param_2 + 0x44) < -0x200000)) ||
      (0x10200000 < *(int *)(param_2 + 0x40))) || (0x10200000 < *(int *)(param_2 + 0x44)))) {
    FUN_00434e80();
}
```

*Translation:* `param_2` is the Heli object. If its cell is the off-map one **and** x or y is more than `0x200000` (32 units, one tile) below 0 or above `0x10200000` (4128 units), call the creator. This runs every tick the condition holds. The creator makes at most one:

```c
void FUN_00434e80(void) {
  if (DAT_0045ae20 == 0) {
    DAT_0045ae20 = FUN_0042c290(0x44ec38, 0, 0, 0, 0, 0);   // create a SUB at (0,0,0), team 0
  }
}
```

and `FUN_00434b10` (the object's end handler) clears `DAT_0045ae20` again. Ground vehicles are kept in by water and the map's edge tiles, which is why nothing in the port has ever reached this code; the Heli flies over everything.

## Step 2: the object's descriptor and its state machine

The descriptor `0x44ec38` (`DumpDwords.java 0x44ec38 12`):

| `0x44ec38 +` | value | meaning |
|---|---|---|
| `+0x00` | `0xf` | class 15 (the generic projectile code tests for it, see Step 5) |
| `+0x04` | `0x44e43c` | name, `"SUB"` |
| `+0x08` | `0x434ae0` | init: frame `+0x5c` = 0, `+0x64` = now, mode `+0x68` = 0, timer `+0x60` = 0 |
| `+0x0c` | `0x434b10` | end handler (clears the singleton) |
| `+0x10` | `0x434b30` | the per-tick handler |
| `+0x14` | `0x44ebd8` | draw descriptor (Step 4) |
| `+0x1c` | `0x434c00` | the *first behaviour* (copied to the object's `+0x18`) |

The per-tick handler is one routine for every state (`0x434b30`, decompiled with `ForceDecompile.java`):

```c
_DAT_0048c77c = _DAT_0048c77c | 0x1000;                 // the music's "Sub" bit, EVERY tick the object exists
do {
  if (param_2[6] == 0) { FUN_0042c0f0(param_2); return; }   // no behaviour left: remove the object
  iVar2 = (*param_2[6])(param_2, iVar2);                     // run the current behaviour; it returns 1 to chain to the next one in the same tick
} while (iVar2 != 0);
// then the animation: frame += or -= 0x3333 * dt, by mode (+0x68), see Step 3
```

Fields used: `+0x18` behaviour (a function pointer, replaced by each state), `+0x2c` link (the target, later the rocket), `+0x5c` animation frame (16.16, 0 to 25), `+0x60` a timer, `+0x64` the tick it was last drawn, `+0x68` animation mode (0 hold or stop, 1 rise, 2 dive).

The behaviours, each decompiled (`ForceDecompile.java` at each address):

| state | address | what it does |
|---|---|---|
| **hunt** | `0x434c00` | scan both players' vehicles (`FUN_0040b3c0(i)`, i = 0, 1) for one whose cell is the off-map cell; pick the one **furthest outside** (the overshoot is `-x` for x < 0 or `x - 0x10000000` beyond the far edge, over both axes). With a target: add dt to the timer `+0x60`; once it exceeds `DAT_0044ec30` = `0xf0` = **240 ticks (3.84 s)**: `FUN_0042c930(obj, target.x + 0x20, target.y + 0x20, 0)` (move there, z = 0), `FUN_0042cc50(obj, target)` (link), state = rise. Mode 0 while waiting. With **no target**: mode 0 and, as soon as the frame is below 1, behaviour = 0 (the object is removed). |
| **rise** | `0x434d10` | mode 1. If the target is still linked and still off the map: when the frame reaches `0x140000` (20.0) go to *aim* and set the timer to `now + 0xb4` (180 ticks); stay. Otherwise unlink and go to *dive*. |
| **aim** | `0x434db0` | mode 1. If the target is gone or back on the map: unlink, go to *wait*, chain. Else if `now < timer` stay. Else **fire** (Step 5); if the rocket exists, go to *wait* and relink to the rocket. Returns 0 either way (a failed launch retries next tick). |
| **wait** | `0x434e40` | mode 1. While the link (`+0x2c`, now the rocket) is non-zero stay. When it clears (the rocket exploded, ran out or lost its target) set mode 2, go to *dive*, chain. |
| **dive** | `0x434d80` | mode 2. When the frame is below 1: back to *hunt*, timer 0, chain. |

(The link is cleared by `FUN_0042cc50`'s unlink path when the linked object ends, which is how *wait* learns that the rocket is gone.) One guard in *rise*, *aim* and nothing else: `obj->+0x64 <= now + 0x3c`. `+0x64` is only ever written with the current tick (init `0x434ae0`, the draw callback `0x434ab0`), so this is always true in the code that exists; it reads as a leftover. Marked **untraced** (no other writer found in the object's own code).

## Step 3: the 25 frames

The animation step in the tick handler (the end of `0x434b30`), with `rate = DAT_0044ec2c = 0x3333` (0.2 frames per tick of dt), `dt = DAT_00480d2c`:

```c
if (mode == 1) {                                  // rise
  f += rate * dt;
  if (f > 0x190000) f -= ((f - 0x140000) / 0x50001) * 0x50001;   // loop: stay inside 20.0 .. 25.0
} else {                                          // mode 0 or 2: hold or dive
  if (f < 0x140000) { f -= rate * dt; if (f < 0) { f = 0; return; } }   // below 20: play backwards to 0
  else { f += rate * dt; if (f > 0x190000) f -= ((f - 0xeffff) / 0x50001) * 0x50001; }  // from the loop: on to 25 then jump back to ~15
}
```

The draw callback `0x434ab0` shows frame `(f >> 16) - 1` (a negative index draws nothing): sub-frame **index 0-24 = cels 630-654 = `vehicle.submarine.01-25`**. So: surfacing is frames 1-20 at 12.5 frames/s (**1.6 s**), then frames 20-25 loop while it aims; diving from the loop plays on to 25, jumps to about frame 15, and plays frames 15 down to 1 in reverse. Diving from a half-risen state just reverses from where it is. The submarine is invisible at frame 0.

The draw descriptor `0x44ebd8` (`DumpDwords.java 0x44ebd8 12`, corners at `0x44eb88`, the part at `0x44ebb8`): one part, cel `0x276` (630) with flag 8 = add the draw object's `+8` (the frame index above), on a quad **128 x 64 units** centred on the object: corners `(-64,-32,+16) (64,-32,+16) (64,32,-16) (-64,32,-16)`. This settles the art owner that the registry still listed as visual and untraced (PORTING_PLAN's art-naming note, "submarine sequence"): `vehicle.submarine.01-25` is this object's one sprite, the whole surfacing sequence.

## Step 4: sound

The submarine's own code plays **nothing**. The only sounds are the music's Sub line (bit `0x1000`, track 24, document 98) and the rocket's launch sound: the rocket's init (`FUN_004148f0`) enqueues the sound descriptor from its record `+0x18` = `0x44b5f8`, whose resource is the name `"LargeMissle"` -> `Sound/Missile.SDT` (`DumpStringAt.java 0x44ad8c`, `0x44af0c`). That resolves one of the three addresses `sound_cues.json` still lists as "untraced" (`0x44b5f8`, index 5): it is `Missile.SDT`, and it is the *launch* sound of this one projectile type at least. The cue itself has no extracted `applied` entry yet; it is a pool/ambience-block row (non-null completion callback) like `Heli`, so it belongs with that block's open question, not with the one-shot cues.

## Step 5: the shot

The call at `0x434dfb` (the pushes at `0x434deb`-`0x434dff`):

```
PUSH ECX(target)  PUSH 0x0  PUSH 0xa  PUSH 0x355555  PUSH 0x0  PUSH 0x44ec20  PUSH EAX(&obj+0x40)
CALL 0x00415480                        ; FUN_00415480(&sub.pos, &DAT_0044ec20, 0, 0x355555, 10, 0, target)
```

*Translation:* launch **projectile type 10** from the submarine's position plus the offset `DAT_0044ec20 = (-0x200000, 0, 0)` (**32 units in -x, level with the sub**, not rotated: heading argument 0), initial pitch `0x355555`, team/owner index 0, and pass the **target** as the init argument. The projectile table (`0x4489a0`, document 58) row 10 is `0x448bf8`: **object descriptor `0x448920` (class `0x10`, name "Death Missle"), speed 3.0, damage 400.0, flags 0 (the row's lifetime 90 and pitch rate 7208 are not read by this object's tick, see below), art `0x4546f0` (the large orange rocket, cel 1072/1073, document 46), impact table `0x448988`.** `0x448920` is referenced by exactly that one row (`FindPointerRefsMulti.java 448920`), so the "Death Missle" object is the submarine's alone; the other eleven rows use `0x448878` (and `0x4488c8` for type 3). The one literal `PUSH 0xa` into `FUN_00415480` is this call; the other callers push 3, 0xb, 3 and 4, and three more take the type from a register (a vehicle weapon's field, not each checked; the port's cannon, Heli and MSV weapon tables use types 0, 6, 7 and 8, none is 10).

The rocket's tick `FUN_00415100` is a **homing** update, run until it hits something:

```c
if (target == 0) { FUN_0042c4d0(obj); obj->+0xc |= 0x200; obj->+0x73 = 3; return; }   // lost its target: explode/vanish
FUN_004319e0(&heading, FUN_00422e70(&obj->pos, &target->pos), DAT_00448914);  // turn toward the target, limited by 0x6666
pitch target = atan2(height above the target, horizontal distance in whole units); a DOWNWARD angle above 0xaaaaa (60 degrees) is cut to 60, upward angles are not limited;
turn the pitch toward it at DAT_00448918 = 0x3333 (1.125 degrees a tick; the heading's 0x6666 is 2.25 degrees), `FUN_004319e0`
wanted velocity = rotate((0, -speed, 0), pitch, heading), each matrix index being the angle rounded down to 5.625 degrees;
the real velocity (obj+0x64/0x68/0x6c) only approaches it with FUN_0042cdd0, by 0x7ae (0.03) units a tick per tick in x and y, 0x1999 (0.1) in z
... FUN_0042c830(obj, velocity * dt);                                          // move
if (z < 0) { ground/water impact: explosion by the cell's terrain, see below }
```

(Plus a smoke puff `0x445238` on a random 1-in-4 tick, document 50.) The collision callback `FUN_00415420` applies the damage: it **ignores any object of class `0xf`** (another submarine), and for anything else calls that class's own handler (class record `+0x3c`) with the projectile's damage word (`record +0x24` = 400.0), then removes the rocket. There is **no team test** in this callback; whether the vehicle's own damage handler uses the rocket's team index 0 is **untraced** (it matters for the second player). **Correction to the first version of this document:** there is no lifetime in this tick (I had read the type row's 90 ticks as one). The rocket flies at 3.0 units a tick until it hits something or loses its target, and because its velocity can only change by 0.03 units a tick per tick it turns in a very wide arc (a full reversal takes about 200 ticks). So it overshoots and circles; whether a moving Heli can dodge it indefinitely is a consequence of those numbers (the Heli's top speed is 1.8), not something observed.

Every vehicle's hit points in the port's pack are at most 26 (Heli 15, Jeep 1, Tank 22, MSV 26), so 400 is a certain kill however armour is applied.

## The whole cycle, as a timeline (ticks of 16 ms)

| t | what happens |
|---|---|
| 0 | the Heli is past an edge by more than one tile: the submarine object exists (invisible); the Sub music plays from now on |
| 0 to 240 | *hunt*: the timer counts only while a vehicle is off the map; if the Heli comes back inside, the submarine is removed within a tick (frame 0), and a later excursion starts at 0 again |
| 240 | it jumps to the Heli's position (x + 0x20, y + 0x20 are raw 16.16 values, i.e. on top of it) and starts rising |
| 240 to 340 | *rise*, frames 1-20 |
| 340 to 520 | frames 20-25 loop, 180 ticks |
| 520 | one Death Missle launches 32 units to the west, homing on wherever the Heli now is |
| 520 + the flight | the rocket hits something (or its target dies): *wait* ends, the submarine dives (frames 25, then 15 to 1) |
| after the dive | *hunt* again: another 240 ticks if a vehicle is still off the map, otherwise the object is removed |

So a Heli that stays out gets a rocket about every 10 seconds plus the rocket's flight (the 520 ticks above, plus a dive of up to 100 ticks); one that comes back inside the map before the launch is safe; one that comes back after the launch still has the rocket homing on it (the link to the target survives until the Heli dies or the rocket ends).

## Applied in the port

Built (engine `e1e100a`, game repo commit with the same issue number). **How it is defined generically** (the engine never names the game; the game's content is data):

| piece | where | what it is |
|---|---|---|
| `EdgeGuard` | engine `game/edge_guard.gd` | the five-state machine of Step 2, pure logic, driven by a table |
| `world/edge_guard.json` | pack table, `Pack.edge_guard` | frames (sprite ids), the quad, `spawn_margin` 32, `hunt_ticks` 240, `aim_ticks` 180, the animation numbers, the shot's `projectile` type, `muzzle` and launch pitch |
| `homing` | the shot's row in `vehicles/projectile_types.json` | heading rate, pitch rate, the two accelerations, the 60-degree down limit |
| `flags.triggers_edge_guard` | a vehicle definition | which vehicles make the guard (the Heli only, from `pack_builder.gd` / `build_pack.py`'s `BEHAVIOUR`) |

The data comes from `tools/data/edge_guard.json` (this document's numbers); a pack without the table, or a vehicle without the flag, simply never has a guard. Quoting the original and the port side by side:

```c
if (cell == off_map_cell && (x < -0x200000 || y < -0x200000 || 0x10200000 < x || 0x10200000 < y))  FUN_00434e80();   // Heli drive, FUN_0040e0e0
```
```gdscript
# MatchController._update_edge_guard
var o := off_map_overshoot(v.position)
if o > 0.0:
    over[v] = o
    bait = v.triggers_edge_guard() and o > float(cfg.get("spawn_margin", 32.0))
if edge_guard == null and bait:
    edge_guard = EdgeGuard.new(cfg)
```
```c
// FUN_00434c00: with a target, timer += dt; if (timer > 0xf0) { move onto it; link; state = rise (0x434d10); return 1; }
```
```gdscript
# EdgeGuard._hunt
_timer += ticks
if _timer > _f("hunt_ticks", 240.0):
    position = best.position
    target = best
    state = State.RISE
    return true
```
```c
// FUN_00415100's velocity step: x and y approach the wanted velocity by 0x7ae * dt, z by 0x1999 * dt
```
```gdscript
# Projectile._homing_step
homing_vel = Vector3(move_toward(homing_vel.x, want_v.x, axy), move_toward(homing_vel.y, want_v.y, axy),
        move_toward(homing_vel.z, want_v.z, az))
position += Vector2(homing_vel.x, homing_vel.y) * ticks
z += homing_vel.z * ticks
```

`MatchController.submarine_present` (the music's Sub line) is now simply `edge_guard != null`. `EdgeGuardView3D` draws `shown_frame()` on the quad. Checks: the engine's `tests/edge_guard_check.gd` (state machine, homing, a whole match on the synthetic pack) and `tools/tests/edge_guard_pack_check.gd` (the real pack: Heli only, 25 real frames, guard created at once, rocket launched at tick 521, Heli killed at 718); importer parity still passes (2,676 files). Screenshots (`RF_DEBUG_OFFMAP`, `RF_DEBUG_CAMERA_FREE=1`) show the sub rising and holding at its loop frames with its wake.

## The leftovers (issue #69), traced and built

**The rocket's team index never matters.** `FUN_0040c460`, the damage function every shell reaches through the vehicle class's `+0x3c` callback, takes the vehicle, the shooter object and the damage; it subtracts the armour, reduces the hit points and (if any are left) calls the record's `+0x238` hit-reaction callback. It reads no team anywhere. The only such callback is the Heli's `FUN_0040e830`, which on a hit that does not kill shoves the Heli along the shooter's heading (`obj+0x4c` of the object it is passed) and randomises its spin; a 400-damage rocket always kills, so it never runs for this shot. The index `0` the launch passes only selects the **art variant** of the rocket's team-coloured trail (flag 8 part, cel 1077 + team), hence `p.team = "tan"` in the port.

**Nothing can hit the submarine.** Collision tests go through `FUN_0041e4c0`, which returns 0 at once when either shape pointer is null (`if (param_3 == 0 || param_6 == 0) return 0`), and the shape of an object is `*(*(obj + 0x3c) + 8)`, i.e. field `+8` of its draw descriptor; for the submarine that is `0x44ebe0`, which holds 0. (`FUN_0042bd40` also starts with "no shape: no test" for the mover's own side.) So shells, rockets and vehicles pass through it, and the Death Missle's explicit "ignore class `0xf`" in `FUN_00415420` is only a second guard. The port needs nothing: the guard is in no hit-test list.

**The launch sound is `LargeMissle` = `Sound/Missile.SDT`** (descriptor `0x44b5f8`, index 5 of the master table): priority 180 falling to 140 after 20 ticks, level `0x1555` (-3.8 dB), pitch `-31942` (about half the sample rate, a 16.16 fraction), no completion callback, so a one-shot. It is the rocket record's `+0x18`, enqueued by the rocket's own init (`FUN_004148f0`: `FUN_004232d0(1, record+0x18, obj, 0)`). Now a row in `sound_cues.json` (extractor run for its level and pitch) and `launch_sound` in the guard table; `MatchController._launch_guard_rocket` requests it on the player's vehicle like the other cues (flat, as every cue in the port is). Only this record's `+0x18` was read; other projectile types' sounds are separate.

**The smoke** is `FUN_0042e080(0, x, y, z, 0x445238, 0)`, which creates an "Expl" object (class `0xb`, descriptor `0x44bb70`; update `FUN_0042dbe0`, document 50) of record `0x445238` (cel 1529, duration 17); the caller then writes `rand(0x1555) + 0x2aaa` to the object's `+0x68`, which `FUN_0042dbe0` adds to its clock (`+0x64`) every tick: that overrides the record's own rate of `0x2aaa`, so each puff animates between a sixth and a quarter of a frame a tick and lives 68 to 102 ticks. A puff is made on every tick the rocket's pitch is still turning toward the target (`FUN_004319e0` returned false) and on a random 1 in 4 of the others, at x and y plus `rand(4)` whole units and 5 units above the rocket.

```c
iVar7 = FUN_0042e080(0, rand(4)*0x10000 + x, rand(4)*0x10000 + y, z + 0x50000, 0x445238, 0);
if (iVar7 != 0) *(uint *)(iVar7 + 0x68) = rand(0x1555) + 0x2aaa;
```
```gdscript
# Projectile._homing_step
if pitch_turning or randi() % 4 == 1:
    puff.emit(position + Vector2(randi() % 4, randi() % 4), z + 5.0, (0x2aaa + randi() % 0x1555) / 65536.0)
# terrain_view_3d -> ExplosionEffect3D.spawn_puff(..., at, height, rate): the record with its rate replaced, lifted to `height`
```

**The camera does not clamp, and the original draws past the edge.** The camera rig `FUN_00416300` (the object `FUN_004161e0` creates per player) copies the tracked object's `+0x40/+0x44/+0x48` into the view every tick, with no limit. The terrain drawer `FUN_00408d60` walks the cells of the view and, for any cell outside 0..127, uses a null cell and the default tile record `DAT_0044964c + 0x88` (index 2, `terrain.ground.water_open.02`); it also draws every object in the **off-map cell's object list** (`PTR_DAT_00449644`'s list, `0x409230`) with the same call it uses for ordinary cells. That list is where a vehicle and the submarine sit while they are off the map. So in the original the view follows the Heli out over open sea and the submarine is seen. The port had clamped the camera at the edge since document 28 (a port placeholder taken from the 2D scene's `Camera2D` limits) and showed a flat sand colour past it. Now: `terrain/tileset.json` has `off_map: {art: 2, margin_tiles: 12}`; `TerrainTileRenderer` bakes that tile around the map (the node is shifted by the margin so map tiles keep their coordinates), the ground plane and its texture are that much larger, and the camera's clamp is widened by the same margin (`_camera_target_position`). The margin (12 tiles, 384 units) is a **port choice** (a texture 4864 units square instead of 4096); the tile and the "no clamp" are traced. Past the margin the camera stops and the sand backdrop shows, as before.

**Still not done:** the sound plays flat at the rocket's level like every other cue (positional volume is untraced, document 82); the guard watches the one player vehicle while the original scans two player slots (two-player mode is not built).

## Not traced

- **The `+0x64 <= now + 0x3c` guard** (always true in the code found), and the two `+0x20` raw offsets on the teleport (they look like noise rather than a design).
- **The sub-frame order of the dive's jump to frame 15** is read straight from the arithmetic (`0xeffff`, `0x50001`); I did not verify it against footage (the reference video has no off-map excursion).
- **That any level lets a ground vehicle reach the off-map cell.** The check is in the Heli's code only; I did not trace the edge tiles, so "ground vehicles cannot get there" is a reading of the Jeep/Tank records and of the passability tables ([document 94](94-worked-example-terrain-passability-and-the-jeeps-road-following)), not a proof.

## Follow-up: the submarine's size, and water without an edge

**Is the submarine really that big?** Checked again against the code, yes. The corner array at `0x44eb88` holds `+-0x400000 / +-0x200000 / +-0x100000` (+-64, +-32, +-16 units), so the quad is 128 x 64 units, four map tiles by two, for a 64 x 32 pixel sprite. Nothing scales it: `FUN_0041b250` (the draw callback's tail, `0x434ab0` calls it) rotates the corners by the view matrix and hands them to `FUN_0041b2b0`, and the object-list walker `FUN_0041afb0` reads the descriptor's `+0x14/+0x18` as a screen offset, `+0x1c` as a z offset and `+0x20` as a depth-sort bias (the sub's `-40.0` sorts it behind other objects); none is a scale. Compare the Tank hull, 24 units wide for a 64 pixel sprite. So the sub's art is stretched to about half the pixel density of the ground (0.5 px a unit against 1), which is why its pixels look chunky. At the original's 320 x 240 picture it covers about 40% of the width. The port's view is also tighter than the original's (issue #82, "original world scale"), which makes it look larger still. Not traced: any footage of it (the reference video has no off-map excursion), so the on-screen size is "what the descriptor says".

**Water past the baked border.** The port baked 12 tiles of the off-map tile and stopped the camera there. The original has no edge: `FUN_00408d60` draws the default tile for every cell of the view outside the map and the camera never clamps. Now four strips of the same tile (texture repeat, on the 32 unit grid) reach 16384 units past the border, and the camera clamp is widened to match (`TerrainView3D._build_open_water`, `_camera_reach_px`). The extent is a **port choice**: the original's coordinates are unbounded until they overflow.

**The size, traced further (issue [#88](https://github.com/alexdia25/openfire/issues/88)).** The draw descriptor's `+0xc` is 32.0 for the submarine, which looked like a hint that its half-extent is 32 (a 64 x 32 quad). It is not: the Tank, Jeep and MSV hull descriptors (`0x43ea18`, `0x43fd78`, `0x43f358`) all hold the same `0xc0000` = 12.0 although their corners reach 16, 36 and 26 units, and the Heli (`0x440b70`) holds 30.6 against a 31.0 rotor span. It is some per-object radius, not read by the draw path (`FUN_0041afb0`, `FUN_0041b250`, `FUN_0041b430` never touch it), and says nothing about the drawn size. The trace therefore stays: **the original draws the submarine on a 128 x 64 unit quad**, and the on-screen size is a reading of the descriptor, not seen in footage.

The user found that too big, so the port draws it at `quad_scale` 0.35 (`world/edge_guard.json`, `EdgeGuardView3D`): a **port choice**, one number to change (1.0 is the traced size).
