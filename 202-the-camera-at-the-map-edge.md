# 202. The camera at the map's edge

**Question:** in the user's first netplay try-out (2026-12-08), the player who picked blue could not see their own vehicle: the camera stopped short of it. Why, and where should a camera stop at the edge of the world, so that whatever is inside the world stays in view?

**Related:** [document 28](28-worked-example-3d-camera-scaffold) made the clamp; [document 112](112-worked-example-the-submarine) traced that the original has none and widened it by the off-map reach; [document 129](129-worked-example-the-camera-in-normal-play) is the camera rig. The netplay series is [195](195-netplay-1-the-plan) to [201](201-netplay-7-room-codes). Commits: engine `8250a4f`, openfire-nettest `374b704`, openfire `e4c4ad4`.

## Glossary

| Term | Meaning |
|---|---|
| **followed point** | Where the camera rig looks: the player's vehicle in normal play. |
| **pull-back** | How far behind the followed point the camera sits, from its height and tilt: 212 units for a height of 212 at 45 degrees. |
| **reach** | How far past the map the camera may go: the pack's off-map border plus open water ([document 112](112-worked-example-the-submarine)). Return Fire's is 16,384 units. The test game's tileset has `"off_map": {}`, so its reach is 0. |
| **footprint** | The patch of ground the view sees. The camera looks down at an angle, so it is a trapezoid: narrow at the bottom of the screen (near the camera), wide at the top. |
| **depth** | How far a point is in front of the camera along its line of sight. The view's width on the ground at a point is in proportion to it. |

## The answer, up front

1. **Not a netplay bug.** The joiner's view followed the right player and vehicle. The same thing happened on one machine: blue's and yellow's homes are near the map's bottom edge, and their vehicles were drawn at 181% of the view's height, below the screen.
2. **The cause was a guessed clamp.** The original's camera never clamps (traced in [document 112](112-worked-example-the-submarine)). The port's clamp has been a port placeholder since [document 28](28-worked-example-3d-camera-scaffold). It kept the camera one pull-back inside the map on every side. At the bottom that counted the pull-back twice: the camera is already a pull-back behind the point it looks at, so a vehicle near the bottom edge ended up behind the camera's line of sight. Return Fire never showed it, because its reach of 16,384 units puts the clamp far out at sea. The test game's reach is 0, so the clamp bound at the map's edge.
3. **The new rule is measured from the view.** `PlayerView._ground_footprint` works out where the edges of the view (the part of the window the picture fills, `HudLayout.view_rect`) meet the ground. The camera then stops where those edges reach the edge of the world:
   - **Up and down, only the near edge stops it.** The view sees from 24 to 708 units in front of the camera on MAP01. Stopping the far edge too would push a home near the top edge to the top of the screen. The far rows see past the edge, as they always did.
   - **Across, the view's width at the followed point's depth counts.** After the near edge has stopped the camera, a vehicle near the bottom edge is seen low on the screen, where the trapezoid is narrowest. Using the width at the middle row left a bottom corner at -16% across.
   - **A view wider than the world is not stopped across.**
4. **It stays a port choice.** The original has no clamp at all. The port keeps one because without off-map water there is nothing to draw past the edge.

## Measured

`tests/camera_check.gd` in openfire-nettest plays MAP01 with a person on each side in turn and finds where the person's vehicle lands on the screen (`Camera3D.unproject_position`):

| Side and home | Before | After |
|---|---|---|
| red (5, 5) | 50% across, 53% down | 50% across, 53% down |
| blue (26, 26) | below the screen (181% down) | 50% across, 53% down |
| yellow (5, 26) | below the screen | 50% across, 53% down |
| purple (26, 5) | 50% across, 53% down | 50% across, 53% down |

It also looks at the map's four corners, 16 units in from each edge:

| Followed point | Where it is seen | The view's near edge |
|---|---|---|
| (16, 16) | 5% across, 50% down | 164 |
| (1008, 16) | 95% across, 50% down | 164 |
| (16, 1008) | 7% across, 92% down | 1024 (the map's edge) |
| (1008, 1008) | 93% across, 92% down | 1024 |

The check fails if a home is outside 10% to 90% of the view, or a corner outside 2% to 98%, or if the near edge is past the map.

![How the camera's position is worked out and stopped at the edge of the world](images/camera-edge-clamp.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TD
    A["followed point (x, y)"] --> B["camera at x, height h, y + pull-back + layout shift"]
    B --> C["_ground_footprint: where the view's edges meet the ground"]
    C --> D["z: move back so the near edge is at most map + reach"]
    D --> E["depth of the followed point from the camera"]
    E --> F["x: keep the view's left and right edges, at that depth, within -reach .. map + reach"]
    F --> G["camera position"]
```

</details>

## The port code

`game/player_view.gd` (engine):

```gdscript
func _camera_target_position(look_at_px: Vector2, height_px: float, tilt_deg: float) -> Vector3:
	var pull_back := height_px / tan(deg_to_rad(clampf(tilt_deg, 1.0, 89.99)))
	var map: Vector2 = host._map_size_px
	var ext: float = host._camera_reach_px()
	var p := Vector3(look_at_px.x, height_px, look_at_px.y + pull_back + _layout_shift_z(height_px, tilt_deg))
	var f := _ground_footprint(height_px, tilt_deg)
	p.z = _keep_inside(p.z, -INF, f[2], -ext, map.y + ext)   # the near edge only (see above)
	# the followed point's depth along the camera's axis (it looks down by the tilt, towards -z), and the view's half-widths there
	var t := deg_to_rad(clampf(tilt_deg, 1.0, 89.99))
	var depth := height_px * sin(t) - (look_at_px.y - p.z) * cos(t)
	p.x = _keep_inside(p.x, depth * f[0], depth * f[1], -ext, map.x + ext)
	return p
```

The footprint comes from the ray through each edge of the view. A ray through screen row `ny` (from -1 at the bottom to 1 at the top) meets the ground `h / (sin t - ny tan_v cos t)` along it:

```gdscript
	var hit_z := func(ny: float) -> float:
		var d := sin(t) - ny * tan_v * cos(t)
		return -INF if d <= 0.0 else -height_px * (ny * tan_v * sin(t) + cos(t)) / d
	var nx_left := 2.0 * view.position.x / vp.x - 1.0
	var nx_right := 2.0 * view.end.x / vp.x - 1.0
	return [nx_left * tan_h, nx_right * tan_h, hit_z.call(ny_bottom), hit_z.call(ny_top)]
```

```gdscript
static func _keep_inside(c: float, low: float, high: float, lo: float, hi: float) -> float:
	if is_inf(low):
		return minf(c, hi - high)
	if high - low >= hi - lo:
		return c
	return clampf(c, lo - low, hi - high)
```

The code it replaced:

```gdscript
	var margin := pull_back
	var x := clampf(look_at_px.x, margin - ext, maxf(map.x + ext - margin, margin - ext))
	var z := clampf(look_at_px.y + pull_back, margin - ext, maxf(map.y + ext - margin, margin - ext))
	return Vector3(x, height_px, z + _layout_shift_z(height_px, tilt_deg))
```

The engine's `tests/off_map_check.gd` now checks that, on a pack with no off-map table, the view's left edge stops exactly on the map's left edge. Its checks that the camera goes further out with an off-map border and far out over open water are unchanged.
