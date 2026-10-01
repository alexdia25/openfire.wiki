# 80. Worked example: what the home pad really looks like, and how the original tells you you're in position to dock

**Question:** the user asked how a player is meant to know they're positioned to dock, and pointed out the home pad renders as a plain beige circle. Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## Step 1: the "beige circle" was never the pad — it was hiding it

The circle is `game/debug_marker_renderer.gd`'s spawn-point marker (`TEAM_COLOURS[0] = Color(0.82, 0.71, 0.55)`, a flat debug primitive, its own header says plainly "**none of this is real game art**"), baked onto an always-on overlay plane
(`DebugMarkerOverlay3D`) that document 44 already gated behind an env var — but the wrong way round: `RF_DEBUG_NO_MARKERS=1` had to be set to **hide** it, so every ordinary run showed it **on top of** the real terrain, including the home tile.
Underneath it the whole time was cel **90** (91 for the other team), the level's actual `HOME_ART_BASE` ground art. Extracting it directly (`packs/original_pc/sprites/art_atlas.png` at its sprite rect) shows a **bolted grey hatch with a yellow-and-black
hazard-striped border**, a brown (green for team 1) centre panel split down the middle like a two-leaf door — a hangar entrance, not a "bullseye" as the registry had it (`marker.target.bullseye_green/cyan`, `confidence: visual`, evidently written without a close
look). Corrected by hand (`packs/registry/asset_ids.json`, matching `AUDIT10` in `classify_batch2.py`): `structure.hangar_hatch.tan` / `.green`. Document 44, which had *already* correctly called it "the spawn tile's striped pad" in passing, gets a correction note pointing here.

**Fixed:** `DebugMarkerOverlay3D` now defaults off (`RF_DEBUG_MARKERS=1` to opt in, replacing the old opt-out `RF_DEBUG_NO_MARKERS=1`), so the real art shows in ordinary play. A screenshot confirms the hatch, hazard stripes and all, right where the tank sits.

## Step 2: the readiness signal — `FUN_0040b400`

Document 77's dock trigger (the shared per-tick check: `if (moving) skip; if (wrong tile) skip; if (out of tolerance) skip; if (a fire button is held) dock; else FUN_0040b400(player)`) has exactly one caller (`FindCallRel.java 40b400`: only
`0x40bfb4`, inside that same check) and exactly one call site downstream from the "not pressing anything" branch. So **`FUN_0040b400` runs precisely when a vehicle is stationary, on its own pad, within docking tolerance, and not currently pressing a button** —
which is exactly "you are in position; a fire press would dock you now." Decompiled:

```c
void FUN_0040b400(int player) {
   accum[player] += dt * (0x2666/65536);              // ~0.15 a tick
   while (accum[player] > 1.0) {
      cel = celtable[player == 0 ? 90 : 91];           // this player's own home pad cel
      plut = *(int*)(cel + 0xc);                        // the cel's PLUTPtr, dereferenced: a runtime colour-table pointer
      // rotate 7 consecutive 16-bit colour words at plut+0x30..plut+0x3c by one slot
      saved = word_at(plut, 0x3c);
      for (each of the 6 pairs, highest to lowest) word_at(plut, off+2) = word_at(plut, off);
      word_at(plut, 0x30) = saved;
      accum[player] -= 1.0;
   }
   if (a camera is following this player) camera.flags = (camera.flags & ~0x1300) | 0x2c80;   // a UI/state bit, not chased further
}
```

**A colour-cycle animation, run only while parked and ready.** The accumulator reaches 1.0 every `65536/0x2666 ≈ 6.83` ticks, so it steps **about 9.1 times a second** — a fast strobe, consistent with a hazard-light border. This is the game's actual answer to
"how do you know you're in position": **the pad's warning-stripe border visibly animates while you sit there, and stops the instant you drive off or the moment you dock.** Nothing else marks a stationary, correctly-placed vehicle; there is no separate HUD
readout for it in anything traced so far.

How that translated: the trigger (moving / wrong tile / out of tolerance / button-pressed) is exactly document 77's `can_dock`, already written, called here with no button check added — and the `accum[player] += dt * rate; while (accum > 1.0) { ...; accum -= 1.0 }`
shape (an accumulator that can fire more than once a frame at low framerates) became `game/dock_ready_indicator_3d.gd`'s step loop, keeping the same "may advance several steps in one call" shape:

```gdscript
const STEP_TICKS := 65536.0 / 0x2666   ## ~6.83 ticks a step, from FUN_0040b400's accumulator rate

func _process(delta: float) -> void:
    var ready := mc.vehicle != null and mc.can_dock(mc.vehicle)   # the same trigger as FUN_0040b400's "else" branch, minus the button check
    _ring.visible = ready
    if not ready:
        _acc = 0.0; _step = 0; return
    _acc += delta * Vehicle.TICK_HZ
    while _acc >= STEP_TICKS:          # FUN_0040b400's `while (accum[player] > 1.0)`
        _acc -= STEP_TICKS
        _step = (_step + 1) % COLOURS.size()   # FUN_0040b400's 7-word rotate, standing in as "advance one step"
```

## Step 3: pinning down the exact bytes, and finding they aren't the hatch's own colours

Cel 90/91 are ordinary (`PRE0 == 0`) cels, so `PLUTPtr` is a file offset into the **shared** palette (`0x282CC`, document 20), and the load-time fixup (`FUN_004248c0`, decompiled: `if (field != 0) field += buffer_base` for `NextPtr`/`SourcePtr`/`PLUTPtr`
alike, no reformatting) just adds the loaded-file's base address to it — so the bytes the rotation touches at runtime are, byte-for-byte, the same bytes sitting in `ART.CAR` at file offset `0x282CC + 0x30` through `+0x3D`. Reading them directly:

```
+0x30..+0x3D:  92 bf 75 00 89 b5 71 00 83 ac 6c 00 7d a2
```

Running the **exact** rotate the disassembly performs (save the word at `+0x3C`, shift the other six up by one slot, drop the saved word into `+0x30`) in Python, translated instruction-by-instruction rather than summarised, and checked by running it 7 times
and confirming it returns to the starting bytes exactly at step 7:

```python
# 0040b453  MOV BX, word[EAX+0x3c]         -> saved = buf[+0x3c:+0x3e]
# 0040b45a..0040b485  six MOV/MOV pairs, each "word[+N] = word[+N-2]", highest N first  -> the for-loop below
# 0040b489  MOV word[EAX], BX              -> buf[+0x30:+0x32] = saved
saved = buf[base+0x3c:base+0x3e]
for off in [0x3c, 0x3a, 0x38, 0x36, 0x34, 0x32]:
    buf[base+off:base+off+2] = buf[base+off-2:base+off]
buf[base+0x30:base+0x32] = saved
```

Interpreting the RGBQUAD entries these bytes belong to (`tools/convert_car.py`'s own `read_palette`, entries 12-14) gives a real, reproducible 7-step sequence — entry 12 alone cycles `(117,146,191) -> (191,125,162) -> (162,0,108) -> (108,131,172) ->
(172,0,113) -> (113,137,181) -> (181,0,117) -> (117,146,191)`, a blue-grey/magenta flicker, not the yellow/black of a hazard stripe.

**Then the check that mattered:** does cel 90's own 32 x 32 indexed bitmap use palette entries 12-15 (pixel byte values 22-25, after the documented "`shared_plut[byte-10]`" rule) *anywhere*? Extracting its raw indexed pixels (not the already-converted PNG) and
scanning all 1024 of them for byte values 22-25 found **none** — the hazard-stripe border actually uses a *different* repeating 7-value pattern (`39, 62, 65, 66, 61, 38, 39`, i.e. entries 29, 52, 55, 56, 51, 28, 29), nowhere near entries 12-15. **So `FUN_0040b400`
provably does not touch the hatch's own colours.** It rotates a real, identifiable palette region — just not this one's. What (if anything) on screen actually uses entries 12-15 is not known; it may be some other decoration, a rarely-visible UI element, or
even something with no on-screen effect in an ordinary match. This is a stronger and more honest result than "the exact colours aren't pinned down" (document 80's first pass): the mechanism is fully traced: trigger, cadence, and the precise 7-word rotate and its
real resulting colour sequence; only *what it's for* remains open.

## Step 4: a second bug, in the hangar screen's own pointer — invented, not the original's

While screenshotting the hangar screen (document 78) for this, two small red pointer ticks turned up floating in open dirt, well outside the selected bay. The pointer's *position* data (table `0x4491c0`, re-dumped in full to be sure) was correct and matched
what was already in `tools/extract_selector.py` exactly. The bug was in `game/selector_screen.gd`'s own drawing code: it mirrored the pointer for the two right-hand bays (Tank, Jeep) using a **negative-width destination `Rect2`** passed to
`draw_texture_rect` — a common Godot flipping trick, but one that **doesn't scale correctly through an `AtlasTexture`** in this engine version: the texture draws at its native 1x size instead of the intended 2x, so the flipped copy's bounding box lands
far to the right of where it should. That mirroring was never traced from the code in the first place (document 78 only read "two red ticks", nothing about a flip flag in the table), so it's simply **removed**: the pointer now draws identically for all four
bays.

That fix landed the pointer roughly in the right area, but still visibly low and a touch right of where it belonged. The hangar cel (2075) itself has the answer: its bottom rail is carved with **seven small square recesses**, 5 pixels apart (found by scanning
the raw pixel row: three dark pixels, two lit ones, repeating). The pointer sprite (35 x 2, cels 2091-2093) has its two red ticks exactly 15 pixels apart — three of those 5-pixel recesses — so it's built to seat two of the seven slots at once, lit up. Both the
pointer's `(0.4, 1.0)` nudge and the vehicle picture's `(2, 3)` nudge turned out to be **exactly that: invented nudges**, added without checking against the art, and both wrong. Compositing the real cels in Python at the *raw*, un-nudged table positions —
no adjustment at all — dropped both ticks precisely into two of the seven recesses and sat every vehicle flush on its tray, confirmed against all four bays. Both nudges are now removed; the port draws these at the exact traced coordinates:

```gdscript
# game/selector_screen.gd, before (both nudges invented, neither traced):
_blit(cel_pic, Vector2(hx, hy) + pic + moved + Vector2(2, 3), 0.5)
var pp := Vector2(hx, hy) + Vector2(e["pointer"][0], e["pointer"][1]) + Vector2(0.4, 1.0)
_blit(int(cels["pointer"]) + frame % 3, pp, 1.0, float(e["pointer"][0]) > 60.0)   # + the invented mirror

# after (the raw table position, table 0x4491c0 via tools/extract_selector.py, no adjustment):
_blit(cel_pic, Vector2(hx, hy) + pic + moved, 0.5)
var pp := Vector2(hx, hy) + Vector2(e["pointer"][0], e["pointer"][1])
_blit(int(cels["pointer"]) + frame % 3, pp)
```

The check that found this: compositing the real extracted cels in Python at candidate offsets and comparing pixel-for-pixel against the carved slots, rather than eyeballing an in-engine screenshot —

```python
img = hangar.copy()
img.alpha_composite(pointer_sprite, (87, 73))   # raw e["pointer"] for Tank, no nudge
# -> the two red ticks land exactly on two of the rail's seven recesses
```

## Applied in the port

- **Registry**: cels 90/91 renamed and correctly described (Step 1).
- **Debug overlay default flipped**: `game/terrain_view_3d.gd` now needs `RF_DEBUG_MARKERS=1` to show the spawn/pool markers; they no longer cover real art by default.
- **A visible "dock ready" cue** — since the traced animation demonstrably isn't a hatch effect, there is nothing left to faithfully reproduce here, so this is now documented as a full invention rather than an approximation of something known: `game/dock_ready_indicator_3d.gd`
  draws a border around the home pad, visible exactly when `MatchController.can_dock(vehicle)` is true (the same eligibility test document 77 uses, independent of whether a button is actually pressed — matching `FUN_0040b400`'s own trigger condition), cycling a
  made-up hazard-light palette at the **traced cadence** (`65536/0x2666` ticks a step, ~9.1/s). Neither the ring shape nor its colours are the original's; the file's header says so plainly.
- **A text cue** in the placeholder HUD (`[DOCK READY - press fire]`) for the same condition, since the placeholder HUD already exists as an honest stand-in for the untraced real interface.
- **The hangar pointer's invented mirroring is removed** (Step 4); `_blit`'s `flip` parameter is gone with it, and its and the picture's invented pixel nudges are removed too — both now draw at the raw traced table coordinates, which line up exactly with
  the hangar art's own carved slots and trays.
- Checked by screenshots (the dock-ready ring cycling through four colours while parked, absent while driving away; all four hangar bays' pointers seated in their slots and every vehicle flush on its tray) and the existing test suite (unaffected).

## Addendum: a full-file scan, prompted by the user asking to check the overworld's own entry to the hangar again

Step 3 above only checked cel 90/91 (the hatch) for palette bytes 22-25 (shared-PLUT entries 12-15, the range `FUN_0040b400` rotates) and found neither — leaving open whether *something else* in `ART.CAR` is the real target. Scanning the raw indexed pixels of
every one of the file's 2161 shared-PLUT, non-effect cels (not just the hatch) for those four byte values found exactly **one** hit in the whole file: cel 2140 (128 x 112), which contains a single pixel of byte value 24 (entry 14) among its other three colours
(24, 32, 136, 165). Rendering it through the shared palette shows why that's not a real answer either: it's a dense grid of monospaced digits 0-9, white on dark blue — a font/digit sheet, not a hazard light, dock marker, or anything plausibly tied to docking.
The one matching pixel is almost certainly incidental (an anti-aliased edge shade between the sheet's two real colours landing, by chance, in the rotated range) rather than a deliberate design choice — four distinct byte values for what reads as a 2-colour
bitmap already says most of them are edge artifacts, not intended colours. (Also noted in passing: the registry's `"2140": "effect.static_noise.01"` is wrong given this render — it's a digit sheet, not noise; left as a small follow-up for whoever next touches
`packs/registry/asset_ids.json`, not chased further here.)

So the stronger, now file-wide version of Step 3's finding stands: **nothing in `ART.CAR` is a deliberate match for the palette range `FUN_0040b400` rotates.** This doesn't change the port's own honest conclusion (the ring in `game/dock_ready_indicator_3d.gd`
is a full invention, tracked as [issue #37](https://github.com/alexdia25/openfire/issues/37)) — if anything it reinforces it: whatever the original's hazard-light effect actually touched was very likely never a `ART.CAR` sprite at all (a raw UI rectangle fill, a
different asset file entirely, or something with no visible effect in practice), which a mask/cel scan like this one structurally cannot find. That would need a different kind of search (code xrefs to the runtime palette slots 12-15 directly, not asset content)
to settle, and is left as the open question, not resolved here.

## Addendum 2: the user says the footage shows the dock itself lighting up -- chasing the other lead this time

The palette-rotate dead end above is one of *two* things `FUN_0040b400` does; the other is the "camera flag" write Step 2's decompile showed but didn't chase ("a UI/state bit, not chased further"). The user reported that the real footage reads as **the dock
lighting up**, not a separate marker -- which points straight back at that second, unchased write, not another palette search. Re-disassembling the full function (`DisasmForce.java 40b400 40b4ca`) and cross-referencing it against
[document 71](71-worked-example-jeep-compass-and-announcer)'s independent trace of the same per-player record resolves what it actually touches, and corrects Step 2's guess:

```
0040b49c  EAX = player * 0xD0                          ; the SAME per-player record stride as document 71/108
0040b4a5  EAX = [0x48c8b4 + EAX]                        ; document 71: "a pointer to a small object (x at +0, y at +4, a further pointer at +8 ...)"
0040b4ab  TEST EAX,EAX ; JZ done                        ;   -- the home pad's own fixed record, not a camera
0040b4af  EAX = [EAX + 8]                                ; "... whose target's flags another reader of this same field twiddles" -- document 71 already flagged this exact write, unidentified at the time
0040b4b4  TEST EAX,EAX ; JZ done
0040b4b6  ECX = [EAX]                                    ; the target's own first dword
0040b4b8  ECX = (ECX & 0xffffecff) | 0x2c80              ; clear bits 8/9/12, set bits 7/10/11/13
0040b4c4  [EAX] = ECX
```

So it is **not** a camera struct at all: it is whatever object currently sits in the `+8` slot of the player's own fixed home-pad record -- the same record [document 71](71-worked-example-jeep-compass-and-announcer) resolved as "the level's own pad/dock
marker, not a value copied at spawn time". Chasing who else touches that record: `FUN_0040b510` (the ONLY other reader of `0x48c8b4`, found by a data-xref sweep) reads this record's `x, y` to spawn the lift/undock object -- `FUN_0042c290(0x44db40, player, x,
y, ...)`, **the exact class id document 89 already names as the lift object**. There is also a generic per-frame reset (`FUN_0040b4d0`, the only other writer): once a frame, for every player, it clears the *whole* 7-bit range (`AND 0xffffc07f`, i.e. bits
7-13 all at once) on the same `+8` target, then `FUN_0040b400` re-asserts its subset every tick the vehicle sits ready. That start-of-frame-clear/per-tick-reassert shape is exactly what a transient per-frame render flag looks like -- not a one-time state change.

**What the `+8` target actually is, and why "lighting up" fits:** nothing yet proves it, but the shape is suggestive enough to record as a real lead rather than drop. Bits packed at 7-13 of a first dword are exactly where a 3DO-era CCB's own flags word
(`Flags` is the CCB struct's first field, `tools/convert_car.py`'s `CCB_FIELDS`) keeps control bits -- Return Fire began life on 3DO hardware, and the whole blend-effect mechanism this project already reverse-engineered (document 9: `PRE0`, `PIXC`, shared
translation tables) is a software reimplementation of that hardware's own cel/blend pipeline. If the `+8` pointer is a per-instance copy of the pad's own CCB-like draw descriptor (not the shared, static one every ordinary tile reuses), toggling bits there
while parked-and-ready would make the pad's *own* draw call switch into a blend/recolour path for as long as the flag holds -- i.e. exactly "the dock lighting up", using the **same kind of background-recolour mechanism as the hangar spotlight** (document
9/64) rather than a separate sprite, which is precisely why the full `ART.CAR` pixel scan in Addendum 1 above could never have found it: there would be nothing to find in the asset data, only in which CCB flags get set at the moment of drawing.

**Not confirmed:** what object actually occupies the `+8` slot (a per-instance draw descriptor is a hypothesis fitting the evidence, not a read fact), and whether the renderer's blit path actually branches on these specific bits the way real 3DO CCB flags would
suggest -- that needs the dispatcher that reads a CCB's `Flags` field before blitting it, which hasn't been chased yet. Left as the next concrete step for whoever picks this up: find what reads bits 7/10/11/13 (or the full 7-13 range) of a CCB-shaped `Flags`
field during drawing, not just what writes them.

## Addendum 3: resolved -- the "CCB flags" guess was wrong, but the real mechanism was one grep away

Addendum 2's hypothesis (a per-instance CCB flags word) was a guess that turned out to be wrong in its specifics, but right that bits 7-13 feed a renderer, not a camera. Searching every decompiled function already sitting in this project's own scratch output
for the literal mask `0x3f80` (rather than guessing what kind of object `+8` points to) landed directly on `FUN_00408c80` -- and that function is not new: it is **[document 35](35-worked-example-coastal-decoration-mechanism)'s own coastal-decoration spawner**,
already fully traced for a completely different reason (placing trees and bushes near the coast):

```c
// FUN_00408c80, called once per tile as the floor is drawn (document 35)
uVar2 = (*param_2 & 0x3f80) >> 7;             // the tile's own 7-bit "coastal/decoration id" field (document 35)
if (uVar2 != 0) {
    local_10 = (param_3 + 0x10) * 0x10000;    // this tile's world-space centre
    local_c  = (param_4 + 0x10) * 0x10000;
    FUN_0041afb0(param_1, *(int *)(&DAT_00447038 + uVar2 * 0x38), &local_10, param_2, 0);  // queue a real decoration object here
}
```

**Bits 7-13 of a tile's in-memory word are the exact same field document 35 already named the coastal-decoration id** (set for ordinary coastal tiles by the level loader, `FUN_0042e4f0`). `FUN_0040b400` is doing nothing camera- or CCB-related at all: it is
**borrowing the home pad tile's own decoration slot**, every tick it's parked-ready, to make the generic per-tile decoration spawner (the identical mechanism that places bushes and saplings near the coast) queue a real object at the pad's tile centre --
id **89** (`0x59`, exactly the 7-bit value `0x2c80 >> 7` packs). `tools/data/coastal_decorations.json` (document 35's own extracted table) already has this id: a single part, **cel 1778**. The registry already has cel 1778 identified and confirmed on its own,
unrelated to docking: **`effect.glow.001`, `PRE0=5`, "per-pixel brightness index into the 32-row brighten table (explosion/glow gradient)"** -- the exact same kind of mask as the hangar cursor's own spotlight (cel 2077, issue #64), and (checked directly:
`convert_car.py`'s `_VALUE_MEANINGFUL_PRE0`/`rf_effect_cel.py`) one of only two real `PRE0==5` cels in the entire game. Decoding its raw mask (64 x 64, values 0-24, same shared PLUT as cel 2077) and rescaling for visibility renders a soft, round, centred
radial glow -- nothing like a hazard stripe or a ring, exactly like a light.

**So, fully resolved:** the dock-ready cue is a **soft round glow cel (1778), sitting at the pad's own tile centre, drawn through the identical background-recolour brighten blend as the hangar spotlight**, queued every frame through the game's completely
generic decoration-render path for as long as the vehicle sits parked and ready -- cleared instantly (`FUN_0040b4d0`'s per-frame reset) the moment it drives off or docks. That is "the dock lighting up", confirmed end to end: the trigger and cadence (document
80 Step 2), the exact id written (89, this addendum), what that id draws (cel 1778, `tools/data/coastal_decorations.json`), and what cel 1778 actually is (`effect.glow.001`, a confirmed `PRE0=5` glow mask). The earlier palette-rotate half of `FUN_0040b400`
(Step 2/3, Addendum 1) is still real and still runs at the same time, but the glow is almost certainly the effect the footage actually shows; where (if anywhere) the palette rotate is visible remains exactly as open as Addendum 1 left it.

**Applied in the port (issues #37, #64):** `game/dock_ready_indicator_3d.gd`'s invented ring is replaced with the real thing -- a flat world-space quad drawing cel 1778 (`effect.glow.001`) through the same background-recolour blend shader built for the hangar
spotlight (`game/shaders/background_recolour_3d.gdshader`, the spatial counterpart of the 2D one), visible exactly while `MatchController.can_dock()` is true, sized to the sprite's own pixel dimensions in world units. No colour animation: the decoration
mechanism draws a static part, not an animated one, so the real "9.1 steps a second" cadence belongs entirely to the still-unaccounted-for palette rotate above, not to the glow. Checked by `tools/tests/dock_ready_glow_check.gd`.

## Not done

What (if anything) on screen displays palette entries 12-15 -- Addendum 3 resolved the OTHER half of `FUN_0040b400` (the dock's own visible glow, cel 1778/`effect.glow.001`) but the palette rotate itself is still unaccounted for, since confirmed neither to
touch the hatch's own pixels (Step 3) nor any `ART.CAR` sprite file-wide (Addendum 1); which of the seven rail slots the original actually lights (this port's alignment happens to land on slots 2 and 5 of 7, since that's where the raw table coordinates put it — nothing traced says those two specifically matter over
another matching pair); whether the original mirrors its hangar pointer at all for the right-hand bays; the Heli's own docking readiness shown identically to the ground vehicles' in this pass (its tolerance is simply larger, 32 units, per document 77) —
nothing suggests it should differ, but that isn't confirmed either.

**Next:** back to [the next-steps doc](NEXT_STEPS).
