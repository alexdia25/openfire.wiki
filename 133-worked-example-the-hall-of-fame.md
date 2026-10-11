# 133. Worked example: the Hall of Fame

**Question:** what did the original's "High Scores" (the Game menu's command `0x3ed`, dialog 104 "Return Fire Hall of Fame") keep, when did it write it, and where? (Issue #84; [document 122](122-worked-example-the-front-end-the-original-returns-to) listed the dialog and left everything else untraced; [document 128](128-worked-example-how-the-original-unlocked-and-recorded-levels) met its updater.)

**Short answer:** a file of two tables. **Training** (one player) keeps the fastest win of each map, with the winner's name; **Tournament** (two players) keeps a tally of wins and draws for each pair of players. Both are updated when a game ends, and the Training one only on a win.

## Step 1: the file and where it lives

`FUN_00402a50` opens the dialog (`DialogBoxParamA(.., 0x68, .., FUN_004025f0)`), but first reads the registry value `HKLM\Software\Silent Software, Inc.\Return Fire\1.0\High Scores` (string `0x1399`) into the path buffer at `0x43e0d0` (whose built-in text is `C:\WINDOWS\RFire_HS.XXX`, a placeholder). **If the value is missing it shows message `0x6b` instead** ("To set up your high score file, please remove the CD-ROM from your CD drive and re-insert it."): the CD's setup creates the value, so the Hall of Fame exists only on a machine that ran it.

The file is lightly obfuscated, the same loop wherever it is read or written (`FUN_00401470`, `FUN_004025f0`):

```c
// read: for (i = 0; i < size; i++) buf[i] = (buf[i] - "retufire"[i & 7]) ^ 0x5a;      // key at 0x43e1f8
// write: buf[i] = "retufire"[i & 7] + (buf[i] ^ 0x5a);
```

and the decoded file starts with a 0x1c-byte header: `+0` the header size (0x1c), `+4` the signature `"rfhs"` (`0x43e1d8`; a file without it is thrown away), `+0xc` the number of Training records, `+0x10` their size (0x48), `+0x14` the number of Tournament records, `+0x18` their size (0x50). The Training records follow the header, then the Tournament ones.

## Step 2: the records

```
Training record, 0x48 bytes                     Tournament record, 0x50 bytes
+0x00  u16  level (1-9; 0x7f = none)            +0x00  name 1   (33 bytes)
+0x02  map name, 33 bytes                       +0x21  name 2   (33 bytes)
+0x23  winner's name, 33 bytes                  +0x44  u32  wins of name 1
+0x44  u32  time in milliseconds                +0x48  u32  wins of name 2
                                                +0x4c  u32  draws
```

The dialog's columns are the string-table entries `0x46`-`0x4f` (`tools/rf_strings.py`): **Level, Map Name, Winner, Time** for Training and **Player 1, Wins, Player 2, Wins, Draws, Total Games** for Tournament (`FUN_00401bf0`, `FUN_00401ef0`). The level cell shows `X` for `0x7f`; the time is `"%2d:%02d"` under an hour and `"%2d:%02d:%02d"` from one hour; Total Games is the three counters added. The list opens on Tournament if the current game has two players, else Training, and a click on a column header sorts by it (`FUN_00402210`, the toggle flags at `0x43e288`).

## Step 3: when a record is written

`FUN_00401470(winner)` runs once when a game is over (the front end calls it right after the end-of-match handler, document 128). It returns without writing when:

```c
if (players == 0 || players > 2) return;                       // DAT_00442fbc
if (players == 1 && winner != 0) return;                        // a one-player game counts only when won
if (name1[0] == 0) return;                                      // DAT_0048adb0: no name, no record
if (players == 2 && name2[0] == 0) return;                      // DAT_0048add9
```

**One player.** The record's map name is the level file's name without folder and extension, cut to 0x20 characters; its level is `LEVL + 1` (`DAT_00442fc0 + 1`), but **`0x7f` when the game was not started from the Level Selector's nine levels** (`DAT_0048b010 & 1` is set by `FUN_00421ba0` after the selector and cleared for Add-Ons). The time is `DAT_0043e1e8`. The existing records are scanned in order; a record with the same level and map name is replaced only if the new time is lower (`record.time <= new.time` keeps it); otherwise the new record is inserted before the first record of a higher level, so the Training list stays in level order.

**Two players.** The two names are put in alphabetical order (`lstrcmpA(name1, name2) < 0`); if they were swapped, a winner of 0 or 1 is turned round (`winner ^ 1`). The pair's record gets +1 on name 1's wins (winner 0), name 2's wins (winner 1) or the draws (anything else); a pair not in the file yet is appended.

**The time** is `FUN_00401420`: `DAT_0043e1e8 = timeGetTime() - DAT_0043e1f0 - DAT_0043e1e4`, where `FUN_00401400` (called at `0x41ec74`, the game's start) sets `DAT_0043e1e4` to the time then and `DAT_0043e1f0` to 0, and `FUN_00401450` adds each pause's length to `DAT_0043e1f0`. So **it is the real time since the start, minus the pauses**, and it is the same number document 128's best time (seconds, in the registry) uses. `FUN_004225d0` takes the reading at the moment the match ends.

## Applied in the port

`HighScores` (`game/high_scores.gd`) keeps the two tables in `user://highscores.json` (per pack: `training` and `tournament` lists; no obfuscation, no registry value). The rules are the traced ones:

```gdscript
# Training: the fastest win of each level and map, in level order
for i in rows.size():
	var r: Dictionary = rows[i]
	if int(r["level"]) == level and String(r["map"]) == map:
		if int(r["time_ms"]) <= time_ms:
			return false   # not faster than the record
		r["winner"] = winner
		r["time_ms"] = time_ms
		...
	if int(r["level"]) > level:
		at = i
		break
rows.insert(at, {"level": level, "map": map, "winner": winner, "time_ms": time_ms})

# Tournament: the pair alphabetical, the winner follows the swap
if not a < b:
	a = second
	b = first
	if result == 0 or result == 1:
		result = 1 - result
```

`GameFlow._on_level_won` records a one-player win (`HighScores.record_win(pack id, the level's difficulty, level id, GameSettings.player_name_1, time_ms)`); a loss writes nothing. The time is `Time.get_ticks_msec() - level entered - the time mid-level scenes held the level` (the original's start point is not traced, see below).

`HighScoresScreen` (`game/high_scores_screen.gd`) is the dialog: two tab buttons (Training, Tournament), a list view with the original's columns, header clicks that sort (a second click turns the order round), Close; it opens on the tab for the game's player count. It is a front-end screen a pack declares (`"type": "high_scores"`, [document 127](127-worked-example-the-front-end-menus-as-pack-data)); the Return Fire pack's `ui/menus.json` (`tools/data/ui_menus.json`, written by both importers) adds **High Scores** to the main menu and declares the screen as "Return Fire Hall of Fame". The Win95 skin gained a list view (sunken field, raised header buttons, navy selection).

**Port choices, not traced:**
- The level cell holds the level's difficulty always; the original's `X` for a game not started from the nine-level selector is supported by the table (`HighScores.NO_LEVEL`) but nothing writes it yet.
- The two player names are `GameSettings.player_name_1` / `_2` (`Brown` and `Green`, the original's Player Selector labels; `user://settings.cfg`, `[players]`). The selector itself, where the player types them, is issue #85.
- Two-player games do not exist in the port yet, so nothing writes the Tournament table (`HighScores.record_match` is tested and ready).
- Where the original's timer starts relative to the hangar and the level's intro is not traced (the call at `0x41ec74` is in the game start); the port's starts when the level is entered.

Checks: the engine's `tests/high_scores_check.gd` (the records, the pair order and winner swap, the screen, sorting, a win in the flow, a loss writes nothing) and `tools/tests/hall_of_fame_pack_check.gd` (the real pack's menu declares the screen).
