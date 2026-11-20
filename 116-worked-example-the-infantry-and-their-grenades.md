# 116. Worked example: the infantry and their grenades: where soldiers come from, what they do, and why level 1 has them

**Question:** [document 113](113-worked-example-the-originals-computer-opponents) found a class named **`MAN`** (class 14, name string at `0x44e440`) and one named `Grenade` (class 18). The registry had a ~100-frame running figure (cels 655-754) with no owner, [document 93](93-worked-example-the-buildings-stages-checked-against-the-code) called a building's "debris branch" `FUN_00434980` unmodelled because "nothing in level 1 uses it", and [document 99](99-worked-example-the-flag-leftovers-and-the-pad-clearing) took class 14 for "explosion shrapnel". What are the soldiers, where do they come from, what do they do? Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## The answer in one paragraph

**The MAN is a foot soldier.** Soldiers come from two places: a **damaged building** (a hit that leaves a building tile with exactly 1 hit point releases 2 to 9 of them, depending on the building) and a **destroyed vehicle** (one crewman steps out of the wreck). A soldier picks the nearest vehicle in the game, whatever its team, and **keeps away from it** at 0.2 units/tick; when it is on the other team and still has grenades (0 to 4, random), it stops 64 to 96 units away and **lobs a grenade** at the vehicle with a scatter of up to a quarter of the distance. A vehicle driving into a soldier, or any shell or explosion, kills it. **Level 1 has five such buildings** (3 kinds, 15 to 25 soldiers in all), so this is part of the vertical slice, not a later level's feature; document 93's "nothing in level 1 uses it" was wrong, and class 14 is the soldier, not shrapnel.

## Step 1: the classes

`0x44eb38` `MAN` (class 14), `0x448c70` `Grenade` (class 18), `0x4438e0` `Stay` (class 17: a body or wreck mark left on the ground, [document 99](99-worked-example-the-flag-leftovers-and-the-pad-clearing)). The MAN's table:

| `0x44eb38 +` | value | meaning |
|---|---|---|
| `+0x08` | `0x433a50` | init |
| `+0x10` | `0x433ab0` | per-tick: run the behaviour in `obj+0x18` until it returns 0, then step the animation; **removed 120 ticks after it was last drawn** (`obj+0x5c`, stamped by the draw callbacks) |
| `+0x14` | `0x44e928` | draw descriptor (walking); `0x44e9c0` while throwing, `0x433a10` its callback |
| `+0x1c` | `0x434460` | first behaviour |
| `+0x30` | `0x7d` | size word (not traced) |
| `+0x34` | `0x433c40` | blocked by a tile: remember the tile (`obj+0x68`) |
| `+0x38` | `0x433c60` | touched another object: a **Vehicle** crushes it, anything else is remembered as an obstacle (`obj+0x58`) |
| `+0x3c` | `0x433ce0` | hit by a projectile or explosion: dies |

Fields as used: `+0x2c` the target vehicle, `+0x40/+0x44/+0x48` position, `+0x4c` heading, `+0x60` the next decision time, `+0x64` the throw animation phase, `+0x68` / `+0x58` the last blocking tile / object, `+0x6c` a "home" tile, `+0x70` (signed byte) **grenades left**, `+0x71` a steering offset, `+0x72` the animation state (0-4), `+0x73` in water.

Constants (`DumpDwords.java 0x44ea90 52`): walking speed `0x44ea9c = 0x3333` (**0.2 units/tick**, 12.5 units/s), `0x44eaa0 = 0x1999`, animation speed `0x44eaa4 = 0x3333`, the minimum throw distance `0x44eac0 = 0x400000` (**64 units**), and the grenade-count table (16 bytes at `0x44eab0`): `0 0 0 1 1 1 1 1 2 2 2 2 3 3 3 4`.

## Step 2: where they come from

**Buildings.** The function `FUN_00434980(tile, entry)` is the "debris" call inside the building damage functions ([document 93](93-worked-example-the-buildings-stages-checked-against-the-code), `FUN_0042e8c0`, and the identical copy in `FUN_0042e7f0`), made when a hit leaves **exactly 1 hit point** (`hp > 1 && hp - dmg < 2`) on an entry whose field `[3]` has bits `0xff8000`. Decompiled:

```c
team = (*tile & 0xc000) >> 14;  if (entry[3] & 0x8000) team ^= 1;        // bit 15 of [3]: the soldiers belong to the OTHER team
n    = ((entry[3] & 0xf00000) >> 20) - ((entry[3] & 0xf0000) >> 16);      // max - min
if (n < 1) return 0;
count = n + FUN_0041d3d0(n);                                              // n to 2n - 1
FUN_0042e480(tile, &pos);                                                 // tile centre
if (entry[2]->shape != 0)   // scatter over the left half of the footprint in x; the y scatter is always 0 (document 168)
    for (; count > 0; count--) FUN_0042c290(0x44eb38, team, pos.x + shape.x0 + rand(width), pos.y - rand(height), 0, 0);
else
    for (; count > 0; count--) FUN_0042c290(0x44eb38, team, pos.x, pos.y, 0, 0);     // all on the tile
```

Reading the 126 entries of the coastal table (`0x447030 + id * 0x38`, field `[3]` at `+0xc`) for `[3] & 0xff8000` and a hit-point count of at least 2 (a 1-hit-point tile can never be "left with exactly 1"):

| ids | hp | `[3]` | soldiers per building | team |
|---|---|---|---|---|
| 15, 16, 17 | 5 | `0x848001` | 4 to 7 | **the other team** (flag `0x8000`) |
| 23-30 | 5 | `0x310000` | 2 to 3 | the tile's own |
| 31-34 | 5 | `0x730000` | 4 to 7 | the tile's own |
| 35 | 2 | `0x520000` | 3 to 5 | the tile's own |
| 36, 37, 38 | 3 | `0x610000` | 5 to 9 | the tile's own |

(Ids 18-21, 47 and 48 also have bits set but have 0 or 1 hit points, so they never qualify. The mapping of these ids to what they look like is not done: 23-30 have no ground art of their own, so they are decoration objects, [document 35](35-worked-example-coastal-decoration-mechanism).)

A hit of at least the building's hit points in one go (`hp <= dmg`) destroys it outright and releases nobody: a 4.0 bomb on a 2- or 3-hit-point building (ids 35-38) is a clean kill, while on a 5-hit-point building it leaves 1 hit point and **does** release them.

**Level 1 uses it.** `decorations` in `RFMAP001/level.json` has the building ids **24 at (49,56) and (101,83), 34 at (88,77) and (90,78), and 35 at (91,76)**, all team 1: 2-3 + 2-3 + 4-7 + 4-7 + 3-5 = **15 to 25 enemy soldiers**. Across the 204 levels, 189 have such buildings, a median of 81 tiles in a one-player level and 104 in a two-player one.

**Wrecks.** The "Destroyed Vehicle" object's behaviour `FUN_0040cd00` (class 6; [document 87](87-worked-example-the-vehicle-dying-wreck-sequence)), the only caller of `FUN_00434950(team, x, y)` (creates one MAN):

```c
if ((wreck->flags & 0x4000000) != 0) {
    if (wreck->shape[+8] == 0)  Stay(wreck->pos, ..., 0x3c, 0x2d0);          // no footprint: a ground mark instead
    else if ((wreck->flags & 0x1000000) != 0 && (man = FUN_00434950(team, x, y)) != 0) {
        step the man outward, 3 units at a time, until FUN_0041e4c0 says its footprint no longer overlaps the wreck's;
        wreck->flags &= ~0x1000000;                                          // once
    }
}
```

*Translation:* **one crewman per destroyed vehicle, on the wreck's own team, placed beside it.** **The two flags, traced afterwards (issue #74's leftovers).** `0x1000000` is set on the wreck by its init `FUN_0040c7e0` when the dying vehicle's state `+0x14` is below 1. **Corrected in [document 118](118-worked-example-the-wreck-the-fall-and-the-hit-reaction): `state+0x14` is the FUEL (document 54), not the hit points, so the flag means "ran out of fuel" and the crewman climbs out of a hulk whose vehicle ran dry; a vehicle that was shot leaves none.** `0x4000000` is set by the wreck's update `FUN_0040c8f0` when the wreck's speed is 0, its height below 1 and it is not over deep water: **the crewman appears once the wreck has landed and settled** (after the 8 ticks `FUN_0040cca0` waits). The body descriptor (`record+0x148`) has a footprint shape (`+8` non-zero) and the flat decal (`+0x160`/`+0x164`) has none; only a fuel death keeps the body, so only there does the `shape != 0` branch (the crewman) run. Every other settled wreck becomes a `Stay` mark instead. The previous guess about the vehicle code's flag meanings was wrong.

## Step 3: a soldier's day

> **Corrected by [document 168](168-deterministic-sim-13-the-foot-soldiers) (stage S5.5c):** `FUN_004345d0` (the walk away from the tile) is never reached: `FUN_00434460` sets it only when the met tile is non-zero, and its own loop runs until it is zero. A soldier born inside a tile instead walks out along its heading 4 units at a time until clear. A building's soldiers all start on one row: `rand(-top)` of a raw 16.16 number is below 65536 (`FUN_0041d3d0` is a 32-bit product), so `& 0xffff0000` leaves 0. The soldier faces the exact bearing (`FUN_00422e70` is not rounded to steps), and the throw rolls `rand(d >> 18)` four times even when it is 0.


**Birth,** `FUN_00433a50`: heading = one of 8 headings around 0 (`((rand(8) - 4) & 0x3f) << 16`), grenades `= table[rand(16)]` (0 for 3/16, 1 for 5/16, 2 for 4/16, 3 for 3/16, 4 for 1/16, mean 1.6), animation phase `0x60000`. **First behaviour** `FUN_00434460` pushes it out of any overlap with another MAN (tries 8 offsets from `0x44ead8`; if none fits, or the blocker is not a MAN, it is removed) and, if it was born inside a blocking tile, sends it away from that tile for 120 ticks (`FUN_004345d0`); otherwise on to ACQUIRE.

**ACQUIRE,** `FUN_00434350`:

```c
nearest = the closer of the two players' vehicles (DAT_0048c7b8[0..1]; a vehicle that has just left is remembered in DAT_00459a40);
FUN_0042cc50(self, nearest);                                     // target = it, whatever its team
mode = (dist > 0x1000000) ? 0                                    // farther than 256 units: IDLE
     : (target is a Vehicle of type 0 or 2 (Tank, MSV)) ? 2 : 1; // else the same behaviour, two flavours
self->+0x18 = {0x433d40, 0x433d80, 0x433d80}[mode];
self->+0x60 = now + 30 + rand(90);                               // decide again in 0.5 to 2 s
if (mode != 0) self->+0x71 = rand(5) - 2;                        // a steering offset of -2..+2 steps (5.6 degrees each)
```

**IDLE,** `FUN_00433d40`: when `+0x60` has passed, go back to ACQUIRE; otherwise stand (animation state 4 in water, else 1).

**WALK AWAY,** `FUN_00433d80` (the working part, trimmed). `FUN_00422e70(a, b)` is the heading from `a` toward `b`, so the `+ 0x200000` (180 degrees) turns it **away** from the vehicle:

```c
if (target == 0 || self->+0x60 < now) {                          // time to decide
    if (target && target->team != self->team && grenades > 0 && !in_water
        && FUN_0041d3d0(3) == 0                                  // 1 time in 3
        && 0x400000 < dist && dist < 0x600000)                   // 64..96 units
        { self->+0x18 = FUN_00434220; return 1; }                // THROW
    self->+0x18 = FUN_00434350; return 1;                        // choose again
}
heading = FUN_00422e70(&self->pos, &target->pos) + (self->+0x71 + 0x20) * 0x10000;   // away, plus the offset
step = 0x3333 * dt;  FUN_0042c830(self, step along heading);     // 0.2 units/tick
// blocked by a tile: try the four axis headings 90 degrees either side; blocked by an object: step away from it
```

*Translation:* a soldier **never walks at a vehicle**. It retreats from the nearest one, bending around obstacles, jittered by up to 11 degrees, and when one is on the other team, has grenades, and happens to be 64-96 units away, a third of the time (each half-second to two seconds) it throws.

**THROW,** `FUN_00434220` and `FUN_004159a0`:

```c
state = 2; if (phase <= 0x60000) {                               // at the right frame of the throw animation
    grenades -= 1;  phase = 0x60000;  self->+0x18 = FUN_00434320;       // PAUSE
    self->+0x60 = now + rand(60) + 0x78;                         // 120 to 179 ticks of pause
    aim = target->pos;  d = dist >> 18;                          // a quarter of the distance, in units
    aim.x += (rand(d) - rand(d)) * 0x10000;  aim.y += (rand(d) - rand(d)) * 0x10000;   // scatter, triangular
    FUN_004159a0(self, 0, &aim);                                 // launch a Grenade (class 18)
}
```

`FUN_004159a0` creates the grenade, fixes its launch speed from the distance, plays one of three throw sounds picked **uniformly at random** (`(&PTR_PTR_0044b9ec)[FUN_0041d3d0(3)]`; `DumpDwords.java 0x44b9e8 6` gives `0x44b748`, `0x44b760`, `0x44b778`, the three `Throw Grenade1` rows of [document 82](82-worked-example-the-sound-engine-and-cue-table)'s table, `Throw1/2/3.SDT`, which also explains why [document 84](84-worked-example-the-sound-index-table-and-impact-sounds) found three identical labels), links it to the thrower and gives it a shadow. Its flight is `FUN_00415730`, a parabola:

```c
t += dt;  vz = FUN_00410b70(speed, 0xec83);                       // vertical launch speed = 0.92 * speed
z = z0 + (vz + t * -0x666) * t;                                   // gravity term 0x666
x += FUN_00410b70(speed * 0x61f7 ...) * t along the heading;      // horizontal speed = 0.38 * speed
spin the picture (heading += 0x8888 * dt) ;
if (z < 0) { remove; explode: table index 0 on land, 1 on water, 2 on a road (tile art 0x49-0x53) -> table 0x448988 }
```

**PAUSE,** `FUN_00434320`: stand (animation state 1) until `+0x60`, then ACQUIRE again.

## Step 4: how a soldier dies

- **Crushed.** The collision handler `0x433c60`: if the other object is a Vehicle (any type, either team): play `0x44b718` (`Sound/ManCrush.SDT`, the `ManCrush` cue of [document 82](82-worked-example-the-sound-engine-and-cue-table)'s table, whose owner issue #46 guessed was the infantry), and **unless in water** leave a `Stay` mark (`FUN_0040ad10`, `Stay` class 17, one of three team-coloured variants, 60 ticks), then remove.
- **Shot or blown up.** `0x433ce0` is the same death for any projectile or explosion. **There is no hit-point check**: one hit of any size kills a soldier. (Document 99's class-17 "ground splash" is this mark, and the lift's pad-clearing sweep ([document 99](99-worked-example-the-flag-leftovers-and-the-pad-clearing)) removes these marks, not shrapnel.)
- **A soldier's own team does not protect it**: the walk-away behaviour applies to all vehicles, and the crush handler does not look at the team.

## Applied in the port (issue #74, 2026-10-02)

Engine `game/soldier.gd` (behaviour), `soldier_view_3d.gd` (drawing), `MatchController` (the world: release, movement, crush, kill, throw); the numbers are `tools/data/infantry.json`, which both importers turn into the pack's `world/infantry.json`.

*The release*, beside `FUN_00434980` and the damage functions' `hp > 1 && hp - dmg < 2` test:

```gdscript
if hp > dmg:
	if hp > 1 and hp - dmg < 2:
		_release_soldiers(t, id)   # the hit that leaves exactly 1 hit point throws the building's soldiers
	_tile_hp[t] = hp - dmg
	return false
...
var n := int(b.get("max", 0)) - int(b.get("min", 0))      # n = max - min from the entry's flags (the pack's `buildings`)
var count := n + randi() % n                               # n + rand(n)
var side := level.get_variant(t.x, t.y)
if bool(b.get("flip_team", false)): side ^= 1              # flag 0x8000
```

*Walking away*, beside `FUN_00433d80`'s `FUN_00422e70(self, target) + 0x200000` and the one-tick offset:

```gdscript
var away := (heading_to(position, target.position) + 32 + jitter) & 63     # +180 degrees is +32 steps
jitter = 0                                    # obj+0x71 is cleared as soon as it has been used once
var moved := _slide(away, ticks)              # 0.2 units a tick, sliding round tiles and soldiers
```

*The throw*, beside `FUN_00434220`: `grenades -= 1`, the 120-179 tick pause, and the aim scattered by `(dist >> 18)` units from two `rand` differences become

```gdscript
var s := int(d) >> 2                                   # a quarter of the distance, in whole units
aim.x += float(randi() % s - randi() % s)
aim.y += float(randi() % s - randi() % s)
thrower.call(self, aim)                                 # -> MatchController._soldier_throw: Projectile.start_lob(s.position, 0.0, aim)
```

and the grenade is **the Jeep's lobbed missile** (`FUN_004159a0` has exactly two callers, the Jeep's `FUN_00415b00` at `0x415c65` and this throw at `0x434306`): damage 1.5 and the landing records of document 61, with the thrower immune.

The soldier's sprites are **cels 655-754**: `FUN_00433950` picks the part block from the team and `((heading + 0x40000) & 0x380000) >> 19` (`0x44e4a8` team 0, `0x44e6a8` team 1, 0x40 bytes a facing), part 1 the body at `base + frame` (bases 655, 675, 695, 715, 735 for facings 0-4; facings 5-7 reuse 3, 2, 1 with the corner order swapped; team 1 is +10) and part 0 cel 755 (flag `0x10`). Frames: 0-5 walk, 6 the wind-up, 7-9 the follow-through, 9 the standing pose. Checked by `addons/openfire_engine/tests/soldier_check.gd` (the behaviour on a fake world, the release rule, crush, kill, throw), `tools/tests/infantry_pack_check.gd` (RFMAP001's five buildings release 15-25 enemy soldiers) and a real-scene screenshot (`RF_DEBUG_SOLDIERS=2900,2640 RF_DEBUG_LEVEL=RFMAP001`, run `terrain_view_3d.tscn` directly).

**The leftovers, traced and built:**

- **The shadow.** Part flag `0x10` is the port's known shadow flag (`FUN_0041b2b0` ignores it; the shell's shadow cel 1076 is the same kind of pure-white mask): cel 755 is the soldier's *shadow*, not a dust puff, drawn as translucent black (alpha 5/32) on the ground.
- **Wading.** Anim states 3 and 4 switch the draw descriptor to `0x44e9c0` (callback `0x433a10`): **no body at all**, one ground quad (corners `0x44e970`: x -4..4, y -4..12, z 0.5, so it trails behind) turned by the heading, cel `756 + 25 * team + frame` with frames 10-17 (moving: the phase wraps inside 10 to 18) and 18-19 (standing). That is cels 766-775 (tan) and 791-800 (green), the last of the registry's `dust_puff` cels, which are therefore the wading ripple. `Soldier._animate` ports `FUN_00433ab0`'s two wrap rules; `SoldierView3D` draws the rotated ripple.
- **The body mark** (`Stay`, class 17): `FUN_0040ad10` (descriptor `0x44ea58`, part `0x44ea38`) is a flat 8 x 8 ground quad, cel `806 + variant` (the registry's `trooper_clash` cels, now identified as the six splats), variant `2 * rand(3) + team` (`FUN_00433ce0`), removed after 120 ticks (`FUN_0040aca0`: created + 0x78); only on land. `GroundMark` and `GroundMarkView3D`.
- **The crewman** as above (`MatchController._on_wreck_crew` (it was `_on_vehicle_wrecked`, before [document 118](118-worked-example-the-wreck-the-fall-and-the-hit-reaction) moved the trigger to the wreck's settling after a fuel death), `_spawn_crewman`: stepped out 3 units at a time along the wreck's heading minus 90 degrees until clear of its footprint, as in `FUN_0040cd00`).
- **Removal when undrawn** (`FUN_00433ab0`: 120 ticks after the draw callback last stamped it): the port has no per-object drawn flag, so a soldier counts as drawn within 512 units (the Tank's spawn-rectangle extent, `record+0x27c * 16`) of a live vehicle. **Port choice**, in `world/infantry.json` (`active_half_extent`).

**Still port choices:** the scream and throw cues play only within 424 units of the player (cues are flat; positional audio is issue #22); the wreck's landing time is the port's own guess (issue #29); the registry still calls cels 655-754 `trooper_run` and 755-800 `dust_puff` (hand-editing the registry changes every pack id; left as is).

## Not traced, so port choices to avoid

- **The sprites.** Which cels are the walk, throw and idle frames, and the mapping from `+0x72` (0-4) and the phase `+0x64` to a frame (draw callbacks `0x433950` and `0x433a10`). The registry's `infantry` cels 655-754 are a visual guess, not yet validated.
- **A grenade's damage** and blast radius: it uses the explosion table `0x448988` like a missile; the records were not read for it ([documents 50 and 51](50-worked-example-explosion-records)). A grenade is not an ordinary projectile type (it is class 18), so its damage is not in `projectile_types.json`.
- **The crewman's trigger** (Step 2), **which wrecks have a footprint** (`record[+0x148]`), and **what `+0x30` (`0x7d`) means**.
- ~~**The home-tile walk** (`FUN_004345d0`): read as "walk away from the tile you were born in for 120 ticks", from the three lines that set it.~~ Unreachable ([document 168](168-deterministic-sim-13-the-foot-soldiers)).
- **How the soldier's team affects the vehicle's reaction:** nothing was found that makes a vehicle treat a soldier specially; vehicles crush them through the ordinary collision callback.
- ~~**The mid-walk throw** at the end of `FUN_00433d80` (the same conditions without the random roll, when the animation phase is exactly `0x90000` and state 1) is read, not understood.~~ It is the cornered throw: a soldier stuck on land long enough for STAND to reach frame 9 throws at an enemy within 96 units without the dice ([document 168](168-deterministic-sim-13-the-foot-soldiers)).

**Next:** back to [document 113](113-worked-example-the-originals-computer-opponents) for the overview and the issues this opens.
