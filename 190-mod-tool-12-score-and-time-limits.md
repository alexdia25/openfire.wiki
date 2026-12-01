# 190. Mod tool 12: score and time limits (S7.8, issue #147)

**Question:** Return Fire is won one way only: bring the enemy flag home. The netplay test game ([document 188](188-mod-tool-10-the-netplay-test-game)) wants more ways to win: a score limit and a time limit, beside the flag, in any combination. What does the engine need for points, a clock, a tie, and a level's default rules, set in the mod tool, while Return Fire's levels still play the flag rule alone with nothing changed (issue [#147](https://github.com/alexdia25/openfire/issues/147); tracking [#143](https://github.com/alexdia25/openfire/issues/143))?

**The mod tool series:** S7 builds the mod tool into a toolset that makes a whole game by hand ([document 179](179-mod-tool-1-the-test-game-audit) is the audit, [document 180](180-mod-tool-2-the-s7-plan) the plan, documents [181](181-mod-tool-3-the-engine-names-no-game) to [187](187-mod-tool-9-the-front-end-and-hud) are stages S7.1 to S7.7). [Document 188](188-mod-tool-10-the-netplay-test-game) is the design of S7.8's game. [Document 189](189-mod-tool-11-up-to-four-sides) is the first of S7.8's three engine pieces, up to four sides. This document is the **second**: the score and time limit rules. The third is the side-pick screen ([#148](https://github.com/alexdia25/openfire/issues/148)).

The decisions below are the user's, made on 2026-12-01 and recorded on [#147](https://github.com/alexdia25/openfire/issues/147).

Everything here is a **port feature**: the original has no points, no clock and no draw. Nothing in it was traced from RFIRE.BIN.

## Glossary

| Term | Meaning |
|---|---|
| **rule** | One way to win a match. Three exist: the **flag rule**, the **score limit** and the **time limit**. They combine freely. |
| **flag rule** | A flag brought home wins (or, with the knockout rule of [document 189](189-mod-tool-11-up-to-four-sides), knocks its side out). Return Fire's only rule. |
| **score limit** | A number of points. The first side to reach it wins. 0 = off. |
| **time limit** | A number of minutes. When it has run, the side with the most points wins. 0 = off. |
| **points** | Each side's score, `MatchController.side_scores`. Events add to it: a kill, a target, a capture; a death with no enemy to credit takes from it. |
| **kill credit** | The side that last hit a vehicle, `Vehicle.last_hit_side`. It scores the kill when the vehicle is destroyed. |
| **sudden death** | What follows a time limit that runs out on a tie: the match goes on, and the next change that gives one side the lead wins it. |
| **tick** | One step of the sim: 62.5 a second, so a minute is 3750 ticks. |

## The answer, up front

1. **Three rules, any combination.** `rule_flag` (on by default), `score_limit` and `time_limit_ticks` (both 0 = off) are match variables. A level's `rules` sets them at setup; the side-pick screen's host settings ([#148](https://github.com/alexdia25/openfire/issues/148)) will set them instead. With every rule off, the flag rule stands, so a match can always be won.
2. **Points are pack data.** `rules/scoring.json` gives the points for each event. The defaults are the user's: **kill 1, target 1, capture 5**, and **death -1**. The mod tool's World tab edits the file like any other world table.
3. **The kill goes to the side that last hit the vehicle**: a shell, a missile, a turret's, a Drone's, or a mine (the side that laid it). A vehicle that dies with no enemy to credit (drowned, out of fuel, hit by a teammate or its own side) costs its own side a point.
4. **With the flag rule off, a capture scores its points and the flag goes back to its pool.** The capture still counts 5 points with the flag rule on; it also wins, as before.
5. **A time limit that ends on a tie goes to sudden death** by default. A pack can make it a draw instead: `"tie": "draw"` in `rules/scoring.json`.
6. **Score and clock are sim integers.** `side_scores`, `sudden_death`, `score_limit` and `time_limit_ticks` are top-level variables of the match, so `SimHash` hashes each as a part. The clock is `sim_tick` against `time_limit_ticks`: no wall time.
7. **The plain HUD shows them** when a score or time rule is on: each side's points and the clock (m:ss), or "SUDDEN DEATH". At the end the banner lists each side's points. All its words are `ui/strings.json` keys.
8. **Return Fire's levels have no `rules`**, so they play the flag rule alone. Points are still counted but never shown, and they decide nothing.

## The rules

The match keeps the rules as plain variables at the top of `MatchController`:

```gdscript
# addons/openfire_engine/game/match_controller.gd
var rule_flag := true
var score_limit := 0
var time_limit_ticks := 0
var rules_from_level := true
var side_scores: Array[int] = [0, 0, 0, 0]
var sudden_death := false
var _tile_damage_side := -1   ## the side whose shot or mine is damaging a tile now (-1: none), for a target's points
const TICKS_PER_MINUTE := 3750   ## 60 s at Vehicle.TICK_HZ (62.5)
```

At setup, unless the host's settings have set them (`rules_from_level` false), they come from the level:

```gdscript
func _rules_from_level() -> void:
	var r: Dictionary = level.rules
	rule_flag = bool(r.get("flag", true))
	score_limit = maxi(int(r.get("score_limit", 0)), 0)
	time_limit_ticks = maxi(int(r.get("time_limit_minutes", 0)), 0) * TICKS_PER_MINUTE
```

```gdscript
	# in setup()
	if rules_from_level:
		_rules_from_level()
	if not rule_flag and score_limit <= 0 and time_limit_ticks <= 0:
		rule_flag = true   # every rule off: the flag stands, so the match can be won
```

A level stores its rules in `level.json`:

```json
"rules": {"flag": false, "score_limit": 20, "time_limit_minutes": 10}
```

A missing key takes its default (flag on, no limits). `LevelData.rules` is `{}` for a level with none, which is every Return Fire level.

## Points

### The scoring table

`rules/scoring.json` is a world table, layered like `world/edge_guard.json`: each top-level key of a layer replaces the one below. A pack with no file scores the defaults:

```gdscript
# addons/openfire_engine/game/pack.gd
var scoring: Dictionary = {}
const SCORING_DEFAULTS := {"kill": 1, "target": 1, "capture": 5, "death": -1, "tie": "sudden_death"}

func score_points(event: String) -> int:
	return int(scoring.get(event, SCORING_DEFAULTS.get(event, 0)))
```

| Key | Default | What scores it |
|---|---|---|
| `kill` | 1 | The side that last hit a destroyed enemy vehicle |
| `target` | 1 | The side that destroyed an enemy side's flag target (its pool's active tile) |
| `capture` | 5 | The side that brought an enemy flag home |
| `death` | -1 | A side whose own vehicle died with no enemy to credit |
| `tie` | `"sudden_death"` | Not points: what a time limit that ends on a tie does (`"sudden_death"` or `"draw"`) |

### Adding points

Every event goes through one function. It checks the score limit, and in sudden death any new lead:

```gdscript
func add_score(side: int, points: int) -> void:
	if points == 0 or side < 0 or side >= side_scores.size() or match_finished:
		return
	side_scores[side] += points
	score_changed.emit(side, side_scores[side])
	if score_limit > 0 and points > 0 and side_scores[side] >= score_limit and side_alive(side):
		_declare_win(side)
	elif sudden_death:
		var top := _top_side()
		if top >= 0:
			_declare_win(top)
```

A lost point can decide sudden death too: if two sides are tied and one of them loses a vehicle to the sea, the other leads and wins.

### Kill credit

A vehicle remembers the side that last hit it. A shell sets it as it lands; the map-edge guard's rocket has no shooter and credits nobody:

```gdscript
# match_controller.gd, _apply_shell_hits
			v.last_shot_by = p.shooter
			v.last_hit_side = p.team if p.shooter != null else -1
```

A mine's explosion box carries the side of the vehicle that laid it, and sets it on every vehicle it hits:

```gdscript
# _detonate_mine
	var side := m.dropper.team if m.dropper != null and is_instance_valid(m.dropper) else -1
	_boxes.append({"box": ExplosionBox.new(pack.get_explosion(pack.mine_explosion()), m.pos_fx), "destroyed": {}, "side": side})

# _update_boxes
					v.last_hit_side = int(entry.get("side", -1))
					if v.take_damage_fx(dmg, 0):
```

`Vehicle.respawn` clears it, so a new vehicle starts with no credit. When a player's vehicle is destroyed, `_on_player_destroyed` scores it once, after the guard that ignores a second death in the same loss sequence:

```gdscript
func _score_death(v: Vehicle) -> void:
	var by := v.last_hit_side
	if by >= 0 and by != v.team:
		add_score(by, pack.score_points("kill"))
	else:
		add_score(v.team, pack.score_points("death"))
```

So a vehicle that drowns after an enemy hit it still gives the kill to that enemy. One that drowns untouched, runs out of fuel, or dies to a teammate's shell (friendly fire on) costs its own side the death points.

### Targets

A target is a flag pool's active tile ([document 99](99-worked-example-the-flag-leftovers-and-the-pad-clearing)). The tile damage path does not know who fired, so the match notes the side around it: `_damage_tile` (a shot) and the mine box loop set `_tile_damage_side`, then clear it. Where the pool loop finds its active tile destroyed, an enemy side scores:

```gdscript
		target_hit.emit(pool_id, t)
		if _tile_damage_side >= 0 and _tile_damage_side != LevelData.side_of_pool(pool_id):
			add_score(_tile_damage_side, pack.score_points("target"))
```

A side that destroys its own target scores nothing.

### Captures

A capture always scores. With the flag rule on, the win (or the knockout) follows as before. With it off, the flag goes back to its pool:

```gdscript
func _capture(by: int, taken: int) -> void:
	if match_finished:
		return
	add_score(by, pack.score_points("capture"))   # may reach the score limit
	if match_finished:
		return
	if not rule_flag:
		_return_flag(taken)   # the flag rule off: the capture only scores, and the flag goes back to its pool
		return
	if not flag_capture_knocks_out or enemy_sides(by).size() < 2:
		_declare_win(by)
		return
	...
```

`_return_flag` is the original's own return (FUN_0042c4d0, [document 99](99-worked-example-the-flag-leftovers-and-the-pad-clearing)): the pool's target comes back if it has one left, else the flag moves to a random candidate tile.

## The time limit and the tie

`step()` checks the clock once a tick, after the vehicles and the death sequences:

```gdscript
func _check_time_limit() -> void:
	if time_limit_ticks <= 0 or sudden_death or match_finished or sim_tick < time_limit_ticks:
		return
	var top := _top_side()
	if top >= 0:
		_declare_win(top)
	elif String(pack.scoring.get("tie", "sudden_death")) == "draw":
		_end_without_winner()
	else:
		sudden_death = true
		time_up.emit()
```

`_top_side()` is the single side still playing (not knocked out) with the most points, or -1 when two or more share the top. A draw ends the match the way running out of vehicles does (`_end_without_winner`: `winner_idx` -1 with two or more players).

![The time limit: a leader wins, a tie goes to a draw or sudden death](images/190-time-limit-tie.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TD
    A[sim_tick reaches time_limit_ticks] --> B{one side leads?}
    B -- yes --> W[that side wins]
    B -- no --> C{scoring tie}
    C -- draw --> D[match ends drawn]
    C -- sudden_death --> E[sudden_death = true, play on]
    E --> F[next point or lost point]
    F --> G{one side leads?}
    G -- yes --> W
    G -- no --> F
```

</details>

## The HUD and the results

The plain HUD (`PlaceholderHud`, the engine's default) adds one line at the top centre when `scoring_shown()` (a score or time limit is on): each side's points, then the clock or sudden death. Ticks round up to whole seconds:

```gdscript
static func score_line(controller: MatchController) -> String:
	var t := scores_text(controller, "score_line")
	if controller.sudden_death:
		t += text(controller.pack, "score_sudden_death")
	elif controller.time_limit_ticks > 0:
		var secs := (controller.time_left_ticks() * 2 + 124) / 125   # ticks to whole seconds, rounded up (62.5 a second)
		t += text(controller.pack, "score_clock", {"clock": "%d:%02d" % [secs / 60, secs % 60]})
	return t
```

The engine has no separate results screen; the end-of-match banner is it. With a score or time rule on, the banner lists each side's points above the winner (or "DRAW"). A win by points says `win_banner_points` ("TAN WINS") instead of `win_banner` ("TAN WINS - flag captured").

Every word is a `ui/strings.json` key with a neutral default, so a pack can reword it:

| Key | Default |
|---|---|
| `score_side` | `{side} {points}` (side = its colour id, capitalised) |
| `score_line` / `results_scores` | `{scores}` (every side's `score_side`) |
| `score_clock` | `   {clock}` |
| `score_sudden_death` | `   SUDDEN DEATH` |
| `win_banner_points` | `{side} WINS` |
| `draw_banner` | `DRAW` |

A pack with its own HUD panels can read the same values: `side_scores`, `time_left_ticks()`, `sudden_death`, and the `score_changed` and `time_up` signals.

## The mod tool

- **Map tab, "This map's rules":** a check box "Win by bringing a flag home", "Score limit (0 = off)" and "Time limit, minutes (0 = off)". They write the level's `rules`; a value at its default is removed, so an untouched level keeps no `rules` key.
- **World tab, "Scoring":** the `rules/scoring.json` table with its five keys and their defaults, edited like the other world tables ([document 186](186-mod-tool-8-sounds-and-the-world)).
- **Check:** a map with every rule off gets a warning: the match plays the flag rule.

## A harness fix found on the way

The new check replays a computer-vs-computer match from its input words. On a level with flag targets it disagreed at tick 1, in `_coastal_chains`: a cache of tile shapes, compiled the first time anything asks. In the recorded match the computer players' aim asked; in the replay, where the words come from the log and no brain runs, nothing did. The cache is not state, so `SimHash` now skips it (`SKIP_VARS["MatchController"]`). This matters for netplay: computer players run on the host only ([document 188](188-mod-tool-10-the-netplay-test-game)), so without the fix every other peer would have reported a desync.

## How it was checked

- `tests/score_rules_check.gd` (engine), on the synthetic fixture given two flag targets a side and a mine explosion:
  - no scoring file: the defaults; a file's key replaces its default;
  - a level with no rules: the flag alone, no score line, a capture wins (and counts 5);
  - a level's `rules` set the three rules (2 minutes = 7500 ticks); every rule off: the flag stands;
  - score limit alone: a capture scores 5, the flag goes home, the match goes on; a kill through the real loss path scores for the side that last hit it and reaches the limit;
  - a death with nobody to credit, and one by the own side, lose a point;
  - a mine's kill scores for the side that laid it;
  - an enemy target scores 1, the own one nothing;
  - time limit alone: the leader wins on the last tick; the HUD line reads "Tan 2   Green 1   0:02";
  - a tie: sudden death, the HUD says so, and a lost point decides it; with `"tie": "draw"` the match ends drawn;
  - the rules together: a capture wins first with all three on; a score limit wins with the flag on; time up before the score limit, the leader wins;
  - `side_scores`, `sudden_death` and `time_limit_ticks` are SimHash parts, and a point changes the hash;
  - through the determinism harness: a computer-vs-computer match with flag off, 5 points and a 600-tick limit, recorded and replayed from its words, agrees tick for tick, the points and the clock included; it runs to its time limit and side 0 wins.
- The whole engine suite and the openfire suite (Return Fire's own checks on the original's levels) pass.

## Not in this stage

- **The host's settings** ([#148](https://github.com/alexdia25/openfire/issues/148)): the side-pick screen will set the three rules per match and clear `rules_from_level`. Until then a match takes the level's rules, or code sets them, as the check does.
- **Kill credit for a turret's or Drone's own shells** goes to the turret's side, the side that owns it. A neutral home's turrets sleep, so they credit nobody.
- **Who killed whom** is not kept beyond the side: no per-player score.

## Where the code is (today)

| What | Where |
|---|---|
| The rules, points, clock, sudden death | `addons/openfire_engine/game/match_controller.gd`: `_rules_from_level`, `add_score`, `_top_side`, `_check_time_limit`, `_score_death`, `scoring_shown`, `time_left_ticks` |
| Kill and target credit | `match_controller.gd` `_apply_shell_hits`, `_damage_tile`, `_detonate_mine`, `_update_boxes`, the pool loop in `_damage_tile_fx`; `game/vehicle.gd` `last_hit_side` |
| Captures with the flag off | `match_controller.gd` `_capture` |
| The scoring table | `game/pack.gd` `scoring`, `score_points`; `editor/world_format.gd`; `editor/workspace.gd` |
| A level's rules | `game/level_data.gd` `rules`; `editor/map_view_panel.gd` `_set_rule`; `editor/validator.gd` |
| HUD and results | `game/placeholder_hud.gd` `score_line`, `scores_text`, `show_win`, `show_lost` |
| The harness fix | `game/sim/sim_hash.gd` `SKIP_VARS` |
| Check | `addons/openfire_engine/tests/score_rules_check.gd` |
