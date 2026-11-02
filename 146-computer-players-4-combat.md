# 146. Computer players, part 4: combat

**Question:** phase 3 of [document 142](142-design-a-computer-opponent-for-vs-ai): how does a computer player fight? It must hit what it shoots at, including something on the move. It must not waste shells on walls, its own side or empty ground, and it should fire over things when the target is up high. It must keep out of the turrets' way, and deal with the Drone. And it must fight fair: no camping the other player's spawn point after a kill.

| Document | Covers |
|---|---|
| [142](142-design-a-computer-opponent-for-vs-ai) | The plan: the layers, skill levels, the order of work |
| [143](143-computer-players-1-what-a-computer-player-is-and-how-it-plugs-in) | What a computer player is, and how it plugs in where a person would be |
| [144](144-computer-players-2-the-brain) | The brain: what it decides each tick |
| [145](145-computer-players-3-navigation) | Navigation: the map of where a vehicle can drive, the path, following it, breaching, getting unstuck, the harness |
| **146 (this one)** | Combat: targets, leading, the turret, flying a copy of the shot before firing, raised fire, turrets, the Drone, no spawn camping |
| [147](147-computer-players-5-the-objective) | The objective: the three plans, the orders, the vehicle choice, docking for another vehicle |

**A port feature.** The original has no computer-driven vehicle ([document 113](113-worked-example-the-originals-computer-opponents)). Nothing here is traced, but every question the computer player asks is answered by the game's own traced rules:
- the weapons, where their shot leaves the gun, and the turret ([documents 45](45-worked-example-traced-vehicle-movement), [52](52-worked-example-shell-flight-and-muzzle), [58](58-worked-example-msv-rockets) and [64](64-worked-example-turret-and-raised-fire));
- the shells' flight ([documents 52](52-worked-example-shell-flight-and-muzzle) and [63](63-worked-example-helicopter));
- what a shell hits ([document 53](53-worked-example-collision-shapes));
- the turrets ([documents 113](113-worked-example-the-originals-computer-opponents), [114](114-worked-example-the-gun-turrets) and [126](126-worked-example-building-the-gun-turrets));
- the Drone and its camp timer ([document 130](130-worked-example-building-the-drone)).

## The answer, up front

1. **A target.** First a Drone hunting it. Then the nearest enemy vehicle in sight, unless that vehicle has just come out of the hangar (no spawn camping). Then a turret that is shooting at it.
2. **Lead.** It watches each enemy vehicle move, tick by tick, and aims where the target will be when the shell arrives, not where it is now.
3. **Aim.** The Tank turns its turret with the shoulder buttons and keeps its hull for driving. A gun fixed to the hull (the MSV) turns the whole vehicle.
4. **Fly a copy of the shot before firing.** It asks the weapon what shot it would fire right now, and flies a copy of it tick by tick with the game's own flight and hit code. It presses fire only when the copy hits the target first. Not a wall it isn't shooting at, not its own side's building or vehicle, not empty ground. That one rule is the line-of-fire check, friendly-fire avoidance and range in one.
5. **Raised fire** when only a raised shot hits: a target high up, such as a Drone.
6. **Turrets.** Tiles in reach of an enemy turret cost extra to drive through, so a path goes round where a modest detour allows. A turret that wakes up and shoots at it gets shot back.
7. **The Drone.** The game sends a Drone after any vehicle that stands on one tile too long without firing, person or computer. The computer player moves before that happens, and shoots down a Drone that comes anyway.
8. **No spawn camping** (a rule of yours, not the original's): a vehicle just out of the hangar and still by its pad is left alone. While the enemy is down, the computer player goes home instead of waiting at their pad.
9. **The harness** now counts shots, hits, kills, Drones, and time spent camping a pad. On all 104 two-sided maps the two computer players hit with 73% of their shots, kill each other 336 times, shoot down 53 of the 59 Drones sent against them, and never camp a spawn point.

## Words used here

| Word | Means | In the code |
|---|---|---|
| **target** | what it is shooting at: a vehicle, a Drone, or a tile (a turret, a wall to breach) | `AITarget` |
| **gunner** | the part of the brain that aims and decides when to fire | `AIGunner` |
| **shot spec** | the shot a weapon would fire now: where it leaves the gun, its height, heading, pitch and projectile type | `Vehicle.shot_spec`, `cannon.gd`, `rocket_salvo.gd` |
| **copy** | a projectile that is never added to the scene, flown tick by tick to see what the real one would hit | `AIGunner.fly` |
| **lead point** | where the target will be when the shell gets there | `AIGunner.lead_point` |
| **line of fire** | whether a shot would hit the target if the gun were pointed at the lead point | `AIGunner.line_to` |
| **reach** | how far a level shot flies before its life runs out (the Tank's: 3 px a tick for 80 ticks, 240 px) | `AIGunner.reach_px` |
| **protected** | a vehicle that is dead, in the hangar or docked, or just out and still by its pad: no target, and nobody waits for it | `AIBrain.protected` |
| **camp timer** | the game's count of how long a vehicle has stood on one tile without firing; at 360 ticks a Drone is sent | `MatchController.camp_ticks` |

![Picking a target each tick: a Drone hunting it, else the nearest enemy vehicle in sight that is not protected (unless it just hit), else a turret shooting at it, else none](images/146-target-choice.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  T["each tick"] --> D{"a Drone<br/>hunting it?"}
  D -- yes --> TG["that is the target"]
  D -- no --> V{"an enemy vehicle in sight,<br/>not protected<br/>(or it just hit us)?"}
  V -- yes --> TG
  V -- no --> TU{"an awake turret<br/>shooting at it?"}
  TU -- yes --> TG
  TU -- no --> NONE["no target"]
```

</details>

![What the brain does with the target: engage when in reach with a line of fire; approach a vehicle it can't hit yet; with no target, withdraw home while the nearest enemy is protected, else hunt its vehicle; breach on the way](images/146-brain-modes.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  TG["a target"] --> R{"in reach, with<br/>a line of fire?"}
  R -- yes --> EN["engage: the gunner<br/>aims and fires"]
  R -- "no, a vehicle" --> AP["approach (navigator),<br/>turret tracking"]
  R -- "no, something else" --> NONE["no target"]
  NONE --> P{"nearest enemy<br/>protected?"}
  P -- yes --> WD["withdraw home"]
  P -- no --> AD["hunt: drive to<br/>their vehicle"]
  AP --> BR["breach on the way:<br/>the gunner shoots the wall"]
  AD --> BR
```

</details>

## Step 1: asking the weapon what it would fire, without firing

When a vehicle fires, its weapon module fills in the shot: where the shell leaves the gun, how high, at what heading and pitch, and which projectile type. For the Tank's gun that is `cannon.gd`'s `fill_shot` (FUN_0040d240, [documents 45](45-worked-example-traced-vehicle-movement) and [52](52-worked-example-shell-flight-and-muzzle)). But `fill_shot` also starts the gun's cooldown, and the MSV's launcher moves on to its next tube and may start reloading. Asking must not do any of that, so the question is now split out from the firing, as navigation split the collision rule from its effects ([document 145](145-computer-players-3-navigation), step 1):

```gdscript
# game/vehicle_modules/cannon.gd
func fill_shot(v: Vehicle, spec: Dictionary) -> void:
	v._fire_cooldown_remaining = f("cooldown_ticks") / TICK_HZ
	spec.merge(shot_spec(v, v.gun_elev_deg > 0.0), true)


## The shot this gun would fire now, level or `raised` (its heading, type, muzzle position and height, pitch and flash), with no effect.
func shot_spec(v: Vehicle, raised: bool) -> Dictionary:
	var spec := {}
	var h := v.heading_deg + v.turret_deg
	...
	if raised:
		var pitch := v.raised_pitch_deg()
		...
		spec["pitch_deg"] = -pitch
	spec["heading"] = h
	spec["type"] = int(params["projectile"])
	spec["position"] = v.position + shot_fwd * reach
	spec["z"] = height + v.z
```

*Translation:* firing is "start the cooldown, then fill in the shot". The filling-in is now its own function, which anything can call. The MSV's `rocket_salvo.gd` is split the same way, and `Vehicle.shot_spec(raised)` asks whichever weapon the vehicle has. The Jeep's missile has no straight shot to ask about: the game picks its landing point itself (`MatchController._pick_missile_target`, [document 61](61-worked-example-jeep-missile)).

The same split was made in three more places. A projectile's flight step, `Projectile.advance`, is now separate from removing it when its life runs out. And the match's tests for what a shell hits, `shell_tile_hit`, `shell_vehicle_hit` and `shell_drone_hit`, are now separate from their effects (damage, the impact flash). The real shells and the copies use the same code.

## Step 2: flying a copy of the shot

This is the heart of the gunner. Before it presses fire, it flies a copy of the shot it would fire right now:

![A copy of the shot, flown tick by tick: each tick it moves with the game's own flight step, then is tested against the tiles, the target (moved on by its velocity), other vehicles and Drones, and the ground; the first thing it meets decides whether to fire](images/146-fly-copy.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  S["the weapon's shot spec<br/>(position, height, heading, pitch, type)"] --> P["a copy: a Projectile<br/>never added to the scene"]
  P --> A["advance one tick<br/>(Projectile.advance)"]
  A --> L{"life over?"}
  L -- yes --> N["none: out of reach"]
  L -- no --> TI{"a tile's shape<br/>on this stretch?"}
  TI -- "the target tile" --> HIT["target: fire"]
  TI -- "another tile" --> W["a wall: hold fire"]
  TI -- no --> TV{"the target, moved on<br/>by its velocity?"}
  TV -- yes --> HIT
  TV -- no --> OV{"another vehicle<br/>or Drone?"}
  OV -- yes --> W2["something else: hold fire"]
  OV -- no --> G{"a pitched shot<br/>below the ground?"}
  G -- yes --> GR["the ground: hold fire"]
  G -- no --> A
```

</details>

```gdscript
# game/ai/ai_gunner.gd
static func fly(mc: MatchController, v: Vehicle, spec: Dictionary, target: AITarget) -> Dictionary:
	var p := Projectile.new()   # never added to the tree
	p.configure(mc.pack, int(spec["type"]))
	p.z = float(spec["z"])
	if spec.has("pitch_deg"):
		p.start_pitched(float(spec["pitch_deg"]), float(spec.get("bonus", 0.0)))
	p.heading_deg = float(spec["heading"])
	p.position = spec["position"]
	...
	while p.advance(TICK_SEC):
		ticks += 1
		var th := mc.shell_tile_hit(p.z, from, to, v)
		if not th.is_empty():
			var is_target: bool = target != null and target.kind == AITarget.Kind.TILE and th["tile"] == target.tile
			out = {"what": "target" if is_target else "tile", "tile": th["tile"]}
			break
		# the target vehicle, moved on by its velocity times the ticks flown
		...
		var hv := mc.shell_vehicle_hit(p.z, from, to, v)
		if hv != null and hv != tv:
			out = {"what": "vehicle", "vehicle": hv}
			break
		...
		if p.vertical and p.z < 0.0:
			out = {"what": "ground"}
			break
		from = to
```

*Translation:* make a shell exactly as the match would, but keep it out of the scene. Move it one tick at a time with the real flight step. After each tick ask the match's real tests whether it hit a tile, a vehicle or a Drone, in the order the match asks them. The target is moved on by its velocity, so a moving target is tested where it will be. Stop at the first hit, or when the shell's life runs out. The answer is "target" only if the first thing hit is the target.

Why fly a copy, rather than check a straight line? A copy answers everything at once, exactly as the game will:
- **range:** a shell that runs out of life before the target answers "none";
- **walls, buildings and gates:** a tile hit first answers "tile";
- **its own side:** the shells hit any vehicle and any tile, own side or not; so a friendly vehicle in the way answers "vehicle", and an own-side building "tile";
- **height:** a level shell passes under a Drone; the copy flies at the shell's real height;
- **raised fire:** the raised shell's climb, which levels off, is flown as the game flies it, so there is no separate model to keep in step.

A Tank's copy flies at most 80 ticks; checking it costs a few dozen tile tests, cheap enough to do every tick that the gun is nearly on target (within `CHECK_AIM_DEG`, 12 degrees).

## Step 3: leading a moving target

![Aimed at the target, the shell passes behind it; aimed at the lead point, the shell and the target arrive together](images/146-lead.svg)

The gunner notes every other vehicle's position each tick (`observe`) and keeps a smoothed velocity: half of each tick's move is blended into the last estimate, and a jump of more than 64 px (a respawn) resets it. A Drone's velocity is read directly from the Drone.

```gdscript
static func intercept_ticks(rel: Vector2, vel: Vector2, speed: float) -> float:
	var a := vel.dot(vel) - speed * speed
	var b := 2.0 * rel.dot(vel)
	var c := rel.dot(rel)
	...
	var disc := b * b - 4.0 * a * c
	if disc < 0.0:
		return -1.0
	...   # the smallest positive root
```

*Translation:* the target is `rel` away and moving at `vel` each tick; a shell goes `speed` each tick. Find the time `t` when the shell has gone as far as the target is then: the length of `rel + vel t` equals `speed t`. That is a quadratic in `t`; the smallest positive root is when they meet, and none means the target outruns the shell. The lead point is `rel + vel t` from the muzzle. For a target high up, the lead uses the raised shot's slower ground speed.

The lead point is where the gun points. Whether to fire is still the copy's answer, flown with the target moving.

## Step 4: aiming: the turret, or the hull

The Tank's turret turns apart from the hull while a shoulder button is held: the left one turns it anticlockwise, the right one clockwise, about 1.7 degrees a tick (`gun_mount.gd`, FUN_0040d460, [document 64](64-worked-example-turret-and-raised-fire)). The gunner presses whichever shoulder brings the gun's heading (hull plus turret) to the lead point, and stops within a degree:

```gdscript
	if v.has_turret():
		err = wrapf(rad_to_deg((lead - v.position).angle()) - (v.heading_deg + v.turret_deg), -180.0, 180.0)
		w |= _turret_bits(err)      # InputWord.R when err > 1, InputWord.L when err < -1
	else:
		err = AIMotor.heading_error(v, lead)
		if steer_hull:
			w |= AIMotor.turn_toward(v, lead)
```

*Translation:* with a turret, the gun aims itself and the hull stays free: the brain can keep driving (closing in on a vehicle, following a path) while the turret tracks the target. Without one, the hull is the gun, so the gunner turns the vehicle, but only when the brain says the hull is its to steer (`steer_hull`): while the navigator drives, its turns win. With nothing to aim at, the turret turns back to straight ahead (`rest_word`).

Fire itself goes through `AIMotor.fire(v, prev, action)`, which presses the button the vehicle's definition maps to the action ("fire" or "raised"). As in [document 144](144-computer-players-2-the-brain), it never presses while the vehicle could dock (a fresh press on its own pad docks it), and a press-only weapon gets a release between presses.

## Step 5: raised fire

The Tank's and the MSV's second fire button raises the gun 25 degrees and fires at a 40-degree pitch. The shell climbs and levels off at the game's ceiling of 55 units (`Projectile.advance`; [document 64](64-worked-example-turret-and-raised-fire)). A level shell flies at about 7 units up, so it passes under anything high: a Drone flies at about 50.

The gunner flies a level copy first. If that doesn't hit and the vehicle can fire raised, it flies a raised copy, and presses the raised button (B) if that one hits. The gun takes about 15 ticks to rise; the game holds the request until it is there ([document 64](64-worked-example-turret-and-raised-fire)), and stays raised until a level shot is asked for.

## Step 6: what the brain does with it

- **Engage** when the target is within 90% of the reach and there is a line of fire (`line_to`: the copy flown as if the gun were already on the lead point; checked every 8 ticks). A Tank's hull closes on a vehicle to 180 px along its path while the turret fires. A gun fixed to the hull turns the vehicle, closing in only when far or badly misaimed. A turret or a Drone is fought from where the vehicle is: it never drives closer to a turret.
- **Approach** a vehicle in sight but out of reach or behind something: the navigator drives round to it, the turret already tracking it.
- **Hunt** with nothing to fight: drive to the enemy vehicle, wherever it is. This replaces phase 2's "drive to the enemy base", which on RFMAP116 left the two players parked at each other's empty bases, having passed out of sight on different routes; one sat in the turrets' fire until the run ended. It is still an interim goal: phase 4 brings the targets and the flag, and phase 6 limits what the computer player may know.
- **Withdraw** home while the nearest enemy vehicle is protected (step 9).
- **Breach**: the navigator closes to 80 px of a wall or gate it must shoot through, and the gunner fires (the copy must hit that tile). Within that range a Tank leaves its hull as it is and turns its turret; a vehicle without a turret turns to face the tile. In phase 2 the navigator fired itself, facing the tile with the whole vehicle.

**The turret in practice.** On the sample of every tenth two-sided map, 72% of the shots (1,187 of 1,654) left with the turret turned more than 10 degrees off the hull. The Tank turns its whole body only to drive.

## Step 7: turrets

A gun turret wakes when a vehicle of the other side comes near and fires missiles from 192 px ([document 114](114-worked-example-the-gun-turrets)). The Tank's shell reaches 240 px, so a Tank can outrange a turret.

![A path round a turret's reach: each tile within its reach (plus a tile) costs 3 extra, so the path goes round when that is a few tiles longer, and smoothing never cuts back in](images/146-turret-reach.svg)

- **Keeping out of reach.** `MatchController.turret_threats(side)` lists the other sides' turret tiles still standing. At each path search the grid adds `TURRET_COST` (3) to every tile within a turret's reach plus a tile. Crossing a whole reach costs about 40, so the search goes round where that is a modest detour, and straight through where the goal is inside (a base is often ringed with turrets). Smoothing the path (`simplify`) may not cut a corner back into a reach the path stays out of. A turret that falls stops counting at the next search.
- **Shooting back.** A turret that is awake and aiming at the vehicle becomes its target when there is no Drone or vehicle to fight. It is engaged from where the vehicle stands, never by closing in.

## Step 8: the Drone

The game sends a Drone after a vehicle that has stood on one tile for 360 ticks (about 6 s) without firing, unless enough of the other side's turrets are in view (`_camp_tick_slot`, [document 130](130-worked-example-building-the-drone)). The camp timer is per player slot, so it already ran for computer players: the Drone treats them exactly like people. Three things make that work:

![The Drone and a computer player: past 60% of the camp limit it moves to a neighbouring tile, which restarts the timer; a Drone hunting it becomes its first target, shot down with raised fire](images/146-drone.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  ST["standing on one tile,<br/>not firing"] --> C{"camp timer past 60%<br/>of 360 ticks?"}
  C -- no --> ST
  C -- yes --> SH["shuffle: drive to the neighbouring<br/>tile needing the least turn"]
  SH --> RS["the game restarts the timer<br/>(a new tile)"]
  RS --> ST
  DR["a Drone sent anyway<br/>(it fought on one tile)"] --> TG["first target"]
  TG --> RF["a level shell passes under it:<br/>raised fire"]
  RF --> DOWN["shot down"]
```

</details>

1. **It doesn't camp.** `MatchController.camp_ticks(ps)` reads the game's own timer. Past 60% of the limit (`CAMP_SHARE`), while it is standing still on purpose, the brain overrides the hull with a short drive to the neighbouring tile it can reach with the least turning. A vehicle that is trying to drive but stuck is left to the navigator's unstick moves. The game restarts the timer on a new tile, as it would for a person. Firing restarts it too, so a vehicle fighting from one spot is fine.
2. **It shoots down a Drone that comes anyway.** A Drone hunting it is its first target. The Drone flies about 50 units up, so the level copy passes under it and the raised copy hits.
3. **Where a Drone may appear (PORT CHOICE).** In a two-player game the original refuses a Drone spawn point inside the *other* player's area, so a Drone never pops up in their view (FUN_0040aa90, [document 140](140-worked-example-the-two-player-rules)). A computer player has no view, so its area refuses nothing. A Drone sent after the person can still appear near the computer player.

## Step 9: no spawn camping

A rule of yours, not the original's: *the AI should never camp the spawn point after a kill.*

![A vehicle just out of the hangar and still by its pad is protected; while the nearest enemy is protected, the computer player withdraws home instead of waiting by the ring](images/146-no-spawn-camping.svg)

- **Protected.** A side's vehicle is protected while it is dead, in the hangar or docked, and for 5 s (`GRACE_TICKS`) after it comes out while it is still by its pad. "By its pad" is within 256 px (`PAD_KEEP_OUT_PX`, more than a shell's 240 px reach), but no more than half the way to the nearest other pad (`keep_out_px`). On some maps the bases are only a few tiles apart (RFMAP136's pads are 64 px apart), and there a player's own home must not count as the other's spawn point.
- **Not a target.** A protected vehicle is never picked as a target, unless it has hit the computer player with a shell in the last 3 s (`REVENGE_TICKS`; a turret's shell doesn't count, [document 148](148-computer-players-6-logistics-and-the-other-vehicles)): a person can't sit on their pad and shoot with impunity.
- **Not waited for.** While the nearest enemy is protected, the brain withdraws home (64 px off its own pad, on the side away from the enemy) instead of hunting. Once the enemy is out, it hunts again.
- **No duels at their spawn.** By a protected vehicle's pad it doesn't fight that side's turrets either; it leaves (which also takes it out of their fire). A Drone hunting it is still shot at anywhere.

The harness shaped the rule:
- **The first version** said "advance only while the enemy has a vehicle out in the field", meaning away from its pad. The first harness run found the flaw at once: two computer players both waited at home, each for the other to come out, and never met. Protection now only covers a vehicle that has *just* come up.
- **The first measure** counted any time spent in the ring round a protected pad. But a fight near a base ends with the winner inside that ring, and a Tank needs about 4 s to drive 256 px, plus turning round. Measuring "getting no farther away" each second was not right either: the way home out of a walled base can bend round, so the distance grows slowly while the vehicle is plainly leaving. The harness now counts time by a protected pad while the computer player is *not leaving*: doing anything but withdrawing, or withdrawing without moving (stuck). It fails a map above 4 s.
- **The full run** then found the three things above: maps whose pads are closer than the ring, a turret duel at a protected pad, and the interim "advance" leaving the players parked at each other's bases.

## Step 10: the harness

`tools/tests/ai_match_harness.gd` (openfire, [document 145](145-computer-players-3-navigation), step 8) now also counts, per map:
- **shots, hits and kills:** shots fired, times a vehicle lost hit points, vehicles destroyed;
- **Drones:** sent, and shot down;
- **camped:** the longest time either player spent by the other's pad while that side's vehicle was protected, without leaving (not withdrawing, or withdrawing without moving). More than 4 s fails the map. The note says what it was doing then.

```
RF_AI_LEVELS=all RF_AI_CHECK=1 godot --headless --audio-driver Dummy --path . --script res://tools/tests/ai_match_harness.gd
```

Each problem below was found by a harness run, in this order:

| Run | What it showed | Cause | Fix |
|---|---|---|---|
| sample 1 | both players at home, never moving | "advance only while the enemy is out in the field": each waited for the other | protection covers only a vehicle *just* out (step 9) |
| sample 2 | four maps "camping" | the measure counted the winner of a fight near a base, already leaving | count only time by the pad not leaving |
| all maps 1 | three land maps where they never met | the interim goal stopped at the ring round the enemy pad, so they waited out of sight | hunt the vehicle instead (step 6) |
| all maps 1 | six maps "camping" by a pad 64 to 250 px from their own | pads closer than the ring | the ring is at most half the way between pads |
| all maps 1 | a turret duel at a protected pad | turrets were fair game anywhere | no turret duels by a protected pad |
| all maps 2 | one map: 9 s by the pad, wedged against a wreck | the anti-camp shuffle overrode the navigator's unstick moves | the shuffle only moves a vehicle standing still on purpose |
| all maps 2 | 27.9 ms a tick on RFMAP199 | hunting a moving vehicle planned a whole new path each time it changed tile | plan again only once it has moved 3 tiles, or a quarter of the way |
| all maps 3 | one map: 7 s wedged on its own tile, turning but going nowhere | the stuck watch took turning as progress | pressing the throttle most of the watch without moving 6 px is stuck |

**All 104 two-sided maps** (all maps 3, 6,000 ticks each, before the last fix in the table; that fix was then checked on its map and the sample of every tenth map):

| | |
|---|---|
| maps where a land route joins the bases | 72; the players met on 70 (RFMAP173 and RFMAP174's routes are longer than 96 s of driving) |
| maps where only water joins them | 32; on 18 the bases are within sight across the water, so they fight across it |
| shots fired | 12,949 |
| hits on vehicles | 9,434 (73%) |
| vehicles destroyed | 336, on 84 maps (every land map where they met) |
| Drones sent / shot down | 59 / 53, on 13 maps (a Drone comes after a vehicle that stays on one tile without firing for 6 s, for example one waiting for a line of fire) |
| no vehicle stuck for 10 s or more | 104 maps |
| time per tick, both brains and the whole match | 2.5 ms on average, 8.4 ms at most (RFMAP204) |

Most shots that miss are fired at a target that turns or stops after the shot leaves: the lead assumes it keeps its velocity. That is fine for now; skill levels (phase 6) will add deliberate aim error.

## What it can't do yet

| It can't | Fixed in (document 142) |
|---|---|
| go for the targets and the flag instead of the base | 4. the objective |
| fight with the Jeep beyond its missile's short reach (61 px), or fly the Heli | 5. other vehicles |
| lay mines, swim, refuel or rearm (a Tank out of shells keeps aiming) | 5. logistics |
| dodge incoming fire | 6. skill profiles |
| miss: its aim is as good as the copy (skill levels will add aim error and a reaction delay) | 6. skill profiles |
| see only what a player would (it knows every enemy vehicle within 500 px, walls or not) | 6. skill profiles |

## Tests

- **Engine, `tests/ai_combat_check.gd`** (new, on the synthetic pack armed with a turret and the Tank's shell by `tests/fixtures/armed.gd`):
  - the intercept: a still target, one too fast to catch, a crossing one;
  - the reach (240 px); a level shot leaves 12 px ahead and 7 up; a raised one pitched up; asking fires nothing;
  - the copy: hits the target in a clear line, the wall in between, nothing out of reach, a third vehicle in the way; it holds fire for the last two;
  - leading: aimed at a crossing target the copy passes behind; aimed at the lead point it hits;
  - the turret: right and left shoulders, back to straight ahead; the turret really swings round in a running match;
  - raised fire: at 30 units up there is a distance where only a raised shot hits, and there it presses B;
  - a whole engagement against a target crossing back and forth at 1 px a tick: most shots hit;
  - walled in: it shoots its way through;
  - a turret threatens only the other side; its reach costs extra; a path past keeps out of it;
  - no spawn camping: a vehicle just out on its pad is no target, unless it just hit; after a kill it never comes within the ring round their pad (half the way between the fixture's pads) and never shoots the new vehicle;
  - the Drone: waiting at home it moves before the camp limit, so no Drone is sent; a Drone sent anyway is shot down; a spawn point by the computer player isn't refused, one by the person is.
- **Engine, `tests/ai_navigation_check.gd` and `ai_player_check.gd`:** updated: the navigator faces a breach and the gunner fires; the brain's word now carries the turret's shoulders. **`drone_check.gd`:** its Drone table moved to `tests/fixtures/drone_table.gd`, shared.
- **All 49 engine checks pass.**
- **Openfire:** the harness above.

## Where the code is

| File | What |
|---|---|
| `game/ai/ai_gunner.gd` | `AIGunner`: watching velocities, the intercept, the lead point, the turret, flying a copy, the line of fire |
| `game/ai/ai_target.gd` | `AITarget`: a vehicle, a Drone or a tile |
| `game/ai/ai_brain.gd` | `AIBrain`: picking a target, engage / approach / hunt / withdraw / breach, protection, the shuffle |
| `game/ai/ai_navigator.gd` | faces a breach (no longer fires) |
| `game/ai/ai_motor.gd` | `AIMotor.fire(v, prev, action)`, `button` |
| `game/ai/nav_grid.gd` | `turret_danger`, `_keeps_out` |
| `game/vehicle.gd`, `game/vehicle_modules/*.gd` | `shot_spec`, `has_turret`, `can_raise` |
| `game/projectile.gd` | `advance` |
| `game/match_controller.gd` | `shell_tile_hit`, `shell_vehicle_hit`, `shell_drone_hit`, `turret_threats`, `camp_ticks`; the Drone spawn refusal for computer players |
| `tools/tests/ai_match_harness.gd` (openfire) | the harness, now with the fighting columns |

**Next:** phase 4, the objective: [document 147](147-computer-players-5-the-objective).
