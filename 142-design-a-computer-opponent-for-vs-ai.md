# 142. Design: a computer opponent for "vs AI"

**Question:** issue [#77](https://github.com/alexdia25/openfire/issues/77): the Multiplayer stage select offers *vs AI* (`GameSettings.versus_human = false`, [document 139](139-worked-example-split-screen)). How would we build a somewhat realistic computer opponent for it, with skill levels to follow later?

**This is a design document, not a trace.** [Document 113](113-worked-example-the-originals-computer-opponents) established that the original has no computer-driven vehicle, so nothing here comes from `RFIRE.BIN`. Everything below is a **port feature** (label `future`). What *is* traced are the rules the opponent has to play by: stock and respawn ([135](135-worked-example-two-player-endings-the-skulls-icons-and-the-per-player-block), [140](140-worked-example-the-two-player-rules)), the flag ([57](57-worked-example-flag-and-match-end)), terrain ([94](94-worked-example-terrain-passability-and-the-jeeps-road-following), 62) and the vehicles' numbers.

It builds on the two-player roadmap of [#72](https://github.com/alexdia25/openfire/issues/72): steps 1-4 (per-player state, input per player, split-screen views, the two-player rules; documents 138-140) already give a second player everything the opponent needs. The opponent becomes **a second player whose controller is a program**.

## The answer, up front

1. **The opponent is a player slot, not a vehicle.** In *vs AI* the match gets a second `PlayerSlot` whose `controls` produce the input word from a program instead of keys. That slot then gets the hangar, the vehicle choice, stock, respawns, refuelling, rearming, `death_outcome` and the flag win for free, exactly as player 2 does in *vs Human*.
2. **Four layers, each testable on its own:** perception, strategy, navigation and motor (below).
3. **Skill levels are data, not separate code.** One brain reads a profile (reaction delay, aim error, sight radius, ...) from a pack table. No skill level cheats on ammo or vision.
4. **A headless AI-vs-AI harness** over all 104 two-sided levels is the main test and the tuning tool.

## What exists today

`game/enemy_vehicle.gd` (engine) already drives through the same interface a human does (#113, [document 138](138-worked-example-input-per-player)). The behaviour is a placeholder:

```gdscript
func ai_word(prev: int) -> int:
	if not alive or target == null or not is_instance_valid(target) or not target.alive:
		return 0
	var to_target := target.position - position
	var dist := to_target.length()
	if dist > DETECT_RANGE_PX:
		return 0
	var delta_heading := wrapf(rad_to_deg(to_target.angle()) - heading_deg, -180.0, 180.0)
	var w := 0
	if delta_heading > TURN_DEAD_ZONE_DEG:
		w |= InputWord.RIGHT
	elif delta_heading < -TURN_DEAD_ZONE_DEG:
		w |= InputWord.LEFT
	# close in while still far away or badly misaimed; hold back once close and lined up, so it doesn't ram the player
	if dist > FIRE_RANGE_PX * 0.6 or absf(delta_heading) > 45.0:
		w |= InputWord.UP
	if dist <= FIRE_RANGE_PX and absf(delta_heading) <= AIM_TOLERANCE_DEG:
		...
			w |= InputWord.A
	return w
```

*Translation:* sit still until the player is within 500 px, then turn toward them, drive closer and fire when roughly lined up.

`MatchController._spawn_vehicle_and_enemies` creates it as a bare vehicle at every spawn point no human owns:

```gdscript
	for other_sp in level.spawn_points:
		if human_sides.has(int(other_sp.get("team", 0))):
			continue
		var enemy := EnemyVehicle.new()
		...
		enemy.target = vehicle
		enemy_vehicles.append(enemy)
```

Because it sits outside `slots`, none of #72's machinery reaches it. Concretely:

| What a human player has | `EnemyVehicle` today |
|---|---|
| a hangar, a vehicle choice and a stock of T/J/A/H | one vehicle of the default type, never replaced |
| ammo that runs out; rearm and refuel zones | `infinite_ammo = true`; fuel ignored |
| the objective: destroy the other side's targets, then bring the flag home with a Jeep (document 57) | ignores targets and the flag |
| two opponents in 3-4 player games (#40) | `target` is always player 0's vehicle |
| walls, water, mines and gates to drive around | no pathfinding: it drives straight at the target and gets stuck |

## The design

### 1. A slot with a program for a controller

Today the opponent sits beside the slots; in the plan it is one of them:

```mermaid
flowchart TB
  subgraph today["Today: vs AI"]
    direction TB
    MC1[MatchController] --> S0a["slots[0]: PlayerSlot<br/>keyboard PlayerControls"]
    S0a --> V0a[Vehicle] & PV0a[PlayerView]
    MC1 --> EV["enemy_vehicles[]: EnemyVehicle<br/>(no slot: no hangar, stock,<br/>respawn, flag rules)"]
    EV --> EC["EnemyControls.read_word()<br/>= ai_word()"]
  end
  subgraph plan["Planned: vs AI"]
    direction TB
    MC2[MatchController] --> S0b["slots[0]: PlayerSlot<br/>keyboard PlayerControls"]
    S0b --> V0b[Vehicle] & PV0b[PlayerView]
    MC2 --> S1b["slots[1]: PlayerSlot<br/>AIControls"]
    S1b --> V1b["Vehicle<br/>(ordinary)"]
    S1b -.-x NV["no PlayerView"]
  end
```

*vs Human* is the same picture with a keyboard `PlayerControls` and a `PlayerView` on `slots[1]`: the only difference between the two modes is where slot 1's word comes from and whether it has a view.

- `GameFlow.players_for` keeps counting **views** (1 in *vs AI*). The match gets a second, separate count of **slots**: one per side, each with either human controls or `AIControls`.
- An AI slot has no `PlayerView` and no `column`. Every rule that reads `ps.vehicle`, `ps.stock`, `ps.selecting` and so on works unchanged.
- `AIControls extends PlayerControls` and overrides `read_word()`, as `EnemyVehicle.EnemyControls` does now. The vehicle choice already reads the word (#113), so the AI picks its vehicle by "pressing" left/right and A on the hangar.
- `EnemyVehicle` and `infinite_ammo` go away. The opponent's vehicles are ordinary `Vehicle`s.
- **Which side the AI plays.** #72 step 5 (in progress, branch `frontend-72`) adds `MatchController.first_side`: player 1 plays the side chosen on the Multiplayer list (`GameSettings.player_side`). The AI slot takes whichever side `slots[0]` didn't, the side not in `human_sides`, exactly where player 2 goes in *vs Human*.
- **Counting views, not slots.** Step 5's `MatchController.player_of_side(side)` would also return the AI's slot. `GameFlow` uses it only when two human views run (to turn the winning side into a Tournament player), so that guard must keep counting views.
- Things that check for "a human" (the music director's `players`, the Drone's camping test, the submarine's hunt, turret waking) need a look per rule: most should treat the AI slot exactly like player 2, which is the point.

### 2. Four layers

```mermaid
flowchart LR
  W[(match state)] --> P["Perception<br/>every tick<br/>what the slot may know"]
  P --> S["Strategy<br/>every ~30 ticks<br/>goal + vehicle choice"]
  S -- destination --> N["Navigation<br/>on a new goal / when stuck<br/>A* tile path"]
  S -- aim target --> M
  N -- path --> M["Motor<br/>every tick<br/>steer, aim, buttons"]
  M --> Q["reaction queue<br/>(skill: N ticks)"]
  Q --> IW["input word"]
  IW --> D["InputWord.decode<br/>(same as a human)"]
  D --> V[Vehicle]
  V --> W
```

| Layer | Runs | Job |
|---|---|---|
| **Perception** | every tick | A snapshot the slot is *allowed* to know: its own hp, fuel and ammo; its base, refuel and rearm zones; the other side's remaining target tiles; the flags (the radar shows a flag's blip to a human, `radar_view.gd`); enemy vehicles **within a sight radius** |
| **Strategy** | every ~30 ticks | Picks one goal by a utility score: restock, attack a target, take the flag (Jeep), carry it home, intercept the enemy's carrier, engage a vehicle in the way. Also chooses the vehicle at the hangar. |
| **Navigation** | on a new goal, or when stuck | A path of tiles from here to the goal for this vehicle type |
| **Motor** | every tick | Turns "follow this path, aim at that point" into an input word |

**Perception and fairness.** A human sees their view (about one screen around the vehicle), the radar's flag blips, and the radar's direction cursor toward the nearest enemy when hit (document 108). The opponent should get the same order of information. Its sight radius is a skill parameter, but it never reads the whole map.

**Strategy, the vehicle choice.** The traced rules force one constraint: a side with no Jeep left cannot win, and both sides out of Jeeps is a draw (`death_outcome`, document 135). So the AI must not throw its Jeeps away. A reasonable default:
- Tank or MSV to break the other side's targets;
- Heli when targets are far or behind water;
- a Jeep only once the flag is out, or to fetch it when no enemy is near.

**Strategy, the goals.** The goals and the usual moves between them. Each re-decision scores all goals that apply. The arrows show what normally wins, not a fixed order:

```mermaid
stateDiagram-v2
  [*] --> Hangar
  Hangar --> AttackTargets: Tank / MSV / Heli chosen
  Hangar --> FetchFlag: Jeep chosen, the enemy's flag is out
  AttackTargets --> Engage: enemy vehicle in sight and in the way
  Engage --> AttackTargets: enemy gone or out of sight
  AttackTargets --> Restock: fuel or ammo low
  Engage --> Restock: fuel or ammo low
  Restock --> AttackTargets: full
  AttackTargets --> Hangar: last target down, dock to swap for a Jeep
  FetchFlag --> CarryHome: flag taken
  CarryHome --> [*]: on home tile, match won
  CarryHome --> FetchFlag: Jeep lost, flag dropped
  AttackTargets --> Intercept: enemy carries a flag
  Intercept --> AttackTargets: carrier destroyed
  Hangar --> Hangar: vehicle lost, choose again (death_outcome 3/2)
```

**Navigation.**
- **The grid:** one per vehicle class (ground, swimming Jeep, Heli), built once per level by sampling the existing `MatchController.vehicle_blocked` collision at tile centres. Levels are 128 x 128, so A* is cheap.
- **Costs** come from the traced terrain speed (`Vehicle._terrain_speed_scale`): roads 1.2, shallow water 0.75. Deep water is impassable except for a swimming Jeep. Known mines are expensive. Destructible tiles are passable at a cost (shoot through). Gates are passable when open.
- **Following** a path: look ahead a few tiles and steer at that point (pure pursuit). The turn rate and acceleration are known per vehicle, so this needs no tuning per level.
- **Stuck:** no progress for N ticks means reverse, turn, and replan with that tile marked. `Vehicle.last_blocked_tile` already says what it hit.
- **The Heli** flies straight and ignores the grid except to avoid hovering over the enemy's turrets.

```mermaid
flowchart TD
  L([level loaded]) --> G["build grids once<br/>ground / swimming Jeep / Heli<br/>(vehicle_blocked at tile centres,<br/>terrain speed as cost)"]
  G --> GOAL([strategy sets a destination])
  GOAL --> A[A* from the vehicle's tile]
  A --> F["follow: steer at a point<br/>a few tiles ahead"]
  F --> ARR{arrived?}
  ARR -- yes --> GOAL
  ARR -- no --> PR{progress in<br/>the last N ticks?}
  PR -- yes --> F
  PR -- no --> ST["stuck: reverse, turn;<br/>mark last_blocked_tile<br/>(shootable? shoot it)"]
  ST --> A
```

**Motor.**
- Turn and throttle bits from the steering error.
- Shoulder bits (`InputWord.L` / `R`) to turn the Tank's turret independently of the hull.
- B for raised fire, C for the mine layer.
- Presses for the Jeep's missile, swim toggle and flag action. These need a release between presses: the decode is edge-triggered (`InputWord.decode`, word vs previous word).
- **Aiming:** lead the target using the projectile's speed from `vehicles/projectile_types.json`.
- **Holding fire** when the line is blocked or crosses the AI's own side: the same 16-step line probe the turrets use (`MatchController._probe_line`, document 126).

### 3. Skill levels

All skill levels share one brain and differ in a profile, a pack table such as `ai/profiles.json` (the engine names no game; a pack without the table gets one built-in profile).

| Knob | Easy | Hard | Effect |
|---|---|---|---|
| reaction delay (ticks) | high | low | the word passes through a queue of this length |
| aim error (degrees) | wide | narrow | noise on the lead point |
| sight radius (px) | small | about a screen | perception |
| decision interval (ticks) | long | short | strategy reruns |
| objective focus | low | high | chases the player vs. goes for targets and the flag |
| vehicle-choice quality | random-ish | as above | the hangar choice |
| fire discipline | sprays | probes the line first | ammo and friendly targets |

A setting `GameSettings.ai_skill` and a skill row fit with #72's step 5 (front end). Step 5 moves the Opponent group (*vs AI* / *vs Human*, `LevelSelectScreen.versus_buttons`, built in `setup` under `if players == 2`) to the top of the Level Selector window; the skill row belongs in that group, shown only with *vs AI*. The "Register player" window there already shows the second row read-only for *vs AI*. `AIControls` bypasses `PlayerControls`' device choice (`GameSettings.control_device`) by overriding `read_word()`. A level's own difficulty number (LEVL, `LevelData.levl_value`, documents 73 and 75) could choose the default.

An optional handicap (more stock or ammo for the AI) is a separate, explicit knob, never hidden inside a skill level.

## Testing

- **Engine tests on the synthetic pack** for each layer: the grid around a wall, a path around water, the motor's word for a given steering error, the press-release pattern for press-only buttons, a profile's reaction queue.
- **AI vs AI, headless, seeded.** Both slots get `AIControls`. Every two-sided level (104 in the original pack) runs to the end. The checks:
  - each match finishes (a win or a draw) within a time limit;
  - no vehicle stays stuck for more than N seconds;
  - wins are not biased by side across the levels (a bias usually means a navigation bug on one side's start);
  - one-player matches are untouched.

  The same harness is how the skill profiles get tuned, and it gives an attract mode for free.

## Order of work

Each step leaves the game playable, and *vs Human* is the regression guard.

```mermaid
flowchart LR
  subgraph r72["#72 two-player roadmap"]
    direction TB
    S1["1. per-player state ✔"] --> S2["2. input per player ✔"] --> S3["3. split-screen views ✔"] --> S4["4. two-player rules ✔"] --> S5["5. front end"]
  end
  subgraph r77["#77 computer opponent (this document)"]
    direction TB
    A1["1. the slot"] --> A2["2. navigation"] --> A3["3. combat"] --> A4["4. the objective"] --> A5["5. logistics, other vehicles"] --> A6["6. skill profiles"]
  end
  S4 --> A1
  S5 -.-> A6
  A2 -.-> H["AI-vs-AI harness<br/>(from step 2 on)"]
```

1. **The slot:** `AIControls`, a slot without a view, the bare `EnemyVehicle` spawn removed. The placeholder `ai_word` behaviour moves into it first so nothing visible changes except the hangar, stock and respawns.
2. **Navigation:** the grids, A*, path following and stuck recovery.
3. **Combat:** Tank first. Engage a target tile or a vehicle with lead aim and the line probe.
4. **The objective:** attack the other side's targets, take the flag with a Jeep, bring it home, intercept the enemy's carrier.
5. **Logistics and the other vehicles:** refuel, rearm, the vehicle choice, the Heli, the MSV's mines, the swimming Jeep.
6. **Skill profiles:** the pack table, the setting and the radio row (with #72 step 5), tuned on the AI-vs-AI harness.

## Applied in the port

Nothing yet. This document is the plan for #77.

## Not decided

- **The sight radius** in pixels, and whether the AI also gets the radar's direction cursor.
- **Whether *vs AI* on a one-player level** (one side's spawn point only) means anything. Today it is a one-player match.
- **Whether the opponent replaces the player-0 rules that assume a human**, such as the Drone's camping test, or is exempt from them. The default is to treat it like any player.

**Next:** back to the [issues list](https://github.com/alexdia25/openfire/issues).
