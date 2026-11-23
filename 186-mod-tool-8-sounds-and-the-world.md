# 186. Mod tool 8: sounds and the world (stage S7.6)

**Question:** after S7.5 a game made with the mod tool has its own art, maps and vehicles, but it is silent, and its soldiers, gun turrets, drone, flag, computer players and controls can only be changed by editing JSON files by hand. What does the mod tool need so the user can give every sound the game plays a sound of their own, add music, and set the world objects and rules, all without the Godot editor (issues [#137](https://github.com/alexdia25/openfire/issues/137) and [#138](https://github.com/alexdia25/openfire/issues/138); tracking issue [#143](https://github.com/alexdia25/openfire/issues/143))?

**The mod tool series:** stage S7 builds the mod tool into a toolset that makes a whole game by hand. It began as the last stage of the [deterministic simulation plan](155-design-a-deterministic-fixed-point-simulation) (whose stages S0 to S6 are documents [156](156-deterministic-sim-1-the-harness) to [178](178-deterministic-sim-23-determinism-in-ci)), because netplay is tested on a game made with the tool, but the work is the mod tool's. S7 began with the audit ([document 179](179-mod-tool-1-the-test-game-audit)) and the plan for the rest of S7 ([document 180](180-mod-tool-2-the-s7-plan)). [Document 181](181-mod-tool-3-the-engine-names-no-game) is S7.1, [document 182](182-mod-tool-4-drawing-art) is S7.2, [document 183](183-mod-tool-5-tiles-and-maps) is S7.3, [document 184](184-mod-tool-6-vehicles-and-weapons) is S7.4 and [document 185](185-mod-tool-7-the-vehicle-assembler) is S7.5. This document is **S7.6, sounds, world objects and rules**.

The sound tables are the ones the port already plays Return Fire's sounds and music from (documents [82](82-worked-example-the-sound-engine-and-cue-table), [98](98-worked-example-the-music), [101](101-worked-example-the-victory-jingles-and-what-follows-the-ribbon) and [117](117-worked-example-the-sound-mixer-and-where-every-sound-comes-from)); the world tables are the ones its gun turrets, Drone, soldiers, flag, edge guard, wreckage and skull screen read (documents [114](114-worked-example-the-gun-turrets) to [116](116-worked-example-the-infantry-and-their-grenades), [65](65-worked-example-the-flag-object), [135](135-worked-example-two-player-endings-the-skulls-icons-and-the-per-player-block), and their 16.16 versions [166](166-deterministic-sim-11-mines-gates-flags-and-the-edge-guard) to [170](170-deterministic-sim-15-wrecks-and-debris)), the computer players' skill levels and handicaps (documents [149](149-computer-players-7-skill-levels-and-the-computers-half) and [153](153-computer-players-11-the-handicap)) and the controls (documents [137](137-worked-example-the-controls-keys-joysticks-and-the-config-program) and [141](141-worked-example-the-player-selector-and-the-controls-screen)). This stage adds two tabs that write those tables, and changes the game only where it read a table in a way a mod could not change (music and jingles) or could only play WAV files (sound cues). The mod tool is the port's own: there is no decompiled code to quote, only the port's.

## Glossary

| Term | Meaning |
|---|---|
| **cue** | A sound's name, such as `Boom` or `GateMove`. The game plays a cue; `audio/audio.json` says which file and how loud, how important (priority), in which category. |
| **engine cue** | A cue the engine's own code plays by name (a gate opening, a shot hitting a vehicle). There are 38. |
| **data cue** | A cue a pack's data names: a projectile type's `sound`, a vehicle's `events.on_create.sound` or engine loop, a weapon module's sound parameter, the drone's loop. |
| **silent** | A cue with no entry, or no file: the game plays nothing there and never fails. |
| **missing** | A cue whose entry names a file no layer has. |
| **import** | Reading a WAV, Ogg Vorbis or MP3 file from anywhere on disk into the mod. Nothing is written until Save. |
| **music line** | A list of track numbers the game plays one after another (`music.json` `lines`). |
| **jingle tier** | One of the win jingles; `tier_by_levl` picks the tier for each level. |
| **world table** | One of the eleven files the World tab edits (soldiers, turrets ... controls). |
| **key** | A top-level entry of a world table, such as the turret's `range`. A key's value is edited whole. |
| **row** | An entry of the AI tables and the controls: a whole skill level, handicap or control set. A skill level or handicap row overlays the row below knob by knob. |

## The answer, up front

1. **A Sounds tab** (after Maps) lists every cue the game can play: the engine's 38 and every cue the pack's data names, each marked *silent*, *file missing* or set, with what plays it. Pick a cue, **import** a WAV, OGG or MP3 for it, **play** it, and set its category, priority, level, pitch and flags. *No sound* makes it silent on purpose; *New cue* makes a cue of the mod's own for a projectile or module to name.
2. The same tab edits the **music tracks** (import a file per track number), the **music lines** (which tracks play, in order), and the **win jingles** (a file per tier, the tier for each level).
3. **A World tab** (after Sounds) edits eleven tables: soldiers, gun turrets, the drone, the map-edge guard, flying wreckage, the capture flag, the death screen's icons, the computer's skill levels and handicaps, the default controls and the Controls screen. Each table lists **every key the engine reads**, with its meaning and its default, even keys no layer sets yet, so a game of the user's own can start from nothing.
4. Each key shows **where its value comes from**: this mod, the layer below (and which), built into the engine, or the engine's default. A number is typed; a word or a tick box is typed or ticked; anything bigger is edited as JSON. The notes a layer keeps beside a value (`_` keys) are shown, not edited.
5. Every edit is **one undo step** of `ModWorkspace`, live in the pack at once; Save writes only what the mod sets, and only the sound files its entries name.
6. **Validate** lists silent cues (one warning), cues whose file is missing (errors), sound files that cannot be played, sprite ids in a world table that do not exist, cues in a world table with no sound, and keys the engine does not read (a warning: a game of the user's own may read them). A finding opens its tab on the cue or key.

![How sounds and world tables are edited: the Sounds tab and the World tab call ModWorkspace, one undo step each; imported files are held in the workspace until Save; the pack resolves each cue and track to the layer that has its file; the game's SoundManager, MusicManager and win ribbon, and the world objects, read the same tables](images/186-tabs.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  S["Sounds tab<br/>pick a cue, Import, Play,<br/>priority, level, No sound,<br/>tracks, lines, jingles"] --> WS["ModWorkspace<br/>set_entry, set_entries, remove_entry<br/>one undo step each"]
  W["World tab<br/>pick a table and a key,<br/>type a number or JSON,<br/>Add, Remove, Revert"] --> WS
  S --> I["import_audio<br/>the file's bytes held<br/>under a free name"]
  I --> SV["Save<br/>writes audio.json, music.json ...<br/>and only the files an entry names"]
  WS --> SV
  WS --> P["the live Pack<br/>audio, music, jingles,<br/>infantry, turret ... ai_profiles"]
  P --> R["resolve_audio_files,<br/>resolve_music_files<br/>each file from the layer that has it"]
  R --> G1["SoundManager, MusicManager,<br/>win ribbon"]
  P --> G2["soldiers, turrets, drone,<br/>edge guard, debris, flag,<br/>computer players, controls"]
```

</details>

## Step 1: which cues there are

The Sounds tab cannot list only the cues the pack has: a cue no layer gives a sound to is exactly the one the user needs to see. So the engine now says which cues its own code plays, in a table with what plays each one:

```gdscript
# engine game/sound_cues.gd
const ENGINE := {
	"Ding": "a vehicle takes a flag, brings one home, or is in a zone that sounds it",
	"GateMove": "a gate starts to open (and once when a gate is placed)",
	...
}
```

*Translation:* each cue the engine's code plays by a name written in the code is a line here. The names are the original game's, kept so its pack needs no table of its own. A cue the code starts to play without a line here fails `sound_editing_check`, which scans the engine's source for every play call with a name in it.

The data's cues are found by walking the pack: projectile types, vehicles' creation sounds and engine loops, every weapon module parameter of type `sound`, and the drone's loop (`SoundCues.used`). A cue's state is then:

```gdscript
# engine game/sound_cues.gd
static func status(pack: Pack, cue: String, found := Callable()) -> String:
	var e: Dictionary = pack.get_sound(cue)
	if e.is_empty() or String(e.get("file", "")) == "":
		return "silent"
	var ok: bool = found.call(cue) if found.is_valid() else FileAccess.file_exists(pack.get_sound_path(cue))
	return "ok" if ok else "missing"
```

*Translation:* no entry, or an entry with no file, is silent; an entry whose file is nowhere is missing. The mod tool passes its own `found`, which also counts files imported but not saved yet.

## Step 2: importing a sound

A sound is made elsewhere (recorded, or made in a sound program); the tool imports it. Godot reads WAV, Ogg Vorbis and MP3 from bytes with no import step, so the file is checked by loading it, and held:

```gdscript
# engine editor/workspace.gd
func import_audio(src_path: String, folder: String, hint: String) -> String:
	var ext := src_path.get_extension().to_lower()
	if not ext in AudioFiles.IMPORTABLE:
		return ""
	var bytes := FileAccess.get_file_as_bytes(src_path)
	if AudioFiles.load_bytes(bytes, ext) == null:
		return ""
	var file := audio_file_name(folder, hint, ext)
	_pending_audio[folder.path_join(file)] = bytes
	return file
```

*Translation:* a file that cannot be played is refused at once. One that can is kept in memory under a name no layer, the mod or another import uses (the cue's name, then `_2`, `_3` ...), and the tab sets the cue's entry to that name as one undo step. Play plays it from memory. Save writes it into the mod's `audio/` (or `music/`) only if an entry still names it, so an import that was undone leaves nothing behind.

The game's `SoundManager` used to load cues with `AudioStreamWAV.load_from_file`; it now goes through `AudioFiles.load_stream`, so an OGG or MP3 cue plays (and an engine loop in either format loops whole).

## Step 3: a cue from below, retuned

A mod that only changes a cue's priority or level keeps its file from the layer below. The pack used to look for a cue's file only in the folder of the layer that gave the entry, so the retuned cue would have gone silent. Now each cue's folder is resolved down the layers:

```gdscript
# engine game/pack.gd
func resolve_audio_files() -> void:
	for cue in audio:
		var e: Variant = audio[cue]
		if not (e is Dictionary):
			continue
		var file := String(e.get("file", ""))
		var own := String(e.get("_dir", pack_dir.path_join("audio")))
		e["_dir"] = own
		if file == "" or FileAccess.file_exists(own.path_join(file)):
			continue
		var from := layers.find(own.get_base_dir())
		if from < 0:
			from = layers.size() - 1
		for i in range(from - 1, -1, -1):
			if FileAccess.file_exists(layers[i].path_join("audio").path_join(file)):
				e["_dir"] = layers[i].path_join("audio")
				break
```

*Translation:* a cue's file is looked for first in the layer that set the cue, then in each layer below it, top down. `_dir` is a key the pack stamps when it loads; the workspace strips it (and the music's `dir` and the jingles' `dir` and `layer`) before writing, so it never reaches a mod's file.

## Step 4: music and jingles in the pack

`MusicManager` and the win ribbon each read their JSON from the top layer that had the file, so a mod could not change one track without copying the whole table, and the mod tool had nothing to edit. Both tables are now loaded by `Pack` like the other tables (each layer's `tracks`, `lines`, `tiers` and `tier_by_levl` replace the ones below), and each track's and tier's folder is the top layer that has its file (`resolve_music_files`):

```gdscript
# engine game/music_manager.gd
	# the pack's music table (Pack.music: each layer's "tracks" and "lines" replace the ones below; each track's dir resolved)
	return pack.music.duplicate(true) if pack.music.get("tracks") is Array else {}
```

The Sounds tab's three other lists edit them: **Music tracks** (a number and a file, imported like a cue), **Music lines** (the track numbers, in order, and the track it ends on), **Win jingles** (a file per tier, the tier for each level).

![The Sounds tab on the engine's test pack: the list of cues with their state (silent ones in orange), the selected Zap cue imported from a code-made tone, its file, what plays it, its category, priority, level, pitch and flags, and Import, Play, Stop, No sound and Revert](images/186-sounds-tab.png)

## Step 5: what the world tables hold

The world tables had no list of their keys: each object's code reads what it needs, with a fallback in the code. So the tab would show only the keys some layer happened to set, and a game made from nothing would not know a key existed. `WorldFormat` lists every top-level key the engine reads, with its default (the code's own fallback, converted to the file's units) and what it does:

```gdscript
# engine editor/world_format.gd
	"edge_guard": {
		"frames": [[], "A sprite id per animation frame"],
		...
		"hunt_ticks": [240, "Ticks a vehicle stays off the map before it comes"],
		"aim_ticks": [180, "Ticks it aims before it fires"],
		...
	},
```

*Translation:* the map-edge guard reads `hunt_ticks`; if no layer sets it, it waits 240 ticks. As with the cues, `world_editing_check` scans the engine's source for every key the world objects read and fails on one with no line here (it finds 70).

The AI tables and the controls are rows, not keys: a skill level is a row of knobs (`reaction_ticks`, `aim_error_deg` ...). Their knobs are the built-in rows' own (`AIProfile.BUILT_IN`, `AIHandicap.BUILT_IN`), and a row a mod sets **overlays** the row below knob by knob, as the game reads it, so a mod can make *hard* react faster by setting one knob.

## Step 6: the World tab

Pick a table; its keys are listed, with ones the mod sets in blue, ones no layer sets greyed and marked *(not set)*, and keys no engine code reads marked *(the engine does not read it)*. Pick a key: its meaning and default, where its value comes from, the layer's notes, and a field for its value:

```gdscript
# engine editor/world_panel.gd
func origin_text() -> String:
	var t := table_name()
	if ws.mod_table(t).has(_key):
		return "Set by this mod." if ws.mod_table(t)[_key] != null else "Removed by this mod: the engine's default is used."
	var layer := ws.entry_layer(t, _key)
	if layer != "":
		return "From the layer below: %s (a change here makes the mod's own copy)." % layer.get_file()
	if WorldFormat.built_in(t).has(_key):
		return "Built into the engine."
	return "No layer sets it: the engine uses its default."
```

A number, a word and a tick box have their own fields; a list or an object is edited as JSON, checked as it is typed (bad JSON is refused with the parser's message, and nothing is written). **Add** makes a key of the mod's own, **Remove** writes the removal (the engine's default is used), **Revert** drops the mod's value.

![The World tab on the engine's test pack: the table picker on Gun turrets, its keys listed (range in blue, set by this mod), and the selected range: "How far it fires. Default: 192.0", "Set by this mod.", and its value 160](images/186-world-tab.png)

![The World tab on Computer skill levels: the built-in rows easy, normal and hard, the selected row's knobs listed with their defaults, "Built into the engine.", and the row as JSON](images/186-world-ai.png)

## Step 7: the checks Validate adds

```gdscript
# engine editor/validator.gd
static func check_world(ws: ModWorkspace) -> Array[Dictionary]:
	var out: Array[Dictionary] = []
	for t in WorldFormat.TABLES:
		var table := String(t[0])
		var known := WorldFormat.keys(table)
		for key in ws.mod_table(table):
			var v: Variant = ws.mod_table(table)[key]
			if v == null or String(key).begins_with("_"):
				continue
			for p in WorldFormat.check_value(ws.pack, String(key), v):
				out.append({"level": p[0], "message": "%s %s: %s" % [t[1], key, p[1]], "sprite_id": "", "world_table": table, "world_key": String(key)})
			if not WorldFormat.is_rows(table) and not known.has(key):
				out.append({"level": "warning", "message": "%s %s: the engine does not read this key (a game of your own may)" % [t[1], key], "sprite_id": "",
					"world_table": table, "world_key": String(key)})
	return out
```

*Translation:* for every key the mod sets, every string under a key whose name says it holds sprites (`sprites`, `frames`, `cross` ...) must be a sprite the pack has, and every `cue` must have a sound. `check_sounds` adds one warning listing the silent cues, an error for each of the mod's cues whose file is missing, and an error for a music or jingle file that cannot be played. A finding opens the Sounds tab on its cue, or the World tab on its table and key.

## The checks

**Engine, `tests/sound_editing_check.gd`** (44 checks, on the engine's synthetic test pack, with tones the test makes in code): the source scan finds 36 cue names in play calls, every one in `SoundCues.ENGINE`; Boom set, Ding missing, GateMove silent; a projectile type's sound listed with what plays it; Validate's one silent-cues warning; a file imported as `Zap.wav`, held until the save, a second import named apart, Zap played from memory, nothing on disk; a Boom retuned by the mod still finding `boom.wav` in the base; music tracks and a jingle tier from imports, written without the runtime keys; saved (only the files an entry names), opened again, `SoundManager` loading both cues; every step undone. Then the tab: the list's states, an import for GateMove, Play, the priority field, No sound, Revert, New cue, adding and removing a track, a line, a jingle tier per level, the silent-cues finding opening the tab.

**Engine, `tests/world_editing_check.gd`** (34 checks): the source scan finds the 70 keys the world objects read, every one in `WorldFormat`; soldiers and gun turrets given to the fixture through the workspace, one undo step each; the turret's range set to 160; one knob of *hard*, and a new level *brutal*; a controls set; Validate on a sprite that does not exist and a key the engine does not read; saved and read back. Then a match on that data: a building shot to one hit point releases 15 soldiers, turrets of the other side wake 36 times and fire 98 shots in 600 ticks, and two runs from the same seed hash the same every tick. Every step undone. Then the tab: a number field, a JSON field, bad JSON refused, a value from below with its layer's note, a built-in skill level, Add, the list's marks, a finding opening the tab on its key, Remove, Revert.

**Suites:** see the closing comment on [#143](https://github.com/alexdia25/openfire/issues/143) for the run that went with this document.

## Try it

Open the mod tool on your S7.3 game (with the vehicles of S7.4 and S7.5).

1. **Sounds** tab: the cue list shows what plays each cue. Pick one marked *silent*, *Import...* a sound you made (WAV, OGG or MP3), *Play* it, and set its priority and level. Leave one silent on purpose.
2. *Music tracks*: add a track from a file of yours; *Music lines*: put its number in a line. *Win jingles*: give a tier a file.
3. **World** tab: *Gun turrets*, set `range` and `cooldown_ticks`; *Soldiers*, give `buildings` a tile of yours; *Computer skill levels*, make *hard* faster with one knob.
4. **Validate**: the silent cue you left is listed; click it to land on it.
5. Save. Place soldiers' buildings and turret tiles on your map (Maps tab) and play it against the computer.

## Changed from the plan

- Import takes **MP3** too (Godot reads it from bytes like WAV and OGG).
- Music and jingles moved into `Pack` (they were read straight from the top layer's file), so a mod can change part of them and the tool has a table to edit.
- The world tables are edited **key by key**, each value whole, rather than as typed forms per field: the eleven tables hold over 100 keys, many of them nested (a turret's tiles, the drone's flight), and the listed keys with defaults and the JSON check gave every key an editor now. Typed forms for the nested ones can follow if the try-out wants them.

## Not done here

- `ai/profiles.json`'s top-level `default` and `order` (which level a new game picks, and the order of the list) are not shown; only the rows are. They stay JSON for now.
- A vehicle's engine loop cue is listed and can be given a sound like any cue, but the vehicle's loop settings (`sounds.engine_loop`) stay in the Vehicles tab's JSON.
- Sounds are imported, not recorded or cut: trimming or a volume envelope is done in a sound program.

## Where the code is

- Engine `game/sound_cues.gd` (new): `ENGINE`, `all`, `used`, `status`.
- Engine `game/audio_files.gd`: `load_bytes`, `IMPORTABLE`.
- Engine `game/pack.gd`: `music`, `jingles`, `resolve_music_files`, `resolve_audio_files`, `music_dir_of`.
- Engine `game/sound_manager.gd`, `game/music_manager.gd`, `game/win_ribbon.gd`: read the pack's tables; any audio format.
- Engine `editor/workspace.gd`: the sound tables, `MERGE_ROWS`, `RUNTIME_KEYS`, `import_audio`, `audio_file_name`, `cue_stream`, `music_stream`, `cue_file_found`, `_save_audio`, `entry_layer`.
- Engine `editor/sounds_panel.gd` (new): the Sounds tab. Engine `editor/world_format.gd` and `editor/world_panel.gd` (new): the World tab. Engine `editor/editor_main.gd`: the tabs, `RF_EDITOR_SOUND`, `RF_EDITOR_WORLD`.
- Engine `editor/validator.gd`: `check_sounds`, `check_world`.
- Engine `tests/sound_editing_check.gd`, `tests/world_editing_check.gd`.
- openfire `docs/EDITOR_PLAN.md`.

**Next: S7.7, the front end and HUD ([#139](https://github.com/alexdia25/openfire/issues/139)), after the user's try-out.**
