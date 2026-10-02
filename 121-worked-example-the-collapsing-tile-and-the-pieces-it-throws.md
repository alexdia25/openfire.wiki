# 121. Worked example: the collapsing tile and the pieces it throws

**Question:** [document 119](119-worked-example-the-flying-wreckage) traced `FUN_0042b4e0`, the maker of flying pieces (`FWall`, class 3), for the Heli's wreck, and left open who else calls it. It has four callers. Which are they, what do the other three break, and with what script? (Issue #81, a vertical-slice item.)

## Step 1: the four callers

The address list from `FindCallRel.java 0x42b4e0`, and the row each passes (the third argument; document 119 Step 1):

| Call site | In | Row | Breaks |
| --- | --- | --- | --- |
| `0x40cad2` | the Destroyed Vehicle's tick `FUN_0040c8f0` | `0x44aa90` or `0x44aad0` | the wreck's body (document 119) |
| `0x40a068` | `FUN_0040a010`, the **Drone**'s end handler (class 9, table `0x443838`) | `0x44aa90` | the Drone's body: it plays record `0x444c80` and throws the Heli's pieces |
| `0x431aee` | `FUN_00431a90`, the callback of a **gun turret tile** when its hit points run out (it ends in `FUN_0042e6a0`, the tile-destroyed step of [document 50](50-worked-example-explosion-records)) | `0x44a398` | the turret's gun (the descriptor at tile entry `+8`), turned by the gun's heading and pitch (`DAT_0044e2c0`, `DAT_00459a1c`) |
| `0x42d833` | `FUN_0042d790`, **op 17 of an explosion script** | `0x44aa80 + n * 0x10` | the **decorations of a tile** |

The first is document 119's. The Drone and the turret are not built yet ([issue #76](https://github.com/alexdia25/openfire/issues/76), [#75](https://github.com/alexdia25/openfire/issues/75)); what they will need is in the data (below). The fourth is what breaks buildings and bushes.

## Step 2: op 17 is not a "render mode"

[Document 50](50-worked-example-explosion-records) listed op 17 of the explosion script as "draw the tile's decoration descriptors in render mode `n`", and [document 49](49-worked-example-effect-animations) called the tables at `0x44aa80` render-mode tables. Both were wrong. Handler 17 of the table at `0x44bae0` is `FUN_0042d790` (the pointer at `0x44bb24`):

```c
FUN_0042d790(obj, script, skip) {
    if (skip) return script + 1;
    n = (char)*script;                                    // the operand: a signed byte
    id = (**(uint **)(obj + 0x70) & 0x3f80) >> 7;         // the tile word's coastal id
    if (n < 0) { /* descriptor from the record's own table */ }
    else { if (id == 0) return script + 1;  d = *(int *)(0x447038 + id * 0x38); }
    FUN_0042e480(tile word, pos);                          // the tile's centre
    if (d->+0x28) d->+0x28(d, pos);                        // the decoration's offset callback (jitter)
    for (; d; d = d->+4)                                   // each descriptor of the decoration
        FUN_0042b4e0(pos, obj->+0x10, 0x44aa80 + n * 0x10, d, 0, 0, 0);
    return script + 1;
}
```

So **op 17 breaks the tile's decoration into flying pieces**, with row `n` of the table at `0x44aa80` (rows of 4 dwords: record for class 1, record for class 2, two zeros). The corners are not turned (heading and pitch 0). Eight rows exist (`0x44aa80` to `0x44aaf0`); five explosion records use op 17, with three of them:

| Record | Op | Row | Used for coastal ids |
| --- | --- | --- | --- |
| `0x443b90` | `SHATTER 6` at the start, then `OP21 40` (decoration cleared, state change 40 ticks on) | `0x44aae0` (6) | 1-6, 11: bushes and crates |
| `0x443ee8` | after `WAIT 4` (24 ticks), `SHATTER 4`, `OP21 60` | `0x44aac0` (4) | 18-21, 35, 69-72: buildings |
| `0x443f30` | after `WAIT 4`, `SHATTER 4`, `TILE_STATE` | `0x44aac0` (4) | 22: the building of RFMAP001 |
| `0x444778` | `SHATTER 4`, a sound, `TILE_STATE` | `0x44aac0` (4) | 47, 48 |
| `0x4451b8` (a vehicle crushed the bush; [document 54](54-worked-example-vehicle-collision)) | `WAIT 1`, `SHATTER 7`, a sound, `TILE_STATE` | `0x44aaf0` (7) | 1, 2, 6, 11, 12, 13 |

Rows 0, 1, 2, 3 and 5 are not named by any record: row 1 and 5 are the Heli's (`0x44aa90` above 10 units, `0x44aad0` below), and the Drone's end handler uses row 1; rows 0, 2 and 3 have no user. (Some coastal ids in the list, 18-21 for one, have parts with no `0x300` class bits: they break into nothing.)

Which parts break is document 119's rule: a part whose `flags & 0x300` is 1 or 2 makes a piece, the record named by the row (class 3 and 0 make none). Over the 82 decorations of the original that is 184 class 1 parts and 82 class 2 parts: the building of RFMAP001 (id 22) has **eight** class 1 parts, the bushes one to three.

## Step 3: the pieces' records and the bounce op

The three rows name five records (`0x44a998`; `0x44aa30`, `0x44aa44`; `0x44aa58`, `0x44aa6c`), all with a rate of 1.0 (a whole unit a tick):

| Record | Row, class | Duration | Fades from | Ops |
| --- | --- | --- | --- | --- |
| `0x44a998` | 4, both classes | 90 | 40 | bounce 5-100 (flags 3), tint 40-80 |
| `0x44aa30` | 6, class 1 | 80 | 30 | bounce 1-100 (flags 3), tint 30-80 |
| `0x44aa44` | 6, class 2 | 80 | 30 | bounce 1-100 (flags 1), tint 30-80 |
| `0x44aa58` | 7, class 1 | 40 | 10 | bounce 1-100 (flags 3) |
| `0x44aa6c` | 7, class 2 | 40 | 10 | bounce 1-100 (flags 1) |

There is no speed op: these pieces do not fly out. They fall. The new op is table entry 9, `FUN_0042b030` (document 119 listed it as "not used by these records"):

```c
FUN_0042b030(obj, op, slot, n) {
    if (n < op->start || n > op->end) return 1;
    FUN_0042aeb0(obj, op, slot, n);              // gravity: 0x51e a tick, limit 1.0; flags bit 0 = launch
    h = obj->z + DAT_00458d60;                    // the centre's height after this tick's fall
    base = h;  shift = 0;
    if (h < 1) { base = 0;  shift = h; }          // at or below the ground
    count = 0;
    for each of the four corners (draw item +0xf8, 12 bytes each, z at +8) {
        c->z += shift;
        if (c->z + base < 0) { c->z = -base;  count++; }     // a corner below the ground is set on it, and stays
    }
    if (count > 3 && (op->flags & 2)) { free the piece;  return 0; }
    return 1;
}
```

So a piece **falls straight down with its corners kept above the ground**. A wall piece (corners above and below its centre) first folds its lower edge into the ground while the top falls with the centre; when the centre is down the speed (which keeps growing: the fall limit only caps it) carries the top corners to the ground too, and the wall lies flat. A flat piece (a roof) lands flat at once. When all four corners lie on the ground and the op's flag bit 1 is set (records `0x44a998`, `0x44aa30`, `0x44aa58`) the piece is removed there and then; without it (`0x44aa44`, `0x44aa6c`) it lies flat until its duration, darkening and fading. Bit 0, as in the gravity op, launches the fall from the direction's height times the speed, which is 0 here.

The pieces start where the parts stand: the tile's centre plus the descriptor's offset (`+0x14`, `+0x18`, `+0x1c`: x, y and height), the jitter of the offset callback where there is one, and the centroid of the part's four corners, the corners kept about the centroid.

The `0x44a998` pieces wait for 5 ticks before they start to fall; the tint ops darken from unit 40 or 30, the fade starts there too.

## Step 4: the turret's and the Drone's pieces (data only)

The turret tile's row `0x44a398` is `{ 0x44a380, 0, 0 }`: only class 1 parts of the gun make pieces, with record `0x44a380` (rate 1.0, duration 60, fade from 10): tint 3-30, then from unit 30 a speed op (to 0.1 a tick) and from 31 gravity (launching): the gun's pieces hang, darkening, for 30 ticks and then drift out and fall. The Drone throws the Heli's own pieces (row `0x44aa90`, records `0x44a850` and `0x44a864`). Both are in `tools/data/debris.json` (`turret_row`, and the Drone's row noted in `_source`) for [issues #75 and #76](https://github.com/alexdia25/openfire/issues/75) to use; nothing makes them yet.

## Applied in the port

- `tools/data/debris.json`: the five records, `tile_rows` (rows 4, 6 and 7), `turret_row`, and the turret's record. The importers copy it verbatim (`world/debris.json`).
- `tools/extract_explosion_records.py` and `tools/data/explosion_records.json`: op 17 is named `SHATTER` (it was `DRAW_LIST`).
- `ExplosionEffect3D` runs the op:

```gdscript
"SHATTER":
	shatter.emit(int(op[1]))
	_pc += 1
```

- `TerrainView3D._connect_tile_effect` hands the signal to the controller with the tile and the coastal id it had when the effect began (the id is cleared later by op 21), for both the destroy and the crush effects:

```gdscript
fx.shatter.connect(controller.shatter_tile.bind(tile, coastal_id))
```

- `MatchController.shatter_tile` is the loop of `FUN_0042b4e0` over the decoration's parts: the same `0x300` rule, the part's corners, offset, jitter and height, the sprite chosen as the decoration chose it (`DecorationField3D.part_sprite_id`), and a `DebrisPiece` per part.
- `DebrisPiece` has the bounce op: gravity, then the corners:

```gdscript
func _settle(height: float) -> bool:
	var base := height
	var shift := 0.0
	if height < 1.0 / 65536.0:
		base = 0.0
		shift = height
	var on_ground := 0
	for k in offsets.size():
		var o := offsets[k]
		var up := o.y + shift
		if up + base < 0.0:
			up = -base
			on_ground += 1
		if up != o.y:
			offsets[k] = Vector3(o.x, up, o.z)
			offsets_changed = true
	return on_ground > 3
```

`DebrisPieceView3D` rebuilds the quad when a corner moved. Checked by `tests/debris_check.gd` (the bounce on a wall and on a flat piece, with and without the end flag; a collapsing tile makes its marked parts and no others) and `tools/tests/tile_shatter_check.gd` (the real pack: the rows and records, the five records' SHATTER ops, the building of RFMAP001 shattering into its eight parts 24 ticks into the effect, and the pieces gone before their duration).

Port choices, marked: the team of the sprite is the tile's variant (the original passes the explosion object's team, not traced for tile effects), the tint colour and the roll axis are document 119's.

## Still open

- The piece's collision test while it moves (`FUN_0042c830`), and the 60-tick removal of a piece that is not on screen (document 119).
- The turret's and the Drone's pieces are not built (issues #75, #76).
- Whether the pieces of the building really show over the destroyed stage's art from the first tick: the pieces start at the old parts while the tile's state changes at once (`TILE_STATE` follows `SHATTER` in the same tick).
