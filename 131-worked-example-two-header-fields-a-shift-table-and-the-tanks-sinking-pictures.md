# 131. Worked example: two header fields, a shift table, and the Tank's sinking pictures

**Question:** two old open questions. [Issue #48](https://github.com/alexdia25/openfire/issues/48) asks about two parts of the file formats:
- the constant `.RFM` header bytes `0x04-0x07` (`"TM\0\x05"`) and `0x0C-0x0D` (`01 01`), [PORTING_PLAN 1.5](https://github.com/alexdia25/openfire/blob/main/docs/PORTING_PLAN.md);
- the `count * 8` byte table after `ART.CAR`'s CCB array at `0x23F24`, PORTING_PLAN 1.6.

[Issue #47](https://github.com/alexdia25/openfire/issues/47) asks what the Tank's "rotation" cels 218-240 are. Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## Step 1: who reads an .RFM header

Every reader of a map compares its first bytes with the magic `"WRL"` at `0x441034`. A byte search of RFIRE.BIN for that address finds seven references: `0x4046c6`, `0x4141b2`, `0x426708`, `0x428b03`, `0x428f06`, `0x42930a`, `0x429414`. Their functions are:

| Function | What it is | Header fields it reads |
|---|---|---|
| `FUN_00414130` | the level loader | magic, `+0x08` / `+0x0a` (to centre the map in 128 x 128), `+0x16`, `+0x40`, `+0x48`, then the chunks |
| `FUN_004266d0` | the level name for the list | magic, `+0x44 + +0x48` = file size, chunks |
| `FUN_004046a0` | the Level Selector's map picture (document 125), kept in `DAT_0048cc90` | magic, size; then `FUN_00426130` reads `+0x40`, `+0x48`, and `FUN_00404ad0` `+0x08` / `+0x0a` |
| `FUN_00428700`, `FUN_00428e20`, `FUN_004291a0`, `FUN_004293a0` | the progression registry (document 128) | magic, size, `+0x16`, chunks |

The loader, trimmed (`DecompileMany.java 0x414130`):

```c
if (memcmp(buf, "WRL", 4) || buf[0x40] == 0) goto reject;
if (players < 0) players = buf[0x16];
for (off = 0x50; off < *(uint *)(buf + 0x48); off += *(int *)(buf + off + 4)) ...   // the chunk table
x0 = (0x80 - *(ushort *)(buf + 8)) >> 1;   y0 = (0x80 - *(ushort *)(buf + 10)) >> 1;
```

No reader touches `+0x04..+0x07` or `+0x0c..+0x0d`. A capstone sweep of the whole code section finds no immediate `0x05004d54` (`"TM\0\x05"`) or `0x4c5257` (`"WRL"`), and the file has neither `"TM\0\x05"` nor any `.RFM` writer. The game never writes a map. **So the two constants are never read by the game.** They must come from whatever tool wrote the maps, and the PC game does not depend on them. A format tag and version (`"TM"`, 5) is a guess from the look of the bytes: no code says so. The 3DO's `.wor` maps have only an 8-byte header (`3DO support`, [#96](https://github.com/alexdia25/openfire/issues/96)), so they do not carry them either.

## Step 2: the table after the CCBs

`FUN_00424950` loads `Art\art.CAR` whole. `FUN_004248c0` then turns the file's offsets into pointers, including header `+0xc` (`*(base + 0xc) += base`). The loader keeps that pointer:

```c
DAT_0044964c = base + 0x10;                 // the CCB array (document 8)
DAT_00449650 = *(int *)(base + 0xc);        // the table at 0x23f24, now a pointer
DAT_0046aa1c = DAT_00449650 + 0x42e8;       // its entry 2141 (0x42e8 / 8)
```

Every use of `DAT_00449650` (`FUN_00406eb0`, `FUN_00411da0`, `FUN_00411f80`, `FUN_00417500`, and `DAT_0046aa1c` at `0x41233d` / `0x412489`) passes `table + 0x42e8` to `FUN_0041d4a0`. That is the entry for cel 2141, the cel those functions draw (`DAT_0044964c + 0x238b4` = CCB 2141). `FUN_0041d4a0` stretches a cel to a given size by setting its `HDX` and `VDY`:

```c
int FUN_0041d4a0(ccb, int *shift, int w, int h) {
  w <<= 4;
  if (!shift)          { ccb->HDX = w / ccb->Width;  ccb->VDY = h / ccb->Height; return; }
  ccb->HDX = shift[0] ? w >> shift[0] : w / ccb->Width;
  ccb->VDY = shift[1] ? h >> shift[1] : h / ccb->Height;
}
```

So an entry is two **shift counts**: dividing by the cel's width or height done as a shift when that side is a power of two, and 0 (a real division) when it is not. Checked against the file:

```python
def lg(n):
    return n.bit_length() - 1 if n > 0 and (n & (n - 1)) == 0 else 0
for i in range(count):
    w, h = ccb(i).Width, ccb(i).Height
    assert struct.unpack_from("<II", car, 0x23f24 + i * 8) == (lg(w), lg(h))
```

**All 2165 entries match.** The "mostly 5" is the 32 x 32 cels (1111 of them are `(5, 5)`), and 41 are `(0, 0)`. Entry 2141 is `(5, 1)`, for a 32 x 2 cel. The PC game has the table for every cel but uses it for that one only. Whether the 3DO game used it more is not traced (the 3DO `Art.carr` header's `+0xc` is not the CCB array's end; `tools/rf3do_cel.py`).

## Step 3: the Tank's cels 218-245

[Document 123](123-worked-example-the-splash-the-sinking-vehicle-and-the-ripple) already answered #47 while tracing issue #25. Cels 218-245 are the **Tank's sinking pictures** (top view). The sinking descriptor `0x43eb50` draws cel 218 with flag 8, and its init `FUN_00402b80` sets the variant:

```c
depth = -(obj->z >> 16);                                  // whole units under the water
if (limit <= depth || depth < 0) skip;                    // limit = record +0x158 = 14
draw->+8 = depth + (obj->team != 0 ? limit : 0);          // added to the cel of every flag-8 part
```

So cel `218 + depth + 14 * team`: 218-231 for the tan player and 232-245 for the green one. The registry has called them `vehicle.tank.sinking_top.<team>.NN` (code-verified) since then. The "hull shrinks and turns edge-on" look in the issue was the Tank sinking. The old 2D renderer that drew them as rotation frames no longer exists (no code mentions the old label).

What was still wrong is small. Cels 227-231 and 241-245, depths 9 to 13, all point at one picture (`SourcePtr 0x57158`) with no pixels, and the registry called them `reserved.blank.*`, as if nothing used them. They are drawn: a Tank 9 or more units down is drawn with an empty picture, i.e. not at all. The same holds inside the Jeep's and the MSV's blocks (Jeep green depth 0 is cel 476, as document 123 noted).

## Applied in the port

Nothing changes in the game: the port scales cels by their real size, and it never reads the two `.RFM` constants. Changes made:
- The format notes now say what the fields are (`tools/convert_rfm.py`, `tools/convert_car.py`, `importer/car_decoder.gd`):

```python
        0x04  4 bytes  constant "TM\0\x05" -- never read by RFIRE.BIN (issue #48, document 131): the
                       map authoring tool's own tag; the game's readers stop at "WRL\0"
        0x0C  2 bytes  constant 01 01 -- never read by RFIRE.BIN (issue #48, document 131)
...
    <dataoff> u32[count][2]  per cel {log2(Width), log2(Height)}, 0 where a side is not a power of two: shift
                             counts FUN_0041d4a0 uses to divide by the size when it scales a cel (issue #48,
                             document 131; all 2165 entries checked). Not needed to convert the art.
```

- The registry keeps the 35 blank sinking slots' ids, with a note saying which slot each is (`AUDIT14` in `tools/registry/classify_batch2.py`, mirrored by hand in `packs/registry/asset_ids.json`):

```python
AUDIT14 = [(_cel, _BLANK_IDS[_cel], "reserved",
            "100% transparent, but drawn: " + _note.split(": cel ")[0].replace("picture", "slot") + " -- an empty picture, so the vehicle "
            "is not drawn at that depth (FUN_00402b80; document 123)", "code_verified")
           for _cel, _id, _cat, _note, _conf in AUDIT13 if _cel in _BLANK_IDS]
```

For example, cel 227 now reads "100% transparent, but drawn: the tank sinking slot (top view), tan player, depth 9 -- an empty picture, so the vehicle is not drawn at that depth". The packs do not change: importer parity has no differences, and `water_view_check`, `leftover_sprite_tables_check` and `vehicle_definitions_check` pass.

**Next:** back to the [issues list](https://github.com/alexdia25/openfire/issues).
