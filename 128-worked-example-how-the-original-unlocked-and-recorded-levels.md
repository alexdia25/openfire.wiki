# 128. Worked example: how the original unlocked and recorded levels

**Question:** how did Return Fire (Windows 95) order, unlock and remember levels? What does it save, where, and what does the Level Selector do with it? (Issue #92; it answers the "icons" and "Training / Tournament" questions left open by [document 125](125-worked-example-the-level-selector-and-its-map) and [document 122](122-worked-example-the-front-end-the-original-returns-to).)

**Short answer:** progress lives in the **registry**, not a file. Level 1 is open at first run; a level's nine radio buttons are enabled one after another; finishing a level's maps opens the next. Each map has a 32-byte record with a "done" mark and a start counter. Nothing here is about the player's name: a record is per Windows user and per game mode (one player or two).

The strings come from the string table of `RFIRE.BIN` (`tools/rf_strings.py`, a `pefile` dump of `RT_STRING`): `0x138f` = `Software\Silent Software, Inc.\Return Fire\1.0`, `0x139b` = `Levels`, `0x139c` = `Active`, `0x139d` = `Numb`, `0x13a0` = `Installed Path`. The table of 0x14-byte names at `0x4496bc` is `1Player`, `2Player` (0x4496d0, 0x4496e4), `Level1` ... `Level9` (0x4496f8 ...), `AddOns` (0x4497ac).

## Step 1: the layout in the registry

Every function below builds its key with `wsprintfA(key, "%s\%s\%s\%s", 0x138f, 0x139b, &DAT_004496bc + mode * 0x14, "Level" + n * 0x14 ...)`, where `mode` is the byte at `+0x25b` of the game-info struct `0x48adb0` and `n` the byte at `+0x25a`. So:

```
HKCU\Software\Silent Software, Inc.\Return Fire\1.0\Levels\<1Player|2Player>\Level<n>
    Active   REG_DWORD   CRC16("Level<n>")                    the level is unlocked
    Numb     REG_DWORD   ~(number_of_maps << 17)              how many maps the level has
    <map>    REG_BINARY  32 bytes, the record below           one per map
HKLM\... (same path)
    <map>    REG_DWORD   best time in seconds                 1-player wins only
```

**`mode`** is the Player Selector's choice (dialog 2001, procedure `FUN_00425d00`): the Training radio (`0x3ea`) sets `+0x25b = 1`, the Tournament radio (`0x3eb`) sets 2 and shows the second name field. **Training is one player, Tournament is two** (Brown and Green), and each has its own progress tree. The selector's own `OK` (`FUN_00425d00`, command 1) writes the mode, and if it changed, resets the current level to the highest unlocked one (`FUN_004280b0`) and creates that level's `Active` value.

The "CRC16" is the same routine everywhere (`FUN_004272e0`):

```c
crc = 0xffff;
for each byte b: for 8 bits: { if ((crc ^ b) & 1) crc ^= 0x10810; crc >>= 1; b >>= 1; }
return (crc >> 8) | (crc << 8);
```

and a record is sealed with `check = (~crc << 16) | crc` over its first 0x1c bytes (`FUN_004269b0`). A record that fails the check is treated as empty: **the checksum only guards against hand-editing the registry; it is not a rule of the game.**

## Step 2: the record

`FUN_00428e20` (called when the selector fills a level, and `FUN_00426f70`, the same for a first-time level) scans the folder's `*.RFM` files and writes one value per map. Written as `RegSetValueExA(key, name, 0, REG_BINARY, rec, 0x20)`:

| offset | what | where |
| --- | --- | --- |
| `+0x00` | dword `0x20` | initial value |
| `+0x04` | the map's 8.3 file name, 16 bytes | `lstrcpyA(local_3c, cAlternateFileName)` |
| `+0x14` | **done mark**: `CRC16(map name)` once the map was won, else 0 | `FUN_00427340` below |
| `+0x18` | **start counter**, +1 every time the map is started from the selector | `FUN_004267a0` (called by OK, `0x425b1b`) |
| `+0x1c` | the check | `FUN_004269b0` |

A file counts only if its header says it is this mode's: `FUN_00404960` loads it, `lstrcmpiA(file, "WRL")` checks the magic (the string at `0x441034`), `*(int*)(f + 0x48) + *(int*)(f + 0x44) == file size`, and **the byte at `+0x16` (the map's player count) equals `mode`**. A registry value whose file is gone or is the wrong player count is deleted (`RegDeleteValueA` in `FUN_00428700`). So the list is the files on disk, with the registry only adding their state.

The list icon is the record's state (`FUN_00424f60`, `LVITEM.iImage = local_60`):

```c
if (record valid && crc16(name) == record.done)      state = 1;   // won
else if (record valid && record.starts > 0x13)        state = 2;   // started 20 or more times
else                                                   state = 0;
```

The three 16 x 16 icons are bitmap resource `0x7da` (the picture, 4 bits a pixel) and `0x7d9` (the mask, 1 bit), added with `ImageList_Add(himl, 0x7da, 0x7d9)`. They are small globes: a plain one (not done), one with a check mark (won) and one with a cross (started 20 times); the state is the image index (`LVITEM.iImage`). `tools/extract_list_marks.py` and `RFExtras.list_marks` write them as `ui/list_marks.png`, and `UiSkin.marks` cuts the strip in three.

## Step 3: what unlocks a level

**The first run.** `FUN_00424d40` (called once from `FUN_0041a400`, the start-up) creates the Levels key and writes `Active` for the level `FUN_004280b0(1)` returns. That function lists the subkeys `Level1`...`Level9` whose `Active` equals `CRC16(name)` and returns the highest index + 1; with none it returns 1. **So a new player has exactly Level 1.**

**What the selector enables** (`FUN_00427b40`, run on `WM_INITDIALOG` of dialog 2002): it disables radios `Level2`...`Level9` (ids `0x3ec`-`0x3f3`), then for every `LevelN` subkey with a valid `Active`, enables radio N **if `Level(N-1)` also has a valid `Active`** (Level 1 is never disabled). So the radios open one after another, never skipping.

**What opens the next level.** After a game ends, the front end (`0x421fe0`, document 101) runs `FUN_00428340` and then `FUN_00427340(winner + 1, 0x48adb0)` before it posts "New Game" (`0x3eb`) to itself:

```c
// FUN_00427340 (the second half; `n` = +0x25a, `mode` = +0x25b)
record(current map).done  = CRC16(current map name);          // mark it won
if (n < 9 && FUN_00426a10(Levels\mode, "Level" + n, mode)) {  // the level is complete
    if (Level(n+1).Active != CRC16("Level(n+1)")) {
        create Level(n+1); Level(n+1).Active = CRC16("Level(n+1)");
        n += 1;                                                // the selector opens on the next level
    }
}
```

`FUN_00426a10` counts the level's maps in state 1 or 2 (a map done, or started 20 times, counts) and compares with `Numb`: **one player needs every map of the level; two players (`param_3 == 2`) need just one.** `FUN_00427b40` repeats the same unlock when the selector opens, as a safety net, and refills a level that has no records.

So: **finish all the maps of Level n (or start the stragglers 20 times) and Level n+1 appears; "Level 9" is last.** "Add-Ons" (radio `0x3f4`, level 10) is never locked: the list is the `*.RFM` files directly in the install folder (`HKLM\Software\Silent Software, Inc.\Return Fire.0\Installed Path` plus a `\`, `FUN_00428700` and `FUN_00428e20` with that path: the install folder itself, not `WORLDS`), filtered by player count the same way, and has no unlocking.

## Step 4: the best time, and the Hall of Fame

`FUN_00428340` (1 player only) keeps the fastest win of each map: `HKLM\...\Levels\1Player\Level<n>\<map> = elapsed_ms / 1000` is written when absent or when the new time is lower; the selector shows it as `h:mm:ss` or `m:ss` in the list's second column (`FUN_00428490`). `FUN_00401470(winner)`, called in the same place, is the Hall of Fame updater: for one player it returns at once unless the winner is player 0 (`CMP [EBP+8], EAX; JNZ`), then uses the names at `+0` and `+0x29` of the struct. The tables are the subject of issue #84; they are not traced here.

## Untraced, or odd

- **A lost game also marks the map done.** `FUN_00427340` never reads its first argument (`winner + 1`): no instruction of it uses `[EBP+8]`, and a one-player loss ends through the same `FUN_004225d0(-1)` and the same front-end handler as a win (document 95). By the code, losing a map counts as finishing it (re-read at `0x422160` and `0x421fe0`: the flag `[0x449528]` is only tested for non-zero, never the winner). I did not run the original to confirm; the Hall of Fame updater does check the winner, so it may be on purpose or an oversight. **The port does not copy it**: a loss never marks a map done.
- The gate on `FUN_00428340` (`param_2 == 1`, computed in the handler from a register `EBP + 1`) and the `0x48b010 & 1` test before the automatic "New Game" are not traced.
- The list's sort order (`FUN_00427840`, the `LVM_SORTITEMS` callback), `FUN_00428600`, `FUN_004262b0`, `FUN_00426130` and `FUN_004291a0` are not read.

## Applied in the port (issue #103)

The registry is not copied. `Progression` (`game/progression.gd`) reads the pack's `ui/progression.json`, and `ProgressStore` keeps the records in `user://progress.json` (per pack, game mode and level: `done`, `starts`, `best_s`). The engine has no rule of its own: a level that no rule names is open, a pack with no file has no progression. A rule is `{"requires": <group or level, or a list>, "need": "all" | "any" | n}`, a group is a list of levels or `{"difficulty": n}`, and `"locked": "show" | "hide"` and `"started_counts": n` are the other two switches. A mode (the level select's player count) may replace the rules.

What `FUN_00427340`, `FUN_00426a10` and `FUN_00427b40` do above is this declaration, which the importers write from `tools/data/ui_progression.json` (generated, 9 groups):

```json
"groups": {"L1": {"difficulty": 1}, ..., "L9": {"difficulty": 9}},
"unlock": {"L2": {"requires": "L1", "need": "all"}, ..., "L9": {"requires": "L8", "need": "all"}},
"modes": {"2": {"unlock": {"L2": {"requires": "L1", "need": "any"}, ...}}},
"started_counts": 20, "locked": "show"
```

and the engine's side of the original's three rules:

```gdscript
# a map is done: won, or started often enough (the record's +0x18 counter above 0x13)
func state(level: String, mode: int) -> int:
	var r := ProgressStore.record(_pack_id, mode, level)
	if bool(r.get("done", false)):
		return 1
	var n := int(_view(mode).get("started_counts", 0))
	return 2 if n > 0 and int(r.get("starts", 0)) >= n else 0

# FUN_00426a10: every map of the level (one player), any one (two players), or n
var need: Variant = rule.get("need", "all")
if need is String and need == "any":
	return done >= 1
if need is String:
	return done == members.size()
return done >= mini(int(need), members.size())
```

`GameFlow` writes the records: `start_level` counts a start (the original's OK button, `FUN_004267a0`), `_on_level_won` marks the level done and keeps the lowest time, and `_on_level_lost` writes nothing (the user's decision above, so the original's loss quirk is not copied):

```gdscript
func _on_level_won(_winner_idx: int, level_id: String) -> void:
	if _progression != null:
		_progression.record_won(level_id, _mode, int(round((Time.get_ticks_msec() - _level_t0_ms) / 1000.0)))
```

`LevelSelectScreen` lists a locked level greyed out with "(locked)" (the original disabled its radio button, `FUN_00427b40`) or leaves it out when the pack says `"hide"`, selects the first level that can be started, draws the state with the original's three globe icons (extracted from `RFIRE.BIN`, resources `0x7da` / `0x7d9`; the engine's own ring / disc / half disc when a pack has none), and shows its status (Incomplete, Completed) and the best time beside the map. **Port choices, not traced:** the best time is the wall-clock time since the level was entered (the original's counter `DAT_0043e1e8` is not traced); a group with no level in a mode counts as met (the original would never open the next level there); `GameSettings.unlock_all` / `RF_UNLOCK_ALL=1` opens everything for testing.

Checks: the engine's `tests/progression_check.gd` (rules, the store, a loss, hide, unlock_all) and openfire's `tools/tests/progression_pack_check.gd` (the real pack: Level 1 is RFMAP001 alone; winning it opens exactly Level 2's 12 maps; 20 starts count).

## The design that led to it


The port should not copy the registry. The original is **one configuration** of a general idea, and the user's direction (2026-10-11) is that progression must be flexible: levels can have a "completed" precursor, a game may not show levels until they unlock, and Return Fire's own rules are only what its pack declares. So the engine should offer, as pack data (read by the level select the way `MenuDef`, [document 127](127-worked-example-the-front-end-menus-as-pack-data), already is):

- a **per-level unlock rule**: no rule (always open), or "these levels completed" (all, or any), with a **group** concept so "every map of Level n" and "any one map" are both expressible;
- whether a **locked level is shown** (greyed) or **hidden**;
- what **counts as completed**: a win, never a loss (user, 2026-10-11: a lost game must not mark a map done, so the original's reading below is not copied); "started n times" is an optional switch, which Return Fire's pack turns on at 20;
- a **saved record** per level (done, start count, best time) kept in the player's save, one tree per game mode.

Return Fire's pack would declare: Level 1 open, Level n+1 needs "all maps of Level n completed or started 20 times" (one player) / "any map of Level n completed" (two players), locked levels disabled and shown, Add-Ons open. This is what the section above built (issue #103); the Add-Ons list is issue #101.
