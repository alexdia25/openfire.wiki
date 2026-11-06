# 152. Computer players, part 10: the Jeep as the gun

**Question:** on a map where no gun in stock can get within a shot of the other side's target, how does the computer break it? Issue [#130](https://github.com/alexdia25/openfire/issues/130), a follow-up to [#77](https://github.com/alexdia25/openfire/issues/77). The case is RFMAP156: no Heli in stock, and the target sits over water from both the Tank and the MSV.

| Document | Covers |
|---|---|
| [61](61-worked-example-jeep-missile) | The Jeep's missile: where it goes (traced) |
| [147](147-computer-players-5-the-objective) | The objective: which target, with what vehicle |
| [148](148-computer-players-6-logistics-and-the-other-vehicles) | Logistics: refuelling, rearming, swapping at home |
| [151](151-computer-players-9-the-heli-against-turrets) | The previous follow-up: the Heli against turrets |
| **152 (this one)** | The Jeep as the gun; lookalike targets shot to rubble; parking a Jeep on the pad |

**A port feature built on traced rules.** The Jeep's missile aim comes from [document 61](61-worked-example-jeep-missile), the target tile states from `terrain/coastal_damage.json`, and the Jeep's turning from [document 62](62-worked-example-water-and-swim-mode). How the computer uses them is the port's own.

## The answer, up front

1. **When no gun reaches, the Jeep is the gun.** It swims, so it gets where the Tank and MSV can't. Its missile is weak (1.5 damage a hit, 16 rounds), so it is chosen only when nothing better reaches.
2. **A Jeep can't aim.** Its missile goes for an enemy vehicle in range, else the tile it last drove into, else a random point ([document 61](61-worked-example-jeep-missile)). So within missile range of the target it drives into the tile and fires only once that tile is the one it last ran into.
3. **Three things the Jeep exposed, now fixed:**
   - a lookalike target shot down to rubble still counted as standing;
   - a Jeep never counted as out of ammunition;
   - a Jeep couldn't park on its pad.
4. **With the turrets switched off it breaks the RFMAP156 target every time.** The check, `tools/tests/ai_jeep_gun_check.gd`, broke it in all four runs. That took about 3200 ticks when the target was the active one, and about 10400 ticks for a lookalike (12 hits, one trip home for a fresh Jeep).
5. **With the turrets on, RFMAP156 is still lost.** 22 turrets ring that target, and a Jeep has one hit point.

## Step 1: choosing the Jeep

![No gun in stock gets near the target: a Jeep that can get within 48 px is the means; the Jeep drives into the tile and fires](images/152-jeep-gun.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  A["the target tile"] --> B{"a gun in stock gets<br/>within a shot of it?"}
  B -- yes --> C["that gun (as before)"]
  B -- no --> D{"a Jeep gets within 48 px?<br/>(it swims)"}
  D -- no --> E["no means: hunt instead"]
  D -- yes --> F["take a Jeep"]
  F --> G["navigate to it<br/>(breaching walls on the way)"]
  G --> H{"within missile range<br/>(61 units)?"}
  H -- no --> G
  H -- yes --> I["drive into the tile"]
  I --> J{"the tile it last drove into<br/>is the target?"}
  J -- yes --> K["fire"]
  J -- no --> I
  K --> L{"missiles left?"}
  L -- yes --> I
  L -- no --> M["rearm at a depot, or home for another Jeep"]
  M --> G
```

</details>

`AIStrategy._means_for` falls back on a lobber when no gun in stock gets there (`game/ai/ai_strategy.gd`):

```gdscript
const LOB_REACH_PX := 48.0          ## a Jeep must get this near a tile it shoots: its missile goes for the tile it last drove into (document 61)

var type := _type_in_stock(mc, ps, carrier, t)
if type < 0 and not carrier:
	type = _lobber_for(mc, ps, t)   # no gun gets there (RFMAP156: no Heli, the target over water): a swimming Jeep's missile
return type

func _lobber_for(mc: MatchController, ps: PlayerSlot, t: Vector2i, current := true) -> int:
	var v := ps.vehicle
	if current and v != null and is_instance_valid(v) and v.alive and v.has_module("lobbed_missile") and v.ammo[0] > 0 \
			and can_reach(mc, ps, v.vehicle_type, t, LOB_REACH_PX):
		return v.vehicle_type
	for type in ps.stock.size():
		if ps.stock[type] != 0 and _lobs(mc, type) and can_reach(mc, ps, type, t, LOB_REACH_PX):
			return type
	return -1
```

"A lobber" means any vehicle type with a `lobbed_missile` weapon slot, read from the pack, not "type 1". `wanted_vehicle` (the hangar choice) uses the same fallback, so the computer takes a Jeep out for this.

## Step 2: ram, then fire

The navigator stops short of a tile it can't enter, and the Jeep's missile only goes for the tile once the Jeep has run into it. So within missile range the brain stops using the navigator and drives straight at the tile (`game/ai/ai_brain.gd`):

```gdscript
AIStrategy.Do.SHOOT_TILE:
	var t := AITarget.of_tile(mc, order.tile)
	if v.has_module("lobbed_missile") and v.position.distance_to(t.position) < MatchController.MISSILE_RANGE:
		return _ram_and_lob(mc, v, t, prev)

func _ram_and_lob(mc: MatchController, v: Vehicle, t: AITarget, prev: int) -> int:
	nav.reset()
	var w := AIMotor.turn_toward(v, t.position)
	if absf(AIMotor.heading_error(v, t.position)) <= MISAIMED_DEG:
		w |= InputWord.UP
	if v.last_blocked_tile == t.tile:
		w |= AIMotor.fire(v, prev, "fire")
	return w | _swim_word(mc, v, prev)
```

On RFMAP156 the target sits in a walled yard: a row of 5-hp walls, with 1-hp objects either side of the target. The navigator's breach ([document 145](145-computer-players-3-navigation)) already drives a Jeep into a wall it has to shoot down, so the Jeep gets in the same way.

## Step 3: a lookalike shot to rubble

The other side's target is one of several lookalike candidates. Only the active one counts, and the computer can't tell which one it is ([document 147](147-computer-players-5-the-objective)). The pool marks a candidate broken only when the active one falls (`TargetPool.destroy_active`). A lookalike has its own states in `coastal_damage.json`:

| Coastal id | Hit points | Becomes |
|---|---|---|
| 22 (the target building) | 6 | 62 |
| 62 | 6 | 63 |
| 63 (rubble) | 0 | — |

If it is the active one, the first fall is the hit and the pool moves on. A lookalike takes 12 hits to reach rubble, and then it still counted as standing. The computer would have gone on shooting rubble that can't be destroyed. Now a candidate stands only while it has hit points, if it had any when first looked at:

```gdscript
func standing_candidate(mc: MatchController, pool: TargetPool, k: int) -> bool:
	if not pool.intact[k]:
		return false
	var t: Vector2i = pool.candidates[k]
	var hp := mc.tile_hp(t)
	if not _had_hp.has(t):
		_had_hp[t] = hp > 0
	return hp > 0 or not _had_hp[t]
```

The "had hit points" test keeps candidates on plain tiles standing, as some test levels have.

## Step 4: a Jeep's ammunition counts when it is the gun

A Jeep's job was the flag, so running out of missiles never sent it to rearm or home (`out_of_means`, `zone_wanted`). An empty Jeep kept ramming the target. Now the strategy remembers when it has put a flag carrier to work as the gun. That lasts through the rearm or swap that running out brings, or the orders would flip back and forth every tick:

```gdscript
func order(mc: MatchController, ps: PlayerSlot, v: Vehicle, brain: AIBrain) -> Order:
	var o := _order(mc, ps, v, brain)
	# a Jeep as the gun (#130): its missiles count, as a Tank's shells do, through the rearm or swap that running out brings
	_gun_duty = v.carries_flags() and (o.mode in ["attack", "clear"] or (_gun_duty and o.mode in ["rearm", "refuel", "swap"]))
	return o

static func out_of_means(v: Vehicle, gun_duty := false) -> bool:
	if v.fuel_max > 0.0 and v.fuel < v.fuel_max * LOW_FUEL_SHARE:
		return true
	return (gun_duty or not v.carries_flags()) and v.ammo_max[0] > 0 and v.ammo[0] <= 0
```

## Step 5: parking a Jeep

Docking needs the vehicle standing still within its dock tolerance of the pad centre (9 units for the Jeep, [document 77](77-worked-example-docking-and-undocking)). The parking routine only lifted the throttle when it was too fast. But a Jeep accelerates when it turns with no throttle key (`turn_accelerates`, FUN_0040db80, [document 62](62-worked-example-water-and-swim-mode)). Every steering correction kept it at speed, and in the trace it circled its pad for about 8500 ticks. Now it brakes (`game/ai/ai_motor.gd`):

```gdscript
static func park_word(v: Vehicle, spot: Vector2, tolerance: float) -> int:
	var d := v.position.distance_to(spot)
	if d <= tolerance * 0.6:
		return InputWord.DOWN if v.speed > PARK_STILL_SPEED else 0
	var w := turn_toward(v, spot)
	if absf(heading_error(v, spot)) <= PARK_AIM_DEG and absf(v.speed) < d * 2.0:
		w |= InputWord.UP
	elif v.speed > d * 2.0:
		w |= InputWord.DOWN   # too fast to stop on it: brake (a Jeep's turn alone speeds it up, document 62, so lifting off isn't enough)
	return w
```

## Step 6: the checks and the numbers

`tools/tests/ai_jeep_gun_check.gd` (openfire, real pack, RFMAP156, turrets and Drones off, plan forced to Attack):
- no gun in stock gets within a shot of the target (40, 108);
- a Jeep does, and it is what the computer takes from the hangar;
- running the match: the Jeep drives into the target tile, fires, and the target breaks within 30000 ticks.

The check applies the level scene's half of a destroyed tile (its next state), as the match harness does. Without it, a wall shot down comes back whole.

`tests/ai_strategy_check.gd` (engine): parking brakes when too fast, and on the spot while still moving.

The full sample (`RF_AI_EVERY=5 RF_AI_TICKS=20000 RF_AI_SKILL=normal,hard`, all vehicles, turrets on):

| | Before ([document 151](151-computer-players-9-the-heli-against-turrets)) | After |
|---|---|---|
| Wins | 4 | 5 |
| Targets broken | 10 | 17 |
| Flags out | 6 | 12 |
| Vehicles lost | 100 | 101 |
| Long sticks | 0 | 0 |

The rubble and parking fixes apply on every map, which is the likely source of most of the gain, but per-map numbers from before weren't kept, so that is not shown. The matches are random, so a single sample moves by a win or two either way. RFMAP156 itself still breaks nothing with the turrets on (step 7).

## Step 7: still open

- **RFMAP156 with turrets.** 22 turrets ring the target, and a Jeep has one hit point. Neither the Tank nor the MSV can get within a shot of any of them, so nothing clears the way first.
- **Missiles wasted on the way in.** The breach spends missiles on walls a Tank would take down in a few shells. On RFMAP156 there is no Tank route.
