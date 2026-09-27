# 105. Worked example: per-map vehicle rosters and `level.override.json`

**Question** (issue #2, moddability step 6): the pack has one default vehicle roster (`vehicles/roster.json`, the four originals). A map should be able to change that -- drop a vehicle, add one, recolour its sides -- without a copy of its `level.json`/`art.bin`, and without ever touching the original's own file. Design in [`PORTING_PLAN.md` 2.7.3](https://github.com/alexdia25/openfire/blob/main/docs/PORTING_PLAN.md).

## Step 1: the file, and where it lives

`level.override.json` sits beside a level's `level.json`, in a pack's `levels/<ID>/` folder -- but for a mod, that folder can hold **only** the override, nothing else:

```
packs/mymod/levels/RFMAP001/level.override.json   # no level.json, no art.bin here
```

`Pack.level_dir(id)` still resolves `RFMAP001` to the original's own directory (the topmost layer that actually has a `level.json`); the mod's folder patches that level, it doesn't replace it. That distinction needed a small fix: `level_dir()` used to accept any layer whose `levels/<id>/` directory merely *existed*, so a mod folder holding only an override would have been mistaken for a full replacement, and the level would fail to load (no `level.json` inside it). It now requires the file itself:

```gdscript
func level_dir(level_id: String) -> String:
	for i in range(layers.size() - 1, -1, -1):
		var candidate := layers[i].path_join("levels").path_join(level_id)
		if FileAccess.file_exists(candidate.path_join("level.json")):
			return candidate
	return ""


func level_override_paths(level_id: String) -> Array[String]:
	var out: Array[String] = []
	for layer in layers:
		var p := layer.path_join("levels").path_join(level_id).path_join("level.override.json")
		if FileAccess.file_exists(p):
			out.append(p)
	return out
```

`level_override_paths()` collects one path per layer that has an override for that level, base to top -- the same "later layers win, but everyone contributes" idiom the rest of the layering system uses (`Pack._overlay`), rather than only the topmost layer's file.

## Step 2: what an override can say

```jsonc
{
  "side_colours": ["red", "blue"],
  "roster": {
    "rf.heli": null,                                    // remove: not offered on this map
    "rf.tank": { "stock_key": "", "default_stock": 9 },  // change its stock, ignoring the VHCL letter
    "mymod.scout": { "default_stock": 2 }                 // add a vehicle not in the pack's own roster
  }
}
```

`LevelData.load_from()` applies every override path it is given, in order, onto the parsed `level.json` document before pulling out fields:

```gdscript
for override_path in override_paths:
	var od: Variant = JSON.parse_string(FileAccess.get_file_as_string(override_path))
	if not (od is Dictionary):
		continue
	if od.get("side_colours") is Array:
		doc["side_colours"] = od["side_colours"]
	for id in od.get("roster", {}):
		roster_override[id] = od["roster"][id]
```

`roster_override` is kept raw on `LevelData` (id -> `null` or an object) rather than resolved there, because resolving it needs the pack's own default roster, and a level can be loaded before a pack exists to compare against (every existing caller passes a bare directory string with no pack in hand). Resolution is `Pack.roster_for(level)`:

```gdscript
func roster_for(level: LevelData) -> Array:
	if level.roster_override.is_empty():
		return vehicle_roster
	var by_id := {}
	var order: Array = []
	for e in vehicle_roster:
		by_id[e["id"]] = e.duplicate()
		order.append(e["id"])
	for id in level.roster_override:
		var v: Variant = level.roster_override[id]
		if v == null:
			by_id.erase(id)
		elif by_id.has(id):
			by_id[id].merge(v, true)
		else:
			var entry := v.duplicate()
			entry["id"] = id
			by_id[id] = entry
			order.append(id)
	var out: Array = []
	for id in order:
		if by_id.has(id):
			out.append(by_id[id])
	return out
```

## Step 3: the one thing that had to change in `MatchController`

Before this, `vehicle_stock` was built by iterating `pack.vehicle_roster` **in order** and appending one entry per position -- which only worked because that order happened to match every definition's own `vehicle_type` index (Tank = 0 ... Heli = 3, fixed once at `Pack.load_from` time, roster-first). A map that removes an entry or adds one breaks that coincidence: the *position* in an effective roster is no longer the same number as the *index* the rest of the engine already uses everywhere (`Vehicle.vehicle_type`, `pack.vehicle_index()`, `pack.vehicle_def()`).

The fix is to stop indexing by position at all. `vehicle_stock` is now sized to every definition the pack knows about, and each entry is written at its own index:

```gdscript
vehicle_stock = []
vehicle_stock.resize(pack.vehicle_order.size())
vehicle_stock.fill(0)
for entry in pack.roster_for(level):
	var t := pack.vehicle_index(String(entry.get("id", "")))
	if t >= 0:
		vehicle_stock[t] = int(vp.get(String(entry.get("stock_key", "")), int(entry.get("default_stock", 0))))
```

Removing a type from a map's roster is now exactly the same state as "none left" everywhere else in the code (`_take_stock`, `select_move`, `_open_selection` already treat `vehicle_stock[t] == 0` as "skip it") -- no new special case, and the type's index never moves or gets reused, so a save, a debug key (`debug_swap_vehicle`) or another map's roster referring to the same id all keep working.

## Step 4: what this does not do yet

- **The four-bay hangar layout is still fixed.** `SELECT_NEIGHBOURS` (the 2x2 cursor grid, faithful to the original's own fixed four slots) does not grow or shrink with a map's roster: a fifth added vehicle has real stock and can be reached with `set_vehicle_type`/`debug_swap_vehicle`, but not through the normal in-game selection screen. That needs a data-driven selector, already flagged as future editor work (`EDITOR_PLAN.md`, the map/vehicle selector sections), not part of this step.
- **No editor UI yet.** The engine reads and merges override files; nothing yet writes one. That is `EDITOR_PLAN.md` section 5 (the map editor's roster panel).
- **Terrain, entity and rule edits** are not part of the override format yet, only roster and side colours, as scoped in `PORTING_PLAN.md` 2.7.3.

## Step 5: confirmation

`tools/tests/level_override_check.gd`: a mod with **no `level.json` of its own for RFMAP001**, just an override, removes the Heli, adds a new definition, and recolours the sides -- checked against the pack's own untouched default roster, the resulting `vehicle_stock` (sized to every definition, the Heli's own index left at 0), and a *second*, unrelated level in the same mod that has no override and is unaffected. `pack_layering_check.gd` was updated for the stricter `level_dir()` (it used to create an empty `levels/MODMAP01/` directory to test layer resolution; it now writes a real `level.json` there, which is what the fixed check actually requires).
