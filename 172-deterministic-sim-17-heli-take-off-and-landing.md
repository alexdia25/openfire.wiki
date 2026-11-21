# 172. Deterministic sim 17: the Heli's take-off and automatic landing in 16.16 (stage S6.2)

**Question:** the Heli's start-up, take-off and automatic landing were the last float-driven part of its behaviour. The landing slid the position and heading by a float fraction of the height, and the match controller ran the rotor spin-down and the gear timer. What do the original's handlers do on their integers, in what order within the tick, and what changes when the port does the same ([document 155](155-design-a-deterministic-fixed-point-simulation), issue [#133](https://github.com/alexdia25/openfire/issues/133))?

**The deterministic simulation series:** [document 155](155-design-a-deterministic-fixed-point-simulation) is the plan. Documents [156](156-deterministic-sim-1-the-harness) to [160](160-deterministic-sim-5-sim-state-out-of-the-scene-nodes) are stages S0 to S4, and documents [161](161-deterministic-sim-6-vehicle-movement) to [170](170-deterministic-sim-15-wrecks-and-debris) are S5. S6 takes the last floats out of the simulation files before the check goes into CI. It is split into sub-stages, one per area: **S6.1** the height and water ([document 171](171-deterministic-sim-16-height-and-water)); **S6.2** (this document) the Heli's take-off and automatic landing; **S6.3** the weapons, gun mount and cooldowns; **S6.4** the explosion boxes, the road assist and the rest of the match controller; and last, **S6.5**, the CI runs on Linux, Windows and the web.

The start-up was traced in [document 79](79-worked-example-the-helis-startup-sequence), the landing in [document 77](77-worked-example-docking-and-undocking) and [document 86](86-worked-example-the-helis-landing-sequence), the flight in [document 63](63-worked-example-helicopter) and [document 162](162-deterministic-sim-7-heli-flight), and the vehicle update `FUN_0040b980` in [document 171](171-deterministic-sim-16-height-and-water). This document re-reads the handlers on the integers and finds five things the port had wrong: start-up stage 3 is a **take-off with no control**, not the flight's climb; the vehicle's buttons run **after** its move for the Heli too; the landing is started by the vehicle's **own dock test** and run by its **own handlers**; the descent moves in **whole units of height**; and the rotor is stepped round to **angle 0** before the gear stage. Those documents are updated.

## Glossary

| Term | Meaning |
|---|---|
| **16.16**, **raw** | As in [document 161](161-deterministic-sim-6-vehicle-movement): 0x10000 is one unit. A **raw unit** is 1/65536. |
| **heading** | `obj+0x4c`, 22 bits: 0x400000 is a full turn, 0x10000 one 5.625-degree step. The port's `heading_fx`. |
| **state handler** | `state+0xc`: run first in `FUN_0040b980` each tick. When it returns non-zero (**busy**), nothing else of the vehicle runs that tick. |
| **drive** | `state+0x10`: the drive handler, run after the state handler. The Heli's flight drive is `FUN_0040e0e0`. |
| **gear accumulator** | `state+0x58`: counts up from 0 to 0x10000 in start-up stage 1 and back down to 0 in the landing's gear stage. The port's `heli_gear_fx`. |
| **rotor spin**, **rotor angle** | `state+0x84` (`heli_rotor_fx`, 0x40000 in flight) and `state+0x80` (`heli_rotor_angle_fx`), which the spin is added to each tick. |
| **take-off** | `FUN_0040e9c0`, start-up stage 3: the Heli rises to the ceiling with no control. |
| **the dock test** | The block in `FUN_0040b980` after the move: not moving, on its own pad tile and within its tolerance; a button press installs the record's dock handler (`record+0x258`, the Heli's `0x40eb00`). |
| **moving** | `local_c` in `FUN_0040b980` after the move: the speed `obj+0x54` is not 0, or the heading changed in more than its low 4 bits. |
| **slot parity** | Bit 0 of `obj+8`, whose low 9 bits are the object's slot in the object pool. |
| **view** | A float property that reads an integer one (`rotor_speed_steps` of `heli_rotor_fx`), kept for drawing and the tests. |

## The answer, up front

1. **The start-up is three state handlers, all busy:** `FUN_0040e8c0` counts the gear accumulator up by 0x49b a tick (56 ticks, then the "Heli" sound); `FUN_0040e930` ramps the rotor spin by 0x666 a tick to 0x40000 (161 ticks); `FUN_0040e9c0` is the **take-off**.
2. **The take-off has no control.** Each tick the Heli moves 0x4000 along +x and 0x8000 up through the mover (blocked, it does not move at all), and its heading turns by +0x4000 or −0x4000 depending on its slot parity. Its pitch and bank come from two tables indexed by whole units of height. At the ceiling (0x320000) they are 0 and flight begins the next tick. The port had stage 3 as the flight's own climb, with the keys and the buttons live. [Document 79](79-worked-example-the-helis-startup-sequence) read the tables as the climb's tilt against time: they are by height, and only for the take-off.
3. **The Heli's buttons run after its move**, as for every vehicle (`FUN_0040b980`). The port had a "weapons first" order for the Heli; that was never traced, and it is gone.
4. **The landing is the Heli's own.** The dock test installs `0x40eb00` as the state handler. The next tick it keeps the cell and makes the drive the **brake** `FUN_0040eb40`: the flight drive with no input and no hover drift, until the velocity is exactly 0. Then the **descent** `FUN_0040ec30`: 0x8000 down a tick, the heading at step 24 plus an offset times the **whole units** of height, the position at the cell's centre plus an offset times the same. So it lands exactly on the pad's centre at heading 0x180000, moving and turning in whole-unit steps. The match controller no longer runs any of it; it docks the vehicle when the gear stage ends.
5. **The buttons are live during the descent** (the descent does not clear the input), and dead during the brake (the brake sets the input to 1, no throttle).
6. **The rotor spin-down** `FUN_0040ecd0` slows the spin by 0x666 a tick to 0x8000, then steps the rotor 0x8000 at a time until its angle reaches or passes 0: then the "Servo" sound, angle and spin 0. **The gear stage** `FUN_0040ede0` counts the accumulator back down by 0x49b (56 ticks); then the vehicle docks (`FUN_0042f110`).
7. **One port choice:** the take-off's turn direction comes from the object's slot parity in the original's object pool, which depends on every object created and freed before the Heli. The port has no pool; it takes the parity of the game tick the Heli is created on, as arbitrary and as deterministic.

## Step 1: the start-up, `FUN_0040e8c0` and `FUN_0040e930`

The record's state block is copied from its template every time a vehicle is created (`FUN_0040b700`, 0x50 dwords), so the Heli's state handler is `FUN_0040e8c0` and its counters are 0 each time it leaves the pad.

```c
// FUN_0040e8c0 (ForceDecompile.java 40e8c0): start-up stage 1
state->gear += 0x49b;                                   // state+0x58
if (0x10000 < state->gear) {
    play_sound(0x44b550);                               // "Heli"
    obj->descriptor = PTR_PTR_004460b8;                 // the flying model
    state->gear = 0x10000;
    state->handler = FUN_0040e930;
}
return 1;                                               // busy

// FUN_0040e930: stage 2
state->spin += 0x666;                                   // state+0x84
if (0x3ffff < state->spin) { state->handler = FUN_0040e9c0; state->spin = 0x40000; }
state->angle = (state->angle + state->spin) & 0x3fffff; // state+0x80
return 1;
```

```gdscript
	if v.heli_spinup_stage == 1:
		v.heli_gear_fx += fx("startup_rate_a")
		if v.heli_gear_fx > 0x10000:
			v.sound_cue.emit("Heli")   # sound 0x44b550 (document 82)
			v.heli_gear_fx = 0x10000
			v.heli_spinup_stage = 2
		return true
	if v.heli_spinup_stage == 2:
		v.heli_rotor_fx += fx("startup_rate_b")
		if v.heli_rotor_fx > 0x3ffff:
			v.heli_rotor_fx = 0x40000
			v.heli_spinup_stage = 3
		_turn_rotor(v)
		return true
```

0x49b × 56 = 0x10218 is the first sum past 0x10000, and 0x666 × 161 = 0x405e6 the first past 0x3ffff. The port's float progress views (`_heli_spinup_progress`, `heli_landing_gear_progress`, `rotor_speed_steps`) now read these integers.

## Step 2: the take-off, `FUN_0040e9c0`

```c
// FUN_0040e9c0: start-up stage 3
int delta[3] = { DAT_00445494, 0, 0x8000 };            // 0x4000 along +x, 0 , 0x8000 up
if (0x31ffff < delta[2] + obj->z) delta[2] = 0x320000 - obj->z;
FUN_0042c830(obj, delta);                               // the mover: blocked, nothing moves
if (obj->z < 0x320000) {
    if (obj->z < 0) obj->z = 0;
    obj->pitch = (char)table_4454a0[obj->z >> 16] << 15;   // obj+0x70
    state->bank = (char)table_4454d8[obj->z >> 16] << 16;  // state+0x88
} else {
    obj->z = 0x320000; obj->pitch = 0; state->bank = 0;
    state->handler = FUN_0040eab0;                      // flight from the next tick
}
obj->heading = (obj->heading + ((obj[8] & 1) ? 0x4000 : -0x4000)) & 0x3fffff;
state->angle = (state->angle + state->spin) & 0x3fffff;
return 1;                                               // busy: no drive, no buttons
```

`DAT_00445494` is 0x4000 (DumpDwords). The two tables are 56 signed bytes each, read with DumpDwords at 0x4454a0 and 0x4454d8: the pitch rises to 7 steps (× 0x8000, so 3.5 steps) at 12 to 16 units of height and is 0 from 39 units; the bank dips to −2, rises to +3 at 28 and 29 units and is 0 from 34.

```gdscript
func _take_off(v: Vehicle) -> void:
	var ceiling := fx("ceiling")
	var dz := fx("climb")
	if v.height_fx + dz > ceiling - 1:
		dz = ceiling - v.height_fx
	var target := v.pos_fx + Vector2i(CLIMB_DRIFT, 0)
	var tz := v.height_fx + dz
	if not v.blocked_test.is_valid() or not v.blocked_test.call(v, target, v.heading_fx, tz):
		v.pos_fx = target
		v.height_fx = tz
	if v.height_fx < ceiling:
		if v.height_fx < 0:
			v.height_fx = 0
		var u := v.height_fx >> 16
		v.heli_climb_pitch_fx = int(CLIMB_PITCH[u]) << 15
		v.bank_fx = int(CLIMB_BANK[u]) << 16
	else:
		v.height_fx = ceiling
		v.heli_climb_pitch_fx = 0
		v.bank_fx = 0
		v.heli_spinup_stage = 0
	v.heading_fx = (v.heading_fx + v.heli_spin_fx) & 0x3fffff
	_turn_rotor(v)
```

`Vehicle.pitch_deg()` draws `heli_climb_pitch_fx` during the take-off, and otherwise `mul(speed, 0x18000)`, which is `obj+0x70` as the flight drive sets it.

**The slot parity.** `FUN_0042c040` numbers the object pool's 511 slots from 1, and `FUN_0042c290`, which takes a slot for a new object, keeps `obj[8] & 0x1ff | serial`. So bit 0 of `obj+8` is the parity of whichever slot was free, which depends on every object created and freed so far in the match. **PORT CHOICE:** `RotorDrive.start()` takes the parity of `v.game_tick` instead:

```gdscript
	v.heli_spin_fx = 0x4000 if (v.game_tick & 1) != 0 else -0x4000
```

## Step 3: the vehicle update's order, and the dock test

[Document 171](171-deterministic-sim-16-height-and-water) gave `FUN_0040b980`'s order: the state handler (busy: return), the drive, the fuel, the move, **moving**, the zone, the dock test, the buttons, the water handler. Nothing in it is particular to the Heli: the Heli's buttons run after its move, like every vehicle's. The port had a `WEAPONS_FIRST` flag on the rotor drive that ran the Heli's weapons before its drive; it is removed.

```c
// FUN_0040b980 after the move (DecompileMany.java 40b980), reduced
moving = obj->speed != 0 || ((obj->heading ^ heading_at_start) & 0xfffffff0) != 0;
...
if (!moving && (obj->cell->art & 0x7f) == own_pad) {
    int dx = (obj->x & 0x1f0000) - 0x100000, dy = (obj->y & 0x1f0000) - 0x100000;
    if (-tol <= dx && dx <= tol && -tol <= dy && dy <= tol) {       // tol = record+0x254
        if ((state->input & 0x920) == 0) FUN_0040b400(obj->team);  // untraced: S6.4
        else if (record[0x258] == 0) { if (record->type != 3) FUN_0042f110(obj); }  // dock now
        else state->handler = record[0x258];                        // the Heli: 0x40eb00
        goto water;                                                 // no buttons this tick
    }
}
if (state->input & 0xe0 && record->button1) record->button1(...);
...
water:
```

`obj+0x54` is the flight drive's speed (the throttle), not the drift: a Heli drifting on the pad with no throttle and a steady heading is "not moving" and docks on a press.

```gdscript
static func _set_moving(v: Vehicle, heading_start: int) -> void:
	v.moving = v.speed_fx != 0 or ((v.heading_fx ^ heading_start) & ~0xf) != 0
```

The port had a drift threshold for "moving"; it is gone. In the match controller the Heli's branch of `_begin_dock` now only starts the vehicle's own landing:

```gdscript
	if v.lands_before_docking():
		ps.dock_state = 1
		v.begin_heli_landing()
		return
```

and `_update_slot_dock` docks it (`_do_dock`) when `v.heli_landing == 5`, the gear stage's end. The old dock states 3 and 4 (rotor down, gear), the match's `HELI_LAND_RATE` and the slot's `land_from`, `land_heading_from` and `land_z0` are removed.

## Step 4: the brake, `0x40eb00` and `FUN_0040eb40`

```c
// FUN_0040eb00 (ForceDecompile.java 40eb00): the next tick's state handler
state->cell = obj->cell;                                // state+0x5c
state->drive = FUN_0040eb40;
state->handler = FUN_0040eab0;                          // the rotor turns
state->angle = (state->angle + state->spin) & 0x3fffff;
return 0;                                               // not busy: the brake runs this tick

// FUN_0040eb40 (DecompileMany.java 40eb40)
state->input = 1;                                       // no throttle, no keys, no buttons
state->drift_x = state->drift_y = 0;                    // state+0x90/+0x94, the hover drift
r = FUN_0040e0e0(...);                                  // the flight drive
if (state->vel_x == 0 && state->vel_y == 0) {           // state+0x98/+0x9c
    d = (0x180000 - obj->heading) & 0x3fffff;
    state->turn = d < 0x200001 ? mul(-d, 0x51e) : -mul(d - 0x400000, 0x51e);   // state+0x8c
    centre = FUN_0042e480(state->cell);
    state->rate_x = mul(obj->x - centre.x, 0x51e);      // state+0x90
    state->rate_y = mul(obj->y - centre.y, 0x51e);      // state+0x94
    state->drive = FUN_0040ec30;
    obj->speed = 1;
}
return r;
```

`FUN_00410b70` is `(a × b) >> 16` in 64 bits, the port's `Fx.mul`; `FUN_0042e480` is a cell's centre, `(x & 0x7f) × 0x200000 + 0x100000`. 0x51e is 1/50: the offsets are spread over 50 units of height. The state handler is `0x40eab0` from now on, so the rest of the brake and the descent are not busy.

```gdscript
	var brake := v.heli_drive == 1
	if brake:
		v.input_state = InputWord.NO_THROTTLE
		v.heli_wobble_fx = Vector2i.ZERO
	...
	var vel := v.heli_vel_fx
	if brake and vel == Vector2i.ZERO:
		_begin_descent(v)
```

```gdscript
func _begin_descent(v: Vehicle) -> void:
	var d := (LAND_HEADING - v.heading_fx) & 0x3fffff
	if d < 0x200001:
		v.heli_land_turn_fx = Fx.mul(-d, LAND_PER_UNIT)
	else:
		v.heli_land_turn_fx = -Fx.mul(d - 0x400000, LAND_PER_UNIT)
	var pad := _land_pad(v)
	v.heli_land_rate_fx = Vector2i(Fx.mul(v.pos_fx.x - pad.x, LAND_PER_UNIT), Fx.mul(v.pos_fx.y - pad.y, LAND_PER_UNIT))
	v.heli_drive = 2
	v.speed_fx = 1
```

The input is set to 1 before the dock test and the buttons read it, so nothing fires while braking. The flight drive still climbs toward the ceiling during the brake.

## Step 5: the descent, `FUN_0040ec30`

```c
// FUN_0040ec30 (DecompileMany.java 40ec30)
centre = FUN_0042e480(state->cell);
z1 = obj->z - 0x8000;
if (z1 < 0) { state->handler = FUN_0040ecd0; z1 = 0; }   // the rotor spin-down, next tick
u = z1 >> 16;                                             // whole units
obj->heading = (state->turn * u + 0x180000) & 0x3fffff;
delta[0] = state->rate_x * u - obj->x + centre.x;
delta[1] = state->rate_y * u - obj->y + centre.y;
delta[2] = z1 - obj->z;
obj->speed = 1;
return 1;                                                 // FUN_0040b980 moves by delta
```

```gdscript
func _descend(v: Vehicle) -> void:
	var heading_start := v.heading_fx
	var z1 := v.height_fx - LAND_RATE
	if z1 < 0:
		v.heli_landing = 3
		z1 = 0
	var u := z1 >> 16
	v.heading_fx = (v.heli_land_turn_fx * u + LAND_HEADING) & 0x3fffff
	var d := _land_pad(v) + v.heli_land_rate_fx * u - v.pos_fx
	v.speed_fx = 1
	v.drive_moved = 1
	if v.burn_fuel(v.speed_fx):
		return
	v.move_step(d, z1 - v.height_fx, heading_start)
	_set_moving(v, heading_start)
```

Because `u` is whole units and the height falls half a unit a tick, the heading and the position change every other tick. At height 0 they are exactly the cell's centre and heading 0x180000 (step 24). The descent does not touch the input, so the buttons fire during it. The descent counts as moving (`obj+0x54` is 1), so the dock test does not run again.

## Step 6: the rotor and the gear, `FUN_0040ecd0` and `FUN_0040ede0`

```c
// FUN_0040ecd0
state->spin -= 0x666;
if (state->spin < 0x8001) {
    state->spin = 0x8000;
    before = signed22(-state->angle);
    state->angle = (state->angle + 0x8000) & 0x3fffff;
    after = signed22(-state->angle);
    if ((0 < before || after < 0) && (before < 0 || 0 < after)) return 1;   // not there yet
    play_sound(0x44b808);                                // "Servo"
    state->angle = 0; state->handler = FUN_0040ede0; state->spin = 0;
} else state->angle = (state->angle + state->spin) & 0x3fffff;
return 1;

// FUN_0040ede0
state->gear -= 0x49b;
if (state->gear < 0) { state->gear = 0; ...; FUN_0042f110(obj); }   // dock
return 1;
```

The "not there yet" test is true unless the angle's distance to 0 changed sign or became 0 in this step: the rotor stops on its resting angle. The port did not reproduce that alignment before (a port choice in [document 86](86-worked-example-the-helis-landing-sequence)); it does now.

```gdscript
func _rotor_down(v: Vehicle) -> void:
	var floor_fx := fx("landing_floor")
	var r := v.heli_rotor_fx - fx("startup_rate_b")
	v.heli_rotor_fx = r
	if r >= floor_fx + 1:
		v.heli_rotor_angle_fx = (r + v.heli_rotor_angle_fx) & 0x3fffff
		return
	v.heli_rotor_fx = floor_fx
	var before := _signed22(-v.heli_rotor_angle_fx & 0x3fffff)
	v.heli_rotor_angle_fx = (floor_fx + v.heli_rotor_angle_fx) & 0x3fffff
	var after := _signed22(-v.heli_rotor_angle_fx & 0x3fffff)
	if ((before > 0 or after < 0) and (before < 0 or after > 0)):
		return
	v.sound_cue.emit("Servo")   # sound 0x44b808
	v.heli_rotor_angle_fx = 0
	v.heli_rotor_fx = 0
	v.heli_landing = 4
```

```gdscript
	if v.heli_landing == 4:
		v.heli_gear_fx -= fx("startup_rate_a")
		if v.heli_gear_fx < 0:
			v.heli_gear_fx = 0
			v.heli_landing = 5
		return true
```

## The golden check

Ten scenes on RFMAP002, match seed 1996, no Drones, the Heli of slot 0 starting on its pad, logging every tick the position, heading, height, speed, velocity, spin, bank, pitch, rotor spin, gear, start-up stage, dock state, frozen, moving, shots, selection and docked:
- **start-up:** idle; with up, right and A held throughout; with the heading 0;
- **docking** from the ceiling with A pressed once: hovering still over the pad; 20 units off it; after flying a little and drifting back (A pressed every 5 ticks); with A pressed every 7 ticks during the landing; from 20 units of height; just after a turn; and the whole round trip (start-up, take-off, moved back over the pad, A).

Before and after:
1. **Start-up stages 1 and 2:** identical.
2. **Stage 3 is now the take-off:** the Heli drifts 25 units east and spins 100 × 0x4000 (1.56 turns) while it rises, with the tables' pitch and bank; the keys do nothing. Before, it climbed in place under control. So in `startup-held` it fires **7 shots, not 14** (none until the take-off ends), and ends somewhere else.
3. **The round trip:** after the take-off the Heli is a tile east of its pad, so `dock-full` moves it back before pressing A; it then docks at tick 760 (749 before, with a different path).
4. **Hovering still, then A** (`dock-still`): the press tick sets the dock state, `0x40eb00` runs the next tick (5), the brake brings the velocity to 0 at tick 6 and the descent starts at tick 7. The position and heading now change in whole-unit steps, every other tick, and end exactly on the pad's centre at heading 0x180000 (as before). The rotor now spins down **after** landing and steps round to angle 0; dock state 2 starts at tick 294 (302 before) and the selection opens at 401 (409).
5. **A during the landing** (`dock-fire-during`): **3 shots** during the descent (0 before, when the match froze the vehicle).
6. **After flying and drifting back** (`dock-after-drift`): A presses before the Heli stops count as shots (7); the selection opens at tick 412 (444 before: the old landing waited for a drift threshold).
7. **From 20 units** (`dock-low`): the selection opens at tick 324 (354 before).
8. **Just after a turn** (`dock-turning`): A pressed the tick after the turn keys are released, while the Heli still drifts. Before, it fired and did not dock (the drift counted as moving). Now the heading is steady and the throttle 0, so it is not moving: A docks it, and no shot is fired (the dock test skips the buttons).
9. **20 units off the pad** (`dock-offset`): no dock, before or after.

## Tests

- New openfire `heli_takeoff_fx_check`, on the real pack:
  - stage 1 lasts 56 ticks and ends at 0x10000 with "Heli"; stage 2 ramps the rotor by 0x666 to 0x40000 in 161 ticks; nothing moves meanwhile with the keys held;
  - each take-off tick moves +0x4000 along x and 0x8000 up and turns ±0x4000, with no speed; the pitch and bank follow the tables by whole units of height; the ceiling is reached in 100 ticks, level; no shots with A held; then the keys and buttons work;
  - the press installs the landing, `0x40eb00` makes the drive the brake the next tick, the brake ends with the velocity exactly 0 and no shots; each descent tick is 0x8000 down at the pad plus offset × units and heading 0x180000 plus offset × units; it lands on the pad's centre at step 24; with A pressed during the descent it fires;
  - the rotor slows by 0x666 to 0x8000 and steps to angle 0 with "Servo"; the gear stage is 56 ticks; then the dock.
- openfire `heli_landing_check` prints the new sequence (the press, the brake, the descent, rotor down, gear, docked).
- openfire `vehicle_behaviour_trace_check`: the Heli's trace (type 3) is re-recorded. It differs from tick 217 on, where the take-off now starts; the other three types are unchanged.
- `float_lint_check`: the baseline falls from 1,334 to 1,309.

## Known differences from the original, kept

- **The take-off's turn direction** comes from the game tick's parity, not the object's pool slot (step 2).
- **`FUN_0040b400`**, called by the dock test when the vehicle sits still on its pad within tolerance without pressing a button, is still untraced; and the port's dock test still compares the position with the pad centre in float units, where the original compares whole units (`& 0x1f0000`). Both are S6.4, with the rest of the match controller. The port's buttons are still skipped only on the dock press, not whenever the vehicle sits still on its pad.
- **A docked Heli** keeps `moving` true from the descent's last tick. Nothing reads it while docked.
- **The brake ignores the debug drive** (`RF_DEBUG_DRIVE`), which still throttles: a test tool only.

## Where the code is

- Engine `game/vehicle_modules/rotor_drive.gd`: `start`, `tick_startup`, `_take_off`, `_turn_rotor`, `_rotor_down`, `tick`, `_set_moving`, `_begin_descent`, `_land_pad`, `_descend`, the tables `CLIMB_PITCH` / `CLIMB_BANK`.
- Engine `game/vehicle.gd`: `heli_spinup_stage`, `heli_landing`, `heli_drive`, `heli_gear_fx`, `heli_rotor_fx`, `heli_rotor_angle_fx`, `heli_climb_pitch_fx`, `heli_spin_fx`, `heli_land_cell`, `heli_land_rate_fx`, `heli_land_turn_fx` and the views; `begin_heli_landing`, `lands_before_docking`, `pitch_deg`, `sim_step`.
- Engine `game/match_controller.gd`: `_begin_dock`, `_update_slot_dock`; `game/player_slot.gd`.
- openfire `tools/tests/heli_takeoff_fx_check.gd`, `tools/tests/heli_landing_check.gd`.

Commits: engine `cfb236c`, openfire `e474df3`.

**S6.2 is done. Next: S6.3, the weapons, gun mount and cooldowns on the original's integers ([document 173](173-deterministic-sim-18-weapons-gun-mount-and-cooldowns)).**
