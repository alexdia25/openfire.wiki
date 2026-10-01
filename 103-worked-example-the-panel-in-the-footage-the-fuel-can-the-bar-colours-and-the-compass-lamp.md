# 103. Worked example: the panel in the footage: the "hazard icon", the bar colours and the compass lamp

**Question** (issue #32): compare the port's panel with the reference recording. The recording (`Silent Software - Return Fire - 1996 [63fXImW5szI].mkv`, 1440 x 1080, never committed) has the game's 320 x 240 picture at exactly 4.5 x, so the panel (at (87, 168) of the picture, document 96) is a 648 x 252 crop at (391, 756) of a frame, and the port's classic layout (`RF_HUD=classic`, 1440 x 1080) lines up pixel for pixel. Frames: `ffmpeg -ss <t> -i <video> -frames:v 1 f.png`; the port: `RF_HUD=classic RF_VEHICLE=<tank|jeep|msv|heli> RF_NO_SWOOP=1 RF_DEBUG_SCREENSHOT=out.png --resolution 1440x1080`. Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## Step 1: the "yellow/black hazard icon beside the fuel bar" is the fuel can

NEXT_STEPS had one unmatched element: a yellow, black-edged square with a red corner mark beside the fuel bar on the Tank and Heli panels. Cropped and enlarged next to the port's base cel (1943 for the Tank, 1946 for the Heli; document 70 step 3) it is the same picture: **the jerry can of document 70 ("a yellow jerry-can (fuel) icon"), with a red cap and an X on its side**. It is part of the panel's base cel, not a separate element. Nothing to add; the "hazard" reading was the X hatching at 4.5 x after video compression.

## Step 2: the ammunition bar's colour is not always the ammunition colour

The same comparison showed a real difference. The footage's bars: fuel amber (253, 188, 0) on every panel; the **Tank's ammunition bar amber too** (253, 188, 0); the MSV's rocket and mine bars amber; the Heli's lower bar amber but its **right-hand bar dark olive (112, 108, 0)**. The port drew every ammunition bar olive (document 72's "the ammunition colour set at 0x446778"), so the Tank's, MSV's and the Heli's lower bars were wrong.

The colour comes from `FUN_00411da0` (kind 4, the ammunition bar; `DecompileMany.java 0x411d70 0x411f80`, `DisasmForce.java 0x411da0 0x411f80`):

```
00411e50  CMP dword ptr [EBX + 0x14],0x0        ; EBX = the slot; slot + 0x14
00411e54  JZ  0x00411e5f
00411e56  LEA ECX,[ECX*0x2 + 0x446778]          ; flag set:  the ammunition table
00411e5d  JMP 0x00411e66
00411e5f  LEA ECX,[ECX*0x2 + 0x446760]          ; flag clear: the FUEL table
```

(ECX is the step 0, 2, 4 or 6 from the thresholds document 72 read). So the table is chosen by **the slot's `+0x14` flag**. The element factory `FUN_00412cd0` (document 68) zeroes it for every new slot (`param_1[param_2 * 6 + 10] = 0`, slot `n` is at panel `+ 0x14 + n * 0x18`), so by default a weapon bar uses the fuel colours: amber. Two places write it afterwards, both for the Heli:

```
0040baee  MOV dword ptr [ECX + 0xd0],0x1         ; vehicle creation, only `if (record class == 3)`: slot 7 (0x14 + 7*0x18 + 0x14 = 0xd0) flag = 1
```

```
0040e7bf  MOV EDX,[ESI + 0xc]                    ; FUN_0040e7a0, the Heli's weapon switch (document 63: "toggles bit 28 and plays a sound")
0040e7c2  XOR EDX,0x10000000                     ; the selected-weapon bit
0040e7de  MOV [ECX*8 + 0x48c3d8],EDX             ; 0x48c3d8 = panel + 0xb8 = slot 6's flag = the bit
0040e7fe  NEG EAX  ...  0040e800  MOV [ECX + 0xd0],EAX   ; slot 7's flag = (the bit == 0)
```

So the Heli's two weapon bars trade the flag: **the selected weapon's bar is amber, the other one olive**, and the switch swaps them. Every other vehicle's flags stay 0: all their weapon bars are amber. The footage agrees at every point checked (Tank frame at 200 s, MSV at 400 s, Heli at 335 s: lower bar amber, right bar olive).

The port (`game/hud_panel.gd`):

```gdscript
static func uses_ammo_colours(vehicle_type: int, slot: int, selected_slot: int) -> bool:
	return vehicle_type == 3 and slot != selected_slot
...
	else:   # ammunition: FUN_00411da0
		var words2: Dictionary = hp["ammo_rgb"] if uses_ammo_colours(v.vehicle_type, int(b["slot"]), v.heli_weapon_slot()) else hp["fuel_rgb"]
```

`tools/tests/hud_bar_colour_check.gd` (8 checks): the function's four cases, and a real `HudPanel` for each of Tank (amber), Heli (amber + olive, swapped after `toggle_heli_slot()`) and MSV (both amber), against the footage's sampled colours. (Document 72's "ammunition colour set" is the colour of the *unselected Heli weapon* only; the table's `ammo_colour_words` in `hud/panels.json` were right, they were just applied to the wrong bars.)

## Step 3: the Jeep's compass is a lamp with 17 brightness steps

On the Jeep's panel the footage shows, at the compass's place (69, 6), a round lamp: dark red, bright red with a light halo, or **green** (frames at 132, 136, 142, 146 s: dim red on the way out, green at the enemy base, bright red carrying the flag home). The port drew the two "target rings" cels 1969 and 1971 as stored, a purple square with a yellow ring (document 71: "the per-value palettes are not read; the tables are filled at run time").

The tables are built in `FUN_00424950` (the art loader) from four cels' own palettes:

```c
DAT_00449654 = FUN_00424290(*(byte **)(DAT_0044964c + 0x20b54), *(byte **)(DAT_0044964c + 0x20b10), 0x10);
DAT_00449658 = FUN_00424290(*(byte **)(DAT_0044964c + 0x20bdc), *(byte **)(DAT_0044964c + 0x20b98), 0x10);
```

`celtable + 0x20b04` is cel 1969 (`0x20b04 = 1969 * 0x44`, document 71), and `+ 0xc` is a cel's PLUT pointer, so `0x20b10` is cel 1969's PLUT, `0x20b54` cel 1970's, `0x20b98` cel 1971's, `0x20bdc` cel 1972's. `FUN_00424290(a, b, 16)` (`DecompileMany.java 0x424290 0x424420`) makes 17 palettes of 16 bytes:

```c
pbVar1 = (byte *)(DAT_0046aa18 + 4 + (uint)*local_18 * 4);      // the game palette's colour of a[j]
pbVar2 = (byte *)(DAT_0046aa18 + 4 + (uint)*local_14 * 4);      // ... of b[j]
UVar5 = GetNearestPaletteIndex(DAT_0046a8f4, blue << 16 | green << 8 | red);   // each channel: p1 + ((p2 - p1) * step >> 4)
```

for entries `j = 1 .. 15` (entry 0 stays 0) and `step = 0 .. 16`. So **palette 0 is cel 1970's PLUT and palette 16 is cel 1969's own PLUT**, blended per channel and snapped to the nearest colour of the game's 256-colour palette (`DAT_0046aa18` is the `LOGPALETTE` 0x400 bytes after cel 0's PLUT, `FUN_00424420`). The four cels have their own 16-byte PLUTs of palette indices (`10 a3 a2 31 2f a1 a0 20 67 2b ...` at `0x28ad0` for 1969 and 1971, `... 33 32 a2 a0 a0 9a ...` at `0x28ae0` for 1970 and 1972): the lit palette has a bright green (index 0x67) for the flag lamp's centre pixel, a red (0x31 / 0x2f) for the home lamp's, and a lighter ring (0x20, 180 grey) that is the halo. That is what the footage shows.

`FUN_00412960` (kind 8, `DecompileMany.java 0x412960`) picks the cel by the sign and the palette by `|value|`:

```c
iVar4 = *(int *)(*(int *)(iVar3 + 0x60) + 0x5c);          // the compass value, state + 0x5c (document 71)
bVar5 = iVar4 < 0;  if (bVar5) iVar4 = -iVar4;  if (0x10 < iVar4) iVar4 = 0x10;
puVar1 = bVar5 ? DAT_0044964c + 0x20b04 : DAT_0044964c + 0x20b8c;    // cel 1969 (a flag target) or cel 1971 (home)
iVar2 = FUN_00413c90(puVar1);
*(undefined4 *)(iVar2 + 0xc) = *(undefined4 *)((bVar5 ? DAT_00449654 : DAT_00449658) + 8 + iVar4 * 4);   // its PLUT = palette |value|
```

(`+ 8 + n * 4` is the palette pointer array `FUN_00424290` fills: `pSVar4[iVar6 + 2]`.)

The port: `tools/extract_compass_lamps.py` (new) reads ART.CAR and writes `hud/compass_lamps.png`, 17 columns of 16 x 16 (column = `|value|`), row 0 cel 1969 and row 1 cel 1971, using exactly that blend and a nearest-colour search over the game palette. It checks that the palette it reads equals the runtime palette the pack already uses (`runtime[10 + i] = shared PLUT[i]`, document 20) for all 246 entries. In the panel:

```gdscript
static func lamp_region(value: int) -> Rect2i:
	return Rect2i(mini(absi(value), 16) * 16, 0 if value < 0 else 16, 16, 16)
...
	at.atlas = _lamps
	at.region = Rect2(lamp_region(cv))      # cv = mc.compass_value(v): document 71's -16..16
```

(without a lamp sheet in the pack the panel falls back to drawing the cel as stored). `tools/tests/hud_compass_lamp_check.gd` (10 checks): the region for -16, 0, 12 and out-of-range values, the sheet's size, the lit flag lamp green and the lit home lamp red, dim below lit, the halo ring lighter at step 16, and that a Jeep panel shows the lamp for its current value. The screenshot of the port's Jeep panel next to the 146 s frame: same lamp, same halo, same place.

**Assumptions** (marked in the extractor): the nearest-colour search is squared RGB distance with the lowest index winning a tie (GDI's exact rule is not verified); the game's palette for the search is the stored `LOGPALETTE`, not the live system palette. **Still open** (issue #39): the compass's home position (taken as the spawn; the original reads `0x48c8b4 + player * 0x34`).

## Step 4: what else the comparison showed (not fixed here)

| what | footage | port | tracked |
|---|---|---|---|
| Tank / MSV radar | a blue-green grid over the map, the player's blip, a small green mark | the map only, a plain green dot | #17 (grid, brackets, background: document 70 "not drawn") |
| Heli radar | a round disc with blue brackets at the diagonals, the player's icon and a `+` at its centre | a square map with two brackets | #17 (the disc is the base cel's dark circle; the port does not clip the map to it) |
| MSV mine bar, Jeep pips | the frames sampled catch later moments (mines and missiles spent) | full at the start of a level | nothing to compare: the layout, position and size match, the values are not the same moment |

The panel's layout, the base cels, the fuel bars, the pips' positions and the fuel can match the footage. The two-segment red/yellow pips beside the Tank's bars are part of the base cel (issue #28's question of what they show is still open).

## Addendum: the world view and the hangar screen

Continuing the same comparison (issue #32) past the panel: the world view, the vehicle-selection ("hangar") screen, and the loss/hangar's other pieces not yet checked.

### The world view matches

Frames of the Jeep driving off the pad (about 102-111 s) against fresh port screenshots at the same spot (`RF_VEHICLE=jeep RF_DEBUG_SCREENSHOT`, classic layout, same 4.5x crop as the panel): the camera's tilt and field of view (already RE-confirmed at a fixed 45 degrees, `game/terrain_view_3d.gd`'s header), the road width and the pad's hazard-striped hatch, and the palm trees' cast shadows (document 44's `SHADOW_ALPHA` ground quads) all land in the same place and at the same angle as the recording. No vehicle in the recording casts a shadow either, matching document 63's finding that live vehicles have none (only projectiles, missiles and wrecks do). Nothing to fix here.

### The hangar screen: mostly right, one effect invisible

`RF_DEBUG_AUTOPLAY=1` together with `RF_DEBUG_SCREENSHOT_WAIT_SELECTING=1` catches the docked vehicle-choice screen (`game/selector_screen.gd`, documents 76, 78, 80) for a screenshot. Laid over the recording's own hangar frame (about 91-99 s): the backdrop, the hangar picture, the four bays' frames and vehicle pictures, and the panel widget (fuel/ammo icons, the controller graphic) all match position and look. Two differences:

1. **The spotlight was invisible.** The cursor's bay is lit by cel 2077, one of document 9's confirmed `PRE0=5` effect masks: a per-pixel *brightness* value (0-24 of a possible 0-31, document 9's "brighten" table), meant to be looked up against whatever is already on screen through a shared translation table this pack doesn't build. `tools/convert_car.py` stores that raw value straight into the PNG's alpha byte, deliberately (its own comment: "the true colour requires the runtime-built translation table this converter does not have"), and `selector_screen.gd` was already drawing it as an ordinary additively-blended sprite (its own comment: "approximated by an additive layer") — but a 0-24 alpha out of 255 is about 9% opaque, so the "approximation" was in practice nothing at all: the port's hangar screen showed no spotlight, next to the recording's clearly visible grey cone over the selected bay.

    ```python
    # tools/convert_car.py, unchanged: the raw mask value straight into the alpha byte
    effect_buf[o] = effect_buf[o + 1] = effect_buf[o + 2] = 255
    effect_buf[o + 3] = covered           # covered is the mask's real 0-31 value, not a 0-255 opacity
    ```

    `game/selector_screen.gd` now rescales that once at setup, so the shape the mask actually encodes (a real gradient, not a flag) is visible, still with the same white/additive approximation for the colour and blend mode:

    ```gdscript
    # before: the raw mask drawn as-is
    var at := _atlas(String(_sel["sprites"]["highlight"]))
    if at.atlas != null:
        _glow.draw_texture_rect(at, Rect2(_glow_at, at.region.size * S), false, Color(1, 1, 1, 0.6))

    # after: rescaled 0-31 -> 0-255 once, at setup
    for y in glow_img.get_height():
        for x in glow_img.get_width():
            var c := glow_img.get_pixel(x, y)
            glow_img.set_pixel(x, y, Color(1.0, 1.0, 1.0, minf(c.a * 255.0 / 31.0, 1.0)))
    _glow_tex = ImageTexture.create_from_image(glow_img)
    ...
    if mc.selecting and _glow_tex != null:
        _glow.draw_texture_rect(_glow_tex, Rect2(_glow_at, _glow_size * S), false)
    ```

   `tools/tests/hangar_glow_check.gd` (5 checks): the raw mask's peak alpha is low (confirming the bug existed), the rescaled texture's peak is the real 24/31, and the colour is unchanged. Screenshot: the port's selected bay now shows the same triangular cone shining down onto the vehicle as the recording.
   **Update (issue #64): the real per-pixel background-recolour blend is now built**, not just visible. The additive-layer stand-in this step left in place read roughly 2.6x too strong and the wrong shape (a white-opacity curve, not the original's flat linear add) --
   see [document 80's addenda](80-worked-example-the-hangar-hatch-and-dock-readiness) for the exact formula (`FUN_00424420`'s brighten table, confirmed by decompiling it fresh) and `game/shaders/background_recolour_2d.gdshader` for the fix.

2. **The rail lights, inconclusive.** Document 80 already traced the bay's bottom rail as seven carved recesses lit by a two-tick pointer sprite (cels 2091-2093, ticks 15 px = 3 recesses apart) that blinks through those three frames; the port's screenshot shows exactly that, two lit recesses three apart. One single frame of the recording (about 95 s) appeared to show *three* lit recesses (at positions 1, 4 and 7); the frames immediately before and after it (91, 93, 97, 99 s) show the same bay with all seven dark. Given document 80's mechanism already accounts for two lit at a time and the sample size here is one compressed video frame, this doesn't overturn that trace — recorded here as a data point, not a claim, in case it comes up again with a cleaner capture.

### The radar's ping, seen for the first time

Document 68 already found the radar's ping (cels 1947-1962, 32x32 rings of growing size, drawn for any class-1 object that did something in the last 64 ticks, picked by distance) but had never seen it fire, since nothing in the port draws it and nothing in the shorter capture sessions had shown it. A busy multi-vehicle fight later in the recording (about 950 s) does: the radar window is almost completely filled by a smooth red-centre-to-yellow-edge gradient — several overlapping, differently-aged rings from nearby explosions and hits, not the single faint ring a quiet moment would show. `game/radar_view.gd` draws the map and the flag's blip only; the ping itself is traced but still unbuilt (noted on issue #17).

### A real Heli death, and a wrong guess corrected before it was written down

The same recording (about 850-900 s) catches a Heli actually dying: its body stays intact — a recognisable helicopter silhouette, tipped nose-down — sitting on top of a growing pile of grey rubble, with a separate fiery orange explosion breaking out underneath a moment later. It never breaks into pieces. The port's own wreck drop (`RF_DEBUG_WRECK=1`) instead shatters the falling Heli into a scattered burst of disconnected fragments — a different look, and very possibly the same fall-physics guess document 87's "Step 4" already flagged as self-contradictory (issue #29); noted there and on #26 (the tumbling render) with the timestamp, as a concrete target for whoever traces the real fall.

A nearby yellow shape in the same frame briefly looked like a running figure — worth checking seriously, given issue #46 asks whether on-foot infantry exist at all and nothing has ever confirmed or ruled it out. Zoomed in, it is a tumbling piece of yellow/black hazard-striped debris (the same stripe pattern as the fuel can and the hangar hatch border) with a dust trail, not a person. Recorded here only so the same shape doesn't get mistaken for infantry again — #46 stays exactly as open as before.

### Not yet compared

A precise, matched-frame check of the explosion/smoke visuals themselves (a single hit was tried with `RF_DEBUG_DESTROY_TILE`, which only advances one hit and gave a plausible-looking spark, but catching a specific multi-hit rubble moment needs a debug hook this session didn't build); the loss (skull) screen; and the front end after a win (already tracked, issue #51).
