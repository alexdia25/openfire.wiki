# 123. Worked example: the wading splash, the sinking vehicle and the ripple (the descriptors the water handlers swap in)

> **Update ([document 171](171-deterministic-sim-16-height-and-water)):** the sinking handler also steps the splash counter (+0x3333 a tick, wrapping at 6.0), and back at the surface it wades only when **bit 0** of the drive's answer is set. The handler runs after the move (see [document 171](171-deterministic-sim-16-height-and-water)); the port now matches both.

**Question** (issue #25, "Jeep leftovers"): [document 62](62-worked-example-water-and-swim-mode) found that a vehicle's water handler is one of three functions (dry, wading, sinking) and that each also swaps the object's draw descriptor (`record +0x148`, `+0x14c`, `+0x154`), but the port only lowered the vehicle. What do the wading and sinking descriptors draw, what drives their frames, and how does the Jeep differ? Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## Step 1: the three descriptors in every record

`DumpDwords.java` on the vehicle records (stride `0x2e8` from `0x4456b8`, offsets `+0x148 .. +0x158`):

| type | `+0x148` normal | `+0x14c` wading | `+0x154` sinking | `+0x158` depth limit |
| --- | --- | --- | --- | --- |
| Tank | `0x43ea18` | `0x43eac8` | `0x43eb50` | 14 |
| Jeep | `0x43fd78` | `0x43feb0` | `0x440030` | 13 |
| MSV | `0x43f358` | `0x43f408` | `0x43f490` | 14 |
| Heli | `0x440b70` | `0x43eac8` | `0x43eb50` | 14 (never used: the Heli has no water handler) |

A **wading** descriptor chains (its `+4`) to the normal one: the draw routine draws the wading descriptor's one part, then the vehicle as usual (`0x43eac8 -> 0x43ea18`, `0x43feb0 -> 0x43fd78`). A **sinking** descriptor chains to `0x43e370` instead, a ripple, and never to the vehicle: **it replaces the vehicle**. The tables behind them (`DumpDwords.java`, corners in 16.16, parts as `{cel, flags, 0, 0, four corner indices}`):

- **Tank wading** `0x43eac8`: one part, cel `0x7dc` (2012), flag 8 (add the draw object's `+8`), corners `(-7.5, 11.25, 0) (7.5, 11.25, 0) (7.5, 26.25, 0) (-7.5, 26.25, 0)`: a 15 x 15 quad **behind** the vehicle (in the corners' axes y is minus forward). The MSV's is the same quad with cel `0x7e9` (2025), the Jeep's `0x43feb0` the quad `y 8.25 .. 23.25` with cel `0x7cf` (1999).
- **Tank sinking** `0x43eb50`: two parts, cel `0xda` (218) on the 24 x 24 square at height 5 and cel `0xf6` (246) on the vertical strip `x = -6.75, y +-12, z 0..5`. The Jeep's `0x440030`: cel `0x1cf` (463) on `(-6, -12, 2)..(6, 12, 2)` and cel `0x1eb` (491) on `(-6, -0.75, 4.5)..(6, 12, 4.5)`. The MSV's `0x43f490`: cel `0x148` (328) at height 10 and cel `0x164` (356) on `x -8.25 .. -4.5` at height 5.
- **The ripple** `0x43e370` (shared): cel `0x7c3` (1987) on a 32 x 32 quad at the vehicle's feet, flag `0x10` at descriptor `+0x10`, which makes `FUN_0041afb0` zero the draw object's z (the flag [document 89](89-worked-example-the-hatch-leaves-and-the-pit) found on the pit's walls).
- **The Jeep's swimming spray** `0x43fe18` (chained to the normal Jeep): six corners, two parts: cel `0x7f6` (2038) on the 24 x 24 square under the Jeep and cel `0x808` (2056) on the square just behind it (`y 12 .. 36`).

## Step 2: what picks the frame

Every descriptor has an init callback at `+0x24` that runs while the object is drawn and fills the draw object (document 114's trick); the `+8` field it writes is added to the cel of every part with flag 8.

```c
// FUN_00402b40, the wading init (Tank, MSV)
*(param_1 + 8) = *(*(param_3 + 0x60) + 0x48) >> 16;      // the vehicle state's splash counter (+0x48), its integer part
// FUN_00402b80, the sinking init
depth = -(*(param_3 + 0x48) >> 16);                       // the object's z (+0x48), floored, negated
if (limit <= depth || depth < 0) skip_flag(0x480d28) = -1;   // nothing is drawn
*(param_1 + 8) = depth + ((*(param_3 + 0x10) == 0) - 1 & limit);   // + the depth limit for the second player
// FUN_00402ca0, the ripple's init
*(param_1 + 8) = byte[0x43e2f0 + ((clock & 0x1e) >> 1)];  // 0 0 0 1 1 2 2 2
```

So the sinking pictures are indexed by depth in whole units and by the player, and **a vehicle disappears from the picture once it is `limit` units down** (the slots past the last picture are registered blank). `z` goes negative at once, so depth 0 is practically never drawn: the second player's first slot (e.g. cel 476) is blank. The Jeep's wading init `FUN_00403180` reads the same counter, but while the Jeep is in swim mode (state `+0x80` not 0) it swaps in `0x43fe18` and remaps the frame:

```c
iVar3 = counter;                                     // 16.16
if (class == 1 && state[0x80] != 0) { desc = 0x43fe18; if (iVar3 > 4.0) {
    if (iVar3 < 8.0)  iVar3 = 4.0 + (iVar3 - 4.0) * 1.5;               // FUN_00410b70(iVar3 - 0x40000, 0x18000) + 0x40000
    else              iVar3 = min(10.0 + (iVar3 - 8.0) * 1.6, 17.0); } }  // 0x19999, capped at 0x110000
*(param_1 + 8) = iVar3 >> 16;
```

## Step 3: the splash counter's state machine

The counter is state `+0x48`, owned by the three handlers (`FUN_0040cef0` dry, `FUN_0040d150` wading, `FUN_0040cf90` sinking). Their 4th argument is the drive routine's "moved" answer:

```c
// dry, FUN_0040cef0
if (class != 0) {
    if (class == 2 && !(Jeep && swim flag == 1.0)) { handler = sinking; counter = 0; desc = +0x154; return; }
    if (moved && (FUN_0040c390 scale * record[+0x168]) / 2 <= speed) { handler = wading; counter = 4.0; desc = +0x14c; }
}
// wading, FUN_0040d150
counter += dt * 0x3333;                                   // 0.2 a tick
if (class == 2 && !(Jeep && swim flag)) { handler = sinking; counter = 0; ... }
wading_now = (class == 1 && moved && speed >= 1);
if (counter < 13.0) { if (!wading_now && int(old) <= 3 && int(counter) > 3) { handler = dry; counter = 0; desc = +0x148; } return; }
counter -= wading_now ? 5.0 : 13.0;                       // so the spray loops 8..13 while it keeps wading, and dies away otherwise
```

(`FUN_0040cf90`, the sinking handler, already ran in document 62; it ends by entering the wading handler when the vehicle surfaces still moving.) So a vehicle that leaves the water keeps a dripping splash for about a second: the counter runs from 4 to 13 (45 ticks), wraps to 0 and the handler ends when it passes 3 to 4 (15 more).

## Step 4: the port

`tools/extract_water_overlays.py` writes `tools/data/water_overlays.json` from the dumps above; `build_pack.py:water_overlay_parts` (mirrored in `importer/pack_builder.gd`) adds the parts to each definition's `render` block, tagged with the view they belong to:

```json
{ "cel": 463, "corners": [[-6,-12,2],[6,-12,2],[6,12,2],[-6,12,2]], "modes": [2],
  "sprites_by": { "channel": "sink_frame", "sprites": [ ...26 ids... ], "team_stride": 13, "hide_outside": 13 } }
"mode_channel": "water_view", "replaced_in": [2], "ripple": { "frames": [0,0,0,1,1,2,2,2], "clock_mask": 30 }
```

and the engine (`game/vehicle_render_3d.gd`, `game/vehicle.gd`, `game/vehicle_modules/hull_water.gd`) reads them: `Vehicle.water_view()` is 0 dry, 1 wading, 2 sinking, 3 the Jeep's swimming spray; a part with `modes` is drawn only in those views and the parts without them are not drawn while the view is in `replaced_in`.

```gdscript
func _in_mode(part: Dictionary) -> bool:
	var view := int(vehicle.channel(String(_render.get("mode_channel", ""))))
	if part.has("modes"):
		return _has_view(part["modes"], view)
	return not _has_view(_render.get("replaced_in", []), view)
# hull_water.gd, the wading handler
func _wade(v: Vehicle, ticks: float, swimming: bool) -> void:
	var old := v.wade_counter
	v.wade_counter += f("wade_rate") * ticks
	...
	var keeps_wading := v.water_class == 1 and v.speed > 0.0
	if v.wade_counter < f("wade_wrap"):
		if not keeps_wading and int(old) <= int(f("wade_dry_after")) and int(v.wade_counter) > int(f("wade_dry_after")):
			v.wading = false
			v.wade_counter = 0.0
		return
	v.wade_counter -= f("wade_wrap_moving") if keeps_wading else f("wade_wrap")
```

The registry named the sinking pictures after what they looked like ("trooper head", "stalk orb", "sack"); 165 cels now read `vehicle.<type>.sinking_top.<team>.NN`, `sinking_side` and `vehicle.jeep.swim_spray_a/b.NN` (`AUDIT13` in `classify_batch2.py`). Checked by `tools/tests/water_view_check.gd` (the state machine on the real definitions, the views and the parts drawn in each), the engine's `tests/water_modes_check.gd` (the vocabulary on a synthetic vehicle) and screenshots of a Jeep wading (spray beside its tail) and sinking (the head of the Jeep going under, ripple rings under it).

**Compared with the footage:** the split-screen recording (`Playing Split Screen Return Fire with Sucra`, about 595 to 640 s, the first player's view) shows a Jeep driving into the sea and swimming: a white and cyan spray trails behind its tail, and the port's Jeep, rendered at the same heading (`RF_DEBUG_AT`, `RF_DEBUG_HEADING=0`), has the same trail in the same place; the sparkles differ in detail and the footage's wedge sits closer to the tail, which I did not chase. Nothing in either recording shows a vehicle sinking, so the sinking pictures are read from the code and the cels alone.

**Approximated:** "moved" (the drive routine's answer) is taken as "speed is not 0".
