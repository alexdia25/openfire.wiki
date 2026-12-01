# 189. Mod tool 11: up to four sides (S7.8, issue #146)

**Question:** Return Fire has exactly two sides: one home, flag, target pool and colour each, and the rule "the other side" is `side ^ 1` everywhere. The netplay test game ([document 188](188-mod-tool-10-the-netplay-test-game)) needs 2-4 players on up to four sides, with teammates sharing a side. What does the engine need so a match can have up to four sides, with teammates, neutral homes, a choice of flag rule and of friendly fire, while Return Fire plays exactly as before (issue [#146](https://github.com/alexdia25/openfire/issues/146); tracking [#143](https://github.com/alexdia25/openfire/issues/143))?

**The mod tool series:** S7 builds the mod tool into a toolset that makes a whole game by hand ([document 179](179-mod-tool-1-the-test-game-audit) is the audit, [document 180](180-mod-tool-2-the-s7-plan) the plan, documents [181](181-mod-tool-3-the-engine-names-no-game) to [187](187-mod-tool-9-the-front-end-and-hud) are stages S7.1 to S7.7). [Document 188](188-mod-tool-10-the-netplay-test-game) is the design of S7.8's game. This document is the **first of S7.8's three engine pieces**: up to four sides. The other two are the score and time limit rules ([#147](https://github.com/alexdia25/openfire/issues/147)) and the side-pick screen ([#148](https://github.com/alexdia25/openfire/issues/148)).

The decisions below are the user's, made on 2026-12-01 and recorded on [#146](https://github.com/alexdia25/openfire/issues/146).

## Glossary

| Term | Meaning |
|---|---|
| **side** | One party of a match: a home (a spawn point on a home pad), a target pool whose last target drops its flag, a colour. An integer 0-3; Return Fire's are 0 (tan) and 1 (green). |
| **player** | One slot of the match (`PlayerSlot`): a person or a computer player, with its own vehicle, stock and view. `PlayerSlot.index` is the player's number, `PlayerSlot.side` the side it plays. |
| **teammates** | Two players on one side. They share the side's home, its one pad and its flag. |
| **picks** | `MatchController.side_of_player`: the side each person plays, in player order, as the side-pick screen ([#148](https://github.com/alexdia25/openfire/issues/148)) will set it. Empty = the original's rule. |
| **sides in play** | The sides in the match. With picks: the sides picked. Without: 0 and 1 and any side the level has a home for. |
| **neutral home** | A home no one picked (picks only): no flag pool, its turrets sleep. |
| **knocked out** | With the knockout rule, a side whose flag was captured: its players are out, its flag is gone. |
| **pool id** | A target pool's key in `level.json` `candidate_pools`: "a" holds side 0's flag, "b" side 1's, "c" side 2's, "d" side 3's. |

## The answer, up front

1. **A side is an integer everywhere** (step 1). Vehicles, shells and wrecks carry `team: int`; colours come from the level's `side_colours`, else `LevelData.DEFAULT_SIDE_COLOURS` (tan, green, red, blue). No engine code names "tan" or "green" as a side any more.
2. **Teammates share a side** (step 2). Players are numbered by their place in the match; each plays a side. Teammates share one home and **one pad, taking turns**: while one teammate's pit is open (docking, choosing, rising), the other cannot dock and waits to rise. Their **stock** is each player's own, or with `side_shares_stock` (a host setting) one stock per side.
3. **Up to four homes** (step 3). Pools "a" to "d" hold the flags of sides 0 to 3. "The other side" (`side ^ 1`) becomes `other_side(side)`: the next side still playing, round the end. The compass and the computer players head for the **nearest** enemy flag.
4. **Empty homes are neutral** (picks only): a home nobody picked has no flag pool and its turrets never wake. Without picks (Return Fire), every side plays, as before; a one-player level's enemy side has no home but still plays.
5. **The flag rule with three or four sides** is a host setting, `flag_capture_knocks_out`. Off (the default): the first capture wins, as in the original. On: a capture **knocks the captured side out** (its flag goes, flags its vehicles carry drop where they are, its players go into the out sequence), and the match goes on until one side is left. With two sides a capture always wins.
6. **Friendly fire** is a host setting, `friendly_fire`, **off by default**: a player's shells and missiles pass through a teammate's vehicle. A stray vehicle of the same side (no player's) is still hit, as in the original.
7. **The map editor, radar and colours** (step 4): the editor offers sides 1-4 for homes, flag places and decorations, shows a colour picker per side the map has, and draws flag places per side; a map has up to four players. The radar draws the flag and Drone blips of sides 3 and 4 in their colour.
8. **Return Fire is unchanged**: every new rule applies only with picks or teammates, and the original's two sides give the same answers as `side ^ 1`. The engine and openfire suites pass unchanged.

## Teammates and the shared pad

The original has one player per side, so "the player's pad" and "the side's pad" are the same thing. With teammates they are not: two vehicles can try to sink into one pit. The user's rule: one pad, take turns. The port checks whether a teammate holds the pit:

```gdscript
# game/match_controller.gd (port)
func _pad_taken(ps: PlayerSlot) -> bool:
	for o in slots:
		if o != ps and o.side == ps.side and o.vehicle != null and (o.pad_open or o.pad_rising or o.dock_state != 0):
			return true
	return false
```

`can_dock` answers false while `_pad_taken`, and the rise after a choice waits (`if ps.select_anim.finished and not _pad_taken(ps)`). Only the open pit counts. A teammate parked on the closed pad does not hold it: waiting for that teammate to move would deadlock against a teammate waiting there to dock.

With `side_shares_stock`, teammates reference the first teammate's `stock` array, so a vehicle one takes is gone for the other (`_share_side_stock`).

## Four homes and "the other side"

The original's "other side" is an XOR, for example in the Jeep's compass, FUN_0040d990, which reads the other player's flag at `0x48c7b8[p ^ 1]` ([document 71](71-worked-example-jeep-compass-and-announcer)). The port keeps the meaning for any number of sides:

```gdscript
# game/match_controller.gd (port)
func other_side(side: int) -> int:
	if sides_in_play.is_empty():
		return side ^ 1
	var alive := enemy_sides(side)
	if alive.is_empty():
		return side
	for s in alive:
		if s > side:
			return s
	return alive[0]
```

With sides 0 and 1 this is `side ^ 1`. With three sides it goes round: 0 → 1 → 2 → 0, skipping neutral and knocked-out sides. It decides which side sends a Drone at a camping vehicle and which pool the computer player attacks.

Flags are found through the pool ids (`LevelData.pool_id_of(side)` and `side_of_pool(id)`), not `"a" if side == 0 else "b"`. The compass (FUN_0040d990: the other pool's flag while not carrying it, else home) now targets the nearest enemy flag:

```gdscript
# game/match_controller.gd (port)
func enemy_flag_for(v: Vehicle) -> FlagMarker:
	var best: FlagMarker = null
	var best_d := 0x7fffffff
	for s in _enemy_flag_sides(v.player_index()):
		var f: FlagMarker = flags.get(s)
		if f == null:
			continue
		if f.carrier == v:
			return f
		var d := Projectile.distance_fx(v.pos_fx, f.pos_fx)
		if d < best_d:
			best_d = d
			best = f
	return best
```

The distance is the sim's own whole-unit 16.16 distance, so the choice is deterministic. The flag action (FUN_00432e40: own pool first, then the other) tries the own side's flag first, then every enemy side's in side order.

## Neutral homes

With picks, the sides in play are the sides picked. If only one side was picked, the computer takes the next side, because a match needs two. The other homes are neutral:

```gdscript
# game/match_controller.gd (port), _setup_target_pools
		var owner := LevelData.side_of_pool(pool_id)
		if owner >= 0 and not sides_in_play.is_empty() and not sides_in_play.has(owner):
			continue   # PORT FEATURE (#146): a neutral home's pool has no target and its flag never appears
```

and in `_wake_turrets`, `if not sides_in_play.is_empty() and not side_alive(side): continue`. A neutral side's buildings still stand and can be shot (they are tiles), but nothing defends them and they carry no flag.

Without picks, sides 0 and 1 are always in play. This matters for Return Fire's one-player levels: the enemy side has no home there, but its turrets and its flag pool are the whole level.

## The flag rule: first capture or knockout

The original ends the match on a capture in two places. The Jeep stands on its own home pad carrying the other pool's flag (FUN_0040d990 → FUN_004225d0), or the other team's flag lies by the open pad (the lift's update FUN_0042ec50 → FUN_0040b370, [document 99](99-worked-example-the-flag-leftovers-and-the-pad-clearing)). Both now call one function:

```gdscript
# game/match_controller.gd (port)
func _capture(by: int, taken: int) -> void:
	if match_finished:
		return
	if not flag_capture_knocks_out or enemy_sides(by).size() < 2:
		_declare_win(by)
		return
	_knock_out_side(taken)
	if enemy_sides(by).is_empty():
		_declare_win(by)
```

A knocked-out side (`_knock_out_side`):

- its flag object goes;
- any flag its vehicles carry is dropped where it is;
- its players go to death phase 6, the original's out sequence ([document 140](140-worked-example-the-two-player-rules)): the black view, the crossed grid with phase 7, the last picture held with phase 8;
- its vehicles stop in the pit under the pad.

If every person is then out and only computer players remain, the match ends as the original's "everybody out" does (`_end_people_out`). `death_outcome`'s "can someone else still win" ignores knocked-out sides.

## Friendly fire

The original has no teammates, so a shell from a vehicle hits any vehicle it meets except its shooter. The port adds one test at the shell's vehicle hits:

```gdscript
# game/match_controller.gd (port), shell_hits_fx
		for o in _vehicles_in_cell(t, shooter):
			if not friendly_fire and _teammates(shooter, o):
				continue   # PORT FEATURE (#146): a teammate's shot passes through (the original has no teammates)
```

`_teammates(a, b)` is true only for two **players'** vehicles on one side. A stray vehicle on the shooter's side (the computer player check `ai_combat_check` places one) is still hit, as the original would. Explosions (mines) have no owner and hurt every vehicle they reach.

## The map editor, the radar and colours

| Where | Change |
|---|---|
| `LevelData` | `DEFAULT_SIDE_COLOURS` is tan, green, red, blue. A level that names no colours keeps the original's two (`side_colours`), and `side_colour(side)` falls back to the default for any side past them, so a two-colour map still draws sides 3 and 4 in red and blue. `POOL_IDS`, `pool_id_of`, `side_of_pool`. |
| Map tab | "for side 1-4" for homes, flag places and decorations; a "Show sides as" picker per side the map has (two, or more once it has a home or flag place of side 3 or 4); flag places drawn and labelled per side; Players 1-4 in the rules and New map. |
| Validator | each side up to the map's players needs a home and a flag place (pool by `pool_id_of`). |
| Radar and level preview | `LevelPreview.side_col` draws a side's blip from the original's two-entry palette for sides 0 and 1 in original colours, else in the side's colour; decorations of sides 3 and 4 in their colour. |
| Death skull | the helmet is `other_side`'s colour. |

A side's home pad is the pack's tile with `"side": n` (`Pack.home_pad_art`); the engine already read any side there. A game with four sides gives its pack four pad tiles.

## How it was checked

- `tests/shared_side_check.gd` (engine): two people on side 0 and a computer player on side 1. They share a home; a teammate cannot dock while the other's pit is open, and waits to rise until it closes. A shared stock spends for both. Without picks, the original's two slots.
- `tests/four_sides_check.gd` (engine), on the synthetic fixture given two more homes and four pools:
  - pools a-d map to sides 0-3; sides 3 and 4 default to red and blue, and the radar draws them so;
  - without picks every home plays; with picks 0 and 2, sides 1 and 3 are neutral (no pool, not alive), and `other_side` skips them;
  - a computer player on a picked side 2 (`ai_players`) comes out of its pad and drives;
  - with three sides, `other_side` goes round, the nearest enemy flag is the target, a carried one first, and the first capture wins;
  - with the knockout rule, a capture knocks side 1 out (flag gone, carried flag dropped, player out and parked), the match goes on, the out sequence reaches phase 8, and the last capture wins;
  - friendly fire off: an enemy is hit, a teammate passed through; on: both are hit.
- The whole engine suite and the openfire suite (Return Fire's own checks, among them `flag_pad_check`, `drone_pack_check` and `turret_pack_check` on the original's levels) pass unchanged.

## Not in this stage

- **The side-pick screen** ([#148](https://github.com/alexdia25/openfire/issues/148)) sets `side_of_player`, the computer players and the host settings. Until then they are set in code, as the checks do.
- **Score and time limits** ([#147](https://github.com/alexdia25/openfire/issues/147)).
- **More than two views on one machine.** Document 188 allows up to two players per machine, so split screen stays at two views. Players on other machines arrive with netplay (Phase 5).
- **The skull's colour** is `other_side`'s, not the killer's side. With three or four sides that can be the wrong side's helmet; the killer is not recorded yet.

## Where the code is (today)

| What | Where |
|---|---|
| Sides in play, `other_side`, `enemy_sides`, `side_alive`, the host settings | `addons/openfire_engine/game/match_controller.gd`, top of the class |
| Picks, neutral homes, computer players filling sides | `match_controller.gd` `_spawn_vehicle_and_enemies` |
| The shared pad and stock | `match_controller.gd` `_pad_taken`, `_share_side_stock`, `can_dock` |
| Flags: pools, compass, capture, knockout | `match_controller.gd` `_spawn_flag`, `_return_flag`, `enemy_flag_for`, `_check_capture`, `_capture`, `_knock_out_side`, `_pad_clear`, `flag_action` |
| Friendly fire | `match_controller.gd` `shell_hits_fx`, `_teammates` |
| Pool ids and default colours | `addons/openfire_engine/game/level_data.gd` |
| Radar colours | `game/level_preview.gd` `side_col`, `game/radar_view.gd` |
| Map editor | `addons/openfire_engine/editor/map_view_panel.gd`, `editor/workspace.gd`, `editor/validator.gd` |
| Checks | `addons/openfire_engine/tests/shared_side_check.gd`, `tests/four_sides_check.gd` |
