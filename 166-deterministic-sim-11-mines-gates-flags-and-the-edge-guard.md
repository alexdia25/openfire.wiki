# 166. Deterministic sim 11: mines, gates, the flag and the edge guard in 16.16 (stage S5.5a)

**Question:** how do the mine, the coastal gate, the flag and the edge guard step on the original's integers? And what changes when the port steps them the same way ([document 155](155-design-a-deterministic-fixed-point-simulation), issue [#133](https://github.com/alexdia25/openfire/issues/133))?

**The deterministic simulation series:** [document 155](155-design-a-deterministic-fixed-point-simulation) is the plan. Documents [156](156-deterministic-sim-1-the-harness) to [160](160-deterministic-sim-5-sim-state-out-of-the-scene-nodes) are stages S0 to S4. Documents [161](161-deterministic-sim-6-vehicle-movement) to [165](165-deterministic-sim-10-damage-fuel-and-ammunition) are S5.1 to S5.4. Stage S5.5 covers the world's other objects. It is split in two: this document is S5.5a (four small objects), and S5.5b will be the turrets, soldiers and drones.

These objects were first traced in [document 56](56-worked-example-team-gates) (the gate), [document 60](60-worked-example-mines) (the mine), [document 65](65-worked-example-the-flag-object) (the flag) and [document 112](112-worked-example-the-submarine) (the edge guard). This document re-reads each tick function for its exact integer form. It found three things the port did differently; documents 56 and 65 are updated.

## Glossary

| Term | Meaning |
|---|---|
| **16.16**, **raw** | As in [document 161](161-deterministic-sim-6-vehicle-movement): 0x10000 is one unit. A **raw unit** is 1/65536. |
| **dt** | Whole ticks since the last frame (`DAT_00480d2c`): always 1 in the port's fixed tick. |
| **now** | The game clock in ticks (`DAT_00480d38`). |
| **chain** | A list of collision shapes ([document 164](164-deterministic-sim-9-collision)). `Collision.chains_hit_fx` tests two chains with the original's integer rules. |
| **heading** | A 22-bit angle: 0x400000 is a full turn, 0 is north. |
| **view** | A float property that reads an integer one (`position` of `pos_fx`), kept for drawing and the tests. |

## The answer, up front

1. **All four objects are integers now:**
   - the mine: `pos_fx`, `age_fx` and a whole-tick blink counter;
   - the gate: `centre_fx`, `open_fx`, `target_fx`;
   - the flag: `pos_fx`, `last_safe_fx`, `heading_fx`, `target_fx`, `frame_fx`, `drift_fx`;
   - the edge guard: `pos_fx`, `frame_fx`, and whole-tick timers.
2. **Their collision tests use the S5.3 integer test:** the mine's trigger, the flag's pickup, the gate's watch region and the gate's bars. The bars are now tested inside the cell scan, like any other object, for shells and for vehicles.
3. **A gate blocked on its first closing step plays GateMove every tick.** `FUN_004322f0` loops: blocked, it goes back to fully open, then decides again at once to close. The port played GateMove only every other tick.
4. **A dropped flag's heading is 0 at once.** The port had eased it toward 0.
5. **A waving flag whose counter is 10 or more counts down.** The port had frozen it there. (The counter gets past 10 when the carrier stops mid-wave and then moves again.)
6. **The carried flag sits at the carrier's position plus (3.75, 6.75) turned by the 64-step heading matrix.** The last safe position is recorded before the flag moves, not after.
7. **The edge guard surfaces 0x20 raw units (1/2048 of a unit) off its target**, as `FUN_00434c00` places it.
8. **No pack-format change.** Every pack value is an exact multiple of 1/65536.
9. **Mines, gate timing and edge-guard frames are identical tick for tick** in the golden check.

## Step 1: the mine, `FUN_00409cd0`

A laid mine has an age (`+0x60`) that starts at 0x50000 and grows by `0x2222 x dt` each tick. Once the age is above 0x19ffff, the mine takes the armed descriptor 0x4542c8 and shows variant 1. Until then a blink counter (`+0x5c`) counts ticks and wraps at 30. The light is on (variant 2) while the counter is below the age's whole part, so the blink grows longer as the fuse burns. Switching the light on beeps (`0x44b580`).

```c
// FUN_00409cd0 (RFIRE.BIN)
iVar1 = DAT_00480d2c * 0x2222 + param_2[0x18];       // age
param_2[0x18] = iVar1;
if (0x19ffff < iVar1) {
  param_2[0xf] = (int)&PTR_FUN_004542c8;              // armed descriptor
  FUN_0042c250(param_2);
  param_2[4] = 1;
  return;
}
uVar2 = param_2[0x17] + DAT_00480d2c;                 // blink counter
param_2[0x17] = uVar2;
if (0x1d < (int)uVar2) param_2[0x17] = uVar2 % 0x1e;
iVar3 = 0;
if (param_2[0x17] < iVar1 >> 0x10) iVar3 = 2;
if (param_2[4] != iVar3) {
  if (iVar3 == 2) FUN_004232d0(1,0x44b580,(int)param_2,0);   // the beep
  param_2[4] = iVar3;
}
```

```gdscript
# game/mine.gd
func advance() -> void:
	if armed:
		return
	age_fx += AGE_PER_TICK_FX
	if age_fx > AGE_LAST_FX:
		armed = true
		variant = 1
		return
	_counter += 1
	if _counter > 29:
		_counter %= BLINK_PERIOD
	var v := 2 if _counter < age_fx >> 16 else 0
	if v != variant:
		if v == 2:
			beep.emit()
		variant = v
```

The mine arms on its 158th tick: 0x50000 + 157 x 0x2222 is 0x19edda, not yet above 0x19ffff.

**The trigger.** The armed descriptor's chain is two boxes: 0x454288 (±6, layer 1, mask 6), then 0x454248 (±16, layer 1, mask 2), both from z −50 to 0x1999 raw. A vehicle that is moving (`FUN_00409dd0` tests the other object's `+0x14 == 1`) and whose chain meets the mine's sets it off. The port now runs that test with `chains_hit_fx`, the vehicle as the mover:

```gdscript
# game/match_controller.gd, _update_mines
if not Collision.chains_hit_fx(v.pos_fx, v.z_fx(), v.heading_fx, v.hit_chain_fx, m.pos_fx, 0, 0, Mine.armed_chain_fx()).is_empty():
	_detonate_mine(m)
```

## Step 2: the gate, `FUN_004322f0`

A gate's opening (`+0x64`) moves toward its target (`+0x70`) by `dt << 15` (0.5 a tick) with `FUN_0042cdd0`, which lands on the target. At 0 the gate plays GateClose on the first closed tick and is removed after more than 60 closed ticks. Then comes a loop, which the port had not reproduced:

- write the two bars' offsets along the gate's axis, `-0x100000 - open` and `open + 0x100000`;
- if the gate is fully open (0xf0000) and the vehicle that woke it has left its watch region, the target becomes 0 and GateMove plays;
- if the gate was closing this tick and `FUN_0042bd40` finds something in its bars, the target goes back to fully open, the opening to where it was, and the loop runs again.

![One gate tick: the opening approaches the target by 0.5; at 0, GateClose on the first closed tick and removal after 60 more. Then the loop: write the bar offsets; fully open with the carrier gone sets the target to 0 and plays GateMove; if it was closing and the bars are blocked, the target goes back to fully open, the opening to its previous value, and the loop repeats, so a gate blocked on its first closing step decides to close again in the same tick](images/166-gate-tick.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  A["open = approach(open, target, 0.5)"] --> Z{"open == 0?"}
  Z -- yes --> C["GateClose on the first closed tick;<br/>removed after 60 more"]
  Z -- no --> L
  C --> L["write bar offsets<br/>-(16 + open), +(16 + open)"]
  L --> F{"fully open and<br/>carrier gone?"}
  F -- yes --> M["target = 0, GateMove"]
  F -- no --> B
  M --> B{"was closing and<br/>bars blocked?"}
  B -- no --> E["tick ends"]
  B -- yes --> R["target = fully open,<br/>open = previous,<br/>closing = false"]
  R --> L
```

</details>

```c
// FUN_004322f0 (RFIRE.BIN), after the opening has moved
while( true ) {
  /* bar offsets: -0x100000 - open, open + 0x100000 */
  if ((param_2[0x19] == 0xf0000) &&
     (((iVar6 = param_2[0xb], iVar6 == 0 ||                      // no carrier
       (puVar2 = *(undefined4 **)(*(int *)(iVar6 + 0x3c) + 8), puVar2 == (undefined4 *)0x0)) ||
      (bVar4 = FUN_0041e4c0(param_2 + 0x10,0,(undefined4 *)&DAT_0044cdb0,(int *)(iVar6 + 0x40),
                            *(uint *)(iVar6 + 0x4c),puVar2), CONCAT31(extraout_var,bVar4) == 0)))) {
    param_2[0x1c] = 0;
    FUN_004232d0(1,0x44b610,(int)param_2,0);                   // GateMove
  }
  if ((!bVar3) || (iVar6 = FUN_0042bd40((undefined *)param_2), iVar6 == 0)) break;
  bVar3 = false;
  param_2[0x1c] = 0xf0000;
  param_2[0x19] = iVar1;                                       // back to the previous opening
}
```

```gdscript
# game/gate.gd
func tick(_ticks: float, others_block: Callable) -> void:
	var previous := open_fx
	var closing := target_fx < previous
	open_fx = _approach(open_fx, target_fx, SPEED_FX)
	if open_fx == 0:
		if _closed_ticks == 0:
			sound_cue.emit("GateClose")
		_closed_ticks += 1
		if _closed_ticks > REMOVE_AFTER_CLOSED_TICKS:
			finished = true
			return
	else:
		_closed_ticks = 0
	while true:
		if open_fx == OPEN_MAX_FX and not carrier_in_region():
			target_fx = 0
			sound_cue.emit("GateMove")
		if not closing or not others_block.call(self):
			break
		closing = false
		target_fx = OPEN_MAX_FX
		open_fx = previous
```

The loop matters only when the gate is blocked on its **first** closing step, when it is still fully open. Then the loop's second pass finds it fully open with the carrier gone, and it decides to close again in the same tick, with GateMove. A gate held open by a vehicle standing in it therefore plays GateMove every tick. The port had decided again only on the next tick, so it played GateMove every other tick. A gate blocked later in its closing goes back to fully open and plays nothing until it gets there.

**The watch region and the bars.** The region 0x44cdb0 is a ±32 box, z 0 to 0x180000, layer 0x20, mask 0x22. It is the mover: its mask holds the vehicle layer. The bars are the gate's two shapes (layer 1, mask 255) at the offsets written above. Both are tested with `chains_hit_fx`. The bars now sit in the cell scan, after the tile and before the vehicles in the cell, for shells and for vehicles alike. They had been a separate float pass at the end.

## Step 3: the flag, `FUN_00432920`

**Carried.** The tile under the flag is read first: if `FUN_0042f730` calls it land, the flag's current position (before it moves) becomes the team's last safe position (`DAT_00459a20`). The heading target is the carrier's heading:

- clamped to [0x471c7, 0x3b8e39] (25 to 335 degrees);
- then, below 0x200000, at most 0x1b8e38 (155 degrees); otherwise at least 0x2471c7 (205 degrees).

The flag waves while the carrier's speed (`+0x54`) is above 0. Its position is the carrier's plus 0x440260, (0x3c000, 0x6c000, −0x20000), turned by the carrier's heading matrix (`0x48a4b0`, 64 steps).

```c
// FUN_00432920 (RFIRE.BIN), with a carrier
iVar8 = *(int *)(iVar4 + 0x4c);                              // carrier heading
if (iVar8 < 0x471c7) iVar8 = 0x471c7;
else if (0x3b8e39 < iVar8) iVar8 = 0x3b8e39;
if (iVar8 < 0x200000) { if (0x1b8e38 < iVar8) iVar8 = 0x1b8e38; }
else if (iVar8 < 0x2471c7) iVar8 = 0x2471c7;
*(int *)(param_2 + 0x6c) = iVar8;
bVar1 = 0 < *(int *)(iVar4 + 0x54);                          // waving
FUN_0041e770(&local_14,(int *)&DAT_00440260,&DAT_0048a4b0 + (*(int *)(iVar4 + 0x4c) >> 0x10) * 9);
```

```gdscript
# game/flag_marker.gd
func carried_tick(safe_here: bool) -> void:
	if safe_here:
		last_safe_fx = pos_fx
	var c := carrier
	var h := c.heading_fx
	h = clampi(h, 0x471c7, 0x3b8e39)
	if h < 0x200000:
		h = mini(h, 0x1b8e38)
	else:
		h = maxi(h, 0x2471c7)
	target_fx = h
	var off := Fx.transform(PackedInt32Array(CARRY_OFFSET_FX), Projectile.heading_matrix(c.heading_fx))
	pos_fx = Vector2i(Fx.wrap32(c.pos_fx.x + off[0]), Fx.wrap32(c.pos_fx.y + off[1]))
	_turn()
	_frames(c.speed_fx > 0)
```

**Dropped.** On land (`FUN_0042f280` answers 0) the drift stops, and on a tile `FUN_0042f730` calls land the position becomes the last safe one. In water the drift speed approaches 0x1999 by `0x36 x dt`, and the flag moves that far along the direction-table step (`0x481390`) of the bearing toward the last safe position (`FUN_00422e70`). Either way **the heading `+0x4c` and its target `+0x6c` are set to 0 at once**, and the flag waves.

```c
// FUN_00432920, without a carrier (end of the branch)
*(undefined4 *)(param_2 + 0x4c) = 0;          // heading
bVar1 = true;                                 // waving
*(undefined ***)(param_2 + 0x3c) = &PTR_LAB_00440448;
*(undefined4 *)(param_2 + 0x6c) = 0;          // its target
```

```gdscript
# game/flag_marker.gd
func dropped_tick(in_water: bool, safe_here: bool) -> void:
	if not in_water:
		drift_fx = 0
		if safe_here:
			last_safe_fx = pos_fx
	else:
		drift_fx = Gate._approach(drift_fx, DRIFT_MAX_FX, DRIFT_ACCEL_FX)
		var d := Vehicle.dir_fx(Projectile.bearing_fx(pos_fx, last_safe_fx))
		pos_fx = Vector2i(Fx.wrap32(pos_fx.x + Fx.mul(d.x, drift_fx)), Fx.wrap32(pos_fx.y + Fx.mul(d.y, drift_fx)))
	heading_fx = 0
	target_fx = 0
	_frames(true)
```

**The heading** then eases toward its target by 0x4ccc a tick the short way round, landing on it. This is `FUN_004319e0`'s rule, inlined; the port uses `Projectile.turn_toward_fx`. A dropped flag's heading is already 0, so the turn does nothing.

**The cloth counter** (`+0x5c`) has three cases:

- Waving and below 10 (0xa0000): it grows by `0x2aaa x dt`; past 0x9ffff it steps back by sixes into [4, 10).
- **Waving and 10 or more: it shrinks by `0x2aaa x dt`, and below 4 steps up by sixes.**
- Not waving: a nonzero counter grows on, and past 0xcffff (13) rests at 0.

The counter gets to 10 or more when the carrier stops while the cloth is running on toward 13, then moves again. The port had no case for it: the counter froze there until the carrier stopped again.

```c
// FUN_00432920, the cloth counter
if (bVar1) {
  iVar4 = *(int *)(param_2 + 0x5c);
  if (iVar4 < 0xa0000) {
    iVar8 = iVar8 + iVar4;                                    // + 0x2aaa x dt
    *(int *)(param_2 + 0x5c) = iVar8;
    if (0x9ffff < iVar8)
      *(uint *)(param_2 + 0x5c) = ((iVar8 - 0x40000U) / 0x60000) * -0x60000 + iVar8;
  }
  else {
    iVar4 = iVar4 + iVar2 * -0x2aaa;
    *(int *)(param_2 + 0x5c) = iVar4;
    if (iVar4 < 0x40000)
      *(uint *)(param_2 + 0x5c) = ((0x9ffffU - iVar4) / 0x60000) * 0x60000 + iVar4;
  }
}
else if ((*(int *)(param_2 + 0x5c) != 0) &&
        (iVar8 = *(int *)(param_2 + 0x5c) + iVar8, *(int *)(param_2 + 0x5c) = iVar8, 0xcffff < iVar8)) {
  *(undefined4 *)(param_2 + 0x5c) = 0;
}
```

```gdscript
# game/flag_marker.gd
func _frames(waving: bool) -> void:
	if waving:
		if frame_fx < 0xa0000:
			frame_fx += FRAME_RATE_FX
			if frame_fx > 0x9ffff:
				frame_fx -= ((frame_fx - 0x40000) / 0x60000) * 0x60000
		else:
			frame_fx -= FRAME_RATE_FX
			if frame_fx < 0x40000:
				frame_fx += ((0x9ffff - frame_fx) / 0x60000) * 0x60000
	elif frame_fx != 0:
		frame_fx += FRAME_RATE_FX
		if frame_fx > 0xcffff:
			frame_fx = 0
```

**The pickup.** The flag's shape is 0x440400: a box from (−3, −4) to (5, 4), z 0 to 8, layer 1, mask 6. The port tests it with `chains_hit_fx`, the vehicle as the mover at its height.

## Step 4: the edge guard (the submarine), `FUN_00434c00` and `FUN_00434b30`

**The hunt.** `FUN_00434c00` scans both players' vehicles for one whose cell (`+0x1c`) is the off-map cell (`PTR_DAT_00449644`) and keeps the one furthest outside: the largest of `-x`, `-y`, `x - 0x10000000` and `y - 0x10000000` (the map is 0x1000 units square in the original). While there is one, its timer (`+0x60`) grows by dt. Above `DAT_0044ec30` (0xf0, 240 ticks) the guard is placed at the target's position **plus 0x20 raw** on each axis and links to it.

```c
// FUN_00434c00 (RFIRE.BIN), after the scan
if (local_8 != 0) {
  iVar4 = *(int *)(param_1 + 0x60) + DAT_00480d2c;
  *(int *)(param_1 + 0x60) = iVar4;
  if (DAT_0044ec30 < iVar4) {
    FUN_0042c930(param_1,*(int *)(local_8 + 0x40) + 0x20,*(int *)(local_8 + 0x44) + 0x20,0);
    FUN_0042cc50((int)param_1,local_8);
    *(code **)(param_1 + 0x18) = FUN_00434d10;
    return 1;
  }
```

```gdscript
# game/edge_guard.gd, _hunt
if best != null:
	_timer += 1
	if _timer > _ticks("hunt_ticks", 0xf0):
		pos_fx = best.pos_fx + Vector2i(0x20, 0x20)   # FUN_0042c930(target + 0x20, + 0x20, 0)
		target = best
		state = State.RISE
		return true
```

The port's overshoot is `MatchController.off_map_overshoot_fx`, the same maximum against the level's own width and height.

**The frames.** `FUN_00434b30` steps the frame counter (`+0x5c`) by `DAT_0044ec2c x dt` (0x3333) with the wrap rules the port already had ([document 112](112-worked-example-the-submarine)). They are integers now, `EdgeGuard._animate`. The shown sprite is `(frame >> 16) - 1`.

## Found on the way: the computer player's wall clock

openfire's `ai_jeep_gun_check` failed on this stage. Tracing it showed the computer player's choices depended on how fast the machine ran. Two runs of one engine went separate ways, and the only difference between them was extra printing.

The cause is the nav grid (`game/ai/nav_grid.gd`, [document 145](145-computer-players-3-navigation)). A tile the match reports as changed (fallen, crushed, a gate made or removed) is *watched* for a while, and re-checked at each path search, because the level scene applies the new tile a little later. The watch was timed with `Time.get_ticks_msec()`: 20 seconds of wall time. Headless, the match runs many times faster than real time, so 20 seconds covered a varying number of ticks.

The watch now counts the match's own ticks, `WATCH_TICKS` = 1250 (20 seconds at 62.5 ticks a second). In a normal game that is the same length.

The check also drew its computer player's dice from Godot's unseeded global generator (`randf` in `AIStrategy` and `AIGunner`, by design: computer players differ from game to game). It now seeds that generator and the match, so it runs the same way every time.

The computer players stay outside the deterministic sim: one peer runs them and sends their input words ([document 155](155-design-a-deterministic-fixed-point-simulation)). This fix is for the tests.

## What changed in behaviour

The golden check runs the same scripted scenes before and after: ten mines in a row with a Tank and then a Jeep driving through them, both gates ticked by hand under a blocking schedule, a probe grid of the Tank against each gate's bars, a Jeep carrying the flag (driving, turning, dropping and taking it again), a flag drifting in water, and a Heli held off two map edges until the guard fires.

- **Mines:** identical on every tick (arming, blink, triggers, explosions, damage).
- **Gate ticks and sounds:** identical. The schedule never blocks a gate on its first closing step; `objects_fx_check` covers that case.
- **The gate's bars against the Tank:** 86 of 7,128 probes changed, all on the edge of a blocked area but six. Those six are one row: a Tank turned a quarter turn, centred between gate 44's half-open bars. The Tank is 15 wide and each bar ends 7.5 from the centre, so they touch exactly. The integer test counts touching as a hit ([document 164](164-deterministic-sim-9-collision)), and the float test did not.
- **The carried flag:** at most 24,848 raw units (0.38) from the float position, from the 64-step heading matrix. The heading matches to within 1/65536 of a degree until the drop. At the drop it snaps to 0, then eases toward the carrier's again when the Jeep takes it back.
- **The cloth:** 56 ticks differ. At tick 62 the counter passed 10 while the carrier reversed; from tick 63 the carrier moved forward and back on alternate ticks. The new counter shrinks and at tick 72 steps back by six to 0x42a82. The old one stayed above 10.
- **The flag in water:** the heading is 0 from the first tick (the old one eased from 230 degrees). The drift path stays within 256 raw units over 500 ticks (direction table against float cosines).
- **The edge guard:** the frames and states are identical on every tick. The position and the rocket's start are 0x20 raw units off on each axis.

## Tests

- New engine check `objects_fx_check`:
  - the mine arms on its 158th tick, with the blink pattern and the beep;
  - a gate blocked on its first closing step plays GateMove every tick, closes by 0x8000, GateClose once, removal 60 ticks later, and the bar offsets;
  - the cloth counter's three cases, including the count-down from 10 or more;
  - the carried heading clamp for five headings, the heading step, the dropped heading snap, the land and water drift;
  - the edge guard's rising loop and its run back to 0.
- `edge_guard_check` uses integer overshoots and checks the 0x20 offset.
- `float_lint_check`: the baseline drops by 114. Three files gain a `Vector2` for their float views (`position`, `last_safe`), as S5.1's views did.
- openfire: `ai_jeep_gun_check` seeds the global generator and the match; `mine_altitude_check`, `mine_beep_check` and `missile_target_check` follow the new APIs.
- Engine 58 of 58, openfire 73 of 73.

## Known differences from the original, kept

- **The water test** (`FUN_0042f280`, for the dropped flag) is still `Water.class_at` on floats.
- **The flag's and gate's moves** do not go through `FUN_0042c830`'s collision; they set the position.
- **`FUN_0042bd40` for the gate** tests only vehicles in its bars (soldiers are S5.5b).
- **Mine triggers** are tested in `_update_mines` after every object has moved, not during the vehicle's move.
- **A shot hitting a mine** (`FUN_00409e00`, damage above 0x18000) is not ported.
- **The edge guard's RISE and AIM** test `overshoot.has(target)`, where the original also tests a field `+0x64 <= now + 0x3c` that is not traced.
- **Soldiers against the gate's bars** and the dock's mine-distance test are still on floats (S5.5b).

## Where the code is

- Engine `game/mine.gd`: `pos_fx`, `age_fx`, `advance()`, `armed_chain_fx()`.
- Engine `game/gate.gd`: `centre_fx`, `open_fx`, `target_fx`, `tick`, `bars_fx`, `carrier_in_region`, `_approach` (`FUN_0042cdd0`).
- Engine `game/flag_marker.gd`: `carried_tick`, `dropped_tick`, `_turn`, `_frames`.
- Engine `game/edge_guard.gd`: `pos_fx`, `frame_fx`, `_hunt`, `_animate`.
- Engine `game/match_controller.gd`: `off_map_overshoot_fx`, `_update_mines`, `_update_flags`, `_flag_touching`, `_gate_blocked`, `_gate_in_cell`, `_land_tile_fx`, and the gate in `vehicle_blocked` and `shell_hits_fx`.
- Engine `game/ai/nav_grid.gd`: `WATCH_TICKS`, `_now()`.
- Engine `tests/objects_fx_check.gd`.

Commits: engine `2602bf8`, openfire `e6ac96f`.

**Next:** [deterministic sim 12: the gun turrets](167-deterministic-sim-12-the-gun-turrets), S5.5b: the gun turrets (S5.5c will be the soldiers and S5.5d the Drones).
