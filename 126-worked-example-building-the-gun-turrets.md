# 126. Worked example: building the gun turrets, from the tile that wakes to the head that turns

**Question:** [document 114](114-worked-example-the-gun-turrets) traced what a `Turret Gun` does, and left four things open: which way a turret faces before it sees you, what the turning part looks like and how it is posed, what `FUN_004321b0` hands the projectile code, and how to get the thing into a port whose tiles are decorations. Issue [#75](https://github.com/alexdia25/openfire/issues/75) builds it. 200 of the 204 levels have turret tiles (level 2 has 60, level 5 over a hundred), so this is the first enemy that most levels need. Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## The answer in one paragraph

**The facing is a random but fixed table.** `FUN_00436540`, the same function that fills the decoration jitter (document 44), fills a 16 x 16 table of 4-byte entries, indexed by `(tile y & 15, tile x & 15)`. Byte 0 is `rand(25) - 12`, byte 1 `rand(25) - 12` (the jitter), byte 2 `rand(11)`, byte 3 `rand(256)`. A turret's heading is `byte3 & 0x3f` (one of the 64 steps) and its pitch is `byte0 << 14`, a quarter of a step per unit, so within +-3 steps (+-17 degrees). The same block is read by the sleeping tile's draw and by the awake object, so a turret looks the same before and after it wakes, and returns to the same heading. **The head is five quads**, turned about its own origin by `FUN_0041b4b0` (the pitch row, then the heading row, whole 5.625-degree steps, row vectors), lifted by the descriptor's height (24.5 or 29.5). **The tower and the shadow never turn:** they are chained descriptors that use the camera's matrix only. Built: `Turret` (the four behaviours), the wake hook in `MatchController`, `TurretView3D` for the head, the facing in `LevelData`, and a pack table `enemies/turret.json`.

## Step 1: the facing block

`FUN_0042e4c0(tile)` is the address of the tile's entry (the tile word's index is `(tile - 0x46aa30) / 4`, 128 tiles to a row):

```
0042e4c0  MOV EAX,[ESP+8] ; SUB EAX,0x46aa30 ; SAR EAX,2   ; the tile's index
0042e4d2  AND EAX,0x1e0 ; AND ECX,0xf                      ; (y & 15) * 32 ... , x & 15
0042e4da  ADD EAX,EAX ; LEA EAX,[EAX+ECX*4+0x45aa20]       ; 0x45aa20 + (y & 15) * 64 + (x & 15) * 4
```

`FindPointerRefsMulti.java 45aa20` finds the two places that touch the table: this function and `FUN_00436540` (`DisasmForce.java 0x436540 0x436700`), which writes all 256 entries, byte by byte:

```
00436546  MOV EBX,0x45aa20
0043654b  CALL 0x437340            ; remember the C runtime's seed
00436557  PUSH [EBP+8] ; CALL 0x437330   ; srand(the level's seed argument)
00436563  PUSH 0x19 ; CALL 0x41d3d0 ; SUB AL,0xc ; MOV [EBX-4],AL   ; byte 0 = rand(25) - 12
00436575  PUSH 0x19 ; CALL 0x41d3d0 ; SUB AL,0xc ; MOV [EBX-3],AL   ; byte 1 = rand(25) - 12
00436584  PUSH 0xb  ; CALL 0x41d3d0 ;               MOV [EBX-2],AL   ; byte 2 = rand(11)
00436591  PUSH 0x100; CALL 0x41d3d0 ;               MOV [EBX-1],AL   ; byte 3 = rand(256)
004365a1  DEC ESI ; JNZ 0x436563                                    ; 256 entries
```

*Translation:* the table is a pure function of the seed, which is the same `tile_seed` the port already uses for the jitter (`LevelData.jitter_at`: bytes 0 and 1 read as the x and y jitter, document 44). `FUN_004365c0` is the jitter reader (`MOVSX` of bytes 0 and 1). The turret's reader is `FUN_0042e150`, called by the creator and by the tile's draw callback:

```
0042e150  CALL 0x42e4c0
0042e162  MOV DL,[EAX+3] ; AND EDX,0x3f ; SHL EDX,0x10 ; MOV [heading_out],EDX   ; heading = (byte 3 & 0x3f) << 16
0042e172  MOV CL,[EAX]   ; SHL ECX,0xe                  ; MOV [pitch_out],ECX     ; pitch   = byte 0 << 14
```

Port (`game/level_data.gd`, filled by the same loop as the jitter):

```gdscript
_jitter.append(Vector2(vals[0] - 12, vals[1] - 12))
_facing.append(Vector2(vals[3] & 0x3f, (vals[0] - 12) * 0.25))   # (heading step, pitch in steps)
...
func facing_at(x: int, y: int) -> Vector2:
	jitter_at(x, y)
	return _facing[((y & 15) * 16) + (x & 15)]
```

(A pitch byte is `MOVZX`, so `-3` is `253 << 14`, 353 degrees: the same as -3 quarter-steps, which is what the signed port value says. A row is `angle >> 16`, so a quarter step does nothing until it adds up to a whole one: the drawn pitch is `floor`.)

## Step 2: the tile's draw is the wake, and it is also the sleeping head

Document 114 quoted `0x42e180`'s wake path. Its other half is what it does with the block when the tile is drawn, whether it woke or not (`DisasmForce.java 0x42e1ba 0x42e240`, started at the jump target because the force-disassembler stops at the earlier `RET`):

```
0042e1bf  TEST EAX,0xe000000 ; JNZ ...     ; no hit points: return 0, nothing is drawn
0042e1df  MOV [ESI+8],EAX                  ; the draw object's variant = the tile's team (added to flag-8 cels)
0042e1fe  CALL 0x4321b0                     ; (document 114) wake it
0042e215  MOV [ESI+0x2c],EBX               ; the draw object's owner = the tile
0042e218  CALL 0x42e4c0
0042e222  MOV CL,[EAX+3] ; AND ECX,0x3f ; SHL ECX,0x10 ; MOV [ESI+0x1c],ECX     ; the draw object's heading
0042e230  MOV CL,[EAX]   ; SHL ECX,0xe                  ; MOV [ESI+0x20],ECX     ; and pitch
0042e238  MOV EAX,[EDI+0x20]                            ; z = the descriptor's rise
```

*Translation:* **a sleeping turret tile is drawn as the head at the tile's facing**, on top of its tower. The port already drew the tower and the shadow (document 44's decorations) but drew the head from a table that held four of its five quads, from one side only, at heading 0. Both descriptors, `0x44c0f8` (id 49) and `0x44c158` (id 50), have **five** parts (`DumpDescriptorParts.java 0044c0f8`), the same corners `0x44bf98` and parts `0x44c028`, and differ only in the rise `+0x20` (`0x188000` = 24.5 and `0x1d8000` = 29.5):

| part | cel | corners (x, y, z) |
|---|---|---|
| top | 849 | (8,-8,3.5) (8,8,3.5) (-8,8,3.5) (-8,-8,3.5) |
| left | 847 | (-8,-5,3.5) (-8,8,3.5) (-8,8,0) (-8,-5,0) |
| right | 847 | (8,-5,3.5) (8,8,3.5) (8,8,0) (8,-5,0) |
| back | 851 | (-8,8,3.5) (8,8,3.5) (8,8,0) (-8,8,0) |
| front | 851 | (-8,-5,3.5) (8,-5,3.5) (8,-1,0) (-8,-1,0) |

All five have flag `0x108`: bit 3 adds the team variant to the cel. The fifth, the sloped front plate, is in no angle bucket for heading octant 0, which is why the old table lacks it: `tools/data/coastal_decoration_corners.json` reads bucket 0's draw order (`[1,2,3,0]`), and the order list is a *visibility* list, not a part list (each octant's list names the faces that can be seen from there: `[1,3,4,2,0]` for octant 1). With a depth buffer the port draws all five.

**The tower and the shadow do not turn.** Chained descriptors (`+4`: `0x44bda8` the tower, `0x44bbf0` the shadow) have the draw callback `FUN_0041b250`, which transforms its corners by the *camera's* matrix only (`[ESI+0x3c]`, the second argument) and caches the result under the camera's key; the head's callback `FUN_0041b4b0` is the only one that reads the draw object's `+0x1c` heading and `+0x20` pitch:

```
0041b4bf  MOV EAX,[ESI+0x20] ; TEST EAX,EAX ; JGE ... ; NEG EAX ; MOV [ESI+0x20],EAX   ; a negative pitch is made positive
0041b4d2  SAR EAX,0x10 ; ... ADD EAX,0x481710        ; pitch matrix row = pitch >> 16 (36-byte rows)
0041b4d8  MOV ECX,[ESI+0x1c] ; SAR ECX,0x10 ; ... ADD ECX,0x48a4b0   ; heading matrix row = heading >> 16
0041b4f8  CALL 0x410d00                              ; M = pitch row * heading row
0041b50f  CALL 0x410d00                              ; M * the camera's matrix [EBX+0x3c]
0041b568  CALL 0x410c60                              ; transform the 12 corners into the scratch buffer 0x47c510
0041b57d  CALL 0x41b2b0                              ; draw the parts in the heading octant's order
```

Row vectors (document 64): pitch `p` turns `(x, y, z)` into `(x, y cos p - z sin p, y sin p + z cos p)`, so a positive pitch lowers the front (`y` negative is forward) and tips the top forward. The turret's aim is `FUN_00410b80(dist, muzzle height - target z)`, positive when the target is below the gun, so **positive pitch is down**, the convention the port's shells already use (`Projectile.start_pitched`: positive down). Port (`game/turret.gd`; `TurretView3D` builds the five quads once and sets this basis when the whole-step pose changes, `DecorationField3D` applies it to a sleeping head's corners):

```gdscript
static func rotate_point(v: Vector3, heading_steps: int, pitch_steps: int) -> Vector3:   # v = (x, up, south)
	var pr := deg_to_rad(float(pitch_steps) * STEP_DEG)
	var hr := deg_to_rad(float(heading_steps) * STEP_DEG)
	var y1 := v.z * cos(pr) - v.y * sin(pr)
	var z1 := v.z * sin(pr) + v.y * cos(pr)
	return Vector3(v.x * cos(hr) - y1 * sin(hr), z1, v.x * sin(hr) + y1 * cos(hr))
```

## Step 3: the object, ported

> **Corrected by [document 167](167-deterministic-sim-12-the-gun-turrets) (stage S5.5b):** TRACK's bearing is `FUN_00410b80` at full precision, not `FUN_00422e70`'s whole steps; the distance is whole units rounded down per axis (`FUN_0042cd70`); RETURN turns the heading home before it moves the gun; and the shot leaves at the gun's exact 22-bit heading and pitch. The code below is the float build as it was; the turret is integers now.

The four behaviours of document 114 are `game/turret.gd`. The tick runs exactly one behaviour per tick (so TRACK to FIRE and back each take a tick: a pair of shots is **62** ticks apart, not 60). The numbers are `enemies/turret.json`, from `tools/data/turret.json`:

```c
// FUN_00431d00, the part that matters
A = FUN_00422e70(&obj->pos, &target->pos);                      // whole steps
turn obj->heading toward A by 0x3333 * dt;
if (obj->heading == A && dist < 0xc00000) { e = angle(dist, muzzle_z - target->z); clamp to +-6 steps; fire_ready = 1; }
turn obj->pitch toward e (0 while not lined up) by 0xa3d * dt;
if (fire_ready && obj->+0x68 < now) obj->+0x18 = FUN_00431f70;
```

```gdscript
func _track(ticks: float) -> void:
	if not _alive_target():
		state = State.RETURN
		return
	var want := Soldier.heading_to(position, target.position)
	var dist := position.distance_to(target.position)
	heading = turn_heading(heading, float(want), float(cfg.get("turn_steps_per_tick", 0.2)) * ticks)
	var aim := 0.0
	var lined_up := false
	if heading == float(want) and dist < float(cfg.get("range", 192.0)):
		var limit := float(cfg.get("pitch_limit_steps", 6.0))
		aim = clampf(rad_to_deg(atan2(muzzle_height() - float(target.get("z")), dist)) / STEP_DEG, -limit, limit)
		lined_up = true
	pitch = move_toward(pitch, aim, float(cfg.get("pitch_steps_per_tick", 0.04)) * ticks)
	if lined_up and next_shot < now:
		state = State.FIRE
```

The shot (`FUN_00415480(&pos, muzzle block, heading, pitch, type, team, obj)`): the block's `(x, y)` is turned by the pitch row (the rule document 64 found for the types with flag bit 0, which 3 and 4 both have), then by the heading row, and its height added back. Level that is 15 units ahead at 24.5; with the gun lowered by `p` it is `15 cos p` ahead and `15 sin p` lower. Both shells are non-ballistic with a pitch rate of 0 (`projectile_types.json` rows 3 and 4), so they fly at the launch pitch for ever: they come down in a straight line onto the vehicle.

```gdscript
func _turret_fire(tu: Turret, type: int) -> void:
	var p := Projectile.new()
	p.shooter = tu
	world.add_child(p)
	p.configure(pack, type)
	var m := tu.muzzle()
	p.z = float(m["z"])
	p.start_pitched(float(tu.draw_pitch()) * Turret.STEP_DEG, 0.0)
	p.team = "tan" if tu.team == 0 else "green"
	p.heading_deg = float(tu.draw_heading()) * Turret.STEP_DEG - 90.0
	p.global_position = m["position"]
```

**The wake** (`MatchController._wake_turrets`): for each turret tile of the other team whose centre is within `wake.half_extent` of the player's vehicle, create the object (`Turret.new(pack.turret, tile, id, side, centre, level.facing_at(...), viewer)`), or reset the existing object's age. The tile word's id swap to 90 is not copied: the tile keeps its id (so damage, shapes and destruction are the existing ones) and `DecorationField3D` leaves out the head of a tile in `MatchController.turrets`, which is what drawing id 90 (tower only) does. A turret's death is the tile's: `_damage_tile_amount` removes the object when the last hit point goes (`FUN_00431c90` removes the object, whose end handler does the tile's destruction).

## Applied in the port

Everything of document 114 except the choices below. `tools/tests/turret_pack_check.gd` (the real pack: 60 turret tiles in level 2, none in level 1, a vehicle wakes the turret at (45, 44), it turns to the vehicle's heading and fires both types, five 1.0 hits kill it and the object) and the engine's `turret_check.gd` (the state machine, the pose maths, the wake and removal on a synthetic pack: a pair of shots every 62 ticks, aim clamped at 6 steps, a Heli raises the gun, 301 ticks unseen removes it). The screenshots of RFMAP002 show the heads at their different headings on the corner towers, and missiles leaving them.

## Follow-up (issue #90): the view, the muzzle, and what the nearest-turret numbers feed

- **"Drawn" is now the camera's ground.** `TerrainView3D.visible_ground_polygon()` cuts the four corners of the visible rectangle (the whole window, or the classic layout's 320 x 152) with the ground plane, and `MatchController._wake_turrets` wakes the tiles whose centre is inside it, grown by one tile (a tall tower just off the edge is still drawn). The pack's `wake.half_extent` square is only the fallback when no camera exists (the headless checks). The polygon follows the port's camera, so it is as faithful as that is (the camera's scale is a port choice, document 96), and it widens and narrows with the swoop-in.
- **The muzzle rule is traced for these types.** `FUN_00415480` (`DisasmForce.java 0x415480 0x415600`) tests `byte [type + 8] & 1` (types 3 and 4 have it), and if the pitch is not zero builds the matrix `pitch row 0x481710 * heading row 0x48a4b0` (`0x410d00`), copies the offset to a local vector with its z cleared (`MOV [EBP-4],0`), turns it with `0x41e770`, and adds the offset's z back (`MOV EAX,[EDI+8] ; ADD [EBP-4],EAX`). So it is exactly the rule document 64 found for the MSV, not borrowed from it; `Turret.muzzle()` is that.
- **The nearest-turret numbers are not a sound.** `DAT_0044e2c8[team]` (the smallest distance from a turret to a vehicle, written by TRACK and FIRE) and `DAT_0045ae30[team]` (that turret's position) are read by exactly one function, `0x416480`, in the camera code that document 90 found (`FUN_00416300`, the per-player rig). It picks a point of interest for the camera: another vehicle's rig close by (`0x448f10`), the submarine while it hunts (`0x448f00`), the other team's nearest vehicle within `0x19000`, and, if none, **the nearest turret within `0x1000000` (256 units)** (`0x448ef0`), and steers the camera toward it (`FUN_00422e70` for the bearing, the offsets multiplied by the rig's `+0x11c` / `+0x124`). In other words the original's normal-play camera drifts toward the nearest threat. That is the "camera follow in normal play" document 90 listed as not modelled; it needs its own trace ([issue #91](https://github.com/alexdia25/openfire/issues/91)). **Corrected by [document 129](129-worked-example-the-camera-in-normal-play):** the function starts at `0x416420` and is the vehicle's own rig (in each type record), `0x448ef0`/`f00`/`f10` are easing triples, and the drift never happens: the lead it is multiplied by is 0 in every record. Only the Drone / enemy Heli pitch rule has an effect; the nearest-turret numbers change nothing on screen.
- **Two players** stay out: the port has one human view.

## Second follow-up: the tracer is a probe, the hit effects, the head and the ruin

- **The tracer (type 3) is not a shot.** Its class table `0x4488c8` is class 7, "TRACER"; its init `FUN_00414ef0` sets `DAT_0048c310` to 0, builds a step vector of `(0, -32, 0)` turned by the pitch row and heading row (`0x481710`, `0x48a4b0`), and loops `FUN_0042c830` (the move-and-collide step) for `(lifetime * speed) >> 21` steps (`90 * 0x60000 >> 21` = **16**, so 512 units), ending at the first event, then deletes itself (`FUN_0042c690`) in the same call. It is never drawn. Its two callbacks do no damage and block nothing: the tile one (`0x4150c0`) sets `DAT_0048c310` to 1 if the tile's team is the tracer's, else -1; the object one (`0x415060`) ignores the shooter and otherwise sets -1; after the loop -1 becomes 0. **So `DAT_0048c310` is the tracer's answer: 1 only when the first thing on the line is a tile of the shooter's own side.** (Corrected by [document 167](167-deterministic-sim-12-the-gun-turrets): the callbacks return 0, which does not stop the move, so every hit of the move runs its callback. The answer is 1 when the first move that meets anything meets a tile of the shooter's own side anywhere in it; the tracer's height is a single value, as for any level shot.) `FUN_00431f70` fires the real shot, the missile (type 4, damage 1.5), only when it is 0 and waits 60 ticks; when it is 1 there is no shot and the wait is 30. Document 114 had called the tracer a shot of damage 1.0 and the 30-tick case "tracer only": both wrong. (That also answers [#79](https://github.com/alexdia25/openfire/issues/79) for turrets; the Drone's use is the same probe.) Port: `MatchController._turret_probe` walks the 16 steps over the tiles' shapes (the shell's layer, mask and height, as `_shell_hits_tile`) and vehicles; `Turret._fire` fires type 4 or waits 30.

```gdscript
	var blocked := 0
	if probe.is_valid():
		blocked = int(probe.call(self))
	if blocked == 0:
		fire.call(self, int(cfg.get("missile", 4)))
		next_shot = now + float(cfg.get("cooldown_ticks", 60))
	else:
		next_shot = now + float(cfg.get("cooldown_blocked_ticks", 30))
```

- **Hit effects.** A shell on the turret's tile uses the tile-hit record `0x444ac8` and on a vehicle the object-hit record `0x444b68`, which both impact tables (`0x448970` for the tracer-class types, `0x448988` for the missile) list for surfaces 3 and 4; the missile's landing on ground, water or pavement uses the table's own row (`_missile_lands`). The object's hit handler (`0x431c90`) calls `FUN_0042e7f0` (the tile damage without the state change) on the real id's coastal entry and removes the object when it returns 1. The end handler (`0x431be0`) then restores the tile's id, sets one hit point, writes the gun's heading and pitch to `DAT_0044e2c0` / `DAT_00459a1c`, and calls `FUN_0042e8c0` with damage 255: the tile's destroy callback, entry `+0x1c` = **`0x431a90`** for ids 49, 50 *and* the awake id 90. That callback breaks the gun into flying pieces (`FUN_0042b4e0`, row `0x44a398`, record `0x44a380`) turned by those two globals, or by the tile's own facing when the heading is still -1 (a tile that died without an object), and then runs the usual destruction (`FUN_0042e6a0`, the explosion `0x443e10`, the state change to id 60). Port: `MatchController._destroy_turret_tile` makes one piece per head quad (class 1 parts), turned by the object's heading and pitch.
- **Self-hits and zombies.** The shell starts inside its own tower's footprint, below the tower's top once the gun is down, so it hit its own tile. In the original the awake tile (id 90) has no shape (`coastal_shapes.json` has no entry for it): the tower's collision belongs to the object, and a shot never hits its shooter. The port keeps the tile's shapes and skips the shooter's own tile. A destroyed tile is also marked until its state change lands (its explosion script delays it), so it cannot wake again meanwhile, and an object whose tile has stopped being a turret tile is removed on the next tick.
- **The head is painted over the tower.** `FUN_0041b2b0` draws only the faces in the heading octant's byte list, in order, after the tower (the lists are `head_order` in the pack table), so the head always covers the tower's cap. A depth buffer hid a head that sits below the cap (id 50) or tips into it. Heads now draw with no depth test at a high priority in that order (`DecorationField3D.turret_head_material`, `TurretView3D`). The head's top is a ring, so the cap shows through it, as in the original.
- **Faces turned away (flags 1 / 2) are not drawn.** `FUN_0041b2b0` also skips a part with flag bit 0 or 1 when two of its corners (the part's dwords `[2]` and `[3]`) are ordered the wrong way on screen, in x for flag 1 and y for flag 2. The ruin of a turret tower (id 60: the tower's own corner array, re-textured with sprites that are mostly holes) has such faces; drawn from behind, their few opaque texels floated at tower height. The extractor now keeps the pair (`cull`, positions in the part's corners; 134 parts), and `DecorationField3D.faces_away` applies the y test for the fixed 45-degree camera. The x test (flag 1) is applied the same way: both compare the corners in camera space *before* the perspective division (the function reads the transformed corner buffer, not the projected points) and the camera never turns, so each is a fixed property of the part, not something that varies with where the part is on screen. On the extracted data the x test never fires (a sloped face's two corners are always in the same x order); `decoration_cull_check` covers both.
- **Activity does not depend on the camera.** A first version woke the tiles inside the ground the camera shows; it is now the square of `wake.half_extent` round the player's vehicle, so window size, HUD layout and the swoop-in cannot change what is awake (`MatchController.view_area` remains as an optional narrowing a game can set).
- **The nearest-turret numbers feed the camera follow,** not a sound (issue [#91](https://github.com/alexdia25/openfire/issues/91)).

## What is still open

- **No turret sound and no muzzle flash:** the only turret-specific globals turned out to be the camera's; the shells play their own type's launch sound (the missile's, type 4). If the original had a turret voice it is not in the turret's code.
- **The registry's names** for cels 832-851 ("sun burst", "post", "diamond pattern") are the old visual guesses; they are the turret's tower and head.

## Follow-up: is there a grace period at the start of a level?

No. Checked on RFMAP046 ("Campgrounds Of America", 336 turrets, all green, 7 of them within 6 tiles of the tan start at tile (4, 4); the nearest is 3 tiles away), because the port's tank is at 1 hit point after 20 seconds standing on the pad. The only delay is the one document 114 already has: each object waits a random 0-255 ticks (up to 4 s) after the view first draws its tile. The vehicle's hit callback `FUN_0040c460` (`DecompileMany.java 0x0040c460 0x0040c461`) has no guard but the armour test: `if (damage - armour < 1) return 0;`, then it sets the hit flash (`+0x4c = now + 10`) and subtracts the damage from the hit points. It reads no team, no state byte and no clock, so nothing protects a vehicle that has just come out of the base except the shell's height test (a vehicle still rising from the pit is below the shell's height range). The port's turrets are therefore as dangerous at the start of this level as the original's.
