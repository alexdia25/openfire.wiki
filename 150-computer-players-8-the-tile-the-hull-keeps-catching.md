# 150. Computer players, part 8: the tile the hull keeps catching

**Question:** why did a computer player sometimes sit for a long time pushing into the same spot on RFMAP104 and RFMAP121, and what makes it give up on that spot and go round? Issue [#127](https://github.com/alexdia25/openfire/issues/127), a follow-up to [#77](https://github.com/alexdia25/openfire/issues/77).

| Document | Covers |
|---|---|
| [145](145-computer-players-3-navigation) | Navigation: the map of where a vehicle can drive, the path, following it, breaching, getting unstuck, the harness |
| [149](149-computer-players-7-skill-levels-and-the-computers-half) | Skill levels and the computer's half |
| **150 (this one)** | Shunning a tile the vehicle keeps getting stuck going into |

**A port feature.** The original has no computer-driven vehicle ([document 113](113-worked-example-the-originals-computer-opponents)), so nothing here is traced.

## The answer, up front

1. **The grid and the hull disagree about some corners.** The navigation grid ([document 145](145-computer-players-3-navigation)) probes each tile with a point test, so a tile can be drivable while the hull, which is wider, catches the corner of the tile next to it. The path goes through, and the vehicle can't.
2. **The old recovery came back to the same spot.** When stuck, the vehicle backs off and plans again ([document 145](145-computer-players-3-navigation)). The new plan is the same path, so it drives into the same corner. In the RFMAP121 trace the side 0 Tank at tile (61, 82) kept pushing into (61, 81), with its hull on (60, 81), until tick 5977.
3. **Now it remembers.** After two recoveries pushing into the same tile, the navigator shuns that tile for 1500 ticks (24 s). The path search adds a cost of 30 to it, which is more than a breach, and a shortcut may not cut back through it. After that the tile is forgiven, since a vehicle may have moved or a wall fallen.
4. **The long sticks are gone and nothing else moved.** All 104 maps (normal against normal) and the 21-map sample (normal against hard): no long stick, and the same wins as before (4 and 3).

## Step 1: what the harness saw

The match harness (`tools/tests/ai_match_harness.gd`, [document 145](145-computer-players-3-navigation)) flags a vehicle that stays stuck for long as STUCK-LONG. Before this fix, one map in the 21-map sample had one:

```
RFMAP121 ... side0 attack hp22 stock[1, 8, 1, 3] STUCK-LONG: side0 attack at (61, 82) t5977
ai_match_harness: 1 maps, 1 with a long stick, ...
```

`RF_AI_TRACE` showed the same thing each time: stuck, back off, plan, the same first waypoint, stuck again on the same tile.

## Step 2: count the failures by tile

![Stuck going into a tile: count it; on the second, shun the tile for 1500 ticks, and the path search and shortcuts go round it](images/150-shun.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  A["stuck on the way to a waypoint"] --> B["the tile one tile along<br/>toward the waypoint"]
  B --> C{"stuck going into it<br/>twice?"}
  C -- no --> D["back off and plan again<br/>(as before)"]
  C -- yes --> E["shun it for 1500 ticks"]
  E --> D
  D --> F["find_path: +30 on a shunned tile<br/>simplify: no shortcut through one"]
  F --> G["drive the detour"]
  G --> H{"1500 ticks<br/>gone by?"}
  H -- yes --> I["forget the tile"]
```

</details>

The navigator counts each recovery against the tile it was pushing into. That's the tile one tile length along the line toward the waypoint, not the tile it stands on:

```gdscript
const SHUN_AFTER := 2              ## stuck this many times pushing into the same tile: go round it
const SHUN_TICKS := 1500           ## for this long (24 s): a tile it couldn't get into may open up (a vehicle moves, a wall falls)
const SHUN_COST := 30.0            ## added to the tile's cost: more than a breach, so a detour of a few dozen tiles is worth it

func _note_fail(v: Vehicle, toward: Vector2) -> void:
	if toward.x == INF or grid == null or toward.distance_to(v.position) < 1.0:
		return
	var t := grid.tile_of(v.position + (toward - v.position).normalized() * grid.tile_px)
	if t == grid.tile_of(v.position):
		return
	_fails[t] = int(_fails.get(t, 0)) + 1
	if int(_fails[t]) >= SHUN_AFTER:
		_fails.erase(t)
		_shun[t] = _tick + SHUN_TICKS
```

A single stick doesn't shun anything. Most sticks are another vehicle or a turn taken too tight, and backing off fixes them.

## Step 3: plan round it

The navigator passes what it shuns to the grid when it plans (`game/ai/ai_navigator.gd`):

```gdscript
var avoid := shunned()
path = grid.simplify(v.position, grid.find_path(grid.tile_of(v.position), gt, 40000, v.infinite_ammo or v.ammo[0] > 0, avoid), avoid)
```

`NavGrid.find_path` adds the cost to that tile, and `simplify` won't take a shortcut whose straight line crosses it. Without the second rule, the shortcut would cut the corner again and put the hull back where it caught (`game/ai/nav_grid.gd`):

```gdscript
			c += float(avoid.get(nt, 0.0))   # a tile this vehicle got stuck going into (AINavigator.shunned)
...
			if line_clear(here, path[j]) and _keeps_out(here, path, i, j) and not _crosses_any(here, path[j], avoid):
```

It's a cost, not a wall: if the shunned tile is the only way, the path still goes through it. `reset()` (a new vehicle) clears the counts and the shunned tiles.

## Step 4: the checks

`tests/ai_navigation_check.gd` (engine) adds:
- stuck once: nothing is shunned;
- stuck twice going into (4, 3): it is shunned;
- the new path doesn't enter (4, 3);
- no shortcut crosses it;
- after SHUN_TICKS it's forgotten.

The harness runs:

| Run | Maps | Long sticks before | After | Wins before | After |
|---|---|---|---|---|---|
| RFMAP121, normal against hard | 1 | 1 | 0 | 0 | 0 |
| 21-map sample, normal against hard | 21 | 1 | 0 | 3 | 3 |
| all maps, normal against normal | 104 | 0 | 0 | 4 | 4 |

Short sticks still happen: RFMAP121 still logs 91 of them in 20000 ticks. Each one now ends in a detour instead of the same corner.
