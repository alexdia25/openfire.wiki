# 143. Computer players, part 1: what a computer player is, and how it plugs in

**Question:** [document 142](142-design-a-computer-opponent-for-vs-ai) planned a computer opponent for *vs AI* (issue [#77](https://github.com/alexdia25/openfire/issues/77)), and phase 1 is now built. How does it work, piece by piece? This is the first of a series that explains the computer players as they are built:

| Document | Covers |
|---|---|
| [142](142-design-a-computer-opponent-for-vs-ai) | The plan: the layers, skill levels, the order of work |
| **143 (this one)** | What a computer player is, and how it plugs in where a person would be |
| [144](144-computer-players-2-the-brain) | The brain: what it decides each tick, and where the later layers will go |

**A port feature, not a trace.** The original has no computer-driven vehicle ([document 113](113-worked-example-the-originals-computer-opponents)). Nothing here comes from `RFIRE.BIN`. What the computer player *obeys* is traced: the input word and its decode ([documents 132](132-worked-example-the-debug-screen-behind-the-zoom-toggle), [138](138-worked-example-input-per-player)), the vehicle choice ([76](76-worked-example-vehicle-choice-at-the-base), [78](78-worked-example-the-hangar-screen)), and the two-player rules ([135](135-worked-example-two-player-endings-the-skulls-icons-and-the-per-player-block), [140](140-worked-example-the-two-player-rules)).

## The answer, up front

1. **A computer player is an ordinary player slot whose controls are a program.** Everything a person's slot has, it has: a vehicle, a stock of vehicles, a base, the hangar choice, deaths and respawns. The match's rules run on it unchanged.
2. **The only thing that differs is where the input word comes from.** A person's word comes from keys and a joystick (`PlayerControls`). A computer player's comes from its brain (`AIControls` asks `AIBrain`). From the word onwards, both go through the same code.
3. **Any slot can be a computer player.** Every side nobody plays gets one, and the match can hand a person's slot to the computer as well. So the same code covers *vs AI*, a computer in either player's place, a computer-only match and, later, more than one computer player.
4. **The match keeps three counts apart:** the sides in play (the rules), the people (their controls), and the slots that are watched (views, ears, the HUD, the music).
5. **What is different for a computer player** is only what belongs to a screen it doesn't have: no view, no hangar clicks, no skull laugh. Plus one port choice about when a match against the computer ends.

## Words used in this series

| Word | Means | In the code |
|---|---|---|
| **side** | one of the two teams of a map (Brown or Green; 0 or 1). A side has a spawn point (its base) and a pool of target buildings | `PlayerSlot.index`, a spawn point's `team`, `Vehicle.player_index()` |
| **slot** (player) | everything one player owns in a match: the vehicle, the stock, the base, the choice screen state, the death sequence. One per side in play | `PlayerSlot`, `MatchController.slots` |
| **person** | a slot played from keys or a joystick | `not ps.ai` |
| **computer player** | a slot played by a program | `ps.ai`, `AIControls` |
| **input word** | one 32-bit number per player per tick: one bit per control (four directions, buttons A, B, C, two shoulders) | `InputWord`, `PlayerControls.word` |
| **decode** | turning this tick's word and the last tick's into state bits: throttle, turn, and for each button *press* / *hold* / *release* | `InputWord.decode` (the original's `FUN_0042ce40`) |
| **brain** | the code that decides a computer player's word | `AIBrain.think` |
| **watched** | the slots that get a view on screen: the people, or player 1's slot when nobody plays | `MatchController.watched()` |

## Step 1: a person's controls, for comparison

Since issue #113 ([document 138](138-worked-example-input-per-player)) every vehicle takes its orders from an input word and nothing else. A person's word is built from the keys and joystick inputs bound to each control:

![A person's controls: keys and joystick, PlayerControls.read_word, poll keeps this word and the last, InputWord.decode turns them into state bits, and the vehicle and the vehicle choice read those](images/143-person-word.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  K["keys and joystick<br/>(a binding set)"] --> R["PlayerControls.read_word()"]
  R --> P["poll()<br/>prev_word = word<br/>word = read_word()"]
  P --> D["InputWord.decode(word, prev_word)<br/>throttle, turn, A/B/C press-hold-release"]
  D --> V["Vehicle<br/>drive, weapons, dock, swim, flag"]
  P --> CH["MatchController._selection_input<br/>the vehicle choice reads the word"]
```

</details>

The vehicle polls its controls once per tick, at the top of its `_process` (`game/vehicle.gd`):

```gdscript
func _process(delta: float) -> void:
	hit_flash_remaining = maxf(hit_flash_remaining - delta, 0.0)
	# the player's input word and its decode for this frame (the poll 0x42d290 runs every tick, whatever the vehicle is doing)
	if controls != null:
		controls.poll()
		input_state = controls.state()
```

`poll` keeps the last word as `prev_word` and asks `read_word` for a new one (`game/player_controls.gd`):

```gdscript
func poll() -> int:
	prev_word = word
	word = read_word()
	return word
```

The decode compares the two words. Directions become throttle and turn bits; each button becomes one of *press* (down now, up before), *hold* (down both times) or *release* (up now, down before) (`game/input_word.gd`):

```gdscript
	s |= _triple(word & A, prev & A, A_PRESS)
	s |= _triple(word & B, prev & B, B_PRESS)
	s |= _triple(word & C, prev & C, C_PRESS)
	return s


## Down now and not before: press; down both times: hold; up now but down before: release.
static func _triple(now: int, before: int, press_bit: int) -> int:
	if now:
		return press_bit if not before else press_bit << 1
	return press_bit << 2 if before else 0
```

*Translation:* the vehicle never sees a key. It sees "A was pressed this tick" or "A is held". This matters for the computer player: some actions need a fresh **press** (the Jeep's missile, the vehicle choice's confirm, docking), so a program that holds A down forever only presses once. [Document 144](144-computer-players-2-the-brain) shows how the brain deals with that.

## Step 2: a computer player's controls

A computer player's controls are `AIControls`, a subclass of `PlayerControls` that replaces only `read_word`:

![A computer player's controls: the same poll, decode and vehicle as a person's; only read_word differs, and it asks the AIBrain](images/143-computer-word.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  B["AIBrain.think(mc, slot, prev)<br/>reads the match"] --> R["AIControls.read_word()"]
  R --> P["poll()<br/>prev_word = word<br/>word = read_word()"]
  P --> D["InputWord.decode(word, prev_word)<br/>(the same code as a person's)"]
  D --> V["Vehicle<br/>(the same code as a person's)"]
  P --> CH["MatchController._selection_input<br/>(the same code as a person's)"]
```

</details>

The whole class (`game/ai/ai_controls.gd`), without its comments:

```gdscript
class_name AIControls
extends PlayerControls

var brain: AIBrain
var _mc: WeakRef
var _slot: WeakRef


func _init(mc: MatchController, slot: PlayerSlot, with_brain: AIBrain = null) -> void:
	_mc = weakref(mc)
	_slot = weakref(slot)
	brain = with_brain if with_brain != null else AIBrain.new()


func read_word() -> int:
	var mc: MatchController = _mc.get_ref()
	var ps: PlayerSlot = _slot.get_ref()
	if mc == null or ps == null or mc.match_finished:
		return 0
	return brain.think(mc, ps, word)
```

*Translation:* `AIControls` is only a plug. It holds a brain and, once a tick, hands it the match, its own slot and the last word, and passes back whatever word the brain returns. It knows nothing about driving or shooting. That split is deliberate:
- **the plug** (`AIControls`) is what the match sees, and it will not change;
- **the brain** (`AIBrain`, and later the layers of document 142) is where all the behaviour lives, in `game/ai/`, and can be rewritten or swapped (a different brain per skill level, a test brain) without touching the match.

The references are weak (`weakref`) so that a controls object never keeps a finished match alive.

## Step 3: one tick, in order

A tick of a match in progress, for a computer player. The match controller is added to the level scene before the vehicles, so Godot runs its `_process` first in each frame; the vehicles follow.

![One tick in order: the match controller runs its rules and reads last tick's words for the vehicle choice; then each vehicle polls its controls, the computer player's controls ask the brain, the word is decoded and the vehicle drives and fires](images/143-one-tick.svg)

<details><summary>Mermaid source</summary>

```mermaid
sequenceDiagram
  participant MC as MatchController
  participant V as Vehicle
  participant C as AIControls
  participant B as AIBrain
  Note over MC: _process
  MC->>MC: rules (turrets, Drones,<br/>wrecks, deaths, docking)
  MC->>MC: the choice reads<br/>last tick's word
  Note over V: _process
  V->>C: poll()
  C->>B: think(mc, slot, prev)
  B->>B: look at the match
  B-->>C: word
  C-->>V: word (and prev_word)
  V->>V: decode(word, prev_word)
  V->>V: drive, dock check,<br/>weapons, B/C actions
```

</details>

Two consequences:
- **The vehicle choice sees the word one tick late** (the match reads it before the vehicle polls). That is the same for a person, and harmless.
- **The brain reads the match as the last tick left it.** It decides on the positions after the last movement, the same as a person reacting to the last picture.

## Step 4: who the computer plays

The slots are made in `MatchController._spawn_vehicle_and_enemies`, once per match. First the people (as before, issue #72), then the computer players:

![How the slots are made: player 1's side, player 2's side with two people, a computer player for every side still free when computer_fills_sides is on, then ai_players hands listed slots to the computer, and the counts are taken](images/143-who-plays.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  A["slot 0 = player 1<br/>side: the one picked on the level select (first_side)<br/>or the level's first spawn point's"] --> B{"players asked for >= 2?"}
  B -- yes --> C["slot 1 = player 2<br/>the next side with a spawn point"]
  B -- no --> D
  C --> D{"computer_fills_sides?<br/>(default: yes)"}
  D -- yes --> E["every side with a spawn point and no slot yet:<br/>a new slot with ai = true"]
  D -- no --> F
  E --> F["ai_players: each listed slot position<br/>gets ai = true (a computer in a person's place)"]
  F --> G["humans = people().size()<br/>players = slots.size()"]
  G --> H["each slot: a vehicle at its base;<br/>controls = AIControls if ai, else the person's binding set"]
```

</details>

The code that adds the computer players:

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

and the one place that gives a slot its controls (`_spawn_player_vehicle`):

```gdscript
	# a person's controls are a binding set for the people playing (one alone: the one-player set, even against a computer player)
	ps.controls = AIControls.new(self, ps) if ps.ai else PlayerControls.for_player(pack, humans, people().find(ps))
```

What that gives in each case:

| Started as | Map | Slots | Counts |
|---|---|---|---|
| Campaign | one-sided (RFMAP001-100) | player 1 | players 1, humans 1 |
| Multiplayer, *vs Human* | two-sided (RFMAP101-204) | player 1, player 2 | players 2, humans 2 |
| Multiplayer, *vs AI* | two-sided | player 1, a computer player | players 2, humans 1 |
| `RF_AI_PLAYERS=0` (debug) on a two-sided map | two-sided | two computer players | players 2, humans 0 |
| `computer_fills_sides = false` (tests, a mod) | two-sided | player 1 alone | players 1, humans 1 |

The Campaign case is unchanged: all 100 one-sided levels have one spawn point side, so no side is free and no computer player appears. Only the 104 two-sided maps get one.

## Step 5: three counts, kept apart

Before computer players, "players", "people" and "views" were the same number. Now they are three:

![Three counts: players (the sides in play) drives the traced rules; humans and people() drive the binding sets; watched() drives the views, ears, HUD key help and music](images/143-three-counts.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart LR
  subgraph counts[" "]
    P["players<br/>sides in play"]
    H["humans / people()<br/>slots played by a person"]
    W["watched()<br/>people, or player 1's slot<br/>when nobody plays"]
  end
  P --> R1["the two-player rules (DAT_00442fbc):<br/>MSV mine layer, mine reserve 30,<br/>no scattered mines, the outcome rule"]
  H --> R2["binding sets: one person alone<br/>uses the one-player keys"]
  W --> R3["views (split screen or not), ears,<br/>HUD key help, the music, the Tournament guard"]
```

</details>

- **`players`** is what the original's `DAT_00442fbc` means: how many sides are in play. *vs AI* is a two-sided match, so it runs the traced two-player rules: the MSV can lay mines from a reserve of 30, no mines are scattered at the start, and a player with no Jeep but other vehicles keeps playing (document 140).
- **`humans`** decides the binding sets. One person alone, even against a computer, uses the one-player keys (arrows, Space, Z, X), not the two-player WASD set.
- **`watched()`** decides what is on screen and what is heard. With one person there is one full-window view; with two people, split screen. With nobody playing (a computer-only match), player 1's slot is watched, so the match can be looked at. The music follows the first watched slot (player 1), as the user asked: "player 1 can be default for things like music".

`watched()` and `people()` (`game/match_controller.gd`):

```gdscript
func people() -> Array[PlayerSlot]:
	var out: Array[PlayerSlot] = []
	for ps in slots:
		if not ps.ai:
			out.append(ps)
	return out


## The slots that get a view: the people, or player 1's alone when nobody plays.
func watched() -> Array[PlayerSlot]:
	var out := people()
	if out.is_empty() and not slots.is_empty():
		out.append(slots[0])
	return out
```

Nothing assumes the people come first in `slots`. When player 1 is a computer and player 2 a person, `watched()` is player 2's slot, and the views, sounds and music follow it.

## Step 6: what is different for a computer player, and what is not

**The same as a person** (all by running the same code on its slot):

| What | Where |
|---|---|
| starts in the base, chooses a vehicle on the choice screen, rises out of the pad | `_open_selection`, `_selection_input`, `confirm_selection`, `_update_slot_dock` |
| a stock of each vehicle type, spent on each choice | `PlayerSlot.stock`, `_take_stock` |
| ammunition runs out; refuel and rearm zones | `Vehicle`, `_update_zone` (the old `EnemyVehicle` had infinite ammunition) |
| docking at its own pad with a button while standing still | `Vehicle._dock_pressed`, `can_dock` |
| a wreck, the death sequence, choosing again; out when nothing is left | `_death_tick`, `death_outcome` |
| turrets wake for its vehicle; a Drone hunts it when it camps | `_turret_viewers`, `_camp_tick` |
| only its Jeep can carry the flag home | the flag rules (document 57) |

**Different**, because a computer player has no screen:

- **No view, no HUD, no skull on screen.** The level scene builds views from `watched()` only.
- **No flat sounds of its own.** The hangar clicks, the choice screen's script cues, the skull's laugh and the Jeep's compass chime belong to a player's screen. For a computer player they are skipped:

```gdscript
## A flat sound that belongs to player `ps`'s screen (the hangar, the skull, the compass chime): a computer player has no screen, so nobody hears it.
func _slot_sound_flat(ps: PlayerSlot, cue: String) -> void:
	if ps == null or not ps.ai:
		_sound_flat(cue)
```

  Its vehicle's own sounds (engine, guns, explosions, the pad rising) are positional, like anyone's: you hear them when it is near you.

**One port choice: when a match against the computer ends.** With two people, a player who runs out of vehicles sits out on a black half until the other one wins or also runs out (document 140). With only a computer left to play, nobody would be watching. So once every person is out, the match is lost at once:

![When a person runs out: with another person still playing, the original's rule (wait on a black half); with only computer players left, the match is lost at once. A computer player that runs out leaves the person playing on](images/143-people-out.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  O["a slot runs out of vehicles<br/>(outcome 1: the other side can still win)"] --> Q{"is it a person?"}
  Q -- "no, a computer player" --> K["it sits out (death phase 8, unseen);<br/>the person plays on and can still win"]
  Q -- yes --> R{"any other person<br/>still playing?"}
  R -- yes --> S["the original's rule: a black half<br/>until the match ends (document 140)"]
  R -- no --> T["PORT CHOICE: _end_people_out()<br/>the match is lost now"]
```

</details>

```gdscript
			if ps.death_phase == 8 and not ps.ai and _people_in_play() == 0:
				_end_people_out()
```

The rest of the ending follows from the rules:
- **The computer brings the flag home:** `match_over` names its side. `GameFlow` sees that side's slot is a computer player and records a loss, and the music plays no Win line.
- **Neither side has a Jeep left:** a draw by the original's rule. Against the computer, `GameFlow` treats that as a loss (no level progress).

## Step 7: a match, from the computer player's side

![A computer player's match: in the base, the choice screen (the brain presses A), the pad rising, driving (the brain drives and fires), then docking or dying, back to the choice, until it runs out or the match ends](images/143-match-lifecycle.svg)

<details><summary>Mermaid source</summary>

```mermaid
stateDiagram-v2
  [*] --> InBase
  InBase --> Choosing: the choice opens
  Choosing --> Rising: brain presses A (confirm)
  Rising --> Driving: the pad is up, the vehicle is released
  Driving --> Docking: brain presses a button standing still on its pad
  Driving --> Dying: destroyed, drowned or out of fuel
  Docking --> Choosing
  Dying --> Choosing: a vehicle left
  Dying --> Out: nothing left
  Out --> [*]
  Driving --> [*]: the match ends
```

</details>

The brain is asked for a word in every state; it only answers with buttons where they mean something (the choice and driving), and 0 elsewhere. [Document 144](144-computer-players-2-the-brain) goes through what it presses in each.

## Tests

- **Engine, `tests/ai_player_check.gd`** (19 checks on the synthetic pack):
  - a two-sided map with one person gets a computer player's slot, with `AIControls` and an `AIBrain`;
  - only the person is watched;
  - the computer player makes its own vehicle choice and spends stock, while the person's choice stays open;
  - a computer-only match (`ai_players = [0]`): nobody plays, player 1 is watched, both leave the base, and no flat sounds are played;
  - the person out ends the match as lost; the computer player out leaves the person playing;
  - `computer_fills_sides = false` leaves the side empty.
- **Engine, `tests/two_player_check.gd`:** the computer takes whichever side player 1 did not pick, and its side maps back to its slot.
- The one-player rule checks that use the two-sided fixture (`player_slot_check`, `two_player_rules_check`, `drone_check`, `turret_check`) turn `computer_fills_sides` off, because they test the one-player rules.
- **A run on the real pack**, RFMAP101, *vs AI*, 1500 frames: the computer player chose a Tank (stock 3 to 2), rose out of its base and drove toward the person, who was still on the choice screen. With `RF_AI_PLAYERS=0` both computer players did the same.

## Where the code is

| File | What |
|---|---|
| `game/ai/ai_controls.gd` | `AIControls`: the plug |
| `game/ai/ai_brain.gd` | `AIBrain`: the behaviour ([document 144](144-computer-players-2-the-brain)) |
| `game/player_slot.gd` | `PlayerSlot.ai` |
| `game/match_controller.gd` | slot making (`_spawn_vehicle_and_enemies`), `ai_players`, `computer_fills_sides`, `humans`, `people()`, `watched()`, `_slot_sound_flat`, `_end_people_out` |
| `game/terrain_view_3d.gd` | views, ears and the listener from `watched()`; `RF_AI_PLAYERS` |
| `game/music_manager.gd` | the music follows player 1 (the first watched slot); no Win line for a computer win |
| `game/game_flow.gd` | a computer win is a loss |

Engine commit `1b88eea`, openfire `0596e43`.

**Next:** [document 144](144-computer-players-2-the-brain), the brain.
