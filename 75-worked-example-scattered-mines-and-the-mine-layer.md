# 75. Worked example: the mines lying about at the start, the MSV's mine layer, and radar bit 31

> **Update ([document 173](173-deterministic-sim-18-weapons-gun-mount-and-cooldowns)):** the mine layer fires cooldown + 1 ticks apart and places the mine in 16.16 (`FUN_0040d820`).

**Question:** document 60 traced the MSV's mines but noted a player-count test and left the level parameters open; document 69 left "tiles with bit 31 set" unexplained; document 73 found the level's `M` value.
What is `M`, when can the MSV lay mines at all, and what does bit 31 mean? Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## Step 1: bit 31 is "a mine is here"

`FUN_00409e30(x, y)` (the mine's constructor, document 60) decompiled again:

```c
if (FUN_0042f410(&pos) == 2) return 0;                       /* deep water: no mine */
mine = FUN_0042c290(0x4430c8, 0, x, y, 0, 0);
if (mine) { *(uint *)mine[7] |= 0x80000000;                  /* mine[7] = the tile the object stands on: set bit 31 */
            FUN_00412dc0(mine[7], 1); }                       /* repaint that tile's radar pixel */
```

and the radar painter (document 69) draws a coastal-id-free land tile with bit 31 in colour **0xc9** (a light purple). **So the radar shows mines**: every mine on land is a purple dot. The port now does this (`MatchController.mine_tiles`, `RadarView`).
In the port the tile is marked when the mine is made, and `LevelPreview.tile_colour` paints a marked land tile
`0xc9` ([document 69](69-worked-example-radar-bitmap-and-blips)):

```gdscript
# game/match_controller.gd -- FUN_00409e30's "*mine[7] |= 0x80000000"
func _on_mine_dropped(at: Vector2, dropper: Vehicle) -> void:
	var m := Mine.new()
	m.dropper = dropper
	mine_tiles[_tile_of(at)] = true
	...
```

That the bit is cleared when a mine explodes is assumed (`FUN_00409dd0` was not read for it): untraced.

## Step 2: `M`: mines scattered at the start (`FUN_0042a030`)

Document 73 found `M` in the level's `VHCL` chunk; the match start (`0x41ebd2`...) calls `FUN_0042a030(count)`:
`if (M != 0 && M != 0xff) count = M`; else, for **one player**, `if (M == 0xff && LEVL > 5) count = 4 * LEVL` (`0x41ec43-0x41ec68`); with two players `M` 0xff was forced to 0 by the parser, so none. `FUN_0042a030` (decompiled):

1. `DAT_00458d48..d50` = the home tile's x / y (`*DAT_0048c8b4 >> 21`, a pointer to the home position) minus and plus 2: a box.
2. **First list**: every tile with no coastal id, outside the 3 x 3 tiles around home, art bit 3 clear and art below `0x54`, and either art `0x49-0x53` (always) or a land art (0, 3, `0x34-0x48`) with a road-side neighbour (the tile above, below, left or right has art `0x49-0x59`).
3. It repeats `count` times: pick a random candidate (`FUN_0041d3d0`), place the mine at `x * 32 + rand(25) + 6, y * 32 + rand(25) + 6` units with `FUN_00409e30`, and cross the candidate off.
4. If mines are still owed, a **second list** (`FUN_0042a430`, decompiled: the same tests without the road-side rule) supplies them.

In the port:

```gdscript
# game/match_controller.gd
func _place_start_mines() -> void:
	var m := int(level.vehicle_params.get("M", 255))
	var count := 0
	if m != 0 and m != 255:
		count = m
	elif m == 255 and players == 1 and level.levl_value > 5:
		count = level.levl_value * 4
	if count <= 0:
		return
	var home := _tile_of(_player_spawn_px)
	for relaxed in [false, true]:   # the first pass (road-side tiles), then FUN_0042a430's relaxed list for what is left
		if count <= 0:
			break
		var cands: Array[Vector2i] = []
		for y in level.height:
			for x in level.width:
				if _mine_candidate(x, y, home, relaxed):
					cands.append(Vector2i(x, y))
		while count > 0 and not cands.is_empty():
			var i := randi() % cands.size()                 # FUN_0041d3d0
			var t := cands[i]
			cands.remove_at(i)                              # cross the candidate off
			var at := Vector2(t.x * pack.tile_size_px + (randi() % 25) + 6, t.y * pack.tile_size_px + (randi() % 25) + 6)
			if Water.class_at(level, pack, at) == 2:   # FUN_00409e30 refuses deep water
				continue
			_on_mine_dropped(at, null)
			count -= 1

func _mine_candidate(x: int, y: int, home: Vector2i, relaxed := false) -> bool:
	if level.get_coastal_id(x, y) != 0:
		return false
	if not (x <= home.x - 2 or x >= home.x + 2 or y <= home.y - 2 or y >= home.y + 2):
		return false                                        # inside the box around home
	var art := level.get_art_id(x, y) & 0x7F
	if (art & 8) != 0 or art >= 0x54:
		return false
	if art >= 0x49:
		return true                                         # 0x49-0x53: always
	if art != 3 and art != 0 and art < 0x34:
		return false                                        # not a land art
	if relaxed:   # FUN_0042a430 with its last argument 0: any such land tile
		return true
	for d in [Vector2i(0, -1), Vector2i(0, 1), Vector2i(-1, 0), Vector2i(1, 0)]:
		...
		var na := level.get_art_id(n.x, n.y) & 0x7F
		if na > 0x48 and na < 0x5A:                         # a road-side neighbour
			return true
	return false
```

When `FUN_00409e30` refuses a spot in deep water, the port still crosses the candidate off but does not count the
mine, so another candidate supplies it. Whether the original counts it was not read.

`M` in the 204 levels is 0 (none), 255 (default) or a count (RFMAP040: 25). Applied in `MatchController._place_start_mines`. Checked by `tools/tests/start_mines.gd`: RFMAP001 and 002 none (LEVL 0 and 1), RFMAP040 25, RFMAP100
(LEVL 8) 32.

**The random sequence, resolved.** `FUN_0041d3d0` runs on the same shared `rand()`/`srand()` state as everything else in the game (`FindDataXrefs.java 0x41d3d0` turns up dozens of unrelated callers: AI choices, sound picks, the camera). Document 44's tile-jitter table looked like a natural sibling
(same helper function, seeded from the level's own `tile_seed`) and the port originally seeded mine scatter the same way, on that assumption. Decompiling the jitter table's builder, `FUN_00436540`, in full shows that assumption is backwards:

```c
void FUN_00436540(undefined4 param_1)   // param_1 = tile_seed
{
  int saved = _rand();       // read (not consume) the CURRENT shared stream's next value first
  srand(param_1);            // reseed to tile_seed -- deterministic from here...
  for (256 entries) { ... 4x FUN_0041d3d0 calls per entry ... }
  srand(saved);              // ...and reseed back using the value the ORIGINAL stream would have produced
}
```

The tile-seeded reseed is deliberately temporary: the function borrows the RNG just long enough to build its own deterministic table, then hands it back reseeded from whatever the *real*, ordinary stream was already going to produce -- not from `tile_seed`. That real stream is `srand`-initialized once at program start (typically from the clock; not itself chased down here), so every *other* consumer of `FUN_0041d3d0` downstream of this point, mine scatter included (`FUN_0042a030` runs later, from match start, not level load), draws from a stream the level's own data never touches. There is no fixed "original sequence" for a per-level seed to reproduce -- the original's own mine layout is different every time you play the same level, exactly like a fresh `randi()` call. The port now uses plain `randi()` for mine scatter (no seeding), matching that behaviour instead of chasing a determinism the original doesn't have; the tile-jitter table is untouched (it is the one genuinely `tile_seed`-deterministic case, and is still seeded that way).

## Step 3: the MSV's layer is a two-player weapon

`FUN_0040d820` (document 60, step 2) begins `if ((keys & 0x60) != 0 && 1 < DAT_00442fbc)`, and `DAT_00442fbc` is the number of players (`CMP byte [0x442fbc], 2` at the two-player set-up, and the parser's `param_3 == 2`). In a **one-player game the MSV cannot lay mines**; in two-player the scattered mines are off and the
layer is on. The port had let the MSV lay mines in one-player play; it is now gated: `Vehicle.mine_layer_enabled` is `players > 1` (1 today), and `RF_DEBUG_MINES=1` forces it on for testing.

The layer's mines come from the player's byte `+0xbc` (a reserve): the creation code hands out `min(reserve, 10)` (document 73) and a docking MSV adds its unused mines back. **Where the reserve starts is not found** (found in [document 135](135-worked-example-two-player-endings-the-skulls-icons-and-the-per-player-block): the per-player block at `0x443010` holds 30, kept with two players; the one-player setup zeroes the player's reserve at `0x4095e7`, as document 73 said. The camera struct's `+0xbc = 0` in `FUN_00416cb0` is a different write).
Until the two-player mode exists the port gives the MSV its full 10 mines whenever the layer is enabled (untraced).

## Step 4: `unk4` and the pools

The parser's sixth value `unk4` (default 0xff, then `table[0x442fd8 + LEVL]`) goes to `FUN_00409ea0`, which builds two lists (one per team) of `min(unk4, 5)` records at `0x457f60` / `0x457fb0`, 32 bytes each. What the records are is untraced (a per-team pool of at most 5 of something). **Answered by [document 115](115-worked-example-the-drone-that-punishes-camping): they are the Drone pool; `unk4` is the number of Drones each team may have alive.**

## Not done

The reserve's real source; `unk4`'s pools; the mine's radar clearing. The original's random positions are resolved (Step 2, addendum): they are
provably not reproducible from level data, so the port doesn't try.

**Next:** the remaining open items in [the next-steps doc](NEXT_STEPS).
