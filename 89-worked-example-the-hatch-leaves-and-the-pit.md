# 89. Worked example: yes, the hatch opens: two leaves slide apart, and the pad is a pit model with a swoop-in camera

> **Update ([document 171](171-deterministic-sim-16-height-and-water)):** the rise (`FUN_0042ef20`) releases the vehicle on the tick **after** its height reaches 0 (the test `-1 < z` comes before the step). The port released it on the same tick; since stage S6.1 it is a tick later, and the leaf offsets are integers (`0x50000 + n * 0x4ccc` while `n * 0x4ccc < 0x120000`).

**Question:** the user, after document 81's sink, said "I don't see hatch doors opening or anything, I suspect we will need that", and later "I do think the hatch door opens, as we can see in footage." Document 81 left a lead: `FUN_0042ee50` calls
`FUN_004161e0` / `FUN_00416300`. Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

**A correction to this document's own first version.** The first version of this document (same day) concluded "no door animation exists; the pad just becomes a hole". That was wrong. It rested on one thing: the only writers of the tile's art id. It never read the lift
object's *drawing* code, and it had not looked at the footage. The user was right. What follows is the corrected trace; Steps 1-2 are still true, Step 3 and 4 are the part that was missing.

## Step 1: the footage (reference video, undock at the start of level 1)

Frames from the user's recording (`Silent Software - Return Fire - 1996 [63fXImW5szI].mkv`, sampled locally, never committed) right after the hangar screen's fade-out show, in order: the game view opens on a **tiny, distant pad and the camera swoops in** (the pad grows about
four times while the panel's gauges fill); the vehicle sits inside the pad on a stepped grey platform in a brown pit, its **lid open**, hazard-stripe border and rim around it; it rises and drives off; the pad is left showing the **closed lid**: two grey plates with a
centre seam and a clasp (the art of cel 90/91). The video has four hangar screens (game start, level 2 start, and two respawns after a death, each with the skull before it) and **no docking**, so the lowering itself was not seen in this footage.

## Step 2: the "lead" is a camera rig (this is the swoop-in)

`FUN_0042ee50` (decompiled, `DecompileMany.java 0x42ee50 0x42ef00`) is the first handler of the undock/lift object (class table `0x44db40`, slot `+0x1c`; the dock class `0x44db90` has `0x42efc0` there):

```c
FUN_004161e0(obj->player, 0, obj, 0xa0000 /*10.0*/, 0x400000, 0xfa0000 /*250.0*/, 0, NULL);
FUN_00416100(obj->player, &obj->pos, 0xfa0000 /*250.0*/, 0x400000);
obj->handler = &LAB_0042eea0;
```

`FUN_00416100` (decompiled) writes `x, y, z` and one more value into **the player's camera struct** (`0x48b5cc + player * 0x24c`). `FUN_004161e0` (`DisasmForce.java 0x4161e0 0x416340`) takes a slot from the table at `0x458ad0` (`0x60` bytes each), copies a template from
`0x448e90`, stores the target object (`+0x14`) and registers itself with `FUN_00429670` in the camera struct (`0x48b618 + player * 0x24c`) with a priority-comparison callback `0x4160a0`; its handler `FUN_00416300` copies the target's position into the camera struct's
`+0x12c / +0x130 / +0x128` and `+0x134`, `+0x144` every tick. **So this pair is a camera rig ("follow this object from height 250"), and it is what produces the swoop-in seen in Step 1** (the numbers 10.0, 24.0 / 64.0, 250.0 are its parameters; how they map to the visible zoom is
**untraced**). It is also why document 65 found the same pair near the flag: the flag capture uses a camera rig too.

## Step 3: the life cycle of the tile and the lift object

Only two instructions in the code range write `| 0x5c` into a tile's art (`FindDispOps.java 0x401000 0x437000 "0x5c"`; the other hits are `CMP`s against the path separator `\` = `0x5c` in string code): `0x42f225` in `FUN_0042f110` (the dock, document 77) and `0x42ef0a`, in the
undock object's second handler (`DisasmForce.java 0x42eea0 0x42efc0`):

```
0042eef0  CMP [EAX+0x70],0          ; the "held" flag: the confirm script releases it (document 78, routine 0x417990)
0042eefb  JZ  go                    ;   still held: return 0 and wait
0042ef01  MOV ECX,[EAX+0x1c]        ; the pad tile
0042ef07  AND EDX,0xffffffdc        ; clear bits 0-1 and 5
0042ef0a  OR  EDX,0x5c              ; art = 92 (the pit's surround)
0042ef0f  MOV [EAX+0x48],0xffe00000 ; z = -32
0042ef16  MOV [EAX+0x18],0x42ef20

0042ef20  z = [ESI+0x48]; if (z >= 0) { handler = 0; return 1; }
0042ef3d  z += dt * 19660           ; multiply chain 9, 27, 109, 437, 3933, 3932, 19660 = 0x4CCC, 0.3 units a tick
          if (z > 0) z = 0;         ; return 1
```

`FUN_0042ec50` (decompiled), the update both lift classes share, calls the handler; a handler answer of **1 adds `dt` to `+0x68`** (the object's age); when the handler is 0 it clears class-10 objects within 20 units, delivers a class-12 flag touching the pad, removes class-0x11
objects in range, then restores the tile (`(0x5b - (team == 0))`, art 90 / 91), creates the real vehicle (`FUN_0040b1c0`) and removes itself. So on **undock**: hold, release, the object rises from -32 to 0 at 0.3 a tick (about **107 ticks**), the tile is art 92 throughout, then
the pad art returns. (Document 77 said the vehicle "appears in one step"; it does not.) On **dock** (`FUN_0042f110`) the tile goes to art 92 at once and the dock object sinks.

The lift object's handlers in order. `FUN_0042ec50` runs each tick and calls whichever handler is current:

![The undock lift object's handlers: 0x42ee50 starts the camera rig, 0x42eea0 waits for the hold to be released, 0x42ef20 rises from -32 to 0, then FUN_0042ec50's tail clears the pad, restores the art and creates the vehicle](images/089-lift-handlers.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  C(["FUN_0040b510: the confirm creates<br/>the lift object (class 0x44db40)"]) --> H1
  H1["0x42ee50<br/>camera rig on the object, height 250<br/>(FUN_004161e0 / FUN_00416100: the swoop-in)"] --> H2
  H2{"0x42eea0<br/>held flag +0x70 set?"} -- "yes: return 0, wait" --> H2
  H2 -- "released by the confirm script<br/>(routine 0x417990)" --> OPEN["tile art = 0x5c (92, the pit surround)<br/>z = -32"]
  OPEN --> H3["0x42ef20, every tick<br/>z += 19660 * dt (0.3 units a tick)<br/>handler answers 1: age +0x68 += dt"]
  H3 -- "z below 0" --> H3
  H3 -- "z reaches 0: handler = 0" --> T
  T["FUN_0042ec50's tail<br/>clear class-10 objects within 20 units<br/>deliver a class-12 flag on the pad<br/>remove class-0x11 objects in range"] --> R["tile art = 0x5b - (team == 0)<br/>(90 / 91, the closed lid)"]
  R --> V(["FUN_0040b1c0 creates the real vehicle<br/>the lift object removes itself"])
```

</details>

The leaves are drawn from the same age: each sits `0.3 * age + 5` units from the centre (`19660 * age + 0x50000` in
16.16), and they are not drawn once `0.3 * age` reaches 18 units (`0x120000`).

## Step 4: what the object draws, and the leaves (the part the first version missed)

The class's drawing descriptor is `0x44dab0` (class table slot `+0x14`), and its `+4` pointer chains descriptors: `0x44dab0` (draw callback `0x42ebb0`) -> `0x44d8f8` (`0x42eae0`) -> `0x44d890` (`0x42ea10`). `DumpDwords.java` on the tables and `DisasmForce.java 0x42e9c0 0x42ec50`:

- **`0x44dab0`, the pit**: 12 corners at `0x44d940` = a 28 x 28 shaft (x, y = +-14) from z = 0 down to **-31**, and 5 parts (`0x44d9d0`): cels `0x33b`, `0x33c`, `0x33a`, `0x33a` (827, 828, 826, 826: four wall panels, drawn darker with depth: 826 lightest, 828 darkest) and `0x33f` (831, a 32 x 4 hazard strip on the front edge at y -15..-12).
- **`0x44d8f8`, the vehicle**: draw callback `0x42eae0` copies the model descriptor stored at `obj + 0x60` (from the create call) and draws it at `obj + 0x40/0x44/0x48` (+ the small offsets `+0x58/+0x59`); its own one-part table (`0x44d8d8`) is **cel `0x33d`**, flag 8 (team variant): cel 829 tan / 830 green, a 32 x 30 plate with the central seam and clasp.
- **`0x44d890`, the leaves** (callback `0x42ea10`), decoded:

```
0042ea16  ESI = draw object;  EAX = [ [ESI+0x2c] + 0x68 ]          ; the object's +0x68 ("age")
0042ea21..0042ea32  the chain 9, 27, 109, 437, 3933, 3932, 19660    ; EBX = 19660 * age  =  0.3 * age  (16.16)
0042ea35  CMP EBX,0x120000 ; JGE skip                              ; offset >= 18.0: draw no leaves
0042ea3d  EDI = [ESI+0x10]                                         ; the draw object's x
          [ESI+0x10] = EDI - EBX - 0x50000 ; parts = 0x44d830 ; FUN_0041b250   ; LEFT leaf, cel 0x336 (822/823)
          [ESI+0x10] = EDI + EBX + 0x50000 ; parts = 0x44d850 ; FUN_0041b250   ; RIGHT leaf, cel 0x338 (824/825)
          [ESI+0x10] = EDI                 ; parts = 0x44d870 ; FUN_0041b250   ; centre strip, cel 0x33f
```

The corner sets for the leaves (`0x44d7d0`) are a 16 x 31 rectangle (x -8..8, y -15..16): **each leaf is half of the lid**. Cels 822-825 (16 x 32) are exactly those halves, and looking at them shows the two interlocking clasp halves and the brown / green floor: tan left 822, green left 823, tan right 824,
green right 825. **The registry had them as `marker.rescue_cross.80-83`; fixed** (see "Applied"). So, in words: **the two leaves are drawn `0.3 * age + 5` units to each side of the centre, and are not drawn at all once `0.3 * age >= 18`, i.e. `age >= 60` ticks.**

What `age` (`+0x68`) is differs by class, and that is what decides the direction:

- **Undock** (`0x44db40`): `+0x68` starts at 0 (`0x42ebf0`, the create routine, stores 0) and counts **up** by `dt` whenever a handler answers 1: the rising handler `0x42ef20` does. So the leaves start **closed** (offset 5), **slide apart** for 60 ticks, then vanish (fully retracted) while the vehicle keeps rising for another ~47 ticks. This matches the footage.
- **Dock** (`0x44db90`): `FUN_0042f110` sets `+0x68 = 0x46 = 70`, the sink handlers (`0x42efc0`, `0x42f0a0`, all answer 0, so the update never adds to it) **count it down** to 0. So the leaves are **not drawn for the first 10 ticks** (`0.3 * age >= 18`: retracted, the pit is open), then **slide together** from 23 to 5 units over the last 60 ticks of the 70, and stay closed over the vehicle while it finishes sinking. This is **read from the code, not seen in the footage** (there is no docking in it).

## Step 5: the tile's border is drawn again over the whole mechanism (found after the user said the leaves must be covered by the border)

The port first drew the leaves above the ground, so the leaves overlapped the hazard border of tile 92. The original does the opposite, and the code says how. The drawing routines do not paint anything: `FUN_0041b250` -> `FUN_0041b2b0` -> `FUN_00436fb0` -> `FUN_00419820` copy a 0x44-byte cel record into a draw list (`FUN_00413c90`, the list is `DAT_0048c318`) in the order they are called, and the list is flushed to the renderer in that order (`FUN_0041d510`; a painter's order; the projection `FUN_00413d00` only maps corners). So order of calls is order of paint. Two callbacks of the chain use that.

The pit's callback `0x42ebb0` (the first of the chain) **saves a copy of the last record queued** (`DAT_0048c314`; that it is the pad tile is inferred, not read: the lift object is queued straight after its own tile, and the re-queue is what puts the border on top in the screenshots) before it draws the walls:

```
0042ebb0  CMP dword ptr [0x0048c314],0x0     ; is there a last-queued record?
0042ebbc  JZ  0x0042ebd0
0042ebbe  MOV EDI,0x458e40                   ; copy 0x11 dwords of it ...
0042ebc3  MOV ESI,dword ptr [0x0048c314]     ; ... to the buffer at 0x458e40
0042ebc9  MOV ECX,0x11
0042ebce  MOVSD.REP ES:EDI,ESI
0042ebd8  CALL 0x0041b250                    ; then draw the pit (walls, strip)
```

and the leaf callback `0x42ea10` (the last of the chain) **queues that copy again after everything else**, whether or not the leaves were drawn (the `JGE` for "leaves hidden" jumps to it):

```
0042ea35  CMP EBX,0x120000 ; JGE 0x0042eab3     ; leaves hidden -> skip to the re-queue
  ...        the two leaves, each with FUN_0041b250 (descriptors 0x44d830 cel 0x336, 0x44d850 cel 0x338)
0042ea8c  MOV [0x0044d8c8],0x44d870              ; then a THIRD draw at the centre: cel 0x33f (the hazard strip)
0042ea96  MOV [0x0044d8c0],0x44d800              ;   with its own corner table 0x44d800 = (-16,-15) (16,-15) (16,-12) (-16,-12)
0042eaa1  CALL 0x0041b250
0042eab3  CMP dword ptr [0x00458e48],0x0         ; a saved record?
0042eabc  PUSH 0x458e40 ; CALL 0x00413c90        ; queue the saved tile again -- over the walls, plate, leaves and strip
0042eac6  MOV dword ptr [0x00458e48],0x0
```

So the paint order is: pad tile (art 92) -> pit walls and the pit's own strip -> the plate under the vehicle -> the leaves -> a second strip over the leaves -> **the pad tile again**. The tile's art is opaque only in its border (`structure.hangar_pit_surround`, an alpha dump: 2 pixels on the west, east and south, open on the north, transparent centre), so the border covers everything that reaches it and the centre shows the mechanism. That is exactly "the leaves are covered by the yellow and black border", and it also explains why nothing shows outside the tile from the leaves' edge: a leaf that slides towards x = +-16 disappears under the border.

In the port the painter's order becomes depth layers just under the ground plane (`game/hangar_pit_3d.gd`; the ground plane's hole is the transparent centre of art 92, the border is opaque ground):

```gdscript
const STRIP_OVER_Y := -0.1     ## the second strip, over the leaves
const LEAF_Y := -0.2
const PLATE_MAX_Y := -0.3      ## the plate, never higher than this (it is at the object's height, which reaches 0)
const STRIP_Y := -0.4          ## the pit's own strip (part 4 of 0x44dab0's parts), under the plate
...
_strip_over = _quad("structure.hangar_hazard_strip.01", _rect(-16, -15, 16, -12, STRIP_OVER_Y))   # 0x42ea10's third draw
...
_strip_over.visible = off >= 0.0                    # drawn only while the leaves are
_plate.position.y = minf(mc.vehicle.z + 0.05, PLATE_MAX_Y)
```

The order is the original's; the 0.1 spacing is the port's. Checked with screenshots of the real scene at four moments of the undock (the pit before the leaves part, the leaves half open, the leaves gone, the vehicle on the plate): the border is complete all round and nothing overlaps it. **Not traced:** the neighbouring tiles. A leaf reaching x = 31 would, in the original, be queued before the tile's east neighbour if the tile loop goes row by row; whether the neighbour then covers it or the leaf shows on the west neighbour is not read, and the port hides it under the ground on both sides (the user's direction).

## Applied in the port

**Tile 92 is not blank (a correction found while building this).** The registry called it `terrain.ground.blank.b`, "fully transparent"; extracting its pixels shows **168 opaque pixels: a yellow-and-black hazard border down the left and right edges and along the bottom, with a transparent centre** (the top edge is the lift object's own strip, cel 831). That is the pit's surround, and it is why the footage shows a hazard border around the open pit. Renamed `structure.hangar_pit_surround` (registry and `AUDIT11`).
Cels 822-831 were renamed too (Step 4). The pack was rebuilt with `tools/build_pack.py`.

The port now does the pit, the lid and the rise (checked by `tools/tests/pad_hatch_check.gd` and screenshots of the real scene against the footage); every number is the traced one:

```gdscript
# game/match_controller.gd -- the pad tile and the lift object's age (FUN_0042f110 0x42f225, 0x42ef0a, FUN_0042ec50)
const PAD_HOLE_ART := 0x5c
func _set_pad_open(open: bool) -> void:
	pad_open = open
	var t := _tile_of(_pad_centre)
	level.set_art_id(t.x, t.y, PAD_HOLE_ART if open else HOME_ART_BASE + vehicle.player_index())   # 0x5c / 0x5b - (team == 0)
	pad_art_changed.emit(t)

# dock: _do_dock() sets pad_age = 70 and opens the pad; the sink branch of _update_dock() mirrors the counted-down timer
pad_age = _dock_timer

# undock: when the confirm script ends, the hold is released (0x42eef0) and the object rises (0x42ef20)
func _begin_pad_rise() -> void:
	_set_pad_open(true)
	pad_age = 0.0
	pad_rising = true
	vehicle.z = PAD_RISE_START                                    # 0xffe00000 = -32
# in _update_dock():
if pad_rising:
	vehicle.z = minf(vehicle.z + DOCK_SINK_RATE * ticks, 0.0)      # z += 19660 * dt
	pad_age += ticks                                              # FUN_0042ec50: +0x68 += dt when the handler answers 1
	if vehicle.z >= 0.0:
		pad_rising = false
		vehicle.frozen = false
		_set_pad_open(false)                                      # the destructor path restores art 90 / 91

# FUN_0042ea10's leaf offset: EBX = 19660 * age; skip when EBX >= 0x120000; leaves at EDI -/+ (EBX + 0x50000)
func pad_leaf_offset() -> float:
	if not pad_open:
		return -1.0
	var off := DOCK_SINK_RATE * pad_age
	return -1.0 if off >= PAD_LEAF_HIDE else off + PAD_LEAF_START
```

`game/hangar_pit_3d.gd` draws the pit (the four walls, the strip, the plate at the object's height, the two leaves at `+-pad_leaf_offset()`, the second strip; in the painter's order of Step 5, under the ground plane) from sprite ids; `TerrainTileRenderer` gives every tile except the pit surround an opaque underlay so the ground texture, now baked on a transparent viewport with an alpha-scissor material, has a real hole only there (`HOLE_SPRITE_ID`); `terrain_view_3d.gd` redraws the ground on `pad_art_changed`.
Measured: the leaves appear at tick 10 at offset 23 and reach 5 at tick 70 while docking; on undock they start at 5, are hidden from tick 60, and the rise takes 106 ticks.

## Addendum: this sequence now plays at match start too, not only mid-game (issue #63)

Step 1's own footage caption says it plainly and it had gone unapplied: "the video has four hangar screens (game start, level 2 start, and two respawns after a death)" -- the port only ever wired this whole sequence (hangar choice -> hatch opens -> rise -> camera
swoop) into death respawns and the port-only quick-swap key, and spawned the very first vehicle of a match already alive, stocked and sitting in the open. `MatchController._spawn_vehicle_and_enemies()` now starts the vehicle parked under a closed pad and opens
the same hangar `_finish_player_death()` does, so the existing `_update_dock()` state machine (this document, document 90) plays out identically at match start -- no new mechanism, the existing one was simply never called from there. Per-pack opt-out:
`manifest.json`'s `"spawn_through_hangar": false`, for a game with no hangar of its own ([openfire-engine@9602118](https://github.com/alexdia25/openfire-engine/commit/9602118a437fed5f0ca0901ef2127e41f3360d9e)).

## The pit's object space and height (issue #34)

Two reads settle the port's two choices. **Object space:** the pit's callback `0x42ebb0` and the leaves' `0x42ea10` call `FUN_0041b250`, which transforms the descriptor's corners with the view matrix alone (`FUN_00410c60(buffer, corners, drawobj_view + 0x3c, count)`); the routine that turns a part by the object's heading is `FUN_0041b430` (the Tank's hull, document 104), which builds `DAT_0048a4b0 + (heading >> 16) * 9` first. The lift object's 180 degree heading is therefore never applied to the pit or the leaves: their space is the world's axes. **Height:** `FUN_0041afb0` (the routine that turns an object into a draw object) sets the draw object's z with

```
if (descriptor[+0x10] & 0x10) drawobj[+0x18] = 0;                 // flag 0x10: ignore the object's height
else                          drawobj[+0x18] = position.z + descriptor[+0x1c];
```

and the descriptor dumps (`DumpDwords.java 0x44dab0 18`, `0x44d8f8`, `0x44d890`) read `+0x10` = `0x10` for the pit and for the leaves and `0` for the vehicle's plate: the walls and the leaves stay at the ground and only the plate rises and sinks with the object, which is what `HangarPit3D` does:

```gdscript
_plate.position.y = minf(mc.vehicle.z + 0.05, PLATE_MAX_Y)   # the plate follows the object's z; the walls and leaves are built once at fixed y
```

(The leaves' x shift is applied to the draw object's `+0x10` after the view rotation, which for this camera, a pitch about the x axis, is world x.)

**The neighbouring tiles (footage, not code).** The leaves reach 26 units from the centre at their widest, 10 beyond the tile's half width, so the question was whether they show on the east or west neighbour. The level 2 start in the reference footage (about 191.5 to 192.3 s, ten frames a second, cropped to the pad) shows the lid's two leaves sliding apart and vanishing under the pit's hazard border on both sides, with plain sand outside the square in every frame. So they show on neither neighbour, which is what the port does (they sit under the ground plane; only the hole in tile 92 shows them). The static trace did not explain it: the world loop (`FUN_00408d60`) walks the cells row by row and hands each cell's objects to `FUN_0041afb0`, which inserts them in a depth-sorted list that `FUN_0041b860` draws after the tile pass, so by that reading a leaf would show over the sand; something else (the border's re-queue, whose "last queued record" was inferred, not read) hides it. The behaviour is confirmed, the mechanism is not.

## Not done / untraced

- **The camera swoop-in** of Step 2 is now traced and built: [document 90](90-worked-example-the-camera-swoop-in).
- ~~Port choices, untraced: the pit's object space; whether the walls follow the object's height~~ traced, see "The pit's object space and height" below (the port's choices were right). The neighbouring tiles: settled by the footage, below.
- **The dock direction** (leaves closing over the sinking vehicle) is read from code and reproduced, but there is no docking in the reference footage to compare against.
- ~~What `[0x458e38]` (set when the pad is cleared of class-10 objects) changes;~~ traced in [document 99](99-worked-example-the-flag-leftovers-and-the-pad-clearing): the lift's update destroys mines at the pad, returns or captures a flag lying by it; the other `FUN_004161e0` callers; the unknown fields of the chain descriptors and the table at `0x44da70`.
- Pre-existing, not from this work: the confirm script logs `Condition "p_position > length"` once (a sound-side error, present before these changes).

**Next:** [the next-steps doc](NEXT_STEPS).
