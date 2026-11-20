# 118. Worked example: the wreck, its fall, and the Heli's hit reaction

> **Update ([document 170](170-deterministic-sim-15-wrecks-and-debris)):** the two callbacks this document skipped are traced there. The tile callback (`+0x34`, `FUN_0040cea0`) gives the tile 34 damage, blocks, and lands a wreck more than 1.0 up; the hit callback (`+0x3c`, `FUN_0040cbe0`) takes damage off 12.0 hit points and sets the landed flag at 0, but a settled hulk never reaches the landing block, so it keeps its body. The update returns as soon as the wreck settles, and the move goes through `FUN_0042c830`, so the "Still open" item on the wreck's collision test is done. The port now steps the wreck in 16.16.

**Question:** [document 87](87-worked-example-the-vehicle-dying-wreck-sequence) traced a dying vehicle's wreck object and stopped at a contradiction: the wreck class's mover slot (`+0x1c`) reads 0, so a fresh wreck should destroy itself on its first tick. The port guessed a fall (issue #29). Document 87 also found a `0x2000000` flag "written twice and never read", and [document 112](112-worked-example-the-submarine) left the Heli's hit reaction `FUN_0040e830` unbuilt (issue #70). All three are one object, class 6 `Destroyed Vehicle` (table `0x4453e8`; init `0x40c7e0`, end `0x40cbd0`, tick `0x40c8f0`), and the Heli's reaction is what a *surviving* hit does to the same state block, so they are traced together here.

## Step 1: the contradiction was not one

`FUN_0042c290` makes every object. Read in order (the full function is in [document 113](113-worked-example-the-originals-computer-opponents)):

```c
piVar8[6] = *(int *)(class + 0x1c);      // obj+0x18 (the behaviour) := the class's first behaviour (0 for a wreck)
...
iVar9 = (**(code **)(class + 8))(class, obj, extra);   // THEN the class's init callback runs
```

And the wreck's init `FUN_0040c7e0` ends with

```c
*(code **)(param_2 + 0x18) = FUN_0040cc50;   // obj+0x18 := the wreck's first behaviour
FUN_00433910(param_2);                       // the camera's "followed" object for this team := the wreck
return 1;
```

Document 87 read the copy and missed the init that comes after it. A wreck has a mover from its first tick, and `FUN_0040c8f0`'s "no mover" branch (`FUN_0042c0f0`, immediate teardown) is how a wreck ends, not how it starts: a behaviour sets `+0x18 = 0` and the next tick destroys the object.

## Step 2: what the init copies

`FUN_0040c7e0(class, wreck, vehicle)`, the parts that matter:

```c
wreck->heading (+0x4c) = vehicle->heading;        wreck->pitch (+0x70) = vehicle->pitch;
wreck->descriptor (+0x3c) = record->+0x148;        // the live body's own descriptor
wreck->speed (+0x54) = vehicle->speed;             wreck->vz (+0x58) = 0;
if (state->fuel (+0x14) < 1)  wreck->flags |= 0x1000000;       // the vehicle ran out of fuel
copy 6 dwords vehicle+0x5c .. +0x73 into the wreck (the state pointer at +0x60 among them: the wreck shares the vehicle's state block)
wreck->+0x6c = 12.0;  wreck->created (+0x64) = now;
schedule (record->+0x260 ticks) the loss sequence (document 88)
```

Position and height are the arguments `FUN_0040c460` gave `FUN_0042c290` (the vehicle's own). `FUN_0040c460` also sets `wreck->flags |= 0x2000000` when the state's hit points ended below -40 (`hp < -0x280000`). The fuel death in the drive handlers calls `FUN_0042c290(0x4453e8, ...)` directly with the fuel already 0.

**Correction to [document 116](116-worked-example-the-infantry-and-their-grenades) and issue #74's leftovers.** `state+0x14` is the **fuel** (it starts at record `+0x210` and `FUN_0040b980` subtracts `|speed| * dt >> 5` from it; document 54), not the hit points (`state+0x20`). So the wreck flag `0x1000000` means "this vehicle ran out of fuel", and **the crewman of `FUN_0040cd00` climbs out of a hulk whose vehicle ran dry**, not of one that was shot. The port's crewman rule was inverted; it is fixed below.

## Step 3: the three behaviours, then the update

The three behaviours, in the order the object runs them:

```c
FUN_0040cc50(wreck):                                   // tick 1
    if ((wreck->flags & 0x1000000) == 0)               // not a fuel death
        FUN_0042e080(team, x, y, z, death_records[type], 0);   // the death explosion; table 0x4453d8
    wreck->+0x68 = 0;  wreck->behaviour = FUN_0040cca0;

FUN_0040cca0(wreck):                                   // ticks 2..9
    wreck->+0x68 += dt;
    if (wreck->+0x68 > 7) {
        wreck->descriptor = (flags & 0x1000000) ? record->+0x148 : record->+0x160;
        wreck->+0x68 = 0;  wreck->behaviour = FUN_0040cd00;
    }

FUN_0040cd00(wreck):                                   // from tick 10 on
    if (wreck->speed != 0)  wreck->speed = approach(wreck->speed, 0, record->+0x25c * dt);    // friction
    if (wreck->created + 0x2d0 < now)  wreck->behaviour = 0;                                  // 720 ticks: next tick FUN_0042c0f0 removes it
    if (wreck->flags & 0x4000000) {                                                           // settled
        if (wreck->descriptor->shape == 0) { Stay(wreck->pos, wreck->descriptor, 0x3c, 0x2d0); destroy(wreck); }   // no footprint: a ground mark
        else if (wreck->flags & 0x1000000 && (man = FUN_00434950(team, x, y)))  { ...; wreck->flags &= ~0x1000000; }   // the crewman, once
    }
```

The per-tick update `FUN_0040c8f0`:

```c
cat = FUN_0042f280(wreck);                       // 0 land, 1 shallow, 2 deep (0 whenever z > 1.0; document 62)
if (wreck->behaviour == 0) { FUN_0042c0f0(wreck); return; }
wreck->behaviour(wreck);
if (wreck->speed == 0 && wreck->z <= 0 && cat != 2) { wreck->flags |= 0x4000000; return; }    // at rest: settled
dz = approach_down(wreck->vz -= 0x51e * dt, floor -1.0);                                    // FUN_0042a520: gravity 0x51e, fall limit -1.0
(dx, dy) = table[heading >> 16] * speed * dt;
if (z <= 0)        { if (cat != 2) dz = 0; }
else if (z <= -dz) { dz = -z; wreck->flags |= 0x2000000; }                                  // the fall would pass the ground: landed
FUN_0042c830(wreck, dx, dy, dz);                                                            // move, with the collision test
if ((z >> 16) <= -(record->+0x158 >> 16)) { z = ...; destroy; FUN_0042e080(.., 0x444ee8, 0); return; }   // sunk (deep water)
if (wreck->flags & 0x2000000) {                                                             // THE FLAG IS READ HERE
    FUN_0042e080(team, x, y, z, death_records[type], 0);                                    // the death explosion again
    FUN_0042b4e0(pos, team, (z > 10.0 ? 0x44aa90 : 0x44aad0), descriptor, heading, ..);     // the body bursts into FWall pieces
    if (cat != 0)                      { FUN_0042e080(.., 0x444618, 0); destroy; return; }  // landed in water: a splash and gone
    if (wreck->z > 0)                  { destroy; return; }                                  // (still airborne: the pieces carry on)
    if (record->+0x164 != 0)           { wreck->flags &= ~0x2000000; wreck->descriptor = record->+0x164; return; }   // the flat decal
    destroy;
}
```

**The `0x2000000` flag is read, in the last block of the update (the byte `+0xf`, bit 1).** It means "this wreck has hit the ground (or was shot to pieces)" and it triggers the second explosion, the burst of `FWall` pieces ([issue #81](https://github.com/alexdia25/openfire/issues/81), not built), and the swap to the decal. Document 87 searched for `+0xc` reads and the reader tests the high byte.

What the sequence says, in play:

| Vehicle | Sequence |
| --- | --- |
| Tank, Jeep, MSV, standing, shot to 0 to -40 | tick 1 the explosion; settled at once; the body is drawn for 8 ticks; then the decal; one tick later the object becomes a `Stay` mark |
| the same, moving at speed `s` | the same, but it **slides at full speed for the 8 ticks** (friction belongs to the third behaviour) and then slows by 0.1 a tick |
| the same, shot to below -40 | settled-at-rest comes first, so a *standing* wreck never reaches the landing block; a *moving* one explodes again and bursts at tick 1 and is the decal at once |
| out of fuel | no explosion; the body stays 8 ticks and then **stays as a hulk** (descriptor `+0x148`, which has a footprint) for 720 ticks; the crewman steps out; no mark |
| Heli shot down in the air (hit points 0 to -40) | falls as its intact, flat body (12 parts, cels 524-574, no rotor, no pitch or bank: see Step 4), drifting along its heading, 0.02 a tick faster up to 1.0 a tick; **lands after about 75 ticks from 50 units**; explosion, pieces, then the decal (cel 606) |
| Heli shot to below -40 in the air | `0 < z` after the landing block: the **object is removed at once**; only the explosion and the pieces remain |

That last pair matches the footage note in issue #29 (a Heli whose body stays whole, tipped onto a rubble pile) and the "shatters apart" memory: the two are two hit-point ranges.

The numbers (`tools/data/wreck.json`): gravity `0x51e` = 0.01999 a tick a tick (`DAT_0044a318`); fall limit 1.0 (`DAT_0044a31c`); friction record `+0x25c`: `0x1999` (0.0999) for the Tank, Jeep and MSV, `0x7ae` (0.0300) for the Heli; death explosion by type (`0x4453d8`): `0x444c80` (Tank and Heli), `0x444d90` (Jeep), `0x444ea0` (MSV). The three records are two parts of fire and smoke clips (cels 1416/1380/1405/1436 for the Tank, 1222/1484/1365/1523 for the Jeep, 1348/1416/1504/1197 for the MSV) and a sound: `SOUND 15` (`ExplDebris`) for the Tank, MSV and Heli, `SOUND 1` (`Boom`) for the Jeep. That retracts document 87's guess that nothing in the death sequence makes a sound: the sound is in the explosion record, `ExplDebris` has an owner. The sinking splash `0x444ee8` plays `SOUND 3`, `Bubbles`, which also had none.

## Step 4: what the descriptors say about the Heli

`+0x148` is the body descriptor (`0x440b70`, drawn by `0x403550`; its init callback `FUN_004034c0` sets the draw item's pitch from `obj+0x70` and its bank from `state+0x88` **only when the object is a live vehicle, class 1**; for a wreck, class 6, both are 0, so the dying Heli is drawn flat). `+0x160` is `0x440bd0`: **the same twelve parts and corner array, but drawn by `0x41b4b0`**, a draw function that takes an extra rotation (`item+0x20`) and does not build the pitch and bank matrix `FUN_0041b590` makes. After the 8 ticks the dying Heli is therefore drawn by a different function; it carries no pitch either way, so the only open question is what `0x41b4b0` adds (the port keeps drawing the body; `mid_descriptor_is_decal: false` in the pack data). `+0x164` is the decal for all four types. The other three types have `+0x160 == +0x164`, the flat decal. The Heli's single decal (`0x440fa0`) is the large debris field of document 87.

Nothing in the update turns the wreck: the heading never changes. Document 87 and issue #26 expected a "tumble"; there is none. Nothing tilts it: the pitch copied at birth is not read for a wreck (the init callback only reads it for a live vehicle). An earlier version of this document and the port had the nose pitch kept; corrected.

## Step 5: the Heli's hit reaction (issue #70)

Document 87 already read `FUN_0040e830` as "a wobble"; the state offsets are now mapped. `FUN_0040c460` calls it (the record's `+0x238`) only when the hit left the vehicle alive:

```c
FUN_0040e830(class, record, state, hitter):
    state->+0x8c = (rand(0x180) + rand(0x180) - 0x180) * 0x80;            // the spin (document 63: "an angular velocity follows +-0.75")
    if (hitter != 0) {
        mag = (rand(0x100) + 0x80) * 0x80;                                 // 0.25 .. 0.75 units a tick
        state->+0x98 = fixmul(table_x[hitter->heading >> 16], mag);        // the velocity it flies with (document 63)
        state->+0x9c = fixmul(table_y[hitter->heading >> 16], mag);
    }
    return 0;
```

`state+0x8c` is the Heli's angular velocity (`heli_omega`) and `state+0x98/0x9c` its velocity, so the reaction **replaces both**: the Heli spins as hard as the turn keys can make it, and is shoved along the hitter's heading step for 8 to 25 ticks (the velocity eases back at 0.03 a tick a tick). The `hitter` is the first argument of the hit callback's second slot: `FUN_00414e60` (a projectile hit) passes the projectile object, `FUN_0042dd20` (an explosion's damage box) passes the explosion object.

- A bullet's `+0x4c` is the direction it flies, so a shot pushes the Heli the way it was going.
- A lob's (the Jeep's missile, the soldier's grenade) is its **spin**, which `FUN_00415730` advances 3 degrees a tick, not its direction.
- An explosion object's `+0x4c` is cleared by `FUN_0042dba0`: every explosion pushes toward heading step 0, **north**.

Only the Heli's record has the callback; the Tank, Jeep and MSV take hits without a reaction (their `+0x238` is 0).

## Applied in the port

`Wreck` (`game/wreck.gd`) is the object, run by the match, with the numbers from the pack (`vehicles/rf.*/vehicle.json`, `wreck`, built from `tools/data/wreck.json`). One whole tick:

```gdscript
func _step() -> void:
	age += 1
	var cat := _class_here()
	match _stage:
		0:
			if not fuel_out:
				effect.emit(String(_cfg.get("explosion", "")), position)      # FUN_0040cc50: the death explosion
			_wait = 0
			_stage = 1
		1:
			_wait += 1
			if _wait > int(f("settle_ticks", SETTLE_TICKS)) - 1:               # FUN_0040cca0: the counter passes 7
				if not fuel_out and bool(_cfg.get("mid_descriptor_is_decal", true)):
					phase = Phase.DECAL
				_stage = 2
		2:
			_behave(cat)                                                       # FUN_0040cd00
		_:
			finished = true
			return
	if speed == 0.0 and z <= 0.0 and cat != 2:                                 # at rest: settled
		settled = true
		return
	vz = maxf(vz - f("gravity", GRAVITY), -f("terminal_velocity", TERMINAL))   # FUN_0042a520
	var dz := vz
	var move := step_dir(heading_deg) * speed
	if z <= 0.0:
		if cat != 2:
			dz = 0.0
	elif z <= -dz:
		dz = -z
		landed_flag = true                                                     # the 0x2000000 bit
	position += move
	z += dz
	...
	if landed_flag:
		effect.emit(String(_cfg.get("explosion", "")), position)               # the explosion again
		debris.emit(self)                                                      # the FWall pieces (#81, not built)
		if cat != 0:
			effect.emit(String(_cfg.get("landing_splash", "0x444618")), position)
			finished = true
			return
		if z > 0.0:
			finished = true
			return
		landed_flag = false
		phase = Phase.DECAL
```

`Vehicle._die()` snapshots what the init copies (`speed` per tick, `hp`, `fuel_out`, `sink_depth`) before the node can respawn; `MatchController._on_vehicle_wrecked` makes the `Wreck`, forwards its explosions through the same `impact_effect` signal (and so the same sound table: `0x444c80` / `0x444ea0` `ExplDebris`, `0x444d90` `Boom`), and its crewman rule is the fuel one:

```gdscript
func _on_wreck_crew(w: Wreck) -> void:
	if pack.infantry.is_empty():
		return
	_spawn_crewman({"team": 0 if w.team == "tan" else 1, "position": w.position, "heading_deg": w.heading_deg, "polygon": w.polygon})
```

`Wreck3D` draws it: a ghost `Vehicle` (the dying vehicle's type at rest: no pitch, no bank, the turret at rest) through `VehicleRender3D` with the Heli's `rotor` groups hidden (`wreck.body_hidden_groups`), then the decal quads once `phase` is `DECAL`.

The Heli's reaction is a method of the rotor drive module, called by `Vehicle.take_damage` when the shot did not kill:

```gdscript
func on_hit(v: Vehicle, hit_heading_deg: float) -> void:
	v.heli_omega = float((randi() % 0x180) + (randi() % 0x180) - 0x180) * 0x80 / 65536.0
	if not is_nan(hit_heading_deg):
		var push := float((randi() % 0x100) + 0x80) * 0x80 / 65536.0
		v.heli_vel = _dir_for(hit_heading_deg) * push
```

`MatchController` passes the hitter's heading: the projectile's (a lob's spin minus 90 degrees, the original frame), `-90.0` (heading step 0, north) for an explosion's damage box.

Verified by `tests/wreck_check.gd` in the engine (synthetic pack: the order of the sequence, the slide, the fuel hulk and its crewman, the Heli's landing at about 75 ticks, the two overkill cases, water, the reaction) and `tools/tests/wreck_fall_check.gd` (the real pack: the numbers, the snapshot, the ghost body's 14 and 12 parts, the fall from 60 units landing in about 85 ticks). The explosion records `0x444c80`, `0x444d90`, `0x444ea0` and `0x444ee8` were not in `tools/data/explosion_records.json` before (the extractor was only given the records code pointed at directly; the table `0x4453d8` points at the first three, the wreck code at the fourth); they are now, so the sunk vehicle's splash, which the port already tried to play, finally draws.

## Still open

- ~~The `FWall` pieces~~ **Traced and built in [document 119](119-worked-example-the-flying-wreckage)** (only the Heli's body makes pieces).
- ~~The collision test of the wreck's own movement (`FUN_0042c830`)~~ **Traced and built in [document 170](170-deterministic-sim-15-wrecks-and-debris).**
- The Heli's `0x440bd0` descriptor (above) and the lob's initial spin (for the Heli's push from a missile).
- The `Stay` mark's removal (`FUN_0040aca0`): the original removes it only after it has been out of sight 720 ticks past its deadline; the port keeps it.
- The camera's followed object (`FUN_00433910`) while the wreck lives, and what the loss sequence draws over it (document 88) are as before.
