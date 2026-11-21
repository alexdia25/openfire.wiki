# 173. Deterministic sim 18: the weapons, the gun mount and the cooldowns in 16.16 (stage S6.3)

**Question:** the vehicles' weapons were still float-driven. The cooldowns counted float ticks, the Tank's turret and gun turned in degrees, the MSV's reload was a timer, and the muzzles were placed with float sines. What do the original's button and state handlers do on their integers, and what changes when the port does the same ([document 155](155-design-a-deterministic-fixed-point-simulation), issue [#133](https://github.com/alexdia25/openfire/issues/133))?

**The deterministic simulation series:** [document 155](155-design-a-deterministic-fixed-point-simulation) is the plan. Documents [156](156-deterministic-sim-1-the-harness) to [160](160-deterministic-sim-5-sim-state-out-of-the-scene-nodes) are stages S0 to S4, and documents [161](161-deterministic-sim-6-vehicle-movement) to [170](170-deterministic-sim-15-wrecks-and-debris) are S5. S6 takes the last floats out of the simulation files before the check goes into CI. It is split into sub-stages, one per area: **S6.1** the height and water ([document 171](171-deterministic-sim-16-height-and-water)); **S6.2** the Heli's take-off and automatic landing ([document 172](172-deterministic-sim-17-heli-take-off-and-landing)); **S6.3** (this document) the weapons, gun mount and cooldowns; **S6.4** the explosion boxes, the road assist and the rest of the match controller; and last, **S6.5**, the CI runs on Linux, Windows and the web.

The weapons were traced in [document 45](45-worked-example-traced-vehicle-movement) (the vehicle record and its button handlers), [document 52](52-worked-example-shell-flight-and-muzzle) (the Tank's shell and muzzle), [document 58](58-worked-example-msv-rockets), [document 60](60-worked-example-mines) and [document 75](75-worked-example-scattered-mines-and-the-mine-layer) (the mine layer), [document 61](61-worked-example-jeep-missile), [document 63](63-worked-example-helicopter) (the Heli's weapons) and [document 64](64-worked-example-turret-and-raised-fire) (the turret and the raised gun); the projectiles in 16.16 in [document 163](163-deterministic-sim-8-projectiles), and the engine sound in [document 97](97-worked-example-the-engine-loops). This document re-reads them on the integers and finds six things the port had wrong: a slot fires **one tick later** than its cooldown says (`next < now`); the gun **steps once on the press tick**; the MSV's rockets leave at a **small down pitch** even level, and its reload is **41 ticks**; the Heli's down gun pitch is **0x71c71**; the lobbed missile's random target draws its two random numbers in the **other order**; and the Tank and MSV **roll off the pad** for 15 ticks with no buttons, while the Jeep **sits for 99 ticks**. Those documents are updated.

## Glossary

| Term | Meaning |
|---|---|
| **16.16**, **raw** | As in [document 161](161-deterministic-sim-6-vehicle-movement): 0x10000 is one unit. A **raw unit** is 1/65536. |
| **raw angle** | 22 bits: 0x400000 is a full turn, 0x10000 one 5.625-degree step. |
| **now** | `DAT_00480d38`, the game tick. The port's `game_tick`. |
| **slot** | One of a vehicle's two weapons: `state+0x24 + slot*0x10`. `+8` is its **ready tick** (the port's `next_fire[slot]`), `+0xc` its ammunition. |
| **cooldown** | `record+0x194 + slot*0x34 + 0x10`: the definition's `weapons.cooldown_ticks`. |
| **state handler** | `state+0xc`: run first each tick by `FUN_0040b980`. Non-zero (**busy**): nothing else of the vehicle runs that tick. |
| **turret** | `state+0x58` (`turret_fx`), the turret's raw angle from the hull, and `state+0x5c` its target (`turret_target_fx`). |
| **elevation** | `state+0x50` (`gun_elev_fx`), the gun's raw angle (negative is up: raised is 0x3b8e39), and `state+0x54` its target (`gun_target_fx`). |
| **pending** | `state+0x60` (Tank) or `+0x5c` (MSV): a shot asked for while the gun was moving. The port's `_fire_pending`. |
| **salvo** | The MSV's `state+0x58` (`salvo_fx`): the next tube, 0 to 2, or the reload, negative 16.16. |
| **`FUN_004319e0`** | Turns a raw angle toward a target by a step the short way round, and stops on it. The port's `Projectile.turn_toward_fx`. |
| **`FUN_00402bf0`** | Turns points by a pitch with `FUN_0041ae10`'s **exact** matrix and adds an offset. |
| **`FUN_00415480`** | Creates a shot: turns its point by the heading's whole step (and the pitch's table row, for a type with the pitch flag) and adds the vehicle's place. |
| **view** | A float property that reads an integer one (`turret_deg` of `turret_fx`), kept for drawing and the tests. |

## The answer, up front

1. **A slot fires when its ready tick is past** (`ready < now`) and then sets `ready = now + cooldown`. So shots held come **cooldown + 1** ticks apart: the Tank 21, the MSV 31, the Heli's gun 16, its bombs 31, the Jeep's missiles 41, the mines 141. An empty slot does the same with a click ("OutAmmo") instead of a shot.
2. **The Tank's gun** (`FUN_0040d240`): the first button sets the elevation target 0, the second 0x3b8e39; if the gun is at the other end it **takes one step at once**. The shot leaves only with the gun exactly level or exactly raised; otherwise the request is **pending**, and the state handler asks again each tick the gun is at its target. A raised shell leaves at pitch 0x38e38f (40 degrees up).
3. **The turret** (`FUN_0040d460`): with the input's turret bits exactly left (0x4000) or exactly right (0x8000), the target is the angle ∓ 0x4ccc; any other combination (centre, or **both shoulders**) sets the target 0. Then the turret turns toward its target by 0x4ccc a tick.
4. **The muzzle** is the barrel point (0, −6.75, 0) turned by the shot pitch with the **exact** matrix, plus the pivot (0, −5.25, 7); `FUN_00415480` then turns it by the shot heading's **whole step**.
5. **The MSV** (`FUN_0040d520`): the same elevation logic; level rockets leave at pitch **0x4f5c** (DAT_00445490, a little down), raised ones at 0x38e38f. After the third rocket, or the last of the stock, the salvo becomes **−6.0** (0xfffa0000) and the state handler `FUN_0040d790` adds 0x2666 a tick while there is ammunition: **41 ticks**. The empty test comes before the reload test, so an empty MSV clicks every 31 ticks, reloading or not.
6. **The Heli** (`FUN_0040e600`): the down button's gun shots leave at pitch **0x71c71**, toed in ±0x20000; its bombs carry pitch 0x3fffff; the level button's shots pitch 0. The mounts are 0x95999 out and 0x6cccc ahead.
7. **The mines** (`FUN_0040d820`) go down at `(dir.x × offset_x, dir.y × offset_y)` from the vehicle, in 16.16, unless that point is deep water.
8. **The lobbed missile's random target** (`FUN_00415b00`) draws `rand(15)` (the distance, 0x30 to 0x3e units) **before** `rand(8)` (the step, heading ± 4). The port drew them the other way round.
9. **The start handlers.** The Tank's `FUN_0040d430` and the MSV's `0x40d760` force the input word to **0xffff0002** (forward, no buttons) for **15 ticks** (DAT_00445488) and are not busy: the vehicle rolls off its pad and cannot fire. The Jeep's `FUN_0040d920` / `0x40d940` are **busy for 99 ticks** (0x62 + 1), then start the engine sound and set the speed to **half its top speed**.

## Step 1: the vehicle update's order

`FUN_0040b980` (document 171): the input word; the state handler, and if it is busy, return; the drive and the move; the fuel warning; the dock test; else the three button handlers (A with the record's argument at `+0x188`, B with `+0x18c`, C), each with the keys; the water handler.

```gdscript
	rolling_off = false
	var starting := in_start_handler()
	if drive.has_method("tick_startup") and drive.tick_startup(self):
		return
	if not starting:
		_state_handler()
	drive_moved = 0
	drive.tick(self)
	_process_fuel_warn()
	if not rolling_off and not _dock_pressed():
		_weapons_tick()
		_button_actions()
	_update_water(drive_moved)
```

`_state_handler()` runs each weapon's `state_tick` (the MSV's reload), the water state and the gun mount's `state_tick`, the record's `state+0xc` in order. The roll forces the input word to 0xffff0002, which has no button bits, so no button handler runs: the port skips them while `rolling_off`.

## Step 2: the slot's cooldown

```c
// FUN_0040d240 (ForceDecompile.java 40d240), the slot part
slot = state + 0x24 + n * 0x10;
if (now <= slot->ready) return 0;                       // not ready
if (slot->ammo < 1) {
    state->pending = 0;
    play_sound(1, 0x44b988, obj, 1);                    // "OutAmmo"
    slot->ready = def->cooldown + now;
    return 0;
}
...                                                     // the shot
slot->ready = def->cooldown + now;
slot->ammo -= 1;
```

```gdscript
func slot_ready(slot: int) -> bool:
	return next_fire[slot] < game_tick
```

```gdscript
func _fire() -> void:
	if not slot_ready(0):
		return
	if not _can_spend(0):
		_fire_pending = false
		_spend_ammo(0)   # the click ("OutAmmo")
		next_fire[0] = game_tick + weapon_cooldown_ticks[0]
		return
	if not weapon.can_fire(self):
		return
	_spend_ammo(0)
	_fire_pending = false
	next_fire[0] = game_tick + weapon_cooldown_ticks[0]
	weapon.fill_shot(self, spec)
	shot.emit(spec)
```

The weapons' own `cooldown_ticks`, `interval_ticks` and `reload_ticks` parameters are gone: the slot's cooldown is the definition's `weapons.cooldown_ticks` for every weapon.

## Step 3: the turret and the elevation, `FUN_0040d460`

```c
// FUN_0040d460: the Tank's state handler
bits = state->input & 0xd000;
if (bits != 0) {
    if (bits == 0x4000)      state->turret_target = (state->turret - 0x4ccc) & 0x3fffff;
    else if (bits == 0x8000) state->turret_target = (state->turret + 0x4ccc) & 0x3fffff;
    else                     state->turret_target = 0;      // centre, or both shoulders
}
FUN_004319e0(&state->turret, state->turret_target, 0x4ccc);
FUN_004319e0(&state->elev, state->elev_target, 0x4ccc);
if (state->pending && state->elev_target == state->elev)
    FUN_0040d240(obj, record, state, (state->elev == 0) - 1, 0x20);   // the button handler again
return 0;
```

```gdscript
func state_tick(v: Vehicle) -> void:
	var step := fx("turn_steps")
	if b("turret"):
		var bits := v._turret_bits()
		if bits != 0:
			if bits == TURRET_LEFT:
				v.turret_target_fx = (v.turret_fx - step) & 0x3fffff
			elif bits == TURRET_RIGHT:
				v.turret_target_fx = (v.turret_fx + step) & 0x3fffff
			else:
				v.turret_target_fx = 0
		v.turret_fx = Projectile.turn_toward_fx(v.turret_fx, v.turret_target_fx, step)
	v.gun_elev_fx = Projectile.turn_toward_fx(v.gun_elev_fx, v.gun_target_fx, step)
	if v._fire_pending and v.gun_elev_fx == v.gun_target_fx:
		trigger(v, v.gun_elev_fx != 0)
```

The MSV's `FUN_0040d790` is the same without the turret, after its reload (step 6).

## Step 4: the gun's button, `FUN_0040d240`

```c
if ((keys & 0x60) == 0) return 0;
if (arg < 0) {                                          // B: raised
    arg = -1 - arg;
    if (state->elev_target != 0) goto check;
    state->elev_target = 0x3b8e39;
    if (state->elev != 0) goto check;
    to = 0x3b8e39;
} else {                                                // A: level
    state->elev_target = 0;
    if (state->elev != 0x3b8e39) goto check;
    to = 0;
}
FUN_004319e0(&state->elev, to, 0x4ccc);                 // one step at once
check:
if (state->elev == 0) pitch = 0;
else if (state->elev != 0x3b8e39) { state->pending = 1; return 0; }
else pitch = DAT_00445484;                              // 0x38e38f
```

```gdscript
func trigger(v: Vehicle, raised: bool) -> void:
	var raise := raise_fx()
	var step := fx("turn_steps")
	if raised:
		if v.gun_target_fx == 0:
			v.gun_target_fx = raise
			if v.gun_elev_fx == 0:
				v.gun_elev_fx = Projectile.turn_toward_fx(v.gun_elev_fx, raise, step)
	else:
		v.gun_target_fx = 0
		if v.gun_elev_fx == raise:
			v.gun_elev_fx = Projectile.turn_toward_fx(v.gun_elev_fx, 0, step)
	if v.gun_elev_fx != 0 and v.gun_elev_fx != raise:
		v._fire_pending = true
		return
	v._fire()
```

0x3b8e39 is reached the short way round from 0 (0x400000 − 0x4ccc, ...), in 15 steps: the step on the press tick and 14 more, so a raised shot held from tick 0 leaves on tick 14.

## Step 5: the muzzle, `FUN_00402bf0` and `FUN_00415480`

```c
FUN_00402bf0(muzzle, &DAT_0043e400, &DAT_0043e40c, 1, pitch);   // (0, -6.75, 0) by the pitch, + (0, -5.25, 7)
heading = (state->turret + obj->heading) & 0x3fffff;
FUN_00415480(&obj->x, muzzle, heading, pitch, type, team, obj);

// FUN_00415480: types without the pitch flag
FUN_0041e770(&rel, point, &heading_rows[heading >> 16]);          // the heading's whole step
create(type, team, obj->x + rel.x, obj->y + rel.y, obj->z + rel.z, ...);
```

`FUN_0041ae10` builds the exact pitch matrix (from the angle `pitch << 2`), not the 64-row table. The Tank's type 0 has no pitch flag, so its muzzle is turned by the heading's step only.

```gdscript
func muzzle_fx(pitch: int) -> PackedInt32Array:
	var barrel := PackedInt32Array([0, -fx("barrel"), 0])
	if pitch != 0:
		barrel = Fx.transform(barrel, Projectile.exact_pitch_matrix(pitch << 2))
	return PackedInt32Array([barrel[0], Fx.wrap32(barrel[1] - fx("pivot_ahead")), Fx.wrap32(barrel[2] + fx("pivot_height"))])

func shot_spec(v: Vehicle, raised: bool) -> Dictionary:
	var pitch: int = v.aim.raised_pitch_fx() if raised and v.aim != null else 0
	var heading := (v.turret_fx + v.heading_fx) & 0x3fffff
	var m := muzzle_fx(pitch)
	var rel := Fx.transform(m, Projectile.heading_matrix(heading))
	var pos := Vector2i(Fx.wrap32(v.pos_fx.x + rel[0]), Fx.wrap32(v.pos_fx.y + rel[1]))
	var z_fx := Fx.wrap32(v.height_fx + rel[2])
```

The shot spec now carries `heading_fx`, `position_fx`, `z_fx` and `pitch_fx`, and `Projectile.aim` takes them before the float views.

## Step 6: the MSV, `FUN_0040d520` and `FUN_0040d790`

```c
// FUN_0040d520, after the same elevation logic
pitch = DAT_00445490;                                    // 0x4f5c: level rockets leave a little down
if (state->elev != 0 && (pitch = DAT_0044548c, state->elev != 0x3b8e39)) { state->pending = 1; return 0; }
if (slot->ammo < 1 && slot->ready < now) { ...click...; slot->ready = cooldown + now; return 0; }
if (now <= slot->ready || state->salvo < 0) return 0;     // not ready, or reloading
FUN_00402bf0(pts, &DAT_0043edb8, &DAT_0043ed90 + state->salvo * 0xc, 2, pitch);
FUN_00415480(&obj->x, pts, obj->heading, pitch, (DAT_0044548c == pitch) + 8, team, obj);
...
slot->ammo -= 1;
slot->ready = cooldown + now;
if (slot->ammo < 1) slot->ammo = 0;
else { if (++state->salvo < 3) goto done; play_sound(1, 0x44b658, obj, 1); }   // "Reload"
state->salvo = 0xfffa0000;                               // -6.0

// FUN_0040d790: the MSV's state handler
if (state->salvo < 0 && slot0->ammo != 0 && (state->salvo += 0x2666) > 0) state->salvo = 0;
```

Types 8 and 9 carry the pitch flag, so `FUN_00415480` turns (x, y, 0) by the pitch's table row times the heading's step and adds the point's height back. 0x4f5c is row 0, so a level rocket is turned by the heading alone, but its points are turned by the exact matrix first, and the projectile carries pitch 0x4f5c.

```gdscript
func state_tick(v: Vehicle) -> void:
	if v.salvo_fx < 0 and v.ammo[0] != 0:
		v.salvo_fx += fx("reload_rate")
		if v.salvo_fx > 0:
			v.salvo_fx = 0

func fill_shot(v: Vehicle, spec: Dictionary) -> void:
	var salvo: Array = params["salvo_x"]
	spec.merge(shot_spec(v, v.gun_elev_fx != 0), true)
	if v.ammo[0] < 1 and not v.infinite_ammo:
		v.ammo[0] = 0
		v.salvo_fx = fx("reload_start")
		return
	v.salvo_fx += 1
	if v.salvo_fx >= salvo.size():
		v.sound_cue.emit(String(params["reload_sound"]))
		v.salvo_fx = fx("reload_start")
```

0x60000 / 0x2666 = 40.0002, so the salvo reaches 0 on the 41st tick: with A held, the fourth rocket leaves 41 ticks after the third (31 + 10 more than a slot cooldown).

## Step 7: the Heli, `FUN_0040e600`

```c
slot = (obj->flags & 0x10000000) >> 28;                  // the selected weapon
if (slot->ready < now) {
    if (slot->ammo < 1) { ...click...; slot->ready = cooldown + now; return 0; }
    mount = (obj->flags & 0x8000000) ? &DAT_00440f20 : &DAT_00440f38;   // left (-0x95999, -0x6cccc, 0) / right
    heading = arg == 0 ? obj->heading
                       : ((obj->flags & 0x8000000) ? 0x20000 : -0x20000) + obj->heading & 0x3fffff;
    obj->flags ^= 0x8000000;
    if (type == 7 && arg != 0) arg = 0x71c71;            // the down gun's pitch
    shot = FUN_00415480(&obj->x, mount, heading, arg, type, team, obj);
    if (shot && 0 < obj->speed) FUN_004155a0(shot, obj->speed);
    ...
    slot->ready = cooldown + now;
}
```

```gdscript
func _handler(v: Vehicle, down: bool) -> void:
	var slot := v._heli_slot
	if not v.slot_ready(slot):
		return
	if not v._spend_ammo(slot):
		v.next_fire[slot] = v.game_tick + v.weapon_cooldown_ticks[slot]
		return
	var spec := shot_spec(v, not down)
	...
	v._heli_mount_left = not v._heli_mount_left
	v.next_fire[slot] = v.game_tick + v.weapon_cooldown_ticks[slot]
	v.shot.emit(spec)
```

`shot_spec` sets `pitch = 0x71c71` for the gun's down shots, 0x3fffff for the bomb's (its argument), 0 for level, and carries the forward speed as `bonus_fx`.

## Step 8: the mines and the lobbed missile

```c
// FUN_0040d820: the mine layer
if (slot->ready < now && 0 < slot->ammo && state->water != 2) {
    step = obj->heading >> 16;
    mine = FUN_00409e30(obj->x + mul(dir[step].x, def->offset_x), obj->y + mul(dir[step].y, def->offset_y));   // none in deep water
    if (mine) { slot->ammo -= 1; slot->ready = cooldown + now; }
}
```

```c
// FUN_00415b00: the lobbed missile's target when none is in range
dist = (FUN_0041d3d0(0xf) + 0x30) * 0x10000;             // rand(15) first
step = (FUN_0041d3d0(8) + (obj->heading >> 16) - 4) & 0x3f;
target = obj->xy + (mul(dir[step].x, dist), mul(dir[step].y, dist));
```

```gdscript
func random_aim_point_fx() -> Vector2i:
	var dist := (rng.below(15) + 0x30) << 16
	var step := (rng.below(8) + (heading_fx >> 16) - 4) & 63
	var dir := Vehicle.dir_fx(step << 16)
	return pos_fx + Vector2i(Fx.mul(dir.x, dist), Fx.mul(dir.y, dist))
```

The enemy-in-range test is now `Projectile.distance_fx(...) < 0x3d3ab7` with the target's height below 0x50000, in the match controller's `_pick_missile_target_fx`.

## Step 9: the start handlers

```c
// FUN_0040d430 (the Tank) and 0x40d760 (the MSV): the roll off the pad
state->input = 0xffff0002;                               // forward, no buttons
obj->count += dt;                                        // obj+0x68
if (DAT_00445488 <= obj->count) state->handler = FUN_0040d460;   // 15; the MSV's: FUN_0040d790
return 0;                                                // not busy: it drives

// FUN_0040d920 (the Jeep)
state->until = now + 0x62;  state->handler = 0x40d940;  return 1;
// 0x40d940
if (state->until <= now) {
    play_sound(1, 0x44b538, obj, 1);                     // the engine
    state->handler = FUN_0040d990;
    obj->speed = record->max_forward >> 1;
    state->until = 0;
}
return 1;                                                // busy, the last tick too
```

```gdscript
func tick_startup(v: Vehicle) -> bool:
	match v.start_phase:
		1:
			v.input_state = 0xffff0002
			v.rolling_off = true
			v.start_count += 1
			if v.start_count >= int(params["start_roll_ticks"]):
				v.start_phase = 0
			return false
		2:
			v.start_until = v.game_tick + int(params["start_wait_ticks"])
			v.start_phase = 3
			return true
		3:
			if v.start_until <= v.game_tick:
				v.speed_fx = v.max_forward_fx >> 1
				v.start_until = 0
				v.start_phase = 0
			return true
	return false
```

These are two new `ground_drive` parameters, `start_roll_ticks` (default 15) and `start_wait_ticks` (default 0). **The original pack sets the Jeep's to 0 and 98**: a pack-format change, so re-import. The sound manager holds the engine loop while the Jeep waits. Tests that need a vehicle to drive at once call `v.skip_start()`.

## The golden check

Nineteen scenes on RFMAP002, match seed 1996, no Drones, logging every tick the position, heading, height, speed, turret, elevation, ammunition, salvo, Heli slot and mount, and every shot, projectile, mine, click and sound cue: the Tank level (held, moving, taps), raised then level, turning the turret, both shoulders, empty; the MSV salvo, raised, empty, mines; the Heli's gun down and level, bombs, empty; the Jeep's missiles; and the three starts.

Before and after:
1. **The intervals** are one tick longer everywhere: Tank 20 → 21, MSV 30 → 31, Heli gun 15 → 16, bombs 30 → 31, mines 140 → 141. Empty slots click at the same pace.
2. **Tank raised:** the first shell leaves one tick earlier (14), from the step on the press tick. Its position differs by 1 raw and its height by 6 raw (the exact matrix).
3. **Turret:** the shells' positions differ (the muzzle is turned by the shot heading's whole step); their headings are identical.
4. **Both shoulders:** the turret turned back to 0; before, it stopped where it was.
5. **MSV:** reload 41 ticks (the fourth rocket at tick 103). Level rockets now carry pitch 0x4f5c (y +11 raw, z +8 raw); raised ones are 23 raw lower. An empty MSV clicks every 31 ticks instead of waiting for the reload.
6. **Heli:** the down gun's pitch is 0x71c71 (466033) instead of 458752; positions differ by 1 to 7 raw (the exact mount numbers and the step matrix).
7. **The Jeep's missiles:** the random targets differ (the order of the two random numbers).
8. **Starts:** the Tank and MSV roll for 15 ticks and the first shot comes after it (Tank tick 15; MSV raised tick 29 = 15 + 14). The Jeep's speed stays 0 for ticks 0 to 97 with the throttle held; on tick 98 it becomes 45875 (half of 91750).

## Tests

- New openfire `weapons_fx_check`, on the real pack: the intervals above; the gun's rise and the raised pitch; both shoulders; the empty clicks; the MSV's salvo, Reload cue, reload and level pitch; the Heli's gun and bomb pitches and alternating mounts; the mines; the three starts.
- openfire `vehicle_behaviour_trace_check`: all four types re-recorded (the start roll or wait, the intervals, the muzzles).
- Engine `two_player_check` skips the start roll (`skip_start`); `ai_combat_check` reads `next_fire[0]`; `AIGunner.pointed` drops the copy's `heading_fx` / `position_fx`, which it does not turn.
- `float_lint_check`: the baseline falls from 1,309 to 1,248.

## Known differences from the original, kept

- **The shot specs keep float views** (`position`, `heading`, `pitch_deg`, the flash offsets) for the presenters and the AI. They raise the lint in `cannon.gd`, `lobbed_missile.gd` and `rocket_salvo.gd`; S6.5 removes them.
- **The Tank's muzzle flash** is turned with the turret in float degrees: a presentation detail.
- **One pending flag** serves the Tank's `+0x60` and the MSV's `+0x5c`.
- **The dock test** still runs while the vehicle rolls off its pad: the original's forced word has no dock bits, so a press cannot dock it either, but `FUN_0040b400` would run there. S6.4.

## Where the code is

- Engine `game/vehicle.gd`: `next_fire`, `slot_ready`, `_fire`, `salvo_fx`, `turret_fx`, `turret_target_fx`, `gun_elev_fx`, `gun_target_fx`, `_fire_pending` and the views; `random_aim_point_fx`; `start_phase`, `start_count`, `start_until`, `rolling_off`, `in_start_handler`, `skip_start`, `_state_handler`, `_weapons_tick`, `sim_step`.
- Engine `game/vehicle_modules/gun_mount.gd`, `cannon.gd`, `rocket_salvo.gd`, `heli_guns.gd`, `mine_layer.gd`, `lobbed_missile.gd`, `ground_drive.gd` (`start`, `tick_startup`).
- Engine `game/match_controller.gd`: `_pick_missile_target_fx`, `_on_vehicle_shot`; `game/projectile.gd`: `aim`; `game/sound_manager.gd`.
- openfire `importer/pack_builder.gd`, `tools/build_pack.py` (the Jeep's start parameters); `tools/tests/weapons_fx_check.gd`.

Commits: engine `d9325fd`, openfire `1126272`.

**S6.3 is done. Next: S6.4a, the explosion damage boxes ([document 174](174-deterministic-sim-19-explosion-damage-boxes)).**
