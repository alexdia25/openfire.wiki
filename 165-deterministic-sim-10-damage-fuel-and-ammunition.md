# 165. Deterministic sim 10: damage, fuel and ammunition in 16.16 (stage S5.4)

> **Update ([document 174](174-deterministic-sim-19-explosion-damage-boxes)):** explosion boxes deal their damage in 16.16 through the same take-damage path, from the cell walk.

**Question:** how does the original count hit points, damage, fuel and ammunition, exactly, on its integers? And what changes when the port counts them the same way ([document 155](155-design-a-deterministic-fixed-point-simulation), issue [#133](https://github.com/alexdia25/openfire/issues/133))?

**The deterministic simulation series:** [document 155](155-design-a-deterministic-fixed-point-simulation) is the plan. Documents [156](156-deterministic-sim-1-the-harness) to [160](160-deterministic-sim-5-sim-state-out-of-the-scene-nodes) are stages S0 to S4. [Documents 161](161-deterministic-sim-6-vehicle-movement) and [162](162-deterministic-sim-7-heli-flight) are S5.1 (vehicle movement), [document 163](163-deterministic-sim-8-projectiles) is S5.2 (projectiles), [document 164](164-deterministic-sim-9-collision) is S5.3 (collision), and this document is S5.4.

These rules were first traced in [document 44](44-worked-example-traced-world-scale) (a tile's hit points), [document 47](47-worked-example-vehicle-damage) (a vehicle's), [document 55](55-worked-example-fuel-and-service-zones) (fuel and the zones) and [document 72](72-worked-example-ammunition-and-panel-bars) (ammunition). This document re-reads each function for its exact integer form. It found three things the port did differently, all about sound timing; documents 55 and 72 are updated.

## Glossary

| Term | Meaning |
|---|---|
| **16.16**, **raw** | As in [document 161](161-deterministic-sim-6-vehicle-movement): 0x10000 is one unit. A **raw unit** is 1/65536. |
| **state** | A vehicle's per-player block (`obj+0x60`). Its numbers start as a copy of the type's record from `+8`, so record `+0x24` is state `+0x1c`. |
| **now** | The game clock in ticks (`DAT_00480d38`; `Vehicle.game_tick` in the port). |
| **dt** | Whole ticks since the last frame (`DAT_00480d2c`): always 1 in the port's fixed tick. |
| **zone** | A shape a vehicle may stand in to be served: kind 1 refuel, kind 2 rearm ([document 55](55-worked-example-fuel-and-service-zones)). |
| **view** | A float property that reads and writes an integer one (`hp` of `hp_fx`), kept for the views, the computer players and the tests. |

## The answer, up front

1. **Hit points, armour, damage and fuel are integers now:** `hp_fx`, `armor_fx`, `fuel_fx` on the vehicle, `damage_fx` on the shot, the explosion box's `damage_fx`. `hp`, `armor`, `fuel` and `damage` are views. Ammunition was already whole rounds.
2. **No pack-format change.** The pack keeps the record's numbers divided by 65536, which are exact, so `Pack.fx` gives the integers back. All twelve shot types' damages and the four vehicles' hit points and armour are whole numbers of raw units.
3. **The fuel burn drops its fraction:** `|speed| x dt >> 5`. Driving at the Tank's top speed (0x10ccc) burns 0x866 a tick, not 0x866.6. After 600 ticks the tank holds at most 326 raw units (0.005 fuel) more than before. A vehicle creeping under 32 raw units a tick burns nothing.
4. **The low-fuel warning repeats every 121 ticks, not 120.** The timer becomes `now + 120` and the test is `timer < now`. It is compared after the drive's fuel burn. During the Heli's rotor start-up it is not compared at all.
5. **Refuelling dings.** The zone sound (`0x44b670`, Ding) plays every 40 ticks while the tank is still filling. The port had left it out.
6. **Rearming dings only while filling.** The sound plays only while a slot is still below its cap, at once on arrival and then every 40 ticks; a full vehicle is silent. The port had played it every 40 ticks for as long as the vehicle stood there, starting 40 ticks in. Refuel and rearm share one timer.
7. **An explosion box's damage has two forms.** A negative byte is a rate, `-(damage x dt)`; a positive one is dealt as it is. The only box in the game, the mine's, is −1: one unit a tick, as before.
8. **Nothing else moved.** In the golden check every hit, kill, wreck and random draw is the same tick for tick.

![One vehicle tick in FUN_0040b980: the state handler may return early (the Heli's start-up); the drive runs; a nonzero speed burns |speed| x dt, shifted right by 5, of fuel, and below 1 raw the vehicle becomes a wreck; then the move; the low-fuel warning; then the zone: kind 1 adds 0x8000 and dings while filling, kind 2 adds a round per slot and dings while a slot is below its cap, both on the shared 40-tick timer. A hit (FUN_0040c460) subtracts damage minus armour when that is at least 1 raw, and at 0 or below makes a wreck](images/165-vehicle-tick.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  T["vehicle tick FUN_0040b980"] --> SH{"state handler<br/>(Heli start-up)<br/>returned nonzero?"}
  SH -- yes --> END["tick ends:<br/>no burn, no warning, no zone"]
  SH -- no --> DR["drive FUN_0040c190 / FUN_0040e0e0"]
  DR --> B{"drive returned<br/>a nonzero speed?"}
  B -- yes --> BURN["fuel -= |speed| x dt, shifted right 5<br/>(nothing when that is 0)"]
  BURN --> EMPTY{"fuel below 1 raw?"}
  EMPTY -- yes --> W["fuel = 0, wreck<br/>(flag 0x1000000: out of fuel)"]
  EMPTY -- no --> MV["move FUN_0042c830"]
  B -- no --> MV
  W --> MV
  MV --> FW{"fuel below 1/8 tank<br/>and timer before now?"}
  FW -- yes --> FWS["FuelWarn, timer = now + 120"]
  FW -- no --> Z
  FWS --> Z{"standing still<br/>in a zone?"}
  Z -- "kind 1" --> RF["fuel += 0x8000 x dt<br/>full: cut back<br/>else Ding (shared timer)"]
  Z -- "kind 2" --> RA["each slot += max(1, dt/2)<br/>still below its cap: Ding (shared timer), stop<br/>reached it: set to cap, next slot"]
  H["hit FUN_0040c460 (damage)"] --> A{"damage beats armour<br/>by 1 raw or more?"}
  A -- no --> NO["nothing"]
  A -- yes --> HP["flash 10 ticks<br/>hp -= damage - armour"]
  HP --> D{"hp at or below 0?"}
  D -- yes --> WR["wreck"]
  D -- no --> CB["record +0x238 callback<br/>(Heli FUN_0040e830, returns 0)"]
```

</details>

## Step 1: a hit, `FUN_0040c460`

The hit callback of every vehicle. `param_3` is the damage in 16.16; state `+0x1c` is the armour and `+0x20` the hit points.

```c
int FUN_0040c460(obj, hitter, damage) {
    st = obj->state;  rec = st[0];
    if (damage - st[7] < 1) return 0;               /* not above the armour: nothing */
    st[0x13] = now + 10;                             /* the hit flash */
    hp = st[8] - (damage - st[7]);  st[8] = hp;
    if (0 < hp) {
        if (rec->on_hit == 0) return 0;              /* record +0x238 */
        if (rec->on_hit(obj, rec, st, hitter) == 0) return 0;
    }
    if (rec->dying_state == 0) {                     /* record +0x234 */
        wreck = spawn(0x4453e8, ...);  remove(obj);  /* the wreck object */
    } else { st[3] = rec->dying_state;  st[8] = 0; }
    if (wreck && st[8] < -0x280000) wreck->flags |= 0x2000000;   /* overkill: below -40 */
    return 2;
}
```

*Translation:* a hit counts only when it beats the armour by at least one raw unit. It starts the hit flash, takes `damage - armour`, and at zero or below the vehicle becomes a wreck. Above zero the type's callback runs. Only the Heli has one (`FUN_0040e830`, the push of [document 118](118-worked-example-the-wreck-the-fall-and-the-hit-reaction)), and it always returns 0, so it never destroys. The dying state `+0x234` is 0 in all four records (dumped from `0x4456b8`), so every vehicle becomes a wreck at once.

The four records, as dumped:

| Type | Hit points (`+0x28`) | Armour (`+0x24`) | Fuel (`+0x210`) |
|---|---|---|---|
| Tank | `0x160000` (22) | `0x4ccc` (0.29999) | 400 |
| Jeep | `0x10000` (1) | 0 | 500 |
| MSV | `0x1a0000` (26) | `0x8000` (0.5) | 320 |
| Heli | `0xf0000` (15) | `0x3333` (0.2) | 400 |

*In the port*:

```gdscript
# game/vehicle.gd
func take_damage_fx(damage_fx: int, hit_heading_deg := NAN) -> bool:
	if not alive or damage_fx - armor_fx < 1:
		return false
	hp_fx -= damage_fx - armor_fx
	hit_flash_ticks = HIT_FLASH_TICKS
	if hp_fx <= 0:
		_die()
	elif drive != null and drive.has_method("on_hit"):
		drive.on_hit(self, hit_heading_deg)   # the record's +0x238 callback, only when the hit did not destroy
	return true
```

`take_damage(damage: float)` stays as a wrapper for tests and tools; the sim calls `take_damage_fx`. The overkill flag is the wreck's (`Wreck.landed_flag`, [document 87](87-worked-example-the-vehicle-dying-wreck-sequence)), from the hit points the wreck is given.

## Step 2: where the damage comes from

**A shot** passes its type's damage (`+0x24`) to the callback it hits (`FUN_00414e60`: `obj->hit(obj, shot, type->damage)`). The pack keeps it as units; `Projectile.damage_fx = Pack.fx(t["damage"])`. The lob's is `0x18000` (`LOB_DAMAGE_FX`).

**An explosion box** keeps the op's signed byte shifted into 16.16 (`FUN_0042d640`: `box[0x1a] = (int)op[5] << 16`). Its hit and tile callbacks read it so:

```c
/* FUN_0042dd20 (objects) and FUN_0042dcd0 (tiles) */
d = box->damage;                       /* +0x68 */
if (d < 0) d = -(d * dt);              /* a rate */
obj->hit(obj, explosion, d);           /* or FUN_0042e8c0(d, ...) for a tile */
```

*In the port*:

```gdscript
# game/explosion_box.gd
func damage_for(n: int) -> int:
	return -(damage_fx * n) if damage_fx < 0 else damage_fx
```

*Translation:* a negative byte is a rate per tick, a positive one a fixed amount per call. The mine's box (record `0x445058`) is −1, so it deals `0x10000` a tick. From a Tank that is `0x10000 - 0x4ccc`, as before.

**A tile** (`FUN_0042e8c0`, [document 44](44-worked-example-traced-world-scale)) subtracts its coastal entry's armour (`+0x20`), multiplies by `+0x24` when that is nonzero, or hands the amount to a callback at `+0x18`. Dumping the table at `0x447030` (0x38 bytes an entry) shows all three are 0 for every coastal id. So the rule is: a damage of at least one raw unit removes `max(1, damage >> 16)` hit points, and a damage of 0 does nothing.

```gdscript
# game/match_controller.gd
func _damage_tile_fx(t: Vector2i, id: int, damage_fx: int) -> bool:
	var hp: int = _tile_hp.get(t, _initial_tile_hp(t))
	if hp <= 0 or damage_fx < 1:
		return false
	var dmg := maxi(damage_fx >> 16, 1)
	...
```

**A Drone** compares the damage with its minimum, now `Pack.fx(min_damage)` (`0x10000`), so the 0.95 shot (`62259` raw) still does nothing.

## Step 3: the fuel burn, `FUN_0040b980`

The vehicle tick runs the drive, then burns fuel if the drive moved the vehicle (returned nonzero; the ground drive returns its new speed), before the move:

```c
local_10 = st->drive(&step, obj, rec, st);                      /* FUN_0040c190 or FUN_0040e0e0 */
if (local_10 != 0) {
    burn = (abs(obj->speed) * dt) >> 5;
    if (burn != 0) {
        st->fuel -= burn;                                       /* state +0x14, 16.16 */
        if (st->fuel < 1) {
            st->fuel = 0;
            if (rec->dying_state == 0) { spawn(0x4453e8, ...); remove(obj); }
            else { ... }
        }
    }
    ... FUN_0042c830(obj, &step) ...                             /* the move */
}
```

*In the port* both drives call:

```gdscript
# game/vehicle.gd
func burn_fuel(spd: int) -> bool:
	var burn := absi(spd) >> 5
	if burn == 0:
		return false
	fuel_fx -= burn
	if fuel_fx >= 1:
		return false
	fuel_fx = 0
	if alive:
		_die()
	return true
```

*Translation:* one unit of fuel per 32 units driven, as [document 55](55-worked-example-fuel-and-service-zones) found, but on raw units: the bits shifted out are lost every tick. The tank is empty below one raw unit. The wreck it leaves is marked as out of fuel (`FUN_0040c7e0`: flag `0x1000000` when the fuel is below 1), and the player's death goes the quiet way (`PlayerSlot.drowned`, now `fuel_fx < 1`; the port had compared the float with 1.0, a whole unit).

## Step 4: the low-fuel warning

After the move and before the zone, the same function compares the fuel with an eighth of a full tank:

```c
if (st->fuel < rec->fuel_max * 0x2000 && st->warn_timer < now) {   /* state +0x78 */
    st->warn_timer = now + 120;
    play(0x44b688, obj);                                         /* FuelWarn */
}
```

*In the port*:

```gdscript
func _process_fuel_warn() -> void:
	if fuel_fx < fuel_max << 13 and _fuel_warn_at < game_tick:
		_fuel_warn_at = game_tick + 120
		sound_cue.emit("FuelWarn")
```

*Translation:* the warning repeats every 121 ticks (it plays again only when `now` is past `now + 120`). The port's countdown had repeated it every 120. The comparison now comes after the drive's burn, as in the original. When the state handler (`st[3]`, the Heli's rotor start-up of [document 79](79-worked-example-the-helis-startup-sequence)) returns nonzero, `FUN_0040b980` returns before the drive, so no warning is compared then; the port compared it first. The timer starts at 0 (the record's `+0x80`), so the first warning plays at once.

## Step 5: refuel and rearm, `FUN_0040c540`

Called at the end of the vehicle tick while it stands in a zone (`st[0x1a]`, the zone, is set) and has not moved:

```c
if (kind == 1) {                                                 /* refuel */
    st->fuel += dt * 0x8000;
    if (rec->fuel_max * 0x10000 < st->fuel) st->fuel = rec->fuel_max * 0x10000;
    else if (st->zone_timer <= now) { st->zone_timer = now + 40; play(0x44b670, obj); }   /* Ding */
    st->fuel -= (abs(obj->speed) * dt) >> 5;   ...               /* 0 for a vehicle standing still */
} else {                                                         /* rearm */
    for (i = 0; i < slots[type]; i++) {
        gain = max(1, (dt << 15) >> 16);
        st->slot[i].ammo += gain;
        if (st->slot[i].ammo < rec->slot[i].cap) {
            if (st->zone_timer <= now) { st->zone_timer = now + 40; play(0x44b670, obj); }
            return;
        }
        st->slot[i].ammo = rec->slot[i].cap;
    }
}
```

*In the port*:

```gdscript
# game/vehicle.gd
func refuel() -> void:
	fuel_fx += REFUEL_FX
	if fuel_fx > fuel_max << 16:
		fuel_fx = fuel_max << 16
	else:
		_zone_sound()


func rearm() -> void:
	for i in 2:
		if ammo_max[i] <= 0:
			return
		ammo[i] += 1
		if ammo[i] < ammo_max[i]:
			_zone_sound()
			return
		ammo[i] = ammo_max[i]


func _zone_sound() -> void:
	if _zone_sound_at <= game_tick:
		_zone_sound_at = game_tick + 40
		sound_cue.emit("Ding")
```

*Translation:* refuel adds half a unit a tick and dings every 40 ticks while the tank fills. Rearm adds a round a tick to the first slot below its cap and dings every 40 ticks while it fills. One timer (state `+0x74`) serves both. A vehicle already full gets no sound. The amounts were already right in the port; only the sounds change.

## What changed in behaviour

The golden check ran the same scripts on the old engine and the new one, with a fixed match seed and the same pack:
- a table of hits: each vehicle type taking damages from 0.25 to 400 until destroyed;
- the mine's damage box on each type;
- each type driving with 1.37 fuel until it runs dry;
- each type standing on a pump and on a rearm pad (RFMAP002) with 30 fuel and 3 rounds;
- each type firing at each type from 70 units, up to 900 ticks;
- the 600-tick scripted drive of [document 164](164-deterministic-sim-9-collision), with a parked enemy.

Every difference was traced to one of the rules above:

- **Hits, kills and wrecks:** identical, tick for tick, in every part. The only difference in the table is a made-up damage of 0.3, which is not a whole number of raw units (it rounds to `0x4ccd`, one raw unit above the Tank's armour).
- **Fuel:** a few raw units more each tick (the burn's dropped fraction). The largest gap is 326 raw units after 600 ticks. Each vehicle runs dry on the same tick as before.
- **Sounds:** refuelling now dings (10 times while a tank fills from 30); rearming dings 4 times for the Tank's 147 rounds instead of 9 (once on arrival, then while filling); the low-fuel warning comes every 121 ticks, and the Heli's first one waits for its rotor start-up.
- **Random draws:** identical. The match's generator is in the same state on every tick of every drive.

## Tests

- New `damage_fx_check.gd` (engine):
  - the armour rule (equal does nothing, one raw unit more counts) and a kill at exactly 0;
  - the burn's fraction, reversing, and running dry at 0;
  - the warning's threshold and its 121-tick period;
  - refuel's cap and its Ding cadence; rearm's slot order and its Ding only while filling;
  - the explosion box's two forms.
- `drone_check.gd`, `soldier_check.gd`, `turret_check.gd` and the openfire pack checks pass integer damages (`_damage_tile_fx`, `Drone.hit`).
- openfire's `vehicle_behaviour_trace_check.gd` was re-recorded. Its four 600-tick traces (one per type) were dumped on the old engine and on the new one. Only the fuel column differs, by at most 0.005, which is the burn's dropped fraction. Positions, headings, speeds, ammunition and every shot and mine are the same.
- The engine and openfire checks pass. The float lint's baseline is lowered (2066 to 2034 uses).

## Known differences from the original, kept

- **The zone's own burn** (`FUN_0040c540` kind 1 burns `|speed| x dt >> 5` again) is not ported: the zone is served only while the vehicle stands still, where it is 0.
- **The HUD gauges** read the views. The original redraws a gauge when the whole units change (`fuel >> 16`); that is drawing, not sim state.
- **The computer players** read the float views (stage S5 leaves them alone: one peer runs them and sends input words).

## Where the code is

- Engine `game/vehicle.gd`: `hp_fx`, `max_hp_fx`, `armor_fx`, `fuel_fx`, `fuel_max` and their views; `take_damage_fx`, `burn_fuel`, `refuel`, `rearm`, `_zone_sound`, `_process_fuel_warn`.
- Engine `game/vehicle_modules/ground_drive.gd` and `rotor_drive.gd`: `burn_fuel` after the drive.
- Engine `game/projectile.gd`: `damage_fx`, `LOB_DAMAGE_FX`. `game/explosion_box.gd`: `damage_fx`, `damage_for`. `game/drone.gd`: `hit(damage_fx)`.
- Engine `game/match_controller.gd`: `_damage_tile_fx`, `_update_boxes`, `_update_zone`, `_apply_shell_hits`, `shell_drone_hit`.
- Engine `game/sim/sim_hash.gd`: the new views are skipped.

Commits: engine `f34051d`, openfire `26a404f`.

**Next: [document 166](166-deterministic-sim-11-mines-gates-flags-and-the-edge-guard), S5.5a: mines, gates, the flag and the edge guard.**
