# 108. Worked example: the radar's grid overlay

**Question:** continuing issue #17 after [document 107](107-worked-example-the-radar-ping)'s ping: document 68 already spotted cel 1963 ("a white grid on transparent") and cel 1964 ("four corner brackets with edge arrowheads") sitting in `FUN_004122d0`'s draw callback, but never pinned down exactly where or when either one draws. Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## Step 1: two cels, two very different amounts of tracing needed

The callback's own config struct (the "a" parameter, `record + 0x270`) carries a field at `+0x18` — not one of the panel factory's three stored parameters (`+8`/`+0xc`/`+0x10`, which are the tracked object's pointer, the map bitmap's cel and the config struct's own address respectively), but a value inside the config struct itself. Near the very end of the callback (`DecompileMany.java 0x4122d0 0x412790`, re-read for this document):

```c
iVar5 = *(int *)(iVar1 + 0x18);
if (iVar5 < 0) {
    iVar5 = FUN_00413c90((uint *)(iVar5 * -0x44 + DAT_0044964c));   // a different cel when negative -- not read further
    ...
    iVar5 = -*(int *)(iVar1 + 0x18);
} else if (iVar5 < 1) goto LAB_0041267b;
*(int *)(iVar1 + 0x24) = iVar5 + 1;          // the CURSOR's cel number, derived as the grid's + 1 -- 1963 + 1 = 1964
LAB_0041267b:
if ((*(int *)(iVar1 + 0x24) != 0) && (iVar4 = *(int *)(iVar4 + 0x5c), iVar4 != 0) && (-1 < *(short *)(iVar4 + 0x80))) {
    puVar8 = FUN_00413c90((uint *)(*(int *)(iVar1 + 0x24) * 0x44 + DAT_0044964c));   // draws cel 1964 here
    ...
    if (*(short *)(iVar4 + 0x80) < 8) {
        pbVar10 = (byte *)(*(short *)(iVar4 + 0x80) * 4 + *(int *)(iVar1 + 0x28));    // an 8-entry rectangle table, cropping cel 1964
        FUN_0041d350(puVar8, 0, *pbVar10, pbVar10[1], pbVar10[2] - *pbVar10 + 1, pbVar10[3] - pbVar10[1] + 1);
        ...
    }
}
if (0 < *(int *)(iVar1 + 0x18)) {
    iVar4 = FUN_00413c90((uint *)(*(int *)(iVar1 + 0x18) * 0x44 + DAT_0044964c));   // draws cel 1963 here, unconditionally
    *(int *)(iVar4 + 0x10) = *(int *)(param_1 + 8) + *(int *)(iVar1 + 4) + 0x8000;
    *(int *)(iVar4 + 0x14) = *(int *)(param_1 + 0x104) + *(int *)(iVar1 + 8) + 0x8000;
    *(undefined4 *)(iVar4 + 0x34) = 0xb;
}
```

**The grid (`iVar1+0x18`, cel 1963) needs nothing but its own field.** The last four lines run whenever that field is positive — true for every ordinary vehicle's radar record — and draw the cel at the window's own position with no other condition: no state, no timer, no object to check. It is drawn **last**, after the map bitmap, the flag's blip and the ping, so it sits on top of all three.

**The cursor (cel 1964, `iVar1+0x24`, always the grid's cel number + 1) needs a real trace of its own.** It only draws when `*(int *)(tracked_vehicle + 0x5c)` is a non-null pointer whose own `+0x80` (a 16-bit value) is `0` to `7`. Document 68 called `+0x5c` "child (the player's marker)" when it first read this line — a guess, not a confirmed field: `+0x5c` is heavily reused (document 65: a *flag's* own `+0x5c` is its wave-animation frame counter; document 64: a Tank's own `+0x5c` is the turret's aim target, zeroed to recentre it) and this document did not itself confirm what a vehicle's `+0x5c` holds when the radar callback reads it. `FUN_00412170`, kind 6's own init, sets the pointed-to structure's `+0x80` to `0xffff` at creation (off, by default) but does not create the structure itself. Nothing this pass read creates it or ever writes `0`-`7` into its `+0x80`; the 8-entry rectangle table at `iVar1 + 0x28` (four bytes each, `x0, y0, x1, y1` — a sub-rectangle crop of cel 1964) is real and readable, but neither what fills `+0x5c` nor what the eight states mean is answered here. **Not built. Left for whoever traces it next**, alongside document 107's still-open ping growth curve.

## Step 2: what cel 1963 actually is

Cel 1963 is one of document 9's `PRE0 == 3` masks — the same family the port already has to approximate for the [hangar spotlight](103-worked-example-the-panel-in-the-footage-the-fuel-can-the-bar-colours-and-the-compass-lamp) (there a `PRE0 == 5` "brighten" mask): a per-pixel **background-recolour blend**, where the mask's own byte value selects which row of the shared 256 x 256 tint table to blend the pixel underneath toward — not a plain sprite with its own colours. This pack has no real per-pixel blend built yet, so it gets the same additive-white stand-in the spotlight uses. Checking the raw mask bytes this time found a real difference from that case: cel 1963's dominant nonzero value is `192` (out of `255`, on about a quarter of its 32 x 32 pixels — a grid of lines), not the spotlight's `0`-`24` — no rescale is needed here for the shape to actually show.

## Applied in the port

`tools/extract_radar.py` now writes `"grid": {"cel": 1963}` into `radar.json`; `build_pack.py` resolves it to a sprite id the same way `"ping"` already is. `game/radar_view.gd` adds a second overlay `TextureRect`, built and added **after** the ping's (so it draws on top, matching the callback's own order), with the same additive `CanvasItemMaterial` the hangar spotlight uses, shown unconditionally:

```gdscript
if _rd.has("grid"):   # added AFTER _ping: FUN_004122d0 draws the grid last, over the ping too
	_grid = TextureRect.new()
	...
	var mat := CanvasItemMaterial.new()
	mat.blend_mode = CanvasItemMaterial.BLEND_MODE_ADD
	_grid.material = mat
	var s := mc.pack.get_sprite(String(_rd["grid"]["sprite_id"]))
	...
	_grid.texture = at
	add_child(_grid)
```

`tools/tests/radar_grid_check.gd` (6 checks): the pack carries the grid data; `RadarView` builds the overlay, sized to the window; its texture is the real 32 x 32 cel; it's visible unconditionally (no trigger, unlike the ping); it's added after the ping so paint order matches the trace. A screenshot of the panel's radar shows a clean cyan grid over the map, matching document 68's original description and the reference footage already gathered in document 103.

**Issue #17, what's left:** the corner-bracket cursor (this document's Step 1) and the fixed-colour fill drawn behind the map when the tracked vehicle is near the level edge. The "panel frame around the radar" turned out not to be a missing piece at all — the metal bezel is part of the panel's own base cel (document 70), already drawn by `HudPanel._base`; removed from `radar_view.gd`'s own list of gaps.

## Addendum: one step further into the cursor's `+0x5c`, and the off-map fill's colour

Followed `+0x5c` one step past where Step 1 left it. The vehicle's own creation function, `FUN_0040b700`, sets it directly: `*(int *)(new_object + 0x5c) = param_3[2]` — the third of its own three arguments, not anything derived from a class or state table. That function is only ever reached indirectly (`FindPointerRefsMulti.java 40b700` finds one reference, a data slot at `0x445440` — a class-dispatch table entry, not a call site `FindCallRel.java` can follow), so the caller that fills `param_3[2]` for a *vehicle* specifically would need tracing through that dispatcher next — a bigger step than this pass had time for. Still open, but the exact next question to ask is now precise: what does the generic "spawn object of class N" dispatcher at `0x445440`'s table pass as its third argument when `N` is a vehicle class.

The off-map background fill (`FUN_004121b0`, drawn behind the map bitmap whenever the tracked vehicle's radar window would run past the level's edge) traces to a real colour, just not one this project's tools can read: its PLUT override, `&DAT_0046aa04`, sits in memory the game only allocates and fills at runtime (`FUN_00424950`, the art loader, builds several such scratch buffers alongside the loaded file data) — there's no byte for it sitting in the static `RFIRE.BIN` a disassembler can show. The port fills black there instead, a port choice now recorded as one rather than an accidental gap.
