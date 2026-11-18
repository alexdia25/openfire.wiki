# 158. Deterministic sim 3: the sim's own random numbers (stage S2)

**Question:** how do two machines roll the same dice for the same things, when each also rolls dice of its own for effects, and only one of them runs the computer players ([document 155](155-design-a-deterministic-fixed-point-simulation), issue [#133](https://github.com/alexdia25/openfire/issues/133))?

**The deterministic simulation series:** [document 155](155-design-a-deterministic-fixed-point-simulation) is the plan; [document 156](156-deterministic-sim-1-the-harness) is stage S0, the harness; [document 157](157-deterministic-sim-2-one-fixed-tick) is stage S1, one fixed tick; this document is stage S2.

**A port change, checked against the original's generator.** The rolls now go through the original's own formula, `FUN_0041d3d0` (`below(n)` = `((rand() & 0x7fff) * 2 * n) >> 16`, on the C runtime's `rand`), which the port already had as `CrtRand` for the level backdrops. The original's stream is *not* seeded per level ([document 75](75-worked-example-scattered-mines-and-the-mine-layer), addendum), so there is no original sequence of rolls to match. What is the port's own is the seed: one per match, chosen at the start, and the same on both machines.

## Glossary

| Term | Meaning |
|---|---|
| **roll** | One random number the game draws: which way a soldier faces, how long it waits, where a Drone comes in. |
| **the sim's stream** (`mc.rng`) | One `CrtRand` owned by the match. Every roll that changes the game comes from it, in the fixed order of S1's tick. |
| **match seed** (`mc.match_seed`) | The number the sim's stream starts from. The same seed and the same input words give the same match. |
| **the effects stream** (`FxRand`) | Godot's global generator, for rolls that only change what is seen or heard. The sim never reads it. |
| **`below(n)`** | A roll from 0 to n - 1, the original's `FUN_0041d3d0`. |

## The answer, up front

1. **The match owns one `CrtRand`,** seeded from `match_seed` at `setup`. Soldiers, turrets, Drone lanes, debris, the start mines, the Heli's knock and drift, the jeep's random aim and the target pools all roll on it. They roll in S1's fixed order, so two machines roll the same numbers for the same things.
2. **The seed travels with the input words.** A recorded `InputLog` notes `match_seed` in its setup; a replay (and later a netplay peer, in the handshake) sets up its match with it.
3. **Effects use `FxRand`:** which throw or launch sound plays, where a missile's smoke puff drifts. Godot's global generator, which the sim never reads. A machine that draws more or fewer effects plays the same match.
4. **The computer players stay on Godot's global generator.** In netplay one peer runs them and sends their input words (document 155), so their dice are never shared; `SimHash` already skips them.
5. **No global randomness is left in any sim file** (the float lint's `random` count went from 45 to 0, and the ratchet keeps it there).
6. **The test fight now rolls dice:** six soldiers join it. Before the change, the recorded match and its replay differed from the first tick; after it, all three comparisons agree for all 1,500 ticks, including a replay that draws extra numbers from the global generator every tick.

![The sim's stream, seeded from the match seed, feeds every roll that changes the game in the tick's fixed order; Godot's global generator feeds the effects and the computer players, and the sim never reads it](images/158-two-streams.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart LR
  subgraph SIM["the sim: hashed, the same on every machine"]
    SEED["match_seed<br/>setup, the log,<br/>later the handshake"] --> RNG["mc.rng: CrtRand<br/>below(n) = FUN_0041d3d0"] --> R1["soldiers, turrets, Drones, debris,<br/>start mines, building soldiers, corpses,<br/>Heli knock and drift, jeep aim, target pools"]
  end
  subgraph LOCAL["not the sim: each machine its own"]
    G["Godot's global<br/>generator"] --> F["FxRand: sounds, smoke puffs"]
    G --> V["views: tiles, explosions, music"]
    G --> AI["computer players"]
  end
```

</details>

## Step 1: a test fight that rolls dice

S1's fight was two armed vehicles on the synthetic fixture, and none of its code rolled a die: adding an extra `randi()` every tick changed nothing. So it could not tell whether the dice were shared. S2 first adds a squad of soldiers between the vehicles, three of each side, each nearer the other side's vehicle so they walk and throw:

```gdscript
	_pack.infantry = _soldier_table()   # soldiers roll dice (headings, grenades, decision timers): randomness the fight must reproduce
	...
	for k in SOLDIERS:   # a squad of each side's soldiers between the two vehicles, each nearer the other side's
		mc._new_soldier((Vector2(8 - k % 2, 6 + k) + Vector2(0.5, 0.5)) * tsz, k % 2)
```

and checks that they did (`soldiers_moved`, `grenades_thrown`). One of the two replays also draws a few extra numbers from the global generator before each tick, as a machine drawing more effects would:

```gdscript
	for i in _ticks:
		if noise:
			for k in (i * 7 + 3) % 5:
				randi()
		_tick(mc)
```

**Before the change, the widened check fails at tick 0** in the lockstep comparison (the recorded match against its replay). In the recording, the computer players draw from the same global generator as the soldiers; in the replay they don't run. So the soldiers' rolls come out different:

```
FAIL  deterministic: the recorded match and its replay (the lockstep case: only the words are shared); first difference at tick 0: part 'soldiers'
        soldiers[0].heading = 9  vs  8
        soldiers[0]._timer = 37.0  vs  103.0
```

That is exactly the netplay failure: one peer runs the computer players and the other doesn't.

## Step 2: the match's stream and its seed

```gdscript
var match_seed := -1
var rng := CrtRand.new()

func setup(shared_pack: Pack, shared_level: LevelData, shared_pack_path: String, world_root: Node) -> void:
	...
	if match_seed < 0:
		match_seed = FxRand.new_seed()
	rng.seed_with(match_seed)
```

*Translation:* a local game that was given no seed picks one. A replay, or a netplay peer, sets `match_seed` before `setup`. The stream is seeded before anything in `setup` rolls (the start mines, the target pools).

`CrtRand` is the C runtime's `rand` and the original's `FUN_0041d3d0` on top of it:

```gdscript
func next() -> int:
	_state = (_state * 214013 + 2531011) & 0xFFFFFFFF
	return (_state >> 16) & 0x7FFF

func below(n: int) -> int:
	return ((next() & 0x7FFF) * 2 * n) >> 16
```

Its one variable, `_state`, is an integer, so `SimHash` hashes it as part `rng`: a roll that one machine makes and the other doesn't shows up at that tick, in that part.

**Who gets the stream.** The objects that roll take it from the match:
- `Soldier.new(pack.infantry, at, side, rng)`, `Turret.new(..., viewer, rng)`, `DebrisPiece.new(record, surface, rng)`, `TargetPool.new(positions, rng)`;
- a vehicle gets it when the match adopts it (`_adopt`, the same place S1 marks it `sim_driven`).

One made outside a match (a check, the mod tool's preview) gets its own `CrtRand`, which starts at the same state every time; a check that needs each object to roll differently shares one between them.

The log carries the seed:

```gdscript
static func attach(mc: MatchController, replay: InputLog = null) -> InputLog:
	var out := replay if replay != null else InputLog.new(mc.slots.size())
	if replay == null:
		out.setup["match_seed"] = mc.match_seed
```

## Step 3: every roll, sorted

| Where | What it decides | Stream |
|---|---|---|
| `Soldier._init` | grenades (the table), facing | sim |
| `Soldier._acquire`, `_walk`, `_throw` | decide timer, steering jitter, the 1-in-3 throw, pause timer, aim scatter | sim |
| `Turret._init` | wake delay, `(below(300) & 0xff)` | sim |
| `MatchController._spawn_drone` | lane and point on it | sim |
| `MatchController._release_soldiers` | how many, and where | sim |
| `MatchController` corpse mark | which of three bodies | sim |
| `MatchController._place_start_mines` | which tile, where in it | sim |
| `DebrisPiece` | speed target, spin target and its sign | sim |
| `RotorDrive.on_hit`, `_hover_wobble` | the Heli's knock and hover drift | sim |
| `Vehicle.random_aim_point` | the jeep missile's aim with no target | sim |
| `TargetPool` | which candidate is live | sim |
| launch and throw sounds (`MatchController`) | which of the sounds plays | effects (`FxRand`) |
| `Projectile` smoke puffs | when a puff appears, and where | effects (`FxRand`) |
| `TerrainView3D`, `ExplosionEffect3D`, `MusicManager` | tile variation, explosion parts, music line | Godot's global (views) |
| `AIStrategy`, `AIGunner` | plans, leans, aim drift | Godot's global (computer players) |

Rolls written `randi() % n` became `rng.below(n)`. The two pick from the same range with the same odds; the numbers themselves differ, and since the original's stream isn't seeded per level, there was no sequence to keep.

## Step 4: one door for effects

```gdscript
class_name FxRand

static func below(n: int) -> int:
	return randi() % n if n > 0 else 0

static func new_seed() -> int:
	return randi() & 0x7FFFFFFF
```

*Translation:* sim files call `FxRand` for their few cosmetic rolls instead of `randi()` directly. `fx_rand.gd` is deliberately not on the float lint's list of simulation files, so every sim file now counts zero global randomness, and the lint's ratchet fails any check that adds one back.

## The computer players

The computer players' brains still roll on Godot's global generator. They are not the sim: `SimHash` skips them, and in netplay only one peer runs them and sends their input words. Their dice only have to be repeatable in a check, so `ai_strategy_check` now seeds the global generator. Its "every plan comes up, the likeliest most" count also draws 3,000 plans instead of 300, because with 300 attack and hunt came out within one of each other (125 to 126) on an unlucky seed; that was the check that failed now and then.

## Tests

- `determinism_check`: the soldiers above; the log keeps `match_seed`; the replay with extra global draws; new harness checks that the stream is a hashed part (`rng`), that one roll changes the hash there, and that the same seed rolls the same numbers and another seed others. All three comparisons agree for all 1,500 ticks.
- `float_lint_check`: baseline **2,226** (float 1,655, vector 354, math 211, random **0**, clock 0, delta 6), down from 2,271.
- `soldier_check`: its soldiers share one stream, so its forty attempts to see a throw each roll different dice.
- `ai_strategy_check`: seeded, and 3,000 draws.
- openfire's `vehicle_behaviour_trace_check`: the Heli's hover drift is a random walk, and its trace now seeds the vehicle's own stream (`v.rng.seed_with(1996)`) instead of the global generator. Its golden hash was re-recorded for the Heli only; the other three vehicles' traces are unchanged.
- All 54 engine checks and all 73 openfire checks pass.

## Where the code is

In the engine (`alexdia25/openfire-engine`):
- `game/match_controller.gd`: `match_seed`, `rng`, `setup`, `_adopt`, and the rolls in the table above
- `game/crt_rand.gd`: `CrtRand` (unchanged)
- `game/fx_rand.gd`: `FxRand`
- `game/soldier.gd`, `game/turret.gd`, `game/debris_piece.gd`, `game/target_pool.gd`, `game/vehicle.gd`, `game/vehicle_modules/rotor_drive.gd`: rolls on the match's stream
- `game/sim/input_log.gd`: the log's `match_seed`

**Next: S3, the fixed-point toolkit ([document 159](159-deterministic-sim-4-the-fixed-point-toolkit)).** That is `Fx`: Q16.16 arithmetic with the original's rounding, and the trig traced from `FUN_00410be0`, `FUN_00410dc0`, `FUN_00410b80` and `FUN_00410df0` (the original has no tables: it uses the FPU).
