# 104. Worked example: the render descriptor: the Tank (and every moving part) as data

**Question** (issue #1, moddability step 5): the Jeep's wheels, the MSV's rack, the Heli's rotor and the Tank's turret were each drawn by their own code (`vehicle_render_3d.gd` for three types, a separate `vehicle_box_3d.gd` for the Tank). The original draws all four through one path, `FUN_0041b430`, from a descriptor (parts over a corner array) plus a per-type draw callback. Can the port do the same, so that a vehicle's moving parts are data a mod can write? Tools and conventions are in the [tracing cheat sheet](TRACING_CHEATSHEET); the Tank's turret is documents [39](39-worked-example-real-turret-and-barrel), [40](40-worked-example-turret-tip-linkage) and [64](64-worked-example-turret-and-raised-fire).

## Step 1: what the original's draw callbacks do to a descriptor

The callbacks are the only place a vehicle's parts move. Each does one of three things to the descriptor before `FUN_0041b430` draws it:

- **recompute some corners** from a base table and a constant (the Tank's barrel tip and muzzle ring, the MSV's rack, the Jeep's wheel strips);
- **pick a cel** for a part (the Jeep's wheel strip is cel 457 + the integer x mod 4, the MSV's canisters drop a cel per rocket fired);
- **turn a whole object** (the turret is drawn a second time, with another descriptor, at hull angle + turret angle; the rotor is its own linked object).

The Tank's callback, `FUN_00402dc0` (decompiled in document 40), is the shortest of them:

```
void FUN_00402dc0(int param_1,int param_2) {
  FUN_0041b430(param_1,param_2);                       // 1. the hull, from the record's own descriptor
  if (**(int **)(*(int *)(param_1 + 0x2c) + 0x14) == 1) {
    iVar1 = *(int *)(*(int *)(param_1 + 0x2c) + 0x60);
    *(uint *)(param_1 + 0x1c) = *(int *)(iVar1 + 0x58) + *(int *)(param_1 + 0x1c) & 0x3fffff;   // heading += turret angle (state +0x58)
    iVar1 = *(int *)(iVar1 + 0x50);                                                              // the elevation (state +0x50)
  } else {
    iVar1 = 0;
  }
  if (iVar1 == 0) {
    FUN_00409b10(&DAT_0043e5ec,&DAT_0043e640,(int *)&DAT_0043e40c,7);          // corners 15-21 = base + offset
  } else {
    FUN_0041ae10((undefined4 *)&DAT_00488850,iVar1 << 2);                       // a rotation matrix from the elevation
    FUN_00410c60(&DAT_0043e5ec,&DAT_0043e640,(int *)&DAT_00488850,7);           // corners 15-21 = R * base
    FUN_00409b10(&DAT_0043e5ec,&DAT_0043e5ec,(int *)&DAT_0043e40c,7);           // ... + offset
  }
  *(undefined ***)(param_1 + 0xc) = &PTR_FUN_0043e9b8;  // 2. swap in the turret's descriptor
  FUN_0041b430(param_1,param_2);                        //    and draw again, at the turned angle
}
```

Two things to notice, both about the *port's old Tank code* rather than the original:

1. **The elevation-0 case is not a static shape.** The old box renderer used the descriptor's stored corners 15-21 when the gun was level and the rig only when it was raised. The original always computes them (`base + offset`, the `iVar1 == 0` branch). The stored values are what the compiler left in the slot (document 40), and differ from `base + offset` by up to 0.05 units; the rig at elevation 0 is the faithful one.
2. **The hull is the record's own descriptor, drawn by the same path as the Jeep's.** The port's box renderer instead took the six hull faces from hand-written centre and half-extent constants ("`FACES`") and oriented each one by looking at a screenshot. Nothing in the original distinguishes the Tank's hull from any other descriptor, so it should come from the same corner data.

## Step 2: the hull faces from the descriptor (and where they differ from the hand-written box)

`tools/data/vehicle_type_parts.json` (document 57) has the Tank's first six parts; in world units (raw 16.16 / 65536):

```
part 2  cel 182   [(-6.75,  12, 5), (-6.75, -12, 5), (-6.75, -12, 0), (-6.75,  12, 0)]   left tread
part 3  cel 182   [( 6.75,  12, 5), ( 6.75, -12, 5), ( 6.75, -12, 0), ( 6.75,  12, 0)]   right tread
part 4  cel 187   [(-3, -8.25, 5), (3, -8.25, 5), (3, -8.25, 0), (-3, -8.25, 0)]         front detail
part 5  cel 187   [(-3,  11.25, 5), (3,  11.25, 5), (3,   9.0, 0), (-3,   9.0, 0)]       rear detail
```

(x lateral, y = minus forward, z up.) Comparing with the old `FACES` table, which was the mean of these, three things differ:

- **Both treads have the same corner order.** Corner 0 (the image's top-left) is the back, corner 1 the front, on the left *and* the right face. Seen from outside, one of them is therefore the texture mirrored, which is exactly what keeps the big drive sprocket of `track.01` at the same end of the tank on both sides. The hand-oriented box had it at the front on one side and the rear on the other. (The Jeep's and the MSV's side panels use the same "same order on both sides" pattern; they were always drawn from the descriptor.)
- **The rear detail face is sloped:** its top edge is at y = 11.25, its bottom at 9.0. The box drew it vertical at the mean, 10.125. The front detail face is vertical, at -8.25.
- The hull top and bottom, and the whole turret assembly, come out pixel for pixel the same as before (checked from above and at several headings, turret angles and elevations; the only pixels that moved are one tread's texture (mirrored), the rear face, and the barrel tip by under 0.05 units).

I have not compared the sloped rear face with the reference footage, so that is "what the descriptor says", not yet "seen in the original" (needs-trace: a frame of the Tank from behind).

## Step 3: the descriptor, in the port

Everything the callbacks do is now a binding in the definition's `render` block (`packs/*/vehicles/<id>/vehicle.json`, written by `tools/build_pack.py:build_render`). The Tank's:

```
"parts":  [ {sprite_ids: [hull.01, hull.02, p167.yellow], flags: 8, corners: [...]}, ...six hull faces...,
            {sprite_ids: [turret.barrel.01, turret.barrel.02, ...], group: "turret",
             corners: [[3,-5.25,7], {"rig":"tip","point":2}, {"rig":"tip","point":1}, [0,-5.25,9]]}, ... ],
"rigs":   { "tip": {channel: "gun_elev_deg", rotate: {axis: "x", scale: -1},
                     base: [7 points from 0x43e640], offset: [0,-5.25,7] } },
"groups": { "turret": {rotate: [{axis: "y", channel: "turret_deg", scale: -1}]} }
```

`corner_idx` 15-21 of the turret's own 22-corner array are the ones `FUN_00402dc0` overwrites, so `build_render` writes a `{"rig", "point"}` reference in place of those corners and leaves the static ones alone. The renderer (`game/vehicle_render_3d.gd`) evaluates the rig exactly like the callback:

```gdscript
func _rig_points(name: String) -> Array:
	...
	var ang := deg_to_rad(vehicle.channel(String(rig["channel"])) * float(rot.get("scale", 1.0)))
	var c := cos(ang)
	var s := sin(ang)
	for b in base:
		out.append(Vector3(b.x + off[0], b.y * c - b.z * s + off[1], b.y * s + b.z * c + off[2]))
```

A channel is a number the vehicle publishes: the fields the behaviour modules drive (`turret_deg`, `gun_elev_deg`, `swim_amount`, `rotor_speed_steps`) plus a few derived ones (`Vehicle.channel()`: `position_x`, `salvo_index`, `salvo_reload_remaining`, `pitch_deg`, `bank_deg`, `heli_spinup_progress`, `rotor_mode`). The binding vocabulary is documented at the top of `vehicle_render_3d.gd`:

| binding | what it does | used by |
|---|---|---|
| `group` + `groups.<name>.rotate` | a node the parts turn with; angle = channel x scale, or accumulated (`rate`) | Tank turret, Heli rotor and its fold |
| `body.rotate` | the same for the whole vehicle | Heli pitch and bank |
| `rigs` + `{rig, point}` corners | corners recomputed from a base table by rotating about the lateral axis | Tank barrel tip and ring, MSV rack |
| `sprites_by` | pick the sprite by an index derived from a channel (`wrap` or clamp) | Jeep wheel frames (x mod 4), MSV canisters |
| `corners_by` | pick the whole corner set by an index | Jeep wheel strips (swim row), Heli rotor blade width |
| `scale_by`, `visible` | scale x,y by a channel; show only while the (scaled) channel is in range | Jeep swim ring, Heli blade bar vs folded pair |

## Step 4: confirmation

- `tools/tests/render_gallery.gd` draws every vehicle in 35 poses (turret angles, elevations, wheel frames, swim, salvo, reload, rotor modes, fold, bank, hit flash, both colours) with the old and the new renderer. The Jeep, MSV and Heli come out identical (at most five pixels differ, from nearest-sampling ties); the Tank differs only where step 2 says.
- `tools/tests/render_descriptor_check.gd`: each binding does what its table row says, and **a mod's vehicle with its own descriptor** (a hull and a gunner that turns by twice the turret angle and picks its sprite by the salvo) moves with no change to the renderer.
- The mod tool's vehicle preview now makes one slider per channel the descriptor binds to (`VehicleRender3D.channels_used`) instead of a `match` on the vehicle type, so a new vehicle gets sliders for its own moving parts.
- `vehicle_box_3d.gd` and the debug-only flat-card `vehicle_billboard_3d.gd` (with its `RF_DEBUG_VEHICLE_RENDER` switch) are gone; `vehicle_render_3d.gd` has no `vehicle_type`.

## Port choices left marked

- ~~Only the Tank's muzzle flash is presented.~~ **Fixed** (issue #53): the MSV's back-blast (record 0x4450d8) and the Heli's bomb flash (record 0x445168) were already fully traced -- `rocket_salvo.gd` and `heli_guns.gd` compute their attach offset in the same vehicle-relative frame (right, forward, absolute height) `terrain_view_3d._on_muzzle_flash` already expects, the same convention the Tank's own `cannon.gd` flash uses. Neither launcher rotates independently of the body the way the Tank's turret does, so neither needs the extra "yaw" the listener already defaults to 0. The only real gap was the listener's own `render.muzzle_flash` opt-in (true for the Tank only); dropped, so every shot spec with a "flash" now draws one.
- **The Heli's rotor geometry was transcribed** from the port's former constants (documents 63, 79, 85) into `tools/data/heli_rotor.json`, not re-read from the binary.
- Sprite ids still spelled in code: the mine embers, the Jeep's missile frames and the death skull frames (plan 2.7.5's list; they are not vehicle parts).
