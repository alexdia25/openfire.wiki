# 124. Worked example: the panel's slide-in, and the hangar screen in the classic picture

**Question:** issue #82 (left over from #18): document 70 noted that a new vehicle's panel "rises into place" but left the constants untraced, and document 96 said the classic view's world scale was the port's. What are the slide's numbers, and does the classic view really differ from the original's coverage? Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## Step 1: the slide, from the kind-2 element's two callbacks

The base picture (kind 2) has an init (`0x411b70`, `DisasmForce.java 411b70 411d00`) and a per-tick callback (`0x411bb0`). Ghidra has no function there (they are reached through the element table), so the disassembly is the source:

```
00411b77  ADD [EDX+0x8],0x797          ; slot.cel += 1943 (document 70)
00411b82  MOV [EDX+0xc],0              ; slot target offset = 0
00411b89  MOV EAX,[ECX+0x10] ; MOV [EDX+0x10],EAX    ; slot current offset = panel+0x10
00411b92  panel+0x104 = panel+0xc + panel+0x10       ; the y every element is drawn at
...
00411bb0  CMP [0x448d20],0 ; JNZ animate              ; (0: no animation, offset 0)
          target = slot+0xc, cur = slot+0x10
          if (target != cur) {
              step = [0x480d2c] * 52428                      ; the tick count * 0xcccc  (the multiply chain at 0x411beb-0x411c01)
              cur  = FUN_0042cdd0(cur, target, step)         ; move toward, clamped
              panel+0x104 = panel+0xc + cur
          }
```

`FUN_0042cdd0` is the usual move-toward (decompiled: add or subtract the step, clamp at the target). 52428 / 65536 = **0.8 px a tick**.

The start offset, `panel + 0x10`, is set in `FUN_00412ad0` (document 96): `_DAT_0048c330 = (*(int *)(DAT_0044964c + 0x2045c) - 1) * 0x10000`. `DAT_0044964c` is the cel table (stride 0x44, a 3DO cel record); `0x2045c = 1943 * 0x44 + 0x40`, the last field of cel 1943's record, its **height, 56**. So the panel starts **55 px low** and rises 0.8 px a tick: about 69 ticks, a little over two seconds.

Who reads the offset: `FindDispOps.java 401000 440000 "+ 0x104]"` finds it read by every element kind (`0x411eb0`...`0x412aa9`: the bars, the radar, the compass, the pips) and by the base cel; the **frame** (template slot 2, callback `0x4115f0`) draws at `panel.y + slot.dy` and does not use it. So the frame stays put and everything inside it rises.

When it starts: the init runs whenever the kind-2 element is created, which is the vehicle set-up (`0x40ba1b`...) and the reset routine at `0x417900`, which clears slots 5-9 and adds kind 2 again (called when the choice screen opens).

## Applied in the port

`game/hud_panel.gd`:

```gdscript
const SLIDE_START := 55.0      # (cel 1943's height - 1)
const SLIDE_PER_TICK := 0.8    # 0xcccc / 65536
...
if v != _slid_vehicle:   # FUN_00411b70 runs when a vehicle's panel is built: the offset starts low again
	_slid_vehicle = v
	_slide = SLIDE_START
_slide = move_toward(_slide, 0.0, SLIDE_PER_TICK * delta * Vehicle.TICK_HZ)
position = _home + Vector2(0.0, _slide * _s)
_frame.position = HudLayout.FRAME_OFFSET * _s - Vector2(0.0, _slide * _s)   # the frame stays put while the elements rise
```

**Port choice:** the hangar screen covers the panel while it is open, so the port holds the offset at 55 until the hangar has closed and the rise then plays in view (the original's own timing during the hangar is not traced). In the classic layout a second `ClassicFrame` (`surround_only`) is drawn above the panel so the part below the picture's bottom edge is cut off; in the modern layout the window edge does that. `RF_DEBUG_SLIDE=<px>` holds the offset for screenshots; checked at 30 px in both layouts (the black window of the strip image shows above the rising panel in classic).

## Step 2: the hangar screen is in the same layout

The reference footage at 191 s (the choice screen) shows the hangar picture ending at row 152 with the backdrop strip below and the choice panel in it; the hangar's art positions are the same rows as in the port's full-screen drawing (bays at rows 70-137). So in classic the port's hangar screen (document 78) is drawn at the picture's scale and the strip is drawn over its bottom 88 rows, under the panel (`selector_screen.gd`). Also visible in that frame, and **not modelled**: the game's own panel (dark radar window, fuel can and bar) is already rising under the choice panel's contents.

## Step 3: the world scale

Document 43 traced the focal length (300), which the port's camera uses (`CAMERA_HFOV_DEG`, 320 world pixels across the view's 320 screen pixels at the 45 degree tilt). The classic view widens the field of view so its 320 x 152 rectangle shows what the modern layout shows across the window, so horizontally it is the original's native scale. A measurement against the footage: the hazard-bordered pad is about 26 original pixels wide in the footage (197 s, camera settled) and 26-27 in the port's classic view without the swoop (`RF_NO_SWOOP=1`). So the classic view's coverage matches the original's; document 96's caveat ("not the original's exact coverage") is withdrawn. What remains unmapped is only the swoop-in's start values (document 90).

## Not done

The hangar's own panel slide-in (the game panel rising under the choice panel); the `[0x448d20] == 0` no-animation case (a display-enabled global that is always set in normal play); "moved by `dt`" is the port's tick count, as for the bars.
