# 170. Deterministic sim 15: wrecks and debris in 16.16 (stage S5.6)

**Question:** how does a destroyed vehicle's wreck (class 6, "Destroyed Vehicle") move, and what does it meet, on the original's integers? Which parts of the flying debris belong to the simulation at all? And what changes when the port steps them that way ([document 155](155-design-a-deterministic-fixed-point-simulation), issue [#133](https://github.com/alexdia25/openfire/issues/133))?

**The deterministic simulation series:** [document 155](155-design-a-deterministic-fixed-point-simulation) is the plan. Documents [156](156-deterministic-sim-1-the-harness) to [160](160-deterministic-sim-5-sim-state-out-of-the-scene-nodes) are stages S0 to S4. Documents [161](161-deterministic-sim-6-vehicle-movement) to [165](165-deterministic-sim-10-damage-fuel-and-ammunition) are S5.1 to S5.4. Documents [166](166-deterministic-sim-11-mines-gates-flags-and-the-edge-guard) to [169](169-deterministic-sim-14-the-drones) are S5.5a to S5.5d. This is S5.6, the last of S5.

The wreck was first traced in [document 87](87-worked-example-wreck-fall) and [document 118](118-worked-example-the-wreck-object), and its flying pieces in [document 119](119-worked-example-the-flying-wreckage). The port's wreck fell and slid on floats and met nothing: other objects passed through it, and it passed through them. This document re-reads its update, its behaviours and the two class callbacks the earlier documents skipped, the tile callback (`+0x34`) and the hit callback (`+0x3c`). It found that **a wreck is a solid object**: it blocks vehicles and soldiers, stops shells, and damages the tiles it slides into. Documents 87, 118 and 119 are updated.

## Glossary

| Term | Meaning |
|---|---|
| **16.16**, **raw** | As in [document 161](161-deterministic-sim-6-vehicle-movement): 0x10000 is one unit. A **raw unit** is 1/65536. |
| **angle**, **row** | As in [document 169](169-deterministic-sim-14-the-drones): 22-bit angles, 0 north, clockwise; a row is the unit vector of a whole 5.625-degree step, `Vehicle.dir_fx`. |
| **the clock** | `DAT_00480d38`, ticks since the level began. The port's `MatchController.sim_tick`. |
| **descriptor** | The draw descriptor in `obj+0x3c`. Its `+8` is the shape chain; 0 means the object has no shape, and **nothing meets it**. A vehicle type's record holds three: `+0x148` the body, `+0x160` the second one, `+0x164` the flat decal. |
| **priority** | The class's `+0x30`. When two objects meet, `FUN_0042bb10` lets the one with the **higher** priority answer with its object callback (`+0x38`); if that one has none, the other's answers. Vehicle 100, wreck 104, Drone 110, soldier 125, gate 50, shot 0. |
| **the move test** | `FUN_0042c830(obj, delta)`: moves the object by `delta` and tests it against the cells round it; a blocked move is undone ([document 164](164-deterministic-sim-9-collision)). |
| **settled** | Flag `0x4000000`: the wreck is at rest (no speed, on the ground, not over deep water). It is never cleared. |
| **landed** | Flag `0x2000000`: the wreck hit the ground, a tile in the air, or ran out of hit points. The update's landing block reads it. |
| **fuel out** | Flag `0x1000000`: the vehicle's fuel was below 1 when it died. The wreck keeps the body's shape and lets a crewman out. |
| **view** | A float property that reads an integer one (`position` of `pos_fx`), kept for drawing and the tests. |

## The answer, up front

1. **The wreck is integers now:** `pos_fx`, `z_fx`, `heading_fx`, `speed_fx`, `vz_fx`, `hp_fx` and `created` (the match tick it was made on). `position`, `z`, `heading_deg` and `speed` stay as views. `Vehicle._die()` hands over the 16.16 numbers and the body's shape chain.
2. **The wreck moves through the move test.** The port moved it freely. The original's update calls `FUN_0042c830` with the body's shape, even while the decal is drawn, and a blocked move is undone.
3. **A tile the wreck runs into takes 34 and stops it** (`FUN_0040cea0`, the class's tile callback). Every coastal callback answers 0 to anything but a vehicle, so this holds for pads, bushes and rocks too: a wreck on a pad cannot slide off it. A wreck more than 1.0 up that meets a tile has landed: a falling Heli bursts against the building it falls onto.
4. **A wreck is something other objects meet** while its body is drawn:
   - a vehicle driving into it is stopped and remembers it (`FUN_0040c150`, state `+0xa8`), as for a gate;
   - a soldier walking into it is stopped, unless he is passing;
   - a gate's closing bars stop at it;
   - a Drone bumps it, and two bodies block;
   - a shell stops in it and takes its damage off the wreck's 12.0 hit points (`FUN_0040cbe0`).
   A wreck that slides into a vehicle, soldier or Drone is **not** stopped (their callbacks do not answer 4); one that slides into another wreck or a gate is.
5. **A shot-out hulk keeps its body.** At 0 hit points the hit callback sets the landed flag. A wreck still moving then bursts at the next tick, but a settled one never reaches the landing block: `FUN_0040c8f0` returns first. So a hulk soaks up shells until its time runs out.
6. **The end is one tick later.** The behaviour ends when `created + 0x2d0 < clock`. The port counted the wreck's own ticks and ended it on its 721st, one tick early.
7. **Over deep water the wreck cannot drift out.** If the tick began over deep water and the wreck moved out of it, `FUN_0042c970` puts it back where it was. Only the height keeps the move, so it goes on sinking.
8. **The crewman steps out exactly.** He is made at the hulk's place, then moved out along the row of the wreck's heading less a quarter turn, 3 rows at a time, until his shape no longer meets the hulk's. That offset goes through the move test. If no man can be made, the wreck asks again next tick.
9. **The flying pieces leave the simulation.** An FWall piece (class 3) has priority 0, no callbacks and a descriptor with no shape: nothing ever meets it. It only draws numbers from the game's generator, so its rolls now come from `FxRand`, and `SimHash` skips it.

## Step 1: the init, `FUN_0040c7e0`

```c
int FUN_0040c7e0(int cls, int obj, int vehicle) {
  state = vehicle->state;  rec = *state;               // the type record
  obj->heading = vehicle->heading;                      // +0x4c
  obj->pitch   = vehicle->pitch;                        // +0x70
  obj->draw    = rec[0x52];                             // +0x148, the body
  obj->vz      = 0;                                     // +0x58
  obj->speed   = vehicle->speed;                        // +0x54
  if (state->fuel < 1) obj->flags |= 0x1000000;         // fuel out
  /* copies +0x5c..+0x70 from the vehicle (the player link) */
  obj->hp      = 0xc0000;                               // +0x6c: 12.0
  obj->made    = DAT_00480d38;                          // +0x64: the clock
  /* schedules the player's loss sequence (document 88) */
  obj->behaviour = FUN_0040cc50;
  return 1;
}
```

*Translation:* the wreck keeps the vehicle's place (`FUN_0042c290` made it there), heading, pitch and speed, and starts with no vertical speed, 12.0 hit points and the clock. A vehicle that died of hit points below −40 also has the landed flag set by the death branch (`FUN_0040c460`, [document 47](47-worked-example-damage)).

```gdscript
# game/vehicle.gd: _die()
	wrecked.emit({"position": position, ... ,
			"pos_fx": pos_fx, "z_fx": z_fx(), "heading_fx": heading_fx, "speed_fx": speed_fx, "hp_fx": hp_fx,
			"sink_depth_fx": Pack.fx(sink_depth), "chain": hit_chain_fx})

# game/wreck.gd
func _init(info: Dictionary, cfg: Dictionary, water: Callable, now := 0) -> void:
	...
	created = now
	pos_fx = info["pos_fx"]
	z_fx = int(info.get("z_fx", 0))
	heading_fx = int(info.get("heading_fx", 0))
	speed_fx = int(info.get("speed_fx", 0))
	...
	chain = info.get("chain", [])
	sink_depth_fx = int(info.get("sink_depth_fx", 14 << 16))
	landed_flag = int(info.get("hp_fx", 0)) < _fx("overkill_hp", OVERKILL_HP_FX)
	pitch_steps = (absi(speed_fx) * 3 >> 1) >> 16

# game/match_controller.gd
func _on_vehicle_wrecked(info: Dictionary) -> void:
	var cfg: Dictionary = pack.vehicle_value(int(info.get("vehicle_type", 0)), "wreck", {})
	var w := Wreck.new(info, cfg, func(at: Vector2, h: float) -> int: return Water.class_at(level, pack, at, PackedVector2Array(), h), sim_tick)
	w.collide = _wreck_collide
	w.crew = _wreck_crew
	...
```

The wrecks are updated after the vehicles, so a wreck gets its first tick in the match tick it was made, as in the original (the object list runs new objects in the same pass).

## Step 2: the behaviours, `FUN_0040cc50`, `FUN_0040cca0` and `FUN_0040cd00`

```c
int FUN_0040cca0(int obj) {                         // the second behaviour
  obj->count += DAT_00480d2c;                       // +0x68, the frame's ticks
  if (7 < obj->count) {
    obj->draw = (obj->flags & 0x1000000) ? rec[0x148] : rec[0x160];
    if (obj->draw != 0) { obj->count = 0; obj->behaviour = FUN_0040cd00; return 1; }
    obj->behaviour = 0;
  }
  return 1;
}

int FUN_0040cd00(int obj) {                         // the third
  if (obj->speed != 0)
    obj->speed = FUN_0042cdd0(obj->speed, 0, rec[0x25c] * DAT_00480d2c);   // friction
  if (obj->made + 0x2d0 < DAT_00480d38) obj->behaviour = 0;                 // its time is up
  if (obj->flags & 0x4000000) {                                             // settled
    if (obj->draw->shape == 0) {                                            // the decal
      mark = FUN_0040ad10(obj->team, &obj->pos, obj->draw, 0x3c, 0x2d0);    // a Stay mark
      if (mark) { mark->heading = obj->heading; obj->behaviour = 0; FUN_0042c4d0(obj); }
    } else if ((obj->flags & 0x1000000) && (man = FUN_0040434950(obj->team, obj->x, obj->y))) {
      /* the crewman: step 5 */
      obj->flags &= ~0x1000000;
    }
  }
  return 1;
}
```

*Translation:* the first behaviour plays the death explosion (not for a fuel death). The second counts 8 ticks, then swaps in the second descriptor: the decal for the Tank, Jeep and MSV, the burnt body for the Heli, the body again for a fuel death. The third slows the wreck by the type's friction (0x1999; the Heli's 0x7ae) and ends 720 ticks after the clock it was made on. A settled wreck with no shape becomes a `Stay` mark; a settled hulk lets one crewman out.

```gdscript
# game/wreck.gd
func _behave(now: int) -> void:
	if speed_fx != 0:
		speed_fx = Drone.move_toward_fx(speed_fx, 0, _fx("friction", 0x1999))
	if created + _int("lifetime_ticks", LIFETIME_TICKS) < now:
		_stage = 3
	if not settled:
		return
	if phase == Phase.DECAL:
		mark = true
		finished = true
		_stage = 3
	elif fuel_out and crew.is_valid() and bool(crew.call(self)):
		fuel_out = false
```

The old code's `age > 720` ended the behaviour on the wreck's 721st tick. `created + 720 < now` ends it on its 722nd: the clock starts at the tick it was made (its first tick is `now == created`).

## Step 3: the update, `FUN_0040c8f0`

```c
void FUN_0040c8f0(int cls, int obj) {
  water = FUN_0042f280(obj);                         // 0 land, 1 shallow, 2 deep; 0 above 1.0
  if (obj->behaviour == 0) { FUN_0042c0f0(obj); return; }    // removed
  obj->behaviour();
  if (obj->speed == 0 && obj->z < 1 && water != 2) { obj->flags |= 0x4000000; return; }  // settled
  FUN_0042a520(obj, &d);                             // vz -= 0x51e, not below -1.0; d.z = vz
  d.x = mul(obj->speed, row_x(obj->heading));
  d.y = mul(obj->speed, row_y(obj->heading));
  if (obj->z < 1) { if (water != 2) d.z = 0; }
  else if (obj->z <= -d.z) { d.z = -obj->z; obj->flags |= 0x2000000; }   // the ground: landed
  saved = obj->draw;
  if (obj->draw->shape == 0) obj->draw = rec[0x148];  // the move test always uses the body
  FUN_0042c830(obj, &d);
  if (obj->z >> 16 <= -(rec[0x56] >> 16)) {          // sunk (+0x158)
    obj->z = 0x10000 - (rec[0x56] & 0xffff0000);
    FUN_0042c4d0(obj);  FUN_0042e080(..., 0x444ee8);  return;
  }
  if (water == 2 && FUN_0042f280(obj) != 2 && DAT_0046a7cc != 0) {
    DAT_0046a7cc->z = obj->z;  FUN_0042c970(obj);    // back where it was, keeping the height
  }
  if (obj->flags & 0x2000000) { /* the landing block: step 4 */ }
  obj->draw = saved;
}
```

*Translation:* behaviour first, then the at-rest test, which **returns**: a settled wreck never reaches the move or the landing block again. Otherwise gravity, the drift along the heading's row, the ground. The move goes through the move test with the body's shape. Then the sinking test, the deep-water revert and the landing block.

```gdscript
# game/wreck.gd
func step(now: int) -> void:
	...
	if speed_fx == 0 and z_fx < 1 and cat != 2:
		settled = true
		return
	vz_fx -= _fx("gravity", GRAVITY_FX)
	if vz_fx < -_fx("terminal_velocity", TERMINAL_FX):
		vz_fx = -_fx("terminal_velocity", TERMINAL_FX)
	var dz := vz_fx
	var row := Vehicle.dir_fx(heading_fx)
	var d := Vector2i(Fx.mul(speed_fx, row.x), Fx.mul(speed_fx, row.y))
	if z_fx < 1:
		if cat != 2:
			dz = 0
	elif z_fx <= -dz:
		dz = -z_fx
		landed_flag = true
	var from := pos_fx
	var moved := true
	if collide.is_valid() and bool(collide.call(self, pos_fx + d, z_fx + dz)):
		moved = false
	else:
		pos_fx += d
		z_fx += dz
	if (z_fx >> 16) <= -(sink_depth_fx >> 16):
		z_fx = 0x10000 - (sink_depth_fx & ~0xffff)
		...
		return
	if cat == 2 and moved and _class_here() != 2:
		pos_fx = from
	if landed_flag:
		...
```

`DAT_0046a7cc` is set only by a move that went through (`FUN_0042c830` leaves it 0 after a blocked one), so `moved` stands for it.

## Step 4: the landing block and the pieces, `FUN_0042b4e0`

```c
  if (obj->flags & 0x2000000) {
    FUN_0042e080(obj->team, obj->x, obj->y, obj->z, death_explosion[type], 0);
    FUN_0042b4e0(&obj->pos, obj->team, obj->z > 0xa0000 ? 0x44aa90 : 0x44aad0, obj->draw, obj->heading, obj->pitch, &LAB_0040cb80);
    if (water != 0) { FUN_0042e080(..., 0x444618); FUN_0042c4d0(obj); obj->draw = saved; return; }   // splash, gone
    if (0 < obj->z) { FUN_0042c4d0(obj); obj->draw = saved; return; }                             // still up: gone
    if (rec[0x59] != 0) { obj->flags &= ~0x2000000; obj->draw = rec[0x59]; return; }             // the decal (+0x164)
    FUN_0042c4d0(obj);
  }
```

*Translation:* the explosion again, then the pieces (the high row above 10 units). Over water it splashes and goes; still in the air it goes; on the ground it becomes the decal.

`FUN_0042b4e0` makes one FWall piece (class 3, table `0x44abb0`) per body part whose flags `& 0x300` are 1 or 2. The class has priority 0 and no tile, object or hit callback, and the piece's descriptor `0x44ab80` has no shape, so nothing meets a piece and a piece meets nothing. It runs the piece's script once at creation with progress 0, but no record has an op that starts at 0. The wreck's callback `LAB_0040cb80` adds `mul(row(heading), piece speed)` to the drift, and the speed is still 0 there. So a piece changes nothing in the game: it only draws numbers from the game's generator for its speeds and spins, and plays a landing effect.

```gdscript
# game/debris_piece.gd
## The pieces collide with nothing (class 3, priority 0, no callbacks, a descriptor with no shape: document 170), so since stage S5.6 they are
## out of the simulation: their rolls come from FxRand, not the match's stream (the original draws them from its one game generator).
func _init(record: Dictionary, surface: Callable) -> void:
	...
			target = float((FxRand.below(span) + FxRand.below(span)) * 0x100 + lo)

# game/sim/sim_hash.gd: SKIP_CLASSES
	"DebrisPiece",   # the flying pieces meet nothing and roll FxRand: out of the sim since stage S5.6 (document 170)
```

The same holds for the pieces of a Drone ([document 169](169-deterministic-sim-14-the-drones)) and of a shattered tile (op 17, [document 119](119-worked-example-the-flying-wreckage)): all use `DebrisPiece`.

## Step 5: the crewman, in `FUN_0040cd00`

```c
    man = FUN_00434950(obj->team, obj->x, obj->y);          // 0: none now, ask again next tick
    if (man->draw->shape != 0) {
      p = man->pos;
      dir = (obj->heading - 0x100000 & 0x3f0000) >> 16;     // a quarter turn left
      while (FUN_0041e4c0(&obj->pos, obj->heading, obj->draw->shape, &p, man->heading, man->draw->shape)) {
        p.x += row_x[dir] * 3;  p.y += row_y[dir] * 3;
      }
      d = { p.x - man->x, p.y - man->y, 0 };
      FUN_0042c830(man, &d);                                // the move test
    }
    obj->flags &= ~0x1000000;
```

*Translation:* the man starts at the hulk's place and is moved out to the left of its heading in steps of 3 rows (3/65536 of a row is 3 raw units per raw unit of the row: about 3 units), until his shape no longer meets the hulk's. The whole offset then goes through the move test, which leaves him where he was if something blocks it.

```gdscript
# game/match_controller.gd
func _wreck_crew(w: Wreck) -> bool:
	var s := _new_soldier(w.pos_fx, 0 if w.team == "tan" else 1)
	if s == null:
		return false
	var chain := _soldier_chain()
	if not w.chain.is_empty():
		var row := Vehicle.dir_fx((w.heading_fx - 0x100000) & 0x3f0000)
		var step := Vector2i(row.x * 3, row.y * 3)
		var off := Vector2i.ZERO
		for _i in 256:
			if Collision.chains_hit_fx(w.pos_fx, w.z_fx, w.heading_fx, w.chain, s.pos_fx + off, 0, 0, chain).is_empty():
				break
			off += step
		var to := Vector2i(Fx.wrap32(s.pos_fx.x + off.x), Fx.wrap32(s.pos_fx.y + off.y))
		if not s.finished and not s._test(to):
			s.pos_fx = to
	return true
```

The old code stepped a float polygon against a float box, 60 times at most.

## Step 6: what the wreck meets, `FUN_0040cea0`, `FUN_0040cbe0` and the priorities

```c
int FUN_0040cea0(int obj, uint *tile, int id) {          // class +0x34: a tile shape
  FUN_0042e8c0(0x220000, obj, tile, &DAT_00447030[id]);   // the tile takes 34
  if (0x10000 < obj->z) obj->flags |= 0x2000000;          // in the air: landed
  return 1;                                               // blocked
}

int FUN_0040cbe0(int obj, int hitter, int damage) {      // class +0x3c: a hit
  obj->hp -= damage;
  if (0 < obj->hp) return 0;
  if (hitter->class == 5) { FUN_0042e080(..., death_explosion[type], 0); FUN_0042c4d0(obj); return 2; }
  obj->flags |= 0x2000000;
  return 2;
}
```

The class (table `0x4453e8`) has priority 104 and **no** object callback (`+0x38` is 0). `FUN_0042bb10` decides each meeting:

| Mover | Meets | Who answers | Result |
|---|---|---|---|
| vehicle (100) | wreck | the wreck has none, so the vehicle's `FUN_0040c150`: remembers it, answers 5 | blocked |
| wreck | vehicle | the vehicle's `FUN_0040c150` (lower priority): remembers the wreck, answers 5, not 4 | not blocked |
| wreck | wreck, gate (50) | neither has one | blocked |
| soldier (125) | wreck | the soldier's `FUN_00433c60`: notes it, answers "not passing" | blocked unless passing |
| wreck | soldier | `FUN_00433c60` never answers 4 | not blocked |
| Drone (110) | wreck | `FUN_0040a760`: the bumper, 5 for two bodies | blocked by the body |
| wreck | Drone | `FUN_0040a760` answers 5, not 4 | not blocked |
| shot (0) | wreck | the shot's `FUN_00414e60` calls the wreck's hit callback | the shot is removed |
| wreck | tile shape | the coastal callback answers 0 to a non-vehicle, so `FUN_0040cea0` | 34 damage, blocked |

For the last row, the pad callback `FUN_004366f0` is an example:

```c
int FUN_004366f0(int obj, int tile) {
  if ((DAT_0047c918->b8 & 2) && obj->class == 1) { obj->state->zone = tile; ...; return 8; }   // a vehicle passes
  return 0;
}
```

```gdscript
# game/match_controller.gd
func _wreck_collide(w: Wreck, at: Vector2i, z: int) -> bool:
	if w.chain.is_empty():
		return false
	var h := w.heading_fx
	return _scan_cells(at, VEHICLE_SCAN_REACH, func(t: Vector2i) -> bool:
		if _in_level(t):
			var hit := _tile_shape_hit_fx(w.chain, at, z, h, t)
			if not hit.is_empty():
				_damage_tile_fx(t, int(hit["id"]), w._fx("tile_damage", Wreck.TILE_DAMAGE_FX))
				w.met_tile()
				return true
		for v in _vehicles_in_cell(t):
			if not Collision.chains_hit_fx(at, z, h, w.chain, v.pos_fx, v.z_fx(), v.heading_fx, v.hit_chain_fx).is_empty():
				v.last_touched = w
		for o in _wrecks_in_cell(t, w):
			if not Collision.chains_hit_fx(at, z, h, w.chain, o.pos_fx, o.z_fx, o.heading_fx, o.chain).is_empty():
				return true
		var g := _gate_in_cell(t)
		if g != null and not Collision.chains_hit_fx(at, z, h, w.chain, g.centre_fx, 0, 0, g.bars_fx()).is_empty():
			return true
		for d in drones:
			...
				d.rec.bumper = w
		return false)

# vehicle_blocked, after the vehicles in the cell
		for w in _wrecks_in_cell(t):
			if not Collision.chains_hit_fx(at, z, heading, v.hit_chain_fx, w.pos_fx, w.z_fx, w.heading_fx, w.chain).is_empty():
				v.last_touched = w
				return true

# shell_hits_fx, after the soldiers
		for w in _wrecks_in_cell(t):
			if not Collision.chains_hit_fx(cur, cur_z, 0, chain, w.pos_fx, w.z_fx, w.heading_fx, w.chain).is_empty():
				hits.append({"wreck": w})

# _apply_shell_hits
		elif h.has("wreck"):
			h["wreck"].hit(p.damage_fx)
			effect = "0x444b68"

# game/wreck.gd
func hit(damage_fx: int) -> void:
	hp_fx -= damage_fx
	if hp_fx <= 0:
		landed_flag = true

func met_tile() -> void:
	if z_fx > 0x10000:
		landed_flag = true
```

`_wrecks_in_cell` lists only wrecks whose body is drawn (`Wreck.solid`): the decal has no shape. `_soldier_probe`, `_drone_collide` and `_gate_blocked` test the wrecks the same way. A Jeep's missile aim (`_touched_object_position`, [document 61](61-worked-example-jeep-missile)) now counts a touched wreck of the other side, as the original's third rule does for any object `FUN_0040c150` remembered.

## The golden check

Nine scenes on RFMAP002 with the match seed fixed, no Drones and idle controls, logging every wreck's position, height, speed, vertical speed, behaviour, flags and phase every tick, the crewman, the watched tile's hit points and the piece count:
- a Tank killed standing; sliding at 1.0; sliding at 1.0 below −40 hit points (all on open ground, tile (49, 31));
- a Tank sliding at 1.5 into the building at (40, 31);
- a Heli killed 40 units up, moving; the same below −40; a Heli 25 units up flying into the building;
- a Jeep that runs out of fuel (760 ticks); the same, shot at by a 1.0 shell every 20 ticks.

Before and after:
1. **Standing, and the Heli below −40:** the same, tick for tick.
2. **The slides and the Heli's fall:** the same ticks and flags. The positions differ by at most 31 raw units (0.0005 units): the step is now `mul(speed, row)` on the 16.16 row, not the float direction.
3. **The Tank into the building:** the old wreck slid through the building. The new one is stopped at tick 307, 9.5 units short of the tile's edge, and the tile takes 34 each tick it presses. That building has 34 hit points or fewer, so each hit destroys it (the test has no scene, so the tile is never replaced and is hit again). At tick 316, with the speed down to 1.2, a step fits and the wreck creeps 1.2 units on before it stops.
4. **The Heli over the building:** the old wreck fell through it and landed at tick 355. The new one meets the building in the air at tick 324, lands there (step 6), explodes and bursts into its 7 pieces at once, and the object goes.
5. **The piece counts** differ later in that scene (2 against 1 at tick 385): the pieces' lifetimes are FxRand rolls now (finding 9).
6. **The fuel death:** the crewman comes out on the same tick (319), 7 raw units further on (the exact rows of step 5). The hulk is removed one tick later, at 1026 (finding 6).
7. **The shot hulk:** the old shells flew through. The new ones hit it from the second shot on. The first, at tick 315, ends exactly on the hulk's origin while it still slides, the zero-length case of the traced point-in-polygon test ([document 164](164-deterministic-sim-9-collision)), and misses. The twelfth hit, at tick 555, takes it to 0 and sets the landed flag, and the settled hulk keeps its body (finding 5).

No scene found a deep-water tile with land beside it on this map; the deep-water revert is covered by the engine test.

## Tests

- Engine `wreck_check`, on the 16.16 API with a match clock:
  - the fall is exactly 0x51e a tick to the ground;
  - the slide is 9 ticks at 1.0, then 1.0 less 0x1999 a tick to 0;
  - a hulk is still there 721 ticks after it was made and gone the tick after;
  - a blocked move is undone; a tile met in the air lands the wreck and it goes; 1.0 up or lower a tile only blocks;
  - over deep water it cannot drift onto land, but keeps sinking;
  - 11.0 of damage leaves 1.0, the next 1.0 sets the landed flag;
  - with no man to be had the hulk asks every tick until one comes out.
- New openfire `wreck_fx_check`, on the real pack:
  - a Jeep out of fuel leaves a hulk; one crewman comes out, clear of its shape, along the heading less a quarter turn;
  - a vehicle driving into the hulk is stopped and remembers it; a soldier is stopped unless passing;
  - shells hit it, eleven leave it 1.0, the twelfth sets the flag, and the settled hulk keeps its body and goes on stopping shells;
  - a Tank's wreck sliding into a building destroys it (1 hit point) and is stopped short of it.
- openfire `wreck_fall_check`: the snapshot carries the 16.16 numbers and the shape chain.
- `SimHash` skips `DebrisPiece` and the wreck's views. `float_lint_check`: `debris_piece.gd` is no longer a simulation file; `wreck.gd` loses its floats.

## Known differences from the original, kept

- **A class-5 hitter** destroys the wreck at once in `FUN_0040cbe0`. No class-5 object reaches a wreck in the port (the mine's explosion is class 11), so that branch is not built.
- **The explosion boxes** ([document 166](166-deterministic-sim-11-mines-gates-flags-and-the-edge-guard)) are still float and do not test wrecks.
- **The order of objects inside a cell** is not the original's linked list: vehicles, then wrecks, then the gate, then soldiers and Drones.
- **A soldier's note** of a wreck sliding over him (`+0x58`, `FUN_00433c60`) is not kept.
- **The Stay mark** is still cosmetic, and is always made (`FUN_0040ad10` can refuse when its pool is full; the wreck would then try again next tick).
- **The pieces** roll FxRand where the original draws from its one game generator. Nothing in the game reads them.
- **The crewman's step-out** has a bound of 256 steps; the original's loop has none.
- **A place off the map** is a pseudo-cell with no tile, as for the other movers.

## Where the code is

- Engine `game/wreck.gd`: `step`, `_behave`, `hit`, `met_tile`, `solid`, and the views.
- Engine `game/match_controller.gd`: `_on_vehicle_wrecked`, `_update_wrecks`, `_wrecks_in_cell`, `_wreck_collide`, `_wreck_crew`, `vehicle_blocked`, `_soldier_probe`, `_drone_collide`, `_gate_blocked`, `shell_hits_fx`, `_apply_shell_hits`, `_touched_object_position`.
- Engine `game/vehicle.gd`: `_die`.
- Engine `game/debris_piece.gd`, `game/sim/sim_hash.gd`.
- Engine `tests/wreck_check.gd`; openfire `tools/tests/wreck_fx_check.gd`.

Commits: engine `e2a4524`, openfire `a1071c8` (and `a80aa07`).

**S5.6 is done, and with it S5. Next: S6, the last floats out of the simulation files; S6.1, the vehicle's height and water, is [document 171](171-deterministic-sim-16-height-and-water).**
