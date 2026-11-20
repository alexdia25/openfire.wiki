# 167. Deterministic sim 12: the gun turrets in 16.16 (stage S5.5b)

**Question:** how does the gun turret step on the original's integers? And what changes when the port steps it the same way ([document 155](155-design-a-deterministic-fixed-point-simulation), issue [#133](https://github.com/alexdia25/openfire/issues/133))?

**The deterministic simulation series:** [document 155](155-design-a-deterministic-fixed-point-simulation) is the plan. Documents [156](156-deterministic-sim-1-the-harness) to [160](160-deterministic-sim-5-sim-state-out-of-the-scene-nodes) are stages S0 to S4. Documents [161](161-deterministic-sim-6-vehicle-movement) to [165](165-deterministic-sim-10-damage-fuel-and-ammunition) are S5.1 to S5.4. [Document 166](166-deterministic-sim-11-mines-gates-flags-and-the-edge-guard) is S5.5a: the mine, the gate, the flag and the edge guard.

**S5.5b is split again.** Document 166 grouped the turrets, soldiers and drones as S5.5b. Each is a larger object with its own trace, so each gets its own stage and document:
- S5.5b (this document): the gun turret;
- S5.5c: the soldiers;
- S5.5d: the Drones.

The turret was first traced in [document 114](114-worked-example-the-gun-turrets) and built in [document 126](126-worked-example-building-the-gun-turrets). This document re-reads its tick, its three behaviours, its muzzle and its tracer for their exact integer form. It found four things the port did differently; documents 114 and 126 are updated.

## Glossary

| Term | Meaning |
|---|---|
| **16.16**, **raw** | As in [document 161](161-deterministic-sim-6-vehicle-movement): 0x10000 is one unit. A **raw unit** is 1/65536. |
| **angle** | 22 bits: 0x400000 is a full turn, 0 is north, clockwise. A **step** is 0x10000 (5.625 degrees, 1/64 of a turn). |
| **dt** | Whole ticks since the last frame (`DAT_00480d2c`): always 1 in the port's fixed tick. |
| **now** | The game clock in ticks (`DAT_00480d38`). |
| **row** | One of the 64 rotation matrices built at start-up (heading rows at `0x48a4b0`, pitch rows at `0x481710`), picked by `angle >> 16`. |
| **tracer** | Projectile type 3. It never flies: its init walks the line of fire at once and answers whether the turret's own cover is in the way ([document 126](126-worked-example-building-the-gun-turrets)). |
| **view** | A float property that reads an integer one (`position` of `pos_fx`), kept for drawing and the tests. |

## The answer, up front

1. **The turret is integers now:** `pos_fx`, `heading_fx`, `pitch_fx`, `rest_heading_fx` (22-bit angles), and whole-tick clocks `now`, `age`, `wake_at`, `next_shot`. `position`, `heading` and `pitch` stay as views.
2. **The bearing is exact, not a whole step.** `FUN_00431d00` calls `FUN_00410b80` (the arctangent) itself; it does not go through `FUN_00422e70`. So the gun lines up on the vehicle's exact direction. The port had rounded it down to the step, up to 5.6 degrees off.
3. **The distance is in whole units** (`FUN_0042cd70`): each difference is shifted down to whole units before squaring, which rounds down. A vehicle 191.5 units north is 192 away (out of range); 191.5 units south is 191 (in range).
4. **Returning, the heading goes home first.** `FUN_00432060` leaves the gun where it is until the heading is home, then levels it. The port did both at once.
5. **The shot leaves at the gun's exact heading and pitch.** The muzzle point is turned by whole-step rows, but the launch passes the full 22-bit angles. The port had passed whole steps.
6. **The tracer counts every hit of its move.** Its callbacks never stop the move, so a tile of the turret's own side anywhere in the first move that meets anything makes the answer 1. The port took the nearest tile first. The tracer's walk now uses the S5.3 integer shot test (`shell_hits_fx`), so a level tracer has a single height, not the old float band of plus or minus 1.5 units.
7. **The nearest-turret bookkeeping is write-only.** `DAT_0044e2c8` / `DAT_0045ae30` are written by TRACK and FIRE and reset by the end handler, and read nowhere else, so they are not ported. This settles a question [document 114](114-worked-example-the-gun-turrets) left open.
8. **No pack-format change.** The pack's turn rates (0.1999969 and 0.0399933 steps a tick) are exactly 0x3333 and 0xa3d.

## Step 1: the tick and WAIT, `FUN_00431ba0` and `FUN_00431ce0`

```c
// FUN_00431ba0, the class tick
if (obj->behaviour != 0 && obj->+0x61 > 0 && (obj->age += dt) < 0x12d) {   // 301
    obj->behaviour(obj);
    return;
}
FUN_0042c0f0(obj);                                                         // remove the object

// FUN_00431ce0, WAIT
if (obj->+0x64 < now) obj->behaviour = FUN_00431d00;                      // TRACK
return 1;
```

*Translation:* each tick the age grows by dt; at 301, or with no behaviour left, the object goes. The tile's draw callback resets the age every frame the tile is seen. `+0x64` is set at creation to `(FUN_0041d3d0(300) & 0xff) + now`, a wait of 0 to 255 ticks.

The port was already this; the clocks are now `int`:

```gdscript
func tick(ticks := 1) -> void:
	if finished:
		return
	now += ticks
	age += ticks
	if state == State.DONE or age >= _keepalive:
		finished = true
		return
	match state:
		State.WAIT:
			if wake_at < now:   # FUN_00431ce0
				state = State.TRACK
```

## Step 2: where it starts, `FUN_004321b0` and `FUN_0042e150`

```c
// FUN_004321b0: the tile's draw callback makes the object
FUN_0042e450(tile, &x, &y);                       // x = (cell & 0x7f) * 32 + 16, y = (cell >> 7) * 32 + 16: the tile's centre
obj = FUN_0042c290(class, team, x << 16, y << 16, 0, target);
FUN_0042e150(tile, &obj->heading, &obj->pitch);
obj->+0x6c = obj->heading;                        // the rest heading

// FUN_0042e150
b = FUN_0042e4c0(tile);                           // the tile's 4-byte block of the 16 x 16 table at 0x45aa20
*heading = (b[3] & 0x3f) << 16;
*pitch   = b[0] << 14;                            // b[0] is rand(25) - 12 stored as a byte
```

*Translation:* the turret stands at the tile's centre in whole units. Its resting heading is a whole step. Its pitch is a quarter step per unit of the stored byte. A negative byte read unsigned and shifted by 14 is the same 22-bit angle as the signed value, for example -3 becomes 0x3f4000.

```gdscript
# game/level_data.gd
_facing_fx.append(Vector2i((vals[3] & 0x3f) << 16, ((vals[0] - 12) << 14) & 0x3fffff))

# game/match_controller.gd, _wake_turrets
var centre_fx := Vector2i((t.x * tsz_i + (tsz_i >> 1)) << 16, (t.y * tsz_i + (tsz_i >> 1)) << 16)   # FUN_0042e450: tile * 32 + 16
var tu := Turret.new(pack.turret, t, id, side, centre_fx, level.facing_fx_at(t.x, t.y), viewer, rng)
```

## Step 3: TRACK, `FUN_00431d00`

The decompiled body, trimmed of the bookkeeping (Step 6):

```c
target = obj->+0x2c;
if (target == 0) { obj->behaviour = FUN_00432060; return 1; }                         // RETURN
want = (FUN_00410b80(obj->x - target->x, obj->y - target->y) >> 2) - 0x100000 & 0x3fffff;
dist = FUN_0042cd70(&obj->pos, &target->pos);
// the heading turns toward want by 0x3333 * dt the short way; a step that crosses want lands on it
if (obj->heading == want) {
    if (dist < 0xc00000) {                                                            // 192 units
        aim = FUN_00410b80(dist, obj->+0x70[2] - target->z) >> 2;                     // the muzzle's height above the vehicle
        if (aim < 0x3a0000 && 0x60000 < aim) aim = (aim < 0x200001) ? 0x60000 : 0x3a0000;
        fire_ready = 1;
    }
}
// the pitch turns toward aim (0 when not fire_ready) by 0xa3d * dt, the same way
if (fire_ready && obj->+0x68 < now) obj->behaviour = FUN_00431f70;                   // FIRE
```

And the distance, from its disassembly (`FUN_0042cd70`; the call passes the turret first and the vehicle second):

```c
dx = (b->x - a->x) >> 16;  dy = (b->y - a->y) >> 16;      // SAR: rounds down
return FUN_00410df0(dx * dx + dy * dy) << 16;            // FILD, FSQRT, _ftol: the whole square root
```

*Translation:*
- **The bearing** is the arctangent of the turret minus the vehicle, a quarter turn back, at full precision. [Document 114](114-worked-example-the-gun-turrets) had read it as `FUN_00422e70`, the 64-step direction; the code calls `FUN_00410b80` directly. This is `Projectile.bearing_fx`, which S5.2 already traced.
- **The distance** is whole units, rounded down per axis. That is `Projectile.distance_fx(turret, vehicle)`; the order matters, because rounding down a negative difference makes it larger.
- **The aim** is the angle of the muzzle's height above the vehicle over that distance, `Fx.atan2(height, dist) >> 2`. Steeper than 6 steps either way is cut to 6 steps (0x60000 down, 0x3a0000 up).
- **Both turns** are `FUN_004319e0`'s rule, which the port has as `Projectile.turn_toward_fx` (S5.2).

```gdscript
func _track(ticks: int) -> void:
	if not _alive_target():
		state = State.RETURN   # the link was cleared: FUN_00432060
		return
	var tp: Vector2i = target.get("pos_fx")
	var want := Projectile.bearing_fx(pos_fx, tp)
	var dist := Projectile.distance_fx(pos_fx, tp)
	heading_fx = Projectile.turn_toward_fx(heading_fx, want, _turn_fx * ticks)
	var aim := 0
	var lined_up := false
	if heading_fx == want and dist < _range_fx:
		aim = Fx.atan2(Fx.wrap32(_muzzle_fx[2] - int(target.call("z_fx"))), dist) >> 2
		if aim > _limit_fx and aim < 0x400000 - _limit_fx:
			aim = _limit_fx if aim <= 0x200000 else 0x400000 - _limit_fx
		lined_up = true
	pitch_fx = Projectile.turn_toward_fx(pitch_fx, aim, _pitch_rate_fx * ticks)
	if lined_up and next_shot < now:
		state = State.FIRE
```

## Step 4: FIRE and the muzzle, `FUN_00431f70` and `FUN_00415480`

```c
// FUN_00431f70
if (obj->+0x2c == 0) { obj->behaviour = FUN_00431d00; return 1; }      // no target: back to TRACK
FUN_00415480(&obj->pos, obj->+0x70, obj->heading, obj->pitch, 3, team, obj);   // the tracer
if (DAT_0048c310 == 0) {
    FUN_00415480(&obj->pos, obj->+0x70, obj->heading, obj->pitch, 4, team, obj);   // the missile
    obj->+0x68 = now + 0x3c;
} else
    obj->+0x68 = now + 0x1e;
obj->behaviour = FUN_00431f70 -> FUN_00431d00;

// FUN_00415480(pos, block, heading, pitch, type, team, owner)
if ((type_table[type].flags & 1) == 0) {
    off = block * heading_row[heading >> 16];                        // FUN_0041e770: the whole block, x y z
} else {
    off = (block[0], block[1], 0);
    if (pitch == 0) off = off * heading_row[heading >> 16];
    else            off = off * (pitch_row[pitch >> 16] * heading_row[heading >> 16]);   // FUN_00410d00
    off.z += block[2];
}
FUN_0042c290(class, team, pos.x + off.x, pos.y + off.y, pos.z + off.z, &{owner, type, heading, pitch});
```

*Translation:* the muzzle point uses whole-step rows. The tracer and the missile both have flag 1, so only the block's (x, y) is turned, by the pitch row and then the heading row, and its height is added after. The new projectile, though, receives the full 22-bit heading and pitch in its launch record. The port had launched it at whole steps.

```gdscript
# game/turret.gd
func muzzle_fx(pitched := true) -> Dictionary:
	var m := Projectile.heading_matrix(heading_fx)
	var v := PackedInt32Array([_muzzle_fx[0], _muzzle_fx[1], 0])
	var add_z := _muzzle_fx[2]
	if not pitched:
		v[2] = _muzzle_fx[2]
		add_z = 0
	elif pitch_fx != 0:
		m = Fx.mat_mul(Projectile.pitch_matrix(pitch_fx), m)
	var r := Fx.transform(v, m)
	return {"pos_fx": Vector2i(Fx.wrap32(pos_fx.x + r[0]), Fx.wrap32(pos_fx.y + r[1])), "z_fx": Fx.wrap32(r[2] + add_z)}

# game/match_controller.gd, _turret_fire
var m := tu.muzzle_fx(_type_pitched(type))
p.pos_fx = m["pos_fx"]
p.z_fx = m["z_fx"]
p.prev_fx = p.pos_fx
p.prev_z_fx = p.z_fx
p.start_pitched_fx(tu.pitch_fx, 0)
p.heading_fx = tu.heading_fx
```

## Step 5: the tracer, `FUN_00414ef0`

[Document 126](126-worked-example-building-the-gun-turrets) traced the tracer's purpose. Here is its loop, and what its callbacks return:

```c
DAT_0048c310 = 0;
obj->+0x64 = (0, -0x200000, 0) * (pitch == 0 ? heading_row : pitch_row * heading_row);   // 32 units a move
FUN_0042c720(obj);                                              // into the world at the muzzle
n = (type.lifetime * type.speed) >> 21;                         // 90 * 0x60000 >> 21 = 16
do {
    if (n < 1 || FUN_0042c830(obj, &obj->+0x64) != 0 || obj->z < 0) break;   // move and collide
    n--;
} while (DAT_0048c310 == 0);
if (DAT_0048c310 < 0) DAT_0048c310 = 0;

// 0x4150c0, the tile callback
if (tile team == obj->team) { DAT_0048c310 = 1; return 0; }
if (DAT_0048c310 == 0) DAT_0048c310 = -1;
return 0;

// 0x415060, the object callback
if (other == owner) return 0;
if (DAT_0048c310 == 0) DAT_0048c310 = -1;     // (a test against the view's followed object never matches a tracer)
return 0;
```

*Translation:*
- **The tracer's shape is the shell's.** Its descriptor `0x454410` has the same collision block (`0x454310`) and reach (`0x8000`) as the shell's `0x4547f0`, so `shell_hits_fx` is its collision test.
- **A callback that returns 0 does not stop the move.** So every tile and object the move meets runs its callback. An own-side tile sets 1 whatever came before it in that move; anything else sets -1 only if nothing was set. The answer is 1 if the first move that meets anything meets a tile of the turret's own side, wherever it is in the scan.
- **The ground test comes after the move.** A move that ends below the ground still counts what it met.

```gdscript
func _probe_line_fx(pos: Vector2i, z: int, heading: int, pitch: int, type: int, team: int, shooter: Object) -> int:
	...
	var steps := (int(row["lifetime_ticks"]) * Pack.fx(row["speed_units_per_tick"])) >> 21
	var m := Projectile.heading_matrix(heading)
	if pitch != 0:
		m = Fx.mat_mul(Projectile.pitch_matrix(pitch), m)
	var v := Fx.transform(PackedInt32Array([0, -0x200000, 0]), m)
	var result := 0
	while steps >= 1:
		var to := Vector2i(Fx.wrap32(pos.x + v[0]), Fx.wrap32(pos.y + v[1]))
		var z_to := Fx.wrap32(z + v[2])
		for h in shell_hits_fx(pos, z, to, z_to, shooter):
			if h.has("tile") and not h.get("gate", false) and level.get_variant(h["tile"].x, h["tile"].y) == team:
				result = 1
			elif result == 0:
				result = -1
		pos = to
		z = z_to
		if z < 0 or result != 0:
			break
		steps -= 1
	return 1 if result > 0 else 0
```

The Drone still uses the float probe (`_probe_line`) until S5.5d.

## Step 6: RETURN, `FUN_00432060`, and the bookkeeping

```c
if (obj->heading != obj->+0x6c) {
    turn obj->heading toward +0x6c by 0x3333 * dt;
    if (obj->heading != obj->+0x6c) return 1;          // not home yet: the gun is not touched
}
if (obj->pitch != 0) {
    turn obj->pitch toward 0 by 0xa3d * dt;
    if (obj->pitch != 0) return 1;
}
obj->behaviour = 0;                                    // the next tick removes the object
```

*Translation:* the gun waits while the heading turns home. On the tick the heading arrives the code falls through, so the gun starts down in that same tick. The port had turned both at once.

```gdscript
func _return(ticks: int) -> void:
	if heading_fx != rest_heading_fx:
		heading_fx = Projectile.turn_toward_fx(heading_fx, rest_heading_fx, _turn_fx * ticks)
		if heading_fx != rest_heading_fx:
			return
	pitch_fx = Projectile.turn_toward_fx(pitch_fx, 0, _pitch_rate_fx * ticks)
	if pitch_fx == 0:
		state = State.DONE
```

**The bookkeeping.** TRACK and FIRE both keep, per team, the smallest turret-to-vehicle distance this tick (`DAT_0044e2c8`) and that turret's position (`DAT_0045ae30`). `FindDataXrefs.java` finds them written in `FUN_00431d00` and `FUN_00431f70` and reset in the end handler `FUN_00431be0`, and read nowhere. Nothing uses them, so the port leaves them out.

## The golden check

Five scenes on RFMAP002 round the team-1 turret at (45, 44), each with the match seed fixed, logging every awake turret's state, heading, pitch and next-shot time on every tick, every shot and every tracer answer:
- a Tank standing 120 units south;
- a Tank standing 180 units away to the north-east;
- a Tank driving;
- a Jeep driving;
- a Tank that teleports out of view at tick 350.

Before and after:
- **Wakes** are identical in every scene: the same turrets, the same ticks, the same facings.
- **The heading** lands on the exact bearing. Against a standing vehicle it differs from the old one by less than a step (at most 0xfd9c).
- **The aim at rest** differs by up to 282 raw units (a quarter of a degree) against a standing vehicle: the distance is now whole units, rounded down per axis. Where the distance is the same the aim differs by at most 1 raw unit (integer arctangent against the float one).
- **The shots carry the gun's exact pitch,** for example 0xa3d one tick into the turn, where the old ones carried the whole step (0).
- **Shot positions** move by up to 22 raw units (integer rows against float trig).
- **First shots** come a few ticks earlier or later (557 against 561, 613 against 609), because the turn to the exact bearing is a different length.
- **The return** is longer: in the driving scene the turret at (47, 41) holds its gun for 19 ticks while the heading turns home, then levels it (19 x 0xa3d = 49,799 raw units of pitch later), and it sleeps at 425 instead of 406.
- **Tracer answers** change for two reasons:
  - *The tracer's height.* The old float probe gave the tracer the shell's band of plus or minus 1.5 units and asked both masks. The integer test gives a level move a single height and asks only the mover's mask ([document 164](164-deterministic-sim-9-collision)). In the far scene at tick 389 the turret at (45, 44) fires along heading 0xa02ba at height 24.4: the old probe met the neighbouring turret at (53, 39), whose shape tops out at 24.0, and answered 1 (no missile); the new one passes over it and answers 0 (missile).
  - *Every hit of the move counts.* At tick 656 in the Jeep scene the turret at (41, 44) sends its tracer: the first move meets a neutral tile (40, 43) and the turret's own tile (41, 43) together. The old probe took the nearer, neutral one (0, missile); the original's callback sets 1 for the own-side tile whatever the order (no missile, a 30-tick wait).
- **Counts:** the standing-south scene has the same 16 shots and the same 24 answers; the far scene 20 shots against 19; the Jeep scene 6 missiles against 9.
- **The vehicles' hit points** are identical except in the far scene, where the missiles differ.

## Tests

- New engine check `turret_fx_check`:
  - the heading lands on the exact bearing, between steps;
  - the pack gives 0x3333, 0xa3d, 0x60000 and 0xc00000;
  - the aim is `atan2(24.5, dist) >> 2`, clamped to 0x60000 and 0x3a0000;
  - 191.5 units north is out of range and 191.5 south is in range;
  - shots every 62 ticks;
  - the return holds the gun while the heading turns, starts it down on the arrival tick, and ends level;
  - `facing_fx_at` against `facing_at`;
  - the muzzle at heading east, inside a step, and 4 steps down.
- `turret_check` uses the 16.16 fields (a fake vehicle with `pos_fx` and `z_fx()`), integer clocks and the integer turn helper. Its probe cases pass under the new rule.
- openfire `turret_pack_check` expects the exact bearing.
- `float_lint_check`: `turret.gd` drops from 69 floats to 15 and `match_controller.gd` by 6; `drone.gd` gains 12 because the float turn helper moved there from `Turret` (`Drone.turn_steps`, until S5.5d).
- Engine 59 of 59, openfire 73 of 73.

## Known differences from the original, kept

- **The tile's hit-point byte** (`+0x61`, the tick's second test) is not mirrored: the port removes the object when the tile is destroyed (`_remove_turret`), which has the same effect.
- **The wake** is the port's square round the vehicle (or the game's view polygon), not the original's view; [document 114](114-worked-example-the-gun-turrets) describes the choice. Its test is still floats, but it decides only which tiles wake, and a fixed square gives the same answer on every machine.
- **The tracer** meets tiles, gates and vehicles; soldiers, Drones and mines are not in the shot test yet (as for shells). (Soldiers are since [document 168](168-deterministic-sim-13-the-foot-soldiers).)
- **The flying pieces of a destroyed turret** still use float rotations (debris is a later stage).

## Where the code is

- Engine `game/turret.gd`: `pos_fx`, `heading_fx`, `pitch_fx`, `rest_heading_fx`, `tick`, `_track`, `_fire`, `_return`, `muzzle_fx`.
- Engine `game/level_data.gd`: `facing_fx_at`.
- Engine `game/match_controller.gd`: `_wake_turrets`, `_turret_fire`, `_turret_probe`, `_type_pitched`, `_probe_line_fx`.
- Engine `game/drone.gd`: `turn_steps` (the float turn, moved from `Turret`).
- Engine `tests/turret_fx_check.gd`.

Commits: engine `9a00860`, openfire `96d96f3`.

**Next: S5.5c, the soldiers ([document 168](168-deterministic-sim-13-the-foot-soldiers)).**
