# 181. Mod tool 3: the engine names no game (stage S7.1)

**Question:** the S7 audit ([document 179](179-mod-tool-1-the-test-game-audit)) ran the engine's synthetic test pack as a game. That game has a tank, a buggy and a copter, but its HUD told the player to "destroy the enemy building (a Tank's shells...)" and to "drive the Jeep onto the flag", and its key help named the MSV, the Jeep and the Heli. One of the engine's pack tables was also called `projectiles/jeep_missile.json`. How does the engine get every word it shows the player and the tool user from the pack, so that a game made with the toolset never shows a Return Fire word, while Return Fire keeps its own wording (issue [#134](https://github.com/alexdia25/openfire/issues/134), tracking issue [#143](https://github.com/alexdia25/openfire/issues/143))?

**The mod tool series:** stage S7 builds the mod tool into a toolset that makes a whole game by hand. It began as the last stage of the [deterministic simulation plan](155-design-a-deterministic-fixed-point-simulation) (whose stages S0 to S6 are documents [156](156-deterministic-sim-1-the-harness) to [178](178-deterministic-sim-23-determinism-in-ci)), because netplay is tested on a game made with the tool, but the work is the mod tool's. S7 began with the audit, [document 179](179-mod-tool-1-the-test-game-audit), and the plan for the rest of S7, [document 180](180-mod-tool-2-the-s7-plan). This document is **S7.1**, the first of S7's eight stages.

Nothing in this stage is traced from the original: the HUD it changes is the port's own placeholder, and the words it moves are the port's.

## Glossary

| Term | Meaning |
|---|---|
| **placeholder HUD** | `PlaceholderHud` (engine `game/placeholder_hud.gd`): the port's plain labels over the traced panel. The vehicle and its hit points, the objective, the vehicles left, the key help, and the banner when the match ends. None of its text is an original message. |
| **`ui/strings.json`** | A new pack table: the placeholder HUD's words by key. A pack layer's keys replace the layers below, key by key. With no table, the engine's own neutral wording shows. |
| **placeholder** | A `{name}` in a string that the HUD fills in: `{carrier}`, `{drive}`, `{a}`, `{left}` and so on. |
| **flag carrier** | A vehicle whose definition has `flags.carries_flag` true: the one that picks up and captures the flag (`Vehicle.carries_flags()`). In Return Fire, the Jeep. |
| **binding set** | The keys and joystick inputs of one player (`PlayerControls`, [document 137](137-worked-example-the-controls-keys-joysticks-and-the-config-program)): the player's own set from the Controls screen, else the pack's `input/controls.json`, else the engine's `PlayerControls.DEFAULTS`. |
| **code-only** | A game name that appears only in comments or in identifiers the player and the tool user never see. Allowed: the engine's comments cite the traced original. |

## The answer, up front

1. **Every word on the in-level HUD now comes from the pack.** Vehicle names come from the definitions (`name`). "The vehicle that carries the flag" is every definition with `flags.carries_flag`. Key names come from the player's binding set. The rest of the wording comes from `ui/strings.json`, over neutral engine defaults ("Objective: destroy the enemy targets, then take the flag").
2. **Return Fire keeps its wording** through its own `ui/strings.json`, which the importer writes from `tools/data/ui_strings.json`. Its strings use the same placeholders, so even Return Fire's "Only a Jeep can carry it" takes "Jeep" from the Jeep's definition.
3. **`projectiles/jeep_missile.json` is now `projectiles/lobbed_missile.json`** and `Pack.jeep_missile_data` is `Pack.lobbed_missile_data`, named after what the table is: the art of the `lobbed_missile` weapon's shot. **This is a pack-format change: re-import Return Fire's pack.**
4. **The mod tool's own text is neutral too.** The map viewer lists the roster's vehicles by their names (it printed "Tank, Jeep, MSV, Heli"), the Assets tab says "side 1 / side 2" (it said "tan / green"), and the vehicle modules' help text no longer names the Jeep, the Tank or the MSV.
5. **Two names are left for later stages, on purpose:** the sound cue ids `Heli` and `HeliClick`, which the engine's code emits. They are pack keys today and become the Sounds tab's cue list in S7.6 ([#137](https://github.com/alexdia25/openfire/issues/137)). Every other match in the engine is code-only.
6. **A new engine check**, `tests/hud_strings_check.gd`, builds every HUD string on the synthetic pack and fails on any name the pack does not have. A new openfire check, `tools/tests/hud_strings_pack_check.gd`, holds Return Fire's wording.

![Where each part of a HUD string comes from: the template from ui/strings.json or the engine default, the vehicle names from the definitions, the carrier from flags.carries_flag, the keys from the binding set](images/181-hud-words.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  T["the template<br/>ui/strings.json key,<br/>else the engine default"] --> F["PlaceholderHud.text<br/>String.format"]
  N["vehicle definitions<br/>name"] --> C["{carrier}<br/>flags.carries_flag"]
  K["the binding set<br/>Controls screen,<br/>input/controls.json"] --> KV["{drive} {a} {b} {c} {turn}<br/>key_label, group_label"]
  L["the level<br/>side_colours, pools"] --> LV["{side} {left} {n}"]
  C --> F
  KV --> F
  LV --> F
  F --> H["the objective, the key help,<br/>the win banner"]
```

</details>

## Step 1: the engine's words, and where a pack replaces them

The placeholder HUD built its text from string literals. Now a table of keys holds the engine's wording, and one function looks a key up in the pack first. Engine `game/placeholder_hud.gd`:

```gdscript
const DEFAULT_STRINGS := {
	"objective_targets": "Objective: destroy the enemy targets, then take the flag{left}",
	"objective_targets_left": "   [{n} to go]",
	"objective_carrying": "Objective: bring the flag back to your base",
	"objective_need_carrier": "Objective: the flag is out. Only the {carrier} can carry it: return to your base and switch vehicles",
	"objective_take_flag": "Objective: drive the {carrier} onto the flag",
	"controls_one_player": "{drive} drive   A {a}: fire   B {b}, C {c}: the vehicle's other buttons   {turn}: turret / bank   dock: stand still on your pad + a button; in the grid: {drive}, A choose, B/C map",
	"controls_two_player": "player {player}: {drive} drive, {buttons} buttons, {turn} turret / bank",
	"win_banner": "{side} WINS  -  flag captured",
}


## The HUD string `key`: the pack's ui/strings.json entry, else the engine's default, with `values` filled in.
static func text(pack: Pack, key: String, values: Dictionary = {}) -> String:
	var t := String(pack.ui_strings.get(key, DEFAULT_STRINGS.get(key, ""))) if pack != null else String(DEFAULT_STRINGS.get(key, ""))
	return t.format(values)
```

*Translation:* each string the HUD shows has a key. `text` takes the pack's string for that key if the pack has one, else the engine's, and fills in the `{placeholders}` with Godot's own `String.format`. The engine's wording names no vehicle: it says "the enemy targets", "your base", and "the {carrier}".

`Pack` reads the table like the other `ui/` tables, a layer's keys over the layers below (engine `game/pack.gd`):

```gdscript
## ui/strings.json: the in-level HUD's words by key (PlaceholderHud.DEFAULT_STRINGS lists the keys and their {placeholders}); a layer's keys
## replace the layers below. {} = the engine's neutral wording.
var ui_strings: Dictionary = {}
...
	_overlay(ui_strings, _layer_doc(dir, "ui/strings.json"))
```

So a mod of Return Fire can change one line ("objective_take_flag") and keep the rest of Return Fire's wording.

## Step 2: the objective names the pack's own vehicles

The objective used to say "drive the Jeep onto the flag" and "Only a Jeep can carry it". Both now name the vehicles whose definitions carry the flag:

```gdscript
## The names of the vehicle types that carry the flag (definitions with flags.carries_flag), " or " between them; "flag carrier" when none does.
static func carrier_names(pack: Pack) -> String:
	var names := []
	for t in pack.vehicle_order.size():
		if bool(pack.vehicle_value(t, "flags.carries_flag", false)):
			names.append(String(pack.vehicle_value(t, "name", pack.vehicle_order[t])).capitalize())
	return " or ".join(names) if not names.is_empty() else "flag carrier"
```

```gdscript
## What the player of vehicle `v` is to do next, in the pack's wording (ui/strings.json over DEFAULT_STRINGS).
static func objective_text(controller: MatchController, v: Vehicle) -> String:
	var pack := controller.pack
	var flag: FlagMarker = controller.flags.get(1)
	if flag == null:
		var left := _targets_left(controller, v)
		return text(pack, "objective_targets", {"left": text(pack, "objective_targets_left", {"n": left}) if left > 0 else ""})
	if flag.carrier == v:
		return text(pack, "objective_carrying")
	if not v.carries_flags():
		return text(pack, "objective_need_carrier", {"carrier": carrier_names(pack)})
	return text(pack, "objective_take_flag", {"carrier": String(pack.vehicle_value(v.vehicle_type, "name", "?")).capitalize()})
```

*Translation:* the four objectives are the same four as before (targets left, the flag is out but you are not a carrier, you are a carrier, you carry the flag). Only the words moved. A game with two carriers says "Only the Hopper or Glider can carry it". `objective_text` is static so a check can ask for it without building the HUD's labels.

The banner at the end of a match said "TAN WINS" or "GREEN WINS" by player number. It now says the winning side's colour id from the level (`LevelData.side_colours`), which is `tan` or `green` for Return Fire and whatever a game names its sides:

```gdscript
		_banner.text = text(mc.pack, "win_banner", {"side": mc.level.side_colour(winner_idx).to_upper()}) + "\npress Enter to play again"
```

## Step 3: the key help names the player's own keys

The key help was one literal per player count: "arrows drive A Space: fire B Z: ..." and "player 1: W S A D drive, H J K buttons ...". The keys now come from the binding set the player actually uses, so a game with other default keys, or a player who changed theirs on the Controls screen, sees their own:

```gdscript
## The keys of one control as the player reads them: its key bindings (an input action stands for its keys), "/" between them, a keypad key
## dropped when the same key off the keypad is there too ("Enter/Space" for Enter, Kp Enter, Space). "" when the control has no key.
static func key_label(names: Array) -> String:
	var keys := []
	for n in PlayerControls.keys_of(names):
		for k in PlayerControls.key_names(String(n)):
			if not k in keys:
				keys.append(k)
	keys = keys.filter(func(k): return not (String(k).begins_with("Kp ") and String(k).substr(3) in keys))
	return "/".join(keys.map(_pretty_key))


## Several controls' keys as one group: "arrows" for the four arrow keys, "keypad 8 5 4 6" when every key is on the keypad, else the keys with spaces.
static func group_label(set: Dictionary, controls: Array) -> String:
	var labels := controls.map(func(c): return key_label(set.get(c, [])))
	if labels == ["Up", "Down", "Left", "Right"]:
		return "arrows"
	if labels.all(func(l): return String(l).begins_with("keypad ") and not "/" in String(l)):
		return "keypad " + " ".join(labels.map(func(l): return String(l).substr(7)))
	return " ".join(labels)
```

```gdscript
static func keys_text(pack: Pack, players: int, managed_by_flow: bool) -> String:
	if players >= 2:
		var parts := []
		for p in players:
			var set: Dictionary = GameSettings.control_sets.get(PlayerControls.set_for(players, p), PlayerControls.pack_set(pack, PlayerControls.set_for(players, p)))
			var values := key_values(set)
			values["player"] = p + 1
			parts.append(text(pack, "controls_two_player", values))
		return "      ".join(parts)
	var one: Dictionary = GameSettings.control_sets.get("one_player", PlayerControls.pack_set(pack, "one_player"))
	return text(pack, "controls_one_player", key_values(one)) + ("" if managed_by_flow else "   [ ] previous / next level (dev)")
```

*Translation:* `key_values` turns a binding set into placeholders: `{a}` is the keys of button A, `{drive}` the four direction keys as a group, `{buttons}` the three buttons, `{turn}` the two shoulder keys. An input action such as `ui_accept` stands for its keys (Godot's `InputMap`), which is why Return Fire's fire key now reads "Enter/Space": Enter has always fired too, the old literal said only "Space". What a button does stays the pack's wording, because a button means what the vehicle maps it to.

## Step 4: Return Fire's wording, through its table

Return Fire's text is port-only too, but it is Return Fire's, so it moved into Return Fire's pack. openfire `tools/data/ui_strings.json` holds only the keys whose wording differs from the engine's:

```json
{
 "_source": "The in-level placeholder HUD's wording for Return Fire (S7.1, issue #134, wiki document 181): ...",
 "objective_targets": "Objective: destroy the enemy building (a Tank's shells; shoot the ruin too), then take the flag{left}",
 "objective_carrying": "Objective: bring the flag back to your base tile",
 "objective_need_carrier": "Objective: the flag is out. Only a {carrier} can carry it: return to your base tile and press V to switch",
 "controls_one_player": "{drive} drive   A {a}: fire   B {b}: raised / swim (Jeep)   C {c}: mines (MSV) / flag (Jeep) / weapon (Heli) / turret centre   {turn}: turret, bank   dock: stand still on your pad + a button (V quick swap, port-only); in the grid: arrows, A choose, B/C map"
}
```

The importer copies it into the pack the way it copies `ui_skin.json` and `ui_menus.json`. openfire `importer/pack_builder.gd` (the canonical importer):

```gdscript
	var strs: Variant = data("ui_strings.json")   # the in-level HUD's wording (wiki document 181, issue #134): the engine's own is neutral
	if strs is Dictionary:
		var st: Dictionary = strs.duplicate(true)
		st.erase("_source")
		_write("ui/strings.json", st)
```

and its mirror in `tools/build_pack.py`:

```python
    # The in-level HUD's wording (issue #134, wiki document 181): the engine's own is neutral
    strings_path = os.path.join(ROOT, "tools", "data", "ui_strings.json")
    if os.path.exists(strings_path):
        with open(strings_path) as f:
            strings = json.load(f)
        strings.pop("_source", None)
        os.makedirs(os.path.join(args.out_dir, "ui"), exist_ok=True)
        with open(os.path.join(args.out_dir, "ui", "strings.json"), "w") as f:
            json.dump(strings, f, indent=1, sort_keys=True)
            f.write("\n")
```

What Return Fire's player sees, before and after:

| Line | Before | After |
|---|---|---|
| Objectives | as before | identical (the Jeep's name now from its definition) |
| Win banner | TAN WINS / GREEN WINS by player number | the winning side's colour id: the same words on Return Fire's levels |
| One-player keys | "A Space: fire" | "A Enter/Space: fire" (both keys of `ui_accept`) |
| Two-player keys | "player 2: keypad 8 5 4 6 drive, - + Enter buttons, 7 9 turret / bank" | "player 2: keypad 8 5 4 6 drive, keypad - keypad + Enter buttons, keypad 7 9 turret / bank" |

## Step 5: the missile table's new name

`projectiles/jeep_missile.json` held the twelve spin frames of the shot of the `lobbed_missile` weapon ([document 61](61-worked-example-jeep-missile)). Its new name is that weapon's: `projectiles/lobbed_missile.json`, read into `Pack.lobbed_missile_data` and drawn by `game/projectile_billboard_3d.gd`:

```gdscript
		var frames: Array = _pack.lobbed_missile_data.get("frames", [])
```

The importer writes the new name (`importer/pack_builder.gd`, mirrored in `tools/build_pack.py`):

```gdscript
	_write("projectiles/lobbed_missile.json", {"frames": missile})   # the Jeep's lobbed missile (document 61); jeep_missile.json before S7.1 (wiki document 181)
```

A pack imported before S7.1 still has `jeep_missile.json` and no `lobbed_missile.json`. A missing table draws nothing, so the Jeep's missile would be invisible: **re-import Return Fire's pack** (Settings > Game files..., or `python tools/import_original.py <game folder> packs/original_pc`). The pack's sprite ids (`projectile.jeep_missile.tan.01` ...) are Return Fire's pack data and keep their names.

## Step 6: the rest of the engine, grepped

`grep` over the engine's `game/` and `editor/` for `Tank`, `Jeep`, `MSV`, `Heli`, `Return Fire`, `TAN`, `GREEN` and sprite-id prefixes such as `vehicle.`, in strings:

| Where | What a person saw | Now |
|---|---|---|
| `game/placeholder_hud.gd` | the objective, the key help, the win banner | from the pack (steps 1 to 3) |
| `editor/map_view_panel.gd` | the map viewer's rules: "vehicles: Tank 3, Jeep 3, MSV 3, Heli 3" from the level's T, J, A, H counts | each roster vehicle by its name, with the count its `stock_key` gives it (the way `MatchController` fills a player's stock) |
| `editor/assets_panel.gd` | "Original pair: tan ... / green ...", "made from the tan drawing" | "Team pair: side 1 ... / side 2 ...", "made from the side 1 drawing" |
| `game/vehicle_modules/ground_drive.gd`, `gun_mount.gd`, `hull_water.gd` | the Vehicles tab's module help: "(the Jeep's FUN_0040db80)", "(the Tank) ... (the MSV)", "swim mode (the Jeep)" | the function addresses only, no vehicle |
| `game/vehicle_modules/heli_guns.gd`, `rotor_drive.gd` | sound cue ids `HeliClick` and `Heli` | **left for S7.6** ([#137](https://github.com/alexdia25/openfire/issues/137)): cue ids are pack keys of `audio/audio.json`, and the Sounds tab will list the cues the engine plays; renaming them is part of that table's design |
| `game/debug_autoplay.gd` | a `print` in the debug autoplay | code-only (a developer's log line) |
| comments across `game/` (the Jeep's road assist, the Heli's landing, cel numbers) | nothing | code-only: they cite the traced original, as the engine's comments always have |

The engine's sprite-id-looking strings are rule paths (`"terrain.blocked_by_bushes"`, `"flags.carries_flag"`), not sprite ids.

## The checks

**Engine, `tests/hud_strings_check.gd`**, on the synthetic test pack (its tank, buggy and copter; the buggy carries the flag):
- builds every HUD string (the four objectives through a real match, both key helps, both win banners) and fails on any capitalised word that is neither the HUD's own (Objective, A, B, C ...), a vehicle name of the pack, a side colour id, nor a key name of the pack's binding sets;
- the objectives name the Buggy as the carrier, from `flags.carries_flag`;
- a mod that renames the three vehicles (Strider, Hopper, Glider) changes every name in the HUD and leaves none of the old ones;
- a second carrier gives "Hopper or Glider";
- a mod's `input/controls.json` changes the key help ("I K J L drive   A Y: fire ..."), and the player's own set from the Controls screen wins over it;
- a mod's `ui/strings.json` replaces one key with its own words and placeholders ("Go, {carrier}, grab it"), and the keys it does not set keep the engine's.

**openfire, `tools/tests/hud_strings_pack_check.gd`**, on Return Fire's pack: the pack has `ui/strings.json` and `projectiles/lobbed_missile.json`, the carrier is the Jeep, and the four objectives, the key helps and the banner read as in the table of step 4.

**Suites:** engine 62 checks pass, openfire 78 pass, no `SCRIPT ERROR` in any log; `importer_parity_check` with the game folder: 2,899 files identical between the GDScript importer and `tools/build_pack.py`.

## Try it

1. **Re-import Return Fire's pack** first (Settings > Game files..., or `python tools/import_original.py C:/Users/Alex/Documents/returnfire packs/original_pc` in the main checkout).
2. **The test pack as a game, with neutral text:** make the audit's throwaway project ([document 179](179-mod-tool-1-the-test-game-audit), step 1): a folder with the engine at `addons/openfire_engine`, this `project.godot`, and the synthetic pack built into `packs/`:
   ```ini
   config_version=5
   [application]
   config/name="S7.1 try-out game"
   run/main_scene="res://addons/openfire_engine/game/game_flow.tscn"
   config/features=PackedStringArray("4.7", "GL Compatibility")
   [openfire]
   packs/base_pack="res://packs/fixture_base"
   [rendering]
   renderer/rendering_method="gl_compatibility"
   ```
   Build the pack with a one-line script that calls `load("res://addons/openfire_engine/tests/fixtures/synthetic_pack.gd").build(ProjectSettings.globalize_path("res://packs"))`, then run the project, choose Multiplayer, and play "01 - First Light". The HUD should say "destroy the enemy targets" and "Only the Buggy can carry it", and the key help should name keys and no vehicle.
3. **Return Fire, with its old text:** run Return Fire from the main checkout and play a level. The objective should read "destroy the enemy building (a Tank's shells; shoot the ruin too)" and "drive the Jeep onto the flag", as before; the Jeep's missile should still spin in flight (the renamed table).
4. **In the mod tool:** open the map viewer on a level. The rules line lists the vehicles by their names. The Assets tab's team section says "side 1 / side 2".

What step 2 shows (the test pack's first level, `RF_DEBUG_SCREENSHOT`, no error in the log): the objective in the engine's own words, the vehicles left by the pack's names, and the key help built from the default binding set.

![The test pack's level: Tank hp 10 / 10, "Objective: destroy the enemy targets, then take the flag", vehicles left Tank 2 Buggy 3 Copter 3, and a key help that names keys but no vehicle](images/181-test-pack-level.png)

## Where the code is

- Engine `game/placeholder_hud.gd`: `DEFAULT_STRINGS`, `text`, `carrier_names`, `key_label`, `group_label`, `key_values`, `keys_text`, `objective_text`.
- Engine `game/pack.gd`: `ui_strings` (`ui/strings.json`), `lobbed_missile_data` (`projectiles/lobbed_missile.json`).
- Engine `editor/map_view_panel.gd` (the rules line), `editor/assets_panel.gd` (the team section), `game/vehicle_modules/` (module help).
- Engine `tests/hud_strings_check.gd`.
- openfire `tools/data/ui_strings.json`, `importer/pack_builder.gd`, `tools/build_pack.py`, `tools/tests/hud_strings_pack_check.gd`, `tools/tests/leftover_sprite_tables_check.gd` (the renamed table).

**Next: S7.2, art ([#144](https://github.com/alexdia25/openfire/issues/144), [#12](https://github.com/alexdia25/openfire/issues/12), [#9](https://github.com/alexdia25/openfire/issues/9), [#8](https://github.com/alexdia25/openfire/issues/8)), after the user's try-out.**
