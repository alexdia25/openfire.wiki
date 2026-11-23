# 184. Mod tool 6: vehicles and weapons (stage S7.4)

**Question:** the S7 test game needs vehicles of its own that drive, fire the user's own shots and show the user's own explosions. What does the mod tool need to make a vehicle from nothing, set its numbers and behaviour, give it a weapon, test-drive it and put it in the roster, and what must the engine stop assuming about weapons (issues [#4](https://github.com/alexdia25/openfire/issues/4) and [#136](https://github.com/alexdia25/openfire/issues/136); tracking issue [#143](https://github.com/alexdia25/openfire/issues/143))?

**The mod tool series:** stage S7 builds the mod tool into a toolset that makes a whole game by hand. It began as the last stage of the [deterministic simulation plan](155-design-a-deterministic-fixed-point-simulation) (whose stages S0 to S6 are documents [156](156-deterministic-sim-1-the-harness) to [178](178-deterministic-sim-23-determinism-in-ci)), because netplay is tested on a game made with the tool, but the work is the mod tool's. S7 began with the audit ([document 179](179-mod-tool-1-the-test-game-audit)) and the plan for the rest of S7 ([document 180](180-mod-tool-2-the-s7-plan)). [Document 181](181-mod-tool-3-the-engine-names-no-game) is S7.1, [document 182](182-mod-tool-4-drawing-art) is S7.2 and [document 183](183-mod-tool-5-tiles-and-maps) is S7.3. This document is **S7.4, vehicle numbers and weapons**.

The weapon tables move Return Fire's traced weapon behaviour (documents [33](33-worked-example-phase4-projectiles-markers-flag), [50](50-worked-example-explosion-records), [52](52-worked-example-shell-flight-and-muzzle) and [60](60-worked-example-mines)) further out of the engine into its pack, so this document cites them. The mod tool itself is the port's own; there is no decompiled code to quote, only the port's.

## Glossary

| Term | Meaning |
|---|---|
| **vehicle definition** | One `vehicles/<id>/vehicle.json`: stats, shape, drive, aim, water, weapons, buttons, flags, body parts (`render.parts`), wreck, camera. The topmost layer's file for an id wins, whole. |
| **module** | A behaviour the engine implements (`game/vehicle_modules/`): a drive (`ground`, `rotor`), an aim (`gun_mount`), a weapon (`cannon`, `rocket_salvo`, `lobbed_missile`, `heli_guns`, `mine_layer`), water handling (`hull_water`). Each has a **SCHEMA**: its slot, and its parameters with type, unit, traced default and provenance. |
| **slot** | Where a definition names a module: `drive.model`, `aim.model`, `water.model`, `weapons.slots[0]` and `[1]`. |
| **roster** | `vehicles/roster.json` `"vehicles"`: the vehicles a player can take, in the hangar's bay order, with how many of each (the stock). |
| **projectile type** | One entry of `vehicles/projectile_types.json` `"types"`; its index is its number. Speed, damage, lifetime, flight flags, art, impact table, sound. |
| **projectile art** | One entry of the same file's `"descriptors"`: the quads a type's body or shadow is drawn with. |
| **explosion record** | One entry of `effects/explosions.json` `"records"`: parts that show sprite frames as a counter runs, and a small script (WAIT, SOUND, DAMAGE_BOX ...). |
| **impact table** | One entry of `effects/explosions.json` `"impact_tables"`: the explosion record for each surface a shot ends on (0 land, 1 water, 2 pavement, 3 object hit, 4 tile hit). |
| **16.16** | The simulation's fixed-point numbers: 65536 is 1.0. |
| **engine tick** | One step of the simulation, 1/62.5 s. A heading **step** is 1/64 of a turn, 5.625 degrees. |

## The answer, up front

1. **The engine no longer knows Return Fire's weapon records.** The shell and missile impacts chose between six record addresses by comparing the shot's impact table with `0x448970`; object and tile hits played `0x444b68` and `0x444ac8` whatever the shot; the mine played `0x445058`. Now every shot plays what its own impact table says for the surface, the lobbed missile's table is `lobbed_missile.json` `"impact_table"`, and the mine's record is `mine.json` `"explosion"`. Return Fire's tables already held exactly those records. **This changes the pack format: re-import.**
2. **The Vehicles tab** lists every vehicle with its bay, makes a **new vehicle from blank** (one box drawn with a sprite the user picks, that drives), duplicates, reverts and deletes, and puts a vehicle in the roster with its stock and bay order (any number of bays: the hangar pages by four).
3. **An inspector** beside the game's own renderer edits the selected vehicle: stats; a **module picker** for drive, aim and water, each followed by the module's parameters, typed by its SCHEMA; up to **two weapon slots**, each a module picker with ammunition, time between shots and its parameters (a projectile type picker, an explosion record picker); buttons A, B and C; rules; the remaining fields as JSON. 16.16 numbers are decimals; per-tick numbers show their per-second value; heading steps show degrees.
4. **The Weapons tab** edits projectile types (layered per number, so a mod adds type 12 without copying 0-11), projectile art, explosion records (one part made from a frame sequence, a script a command a line, a damage box helper), impact tables (an explosion per surface) and the mine's explosion.
5. **Test drive** saves the mod and runs the game on a map the user picks, in that vehicle, with its numbers on screen. No map is generated for it.
6. **Validate** checks each of the mod's vehicles, the roster and every weapon table; a finding jumps to the vehicle or the entry.
7. **A vehicle made from blank fights.** A check builds one through the workspace API with a weapon whose shot, art, impact table and explosion are all the mod's own on fixture frames, saves it, and gives it to a computer player in a match: it drives 267 units, fires 5 shots that fly 104 units and hit, the other vehicle takes 10 damage, and the match replayed from its input log gives the same state hash every tick.

![How a vehicle's weapon reaches the screen: the Vehicles tab's weapon slot names a module and a projectile type; the Weapons tab's projectile type names its art and impact table; the impact table names an explosion record for each surface; the match fires the shot, finds the surface it ends on, and plays that record. Every edit goes through ModWorkspace as one undo step into the mod's files and the live pack](images/184-weapon-chain.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  VT["Vehicles tab<br/>weapon slot: cannon<br/>ammunition, time between shots<br/>projectile = 1, flash = record"] --> WS["ModWorkspace<br/>one undo step each"]
  WT["Weapons tab<br/>projectile type 1, art,<br/>explosion record, impact table, mine"] --> WS
  WS --> F["the mod's files (Save)<br/>vehicles/&lt;id&gt;/vehicle.json, roster.json,<br/>projectile_types.json, explosions.json, mine.json"]
  WS --> P["the live Pack"]
  P --> V["Vehicle: modules from the definition<br/>(VehicleModules + SCHEMA defaults)"]
  V -->|"fire"| PR["Projectile: pack.projectile_type(1)<br/>speed, damage, lifetime, impact table"]
  PR -->|"ends on land / water / pavement /<br/>an object / a tile"| IT["pack.impact_record(table, surface)"]
  IT --> E["impact_effect: ExplosionEffect3D<br/>plays the record's frames"]
  M["a mine goes off"] --> ME["pack.mine_explosion()<br/>its DAMAGE_BOX hurts"]
```

</details>

## Step 1: weapons from the pack

Before this stage the game read the projectile types from the pack, but which explosion a shot showed was code. `MatchController._missile_lands` picked one of six addresses, and the shell's object and tile hits were fixed records:

```gdscript
# before (engine game/match_controller.gd)
	var shell_like: bool = (p.impact_table == "0x448970") and not p.lob
	var record := "0x444740" if shell_like else "0x444840"
	...
		record = "0x4445b8" if shell_like else "0x4445e8"
	...
			effect = "0x444b68"   # surface 3, object hit
	...
			effect = "0x444ac8"   # surface 4, tile hit
```

Document 50 traced these as the two impact tables `0x448970` and `0x448988`, five records each, one per surface; the importer already wrote them into `explosions.json`. So the engine now asks the table:

```gdscript
# engine game/match_controller.gd
## The shot's impact table: a projectile type's (vehicles/projectile_types.json "impact_table"), or for a lob the lobbed missile's
## (projectiles/lobbed_missile.json "impact_table"; Return Fire's tables are 0x448970 for the shell-like types and 0x448988 for the rest).
func _impact_table_of(p: Projectile) -> String:
	return String(pack.lobbed_missile_data.get("impact_table", "")) if p.lob else p.impact_table


## Plays the record the shot's impact table gives for `surface` (Pack.IMPACT_SURFACES) where the shot is; a table with none plays nothing.
func _impact(p: Projectile, surface: int) -> void:
	var record := pack.impact_record(_impact_table_of(p), surface)
	if record != "":
		impact_effect.emit(record, p.position)
```

```gdscript
# engine game/pack.gd
## The explosion record an impact table plays on `surface` (0 land, 1 water, 2 pavement, 3 object hit, 4 tile hit; document 50), or "".
## The table's surface keys are "<n> <name>" ("0 land") as the importer writes them; a bare "<n>" works too.
func impact_record(table: String, surface: int) -> String:
	var s: Dictionary = explosions.get("impact_tables", {}).get(table, {}).get("surface", {})
	for k in s:
		if String(k) == str(surface) or String(k).begins_with(str(surface) + " "):
			return String(s[k])
	return ""


## The explosion record a mine plays when it goes off (effects/mine.json "explosion"; Return Fire's is 0x445058, document 84), or "".
func mine_explosion() -> String:
	return String(mine_data.get("explosion", ""))
```

Return Fire's two tables hold exactly the records the code used (surfaces 3 and 4 are `0x444b68` and `0x444ac8` in both), so the original plays as before; the importers (`importer/pack_builder.gd`, `tools/build_pack.py`) add `"explosion": "0x445058"` to `mine.json` and `"impact_table": "0x448988"` to `lobbed_missile.json`.

**Projectile types layer per number.** The types are an array, its index the type number. A mod that wrote the whole array would copy Return Fire's twelve types to add one. The loader now also takes an object, `{"12": {...}}`, laid over the array below:

```gdscript
# engine game/pack.gd
## A {"<type>": entry or null} layer of projectile types onto the array (each entry's index is its type number): a new number past the end
## grows the array with empty entries, which `projectile_type` treats as missing; null clears one (the last ones are dropped).
static func _overlay_types(types: Array, layer: Dictionary) -> void:
	for k in layer:
		var n := int(k)
		if n < 0 or n >= 256:
			continue
		while types.size() <= n:
			types.append({})
		types[n] = layer[k].duplicate(true) if layer[k] is Dictionary else {}
	while not types.is_empty() and (types[-1] as Dictionary).is_empty():
		types.pop_back()
```

`Projectile.configure` reads a type through `pack.projectile_type(n)` with a default for each field, so a mod's type may leave fields out.

**Damage boxes stay the mine's.** An explosion record's script may hold `DAMAGE_BOX z_lo z_hi width height mask damage` lines. In the original only the mine's explosion runs them (document 84); a shell's damage is the projectile's own. The port keeps that, and the Weapons tab says so beside the script.

## Step 2: vehicles in the workspace

Each vehicle is a whole `vehicles/<id>/vehicle.json`; the topmost layer's file for an id wins. The workspace keeps the mod's own definitions in `mod_vehicles` and the live pack in step: every edit is one undo step that puts the new definition in both, then rebuilds the runtime order (`Pack._build_vehicle_view`). Editing a vehicle from below copies it into the mod whole; *Revert* drops the copy.

A blank vehicle is the smallest thing that drives: one box, its five faces drawn with one sprite, made-up middling numbers to change.

```gdscript
# engine editor/workspace.gd
static func blank_vehicle(id: String, vehicle_name: String, sprite := "") -> Dictionary:
	var w := 4.0
	var l := 6.0
	var h := 6.0
	var faces := [
		[[-w, -l, h], [w, -l, h], [w, l, h], [-w, l, h]],   # top
		[[-w, -l, h], [w, -l, h], [w, -l, 0.0], [-w, -l, 0.0]],   # front (y is minus forward)
		...
	]
	...
	return {
		"id": id, "name": vehicle_name,
		"stats": {"hit_points": 10.0, "armor": 0.0, "fuel": 400, "sink_depth": 10.0, "dock_tolerance": 9.0, "death_wait_ticks": 120},
		"shape": {"layer": 2, "mask": 39, "z": [0.0, h], "box": [-12.0, -12.0, 12.0, 12.0], "poly": [[-w, -l], [w, -l], [w, l], [-w, l]]},
		"drive": {"model": "ground", "max_forward_per_tick": 1.0, "max_reverse_per_tick": -0.5, "accel_per_tick2": 0.05,
			"friction_per_tick2": 0.01, "turn_steps_per_tick": 0.5},
		"aim": {"model": "none"}, "water": {"model": "none"},
		"weapons": {"ammo": [0, 0], "cooldown_ticks": [20, 0], "slots": []},
		"buttons": {"a": "fire", "b": "", "c": "flag"},
		"flags": {"carries_flag": true},
		"render": {"parts": parts},
		"wreck": {},
	}
```

The slot pickers keep a module's parameters aside when the user swaps it out, so trying `rotor` and going back to `ground` loses nothing:

```gdscript
# engine editor/workspace.gd
func set_module(id: String, group: String, model: String) -> bool:
	var g: Dictionary = vehicle_value(id, group, {}).duplicate(true)
	var old := String(g.get("model", ""))
	if old == model:
		return false
	_kept_params["%s/%s/%s" % [id, group, old]] = g.get("params", {}).duplicate(true)
	g["model"] = model
	var kept: Dictionary = _kept_params.get("%s/%s/%s" % [id, group, model], {})
	if kept.is_empty():
		g.erase("params")
	else:
		g["params"] = kept.duplicate(true)
	return set_vehicle_value(id, group, g, "%s: %s" % [group.capitalize(), model])
```

The rest of the API: `new_vehicle` (blank, or a copy of any vehicle), `delete_vehicle` (its roster entry goes in the same undo step), `set_vehicle_value` (a dotted path), `set_vehicle` (whole), `set_weapon_handler`, `remove_weapon_slot` (a later slot moves up with its ammunition and cooldown), `set_module_param` and `module_param` (the module's default when the vehicle sets none), `revert_vehicle`; and for the roster `set_roster`, `set_roster_stock` (a stock below 0 takes it out), `move_in_roster`.

The weapon tables join the terrain tables of S7.3 in `ModWorkspace.TABLES`, so `set_entry`, undo, the writer and Revert work on them unchanged: `projectiles`, `projectile_art`, `explosions`, `impact_tables` and `mine`. The mod writes `projectile_types.json` `"types"` as an object by number, only its own.

## Step 3: the Vehicles tab

![The Vehicles tab on the engine's test pack: the vehicle list with bay numbers, the roster controls and Test drive on the left; the inspector for a vehicle made from blank, its top speed 1.6 units a tick shown as 100 units a second and its turn rate as degrees a second, a gun mount and a cannon firing projectile type 1; the game's renderer drawing the box on the right](images/184-vehicles-tab.png)

The inspector is built from the modules' SCHEMAs, so a module added to the engine gets its fields without a change here. Each parameter's tooltip gives its traced default and where it came from. The number fields and their everyday equivalents:

```gdscript
# engine editor/vehicle_panel.gd
static func equivalent(v: float, unit: String) -> String:
	match unit:
		"units/tick":
			return "= %s units a second" % snappedf(v * TICK_HZ, 0.01)
		"units/tick^2":
			return "= %s units a second, each second" % snappedf(v * TICK_HZ * TICK_HZ, 0.1)
		"steps/tick":
			return "= %s degrees a tick, %s a second" % [snappedf(v * STEP_DEG, 0.01), snappedf(v * STEP_DEG * TICK_HZ, 0.1)]
		...
		"ticks":
			return "= %s seconds" % snappedf(v / TICK_HZ, 0.01)
```

A 16.16 number is typed as a decimal (Enter or leaving the field applies it; anything that is not a number puts the value back); its raw word is in the tooltip. Whole numbers are spin boxes.

## Step 4: the Weapons tab

![The Weapons tab on the engine's test pack: an explosion record made from a four-frame sequence, its duration, rate and scale, its frames on one part, and its script with a damage box line](images/184-weapons-tab.png)

- **Projectile types:** speed (and the reach it gives in units, tiles and seconds), damage, lifetime, *Pitched* and *Ballistic*, pitch rate, body art, shadow art, impact table, sound, and other fields as JSON. *New* takes the next free number from 1: type 0 is drawn by the shell's billboard art.
- **Projectile art:** *Make it one flat quad of this sprite*, or the quads as JSON.
- **Explosions:** duration, rate, scale and how long that lasts; *Make it one part showing these frames* takes a sequence drawn in S7.2 (`name.00`, `name.01` ...) and a size; the script one command a line; *Add a damage box*.
- **Impact tables:** an explosion record for each of the five surfaces.
- **Mine:** its explosion, and its other fields as JSON.

## Step 5: test drive and the roster

*Test drive* (left of the Vehicles tab) saves, then starts the game with `RF_PACK`, `RF_DEBUG_LEVEL` (the map picked beside it), `RF_VEHICLE` and `RF_TEST_DRIVE=1`. The game takes the vehicle's bay in the hangar at once (a vehicle not in the roster is swapped in once out) and `game/test_drive_overlay.gd` shows what it is doing against what its definition allows; F1 hides it.

![Test drive of a blank vehicle on the original's first map: the overlay shows its speed against its top speed of 1.6 units a tick (100 a second), its turn rate, fuel, hit points, the cannon's ammunition and readiness, and its buttons](images/184-test-drive.png)

A blank vehicle has no hangar rise script of its own; the hangar now brings such a vehicle up at once instead of failing:

```gdscript
# engine game/match_controller.gd (confirm_selection)
	var script_name := String(pack.vehicle_value(t, "selector.script", ""))
	if sel.is_empty() or not (sel.get("scripts", {}) as Dictionary).has(script_name):
		ps.select_anim.finished = true   # no selector, or a vehicle with no rise script of its own (a new one, stage S7.4): it comes up at once
```

The roster is the hangar's bays in order. *In the roster* adds the vehicle at the end with its stock; *Earlier* and *Later* move it. More than four vehicles work: the hangar pages by four (#56).

## Step 6: vehicle and weapon checks

Validate now also checks:

- each of the mod's vehicles: the numbers the game reads without a default; a shape of 3 or more points and a z range; hit points above 0; each module known and in its own slot; at most two weapon slots, each a weapon module whose projectile type exists (an explosion parameter that names no record is a warning: nothing is drawn); a weapon with no ammunition (a warning); buttons from the known actions; body sprites that exist; no body parts (a warning);
- the roster, when the mod sets one or has vehicles: not empty, every id a vehicle, a vehicle that carries the flag (a warning: nobody could win);
- the weapon tables: projectile types with speed and lifetime above 0, art and impact tables that exist; projectile art and explosion frames that exist; a part's frame range within its frames; impact tables naming records that exist; the mine's record.

## The checks

**Engine, `tests/vehicle_editing_check.gd`** (47 checks, the workspace API alone on the synthetic test pack): a blank vehicle (ids that are taken or not folder names refused; five faces of the chosen sprite; passing the checks as it is); its speed and turn rate with undo and redo; the aim picker and a parameter; an explosion record on fixture frames, an impact table, projectile art and projectile type 1, all live in the pack; a cannon firing type 1 (a third slot refused; a missing type and a bad type are errors; undo shrinks the array again); the roster (a fourth bay, moved first and back); a copy of the tank deleted with its roster entry and undone; a vehicle from below edited and reverted; no errors; saved (only the mod's type in `projectile_types.json`, the reverted vehicle not written), loaded by a fresh `Pack`, reopened. Then a match on the test pack's first level, a computer player in the new vehicle facing the other: it drives 267 units, fires 5 shots of type 1, a shot flies 104 units, its impact table plays its explosion 5 times, and the other vehicle takes 10.0 damage. The match is recorded (`InputLog`) and replayed through a fresh match: the same `SimHash` every one of its 600 ticks.

**Engine, `tests/vehicle_editor_ui_check.gd`** (33 checks, the editor scene): the vehicle list with bays; *New...* suggesting a free id, refusing a sprite that does not exist, then making, selecting and drawing the vehicle; top speed typed as 1.6 and shown as 100 units a second; turn rate shown in degrees; a word typed into a number field changing nothing; the drive picker and undo; four frames drawn into a sequence, an explosion made from them, its script; an impact table, projectile art and a projectile type through their forms; *Add a weapon*, the projectile picker, ammunition, an explosion parameter, a button; *In the roster* and its stock; a vehicle finding in Validate jumping to the vehicle; saved and loaded.

`mod_tool_ui_check` and `map_editor_ui_check` follow the new tab order.

**In the game:** a test drive of a blank vehicle over the original pack, the screenshot above.

**Suites:** see the closing comment on [#143](https://github.com/alexdia25/openfire/issues/143) for the run that went with this document.

## Try it

The pack format changed: **re-import the original first** (`python tools/import_original.py <game dir> packs/original_pc`, or the in-game importer).

Open the mod tool on the S7.3 game. In the Assets tab, draw a body sprite, a shot sprite and an explosion as a sequence (`boom.00`, `boom.01` ...) if you have not.

1. **Vehicles** tab: *New...*, give it an id, a name and the body sprite.
2. Set *Top speed forward* and *Turn rate*; the grey text says what they mean a second.
3. **Weapons** tab, *Explosions*: type a name, *New*, pick your sequence under *Frames from a sequence*, *Make it one part showing these frames*.
4. *Impact tables*: a name, *New*, pick your explosion for land, object hit and tile hit (and anything for water and pavement).
5. *Projectile art*: a name, *New*, your shot sprite, *Make it one flat quad*. *Projectile types*: *New*, set the speed, pick the art and the impact table.
6. Back in **Vehicles**: *Add a weapon* → cannon; pick your projectile type; give it ammunition.
7. Pick your map beside *Test drive* and press it: drive, turn, fire.
8. Tick *In the roster*; read **Validate**; then play your map in split screen with it from the game's menu.

## Changed from the plan

- EDITOR_PLAN 4.4's sandbox was a small arena; this stage drives on a map the user picks instead, since the toolset never makes maps (or art) itself.
- A vehicle's weapon fires from the module's own barrel numbers (`barrel`, `pivot_ahead`, `pivot_height`); muzzles placed on the body are S7.5's.

## Not done here

- The inputs matrix and events editor of EDITOR_PLAN 4.1 (buttons are the three pickers; events are in the JSON).
- Sounds for a new weapon's impact: the impact sounds are still Return Fire's records (`IMPACT_SOUND_CUES`); sounds are S7.6.
- The hangar's look of a new vehicle and its rise script (S7.5 and S7.7).

## Where the code is

- Engine `game/pack.gd`: `_overlay_types`, `projectile_type`, `IMPACT_SURFACES`, `impact_record`, `mine_explosion`.
- Engine `game/match_controller.gd`: `_impact_table_of`, `_impact`, the impacts in `_missile_lands` and `_apply_shell_hits`, the mine's box, `confirm_selection`. Engine `game/projectile.gd`, `game/projectile_billboard_3d.gd`, `game/terrain_view_3d.gd`: types and the mine's record through the pack.
- Engine `game/test_drive_overlay.gd` (new) and `game/terrain_view_3d.gd` (`RF_TEST_DRIVE`).
- Engine `editor/workspace.gd`: `TABLES` (the weapon tables), array tables, `mod_vehicles`, `blank_vehicle`, `new_vehicle`, `delete_vehicle`, `set_vehicle`, `set_vehicle_value`, `set_module`, `set_weapon_handler`, `remove_weapon_slot`, `set_module_param`, `module_param`, `revert_vehicle`, `roster`, `set_roster`, `set_roster_stock`, `move_in_roster`.
- Engine `editor/validator.gd`: `check_vehicles`, `check_weapons`.
- Engine `editor/vehicle_panel.gd` (new), `editor/weapons_panel.gd` (new), `editor/editor_main.gd` (the tabs, `RF_EDITOR_VEHICLE`, `RF_EDITOR_WEAPON`, findings that jump).
- Engine `tests/vehicle_editing_check.gd`, `tests/vehicle_editor_ui_check.gd`.
- openfire `importer/pack_builder.gd`, `tools/build_pack.py`, `docs/EDITOR_PLAN.md`.

**Next: S7.5, the vehicle assembler, after the user's try-out.**
