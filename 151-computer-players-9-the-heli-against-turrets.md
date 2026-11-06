# 151. Computer players, part 9: the Heli against turrets

**Question:** why did the computer's Helis die to gun turrets almost every time, and how does a Heli fight a turret? Issue [#129](https://github.com/alexdia25/openfire/issues/129), found while working on [#128](https://github.com/alexdia25/openfire/issues/128) (more five-minute wins).

| Document | Covers |
|---|---|
| [114](114-worked-example-the-gun-turrets) | The gun turrets: range, turning, pitch, the missile (traced) |
| [148](148-computer-players-6-logistics-and-the-other-vehicles) | The Heli as a computer player: hovering short of a tile |
| [150](150-computer-players-8-the-tile-the-hull-keeps-catching) | The previous follow-up: the tile the hull keeps catching |
| **151 (this one)** | The Heli's runs over a tile a turret covers; the harness's loss log and one-vehicle bench |

**A port feature built on traced rules.** The turret's numbers come from [document 114](114-worked-example-the-gun-turrets) and `enemies/turret.json`; the Heli's gun from [document 63](63-worked-example-helicopter). How the computer flies against them is the port's own.

## The answer, up front

1. **Turrets killed most of the computer's lost vehicles, and most of those were Helis.** Over every fifth map, 72 of 119 lost vehicles were killed by turrets: 45 Helis, 21 Tanks. Jeeps lost fetching the flag were rare (2).
2. **The Heli had to fight from inside a turret's reach.** Its gun fires 39° down, so a shot lands about 61 px ahead of it at its flying height of 50. A turret fires on anything within 192 px. The Heli slowed to a hover about 75 px from its target and was shot down there.
3. **A turret is slow to turn, and fires only when it points straight at its target.** It turns about 1.1° a tick. Close in and flying flat out, a Heli crosses its front faster than that.
4. **So near a turret the Heli now makes runs.** It flies straight over the tile and on to 240 px past it, beyond the turret's reach. There it turns and comes back, firing whenever a copy of its shot would hit. When the target is under a turret's cover, it destroys that turret first.
5. **It trades better, but it is still fragile.** On the Heli-only bench, turrets destroyed rose from 22 to 48 for about the same Helis lost (53, 58). Over every fifth map, vehicles lost fell from 119 to 100 and wins went from 3 to 4.

## Step 1: what killed them

The match harness (`tools/tests/ai_match_harness.gd`) now logs each lost vehicle two ways:
- **cause:** what the brain was doing and what kind of thing fired the last shell to reach it;
- **range:** for a turret kill, the distance from the turret in 32 px steps, and the vehicle type (t0 Tank, t1 Jeep, t2 MSV, t3 Heli).

```
vehicles lost, by what the brain was doing / where the last shell to reach it came from: attack/turret 41, engage/vehicle 17,
engage/turret 14, @96/t3 13, @160/t3 12, @64/t3 11, shuffle/turret 8, @96/t0 8, @128/t3 7, ...
```

```gdscript
var why := "%s/%s" % [(mc.slots[k].controls as AIControls).brain.mode, _shooter_kind(vk.last_shot_by)]
r.losses[why] = int(r.losses.get(why, 0)) + 1
if vk.last_shot_by is Turret:   # how far from the gun that killed it, in 32 px steps, and in what (vehicle type)
	var at := "@%d/t%d" % [int(vk.position.distance_to((vk.last_shot_by as Turret).position) / 32.0) * 32, vk.vehicle_type]
	r.losses[at] = int(r.losses.get(at, 0)) + 1
```

Two things that look like fixes for #128 didn't help, and both were reverted:
- **Clear the gun covering a target first, with whatever vehicle is out.** The losses just moved from "attack" to "clear", and wins fell from 3 to 2.
- **Clear it only with a gun that outranges the turret, and swap anything else for one.** That means the Tank (216 px against 192). Nothing changed: on the maps that matter the Tanks are gone first, and then the Helis come out.

## Step 2: why a hovering Heli loses

`RF_AI_STOCK=0,1,0,3` gives each side only Helis and one Jeep: a bench for one vehicle. The Jeep keeps the match going, since a side with no Jeep can't win and the match ends ([document 135](135-worked-example-two-player-endings-the-skulls-icons-and-the-per-player-block)). On RFMAP191 the trace showed the whole story. The Heli flies in at height 50, slows to hover 75 px from the tile and loses 8 of its 15 hit points in two seconds without firing.

The turret's side of it, from [document 114](114-worked-example-the-gun-turrets) (`game/turret.gd`):

```gdscript
heading = turn_heading(heading, float(want), float(cfg.get("turn_steps_per_tick", 0.2)) * ticks)
...
if heading == float(want) and dist < float(cfg.get("range", 192.0)):
	var limit := float(cfg.get("pitch_limit_steps", 6.0))
	aim = clampf(rad_to_deg(atan2(muzzle_height() - float(target.get("z")), dist)) / STEP_DEG, -limit, limit)
	lined_up = true
```

It fires only when its heading equals the bearing to the target, and turns 0.2 steps (1.125°) a tick. The muzzle stands 24.5 high, so a Heli at 50 is only 25.5 above it. Its 6-step (34°) pitch limit protects the Heli only within about 38 px, closer than the Heli can hit from.

The Heli's side ([document 63](63-worked-example-helicopter), `heli_guns.gd`): the first gun fires `down_pitch_steps` 7 × 5.625° = 39.4° down. Its reach is the height over the tangent: 50 / tan 39.4° ≈ 61 px (`AIGunner.reach_px`).

Flying across the turret's front at its full 112.5 px a second (1.8 px a tick) and 75 px out, the bearing swings 1.4° a tick. That is faster than the turret turns. A hover gives the turret all the time it needs.

## Step 3: the run

![The Heli's run: flat out over the tile, on to 240 px past (beyond the turret's 192), about, and back; firing when the copy of its shot hits](images/151-run.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  A["order: shoot a tile<br/>a turret covers"] --> B["way = toward the tile<br/>(set once per tile)"]
  B --> C["steer for the tile + way × 240 px<br/>throttle on within 30° of it"]
  C --> D{"within 1.6 × reach<br/>of the tile?"}
  D -- yes --> E{"copy of the shot<br/>as it is now hits?"}
  E -- yes --> F["fire"]
  E -- no --> G["hold fire"]
  D -- no --> G
  F --> H{"more than 240 px past<br/>(beyond the turret)?"}
  G --> H
  H -- yes --> I["way = −way: about, and back"]
  H -- no --> C
  I --> C
```

</details>

`AIBrain._run` (`game/ai/ai_brain.gd`):

```gdscript
const RUN_PAST_PX := 240.0      ## a Heli shooting a tile a turret covers makes runs: on through, this far past the tile (beyond a turret's 192), then turns and comes back
const RUN_TURN_DEG := 30.0      ## on a run it keeps the throttle on while within this of its way
const RUN_FIRE_SHARE := 1.6     ## on a run it fires from this share of its reach (its speed carries a shot on: the copy says whether it hits)

func _run(mc: MatchController, v: Vehicle, t: AITarget, prev: int) -> int:
	if _run_tile != t.tile or _run_dir == Vector2.ZERO:
		_run_tile = t.tile
		_run_dir = (t.position - v.position).normalized() if v.position.distance_to(t.position) > 1.0 else Vector2.RIGHT
	var end := t.position + _run_dir * RUN_PAST_PX
	if (v.position - t.position).dot(_run_dir) > RUN_PAST_PX - AINavigator.ARRIVE_PX:
		_run_dir = -_run_dir   # past the end: about, and back through
		end = t.position + _run_dir * RUN_PAST_PX
	nav.reset()
	var w := AIMotor.turn_toward(v, end)
	if absf(AIMotor.heading_error(v, end)) <= RUN_TURN_DEG:
		w |= InputWord.UP
	if v.position.distance_to(t.position) <= AIGunner.reach_px(mc, v) * RUN_FIRE_SHARE:
		gunner.last_flight = AIGunner.fly(mc, v, v.shot_spec(false), t)
		if gunner.last_flight["what"] == "target":
			w |= AIMotor.fire(v, prev, "fire")
	return w
```

- **It turns beyond the turret's reach.** The first version turned at 160 px past, still inside the 192 px reach, and most Helis then died about 128 px out, slowing for the turn. At 240 px they turn out of reach.
- **The shot is the one it has now, not an aimed one.** The Heli's gun is fixed to its hull, and on a run the hull points along the way. A shot fired at speed carries the Heli's speed on (the spec's `bonus`), so it may land farther than the hover reach. Rather than guess, it flies a copy of the real shot (`AIGunner.fly`, [document 146](146-computer-players-4-combat)) and fires only on a hit.
- **The run doesn't use the navigator.** The path search keeps a flier out of turret reach ([document 145](145-computer-players-3-navigation)), and a run has to go straight through it.

The brain runs only when a turret covers the tile. With none near, the Heli still hovers short of it, as before:

```gdscript
AIStrategy.Do.SHOOT_TILE:
	var t := AITarget.of_tile(mc, order.tile)
	if v.lands_before_docking() and strategy.covering_gun(mc, ps, t.position).x >= 0:
		return _run(mc, v, t, prev)   # hovering in a turret's reach is a sitting target: fly through, firing, and come back
	_run_dir = Vector2.ZERO
```

## Step 4: the gun first

A run over a target under a turret's cover passes through the turret's reach twice each time round. So a Heli attacking such a target destroys the turret first (`AIStrategy._attack_order`). Its own tile is under its own cover, so the Heli makes runs at the turret too:

```gdscript
var at := (Vector2(t) + Vector2(0.5, 0.5)) * float(mc.pack.tile_size_px)
var cover := covering_gun(mc, ps, at) if v.lands_before_docking() else Vector2i(-1, -1)
if cover.x >= 0:
	var clear := Order.new("clear", Do.SHOOT_TILE, (Vector2(cover) + Vector2(0.5, 0.5)) * float(mc.pack.tile_size_px))
	clear.tile = cover
	return clear                              # a Heli runs over the target in that gun's reach, again and again: the gun first
```

Only the Heli does this. For the ground vehicles, the same rule made no difference (step 1).

## Step 5: the checks and the numbers

`tools/tests/ai_heli_run_check.gd` (openfire, real pack, RFMAP191):
- a turret's own tile is covered by it;
- facing the tile from 300 px: throttle on, the way runs through the tile;
- over the tile, and 150 px past (still in reach): it flies on;
- 240 px past: it turns back, and doesn't open the throttle until it faces its way;
- out of reach: no copy flown, no shot;
- in reach: it fires exactly when the copy hits.

The Heli-only bench (`RF_AI_LEVELS=RFMAP166,...,RFMAP201 RF_AI_STOCK=0,1,0,3 RF_AI_PLAN=attack RF_AI_TICKS=12000`):

| | Hovering | Runs |
|---|---|---|
| Turrets destroyed | 22 | 48 |
| Shots fired | 193 | 362 |
| Helis lost | 53 | 58 |
| Targets broken | 0 | 1 |

The full sample (`RF_AI_EVERY=5 RF_AI_TICKS=20000 RF_AI_SKILL=normal,hard`, all vehicles):

| | Before | After |
|---|---|---|
| Vehicles lost | 119 | 100 |
| Wins | 3 | 4 |
| Targets broken | 12 | 10 |
| Flags out | 7 | 6 |
| Long sticks | 0 | 0 |

The "turrets destroyed" count is the drop in turrets that can still shoot (`MatchController.turret_threats`), from the start of the match to its end. It counts every turret that falls, whoever destroyed it.

## Still open

- Helis still die to turrets that overlap: a run past one goes through another's reach. Choosing the way in that crosses the fewest turrets is the next step.
- "engage/turret": a Heli fighting the other player's vehicle inside a turret's reach. The fight doesn't look at turrets at all yet.
