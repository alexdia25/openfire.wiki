# 192. Mod tool 14: the game's repo, openfire-nettest (S7.8, issue #140)

**Question:** S7.8's engine pieces are done (four sides, [document 189](189-mod-tool-11-up-to-four-sides); score and time limits, [document 190](190-mod-tool-12-score-and-time-limits); the side-pick screen, [document 191](191-mod-tool-13-the-side-pick-screen)). The netplay test game of [document 188](188-mod-tool-10-the-netplay-test-game) now needs its own repo: the engine as a submodule, its own pack, and a web build that CI publishes so a tester only opens a link. What does the first engine-based game repo need, and what did making it find missing in the engine (issue [#140](https://github.com/alexdia25/openfire/issues/140); tracking [#143](https://github.com/alexdia25/openfire/issues/143))?

**The mod tool series:** S7 builds the mod tool into a toolset that makes a whole game by hand ([document 179](179-mod-tool-1-the-test-game-audit) is the audit, [document 180](180-mod-tool-2-the-s7-plan) the plan). Documents [188](188-mod-tool-10-the-netplay-test-game) to [191](191-mod-tool-13-the-side-pick-screen) are S7.8's design and engine pieces. This document is **the game's repo**: the first repo of a game other than Return Fire built on the engine, following the engine's `docs/STARTING_A_GAME.md`.

## Glossary

| Term | Meaning |
|---|---|
| **openfire-nettest** | The netplay test game's repo, `alexdia25/openfire-nettest`, public. The name is the working title. |
| **the game's pack** | `packs/nettest`: everything the game is (pictures, sounds, maps, vehicles, menus), made with the mod tool. A standalone project: no pack under it. |
| **an editable base pack** | A base pack that is the game's own content, so the mod tool edits it in place. Return Fire's base pack is the opposite: original content the tool never edits. |

## The answer, up front

1. **The repo** follows `STARTING_A_GAME.md` step by step: the engine at `addons/openfire_engine` (a submodule), a `project.godot` whose main scene is the engine's front end, and the pack at `packs/nettest`, made with the mod tool's **New game...** code (`ModWorkspace.create` with no base). The pack holds only its manifest: **every picture, sound and map is the user's to make.**
2. **A new engine setting, `openfire/packs/base_pack_editable`.** Making the repo found that the mod tool refused to open the game's own pack: it protects the game's base pack, which for Return Fire is original content. A game whose base pack is its own content sets this to `true`, and the tool edits it. The default (false) keeps Return Fire's protection.
3. **An export plugin** (`addons/nettest_export`) puts every file of the pack into an export, as `STARTING_A_GAME.md` step 5 recommends. The engine's and the game's checks and tools stay out.
4. **A web preset**, single-threaded, so any static host serves it with no cross-origin headers. `tools/web_export.sh` builds it.
5. **CI** (`.github/workflows/web.yml`) runs the game's checks and the web export on every push and pull request, and publishes `main` to the repo's **GitHub Pages**.
6. **The game's own check,** `tests/pack_check.gd`: the pack is the base, standalone and loads; the mod tool may open it; the front end starts on it and reaches the title and the menu.
7. **Menus hide what has no map** (the user, 2026-12-01). A menu item leading to a level select or a side-pick screen with no map to offer is not shown. A new game with no campaign maps has no Campaign button, and its Multiplayer and Match buttons appear with its first maps.
8. **A fix to the side-pick screen:** in the plain skin, the screen's rebuild cleared its own title. It now rebuilds in a box of its own.

9. **Placeholder content, at the user's request** (see [Placeholder map and vehicles](#placeholder-map-and-vehicles)): one four-side map and two cube vehicles, so the link plays a match. They are flat-colour stand-ins for the user's own.
10. **The old placeholder HUD text is removed** from the engine (the user, 2026-12-01): see [The old HUD text is gone](#the-old-hud-text-is-gone).

**Done:** the web build on the link plays a four-side match, which meets #140's web done-condition. Windows and Linux builds come later. [#141](https://github.com/alexdia25/openfire/issues/141) (no original asset in the build) and [#142](https://github.com/alexdia25/openfire/issues/142) (the recorded 4-player match in CI) come after it.

## The repo

| What | Where |
|---|---|
| The engine (a submodule, pinned to a commit) | `addons/openfire_engine/` |
| The project: main scene, base pack, editable | `project.godot` |
| The game's pack | `packs/nettest/` (`packs/.gdignore` keeps the editor from importing it) |
| Putting the pack into an export | `addons/nettest_export/plugin.gd` |
| The game's checks | `tests/pack_check.gd`, run by `tools/run_checks.sh` |
| The web build | `export_presets.cfg` ("Web"), `tools/web_export.sh` |
| CI: checks, web build, Pages | `.github/workflows/web.yml` |

The project names the engine's front end as its main scene and its pack as the base, and says the pack is its own:

```ini
; openfire-nettest/project.godot
[application]

run/main_scene="res://addons/openfire_engine/game/game_flow.tscn"
config/use_custom_user_dir=true
config/custom_user_dir_name="openfire-nettest"

[openfire]

packs/base_pack="res://packs/nettest"
packs/base_pack_editable=true
```

Its own `user://` folder keeps its settings, mods and saves apart from Return Fire's.

## The editable base pack

The mod tool refuses to open the directories `ModLoader.protected_base_dirs()` names. Until now that was always the game's base pack. For Return Fire, that is right: the base is the imported original, never edited, and changes go in a mod over it. For a game made with the tool, the base pack *is* the work, so the game says so:

```gdscript
# addons/openfire_engine/game/engine_config.gd
const BASE_PACK_EDITABLE := "openfire/packs/base_pack_editable"

static func base_pack_editable() -> bool:
	return bool(ProjectSettings.get_setting_with_override(BASE_PACK_EDITABLE)) if ProjectSettings.has_setting(BASE_PACK_EDITABLE) else false
```

```gdscript
# addons/openfire_engine/game/mod_loader.gd
static func protected_base_dirs() -> Array[String]:
	var base := base_pack_dir()
	return [base] if base != "" and not EngineConfig.base_pack_editable() else []
```

The engine's README and `STARTING_A_GAME.md` list the setting, and `STARTING_A_GAME.md`'s `project.godot` sets it.

## The export

The pack is plain data read straight from its files, never imported, so export filters cannot reach it (`packs/` has a `.gdignore`). The plugin adds each file at its own `res://` path:

```gdscript
# openfire-nettest/addons/nettest_export/plugin.gd
const PACK := "res://packs/nettest"

class _PackExport extends EditorExportPlugin:
	func _export_begin(_features: PackedStringArray, _is_debug: bool, _path: String, _flags: int) -> void:
		for f in files_under(PACK):
			add_file(f, FileAccess.get_file_as_bytes(f), false)
```

The "Web" preset excludes `tests/*`, `tools/*` and the engine's `tests/*` and `tools/*`. It has no thread support, so the page needs no cross-origin isolation (the engine's determinism replay, [document 178](178-deterministic-sim-23-determinism-in-ci), is built the same way). The export was opened in a browser: it reaches the title (the pack's title as text until the user draws a title picture), the menu, and the side-pick screen, which says "Choose a map." until a map exists.

## CI and the link

`web.yml` installs Godot and its export templates with the engine's own `tools/ci/install_godot.sh`, runs `tools/run_checks.sh`, exports, and uploads the build as the Pages artifact. On a push to `main` a second job deploys it to **https://alexdia25.github.io/openfire-nettest/** (Pages is set to build from Actions).

**The engine is private** (the user's choice, 2026-12-01): the game's CI fetches the submodule over SSH with a **read-only deploy key** on `openfire-engine`, kept in the game's `ENGINE_DEPLOY_KEY` secret. Only CI holds the private half. Pull requests from forks get no secrets, so they cannot build. The published web build still carries the engine's scripts to anyone who opens the page.

```yaml
# openfire-nettest/.github/workflows/web.yml
      - name: Fetch the engine
        env:
          KEY: ${{ secrets.ENGINE_DEPLOY_KEY }}
        run: |
          ...
          git -c url."git@github.com:alexdia25/openfire-engine.git".insteadOf=https://github.com/alexdia25/openfire-engine.git \
              -c core.sshCommand="ssh -i ~/.ssh/engine_key -o IdentitiesOnly=yes" submodule update --init --depth 1
          rm -f ~/.ssh/engine_key
```

The first green run built and published the page; the link reaches the title screen.

## Menus hide what has no map

The user asked for it while the repo was being made: a game with no campaign maps should not show a Campaign button, and the same holds for Multiplayer. `GameFlow` asks each menu item's target screen:

```gdscript
# addons/openfire_engine/game/game_flow.gd
func screen_has_maps(id: String) -> bool:
	var s: Dictionary = _menus.screens.get(id, {})
	var type := String(s.get("type", ""))
	if type != "level_select" and type != "side_pick":
		return true
	var players := int(s.get("players", 0))
	for level in pack.list_levels():
		var dir := pack.level_dir(level)
		if type == "side_pick" and LevelData.peek_sides(dir) >= 2:
			return true
		if type == "level_select" and (players == 0 or LevelData.peek_players(dir) == players):
			return true
	return false
```

and `_show_dialog` skips an item whose `{"screen": id}` has none. The level select's rule is its own list's rule (its `"players"`); the side-pick screen's is a map with two or more sides. `LevelData.peek_sides` reads the sides from the level's text, like `peek_players`, without loading the map. It counts a spawn point with no `"team"` as side 0, as `MatchSetup.level_sides` does.

Return Fire is unchanged: its campaign and two-player lists both have levels.

## Placeholder map and vehicles

The user asked for "a really simple map capable of housing 4 players", then for vehicles: "a small cube with a small rectangle coming out of the front, with the heavier vehicle being a different cube". Both were made with the mod tool's own edits (`ModWorkspace`, from one-off scripts), so the files are exactly what the tool writes. Everything is flat colour, for the user to replace:

| What | In the pack |
|---|---|
| **Crossroads** (`levels/MAP01`): 32 x 32 grass, a road cross and a road ring, four homes near the corners (sides 1-4: red, blue, yellow, purple). Rules: no flag, score limit 10, 5 minutes | `levels/MAP01/`, `terrain/tileset.json`, `teams/colours.json`, `sprites/tile/` |
| **Light**: an 8-unit cube with a thin barrel; 6 hit points, quick, fires a fast weak shell every 12 ticks. 5 per player | `vehicles/light/vehicle.json` |
| **Heavy**: a 12-unit cube, its faces marked with a dark square, with a thicker barrel; 18 hit points, slow, fires a slower shell that does 3 damage, every 40 ticks. 3 per player | `vehicles/heavy/vehicle.json` |
| The two shells (types 0 and 1) and the shell's art | `vehicles/projectile_types.json` |
| Grey bodies with a team-paint mask each, so every side's colour paints them | `sprites/veh/`, `sprites/team_sets.json` |
| The roster | `vehicles/roster.json` |

Each vehicle is the tool's blank vehicle with a new body (five faces of a box for the cube, five more for the barrel) and one `cannon` weapon whose barrel length, pivot and height match the drawn barrel:

```gdscript
# the one-off script's vehicle step (ModWorkspace calls)
ws.new_vehicle(id, vname, "", body)
var def := ws.vehicle_def(id).duplicate(true)
def["render"] = {"parts": parts}   # the cube's faces, then the barrel's
def["weapons"] = {"ammo": [999, 0], "cooldown_ticks": [cooldown, 0],
	"slots": [{"handler": "cannon", "params": {"projectile": projectile, "barrel": bl, "pivot_ahead": half, "pivot_height": bz}}]}
ws.set_vehicle(id, def, "Cube vehicle %s" % id)
ws.set_roster_stock(id, stock)
```

Two tool gaps showed up:
- No panel writes `projectile_types.json`'s `"art"` (the plain shell's sprite and its shadow), so the script wrote it directly.
- `ModWorkspace.save()` also rewrote the untouched map and tileset, with every whole number as `4.0`. Those two files were put back by hand. `LevelData.peek_sides` and `peek_players` still read such a file.

A headless four-side match on Crossroads (three computer players) ran for 3,600 ticks: the computers drove, fired, killed each other and came back from their stock, and the scores rose. In the browser the shells fly, each side's cubes show its colour, and a kill scores.

## The old HUD text is gone

The user, after playing the placeholder match: "the old hud that has a bunch of controls etc can probably be removed in general". So the engine's `PlaceholderHud` no longer draws the port's placeholder text. That was:
- the vehicle and its hit points (with "DOCK READY");
- the objective (which spoke of the flag even with the flag rule off);
- "vehicles left (placeholder display)";
- the key help;
- the frame rate.

What stays:

| Part | Shows |
|---|---|
| The traced panel | `hud/panels.json`: the vehicle, its fuel and ammunition |
| The view fade, the vehicle-choice screen, the loss skull | as before |
| The score line | only when a score or time rule is on |
| The win ribbon, the end banner, the results | at the end |

A game shows its vehicle and stock through its panel, and its keys on the Controls screen.

```gdscript
# addons/openfire_engine/game/placeholder_hud.gd: the per-frame update is the score line and the fade
func _process(_delta: float) -> void:
	if _score != null:
		_score.text = score_line(mc)
	if _fade == null:
		return
	_fade.color.a = 1.0 - ps.view_fade
	...
```

The wording keys for the objective and the key help left `DEFAULT_STRINGS`. Return Fire's own wording for them (openfire `tools/data/ui_strings.json`) was deleted. An already imported pack's `ui/strings.json` may still hold those keys; nothing reads them. Both repos' HUD checks now check that a match shows no text until it ends, apart from the score line.

## A plain vehicle panel and fairer computers

The user, next: "make a simple vehicle panel showing hp, stock, fuel, ammo", then "also the AI is way too good by default" and "the AI only goes after me if I'm alive".

**The panel.** The traced panel was a picture with bars drawn over it, and it had no hit points or stock. The engine's `HudPanel` now treats every part of a panel record as optional, and a record may add:

| Key | What it draws |
|---|---|
| `background` | a plain `[r, g, b, a]` rectangle of the panel's size, when there is no `sprite_id` picture |
| `hp` | a hit-point bar (fuel's colours and steps, from `hp_rgb` or `fuel_rgb`) |
| `stock` | `{pos, size, text}`: the vehicles of this type left, `{stock}` in the text |
| `labels` | `[{text, pos, size, rgb}]`: the pack's own words |

A `"default"` panel serves every vehicle type without its own, and bars use built-in colours when the pack has no colour tables. nettest's `hud/panels.json` is one default panel: HP, FUEL and AMMO bars and "Vehicles left: N". Ammunition went from 999 to 40 (Light) and 15 (Heavy), so the AMMO bar moves.

```gdscript
# addons/openfire_engine/game/hud_panel.gd: the hit-point bar's value
	if int(b["slot"]) == -2:
		return clampf(v.hp_fx / float(v.max_hp_fx), 0.0, 1.0) if v.max_hp_fx > 0 else 0.0
```

**Which foe a computer fights.** `AIStrategy._foe` took the player whose pad was nearest its own pad, for the whole match. With four pads, a computer could keep picking the one person and withdraw whenever that person was down. It now picks the nearest other side's player whose vehicle is out in the field. If nobody is out, it takes the nearest pad. Teammates and knocked-out sides are never foes. With the person idle in the hangar, the three computers now kill each other.

```gdscript
# addons/openfire_engine/game/ai/ai_strategy.gd
	for s in mc.slots:
		if s == ps or s.side == ps.side or mc.sides_out.has(s.side):
			continue
		...
		if AIBrain._is_up(s):
			var d := from.distance_to(s.vehicle.position)
```

**Skill.** nettest's `ai/profiles.json` makes `easy` the default. It also slows easy down (reaction 70 ticks, aim error 14 degrees, sight 260 px) and slows normal down (35 ticks, 7 degrees, 340 px). The engine's built-in levels, which Return Fire uses, are unchanged.

**No roll off the pad.** The user: "the player moves forward automatically a bit on match start". That is Return Fire's traced start handler: the ground drive's `start_roll_ticks` (default 15, document 173) forces the forward key for 15 ticks after the rise. nettest's two vehicles set `drive.params.start_roll_ticks` to 0, so they rise and stand still. The engine's default stays Return Fire's.

**No stutter.** The user: "the player looks very stuttery as it moves". The vehicle is drawn between ticks (TickDraw, document 157), but the camera rig moved only in whole ticks. On a 60 Hz screen, with 62.5 ticks a second, every 24th frame ran two camera ticks at once. So the view jumped double, and the smoothly drawn vehicle lurched against it. `CameraRig` now keeps its state from before its last `tick()`, and `PlayerView._apply_rig` draws between that state and the current one (`draw_centre`, `draw_tilt_deg`, `draw_eye_distance`), across the whole ticks that `tick()` covered. The rig's own numbers and the original's traced easing are unchanged. Measured headless at a fixed 60 fps while driving straight: the camera's per-frame step went from 1.38 with a 2.76 jump every 24 frames to a steady 1.42-1.45 (mean deviation 0.11 to 0.01). Engine f82401e.

The user then: "easy is still too hard to avoid". nettest's easy is now reaction 110 ticks, aim error 25 degrees, sight 200 px, fires without checking its line, and searches at random. Normal is 45 ticks, 10 degrees, 300 px.

Checked: engine `hud_panel_plain_check` (new) and all engine checks; openfire's checks, where `hud_bar_colour_check` caught a colour fallback that replaced Return Fire's ammunition colours, fixed in engine a96e558; nettest `pack_check`; the panel seen on the live link.

## How it was checked

- `tests/pack_check.gd` (the game): the base pack is `res://packs/nettest`, standalone, with id `nettest`, and loads; the mod tool opens it; the front end starts on it, on the title screen, and shows the menu.
- `tests/engine_config_check.gd` (engine): with `base_pack_editable` the base pack is no longer protected and the tool opens it; off again, it is refused.
- `tests/side_pick_check.gd` (engine):
  - `peek_sides` counts four homes;
  - on the fixture, which has only two-player maps, the main menu shows Multiplayer and Match and hides Campaign;
  - on a pack with no maps it shows only Settings;
  - the side-pick screen's title survives a rebuild.
- The whole engine suite and the openfire suite pass.
- The web export was opened in the built-in browser (title, menu, Match screen; after the menu change, a menu with only Settings).
- CI: the game's check passes, the web build is published, and the Pages link reaches the title screen.

## Where the code is (today)

| What | Where |
|---|---|
| The setting | engine `game/engine_config.gd` `BASE_PACK_EDITABLE`, `game/mod_loader.gd` `protected_base_dirs` |
| Hiding a menu item with no map | engine `game/game_flow.gd` `screen_has_maps`, `_show_dialog`; `game/level_data.gd` `peek_sides` |
| The game's repo | `alexdia25/openfire-nettest`: see [The repo](#the-repo) |

**Next:** the user replaces the placeholder content with their own, made with the mod tool. [#141](https://github.com/alexdia25/openfire/issues/141) is done ([document 193](193-mod-tool-15-no-original-asset-in-the-build)); then [#142](https://github.com/alexdia25/openfire/issues/142).
