# 179. Mod tool 1: the test game audit (stage S7, first step)

> **Update ([document 180](180-mod-tool-2-the-s7-plan)):** the plan for the rest of S7 regroups the five stages below into eight: an art stage (S7.2) comes before maps, so the user can draw every picture the game needs, and the vehicle assembler, which builds a vehicle from 2D faces, is a stage of its own (S7.5). The stage numbers below are the audit's; [document 180](180-mod-tool-2-the-s7-plan) has the current ones.

**Question:** S6 is done: the simulation gives the same state on Linux, Windows and in a browser ([document 178](178-deterministic-sim-23-determinism-in-ci)). Before netplay is built, [document 155](155-design-a-deterministic-fixed-point-simulation)'s S7 asks for a game with no copyrighted assets, designed and shipped with the modding tools alone, to be the netplay test bed, so test builds can be handed out freely. What does it take today to make such a game, and what is missing (issue [#133](https://github.com/alexdia25/openfire/issues/133))?

**The mod tool series:** stage S7 builds the mod tool into a toolset that makes a whole game by hand. It began as the last stage of the [deterministic simulation plan](155-design-a-deterministic-fixed-point-simulation) (whose stages S0 to S6 are documents [156](156-deterministic-sim-1-the-harness) to [178](178-deterministic-sim-23-determinism-in-ci)), because netplay is tested on a game made with the tool, but the work is the mod tool's. This document is the first step of **S7**, the audit its plan asks for: "list every gap as an issue under one tracking issue". The tracking issue is [#143](https://github.com/alexdia25/openfire/issues/143).

Nothing here is traced from the original: S7 is engine and editor work, and the test game holds nothing of Return Fire's.

## Glossary

| Term | Meaning |
|---|---|
| **standalone project** | A pack with no `base_pack`: nothing of another game underneath it ([document 106](106-worked-example-standalone-projects-with-no-base-content)). The mod tool's **New game...** makes one. |
| **pack table** | One JSON file of a pack (`terrain/tileset.json`, `vehicles/roster.json`, ...): what `Pack` (engine `game/pack.gd`) reads. A table that is missing draws or does nothing; it is not an error. |
| **synthetic test pack** | `tests/fixtures/synthetic_pack.gd` in the engine: a tiny standalone pack the engine's tests generate (flat-colour 8 x 8 sprites, three vehicles, two 16 x 16 levels), released as CC0. |
| **mod tool** | The engine's editor, `editor/editor_main.tscn` (EDITOR_PLAN.md, phases E0 to E6). E0 and part of E1 are built. |

## The answer, up front

1. **The runtime is ready.** A game made of nothing but the engine and the synthetic test pack, with no Return Fire file anywhere, boots to its title, walks the menus, lists its levels in the multiplayer level select and plays a level, with no error in the log.
2. **The tool is not.** The engine reads about forty pack tables. The mod tool writes four: the manifest, the sprites (frames and pivots), the team pairs and masks, and the team colours. Every tile type, map, vehicle, weapon, sound, world object and front-end screen of a new game is hand-written JSON today.
3. **The engine still names Return Fire** in two places a new game would see: the placeholder HUD's objective and control text, and a pack table called `projectiles/jeep_missile.json`.
4. **Shipping is designed but untried.** The engine's `docs/STARTING_A_GAME.md` describes a game repo and its export, but no game repo uses the engine yet, no export plugin for a pack exists, and there is no check that a build holds no original asset.
5. **Nine issues and a tracking issue.** [#143](https://github.com/alexdia25/openfire/issues/143) tracks S7 in five stages: the engine (S7.1), maps (S7.2), vehicles (S7.3), the rest of the content (S7.4), the game and its build (S7.5). Three of the gaps were already open as the editor's phases E2 to E4 ([#3](https://github.com/alexdia25/openfire/issues/3), [#4](https://github.com/alexdia25/openfire/issues/4), [#5](https://github.com/alexdia25/openfire/issues/5)).
6. **One decision is the user's:** which game. Invasive Species, the planned original game, or a smaller game made only to test netplay.

## Step 1: does the runtime run a game that is not Return Fire?

The engine's tests already prove the match runs on the synthetic test pack. They do not prove the whole game does: the title, the menus, the level select and the in-level views are tested only in openfire, on Return Fire's pack. So the audit made a throwaway Godot project as `docs/STARTING_A_GAME.md` describes one: the engine mounted at `addons/openfire_engine/`, `run/main_scene` set to the engine's `game/game_flow.tscn`, `openfire/packs/base_pack` pointing at the synthetic test pack written into `packs/fixture_base`. No file of `original_pc` was anywhere in it.

A script pressed the first button of each screen and took a screenshot. With no `ui/menus.json`, `ui/skin.json` or `hud/` tables, the engine draws its plain default front end, titled from the manifest's `title`:

![The plain default title screen: the word FIXTURE and a Start button](images/179-test-pack-title.png)

Start leads to Campaign / Multiplayer / Settings. The Campaign level list is empty, correctly: it lists one-player levels, and both of the test pack's levels have a spawn point for each side. Multiplayer lists both, with their size and player count, and the colour choice per player:

![The multiplayer level select listing 01 - First Light and 02 - Second Wind, 16 x 16, 2 players](images/179-test-pack-level-select.png)

A level (`RF_DEBUG_SCREENSHOT`, which boots into the first level) draws the tile, the vehicle and the HUD:

![A level of the test pack: plain brown ground, the tank-shaped test vehicle, and the placeholder HUD's Return Fire text](images/179-test-pack-level.png)

The log of all three runs holds no `ERROR` and no `SCRIPT ERROR`. What the screenshot shows is the one runtime gap: the placeholder HUD tells the player to "destroy the enemy building (a Tank's shells; shoot the ruin too)", and its controls line names the MSV, the Jeep and the Heli. The test pack has a tank, a buggy and a copter.

## Step 2: what a game is made of, and what the tool writes

Every table `Pack` reads, grouped by what it is for. "Tool" is what the mod tool can write today.

| Area | Pack tables | Tool | Issue |
|---|---|---|---|
| Manifest | `pack.json` | yes (New game..., the top bar) | |
| Sprites | `sprites/sprites.json` + the frame PNGs | yes (import, replace, pivots) | |
| Team art and colours | `sprites/team_sets.json`, `teams/colours.json` | yes | |
| Tile types | `terrain/tileset.json`, `water.json`, `coastal_shapes.json`, `coastal_damage.json`, `gates.json`, `decorations.json` (the types), `home_pad.json` | no | [#135](https://github.com/alexdia25/openfire/issues/135) |
| Maps | `levels/<id>/level.json` (spawns, target pools, decorations, rules), `art.bin` (the tile grid), `preview.png`, `level.override.json` | no (read-only viewer) | [#3](https://github.com/alexdia25/openfire/issues/3) |
| Vehicles | `vehicles/roster.json`, `vehicles/<id>/vehicle.json` (stats, shape, drive, aim, water, flags, wreck, camera, render) | no (preview and module list, read-only) | [#4](https://github.com/alexdia25/openfire/issues/4), [#5](https://github.com/alexdia25/openfire/issues/5) |
| Weapons | the weapon slots of `vehicle.json`, `vehicles/projectile_types.json`, `effects/explosions.json`, `effects/mine.json`, `projectiles/jeep_missile.json` | no | [#136](https://github.com/alexdia25/openfire/issues/136) |
| Sound | `audio/audio.json` + WAVs, `music/music.json`, `jingles.json` + tracks | no | [#137](https://github.com/alexdia25/openfire/issues/137) |
| World objects and rules | `world/infantry.json`, `enemies/turret.json`, `enemies/drone.json`, `world/edge_guard.json`, `world/debris.json`, `markers/flag.json`, `ui/death_skull.json`, `ai/profiles.json`, `ai/handicaps.json`, `input/controls.json` | no | [#138](https://github.com/alexdia25/openfire/issues/138) |
| Front end and HUD | `ui/menus.json`, `ui/skin.json`, `ui/progression.json`, `hud/panels.json`, `hud/selector.json`, `hud/radar.json`, the title and banner PNGs | no | [#139](https://github.com/alexdia25/openfire/issues/139) |

The synthetic test pack shows how little a playable game needs: one tile type, a roster, three vehicle definitions, the home pad's art, two levels. It was written by a script, not the tool. Even that minimum has no weapon (`"slots": []`), so its vehicles cannot shoot: a test game for netplay needs at least one weapon, a projectile type and an explosion, all hand-written today.

## Step 3: what shipping needs

[Document 155](155-design-a-deterministic-fixed-point-simulation)'s S7 asks for three more things after the content:

- **Its own build** ([#140](https://github.com/alexdia25/openfire/issues/140)). `docs/STARTING_A_GAME.md` describes the game's repo (the engine as a submodule) and its export: an `EditorExportPlugin` that adds the pack's files, which are plain data a preset's filters do not pick up. No game repo exists yet and the plugin is not written. The determinism workflow ([document 178](178-deterministic-sim-23-determinism-in-ci)) already installs Godot's export templates and exports a web build, so the same steps can build the game.
- **A check that it holds no original asset** ([#141](https://github.com/alexdia25/openfire/issues/141)). Hash every file of the export against every file of `packs/original_pc` and the asset registry, plus a decoded-pixel comparison for images, so a re-encoded copy is caught too. CI has no original files and may not publish them, so the importer writes the hash list and only the hashes are committed.
- **Its own recording in the determinism CI** ([#142](https://github.com/alexdia25/openfire/issues/142)). The same workflow as the engine's, in the game's repo, with a match on one of its real maps.

## The stages

S7 is split into five stages, the order they can be built in. Each ends with something usable:

| Stage | What | Issues | Usable result |
|---|---|---|---|
| **S7.1** | the engine names no game | [#134](https://github.com/alexdia25/openfire/issues/134) | a new game's levels show no Return Fire text |
| **S7.2** | maps | [#135](https://github.com/alexdia25/openfire/issues/135), [#3](https://github.com/alexdia25/openfire/issues/3) | define tiles, then paint and play a two-player map from nothing |
| **S7.3** | vehicles | [#4](https://github.com/alexdia25/openfire/issues/4), [#5](https://github.com/alexdia25/openfire/issues/5), [#136](https://github.com/alexdia25/openfire/issues/136) | build a vehicle that drives and shoots, with the model assembler |
| **S7.4** | the rest of the content | [#137](https://github.com/alexdia25/openfire/issues/137), [#138](https://github.com/alexdia25/openfire/issues/138), [#139](https://github.com/alexdia25/openfire/issues/139) | sounds, soldiers and turrets, a front end of the game's own |
| **S7.5** | the game | [#140](https://github.com/alexdia25/openfire/issues/140), [#141](https://github.com/alexdia25/openfire/issues/141), [#142](https://github.com/alexdia25/openfire/issues/142) | a build that can be handed out, proven free of original assets and deterministic |

S7.2 and S7.3 are the bulk: they are the editor's phases E2 to E4 (`EDITOR_PLAN.md` section 7). S7.4 can borrow the read-only-first approach of E1: show a table with its provenance before editing it.

## Known limits of this audit

- **The tool was read, not driven.** The table inventory comes from `Pack`'s loader and the tool's writer (`editor/pack_writer.gd`, `editor/workspace.gd`), not from clicking through the editor on an empty project. [Document 106](106-worked-example-standalone-projects-with-no-base-content) already checked that every panel opens on an empty standalone project.
- **The runtime was driven only through the default front end, one player per side, at 16 x 16.** The two-player split screen, the computer player on a non-Return Fire map, and map sizes other than the original's 128 x 128 (EDITOR_PLAN.md section 8 lists the 128 x 128 assumptions) are for S7.2 and S7.5 to try on a real map.

## Where the code is

- Engine `docs/STARTING_A_GAME.md`: the game repo and its export.
- Engine `game/pack.gd` `load_from`: every pack table, in the order above.
- Engine `editor/pack_writer.gd`, `editor/workspace.gd`: the four tables the tool writes.
- Engine `tests/fixtures/synthetic_pack.gd`: the minimal standalone pack.
- Engine `game/placeholder_hud.gd` `_objective_text`, the controls line: the Return Fire text ([#134](https://github.com/alexdia25/openfire/issues/134)).

**S7's audit is done. Next: S7.1, the engine names no game ([#134](https://github.com/alexdia25/openfire/issues/134)), and the user's choice of which game to build.**

**Next: [document 180](180-mod-tool-2-the-s7-plan), the plan for the rest of S7.**
