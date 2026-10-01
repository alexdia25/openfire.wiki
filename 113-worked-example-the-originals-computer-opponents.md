# 113. Worked example: the original's computer opponents: what exists, and what does not

**Question:** issue [#33](https://github.com/alexdia25/openfire/issues/33): "`enemy_vehicle.gd` and `MatchController._on_player_destroyed` were written before tracing; the original's computer opponents are not traced." Phase 3's backlog line "AI state machines and target selection" had never been started, and [document 94](94-worked-example-terrain-passability-and-the-jeeps-road-following) pointed at an "enemy AI controller" at `0x42d0a0` as the place to start. What does the original actually have? Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## The answer, up front

1. **The original has no computer-driven vehicle.** A vehicle takes its orders from exactly two functions, a keyboard decoder and a joystick decoder (Step 1). The "AI controller" of document 94 is the joystick decoder.
2. **Its computer opponents are four kinds of object, none of them a vehicle:**

| Object | Class | What it is | Appears when | Document |
|---|---|---|---|---|
| **Turret Gun** | 2 | a fixed gun on a building tile; tracks and shoots the vehicle that sees it | an enemy-team tile with ids 49/50 is on a vehicle's screen | [114](114-worked-example-the-gun-turrets) |
| **Drone** | 9 | an aircraft that flies at a vehicle and strafes it | a vehicle stays in one tile for 360 ticks (level budget 0-5 per team) | [115](115-worked-example-the-drone-that-punishes-camping) |
| **MAN** | 14 | a foot soldier that keeps away from vehicles and lobs grenades (**Grenade**, class 18) | a building is left with 1 hit point; a vehicle is destroyed | [116](116-worked-example-the-infantry-and-their-grenades) |
| **SUB** | 15 | a submarine that rockets a Heli that leaves the map (**Death Missle**, class 16) | the Heli is a tile past the map edge | [112](112-worked-example-the-submarine) |

3. **Respawn, the other half of the issue, is already traced and built** (documents 73, 87, 88 and 95: the stock of vehicles, the wreck, the skull, the vehicle choice).
4. **What the port has under the name "enemy AI" corresponds to nothing in the original** (Step 5). Of the four objects above the port has only the submarine (`game/edge_guard.gd`, issues #68 and #69, built after document 112); the turrets, Drones and infantry do not exist in it.
5. **Level 1 is touched by one of them, the infantry**: five buildings in RFMAP001 release 15 to 25 enemy soldiers. It has no turrets and no Drones.

## Step 1: vehicles are driven by two input decoders, and nothing else

The vehicle's per-tick function `FUN_0040b980` reads its orders from a controller called through the object's `+0x18` field (`0x40bc06`: `CALL dword ptr [ESI+0x18]`, the result stored in the player block's `+8` input flags). The only place that field is set for a vehicle is `FUN_0042d1a0` (called once, from the vehicle's init at `0x40b7e0`):

```c
// FUN_0042d1a0(obj, slot)
b = DAT_0048c930[player * 0xd0 + slot];          // the player's input setting for this slot
if (b > 3) b = 0;
obj->+0x18 = (&PTR_FUN_0044baa8)[slot * 3 + b];  // the controller
```

and the table (`DumpDwords.java 0x44ba80 40`) holds only two distinct functions:

```
0x44baa8  0x42ce40  0x42cf30  0x42ce40   ; slot 0: setting 0, 1, 2
0x44bab4  0x42ce40  0x42cf30  0x42ce40   ; slot 1 ...  (and so on for slots 2, 3)
```

Both read the **same input device word** (`**(player + 0x18)`, plus the previous frame's in `**(player + 0x1c)`):

- `FUN_0042ce40` (setting 0 and 2): a **digital** decode. Four direction bits become the turn and throttle flags (`0x10000000` -> `0x10`, `0x20000000` -> `0x8`, `0x40000000` -> `2`, `0x80000000` -> `4`, none -> `1`, the friction bit of document 94), the three action buttons (`0x8000000`, `0x4000000`, `0x2000000`) each become a press / hold / release triple (`0x20-0x80`, `0x100-0x400`, `0x800-0x2000`, by comparing with the previous frame's word), two more map to `0x4000` and `0x8000`, and the low 16 bits are copied to the top half. This is the keyboard path the port implements.
- `FUN_0042cf30` (setting 1): an **absolute-direction** decode. With bit `0x10000` clear it turns the four direction bits into one of eight absolute headings (`0x100000` = 90 degrees steps and `0x80000` halves); with the bit set it reads two analog axes (`FUN_00410b80` = atan2 of the stick, `FUN_00410df0` = its length). It then writes that heading into the player block (`+0xb0`) and sets **both turn bits** (`OR EAX,0x18` at `0x42d0e7`) so the drive function steers to it with `FUN_004319e0`, "the auto-steer branch" of [document 45](45-worked-example-traced-vehicle-movement)'s addendum.

```c
if (uVar4 != current_heading) { flags |= 0x18; player->+0xb0 = uVar4; }     // 0x42cf30: "turn to this heading"
```

*Translation:* the thing that writes a target heading and presses both turn bits is **the joystick (stick or D-pad) path**, which steers like a modern twin-stick game: push toward where you want to go. **It is not an AI.** [Document 94](94-worked-example-terrain-passability-and-the-jeeps-road-following) and issue #30 attributed it to the enemy because its only visible writer was a function nobody had looked at; its table slot and its device-word input were never read. (The setting byte is per player and per slot, `DAT_0048c930 + player * 0xd0`; where it is written, the setup dialog or the command line, was not read. Which controller is a keyboard and which a joystick is read from the decode, not from a name in the binary.)

Negative, stated with its scope: **no function other than `0x42ce40` and `0x42cf30` is installed as a vehicle's controller**, and no code builds an input word from game state (`FindPointerRefsMulti.java 42cf30 42ce40`: only the table; `FindCallRel.java 42d1a0`: one caller). A computer opponent that drives a vehicle would need a third controller; the original has none.

## Step 2: every kind of object, by name

All objects are created by `FUN_0042c290(class_table, team, x, y, z, extra)`. Two ways of listing the class tables agree:

1. `FindCallRel.java 42c290` finds 29 call sites; the instruction before each is `PUSH <class table>` (for the 26 with an immediate; the other three build it in a register), giving the tables.
2. Scanning the data segment for the pattern *(class number, pointer to an ASCII name, code pointers)* also finds the tables that are only created through other paths (projectiles, via the table at `0x4489a0`).

`python tools/scan_class_tables.py` (in the openfire repo) reproduces the list from `RFIRE.BIN`. Slot 1 of every table is a pointer to the class **name**, which makes them self-describing (nobody had read the names: documents 44 to 112 call them "class 6", "class 14"):

| Class | Table | Name | What it is |
|---|---|---|---|
| 0 | `0x448878` | `Missle` | ordinary projectile (all types except 3 and 10) |
| 1 | `0x445438` | `Vehicle` | the four player vehicles |
| 2 | `0x44e2d0`, `0x44e320` | **`Turret Gun`** | document 114 |
| 3 | `0x44abb0` | `FWall` | flying wreckage / debris pieces |
| 4 | `0x443078` | `Shadow` | a shadow |
| 5 | `0x44db40`, `0x44db90` | `Storage` | the home pad's lift objects ([document 89](89-worked-example-the-hatch-leaves-and-the-pit)) |
| 6 | `0x4453e8` | `Destroyed Vehicle` | the wreck ([document 87](87-worked-example-the-vehicle-dying-wreck-sequence)) |
| 7 | `0x4488c8` | `TRACER` | projectile type 3 |
| 9 | `0x443838` | **`Drone`** | document 115 |
| 10 | `0x4430c8` | `Mine` | [document 60](60-worked-example-mines) |
| 11 | `0x44bb70` | `Expl` | explosions ([documents 50 and 51](50-worked-example-explosion-records)) |
| 12 | `0x44e3c0` | `Flag` | [document 65](65-worked-example-the-flag-object) |
| 13 | `0x44e370` | `Gate` | [document 56](56-worked-example-team-gates) |
| 14 | `0x44eb38` | **`MAN`** | document 116 |
| 15 | `0x44ec38` | `SUB` | document 112 |
| 16 | `0x448920` | `Death Missle` | the submarine's rocket |
| 17 | `0x4438e0` | `Stay` | a mark left on the ground (a body, a wreck) |
| 18 | `0x448c70` | `Grenade` | a soldier's grenade |

(No class 8 table exists. The tile objects `BNO_BUSH_1S`, `BNO_ROCK_1T`, `BNO_AMMO` and so on, found by the same scan, are *decoration* records in the coastal table, not object classes.)

The table's layout, now confirmed against four classes: `+0x00` class, `+0x04` name, `+0x08` init, `+0x0c` end handler, `+0x10` per-tick, `+0x14` draw descriptor, `+0x1c` first behaviour (copied to `obj+0x18`), `+0x30` a size word, `+0x34` blocked-by-tile callback, `+0x38` collided-with-object callback, `+0x3c` hit callback.

**Correction this makes:** class 14 is a soldier, not "a flying explosion-debris piece" ([document 99](99-worked-example-the-flag-leftovers-and-the-pad-clearing)).

## Step 3: which of these are opponents

An object is an opponent if it acts on its own against a vehicle. Of the 18 classes the Turret Gun, Drone, MAN (with Grenade) and SUB (with Death Missle) do. Mines, gates, flags, explosions, the lift and the ground marks are passive. The projectile classes belong to whoever fired them.

What all four have in common, which is what to build into the engine as a pattern rather than as four special cases:

- They are **linked to a target vehicle** (`obj+0x2c`, set by `FUN_0042cc50`) and lose it when the vehicle is destroyed or removed.
- Their **behaviour is one function pointer in `obj+0x18`** that the per-tick function calls until it returns 0, and that swaps itself for the next state (`WAIT -> TRACK -> FIRE` for the turret).
- They are **created by the world, not by a level object**: the turret by a tile being drawn, the Drone by a vehicle standing still, the soldier by a damaged building or a wreck, the submarine by a Heli leaving the map. A level never lists them; the level only sets how many (the Drone budget `unk4`), which tiles are turret or soldier buildings, and its difficulty.
- They are **team-aware**: each belongs to a team and acts against the other.

## Step 4: what a level asks of you

Counting the 204 levels' `level.json` (`levl_value`, `vehicle_params.unk4`, `decorations` with `coastal_id` and `variant`):

| LEVL | levels | Drones per team | median enemy turret tiles | median soldier-building tiles |
|---|---|---|---|---|
| 0 | 3 | 0 | 0 | 5 |
| 1 | 24 | 0 | 18 | 57 |
| 2 | 20 | 0 | 35 | 82 |
| 3 | 21 | 1 | 69 | 124 |
| 4 | 27 | 1 (3, 4 in one each) | 116 | 140 |
| 5 | 24 | 2 (3 in four) | 123 | 57 |
| 6 | 28 | 2 (3, 4, 5 in some) | 174 | 81 |
| 7 | 25 | 3 | 231 | 93 |
| 8 | 32 | 3 (2 or 4 in three) | 373 | 38 |

(The soldier-building columns are tile counts, not soldiers: each building gives 2 to 9, document 116. LEVL is the level's difficulty, [document 101](101-worked-example-the-victory-jingles-and-what-follows-the-ribbon).)

200 of 204 levels have turrets, 189 have soldier buildings, 157 have Drones. **RFMAP001 (the vertical slice's level) has no turrets and no Drones and five soldier buildings** (ids 24 x2, 34 x2, 35, all enemy-team): the one place the original's opposition reaches level 1. **RFMAP002 has 60 turret tiles, 89 soldier-building tiles and no Drones.**

## Step 5: what the port has

`game/enemy_vehicle.gd` (engine repo) and the spawn in `MatchController` (`EnemyVehicle` at every spawn point whose team differs from the player's):

```gdscript
const DETECT_RANGE_PX := 500.0
const FIRE_RANGE_PX := 300.0
const AIM_TOLERANCE_DEG := 8.0
...
func _get_controls() -> Vector2:                       # idle outside 500 px, else turn toward the player and drive at him
func _wants_to_fire() -> bool:                         # fire within 300 px and 8 degrees
```

It is a seek-and-shoot **vehicle**, and the original has no vehicle that seeks and shoots. What it is a stand-in for is the *second human player* in a two-player level (`_get_controls` replaces a player's keys); it is spawned only on levels with a second spawn point (the 104 two-player files), and **no one-player level, the whole of the vertical slice, ever gets one**. So it affects no level the port plays today except by being the thing that shoots back in two-player maps, and it should be labelled and kept (or dropped) as a **port feature**, not as the original's AI.

What is missing from the port against what this document found: turrets, Drones, soldiers and grenades (no code at all; the submarine, document 112, was built separately; tiles 49/50 are drawn and damaged like buildings and never shoot, soldier buildings are destroyed and release nobody). Document 93's statement that "nothing in level 1 uses" the building "debris branch" was wrong: it is the soldier spawn, and level 1 has five such buildings.

## Corrections made to earlier documents and issues

- **[Document 94](94-worked-example-terrain-passability-and-the-jeeps-road-following)** and the note on issue [#30](https://github.com/alexdia25/openfire/issues/30): "the enemy AI's steering channel" is the **joystick decoder**. Applied as a note in each.
- **[Document 45's addendum](45-worked-example-traced-vehicle-movement)**: the same attribution of auto-steer.
- **[Document 93](93-worked-example-the-buildings-stages-checked-against-the-code)**: the debris branch spawns soldiers and level 1 uses it.
- **[Document 97](97-worked-example-the-engine-loops)**: the `Drone.SDT` lead is the Drone (document 115); the `M` count it guessed is the mine count, not the Drone budget.
- **[Document 99](99-worked-example-the-flag-leftovers-and-the-pad-clearing)**: class 14 is the soldier, class 17 the mark it leaves.
- **[Document 75](75-worked-example-scattered-mines-and-the-mine-layer)** Step 4: `unk4` is the Drone budget.
- **Issue #46** (the infantry / rescue question): the infantry exist and are enemies that run from vehicles; **no rescue mechanic was found** in the soldier's code (it never follows or boards a vehicle; ids 15-17 release the *other* team's soldiers, which reads like a prison building but nothing picks them up).

## What was checked, and how far

- Every function quoted here was decompiled with `DecompileMany.java` or, for code Ghidra never made into functions (the behaviours reached through function pointers), `ForceDecompile.java` / `DisasmForce.java`; the field meanings are the cheat sheet's plus the ones named in each document.
- **Nothing here was run against the original**: there is no emulator trace. The checks are internal (the tables agree with the code that reads them; the per-level counts follow from data the converter already trusted) and one external: the reference footage shows green gun emplacements on walls and no computer-driven vehicle in 20 sampled frames. That is evidence for the turrets and consistent with "no vehicle AI", not proof of either, and no frame showed a Drone or a soldier (the sample was 20 stills over 16 minutes).
- A negative ("no vehicle AI") is stated as *not found in the controller table, its only writer, or any caller of the vehicle's input function*; a vehicle could in principle be driven by code that writes the input word directly, and none was found.

## Open work

Opened from this document (issue numbers in the issue tracker): the infantry (vertical slice), the turrets, the Drones, the `EnemyVehicle` decision, a joystick-style absolute-heading controller (the port's only input is the keyboard path), and one `needs-trace` list for what could not be read (turret initial facing, `DAT_0048c310`, the sprites of all three, the crewman's trigger, the grenade's damage, a footage check).

**Next:** [document 114, the gun turrets](114-worked-example-the-gun-turrets).
