# 123. Worked example: the Level Selector and its map

**Question:** the original shows a map and a difficulty level for each level as it is picked. How? (Issue #83; the port's preview was its own design until this.)

## Step 1: the dialog

`FUN_00424c80` runs the new-game dialogs: `DialogBoxParamA` with resource `0x7d1` (2001, the Player Selector, procedure `FUN_00425d00`) and then `0x7d2` (2002, the **Level Selector**, procedure `FUN_00425490`). Dialog 2002 (`RFIRE.BIN` resources) has nine radio buttons "Level 9" to "Level 1", an "Add-Ons" radio, a list view and OK / Cancel / Help; the map is not a control: the procedure draws it itself. On `WM_INITDIALOG` it loads `ART\2X2.RFA`, makes a 260 x 260 bitmap (`0x104`; the dialog's own paint, `WM_PAINT`, blits it at a fixed position), and checks the radio of the saved level (`0x3eb`-`0x3f4`).

## Step 2: "Level n" is the difficulty

Picking a radio sets the byte at `+0x25a` of the dialog's state to n (1-9; Add-Ons = 10) and fills the list (`FUN_00424f60`) with the maps of that level: the files of `WORLDS\1Player\LEVELn` or `WORLDS\2Player\LEVELn` (the format strings at `0x4497d8` / `0x4497e4`, with the folder names at `0x4496bc`: `1Player`, `2Player`, `Level1` ...). On the disk the nine folders hold the 204 maps; **every map in `LEVELn` has `LEVL` = n - 1**, checked on all 204: so "Level 1-9" is the difficulty number of document 101 (`LEVL`, 0-8) plus one, and the campaign order is by folder (1Player: 1, 11, 12, 14, 16, 18, 17, 17, ... maps per level; RFMAP001 alone in Level 1). The list items carry a small icon (image list from bitmaps `0x7d9` / `0x7da`) from a per-map record kept in the registry under the user's key (a checksum-guarded record per map, tested with a CRC); the three icon states are not decoded: the registry record is the player's saved progress.

## Step 3: the map

When a list item is selected (`WM_NOTIFY`, code -101), the handler builds the file's path, loads the .RFM (`FUN_004046a0`, which checks the file's magic and that the chunk table ends where the file does) and calls `FUN_00426130`:

```c
tiles = file + *(int *)(file + 0x48);               // the 128 x 128 raw tile bytes
for (y = 127; y >= 0; y--)                           // a bottom-up DIB, 256 x 256, 8 bits
  for (x = 0; x < 128; x++) {
    b = *tiles++;                                    // 0 .. 239
    p = ((b / 20) * 40 + b % 20) * 2;                // a 2 x 2 pattern of ART\2X2.RFA
    dib[row     ][2x], [2x+1] = pattern[p],      pattern[p + 1];
    dib[row - 1 ][2x], [2x+1] = pattern[p + 40], pattern[p + 41];
  }
StretchDIBits(bitmap, 2, 2, 256, 256, ...);          // inside the 260 x 260 bitmap's 2-pixel border
```

`ART\2X2.RFA` is a 40 x 24 bitmap with its own palette: 20 x 12 two-by-two patterns, one for each raw tile byte. **The map is the level's raw tile grid, two pixels a tile**, so every tile byte of the file shows, including the spawn and candidate markers (`0x39`, `0x4D`, `0xB4`, `0xDC`). It is not the radar's colour table (document 69). The result for RFMAP001 is a sandy island with grass patches in a blue sea.

## Applied in the port

```python
# tools/extract_level_previews.py
b = tiles[y * 128 + x]
bx, by = (b % 20) * 2, (b // 20) * 2
for dy in (0, 1):
    for dx in (0, 1):
        img.putpixel((x * 2 + dx, y * 2 + dy), pat.getpixel((bx + dx, by + dy)))
```

Both importers write `levels/<NAME>/preview.png` (`RFExtras.level_previews` is the GDScript mirror; the parity check covers it). `LevelSelectScreen` shows it in a second window beside the list (the engine falls back to the radar-coloured `LevelPreview` when a pack has no picture), with "Difficulty: level n" (`LEVL` + 1), the players and the size.

## Still open

- The Level Selector's own structure (the nine radios, the Add-Ons list, Training/Tournament saved progress): issue #83. Since the folders give the order, the campaign order is known now.
- The list icons and the registry record.
