# 102. Worked example: the Jeep's wheels: what the footage shows, and the depth tie between a wheel strip and its side panel

**Question:** the wheels of the Jeep z-fight in the port (reported while driving). How should they render, according to the reference footage, and what in the port ties? Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## Step 1: what the footage shows

The reference video (`Silent Software - Return Fire - 1996`, 1440 x 1080) has the Jeep in its opening minute: leaving the pad at about 102-107 s and driving along a road side-on to the camera at about 106-107 s (frames grabbed with `ffmpeg -ss 106 -frames:v 1`, the vehicle cropped and magnified 4x). On the near side the Jeep has **two round dark-blue wheels with grey tyres and a lighter hub cap, drawn in front of the hull's side, their bottoms level with the body's lower edge and a little below it; the hull's side panel shows only above and between them.** Nothing flickers or breaks up; a wheel is a whole disc over the panel. The far side's wheels are hidden by the body. At other headings the wheels appear as the near-side discs turned with the body.

## Step 2: how the original makes that

The Jeep's descriptor draws the two wheels as strips (parts 9 and 10) *after* the side panels (parts 1 and 2). The strip's cel is chosen every frame by `FUN_00402fc0` (`DisasmForce.java 0x402fc0 0x403060`):

```
00402fc1  MOV EAX,0x1c9                    ; 0x1c9 = cel 457, the wheel strip
00402fcd  MOV ECX,dword ptr [ESI + 0x2c]   ; the vehicle object
00402fd4  MOV EAX,dword ptr [ECX + 0x40]   ; its x position (16.16)
00402fd7  AND EAX,0x30000 ; SHR EAX,0x10 ; ADD EAX,0x1c9      ; cel 457 + (x >> 16 & 3): the strip steps once per unit driven (document 62)
00402fe4  MOV [0x0043fb38],EAX             ; into the parts' cel fields
```

Everything is queued in call order and painted in that order (document 89: `FUN_0041b250` -> `FUN_0041b2b0` -> `FUN_00436fb0` -> `FUN_00419820` copy a cel record into the draw list, which is flushed in order), so **the wheel strips simply cover the panel where they overlap: there is no depth test to lose.** The corners of the parts (`tools/data/vehicle_types.json`, read from RFIRE.BIN, document 57) show why that matters in a depth-tested port: part 1 (cel 432) is the quad x = -4.5, y -12..12, z 0..13 and part 9 (cel 457) the quad x = -4.5, y -12..12, z 0..8: **the same plane, the strip's area inside the panel's.** Part 2 and part 10 are the same on the +x side.

## Step 3: what the port did

The port draws each part as a quad and lets the GPU's depth test decide. For two quads in the same plane the depth values differ only by rounding, so which one wins changes from pixel to pixel and with the position and angle of the vehicle: z-fighting on the wheel. The camera's near plane is already 10 (`CAMERA_NEAR_PLANE`, which fixed the pad's layers in document 89), so this is not a precision problem but an exact tie. A survey of every type's descriptor for coplanar, overlapping parts finds exactly two such pairs: the Jeep's (1, 9) and (2, 10). (The survey I first ran on the Tank listed five coplanar pairs, but it merged the hull's descriptor and the separate turret descriptor into one space; see the addendum: in the geometry the Tank really draws there are none.)

## Step 4: the fix in the port

A part that lies in the same plane as an earlier part it overlaps is moved outward along its normal by a small step per earlier part it covers, so it wins the depth test exactly where the original's later paint would win:

```gdscript
# game/vehicle_render_3d.gd
const COPLANAR_STEP := 0.05   # PORT CHOICE: far under a pixel, above the depth resolution (about 0.0003 at 300 units with near = 10)

static func coplanar_shifts(parts: Array) -> Array:
	...
		for i in j:
			if _in_plane(quads[i], cj[0], n) and _boxes_touch(quads[i], cj):
				covered += 1
		...
		shift = (n if n.dot(centre) >= 0.0 else -n) * COPLANAR_STEP * covered
```

`_quad` adds the part's shift to each corner, so the animated strips (the wheel frame, the swim rows) keep it. `tools/tests/vehicle_coplanar_check.gd` (7 checks): the left strip moves -0.05 in x, the right +0.05, no other Jeep part moves, exactly two parts move, the size is between the resolution and a pixel, and the MSV and Heli descriptors (whose two coplanar parts only share an edge) move nothing.

**Checked how:** the Jeep was rendered side-on and pinned (`RF_DEBUG_HEADING=0` with `RF_DEBUG_NUDGE` for sub-pixel offsets), old renderer against new, everything else equal: the frames differ in 60 pixels, all inside the wheel band (tyre tops and hub rows), i.e. where the tie was being decided. A driving capture (`RF_DEBUG_DRIVE=1`) shows clean round wheels as in the footage. I could not see the flicker itself in a still (it needs the right position and angle), so the fix rests on the geometry above and on that pixel difference, not on a before-and-after of a visible artefact. **Confirmed by the reporter afterwards: the flicker is gone when driving.**

## Addendum: the Tank

The Tank's box renderer (`game/vehicle_box_3d.gd`) draws the six hull faces as sprites at their own positions (the top at y 0, the roof face at y 13.33, the treads at x = +-18, the front and back at z = -22 and 27) and the eight turret parts in the turret's own space (the top at y 24, the sides at x = +-8, sloped front and back panels, two sloped barrel panels, the muzzle ring at z = -32). The descriptor-space survey had put both descriptors in one list, which made the turret's parts look coplanar with hull parts that they are not near. `tools/tests/tank_coplanar_check.gd` builds the real quads (the faces, and the turret parts through `_turret_corners` at gun elevations 0, 8, 16 and 25) and asks the same question: **no part lies in the plane of an earlier overlapping one, so the Tank needs no shift.** The test stays as a guard. The helper moved to `game/coplanar_parts.gd` (`CoplanarParts.shifts` / `covered_pairs`) so any renderer can use it; `VehicleRender3D.coplanar_shifts` calls it.

## Not done
- The swim rows (document 62) reshape the strips so they stop being coplanar with the panels; the small outward shift stays and is harmless.
