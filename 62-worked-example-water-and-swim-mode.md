# 62. Worked example: water, sinking, and the Jeep's swim mode

> **Update ([document 171](171-deterministic-sim-16-height-and-water)):** the water handler runs at the **end** of `FUN_0040b980` (`0x40c029`), after the drive, the move, the dock test and the buttons, and it takes the class there, where the vehicle is after its move. The drive's speed caps read the class from the end of the last tick. The swim toggle asks `FUN_0042f280` itself. The port ran the handler first; since stage S6.1 it runs it last, on integers.

**Question:** what does the original do when a vehicle is over water, and what is the Jeep's second button for?
Earlier documents met the pieces without tracing them: the "in water" speed caps (document 45), deep-water sinking
(document 47), the mine's deep-water refusal (document 60), the missile's water landing (document 61). This document
traces the rule they all call. Field names and scripts are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## Step 1: what is "in water"?

The Jeep's second button handler `FUN_0040dfe0` (record `+0x180`) begins with `FUN_0042f280(obj)`; the vehicle's
per-tick code stores the same answer in state `+0x70` (`0x40c038`). Its decompile is a chain of tests on the terrain
tile under the object (art id = tile word `& 0x7f`, coastal decoration id = `(word & 0x3f80) >> 7`):

```
if height > 1.0                      -> 0   (in the air)
if art > 0x33 or coastal 0x4a/0x4b   -> 0   (land, and the pavement pieces)
art 1 -> 1     art 2 -> 2     art < 4 -> 0
art < 0x18   (shore pieces 4-23)     -> shape test (below)
art < 0x28                           -> 1
art 0x28-0x33                        -> the object's point in a box around the tile centre ? 1 : 2
```

So **0 is land, 1 shallow, 2 deep**. The terrain names agree (document 44: cels 1, 2 and 24-51 are open water, 4-23 the
sand/water coast pieces). `FUN_0042f410` is the same test for a bare point (used for mines).

**The shore pieces** use a table at `0x44de10 + art * 8` (`DumpDwords.java 0x44de10 52`): a flag byte, a rotation byte and a
shape pointer. The shapes (`0x44dc70`, `0x44dcf0`, `0x44dd70`, `0x44ddf0`) are polygons of 5-6 corners in tile
coordinates (dumped from `0x44dc28`, `0x44dcb0`, `0x44dd30`, `0x44ddb0`); the rotation byte is in steps of 5.625 degrees, so
`0x10` is a quarter turn. The vehicle's own shape is tested against the polygon at the tile centre with `FUN_0041e060` (the
geometry test of document 53, no layer or height check): **with the flag set an overlap means shallow, with it clear NO
overlap means shallow**, otherwise land. The boxes for arts `0x28-0x33` are at `0x44ded0 + (art - 0x28) * 0x10` (x0, y0,
x1, y1 from the tile centre; a point-in-box test `FUN_0041d5b0`). Everything is in `tools/data/water_tables.json` (script
`extract_water_tables.py`) and `game/water.gd` implements the chain.

*In the port* the chain is `Water.class_at` (engine, `game/water.gd`), one function for both `FUN_0042f280` (with the
object's shape) and `FUN_0042f410` (a bare point):

```gdscript
# game/water.gd
static func class_at(level: LevelData, pack: Pack, pos: Vector2, poly: PackedVector2Array = PackedVector2Array(),
		z: float = 0.0) -> int:
	if z > 1.0:
		return 0                                       # in the air
	...
	var art := level.get_art_id(tx, ty) & 0x7F
	var coastal := level.get_coastal_id(tx, ty)
	if art > 0x33 or coastal == 0x4A or coastal == 0x4B:
		return 0                                       # land, and the pavement pieces
	if art == 1:
		return 1
	if art == 2:
		return 2
	if art < 4:
		return 0
	var centre := (Vector2(tx, ty) + Vector2(0.5, 0.5)) * tsz
	var tables: Dictionary = pack.water_tables
	if art < 0x18:                                     # shore pieces: the table at 0x44de10
		var e: Dictionary = tables.get("coast", {}).get(str(art), {})
		...
		var shape := _shape_polygon(tables["shapes"][e["shape"]], centre, float(e["rot_steps"]) * 5.625 - 90.0)
		var overlap: bool
		if poly.is_empty():
			overlap = Geometry2D.is_point_in_polygon(pos, shape)
		else:
			overlap = Collision.polygons_hit(poly, shape)   # FUN_0041e060
		var flag := int(e["flag"]) != 0
		if overlap and flag:
			return 1
		if not overlap and not flag:
			return 1
		return 0
	if art < 0x28:
		return 1
	var b: Array = tables.get("boxes", {}).get(str(art), [])   # 0x44ded0 + (art - 0x28) * 0x10
	...
	return 1 if (d.x >= b[0] and d.x <= b[2] and d.y >= b[1] and d.y <= b[3]) else 2
```

## Step 2: sinking (`FUN_0040cef0`, `FUN_0040cf90`, `FUN_0040d150`)

The vehicle's water handler (state `+0x44`, copied from record `+0x4c`) is one of three functions that hand over to each
other. Decompiled:

- **`0x40cef0` (dry):** deep water (2) and not a Jeep in swim mode (`record[0] == 1 && state+0x84 == 1.0`) -> switch to the
  sinking handler and the sinking descriptor (`record+0x154`). In any water, moving faster than half the water-scaled top
  speed -> the wading handler and descriptor (`record+0x14c`).
- **`0x40cf90` (sinking):** on land (0) -> back to dry, height 0. In shallow water, or a swimming Jeep -> the height rises
  0.4 a tick (`0x6666`) back to 0. **In deep water the height falls 0.4 a tick; when `z >> 16 <= -(depth >> 16)` the
  vehicle is destroyed** (`FUN_0042c4d0`) and record `0x444ee8` plays at its position.
- **`0x40d150` (wading):** a splash counter (`+0x48` grows 0.2 a tick); cosmetic.

The depth is record `+0x158`: **Tank 14, Jeep 13, MSV 14, Heli 14** (`0xe0000`, `0xd0000`, ...). So a vehicle that drives into
deep water is gone after about 35 ticks (0.56 s), unless it turns back to shallows in time.

*In the port* the three handlers are one behaviour module, `game/vehicle_modules/hull_water.gd` (`sink_rate` 0.4, the
depth the definition's `stats.sink_depth`); the sinking part of its `update`:

```gdscript
# game/vehicle_modules/hull_water.gd, update()
if not v._sinking:
	if v.water_class == 2 and not swimming:          # 0x40cef0: deep, and not a swimming Jeep
		v._sinking = true
		...
if v.water_class == 0:                               # 0x40cf90: on land, back to dry at height 0
	v._sinking = false
	v.z = 0.0
elif v.water_class == 1 or swimming:                 # shallow, or a swimming Jeep: rise 0.4 a tick to 0
	v.z += f("sink_rate") * ticks
	...
else:                                                # deep: fall 0.4 a tick
	v.z -= f("sink_rate") * ticks
	if floorf(v.z) <= -floorf(v.sink_depth):         # z >> 16 <= -(depth >> 16): destroyed
		v.z = 1.0 - v.sink_depth
		v.alive = false
		v._sinking = false
		v.drowned.emit(v)
```

## Step 3: swim mode (`FUN_0040dfe0`) and its ramp (`FUN_0040d990`)

```c
if (button A pressed):
  cls = FUN_0042f280(obj)
  if (cls != 0 && state[+0x84] == 0)      { state[+0x84] = 1.0; return }   // enter swim mode in any water
  if (cls != 2 && state[+0x84] == 1.0)    { state[+0x84] = 0;   return }   // leave it, but not in deep water
```

The Jeep's per-tick state function `FUN_0040d990` (disassembled at `0x40d990`) first does:

```
0040d99c  MOV EDI,[ESI+0x80]      ; immersion
0040d9a2  MOV EDX,[ESI+0x84]      ; target (0 or 1.0)
0040d9a8  CMP EDI,EDX ; JZ done
0040d9af  AND [ESI+8],0xffffffe1  ; clear the accelerate, brake and turn bits
0040d9b8  OR  [ESI+8],1           ; set the friction bit
...       FUN_0042cdd0(EDI, EDX, dt*1092)  ; move immersion toward the target by 1092/65536 a tick
```

So the immersion (`+0x80`) takes about a second to reach 1.0, and **while it is changing the Jeep cannot accelerate
or turn**. The speed caps of document 45 come from `FUN_0040c390`: in any water 0.75 of the top speed; for a Jeep whose
immersion is 1.0, **0.25** in water and **0.01** on dry land (so it must leave swim mode). Which is why the mode exists: a
Jeep in swim mode is the only vehicle that can cross deep water (slowly).

*In the port* the toggle and the ramp are in the same module, and the speed caps in `Vehicle._terrain_speed_scale`:

```gdscript
# game/vehicle_modules/hull_water.gd
func toggle_swim(v: Vehicle) -> void:
	if not b("can_swim"):
		return
	if v.water_class != 0 and v.swim_target == 0.0:          # in any water, not yet swimming
		v.swim_target = 1.0
		v.sound_cue.emit("TireOut")
	elif v.water_class != 2 and v.swim_target == 1.0:        # leave it, but not in deep water
		v.swim_target = 0.0
		v.sound_cue.emit("TireIn")

# update(): FUN_0040d990's ramp, 1092/65536 a tick
if v.swim_amount != v.swim_target:
	v.swim_amount = move_toward(v.swim_amount, v.swim_target, f("swim_ramp") * ticks)

# game/vehicle.gd, _terrain_speed_scale() -- FUN_0040c390
if water_class != 0:
	return 0.25 if (_swims() and swim_amount >= 1.0) else 0.75
if _swims() and swim_amount >= 1.0:
	return 0x28f / 65536.0  # swim mode on dry land: nearly stuck
```

**Not applied:** `FUN_0040d990` also clears the accelerate, brake and turn bits and sets the friction bit while the
immersion is changing. The port does not, so a Jeep can still drive and turn during the second it takes to enter or
leave swim mode. `Vehicle`'s own comment on `swim_amount` says the lock is there. It has not been, since the first
version of this code. Issue [#126](https://github.com/alexdia25/openfire/issues/126).

## Step 4: the Jeep's own drive handler (`FUN_0040db80`)

Disassembled (`DisasmForce.java 0x40db80 0x40dd60`), it is the drive function of document 45 with these differences that
matter: **when a turn key is held and neither throttle key is, it acts as if accelerate were pressed** (`TEST BL,6 ... TEST BL,0x18
... OR EBX,2`, and it drops the friction bit), and the friction is skipped while turning. The rest (rates from record
`+0x168..0x178`, the terrain scale, the 22-bit heading step) is the same. It also smooths a tilt value (`state+0xe8/0xec`), which
is cosmetic and not modelled.

## Step 5: how a swimming Jeep is drawn (`FUN_00402fc0`)

The Jeep's draw callback (document 59) also reads the immersion. `index = min(whole(immersion * 8), 8)` picks a row of the table at
`0x43fb78` (9 rows of 6 dwords, dumped with `DumpDwords.java 0x43fb78 60`). The stores that use it, read from the disassembly
(`0x40301b-0x40305b`), write into the Jeep's corner array (corner base `0x43f6e8`, 12 bytes each): for example `[0x43f898] = -row[0]`
is corner 36's x (`(0x43f898 - 0x43f6e8) / 12 = 36`). Working through the eight addresses gives: corners 36-37 (the left wheel strip's top
edge) get x = -a and height c, corners 38-39 (its bottom edge) x = -d and height f, and the right strip (40-43) the mirror image, where
`(a, c, d, f)` are the row's fields 0, 2, 3, 5. **Row 0 is `(4.5, 8, 4.5, 0)`, exactly the static geometry of parts 9 and 10** (document 39), which
confirms the mapping. The later rows fold the strips inward at the top and out at the bottom (row 8: `(0.75, 1, 6.75, 1)`): the wheels splay
like a hull.

From index 4 (immersion 0.5) the callback also switches the descriptor to `0x43fcb8`, which has 48 corners instead of 44 and draw-order
lists that start with part 11 (`0x43fb58`: cel `0x81a` = 2074, corners 44-47). Those four corners are a square of half-size 12 turned into
`12 * max(immersion, 0.25)` by a diagonal matrix (`0x48a480`), at height 0, drawn first, so **under** the vehicle. Cel 2074 is the four wheels seen
from above (the registry had it as `marker.cluster_dots_red.23`; now `vehicle.jeep.wheels_topdown`, hand-edited with the matching
`classify_batch2.py` block).

## Applied in the port

- `game/water.gd` (the chain of step 1); `Vehicle` recomputes `water_class` every frame, runs the sinking states of step 2
  (its height `z` goes into both renderers, so a sinking vehicle drops out of sight; `drowned` fires at the depth and
  the controller respawns the player, as it does for a destroyed one; the scene plays record `0x444ee8`, no wreck), the swim flag
  and ramp of step 3 with the input lock, the speed caps of `FUN_0040c390`, and the Jeep's throttle-when-turning rule.
- Key `B` toggles swim mode (`FUN_0040dfe0`; a port key). A mine is refused in deep water (`FUN_0040d820`/`FUN_00409e30`), and a
  missile that lands in water plays record `0x4445e8` (document 61). Shells are tested against the vehicle's shape shifted by
  its height.
- Checked by a scripted run on RFMAP001 (15272 of its 16384 tile centres are deep water, 480 shallow, 632 land): a Tank
  placed in deep water sinks to -12.8 and is lost at 35 ticks; a Jeep toggles into swim mode in deep water, the immersion
  reaches 0.5 after 30 ticks and 1.0 after 60, the scale is 0.25 in water and 0.01 on land; the toggle is refused in deep water
  and works again on land; a mine is refused in deep water.

- The Jeep's swim drawing of step 5 in `VehicleRender3D` (`tools/data/vehicle_types.json` carries the table). A screenshot with `RF_DEBUG_SWIM=0`,
  `0.5` and `1` shows the wheel strips reshaping and the wheel square appearing and growing.

## Not done

The wading and sinking descriptors (`record+0x14c`, `+0x154`; the port
just lowers the vehicle), the wading splash, sounds, the ammo counts (16 missiles), the "last enemy object touched" target rule
and the Heli (it is never in water: its height is above 1.0).

**Next:** back to [the next-steps doc](NEXT_STEPS).
