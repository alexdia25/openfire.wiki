# 154. Computer players, part 12: why five-minute games end without a winner

**Question:** in most 20,000-tick (5.3-minute) computer-vs-computer games nobody wins. Why? Issues [#128](https://github.com/alexdia25/openfire/issues/128) and [#129](https://github.com/alexdia25/openfire/issues/129), follow-ups to [#77](https://github.com/alexdia25/openfire/issues/77).

| Document | Covers |
|---|---|
| [147](147-computer-players-5-the-objective) | The objective, and the three plans: attack, hunt, defend |
| [151](151-computer-players-9-the-heli-against-turrets) | The Heli against turrets (#129, first step) |
| [152](152-computer-players-10-the-jeep-as-the-gun) | The Jeep as the gun |
| [153](153-computer-players-11-the-handicap) | The handicap |
| **154 (this one)** | What turret losses come from; why maps end without a winner; hunting only a foe it can reach |

**A port feature.** The original has no computer player ([document 113](113-worked-example-the-originals-computer-opponents)). The numbers come from the match harness, `tools/tests/ai_match_harness.gd` (openfire).

## The answer, up front

1. **Duels with the other player's vehicle inside a turret's reach are not the problem.** They cost 2 of 101 vehicles. The rest of #129's "engage/turret" losses are duels with a turret that is shooting at the vehicle.
2. **For a Tank, the close duel with a turret is a good trade.** Standing off beyond the turret's reach lost more than it saved. Three versions were tried, and all were reverted (step 2).
3. **One real waste, now fixed:** two Tanks hunting each other across water neither can cross, for thousands of ticks. A hunt now only goes after a vehicle this one can get within a shot of (step 3).
4. **What remains is the maps, not a bug:**
   - maps where only the Heli can reach the targets (up to six lookalikes, most under turrets);
   - maps ringed by turrets;
   - maps too big to break a target and carry a flag home in 20,000 ticks (step 4).

## Step 1: what the turret losses are

The harness now names what a vehicle was fighting when it was lost in `engage` or `approach`, and its vehicle type:

```gdscript
# engage/approach losses name what it was fighting (engage:tile = a turret shooting at it), and per vehicle type (#129)
var kbr: AIBrain = (mc.slots[k].controls as AIControls).brain
var fought: String = (":" + String(AITarget.Kind.keys()[kbr.target.kind]).to_lower()) if kbr.mode in ["engage", "approach"] and kbr.target != null else ""
var why := "%s%s/%s" % [kbr.mode, fought, _shooter_kind(vk.last_shot_by)]
```

The sample: every 5th map, 20,000 ticks, normal against hard. The baseline was 5 wins, 17 targets broken, 386 turrets destroyed and 101 vehicles lost.

| Lost while | Killed by | Count |
|---|---|---|
| clear (shooting a turret down, the order) | a turret | 30 |
| engage:tile (a turret shooting at it) | a turret | 18: Tank 10, Heli 5, MSV 3 |
| engage:vehicle (fighting the other player) | a turret | 1 |
| approach:vehicle (closing on the other player) | a turret | 1 |

The rule #129 still listed, "fights with the other player's vehicle inside a turret's reach", would act on 2 losses of 101.

## Step 2: standing off from a turret (tried, reverted)

A Tank's shell reaches 216 px; a turret fires at 192. So a Tank could fight a turret from just outside its reach, where the turret can't fire back. Three versions:

| Version | Turrets down | Targets | Wins | Lost |
|---|---|---|---|---|
| Baseline | 386 | 17 | 5 | 101 |
| Tank stands off at 204 px in duels and when clearing; a Heli in a duel makes runs ([document 151](151-computer-players-9-the-heli-against-turrets)) | 244 | 9 | 3 | 101 |
| Tank stand-off only | 277 | 14 | 3 | 113 |
| Stand-off only when the order is clearing that turret | 384 | 17 | 4 | 105 |

- The Tank's duel losses halved (10 to 5), but the Heli's runs in duels sent its losses from 5 to 17.
- Backing out takes the Tank beyond the turret, which stops aiming at it. Then its order drives it back in, and it ends up shooting less. The close duel, which the Tank usually wins, was the better trade.
- Clearing with a stand-off changes nothing: as the Tank comes within reach, the turret wakes, fires, and the duel takes over.

No code from this step was kept.

## Step 3: hunting only what it can reach

On RFMAP141 the trace showed both Tanks on Hunt for about 7,000 ticks, with water between them. Each sat stuck at its shore with an empty path and a rising stuck count. The stall rule that gives up an unreachable goal covers attack, clear and fetch, not hunt. A Hunt also ends after `HUNT_MAX_TICKS`, but the next choice could pick Hunt again.

![A hunt order goes after the other vehicle only when this vehicle can get within a shot of it; otherwise the objective, else defend](images/154-hunt-gate.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  A["Hunt plan: the order"] --> B{"the other vehicle<br/>protected or down?"}
  B -- yes --> C["the objective if possible,<br/>else home (as before)"]
  B -- no --> D{"this vehicle can get within<br/>a shot of it? (can_reach, 200 px)"}
  D -- yes --> E["hunt: drive at it"]
  D -- no --> F{"the objective possible?"}
  F -- yes --> G["attack"]
  F -- no --> H["defend"]
```

</details>

`AIStrategy._hunt_order` (`game/ai/ai_strategy.gd`):

```gdscript
if not can_reach(mc, ps, ps.vehicle.vehicle_type, _tile(mc, foe.vehicle.position), GUN_REACH_PX):
	# no way to within a shot of it in this vehicle (a Tank, the other across water): a hunt would only wait at the shore (#128)
	if may_attack and _attack_possible(mc, ps):
		return _attack_order(mc, ps, ps.vehicle, their_flag(mc, ps), brain)
	return _defend_order(mc, ps, ps.vehicle, my_flag(mc, ps), brain)
var o := Order.new("hunt", Do.GO, foe.vehicle.position)
```

`can_reach` is the cached path search the objective already uses: from the base, on that vehicle type's grid, with walls it can shoot down counted as ways through. A flying vehicle always reaches.

| | Baseline | Hunt gate |
|---|---|---|
| Wins | 5 | 6 |
| Targets broken | 17 | 19 |
| Flags out | 12 | 13 |
| Vehicles lost | 101 | 114 |
| Ticks in hunt (all maps) | 139,686 | 84,515 |

More vehicles are lost because they now go for the objective instead of waiting at a shore. The matches are random, so a win or two either way is noise. The hunt time is the clear change.

## Step 4: what the maps say

From the per-map rows (hunt gate run):

| Maps | Outcome | Why |
|---|---|---|
| 101, 106, 111, 116, 121, 136 | won | — |
| 126, 131, 141, 146 | targets but no flag | Only the Heli and the Jeep get within a shot of the other side's targets: for both sides on 131, 141 and 146, for one side on 126 (checked with `can_reach` for every candidate). There are 4–6 lookalike candidates, most under turrets, and 3 Helis. A "target" in the tally can be a lookalike: on RFMAP146 the Heli broke one and the real target was elsewhere. |
| 156 | nothing broken | 22 turrets ring the target; only a Jeep reaches it ([document 152](152-computer-players-10-the-jeep-as-the-gun)) |
| 161 | flags out, no win | Distance: a Tank trip there and back is about 10,000 ticks, the Jeep's about 8,000. A single run of it won at tick 18,326. |
| 166–201 | nothing broken | Turret-dense: the Tanks run out, then the Helis die one by one (#128's first comment) |
| 151, 171 | target broken (171) or none | not traced |

## Step 5: the checks

`tests/ai_strategy_check.gd` (engine): with the other vehicle's tile marked out of reach, as if across water, a Hunt order goes for the objective, not after it.

The full engine suite passes (52), and so do `tools/tests/ai_jeep_gun_check.gd` and `tools/tests/ai_heli_run_check.gd` (openfire).

## Still open

- **The Heli against turrets** stays the biggest cost on the Heli-only maps. Runs ([document 151](151-computer-players-9-the-heli-against-turrets)) help against one turret. Choosing the safest line through overlapping ones didn't help (#129). Nothing tried in duels did either.
- **Long maps** need more than five minutes, whatever the computer does.
