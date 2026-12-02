# 194. Mod tool 16: the game's recorded match on Linux, Windows and the web (S7.8, issue #142)

**Question:** the engine's CI replays one match on its synthetic test pack on Linux, Windows and in a browser, and every tick's state hash agrees ([document 178](178-deterministic-sim-23-determinism-in-ci)). Netplay will run openfire-nettest ([document 192](192-mod-tool-14-the-games-repo)), not the test pack: its pack, its map, its vehicles and the host settings of a real four-side match. Does that game give the same hashes everywhere too, and how does every push to the game keep proving it (issue [#142](https://github.com/alexdia25/openfire/issues/142); tracking [#143](https://github.com/alexdia25/openfire/issues/143))?

**The mod tool series:** S7 builds the mod tool into a toolset that makes a whole game by hand ([document 179](179-mod-tool-1-the-test-game-audit) is the audit, [document 180](180-mod-tool-2-the-s7-plan) the plan). Documents [188](188-mod-tool-10-the-netplay-test-game) to [193](193-mod-tool-15-no-original-asset-in-the-build) are S7.8's design, engine pieces, the game's repo and its asset check. This document is **the game's recorded match**, the last of S7.8's three issues. There is nothing to trace: it adds no simulation code.

## Glossary

| Term | Meaning |
|---|---|
| **input log**, **state hash**, **recording**, **replay** | As in [document 178](178-deterministic-sim-23-determinism-in-ci): the match's setup and every player's input word per tick (`InputLog`); a 64-bit digest of every simulated value after a tick (`SimHash`); a match played once by computer players; a fresh match fed the recording's words. |
| **`MatchSetup`** | What the side-pick screen sets up for a match ([document 191](191-mod-tool-13-the-side-pick-screen)): the rows and their sides, the rules and the host settings. `apply` hands them to a `MatchController`. |
| **feature tag** | A name an export carries (`custom_features`). A project setting written `name.tag` replaces `name` in an export with that tag. |

## The answer, up front

1. **The match is a real one,** set up as a host would: `MatchSetup` with a computer row on each of MAP01's four sides (skill `normal`), and the flag, a score limit of 10 and a one-minute time limit all on, with knock-outs on. It runs 4000 ticks. In the recording, the four vehicles drive (between 372 and 2475 ticks moving each), about 1500 shell-ticks fly, and the time rule ends the match: side 3 wins with 4 points.
2. **The game's own check,** `tests/match_check.gd`, plays it, replays its log in the same process and in a second Godot process, and compares all 4000 hashes. It runs with the game's other checks (`tools/run_checks.sh`), about 40 seconds.
3. **The browser replay is the game's own export** with another main scene: the **Replay** web preset carries the feature tag `replay`, and `project.godot`'s `run/main_scene.replay` makes `tests/recorded_match/match_web.tscn` its main scene. The page hands the hashes to the engine's `tools/ci/web_replay.mjs` in headless Chromium, as in [document 178](178-deterministic-sim-23-determinism-in-ci). The game's own Web preset is unchanged.
4. **CI** (`.github/workflows/web.yml`) now has five jobs: **build** (Linux: checks, web export, asset check, then the recording and a fresh-process replay), **windows** (the match check, and the Linux log replayed), **replay** (the browser), **compare** (every platform's hashes against the recording) and **publish**. Pages gets the build only after the compare passes.
5. **What the map lacks, the match lacks.** The placeholder map has no turrets, soldiers, Drones or mines, so neither does the match. The engine's own recording ([document 178](178-deterministic-sim-23-determinism-in-ci)) covers soldiers and the computer players; when the user's map has world objects, the game's match covers them with no change to the check, since it plays whatever MAP01 holds.

**Checked:** locally on Windows, the recording, the replay in the same process, the replay in a second process and the replay in a browser (Chromium, from the Replay export) agree on all 4000 ticks. So does CI: the Linux recording, its Linux, Windows and browser replays, and the Windows desktop's recording all agree on all 4000 ticks.

## The jobs

![The build job records the match on Linux and passes its log to the Windows and browser replays; every hash file goes to the compare job; Pages publishes after it](images/194-match-ci-jobs.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  B["build (Linux)<br/>checks, web export, asset check<br/>record 4000 ticks<br/>replay in a new process"] --> W["windows<br/>match check<br/>replay the Linux log"]
  B --> R["replay<br/>Replay web export<br/>the Linux log in headless Chromium"]
  B --> C["compare<br/>linux, windows, web<br/>against recorded.txt"]
  W --> C
  R --> C
  C --> P["publish<br/>GitHub Pages"]
```

</details>

| Job | Runner | What it does | What it passes on |
|---|---|---|---|
| `build` | ubuntu-latest | The game's checks (`match_check` among them), the web export and its asset check ([document 193](193-mod-tool-15-no-original-asset-in-the-build)), then `match_check.gd -- --record` and `-- --child` on the log | `recording`: `match_log.json`, `recorded.txt`, `linux.txt`; the Pages artifact |
| `windows` | windows-latest | `match_check` (record and replay on Windows), then `-- --child` on the Linux log | `windows`: `windows.txt` |
| `replay` | ubuntu-latest | `tools/replay_export.sh` on the Linux log, then `web_replay.mjs` in Playwright's Chromium | `web`: `web.txt` |
| `compare` | ubuntu-latest | Each hash file against `recorded.txt`, line by line | fails on the first difference |
| `publish` | ubuntu-latest | On a push to `main`, after `build` and `compare`: the Pages deploy | the link |

Each job fetches the private engine with the deploy key ([document 192](192-mod-tool-14-the-games-repo)); that step moved into `tools/ci/fetch_engine.sh`, since three jobs now need it.

## The match

The match is set up the way a host sets one up on the side-pick screen, so the recording covers the path a real match takes (`MatchSetup.apply`: the sides, the computer rows, the rules, the host settings), not a hand-built one.

```gdscript
# openfire-nettest/tests/recorded_match/recorded_match.gd
static func match_setup(pack: Pack) -> MatchSetup:
	var lv := LevelData.new()
	lv.load_from(pack.level_dir(LEVEL))
	var ms := MatchSetup.new()
	ms.rows = []
	ms.choose_level(lv, LEVEL)
	for side in MatchSetup.level_sides(lv):
		ms.add_computer(SKILL)
		ms.rows[-1]["side"] = side
	ms.rule_flag = true
	ms.score_limit = SCORE_LIMIT
	ms.time_limit_minutes = TIME_LIMIT_MINUTES
	ms.flag_capture_knocks_out = true
	return ms


static func new_match(pack: Pack, parent: Node, replay: InputLog, ticks: int) -> Array:
	seed(SEED)
	var level := LevelData.new()
	level.load_from(pack.level_dir(LEVEL))
	var root := Node2D.new()
	parent.add_child(root)
	var mc := MatchController.new()
	match_setup(pack).apply(mc)
	mc.match_seed = int(replay.setup.get("match_seed", -1)) if replay != null else SEED   # the seed travels with the words, as in a handshake
	root.add_child(mc)
	mc.setup(pack, level, pack.pack_dir, root)
	var ilog := InputLog.attach(mc, replay)
	ilog.setup.merge({"level": LEVEL, "ai_skill": SKILL, "seed": SEED, "ticks": ticks})
	return [mc, ilog]
```

The skill is `normal`, not the pack's default `easy`: easy computers mostly wander ([document 192](192-mod-tool-14-the-games-repo)), and a recording should be full of driving, aiming and shooting. The pack loads as the game loads it (`ModLoader.load_game_pack`), so the recording uses exactly the game's tables.

## The check proves a real match

A replay that agrees on a match where nothing happens proves little, so the check first proves the match is busy. Then it compares replays.

```gdscript
# openfire-nettest/tests/match_check.gd: after the recording
	_check(mc.slots.size() == 4 and mc.sides_in_play == [0, 1, 2, 3], "four computer players, one on each side (%s)" % [mc.sides_in_play])
	_check(mc.rule_flag and mc.score_limit == RM.SCORE_LIMIT and mc.time_limit_ticks == RM.TIME_LIMIT_MINUTES * MatchController.TICKS_PER_MINUTE,
		"the flag, score and time rules are all on")
	_check(moving.all(func(n): return n > 100), "every computer player drove (ticks moving: %s)" % [moving])
	_check(shots > 0, "shells flew (%d shell-ticks)" % shots)
	if _ticks >= RM.TICKS:
		_check(mc.match_finished, "a rule ended the match")
```

The movement count is tick by tick: a vehicle that is destroyed starts again at its home, so comparing only where it began and where it ended can miss a vehicle that drove all match.

## The browser replay

`project.godot` gets one line. Only an export with the `replay` tag sees it:

```ini
run/main_scene="res://addons/openfire_engine/game/game_flow.tscn"
run/main_scene.replay="res://tests/recorded_match/match_web.tscn"
```

The Replay preset (`export_presets.cfg`) has `custom_features="replay"`, keeps `tests/` (the game's Web preset leaves it out), and includes the log the CI copies in as `tests/recorded_match/match_log.json`. The export plugin puts the game's pack in, as for the game. The scene replays the log and hands the hashes to the page:

```gdscript
# openfire-nettest/tests/recorded_match/match_web.gd
func _ready() -> void:
	await get_tree().process_frame   # one frame first, so the page's canvas is up and the console shows the start
	var t0 := Time.get_ticks_msec()
	var pack := RM.load_pack()
	var ilog := InputLog.load_from(LOG)
	if pack == null or ilog == null:
		_finish("", "the game's pack or %s did not load" % LOG)
		return
	var ticks := int(ilog.setup.get("ticks", RM.TICKS))
	var m := RM.new_match(pack, self, ilog, ticks)
	var out := RM.hashes(m[0], ticks)
	print("match_web: replayed %d ticks in %d ms: %s" % [out.size(), Time.get_ticks_msec() - t0, RM.summary(m[0])])
	RM.dispose(m)
	_finish("\n".join(out), "")
```

Replaying 4000 ticks of four vehicles took about 12.5 seconds in Chromium on the desktop, about the same as the desktop's own run.

## How it was checked

| Check | Result |
|---|---|
| `tests/match_check.gd`, Windows desktop | The match is busy (all four drove: 759, 1408, 372 and 2475 ticks moving; 1535 shell-ticks; the time rule ended it, side 3 won 4 points to 2, 2 and 0); a replay in the same process and one in a second process agree on all 4000 ticks |
| The Replay export in the desktop's Chromium (the app's browser pane), from a Windows recording | All 4000 hashes equal the recording's |
| nettest CI, Linux recording, Windows and headless-Chromium replays | Run [a199427](https://github.com/alexdia25/openfire-nettest/commit/a199427): all five jobs pass; the fresh Linux process, the Windows runner and headless Chromium agree with the Linux recording on all 4000 ticks (the browser took 20 seconds). The Linux recording is also hash for hash the one made on the Windows desktop |

## Where the code is (today)

| What | Where |
|---|---|
| The match, shared by the desktop and the browser | openfire-nettest `tests/recorded_match/recorded_match.gd` |
| The check, and the record and replay modes | `tests/match_check.gd` |
| The browser replay | `tests/recorded_match/match_web.gd`, `match_web.tscn`; the Replay preset in `export_presets.cfg`; `run/main_scene.replay` in `project.godot`; `tools/replay_export.sh` |
| The workflow | `.github/workflows/web.yml`, `tools/ci/fetch_engine.sh` |
| What the browser replay reuses from the engine | `tools/ci/install_godot.sh`, `tools/ci/web_replay.mjs` ([document 178](178-deterministic-sim-23-determinism-in-ci)) |

**S7.8 is done** (#140, #141, #142). **Next:** netplay (Phase 5): the plan of [document 188](188-mod-tool-10-the-netplay-test-game), rollback from the start. #142's update says Phase 5 extends this workflow with a rollback replay: delayed inputs and mispredictions must give the same hashes as the straight run.
