# 142. Design: a computer opponent for "vs AI"

**Question:** issue [#77](https://github.com/alexdia25/openfire/issues/77): the Multiplayer stage select offers *vs AI* (`GameSettings.versus_human = false`, [document 139](139-worked-example-split-screen)). How would we build a somewhat realistic computer opponent for it, with skill levels to follow later?

**The computer players series:** this document is the plan. [Document 143](143-computer-players-1-what-a-computer-player-is-and-how-it-plugs-in) explains what a computer player is and how it plugs in where a person would be; [document 144](144-computer-players-2-the-brain) explains the brain, what it decides each tick, and where the later layers go; [document 145](145-computer-players-3-navigation) explains navigation (phase 2); [document 146](146-computer-players-4-combat) explains combat (phase 3), with the Drone and the no-spawn-camping rule; [document 147](147-computer-players-5-the-objective) explains the objective (phase 4): the three plans. Each later phase gets its own document.

**This is a design document, not a trace.** [Document 113](113-worked-example-the-originals-computer-opponents) established that the original has no computer-driven vehicle, so nothing here comes from `RFIRE.BIN`. Everything below is a **port feature** (label `future`). What *is* traced are the rules the opponent has to play by: stock and respawn ([135](135-worked-example-two-player-endings-the-skulls-icons-and-the-per-player-block), [140](140-worked-example-the-two-player-rules)), the flag ([57](57-worked-example-flag-and-match-end)), terrain ([94](94-worked-example-terrain-passability-and-the-jeeps-road-following), 62) and the vehicles' numbers.

It builds on the two-player roadmap of [#72](https://github.com/alexdia25/openfire/issues/72): steps 1-4 (per-player state, input per player, split-screen views, the two-player rules; documents 138-140) already give a second player everything the opponent needs. The opponent becomes **a second player whose controller is a program**.

## The input word

The whole design turns on one idea from the original, so here it is first.

**The input word is one number per player per tick that says which controls are down.** It has one bit per control:

| Bits | Controls |
|---|---|
| directions | up, down, left, right |
| buttons | A, B, C |
| shoulders | L, R (turn the Tank's turret, bank the Heli) |

The original builds it each tick from the keys and joystick inputs bound to each control (`FUN_0041b890`, [document 137](137-worked-example-the-controls-keys-joysticks-and-the-config-program)). The port does the same (`PlayerControls`, `InputWord`, [document 138](138-worked-example-input-per-player)).

**A vehicle never reads keys, only the word.** Each tick it compares this tick's word with the last one (`InputWord.decode`, the original's `FUN_0042ce40`) and gets:
- the throttle (forward, back, or neither) and the turn (left, right);
- for each button, whether it was just **pressed** (down now, up before), is **held**, or was just **released**.

What a button does depends on the vehicle: A fires the Tank's cannon, the Jeep's B is swim mode, and so on (the vehicle definitions' `buttons`). Some actions need a fresh press, such as the Jeep's missile, confirming the vehicle choice, or docking. So a control held down acts once, and pressing again needs a tick with it up in between.

**So to drive a vehicle, a program only has to produce the right bits each tick.** A person's word comes from keys; a computer player's comes from code. From the word onwards, both go through exactly the same game code. That is what lets a computer player plug in where a person would be. [Document 143](143-computer-players-1-what-a-computer-player-is-and-how-it-plugs-in) follows one tick of it step by step.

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

Before phase 1 the opponent sat beside the slots; now it is one of them:

![Before and now in vs AI: the old EnemyVehicle beside the slots, and the computer player as slots[1] with AIControls and no view](images/142-slots-today-vs-planned.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  subgraph today["Before: vs AI"]
    MC1[MatchController] --> S0a["slots[0]: PlayerSlot<br/>keyboard PlayerControls"]
    S0a --> V0a[Vehicle] & PV0a[PlayerView]
    MC1 --> EV["enemy_vehicles[]: EnemyVehicle<br/>no slot: no hangar, stock,<br/>respawn or flag rules"]
  end
  subgraph plan["Now: vs AI"]
    MC2[MatchController] --> S0b["slots[0]: PlayerSlot<br/>keyboard PlayerControls"]
    S0b --> V0b[Vehicle] & PV0b[PlayerView]
    MC2 --> S1b["slots[1]: PlayerSlot, ai<br/>AIControls"]
    S1b --> V1b["Vehicle (ordinary)"]
  end
  today ~~~ plan
```

</details>

*vs Human* is the same picture with a keyboard `PlayerControls` and a `PlayerView` on `slots[1]`: the only difference between the two modes is where slot 1's word comes from and whether it has a view.

- `GameFlow.players_for` keeps counting **views** (1 in *vs AI*). The match gets a second, separate count of **slots**: one per side, each with either human controls or `AIControls`.
- An AI slot has no `PlayerView` and no `column`. Every rule that reads `ps.vehicle`, `ps.stock`, `ps.selecting` and so on works unchanged.
- `AIControls extends PlayerControls` and overrides `read_word()`, as `EnemyVehicle.EnemyControls` does now. The vehicle choice already reads the word (#113), so the AI picks its vehicle by "pressing" left/right and A on the hangar.
- `EnemyVehicle` and `infinite_ammo` go away. The opponent's vehicles are ordinary `Vehicle`s.
- **Which side the AI plays.** #72 step 5 (in progress, branch `frontend-72`) adds `MatchController.first_side`: player 1 plays the side chosen on the Multiplayer list (`GameSettings.player_side`). The AI slot takes whichever side `slots[0]` didn't, the side not in `human_sides`, exactly where player 2 goes in *vs Human*.
- **Counting views, not slots.** Step 5's `MatchController.player_of_side(side)` would also return the AI's slot. `GameFlow` uses it only when two human views run (to turn the winning side into a Tournament player), so that guard must keep counting views.
- Things that check for "a human" (the music director's `players`, the Drone's camping test, the submarine's hunt, turret waking) need a look per rule: most should treat the AI slot exactly like player 2, which is the point.

### 2. Four layers

![The four layers: perception, strategy, navigation and motor, then the reaction queue and the same input-word decode a person's controls go through](images/142-four-layers.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  W[(match state)] --> P["Perception · every tick<br/>what the slot may know"]
  P --> S["Strategy · every ~30 ticks<br/>goal + vehicle choice"]
  S -- destination --> N["Navigation · new goal / stuck<br/>A* tile path"]
  S -- aim target --> M
  N -- path --> M["Motor · every tick<br/>steer, aim, buttons"]
  M --> Q["reaction queue (skill: N ticks)<br/>→ input word → InputWord.decode<br/>(same as a human)"]
  Q --> V[Vehicle]
  V --> W
```

</details>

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

![The strategy's goals: Hangar, AttackTargets, Engage, Restock, FetchFlag, CarryHome and Intercept, with the usual moves between them](images/142-strategy-goals.svg)

<details><summary>Mermaid source</summary>

```mermaid
stateDiagram-v2
  [*] --> Hangar
  Hangar --> AttackTargets: Tank / MSV / Heli
  Hangar --> FetchFlag: Jeep, enemy flag out
  AttackTargets --> Engage: enemy in the way
  Engage --> AttackTargets: gone
  AttackTargets --> Restock: fuel / ammo low
  Engage --> Restock: fuel / ammo low
  Restock --> AttackTargets: full
  AttackTargets --> Hangar: last target down, swap for a Jeep
  FetchFlag --> CarryHome: flag taken
  CarryHome --> [*]: home tile, won
  CarryHome --> FetchFlag: Jeep lost
  AttackTargets --> Intercept: enemy carries a flag
  Intercept --> AttackTargets: carrier down
  Hangar --> Hangar: vehicle lost, choose again
```

</details>

**Strategy, the three plans** (added 2026-10-15, at the user's direction). Above the goals sits a *plan*: what a player has in mind for this life. A person playing Return Fire switches between three, and so must the computer player:
- **Attack:** break the other side's targets and take the flag home (the goals AttackTargets, FetchFlag and CarryHome).
- **Hunt:** go after the other player directly to drain their vehicles (Engage, Intercept). A side out of vehicles, or out of Jeeps, can't win (document 135).
- **Defend:** stay by its own base and block the other player, to protect its own flag (Engage, Intercept, near home).

It picks a plan at least once a life, in the hangar, and the plan also decides the vehicle: a Jeep for the flag, a Tank or MSV to attack or defend, the Heli across water. It may switch mid-life on events: the enemy takes its flag, the enemy comes near its base, its stock runs low, or the enemy is out of Jeeps. The scores behind the choice (how far ahead each side is in stock and targets, where the enemy is) are skill knobs, so an easy opponent can be predictable and a hard one can read the match. Phase 3's interim "hunt" is the Hunt plan's movement. Every plan keeps the no-spawn-camping rule (document 146): Defend guards the base and the flag, never the other side's pad.

**Navigation.**
- **The grid:** one per vehicle class (ground, swimming Jeep, Heli), built once per level by sampling the existing `MatchController.vehicle_blocked` collision at tile centres. Levels are 128 x 128, so A* is cheap.
- **Costs** come from the traced terrain speed (`Vehicle._terrain_speed_scale`): roads 1.2, shallow water 0.75. Deep water is impassable except for a swimming Jeep. Known mines are expensive. Destructible tiles are passable at a cost (shoot through). Gates are passable when open.
- **Following** a path: look ahead a few tiles and steer at that point (pure pursuit). The turn rate and acceleration are known per vehicle, so this needs no tuning per level.
- **Stuck:** no progress for N ticks means reverse, turn, and replan with that tile marked. `Vehicle.last_blocked_tile` already says what it hit.
- **The Heli** flies straight and ignores the grid except to avoid hovering over the enemy's turrets.

![Navigation: grids built once per level, A* to the destination, path following, and the stuck recovery loop](images/142-navigation-loop.svg)

<details><summary>Mermaid source</summary>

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

</details>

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
| reaction delay (ticks) | high | low | the word passes through a queue of this length (as built: the time from first seeing a target to fighting it; see [document 149](149-computer-players-7-skill-levels-and-the-computers-half)) |
| aim error (degrees) | wide | narrow | noise on the lead point |
| sight radius (px) | small | about a screen | perception |
| decision interval (ticks) | long | short | strategy reruns |
| objective focus | low | high | chases the player vs. goes for targets and the flag |
| vehicle-choice quality | random-ish | as above | the hangar choice |
| fire discipline | sprays | probes the line first | ammo and friendly targets |
| target tracking | sees only the intended motion | sees every push | an easy or normal opponent can't lead a target that is being knocked about by hits; only the top skill compensates (added 2026-10-15) |

As built (phase 6), the table is `ai/profiles.json` with the knobs `reaction_ticks`, `aim_error_deg`, `sight_px`, `review_ticks`, `focus`, `vehicle_slip`, `checks_line`, `tracks_pushes` and `search`; the values are in [document 149](149-computer-players-7-skill-levels-and-the-computers-half).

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

![The order of work: #72's five two-player steps beside #77's six computer-player steps, and where they depend on each other](images/142-build-order.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  subgraph r72["#72 two-player roadmap"]
    S1["1. per-player state ✔"] --> S2["2. input per player ✔"] --> S3["3. split-screen views ✔"] --> S4["4. two-player rules ✔"] --> S5["5. front end ✔"]
  end
  subgraph r77["#77 computer players (this document)"]
    A1["1. the slot ✔"] --> A2["2. navigation ✔"] --> A3["3. combat ✔"] --> A4["4. the objective ✔"] --> A5["5. logistics, other vehicles ✔"] --> A6["6. skill profiles ✔"]
  end
  S4 --> A1
  S5 -.-> A6
  A2 -.-> H["AI-vs-AI harness<br/>(from step 2 on)"]
```

</details>

1. **The slot:** `AIControls`, a slot without a view, the bare `EnemyVehicle` spawn removed. The placeholder `ai_word` behaviour moves into it first so nothing visible changes except the hangar, stock and respawns.
2. **Navigation:** the grids, A*, path following and stuck recovery.
3. **Combat:** Tank first. Engage a target tile or a vehicle with lead aim and the line probe. Done: [document 146](146-computer-players-4-combat). The Tank aims with its turret and turns its hull only to drive; a gun fixed to the hull (the MSV) turns the vehicle.
4. **The objective:** the three plans (attack the base and fetch the flag, hunt the other player to drain their vehicles, defend its own base), chosen at least once a life and switched on events: attack the other side's targets, take the flag with a Jeep, bring it home, intercept the enemy's carrier, guard its own flag. Done: [document 147](147-computer-players-5-the-objective).
5. **Logistics and the other vehicles:** refuel, rearm, the vehicle choice, the Heli, the MSV's mines, the swimming Jeep. Done: [document 148](148-computer-players-6-logistics-and-the-other-vehicles).
6. **Skill profiles:** the pack table, the setting and the radio row (with #72 step 5), tuned on the AI-vs-AI harness. Includes target tracking: below the top skill the lead ignores the push of hits (knockback). Also a split-screen option for *vs AI* (added 2026-10-15, at the user's direction): the screen splits as in a two-person game and the second half follows the computer player's vehicle, with its own HUD, so it looks and feels like playing a person. The views already come from `MatchController.watched()`; the option adds the computer's slot to it. Player 1 keeps the ears and the music, and the computer's flat sounds stay silent. Done: [document 149](149-computer-players-7-skill-levels-and-the-computers-half).

## Applied in the port

### Phase 1: the slot (2026-10-12)

User direction for this phase: the computer must be able to plug in **instead of any person**, the code must be self-contained, and there may be several computer players later (player 1 is the default for anything that needs one player, such as the music).

![Phase 1: a PlayerSlot with ai = true; its vehicle polls AIControls, which ask the AIBrain for the input word](images/142-phase1-plug.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  MC["MatchController<br/>(the same rules for every slot)"] --> S["PlayerSlot<br/>ai = true"]
  S --> V["Vehicle"]
  S --> C["AIControls<br/>a PlayerControls"]
  V -- "poll() each tick" --> C
  C -- "think(mc, slot, prev)" --> B["AIBrain<br/>game/ai/"]
  B -- "input word" --> C
```

</details>

**The plug.** `game/ai/ai_controls.gd` knows nothing about behaviour. It only asks its brain for the word:

```gdscript
class_name AIControls
extends PlayerControls

var brain: AIBrain

func read_word() -> int:
	var mc: MatchController = _mc.get_ref()
	var ps: PlayerSlot = _slot.get_ref()
	if mc == null or ps == null or mc.match_finished:
		return 0
	return brain.think(mc, ps, word)
```

**The brain.** `game/ai/ai_brain.gd` (`AIBrain.think`) is where the later phases go (perception, strategy, navigation, motor). For now it holds the old placeholder: in the vehicle choice it presses A once the view has faded in; then it seeks and shoots the nearest vehicle of another side, and never presses a button while its vehicle could dock.

**Who the computer plays.** `MatchController._spawn_vehicle_and_enemies`:

```gdscript
	# PORT FEATURE (#77): a side nobody plays gets a computer player, a slot like a person's; `ai_players` hands any player's slot to the computer
	for other in level.spawn_points:
		var side := int(other.get("team", 0))
		if computer_fills_sides and not taken_sides.has(side):
			var cp := PlayerSlot.new(side)
			cp.ai = true
			slots.append(cp)
			taken_sides.append(side)
	for i in ai_players:
		if i >= 0 and i < slots.size():
			slots[i].ai = true
	humans = people().size()
	players = slots.size()   # the sides in play (DAT_00442fbc): a match against a computer player runs the two-player rules
```

- **Sides vs people.** `players` counts the sides in play, so *vs AI* runs the traced two-player rules: the MSV's mine layer, the reserve of 30 and the outcome rule. `humans` and `people()` count the people. `watched()` (the people, or player 1's slot when nobody plays) is what the views, the ears, the HUD's key help and the music follow. Nothing assumes the people's slots come first.
- **Controls.** A person alone reads the one-player binding set, even against a computer.
- **Silence.** A computer player has no screen, so its hangar clicks, selector cues, skull laugh and compass chime are not played (`_slot_sound_flat`). Its vehicle's own sounds are positional, as anyone's.
- **Knobs.** `computer_fills_sides` (default on) leaves an unplayed side empty when off. `ai_players` hands player slots to the computer; `RF_AI_PLAYERS=0` watches a computer-only match through player 1's eyes.
- **PORT CHOICE, the end.** With two people, an out player's half stays black until the other ends the match (document 140). Once every person is out and only computer players can still win, the match is lost at once (`_end_people_out`). A computer player that is out leaves the person playing on. If the computer brings the flag home, `GameFlow` records a loss, and the music does not play the Win line.
- `EnemyVehicle` and its `infinite_ammo` are gone. `enemy_vehicles` stays, empty in a match, for tests that add a stray vehicle.

**Tests.** The engine's `tests/ai_player_check.gd` (19 checks on the synthetic pack):
- the slot, its controls and its brain;
- the choice made by itself, spending stock;
- a computer-only match with no flat sounds;
- the placeholder's word: fire when lined up, turn and close in when not, nothing out of sight;
- the person out (the match is lost) and the computer player out (the person plays on);
- `computer_fills_sides` off.

The one-player rule checks on the two-sided fixture (`player_slot_check`, `two_player_rules_check`, `drone_check`, `turret_check`) set `computer_fills_sides = false`. `two_player_check` covers the side the computer takes.

## Not decided

- **The sight radius** in pixels, and whether the AI also gets the radar's direction cursor.
- **Whether *vs AI* on a one-player level** (one side's spawn point only) means anything. Today it is a one-player match.
- **Whether the opponent replaces the player-0 rules that assume a human**, such as the Drone's camping test, or is exempt from them. The default is to treat it like any player.

**Next:** back to the [issues list](https://github.com/alexdia25/openfire/issues).
