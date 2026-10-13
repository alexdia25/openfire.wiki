# 96. Worked example: the original's screen layout, and the "classic" and "modern" panel layouts

**Question:** documents 66 and 70 traced the player's panel but left its position and scale as "the port's": the port drew it 3x at the window's bottom left over a full-window game view. The user wants that kept as an option, **modern**, and the original's arrangement available as **classic**. What is the original's arrangement? Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET). (This applies to the traced panel, not to the temporary placeholder labels.)

## Step 1: the reference footage

A frame of the reference video (`ffmpeg -ss 200 ... -frames:v 1`, 1440 x 1080, so 4:3) shows what the code below produces: the game view fills only the **top 63 percent** of the screen (rows 0-685 of 1080, about 152 of 240); below it runs a full-width strip: a metal rail along its top edge, camouflage wallpaper (green and brown blotches) to either side, and in the middle the vehicle's panel in its frame. The radar window lies at (106, 179) of a 320 x 240 screen.

## Step 2: the view and the panel positions in the code

`FUN_00409420` (one-player setup, decompiled `DecompileMany.java 0x00409420 0x00409a00`) creates the game view and, in its first branch (`DAT_0048c7dc == 0`), sizes it:

```c
FUN_0041d1d0(&DAT_00480d50, &DAT_0048ca30, &DAT_0048c7e0, 2, 0, 0, 0x140, 0x98);   // a view at (0, 0), 320 x 152
FUN_00416cb0(&DAT_0048b4c0, 0x48c7e0, 0, 0, 0x140, 0x98);                          // the camera's view rectangle: 320 x 152
...
FUN_00412ad0(1);      // the panel
FUN_00418290(0x48b4c0);   // the vehicle choice at the start (document 95)
```

`FUN_00412ad0(1)` (document 66) puts the one-player panel at `x = 0x570000, y = 0xa80000` in 16.16, that is **(87, 168)**; the panel's frame cel 1940 (148 x 59) is drawn at (-3, -2) from it (template slot 2), the base cel (144 x 56) at the panel's origin. The other branch (`DAT_0048c7dc != 0`) is a second layout for another screen size: a 357 x 169 view at x = 13 and the panel at (116, 185); what sets `DAT_0048c7dc` is **untraced** (it is only read: `FindPointerRefsMulti.java 0048c7dc` finds eight reads and no write).

The one-player screen the code builds, in the 320 x 240 picture (boxes not to scale; the numbers are the traced
ones):

![The classic one-player screen: the game view 320 x 152 at the top, the 88-row strip below it with camouflage either side and the panel in its frame in the middle, the radar inside the panel](images/096-classic-screen.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  subgraph screen["the 320 x 240 picture"]
    direction TB
    view["game view<br/>320 x 152 at (0, 0)<br/>FUN_0041d1d0 / FUN_00416cb0"]
    subgraph strip["the strip: 1PBSCRL.RFA, 320 x 88 at y 152, camouflage either side"]
      direction TB
      subgraph frame["frame cel 1940: 148 x 59 at (84, 166)"]
        direction TB
        subgraph base["panel base: 144 x 56 at (87, 168), FUN_00412ad0(1)"]
          radar["radar window 32 x 32<br/>at (106, 179) = panel + (19, 11)"]
        end
      end
    end
    view ~~~ strip
  end
```

</details>

## Step 3: the strip is an image

The strip below the view is not drawn from cels. The game's `ART` folder has `1PBSCRL.RFA` (29,240 bytes) and `1PBSCRH.RFA` (113,720): plain BMPs (`tools/convert_rfa.py`) of **320 x 88** and **640 x 176**, i.e. the bottom 88 rows of a 240-row screen, in its low and high resolutions (the same low/high choice as the victory ribbons of document 92). Converted (`tools/extract_hud_strip.py`), the image is the rail, the two camouflage panels and the frame, with a black window in the middle where the panel's base picture goes. Rows 152-239 plus the 320 x 152 view make the 240-row screen. (`2PBSCRL/H.RFA`, 92 rows, are the two-player strips, `2PMSCR.RFA` the bar between the two views, not a map screen as said here first ([document 139](139-worked-example-split-screen)); both are extracted and drawn since document 139.)

## Applied in the port

`GameSettings.hud_layout` (`"modern"` by default, `"classic"`; `user://settings.cfg` `[hud] layout`; `RF_HUD=classic|modern` for one run; `H` toggles it live in a debug build) and `game/hud_layout.gd`:

```gdscript
const VIEW_SIZE := Vector2(320.0, 152.0)
const STRIP_TOP := 152.0
const PANEL_POS := Vector2(87.0, 168.0)        # FUN_00412ad0: 0x570000, 0xa80000
const FRAME_OFFSET := Vector2(-3.0, -2.0)      # template slot 2, cel 1940

static func classic_scale(viewport: Vector2) -> float:
	return minf(viewport.x / SCREEN.x, viewport.y / SCREEN.y)   # the largest 4:3 picture that fits
```

- **Classic:** the 320 x 240 picture is scaled to the largest 4:3 rectangle that fits the window and centred, black outside it (`game/classic_frame.gd` draws that and the strip image). The panel (`game/hud_panel.gd`, now with a variable scale) sits at (87, 168) of the picture at the picture's scale, with cel 1940 under its base. The 3D camera follows suit (`terrain_view_3d.gd`): its horizontal field of view is widened so the top 320 x 152 rectangle shows the same width of world as the modern layout shows across the whole window, and the camera is moved along the ground so the followed vehicle sits at that rectangle's centre:

```gdscript
return rad_to_deg(2.0 * atan(tan(deg_to_rad(CAMERA_HFOV_DEG) * 0.5) * vp.x / view.size.x))   # _layout_fov_deg
...
return Vector3(x, height_px, z + _layout_shift_z(height_px, tilt_deg))
```

- **Modern:** unchanged: the view fills the window, the panel is 3x, 12 px from the left and 198 px above the bottom.

Checked by screenshots at 1152 x 648 (pillarboxed) and 1024 x 768 (a 4:3 window is filled exactly): the panel, frame, rail and camouflage line up with the reference frame, the tank sits at the view rectangle's centre, the modern layout looks the same as before (side by side), and the swoop-in works in the classic view. `tools/tests/hud_layout_check.gd` checks the arithmetic (8 checks).

## Not done / untraced

- **Port choices in classic:** the picture is scaled to the window with the low-resolution strip (the original picks the high-resolution image by display mode); the classic view shows the same world width per view width as the modern one, which document 124 measured against the footage as the original's scale; letterboxing to 4:3 is the port's.
- **The second layout** (`DAT_0048c7dc != 0`: the 357 x 169 view, panel at (116, 185)): not built, and probably unreachable in the shipped game. Searching the raw bytes of `RFIRE.BIN` for the address (`FindBytes.java dcc74800`) finds eight hits, all reads (`FUN_00406b80`/`FUN_00406cb0` set the value at `0x457230` to `0xaa0000` minus `0x140000` or `0x110000` (by the display mode byte at `0x442fbc`), and add nothing when the flag is non-zero, `FUN_00409420` and `FUN_00412ad0` the view and panel place); nothing writes it, and its initial value in the image is 0 (BSS). A write through a pointer into the surrounding block is not excluded, but static tracing finds none. The art for it is also missing: the only strips are the 320-wide `1PBSCRL/H.RFA`, which cannot back a 357 + 13 = 370-wide view.
- **The two-player screens** (two panels at x = 14 and 165 or 47 and 198, the `2PBSCRL/H.RFA` strips): not built; they wait on two-player mode (issue #72).

## Overlays inside the picture (issue #18)

In classic the hangar screen, the loss skull, the victory ribbon and the view fade are now drawn inside the 320 x 240 picture, not over the whole window. `HudLayout.overlay_rect(viewport)` is the picture (classic) or the window (modern); each overlay takes its place and scale from it:

```gdscript
static func overlay_rect(viewport: Vector2) -> Rect2:
	if not is_classic():
		return Rect2(Vector2.ZERO, viewport)
	return picture_rect(viewport)
```

- **Hangar screen** (`selector_screen.gd`): its own 320 x 240 layout is drawn at the picture's scale from the picture's corner (`S` is the classic scale instead of the fixed 2; modern keeps 2 and the centring).
- **Skull** (`death_skull_view.gd`): centred on `view_rect` (the top 320 x 152) and scaled by the picture's height over 480 lines.
- **Ribbon** (`win_ribbon.gd`): the 640 x 480 high-resolution ribbon at `picture width / 640`, its top edge at 180/240 of the picture, the Cinepak video over the picture; the fade to black stays window-wide because the surround is black anyway.
- **View fade** (`placeholder_hud.gd`): the picture's rectangle.

Checked by screenshots at 1152 x 648 (the hangar fills the pillarboxed picture with the same proportions as the original's 320 x 240 screen; the skull sits at the view's centre) and by `hud_layout_check.gd`.
- The panel's slide-in is now drawn and the classic view's world scale is checked against the footage ([document 124](124-worked-example-the-panels-slide-in-and-the-hangar-in-the-classic-picture)); the radar's grid, brackets and ping were finished under #17 (documents 107, 108).

**Next:** [the next-steps doc](NEXT_STEPS).
