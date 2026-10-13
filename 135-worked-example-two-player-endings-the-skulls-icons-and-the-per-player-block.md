# 135. Worked example: two-player endings, the skull's icons and the per-player block

**Question:** [document 134](134-worked-example-the-two-player-screen) left four questions open (issue #116):

- How the two-player skull, loss and win play out.
- Whether the victory ribbon covers the whole screen.
- What `FUN_00416ab0`'s view box is for.
- Whether `0x443010` is the per-player starting data.

Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET). For a whole-binary sweep, a short capstone script walks every executable section of `RFIRE.BIN` and prints each operand with a given displacement or absolute address. Ghidra's listing only covers code that a session has already disassembled.

**Short answer:**

- **After a death, `FUN_0040b260` decides between three outcomes.** A player who still has a Jeep chooses a vehicle again. In two-player, a player with no Jeep keeps playing with whatever is left, a player with nothing left sits out until the match ends, and if neither player has a Jeep the match ends with no winner, which the Hall of Fame counts as a draw.
- **The ribbon covers the whole screen** in both modes.
- **The view box only scales the camera's look-ahead**, which is 0 for every vehicle, so it has no effect.
- **`0x443010` is the per-player starting block.** The level loader writes each player's vehicle counts into it, and its built-in mine reserve is **30**, which the two-player game keeps; the one-player setup zeroes it (corrected below).

Along the way, the skull's untraced **icon row** turned out to be the level's starting count of the dead vehicle's type, with the spent ones crossed out. Cel 2120, registered as a "camo swatch", is the Heli's icon.

## Step 1: who is still in the game, `FUN_0040b260`

Phase 4 of the skull (`0x4188c0`, [document 88](88-worked-example-the-loss-sequence-and-the-laughing-skull)) calls this after 201 ticks. Decompiled (`DecompileMany.java 0x0040b260`):

```c
p = (player != 0);
jeeps = byte[0x48c939 + p * 0xd0];            // the player's Jeep stock (+0xb9)
v = DAT_0048c7b8[p];                          // the player's current vehicle object
if (v && serial[p] == v->+8 && *v->+0x14 == 1 && **v->+0x60 == 1) jeeps++;   // ... still alive and a Jeep
if (jeeps != 0) return 3;
if (DAT_00442fbc < 2) return 0;               // one player
q = (player == 0);                            // the OTHER player, counted the same way
jeeps = byte[0x48c939 + q * 0xd0] (+ 1 for a live Jeep);
if (jeeps == 0) return 0;
stock = player ? 0x48c950 : 0x48c880;
if (stock[0xb8..0xbb] all 0) return 1;
return 2;
```

The caller (`0x4188c0`) uses the answer like this:

```c
r = FUN_0040b260(player);
if (r == 0) { FUN_0040b370(-1); return; }                  // FUN_004225d0(-1): the match ends, winner -1
if (r == 1) { +0xd8 = 0x3bffff; handler = 0x418a50; +0xbc = 0x10000; +0xcc = -0x10000; }
else        { +0xd8 = 0; +0xbc = 0x10000; handler = 0x4189a0; }   // phase 5: fade the skull, choose a vehicle
```

![FUN_0040b260's answers: 3 with a Jeep; 0 with one player and no Jeep, or when neither player has one; 1 when the other has a Jeep and this player has nothing left; otherwise 2](images/135-who-is-still-in.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  A(["FUN_0040b260(player), skull phase 4"]) --> J{"this player has a Jeep?<br/>(stock, or driving one)"}
  J -- yes --> R3["3: choose a vehicle again<br/>(phase 5)"]
  J -- no --> P{"two players?"}
  P -- no --> R0["0: FUN_0040b370(-1)<br/>the match ends, winner -1"]
  P -- yes --> O{"the other player<br/>has a Jeep?"}
  O -- no --> R0
  O -- yes --> S{"this player's four<br/>stock bytes all 0?"}
  S -- yes --> R1["1: out until the match ends<br/>(0x418a50)"]
  S -- no --> R2["2: choose a vehicle again,<br/>to defend or hunt the Jeep"]
```

</details>

*Translation:* the flag can only be carried home by a Jeep ([document 57](57-worked-example-flag-and-match-end)), and the rule follows from that:

| case | answer | what happens |
| --- | --- | --- |
| the player has a Jeep (in stock or still driving) | 3 | choose a vehicle again (phase 5) |
| one player, no Jeep | 0 | the match ends, winner -1: the loss of [document 95](95-worked-example-after-the-skull-the-choice-and-the-loss) |
| two players, neither has a Jeep | 0 | the match ends, winner -1: nobody can win any more |
| two players, the other has a Jeep, this one has no vehicle at all | 1 | this player is out (Step 2) |
| two players, the other has a Jeep, this one has other vehicles | 2 | choose a vehicle again, to defend or to hunt the other Jeep |

**The draw.** Winner -1 is not 0 or 1, so `FUN_004225d0`'s end handler skips the ribbon and goes straight to its last fade and the front end ([document 92](92-worked-example-what-happens-after-the-flag-comes-home), states 0 and 6). The Hall of Fame counts any winner other than 0 or 1 as a draw ([document 133](133-worked-example-the-hall-of-fame)).

*In the port* `FUN_0040b260` is `MatchController.death_outcome`. Which type carries the flag comes from the vehicle
definitions (`flags.carries_flag`), not from type number 1:

```gdscript
# game/match_controller.gd
func _carriers(ps: PlayerSlot) -> int:
	var n := 0
	for t in ps.stock.size():
		if bool(pack.vehicle_value(t, "flags.carries_flag", false)) and ps.stock[t] != 0:
			n += 1                                         # the Jeep stock byte
	var v := ps.vehicle
	if v != null and is_instance_valid(v) and v.alive and v.carries_flags():
		n += 1                                             # ... + 1 for a live Jeep
	return n

func death_outcome(ps: PlayerSlot) -> int:
	if _carriers(ps) > 0:
		return 3
	if players < 2:
		return 0
	var other: PlayerSlot = null
	for o in slots:
		if o != ps:
			other = o
	if other == null or _carriers(other) == 0:
		return 0
	for c in ps.stock:
		if c != 0:
			return 2
	return 1
```

and phase 4 (`0x4188c0`) uses it as the caller above does:

```gdscript
# game/match_controller.gd, the death phases
elif ps.death_phase == 4:
	ps.skull_timer_raw += SKULL_TIMER_RATE_RAW
	ps.row_fade = minf(ps.row_fade + ROW_FADE_PER_TICK, 1.0)
	if ps.skull_timer_raw > 0x3bffff:
		var outcome := death_outcome(ps)
		if outcome == 0:
			ps.death_phase = 0
			_end_without_winner()                          # FUN_0040b370(-1)
			return
		if outcome == 1:
			ps.death_phase = 6                             # 0x418a50
			ps.skull_timer_raw = 0x3bffff
			ps.out_ticks = 0.0
			ps.row_fade = 1.0
			return
		ps.skull_timer_raw = 0                             # +0xd8 = 0
		ps.skull_alpha = 1.0
		ps.death_phase = 5                                 # 0x4189a0
```

## Step 2: the player who is out, `0x418a50` → `0x418af0` → `0x418c70`

```c
// 0x418a50: +0xcc counts up from -1.0 at 0x51e a tick (50 ticks)
+0xcc += dt * 0x51e;
if (+0xcc >= 0) { +0xcc = 0; +0x3a = 0; +0xbc = 0; handler = 0x418af0; +0x3b = 2; }
FUN_00422e00(view, cel 2141, +0xbc);          // the view's darkening by its brightness (document 88)
FUN_00418510(state, 0x10000);                 // the skull, opaque

// 0x418af0: brightness back up over 50 ticks, drawing FUN_00418b50 every tick
+0xbc += dt * 0x51e;
if (+0xbc > 0xffff) { +0xbc = 0x10000; +0x3b = 2; handler = 0x418c70; }
FUN_00418b50(state);

// 0x418c70: two more frames of FUN_00418b50, then nothing
if (+0x3b > 0) { FUN_00418b50(state); +0x3b--; }
```

`FUN_00418b50` draws the darkening, then the skull, and then **four vehicle icons in a 2 x 2 grid, each crossed out**. The cels come from `0x449378` = 2104, 2114, 2120, 2109 (Tank, MSV, Heli, Jeep). Their offsets are the bytes at `0x449388` = (8, 0), (36, 0), (8, 16), (36, 16). The grid's origin is the view position plus (-35, 10) (`0x4492f8`, `0x4492fc`) plus half the skull cel's height (cel 2126's `+0x40`). The cross is cel 2125 at (+4, +7) from each icon (`0x4492f0`, `0x4492f4`). `FUN_00418b50` also sets `+0xd8 = 0`, which turns off the ordinary icon row (Step 3).

*Translation* (**corrected in [document 140](140-worked-example-the-two-player-rules)**: none of these three handlers draws the world, so the half does not come back to life): the brightness goes back to full, but the view is already black from phase 3 and is not drawn again, so it stays black under the laughing skull for 50 ticks. Then the four crossed-out vehicle types appear under the skull for another 50 ticks, and after two more frames the handler draws nothing: that picture stays, frozen, and the player stays out until the match ends, either when the other player brings the flag home or when that player also runs out of Jeeps (a draw).

*In the port* the three handlers are phases 6 to 8 of the same state machine. `DeathSkullView` draws the darkened
view, the skull and, from phase 7, the crossed grid (`out_grid` in the pack's `ui/death_skull.json`):

```gdscript
# game/match_controller.gd, the death phases
if ps.death_phase == 6 or ps.death_phase == 7:
	# 0x418a50 (phase 6, 50 ticks) and 0x418af0 (phase 7, 50 ticks), then 0x418c70 (phase 8): the player is out. The view is not drawn again
	# (none of the three calls FUN_00408d60), so it stays black under the skull, and the crossed grid of the four types appears with phase 7;
	# phase 8 leaves the last picture until the match ends (document 140).
	ps.out_ticks += 1.0
	if ps.out_ticks >= OUT_PHASE_TICKS:
		ps.out_ticks = 0.0
		ps.death_phase += 1
		ps.skull_timer_raw = 0   # FUN_00418b50: +0xd8 = 0 (the row goes; the mouth table's entry 0 is frame 1 as well)
		if ps.death_phase == 8 and not ps.ai and _people_in_play() == 0:
			_end_people_out()
	return
if ps.death_phase == 8:
	return
```

## Step 3: the ordinary skull's icon row (document 88's open item)

`FUN_00418510`, after drawing the skull (`DecompileMany.java 0x00418510`, the tail):

```c
t = (char)state->+0x3a;                                      // a vehicle type, 0..3
if (state->+0xd8 > 0 && 0 <= t && t < 5) {
  a = state->+0xcc;  if (a < 0) a = -a; else { a = min(a + dt * 0x51e, 0x10000); state->+0xcc = a; }   // fade in, 50 ticks
  n    = min(block[player * 0x14 + 0xc + t], 8);             // the level's starting count of type t (Step 5)
  left = player_struct->+0xb8 + t;                           // what is left now
  row  = 0x449308 + t * 0x1c;                                // {cel, -, y, dx, dy, cross dx, cross dy}
  y = half_height(cel 2126) + row.y + view_y;
  for (k = n; n > 0; y += row.dy) {                          // rows of up to 4, each centred on the view
    c = min(n, 4);  n -= c;  x = (2 * view_x - row.dx * c) / 2;
    while (c-- > 0) { k--;
      draw(row.cel, x, y, a);
      if (left <= k) draw(cel 2125, x + row.cross_dx, y + row.cross_dy, a);
      x += row.dx; }
  }
}
```

The table at `0x449308` (`DumpDwords.java 0x449308 35`):

| type | cel | y | dx | dy | cross |
| --- | --- | --- | --- | --- | --- |
| 0 Tank | 2104 | 10 | 19 | 10 | (4, 7) |
| 1 Jeep | 2109 | 10 | 16 | 10 | (4, 7) |
| 2 MSV | 2114 | 10 | 19 | 10 | (4, 7) |
| 3 Heli | 2120 | 10 | 19 | 10 | (4, 7) |

*Translation:* under the skull, once the mouth starts moving, a row fades in with one icon per vehicle of type `+0x3a` that the level started with (at most 8, four to a row, each row centred). Counting from the end, the icons that are no longer in stock are crossed out. Because the drawing order counts down, the crosses fall on the leftmost icons.

The footage agrees. After a Jeep dies, the row shows small blue Jeeps with the first ones crossed in red, and a level with many vehicles shows two rows. In the footage `+0x3a` is the type that just died; the code that writes `+0x3a` is not traced.

**Registry:** the row's table is in type order, which names all four icons from the code. Cel 2120 was `decoration.camo_swatch.130` (a visual guess) and is now `ui.icon.vehicle_mini.heli`. 2104, 2109 and 2114 keep their ids and are marked `code_verified`. The registry was hand-edited, with a matching `put()` block in `classify_batch2.py`, and the dev pack was rebuilt.

*In the port* the row is `DeathSkullView._draw_row`, with the table at `0x449308` as the pack's `icon_row`
(`by_type`). `ps.start_stock` is the block's starting count, `ps.stock` what is left:

```gdscript
# game/death_skull_view.gd
func _draw_row(below: Vector2, u: float) -> void:
	var cfg: Dictionary = mc.pack.death_skull_data.get("icon_row", {})
	var types: Array = cfg.get("by_type", [])
	var t := ps.dead_type                                     # +0x3a
	if t < 0 or t >= types.size() or t >= ps.start_stock.size():
		return
	var row: Dictionary = types[t]
	var n := mini(ps.start_stock[t], int(cfg.get("max", 8)))  # min(block[... + t], 8)
	var left := ps.stock[t]                                   # +0xb8 + t
	var per_row := int(cfg.get("per_row", 4))
	var dx := float(row["dx"])
	var y := below.y + float(row["y"]) * u
	var k := n   # counts down as the icons are drawn: icon k is crossed when it is no longer in stock (`left <= k`)
	while n > 0:
		var c := mini(n, per_row)
		n -= c
		var x := below.x - dx * c * 0.5 * u                   # each row centred
		for i in c:
			k -= 1
			_icon(String(row["sprite"]), Vector2(x, y), u, ps.row_fade)
			if left != 255 and left <= k:
				_cross(Vector2(x, y), u, ps.row_fade)         # cel 2125 at the row's cross offset
			x += dx * u
		y += float(row["dy"]) * u
```

The `left != 255` test is the port's: an unlimited count (document 73's 255) would otherwise cross every icon. The
original's code has no such test.

## Step 4: the ribbon covers the whole screen

`FUN_004225d0(winner)` replaces the game's per-tick handler (`PTR_LAB_00449510 = 0x4222a0`) and fades the **screen** (`FUN_0042fdd0(0, 1000)`). The ribbon is then placed by screen width, `x = (screen_w - bitmap_w) / 2`, `y = 180` (document 92). No view, view rectangle or player count is involved. **The same full-screen ribbon follows a two-player win.** The footage shows the ribbon alone on a black picture after a win. Because the stream is edited this only supports the code; it doesn't prove anything on its own.

## Step 5: the per-player block at `0x443010`

`DAT_0048c72c = 0x443010` is set in three places (`0x4092d0`, `0x41aa32`, `0x41eb7c`), and the setups copy 20 bytes per player from it into the player struct's `+0xac..+0xbf` (document 134). A sweep for every operand from `0x443010` to `0x443037` finds the only direct writes in the level loader (`0x41406e..0x41409a`):

```
0041406e  MOV [0x00443030],AL     ; player 1 +0xb8: Tanks
00414073  MOV [0x0044301c],AL     ; player 0 +0xb8
0041407b  MOV [0x00443031],CL     ; ... Jeeps, MSVs, Heli the same for both players
```

and the bytes in the image (`DumpDwords.java 0x443010 10`):

```
00443010  00000000  00000000  00000000  01020302  0000001e      ; player 0: +0xac .. +0xbc
00443024  00000000  00000000  00000000  01020302  0000001e      ; player 1
```

*Translation:* this is the per-player starting block.

- `+0xb8..+0xbb` are the level's vehicle counts (T, J, A, H) for both players. [Document 73](73-worked-example-vehicle-stock)'s "stock at `0x443030`" is player 1's copy.
- `+0xbc` is **30**, the mine reserve. The MSV takes `min(reserve, 10)` when created (`0x40ba57..0x40ba74`: `if (type == 2) { mines = min(reserve, rec+0x1dc); reserve -= mines; }`; documents 73, 75).
  **Correction (while building issue #118):** the one-player setup writes `MOV byte ptr [0x48c93c], 0` at `0x4095e7`, right after the copy. That is player 0's `+0xbc`, so **one player starts with 0 and two players with 30 each**; the two-player setup (`FUN_004096f0`) has no such write. Document 73 had the `0x4095e7` write right. The camera struct's `+0xbc = 0` that document 75 found is a different write, in `FUN_00416cb0`. That closes document 75's "where the reserve starts is not found".
- `+0xb0..+0xb3`, the input-device bytes (document 113), are 0, the keyboard decoder, in the image. What writes them for a joystick player is not found by address; it would have to go through a pointer.
- The skull's icon row reads the **starting** count from this block (`0x418714`), while the struct's `+0xb8` holds what is left.

*In the port* the reserve's start is pack data, written by both importers into `vehicles/roster.json` and read
by `Pack.mine_reserve_start(players)` when a match starts:

```python
# tools/build_pack.py (importer/pack_builder.gd has the same constant)
# Each player's starting mine reserve by player count (document 135): the per-player block at 0x443010 holds 30 (+0xbc), which the
# two-player setup keeps; the one-player setup zeroes it (0x4095e7).
ORIGINAL_MINE_RESERVE = {"1": 0, "2": 30}
```

## Step 6: the view box

The capstone sweep for `+0x1c4..+0x1d8` finds only `FUN_00416ab0`, which writes them, and four copies of the same projection: `FUN_00416900`, and inlined in `FUN_00416ab0`, `FUN_00416cb0` and `FUN_00416fa0`. That projection turns the box's left, top, right and bottom edges into `+0x118`, `+0x11c`, `+0x120` and `+0x124` at the current pitch.

A sweep for those four finds one reader outside the projections, the vehicle rig `FUN_00416420` (`0x416603..0x416687`). The two other hits (`0x416728`, `0x40b85c`) are other structs: the rig's state `+0x118`/`+0x11c`, and a player struct.

That reader is [document 129](129-worked-example-the-camera-in-normal-play)'s look-ahead lead: `off_x = ((view->+0x120 - view->+0x118) >> 17) * cos(h) * lead`, and `off_y` likewise from `+0x124` or `-+0x11c`. **The box is how far the camera may lead the vehicle**, as a fraction of the box. Document 129 found the lead is 0 for all four vehicle types, so **the box has no effect in the shipped game**. That includes the two-player views' different widths (148 and 167).

## Applied in the port

Registry only (Step 3). Nothing else is built yet. The rules above wait on two-player play (#112 to #114), and the icon row is missing in one-player play as well:

- **The skull's icon row** (Step 3) is missing from the port's skull (`game/death_skull_view.gd`) in one-player too. It needs the level's starting counts (the pack already has them per level) and the four icon cels as pack data.
- **The mine reserve** should start at 0 with one player and 30 each with two (Step 5). The port's `mine_reserve` starts at 0, and an MSV gets 10 whenever the layer is on. (Built for issue #118 with the per-player state, #112.)
- **The two-player outcome rule** (Step 1), the out-of-vehicles grid (Step 2) and the draw (winner -1, a Tournament draw) belong with #72.

## Not traced

- What writes the skull state's `+0x3a` (the row's type; the footage shows the dead vehicle's type).
- What the out player's half shows after `0x418c70` stops drawing: whether the view keeps being drawn under it, and so whether the skull and grid stay on screen.
- What writes the input-device bytes `+0xb0..+0xb3` for a joystick player.

**Next:** back to the [issues list](https://github.com/alexdia25/openfire/issues).
