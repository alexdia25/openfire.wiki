# 148. Computer players, part 6: logistics and the other vehicles

**Question:** phase 5 of [document 142](142-design-a-computer-opponent-for-vs-ai): how does a computer player reach what a Tank can't, keep itself supplied, and use the other vehicles? [Document 147](147-computer-players-5-the-objective) ended with targets it could not touch and a vehicle that went home whenever it ran short. Issue [#77](https://github.com/alexdia25/openfire/issues/77).

| Document | Covers |
|---|---|
| [142](142-design-a-computer-opponent-for-vs-ai) | The plan: the layers, skill levels, the order of work |
| [143](143-computer-players-1-what-a-computer-player-is-and-how-it-plugs-in) | What a computer player is, and how it plugs in where a person would be |
| [144](144-computer-players-2-the-brain) | The brain: what it decides each tick |
| [145](145-computer-players-3-navigation) | Navigation: the map of where a vehicle can drive, the path, following it, breaching, getting unstuck, the harness |
| [146](146-computer-players-4-combat) | Combat: targets, leading, the turret, flying a copy of the shot, turrets, the Drone, no spawn camping |
| [147](147-computer-players-5-the-objective) | The objective: the three plans, the orders, the vehicle choice, docking for another vehicle |
| **148 (this one)** | Logistics and the other vehicles: reach by type, the Heli, the swimming Jeep, refuelling, rearming, mines |
| [149](149-computer-players-7-skill-levels-and-the-computers-half) | Skill levels and the computer's half of a split screen |

**A port feature.** The original has no computer-driven vehicle ([document 113](113-worked-example-the-originals-computer-opponents)). Nothing here is traced, but the rules it plays by are:
- the zones ([document 55](55-worked-example-fuel-and-service-zones)) and rearming ([document 72](72-worked-example-ammunition-and-panel-bars));
- the Heli ([documents 85](85-worked-example-the-helis-rotor-mode) and on) and the Jeep's swim mode ([document 62](62-worked-example-water-and-swim-mode));
- the mines ([documents 60](60-worked-example-mines) and [75](75-worked-example-scattered-mines-and-the-mine-layer)), the Drone's camp timer ([document 115](115-worked-example-the-drone-that-punishes-camping)).

## The answer, up front

1. **"Can it get there?" is now asked per vehicle type.** A Tank's way to the base says nothing about a target on an island. The strategy asks each type's own navigation grid, and picks the vehicle that gets there.
2. **The Heli flies a route.** It uses the same search as everything else, but only when the straight line crosses a turret's reach. It hovers short of what it shoots, because its shots land about 61 px ahead of it.
3. **The Jeep swims.** Deep water is passable to it at four times the cost, and it presses the swim button as its path reaches the water and again as it leaves.
4. **Short of fuel or out of shells, it goes to a zone** when one is nearer than home, and stands there until served. Otherwise it docks, as in document 147.
5. **A Heli can't use a zone.** It never comes down to a zone's height, so it docks.
6. **A defender lays mines.** Defend picks a vehicle with a mine layer when it has mines, and lays them on an arc across the way the other side comes.
7. **A vehicle no longer drowns itself.** A blind unstick move on a shore used to drive a Tank into deep water.
8. **The harness found a hole in the no-camping rule,** and it's closed: turret fire no longer counts as the enemy hitting it (step 6).
9. **What it achieves:** it reaches most of what it couldn't, and it finishes games more often: 5 wins in 21 five-minute games. Most games still run out of time. See step 7.

## Step 1: reach depends on the vehicle

Phase 4 asked one question: can a Tank reach it? Now `can_reach` takes a type, and works it out on that type's grid from the base:

```gdscript
## game/ai/ai_strategy.gd
func can_reach(mc: MatchController, ps: PlayerSlot, type: int, t: Vector2i, within: float) -> bool:
	var key := "%d:%s" % [type, t]
	if not _reach.has(key):
		var grid := NavGrid.for_type(mc, type, ps.vehicle.player_index())
		if grid.flies:
			_reach[key] = true
		else:
			var way := grid.find_path(grid.tile_of(ps.spawn_px), t, REACH_SEARCH_NODES)
			var end: Vector2 = way[way.size() - 1] if not way.is_empty() else ps.spawn_px
			_reach[key] = end.distance_to(grid.centre_of(t)) <= within
	return _reach[key]
```

`_means_for` picks the vehicle: the one it's in if that one will do, else the best in stock. An Attack in the wrong vehicle docks for the right one. `give_up` now names a type too: a Tank that can't get to a target says nothing about a Heli.

| The goal | Who can do it | Within |
|---|---|---|
| shoot a tile | the best gun that gets near: Tank, then MSV, then Heli | 200 px |
| fetch or carry a flag | a Jeep, by land or swimming | 32 px |

## Step 2: the Heli

Its numbers are the game's own:
- it has 15 hit points and carries 400 fuel;
- the first button fires down and ahead, and the second fires level, which the gunner treats as its raised fire;
- it stops slowly: friction is only 0.02 a tick.

**Reach.** The gunner needs to know where a shot lands. A shot fired down at a pitch from height z comes down z / tan(pitch) ahead:

```gdscript
## game/ai/ai_gunner.gd, reach_px
if float(spec.get("pitch_deg", 0.0)) > 0.0:
	return float(spec["z"]) / tan(deg_to_rad(float(spec["pitch_deg"])))   # fired down: it lands that far ahead
```

From its flying height of 50 that's about 61 px. `Vehicle.shot_spec` works for the Heli now, because `heli_guns` split its shot in two as the other weapons had (no effect in `shot_spec`, the firing in `tick`), so a copy of its shot can be flown like any other ([document 146](146-computer-players-4-combat)).

**Hovering.** Flying over a target would put the shots behind it, so the brain sends it to a point short of the tile, at three quarters of its reach (`HOVER_SHARE`).

**Braking.** A flier coasts a long way. Near its goal the navigator compares the stopping distance with what's left, and brakes.

```gdscript
## game/ai/ai_navigator.gd
if grid.flies and path.size() <= 1 and v.speed > 0.0 and v.position.distance_to(goal) < v.speed * v.speed / (2.0 * v.brake) + ARRIVE_PX:
	w = (w & ~InputWord.UP) | InputWord.DOWN   # it coasts a long way: brake in time
```

**Routes.** At first the Heli flew in a straight line, as nothing on the ground stops it. On RFMAP176 that line crossed the turrets round the target, and Heli after Heli went down on the way in. So it now searches like anything else, when it needs to:

![A flier takes the straight line unless that crosses a turret's reach; then it searches, where turret reach costs extra](images/148-heli-route.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TD
    A["find_path, for a flier"] --> B{"does the straight line<br/>cross a turret's reach?"}
    B -- no --> C["one leg: straight there"]
    B -- yes --> D["the search all vehicles use:<br/>turret reach costs extra,<br/>nothing else blocks it"]
    D --> E["simplify: no shortcut back<br/>into a turret's reach"]
```

</details>

Tiles at either end of the line don't count: if the target itself is guarded, it has to go in anyway.

## Step 3: the swimming Jeep

Deep water was impassable on every grid. Now a vehicle that swims can cross it at `SWIM_COST` 4 a tile, a quarter of its speed ([document 62](62-worked-example-water-and-swim-mode)).

The swim button is awkward in three ways:
- it takes a fresh press;
- it only switches on in water;
- on land, swim mode leaves the Jeep nearly stuck.

So the brain looks a little way along its path:

```gdscript
## game/ai/ai_brain.gd
func _swim_word(mc: MatchController, v: Vehicle, prev: int) -> int:
	if not v._swims():
		return 0
	var bit := AIMotor.button(v, "swim")
	if bit == 0 or prev & bit:
		return 0
	var ahead := v.position
	if not nav.path.is_empty():
		ahead += (nav.path[0] - v.position).limit_length(SWIM_LOOK_PX)
	var deep := v.water_class == 2 or Water.class_at(mc.level, mc.pack, ahead) == 2
	if deep and v.swim_target == 0.0 and v.water_class != 0:
		return bit
	if not deep and v.swim_target == 1.0:
		return bit
	return 0
```

## Step 4: refuelling and rearming

Phase 4's answer to running short was to go home. The map has better answers: most maps have pumps and depots. Of the 80 maps RFMAP100 to RFMAP179, 71 have pumps and 68 have depots.

**Finding them.** A zone is a shape on a tile, with the zone callback, the "may enter" bit in its byte +8, and its kind in byte +9 (1 refuel, 2 rearm; [document 55](55-worked-example-fuel-and-service-zones)). The match reads them from the pack's data, so a modded pack's zones work too. The port helper is pure, and `_find_zones` runs once:

```gdscript
## game/match_controller.gd
func service_points(v: Vehicle, kind: int) -> Array:
	if not _zones.has(kind):
		_zones[kind] = _find_zones(kind)
	var out: Array = []
	for z in _zones[kind]:
		var t: Vector2i = z["tile"]
		if level.get_coastal_id(t.x, t.y) == int(z["id"]) and Collision.z_ranges_overlap(v.hit_z[0] + v.z, v.hit_z[1] + v.z, float(z["z"][0]), float(z["z"][1])):
			out.append(z["at"])
	return out
```

The height test is what rules the Heli out: a pump's zone is z 0 to 3, a depot's 0 to 15, and a Heli is at 50. A tile that's been destroyed no longer counts.

**Where to stand.** A pump's zone is a 6 × 6 box, 12 px from the tile's centre, right beside the pump's solid body. Aim for its centre and a vehicle runs into the pump, so the point it drives to is `ZONE_STAND_PX` (6) further out from the tile's centre. The zone only has to touch the vehicle's shape.

![A pump tile: the solid body, the small zone beside it, and the stand point just beyond the zone](images/148-pump-stand-point.svg)

**Deciding.** `order` asks this before anything but the carrier's orders:

![Short of fuel or ammunition: a zone nearer than home, else dock](images/148-service.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TD
    A{"under 15% fuel,<br/>or no shells?"} -- no --> P["carry on with the plan"]
    A -- yes --> B{"a zone that serves it,<br/>nearer than home, not by their pad,<br/>not given up on?"}
    B -- yes --> C["refuel / rearm:<br/>go, park, stand still"]
    C --> D{"90% fuel,<br/>or shells full?"}
    D -- no --> C
    D -- yes --> P
    B -- no --> E["swap: dock at home"]
```

</details>

It stays once it's started, or it would leave at the first drop of fuel (`zone_wanted`).

**Standing.** A zone only works while the vehicle stands still, and it has to have entered the zone while moving ([document 55](55-worked-example-fuel-and-service-zones)). So the brain parks at a crawl, as it does on a pad. A zone that gives nothing for `SERVE_PATIENCE_TICKS` (4.8 s) is given up on.

**The camp timer gets in the way.** Refilling from 10% to 90% of a 400-unit tank takes about 10 s (0.5 a tick). The Drone comes after 5.8 s on one tile, and only changing tile resets the timer ([document 115](115-worked-example-the-drone-that-punishes-camping)), for a person too. So a vehicle being served stays until 90% of the limit (`SERVE_CAMP_SHARE`), steps off its tile and comes back. My first version gave up on every pump, because patience counted the trip off the tile as the zone failing. It now counts from the last tick that gained anything.

## Step 5: mines

Mines work only with two players, so they apply here ([document 75](75-worked-example-scattered-mines-and-the-mine-layer)). They suit one plan: Defend. `wanted_vehicle` takes a mine layer when the reserve has mines, and then:

```gdscript
## game/ai/ai_strategy.gd
func mine_spot(mc: MatchController, ps: PlayerSlot, v: Vehicle, at: Vector2, foe: PlayerSlot) -> Vector2:
	if foe == null or mc.mines_left(v) <= 0:
		return Vector2(INF, INF)
	var way := (foe.spawn_px - at).normalized()
	var grid := NavGrid.for_vehicle(mc, v)
	var best := Vector2(INF, INF)
	var best_d := INF
	for k in MINE_SPOTS:
		var spot := at + way.rotated(deg_to_rad((k - MINE_SPOTS / 2) * MINE_SPREAD_DEG)) * MINE_RING_PX
		var t := grid.tile_of(spot)
		if not grid.passable(t) or Water.class_at(mc.level, mc.pack, spot) == 2 or spot.distance_to(ps.spawn_px) < OWN_PAD_CLEAR_PX \
				or spot.distance_to(foe.spawn_px) < AIBrain.keep_out_px(mc, foe) or not can_reach(mc, ps, v.vehicle_type, t, CARRIER_REACH_PX) or _mined(mc, spot):
			continue
		if v.position.distance_to(spot) < best_d:
			best_d = v.position.distance_to(spot)
			best = spot
	return best
```

- **Five spots on an arc,** 128 px from what it protects, 30 degrees apart, facing the other base. It takes the nearest empty one, holds the mine button there, and moves on.
- **Not by its own pad** (96 px), and not inside the ring round the other side's pad: a minefield there would be spawn camping by other means.
- **Mines go off under anyone,** its layer too: there's no owner rule ([document 60](60-worked-example-mines)). Their 2.5 s fuse gives it time to leave, and the grid already charges for known mines, so it steers round them. So does the other computer player, which at this stage knows of every mine. What it may know is a question for phase 6.

## Step 6: what the harness found

- **Heli after Heli died on the straight line** into RFMAP176. That's step 2's routes. Targets broken on the eight water maps went from 5 to 7, flags out from 3 to 4.
- **`serves` stayed at 0 on the first drained run, and that wasn't a bug.** The new `RF_AI_DRAIN` option takes side 0's fuel and shells at intervals, to see whether it gets served. On the maps tried, the plan had picked a Heli, which is right to dock. Tank maps showed the real problem, the camp timer above.
- **A Tank drowned itself every 30 s on RFMAP156.** It couldn't reach anything, stood at the shore, and its blind unstick moves took it into deep water. Three Tanks went in 100 s. A recovery move now loses its throttle if deep water lies 40 px ahead:

```gdscript
## game/ai/ai_navigator.gd
func _recover_word(mc: MatchController, v: Vehicle) -> int:
	var w := _recover_move
	if v.lands_before_docking() or v._swims() or not w & (InputWord.UP | InputWord.DOWN):
		return w
	var way := Vector2.from_angle(deg_to_rad(v.heading_deg)) * (SHORE_LOOK_PX if w & InputWord.UP else -SHORE_LOOK_PX)
	return w & ~(InputWord.UP | InputWord.DOWN) if Water.class_at(mc.level, mc.pack, v.position + way) == 2 else w
```

- **The no-camping rule had a hole, and turrets opened it.** A protected vehicle stops being protected if it has just hit the computer player ([document 146](146-computer-players-4-combat)). But "hit" meant *lost hit points*, from anything. On RFMAP176 an MSV attacking near the other pad was under fire from the turrets there, so that exception stayed on, and it sat 2 px from the pad shooting each vehicle as it came up, for 6 s. Only a shell from another vehicle counts now. The shell's shooter is kept in a new port field:

```gdscript
## game/match_controller.gd, _shell_hits_vehicle
v.last_shot_by = p.shooter
```

```gdscript
## game/ai/ai_brain.gd, _fight_or_drive
_since_hit = 0 if _last_hp >= 0.0 and v.hp < _last_hp and is_instance_valid(v.last_shot_by) and v.last_shot_by is Vehicle else _since_hit + 1
```

- **An MSV with no rockets planned its way home through a wall.** It was going home because it had nothing left to shoot with, and the route it chose needed a shot. The search now takes `armed`: without ammunition, a breach is a wall.

## Step 7: the results, plainly

Every run below is on the final code unless it says otherwise.

**All 104 two-sided maps, 6,000 ticks (96 s) each,** the same run as in document 147:

| | Phase 4 | Phase 5 |
|---|---|---|
| shots | 13,438 | 9,903 |
| kills | 206 | 184 |
| targets broken | 48 | **89** |
| flags out | 29 | **49** |
| matches won | 1 | 2 |
| Drones shot down / sent | not counted | 5 / 15 |
| swaps by docking | not counted | 47 |
| average ms a tick, whole match | 4.0 | 4.5 |
| slowest map's average | not counted | 11.6 |
| longest camped at a protected pad | | 186 ticks (limit 250) |

This run had 81% of the ticks in Attack, 11% in Hunt and 8% in Defend, counting both sides. In 96 s nothing runs out of fuel, so `serves` is 0.

**Every 5th map, 20,000 ticks (5.3 min) each, head to head, 21 maps:** 5 matches won, 33 targets broken, 18 flags out, 7 zone visits finished, 11 mines laid, 18 of 22 Drones shot down, no camping over the limit. Phase 4's nearest figure was 1 win in 13 land maps at 8 minutes, so these aren't like for like, but this set includes the water maps, where phase 4 had no way to win.

**The eight maps it could not touch, solo against an idle side, 20,000 ticks:** 2 matches won (RFMAP106, RFMAP136), 7 targets broken and 4 flags out. Before the Heli's routes that was 5 and 3. This run predates the last fixes in step 6.

**Forced service, `RF_AI_DRAIN=3000`, four Tank maps, 9,000 ticks:** 4 serves, 2 swaps, 2 wins.

**Mines, `RF_AI_PLAN=defend`, four maps, 8,000 ticks:** 21 mines laid.

**One check still fails.** The 104-map run stops at 1 failure, RFMAP104, flagged in document 147: a Tank going home is wedged for just over 10 s, backing out of a corner, and then carries on. It's not new, and I've left it open.

**Why it still doesn't win most games:**
- **Two equal players stall each other,** as in document 147. Many head-to-head games get a target down and a flag out, and then a Jeep with 1 hit point has to bring it home past the other player.
- **Time.** The sampled games stop at 5.3 minutes, and some were still mid-way.
- **Some maps have no answer yet:** RFMAP156 has no Heli in stock, so nothing can reach its target.
- **A flier isn't good at breaking a guarded target.** It has to come within 61 px, and it's fragile.
- **Most vehicles die before they're short of anything,** so zones matter less than I expected: 7 visits in 21 games.

## What is still missing

| What | Where |
|---|---|
| use a Jeep as the gun where nothing else reaches the target (RFMAP156 has no Heli in stock, so it holds the shore) | not planned yet |
| carry on after a Heli's turret fight: it is shot down near well-guarded targets, as it must close to 61 px | 6. skill profiles, or later |
| search for the active target as a person must; know only the mines a person could see | 6. skill profiles |
| not compensate for knockback when leading, below top skill | 6. skill profiles |
| be easier or harder | 6. skill profiles |
| show the computer's half in split screen | 6. skill profiles |

## Tests

- **Engine, `tests/ai_strategy_check.gd`** (added to, on the synthetic pack with a pump and a depot):
  - the stand point lies outside the zone, away from the pump; a flier at 50 finds no zone;
  - with fuel it carries on; short of it, to the pump; home nearer, it swaps; it stays past the low mark; with enough, back to the plan;
  - the same for shells and the depot; a zone given up on isn't offered again;
  - a defender with mines in reserve picks the mine layer; without, any gun;
  - the mine spot is on the arc, on the other side's way in; at the spot, the mine button; a mine there, the next spot; none left, no spot.
- **Engine, `ai_combat_check`:** hit by something other than a vehicle, the vehicle on its pad is still no target.
- **Engine, `ai_navigation_check`:** with nothing to shoot with, a wall is a wall.
- **Openfire:** the harness now prints `serves` and `mines`, and takes `RF_AI_DRAIN`.

## Where the code is

| File | What |
|---|---|
| `game/ai/ai_strategy.gd` | `can_reach` by type, `_means_for`, `_service_order`, `zone_wanted`, `service_point`, `mine_spot`, `_mine_layer_in_stock` |
| `game/ai/ai_brain.gd` | `_swim_word`, `_serve`, hovering, laying (`Do.SERVE`, `Do.LAY`), `SERVE_CAMP_SHARE` |
| `game/ai/ai_gunner.gd` | `reach_px` for a shot fired down; the Heli as a gunner |
| `game/ai/ai_navigator.gd` | braking a flier, `_recover_word` |
| `game/ai/nav_grid.gd` | swimming, `_crosses_danger`, `armed` |
| `game/vehicle.gd`, `game/vehicle_modules/heli_guns.gd` | `shot_spec` for the Heli |
| `game/match_controller.gd` | `service_points`, `_find_zones`, `mines_left`, `last_shot_by` |
| `tools/tests/ai_match_harness.gd` (openfire) | `serves`, `mines`, `RF_AI_DRAIN` |

**Next:** [document 149](149-computer-players-7-skill-levels-and-the-computers-half), phase 6, skill profiles (document 142): easier and harder computer players, the knockback knob, and the computer's half in split screen.
