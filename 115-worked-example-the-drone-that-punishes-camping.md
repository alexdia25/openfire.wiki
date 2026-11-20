# 115. Worked example: the Drone, the aircraft that punishes a vehicle for standing still

**Question:** issue [#33](https://github.com/alexdia25/openfire/issues/33) asks what the original's enemy AI does. [Document 113](113-worked-example-the-originals-computer-opponents) surveys every enemy object; this document traces the one that is a real flying AI. [Document 97](97-worked-example-the-engine-loops) left it as a lead: a looping `Drone.SDT` voice and a spawner `FUN_0040a7b0` for a class at `0x443838`. [Document 75](75-worked-example-scattered-mines-and-the-mine-layer) left a pool of "at most 5 records" (`unk4`) unexplained. Both are this object. Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## The answer in one paragraph

**The Drone is an attack aircraft sent against a vehicle that stays on one tile for six seconds.** Every vehicle checks, each tick, whether it is still in the tile it started the tick in. After 360 ticks (5.76 s) in the same tile, and if fewer than 3 hostile gun turrets are visible in its view, the game spawns a Drone for the *opposing* team on the edge of a large rectangle around the vehicle (16 times a per-type extent in the vehicle record, so 512 units for a Tank), 50 units up. The Drone flies at the vehicle, turns hard when it has overshot, and strafes it with two alternating guns whenever it is lined up within 5 degrees and between 32 and 80 units away. One hit of 1.0 or more kills it. How many may exist per team comes from the level: `0` on difficulties 0-2, then 1, 2 or 3 as the difficulty rises, unless the level file says otherwise. Level 1 has none.

The Drone end to end, from the camping check to its removal (Steps 2 to 7):

![The Drone: a vehicle 360 ticks on one tile with fewer than 3 hostile turrets in view spawns one if the level's budget allows; it attacks, flying at the target and firing in passes; without a target it drifts until 60 ticks undrawn; a hit of 1.0 or more kills it](images/115-drone.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  C["each vehicle, each tick:<br/>still in the same tile?"] -- "no, or it fired:<br/>timer restarts" --> C
  C -- "yes, for 360 ticks<br/>(timer restarts)" --> T{"under 3 hostile<br/>turrets in view?"}
  T -- no --> C
  T -- yes --> B{"a free record in<br/>the other team's pool?"}
  B -- "no (the level's budget)" --> C
  B -- yes --> S["FUN_0040a7b0: spawn on the<br/>rectangle's edge, 50 units up"]
  S --> F["fly at the target: turn<br/>2.25 deg/tick if ahead,<br/>5.6 behind and far, 1.1 behind and close"]
  F --> G{"within 5 deg,<br/>32-80 units,<br/>cooldown over?"}
  G -- yes --> SH["fire type 0xb from one gun<br/>(+ tracer if a Heli),<br/>the other gun in 10 ticks"]
  SH --> F
  F -- "target died or docked" --> D["drift on momentum"]
  D -- "60 ticks undrawn" --> R
  F -- "hit of 1.0 or more" --> K["killed: explosion,<br/>wreckage"]
  D -- "hit of 1.0 or more" --> K
  K --> R(["removed: pool record freed,<br/>the last one stops the voice"])
```

</details>

## Step 1: the object

The class tables are found by scanning for them (document 113, Step 2). The Drone's is `0x443838`, class 9, name `"Drone"` (string at `0x44305c`):

| `0x443838 +` | value | meaning |
|---|---|---|
| `+0x00` | `9` | class number |
| `+0x08` | `0x409fa0` | init: attach a pool record, zero the speed and velocity, `obj+0x70 = 0x443118` (the type constants) |
| `+0x0c` | `0x40a010` | end handler: explosion and wreckage if killed, free the pool record |
| `+0x10` | `0x40a150` | per-tick: run the behaviour in `obj+0x18` until it returns 0 |
| `+0x14` | `0x443740` | draw descriptor |
| `+0x1c` | `0x40a280` | the first behaviour (copied to `obj+0x18`): **the attack** |
| `+0x30` | `0x6e` | a size/priority value (not traced) |
| `+0x38` | `0x40a760` | collision with another object |
| `+0x3c` | `0x40a6e0` | hit by a projectile |

The object's fields as the code uses them: `+0x2c` the **target** (the vehicle, set by the generic link function `FUN_0042cc50`), `+0x40/+0x44/+0x48` position, `+0x4c` heading, `+0x54` speed, `+0x58` roll, `+0x5c/+0x60` velocity x and y, `+0x68` pitch, `+0x6c` the pool record, `+0x70` the type constants.

## Step 2: when one is created

The only caller of the spawner is the **vehicle's own per-tick function** `FUN_0040b980`, at `0x40be20`. Decompiled, the part that matters (`local_8` is the block `obj+0x5c` points at, the view the vehicle is bound to; `param_2` is the vehicle):

```c
iVar3 = *(int *)(param_2 + 0x1c);                      // the vehicle's tile (cell pointer), read BEFORE it moves
...                                                    // the vehicle moves
if (*(int *)(param_2 + 0x1c) == iVar3) {               // still in the same tile
  if ((*(int *)(local_8 + 0xcc) + _DAT_004452b8 < DAT_00480d38) &&   // timer + 0x168 < now
     (*(int *)(local_8 + 0xcc) = DAT_00480d38,                       // restart the timer
      *(int *)(&DAT_0048c7a0 + *(int *)(local_8 + 8) * 4) < 3)) {    // fewer than 3 hostile turrets in view
    FUN_0040a7b0(param_2);                             // spawn a Drone against this vehicle
  }
} else {
  *(int *)(local_8 + 0xcc) = DAT_00480d38;             // moved to another tile: restart the timer
}
```

Translation, with what confirms each value:

- `obj+0x1c` is the cell pointer ([document 112](112-worked-example-the-submarine): the 128 x 128 cell array at `0x46aa30`, one cell per 32-unit tile). Same pointer before and after the move means the vehicle is still in the same tile.
- `_DAT_004452b8` (`DumpDwords.java 0x4452b0 4`) is `0x168` = **360 ticks**, 5.76 s at the 62.5-tick rate. The timer is restarted whenever the vehicle changes tile *and* every time it fires (**wrong about firing, corrected below**), so a camper gets a new Drone check every 360 ticks, not one every tick.
- `DAT_0048c7a0` is a per-view counter. Its writers (`FindPointerRefsMulti.java 48c7a0`) are `FUN_00408d60` (zeroes it at the start of drawing a view) and `FUN_00408c80` (adds 1 for every object drawn in that view whose class is 2, a **Turret Gun**, and whose team differs from the view's, [document 114](114-worked-example-the-gun-turrets)). So the gate reads "fewer than 3 hostile turrets on screen". Near an enemy fort the Drones stay home; in an empty field they come.
- It applies to **every** vehicle, whatever the type, and in two-player games to both players. (Index caveat: the draw side indexes the counter with the view's `+4` field, the spawn side with `+8`; both are the view's own number as far as the code shows, but the two fields were not proven equal.)

*The port code*, built in [document 130](130-worked-example-building-the-drone): the test is
`MatchController._camp_tick_slot`, run once a tick for each player:

```gdscript
# game/match_controller.gd
func _camp_tick_slot(ps: PlayerSlot) -> void:
	var v := ps.vehicle
	...
	var tile := Vector2i(int(floor(v.position.x / tsz)), int(floor(v.position.y / tsz)))
	if tile != ps.camp_tile:                                   # moved to another tile: restart the timer
		ps.camp_tile = tile
		ps.camp_timer = _drone_clock
		return
	var camp: Dictionary = pack.drone["camp"]
	if ps.camp_timer + float(camp["ticks"]) < _drone_clock:   # timer + 0x168 < now
		ps.camp_timer = _drone_clock                           # restart the timer
		if _hostile_turrets_in_view(v) < int(camp["hostile_turret_limit"]):   # DAT_0048c7a0 < 3
			_spawn_drone(v)
```

**Correction (2026-10-13): firing does not restart the timer.** The step above says it does, but no code shows it.
`FindDispOps.java 0x401000 0x437000 "+ 0xcc],"` lists every write to a `+0xcc` field. Four are in the vehicle's
tick function, and none is in its weapon dispatch (`0x40bfbe-0x40c026`, [document 60](60-worked-example-mines)):

```
0040bb00  MOV dword ptr [ECX + 0xcc],EAX   ; the vehicle's set-up: the timer starts when the vehicle is made
0040bc66  MOV dword ptr [ECX + 0xcc],EAX   ; after CALL [state + 0xc] answers non-zero: the type's own routine is running
                                           ;   (the Jeep's and Heli's dock routines, document 77), and the tick returns here
0040bdeb  MOV dword ptr [ECX + 0xcc],EAX   ; the restart after a check (the decompile above)
0040be0c  MOV dword ptr [ECX + 0xcc],EDX   ; moved to another tile
```

So a vehicle that sits and shoots is a camper like any other, which is what the port does. The port restarts the
timer when the vehicle is docked, frozen or dead. That stands in for `0x40bb00` and `0x40bc66`, but it is not an
exact copy of either.

## Step 3: the budget, and where the level sets it

Spawning takes a record from a free list. `FUN_00409ea0(count)` builds two lists, one per team, of `min(count, 5)` records of 32 bytes (`0x457f60` / `0x457fb0`); `FUN_0040a7b0` pops one and gives up if the list is empty. It is called once from the level set-up `FUN_004092d0` (`0x40936a`):

```c
if (DAT_00448e84 == 0xff)                              // the level did not say
  DAT_00448e84 = *(byte *)(0x442fd8 + DAT_00442fc0);   // table indexed by the level's difficulty (LEVL)
FUN_00409ea0(DAT_00448e84);
```

The table at `0x442fd8` (`DumpDwords.java 0x442fd0 6`): bytes `0 0 0 1 1 2 2 3 3`, indexed by `LEVL` 0 to 8. `DAT_00448e84` is the parser value the converter calls **`unk4`**: `FUN_00413f00` reads it from byte `+0xc` of the level's vehicle chunk (documents 73 and 75; `0xff` = not given). So **`unk4` is the Drone budget per team**, capped at 5.

Across the 204 levels (`level.json`: `levl_value`, `vehicle_params.unk4`):

| LEVL | levels | Drones per team |
|---|---|---|
| 0, 1, 2 | 47 | 0 |
| 3 | 21 | 1 |
| 4 | 27 | 1 (one level 3, one level 4) |
| 5 | 24 | 2 (four levels 3) |
| 6 | 28 | 2 (four levels 3, one 4, one 5) |
| 7 | 25 | 3 (one level 5) |
| 8 | 32 | 3 (two levels 2, one 4) |

157 of 204 levels have Drones. **Level 1 (RFMAP001, LEVL 0) has none**, so the vertical slice never meets them. The first levels that do are those of difficulty 3.

## Step 4: where it appears

`FUN_0040a7b0(vehicle)` decompiled, trimmed:

```c
lane = FUN_0041d3d0(4);                                 // random 0..3
if (class(param_1) == 1) {                              // a vehicle: the rectangle comes from its type record
  ext_x = record[0x27c] * 0x100000;  ext_y = record[0x280] * 0x100000;     // 16 units per count
  rect = { -ext_x, -ext_y, +ext_x, +ext_y };
}
for (tries = 0; tries < 4; tries++) {                   // up to four lanes, wrapping
  if (FUN_0040aa90(lane, &pos, param_1, &rect)) {       // a point on the rectangle's border, not in the other player's rectangle
    team = param_1->team ^ 1;                           // the OPPOSING team
    rec = freelist[team]; ... FUN_0042c290(0x443838, team, pos.x, pos.y, 0x320000, rec);   // z = 50 units
    FUN_0042cc50(drone, param_1);                       // target = the vehicle
    FUN_0042c290(0x443078, ...);                        // its shadow (class 4)
    FUN_00413100(drone, 0x4438a0, 1000);                // a radar entry (see Not traced)
    return drone;
  }
  lane = (lane + 1) & 3;
}
```

The record fields (`0x4456b8 + type * 0x2e8`): `+0x27c` / `+0x280` are 32 / 32 (Tank), 16 / 16 (Jeep), 39 / 34 (MSV), 32 / 32 (Heli). So the half-extents are **512 x 512 units for a Tank or Heli, 256 for a Jeep, 624 x 544 for an MSV**: the Drone appears far outside the screen and has to fly in. `FUN_0040aa90` picks lane 0 = top edge, 1 = right, 2 = bottom, else left, with a random point along that edge, and refuses a point that falls inside the *other* player's rectangle (so it cannot pop into view of the second player). With one player there is nobody to refuse it.

**Sound.** The first Drone alive starts a looping voice, `FUN_004232d0(1, 0x44b568, 0, 1)` = `Sound/Drone.SDT` ([document 97](97-worked-example-the-engine-loops), whose lead this closes). `FUN_0040a150` keeps, for each view, the position of the **nearest** Drone (`DAT_00457f70` for view 0, `DAT_00457f7c` for view 1) as the voice's position, and the end handler stops the voice when the last Drone is gone (`FUN_004232d0(9, ...)` when the live count `DAT_00457f90` reaches 0).

> **Corrected by [document 169](169-deterministic-sim-14-the-drones) (stage S5.5d):** the port code below is the old one. It tried only the first lane; it now tries the next lane for each refused point, four in all, as above. Its pool was a count; it is now the original's per-side list of records, and a record outlives its Drone: only the link and the bumper are cleared when it is taken and `killed` when it is given back, so the next Drone of that side starts with the last one's gun pitch, gun and shot timer. The timestamps are the level's clock (`DAT_00480d38`). The constants below are exact in 16.16: T[0] is `0x3d7`, T[9], T[10] and the climb are `0x4ccc` (0.3 rounds to `0x4ccd`), and the aim window is `0xe38e` each way.

*The port code*: the spawn is `MatchController._spawn_drone`; the pool check is `_drone_live[side] >= _drone_cap()`
(the budget of Step 3, at most 5):

```gdscript
# game/match_controller.gd
func _spawn_drone(v: Vehicle) -> Drone:
	var cfg: Dictionary = pack.drone
	var sp: Dictionary = cfg["spawn"]
	var ext: Array = sp["extent_by_type"][clampi(v.vehicle_type, 0, (sp["extent_by_type"] as Array).size() - 1)]
	var ex := int(ext[0]) * int(float(sp["extent_unit"]))       # 16 x the record's extents
	var ey := int(ext[1]) * int(float(sp["extent_unit"]))
	var lane := randi() % int(sp["lanes"])                      # one of the four borders
	var at := v.position
	match lane:
		0:
			at += Vector2(float(randi() % (2 * ex) - ex), float(-ey))
		1:
			at += Vector2(float(ex), float(randi() % (2 * ey) - ey))
		2:
			at += Vector2(float(randi() % (2 * ex) - ex), float(ey))
		_:
			at += Vector2(float(-ex), float(randi() % (2 * ey) - ey))
	...
	elif _drone_point_refused(at, v):
		return null   # FUN_0040aa90 returned 0: no Drone this time
	var side := v.player_index() ^ 1                            # for the opposing team
	if _drone_live[side] >= _drone_cap():
		return null   # the side's pool is empty
	var d := Drone.new(cfg, side, at, v)
	...
```

## Step 5: how it flies

`FUN_0040a480` is the movement, shared by every behaviour. Its type constants are at `0x443118` (`DumpDwords.java 0x443100 24`), `T[n]` below, raw 16.16 unless stated:

| `T[n]` | value | used as |
|---|---|---|
| 0 | `0x3d7` | velocity change per tick (the Drone's inertia: 0.015 units/tick) |
| 1 | `0x6666` | turn rate when the target is ahead (2.25 degrees/tick) |
| 2 | `0x3333` | turn rate when the target is behind and close (1.125) |
| 3 | `0x10000` | turn rate when the target is behind and far (5.625) |
| 4 | `0x4b0000` | the "far" distance, 75 units |
| 5-8 | `-6, 0.5, -3.5, 0.5` | roll and pitch tilt (the banking look; not needed for behaviour) |
| 9 | `0x4ccc` | acceleration, 0.3 units/tick per tick |
| 10 | `0x4ccc` | gun pitch rate |
| 11 | `0x50000` | gun pitch limit: **5.0 steps** below the body's pitch (document 130 corrects the `5` this read) |
| 12 | `10` | ticks between shots |
| 13 | `0x200000` | minimum firing distance, 32 units |
| 14 | `0x500000` | maximum firing distance, 80 units |

```c
// FUN_0040a480 (movement), the parts that decide where it goes
vx = FUN_00410b70(speed, table_x[heading]);  obj.vel_x = approach(obj.vel_x, vx, T[0] * dt);   // same for y
if (z != 0x320000) z += clamp(0x320000 - z, -0x4ccc * dt, +0x4ccc * dt);                        // hold 50 units
FUN_0042c830(obj, &velocity_times_dt);                  // move, with collision
if (speed < 0x18000) speed += T[9] * dt;  if (speed > 0x18000) speed = 0x18000;                // cap 1.5 units/tick
if (state[+0x18] != 0) { push away from the object that bumped it }                            // Drone against Drone
```

So the Drone accelerates to **1.5 units per tick (94 units/s)**, holds 50 units of altitude, and keeps momentum (the velocity chases the heading slowly), which is why it swings wide when it turns.

*The port code* (`game/drone.gd`); the constants `T[n]` are the pack's `enemies/drone.json` `flight` block:

```gdscript
# game/drone.gd
## FUN_0040a480: the movement every behaviour runs.
func _fly() -> void:
	var fl: Dictionary = cfg["flight"]
	var h := int(floorf(heading)) & 63
	vel.x = move_toward(vel.x, speed * dir_x(h), float(fl["velocity_step"]))   # T[0]: the velocity chases the heading
	vel.y = move_toward(vel.y, speed * dir_y(h), float(fl["velocity_step"]))
	var hold := float(cfg["spawn"]["z"])                                       # 50 units
	var climb := 0.0
	if z != hold:
		climb = clampf(hold - z, -float(fl["climb_rate"]), float(fl["climb_rate"]))
	if _move(vel, climb) and climb != 0.0:
		_move(vel, 0.0)   # blocked while climbing: once more level (FUN_0040a480)
	var cap := float(fl["speed_cap"])                                          # 1.5 units a tick
	if speed < cap:
		speed += float(fl["accel"])                                            # T[9]
	if speed > cap:
		speed = cap
	...   # the banking look (T[5..8]) and the push from a Drone that touched it
```

## Step 6: what it decides

`FUN_0040a280`, the behaviour (decompiled, trimmed; `p1` the Drone, `p2` the constants `T`, `p3` the per-drone record):

```c
target = p1->+0x2c;
if (target == 0) { p1->+0x18 = FUN_0040a6a0; return 1; }       // no target: drift (below)
FUN_0040a480(p1, p2, p3);                                       // fly
A   = FUN_00422e70(&p1->pos, &target->pos);                     // heading from the Drone toward the target
off = (A - p1->heading) & 0x3fffff;
dist = FUN_0042cd70();
if (off <= 0x100000 || off > 0x2fffff)  rate = T[1];            // target within 90 degrees ahead
else if (T[4] < dist)                   rate = T[3];            // behind, far: turn hard
else                                    rate = T[2];            // behind, close: wide, slow turn
FUN_004319e0(&p1->heading, A, rate);                            // turn toward the target
elev = FUN_00410b80(dist, p1->z - target->z) >> 2;              // the angle down to the target
... clamp against T[11], turn the gun pitch toward it at T[10] ...
if (pitch_reached && gun_in_limit && p3->+0x14 < now           // cooldown over
    && T[13] < dist && dist < T[14]                            // 32..80 units
    && |p1->heading - A| < 0xe38e) {                           // within 5 degrees
  if (target->z > 0x20000) fire(type 3, ...);                   // a Heli (higher than 2 units): a tracer round too
  fire(type 0xb, ...) ; p3->+0x0d ^= 1 ; p3->+0x14 = T[12] + now;   // the other gun next time
}
```

`FUN_00422e70(a, b)` is the heading from `a` toward `b` ([documents 71 and 108](71-worked-example-jeep-compass-and-announcer) already use it that way). In plain words:

- It **always flies toward its target**: turn rate 2.25 degrees/tick while the target is within 90 degrees ahead; if the target is behind (it has just flown over it), 5.6 degrees/tick when more than 75 units away and 1.1 degrees/tick when closer, so it makes a tight turn only after it has flown clear.
- It **shoots in passes**: aimed within 5 degrees, between 32 and 80 units, one shot every 10 ticks, alternating the two guns (muzzle offsets `(-8, -8, 0)` and `(+8, -8, 0)` units from `0x443160`, rows of 12 bytes, rotated by the heading). At 1.5 units/tick it spends about 32 ticks inside the band, so a pass is up to three shots per gun pair.
- The shots are **projectile type `0xb`** (a `Missle`-class bullet: speed 3.5, damage 0.95, 90 ticks) and, **only against something above 2 units high (a Heli)**, also **type 3** (class `TRACER`, which is not a shot: an invisible line-of-fire probe, [document 126](126-worked-example-building-the-gun-turrets)), from `tools/extract_projectile_types.py`'s table. `DAT_0048c310`, tested right after the tracer, is its result: if it is not 0 (cover of the Drone's own side first on the line) the Drone fires nothing and waits 10 ticks (document 130).

**Losing the target.** If the vehicle dies or is removed (it docks) the link is cut and the behaviour becomes `FUN_0040a6a0`: keep flying with momentum, and when 60 ticks have passed since the Drone was last drawn (`state+8` is written by its draw callback `0x409ef0` every frame it is on screen) remove it.

*The port code*:

```gdscript
# game/drone.gd
## FUN_0040a280.
func _attack() -> void:
	if not _alive_target():
		state = State.DRIFT                                    # FUN_0040a6a0
		return
	var fl: Dictionary = cfg["flight"]
	var gn: Dictionary = cfg["gun"]
	_fly()
	var a := heading_steps_to(position, target.position)
	var off := fposmod(a - heading, 64.0)
	var dist := distance(position, target.position)
	var rate: float
	if off <= 16.0 or off > 48.0 - 1.0 / 65536.0:
		rate = float(fl["turn_ahead"])   # the vehicle within 90 degrees ahead
	elif dist > float(fl["far_distance"]):
		rate = float(fl["turn_behind_far"])   # behind and far: turn hard
	else:
		rate = float(fl["turn_behind_close"])   # behind and close: wide
	heading = Turret.turn_heading(heading, a, rate)          # FUN_004319e0
	var elev := rad_to_deg(atan2(z - float(target.get("z")), dist)) / STEP_DEG   # FUN_00410b80: the angle down to the vehicle
	...   # the gun pitch against T[11], 5.0 steps (document 130)
	if gun_pitch == want and can_fire and next_shot < now and float(gn["min_distance"]) < dist and dist < float(gn["max_distance"]):
		var w := float(gn["aim_window_steps"])
		if fposmod(heading - a + w, 64.0) < 2.0 * w:          # within 5 degrees
			_shoot(a, elev, gn)

func _shoot(a: float, elev: float, gn: Dictionary) -> void:
	if float(target.get("z")) > float(gn["airborne_z"]) and probe.is_valid():
		# a Heli: the tracer first (FUN_00415480, type 3); if cover of the Drone's own side is in the way there is no shot and the interval restarts
		if int(probe.call(self, a, elev)) != 0:
			next_shot = now + float(gn["interval_ticks"])
			return
	if fire.is_valid():
		fire.call(self, int(gn["projectile"]), muzzle_index, a, elev)   # type 0xb
		muzzle_index ^= 1                                              # p3->+0x0d ^= 1: the other gun next
		next_shot = now + float(gn["interval_ticks"])                  # T[12] + now
```

Losing the target: `_step` runs `_fly()` in the `DRIFT` state and ends the Drone once it has not been drawn for
`drift_undrawn_ticks` (60).

## Step 7: how it dies

The hit handler `0x40a6e0` (slot `+0x3c`, `DisasmForce.java 0x40a6e0 0x40a7b0`):

```
0040a6e6  CMP dword ptr [EBP+0x10],0x10000 ; JGE ...      ; damage >= 1.0 ?
0040a6ef  XOR EAX,EAX ; RET                                ; less: ignored
0040a702  CMP dword ptr [ECX],0x0                          ; the other object is class 0, a Missle?
          ...                                              ; if so, push the Drone along the shell's heading (speed / 2)
0040a73e  MOV byte ptr [ECX+0xe],0x1                       ; record: killed
0040a748  CALL 0x0042c4d0                                  ; remove
```

**A hit of 1.0 or more kills it**: a Tank shell (1.0), the Jeep's missile (1.5), a bomb (4.0). The Drones' own 0.95 bullets do not kill each other. The end handler `0x40a010` runs when it is removed: if it was *killed* it makes an explosion (`FUN_0042e080`, record `0x444c80`) and throws wreckage (`FUN_0042b4e0` with the table `0x44aa90`, class 3 `FWall` pieces that inherit the Drone's velocity through the callback `0x40a120`); either way it gives its pool record back and, if it was the last, stops the voice. The collision handler `0x40a760` makes two Drones that touch remember each other so `FUN_0040a480` pushes them apart.

*The port code*:

```gdscript
# game/drone.gd
## The hit handler (FUN_0040a6e0): only a hit of the minimum damage counts; the Drone is removed with its explosion and wreckage.
func hit(damage: float) -> bool:
	if damage < float(cfg["hit"]["min_damage"]):   # 1.0 (0x10000)
		return false
	killed = true                                  # record: killed
	finished = true                                # removed; MatchController._kill_drone makes the explosion and the pieces
	return true
```

## What this means for the port

- **Applied in the port:** built in [document 130](130-worked-example-building-the-drone) (issue [#76](https://github.com/alexdia25/openfire/issues/76)), which also traces the Drone's art, its radar blip, the banking, and corrects `T[11]`. `enemy_vehicle.gd` is still not an approximation of it (document 113).
- To build it from this document the engine needs: a per-vehicle "same tile for N ticks" timer (the vehicle already knows its tile), a per-level budget (`unk4` is already read into `vehicle_params`; the table of difficulties is the only new data), a count of hostile turrets in view, the constants of Step 6 as a pack table (`enemies/drone.json`, nothing game-specific in the engine), the two projectile types (already in `projectile_types.json`), and the Drone's art (descriptor `0x443740`, shadow `0x443078`, not yet extracted).
- For levels 1-3 of difficulty 0-2 (47 levels) nothing is needed.

## Not traced, and port choices to avoid

- **The Drone's cels and draw callback** (`0x443740`, callback `0x409ef0`, parts at `0x443178` / `0x443370`): traced in document 130.
- **`DAT_0048c310`** is the tracer's result, the line-of-fire probe ([document 126](126-worked-example-building-the-gun-turrets), issue [#79](https://github.com/alexdia25/openfire/issues/79)): the Drone fires type 3 at a Heli, and if its line meets a tile of its own side first, it shoots nothing and waits 10 ticks. (This paragraph said it was written by nothing: the writers are immediate stores inside the tracer's code.)
- **The radar entry** `FUN_00413100(drone, 0x4438a0, 1000)` (the vehicles use `0x4404b0` with 10000): a plus-shaped blip, colours 205 / 104 by side; traced in document 130.
- **The per-view counter's index** (`+4` against `+8`, Step 2) and **the gun-pitch limit's second range check** (`0x40 - T[11]` mixes a step count with a raw angle, so only the upper limit can ever trigger): copied as read, not understood.
- **The size/priority word** at class `+0x30` (`0x6e`) and the roll/pitch constants `T[5..8]` are not used in the behaviour above.
- **Reaction to a vehicle inside a building or a Heli over the sea**: nothing special was found; the Drone flies at 50 units and ignores terrain.

**Next:** [Worked example: the gun turrets](114-worked-example-the-gun-turrets), the enemy object the Drone's spawn gate counts.
