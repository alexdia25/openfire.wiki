# 153. Computer players, part 11: the handicap

> **Update ([document 177](177-deterministic-sim-22-view-code-fenced-off)):** the ammunition share reaches the vehicle as a whole percent (`AIHandicap.ammo_share_pct`), and `ammo_max = (ammo * pct + 99) / 100`: the old `ceil(ammo * share)` on integers.

**Question:** how does a player even out a match against the computer, in either direction, without a skill level that cheats? Issue [#131](https://github.com/alexdia25/openfire/issues/131), a follow-up to [#77](https://github.com/alexdia25/openfire/issues/77).

| Document | Covers |
|---|---|
| [142](142-design-a-computer-opponent-for-vs-ai) | The design: "a handicap is a separate, explicit knob, never hidden inside a skill level" |
| [149](149-computer-players-7-skill-levels-and-the-computers-half) | Skill levels (none cheats) and the Opponent group's rows |
| [152](152-computer-players-10-the-jeep-as-the-gun) | The previous follow-up: the Jeep as the gun |
| **153 (this one)** | The handicap: the table, who gets what, the Handicap row |

**A port feature.** The original has no computer player ([document 113](113-worked-example-the-originals-computer-opponents)), so there is nothing to trace. The stock it changes is the level's T, J, A, H counts; the ammunition is each vehicle definition's `ammo`.

## The answer, up front

1. **A handicap is its own row, under Skill.** It offers None, For you and For the computer. Skill decides how well the computer plays; the handicap decides what each side has to play with. The two don't mix ([document 149](149-computer-players-7-skill-levels-and-the-computers-half): no level cheats).
2. **Built in, a handicap gives one side one more of each vehicle the level stocks, and half again the ammunition.** A type the level gives none of stays at none, and an unlimited stock (255) stays unlimited.
3. **It's pack data.** A pack's `ai/handicaps.json` overlays the built-in rows knob by knob, adds its own, removes one with null, and sets the order and the default, as `ai/profiles.json` does for skill levels.
4. **vs AI only.** The row greys out with vs Human, as Skill and Screen do, and the game passes no handicap to a vs Human match.

![The Level Selector's Opponent group: vs AI, Skill, Handicap (None, For you, For the computer), Screen](images/153-handicap-row.png)

## Step 1: the table

`AIHandicap` (`game/ai/ai_handicap.gd`) mirrors `AIProfile`:

```gdscript
const BUILT_IN := {
	"none": {"name": "None", "side": "people", "stock_add": 0, "ammo_share": 1.0},
	"people": {"name": "For you", "side": "people", "stock_add": 1, "ammo_share": 1.5},
	"computer": {"name": "For the computer", "side": "computer", "stock_add": 1, "ammo_share": 1.5},
}
const BUILT_IN_ORDER := ["none", "people", "computer"]
const DEFAULT_ID := "none"
```

A row's knobs:

| Knob | Meaning |
|---|---|
| `name` | the front end's label |
| `side` | who gets it: `"people"` (the person playing) or `"computer"` (the computer player) |
| `stock_add` | added to the start stock of every vehicle type the level stocks |
| `stock_add_by_id` | `{vehicle id: n}`, added to that type's start stock, even one the level gives none of |
| `ammo_share` | its vehicles carry this share of their ammunition, rounded up |

`Pack` loads `ai/handicaps.json` and `ai/profiles.json` through one routine, `_layer_table`, so the two tables layer the same way across packs. For example, a pack that wants a stronger handicap for the computer, and only that one, can ship:

```json
{"default": "big", "order": ["big", "none"], "handicaps": {
  "big": {"name": "Big", "side": "computer", "stock_add": 0, "stock_add_by_id": {"rf.tank": 5}, "ammo_share": 2.0},
  "people": null}}
```

## Step 2: who gets what

![The chosen handicap goes from the settings through GameFlow (vs AI only) to the match; each slot it applies to gets more stock and a larger ammo_max](images/153-handicap.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  A["Handicap row<br/>(GameSettings.ai_handicap,<br/>settings.cfg / RF_AI_HANDICAP)"] --> B{"Multiplayer,<br/>vs AI?"}
  B -- no --> C["no handicap"]
  B -- yes --> D["MatchController.ai_handicap"]
  D --> E["each player's slot:<br/>applies_to(the slot is the computer's?)"]
  E -- no --> F["as the level says"]
  E -- yes --> G["start stock: + stock_add to each type<br/>the level stocks, + stock_add_by_id"]
  E -- yes --> H["its vehicles: ammo_share<br/>(ammo_max scaled, rounded up)"]
  H --> I["a rearm, respawn or new vehicle<br/>fills to that ammo_max"]
```

</details>

The match applies it as it sets up each slot (`MatchController._spawn_player_vehicle`):

```gdscript
var handicap := AIHandicap.named(pack, ai_handicap)
if handicap.applies_to(ps.ai):
	v.ammo_share = handicap.ammo_share
...
if handicap.applies_to(ps.ai):
	handicap.add_stock(pack, pack.roster_for(level), ps.stock)
ps.start_stock = ps.stock.duplicate()
```

The ammunition share lives on the vehicle, and its type's numbers are applied with it (`Vehicle._apply_type`):

```gdscript
for i in 2:
	ammo_max[i] = int(ceilf(float(am[i]) * ammo_share))
	ammo[i] = ammo_max[i]
```

So everything that fills a vehicle to its `ammo_max` gives the handicapped amount: a fresh vehicle from the hangar, a respawn, a rearm zone. The HUD reads `ammo` and `ammo_max` as before.

The stock goes in before `start_stock` is copied, so the hangar's counts include it. `add_stock` leaves types the level gives none of, and unlimited ones, alone:

```gdscript
func add_stock(pack: Pack, roster: Array, stock: Array) -> void:
	for entry in roster:
		var vid := String(entry.get("id", ""))
		var t := pack.vehicle_index(vid)
		if t < 0 or t >= stock.size() or int(stock[t]) == UNLIMITED:
			continue
		var more := int(stock_add_by_id.get(vid, 0))
		if int(stock[t]) > 0:
			more += stock_add
		stock[t] = clampi(int(stock[t]) + more, 0, UNLIMITED - 1)
```

## Step 3: the row

The Level Selector's Opponent group (`LevelSelectScreen`) gets a Handicap row under Skill, built from `AIHandicap.ids(pack)` in the same way as the Skill row. Picking one saves `[players] ai_handicap`. With vs Human, all three rows are greyed:

```gdscript
for b in skill_buttons + handicap_buttons + view_buttons:
	b.disabled = GameSettings.versus_human
```

`GameFlow` passes the handicap to the match only in Multiplayer vs AI:

```gdscript
view.ai_handicap = GameSettings.ai_handicap if _mode == 2 and not GameSettings.versus_human else ""   # vs AI's handicap (#131)
```

`RF_AI_HANDICAP=<id>` sets it for one run, as `RF_AI_SKILL` does for the skill level.

## Step 4: the checks

`tests/ai_handicap_check.gd` (engine, synthetic fixture):
- with no table: the built-in three, None by default; an unknown id gives the default;
- None gives nobody anything; For you gives only the person's slot; For the computer only the computer's;
- no handicap: both sides the same;
- For you: one more of each type the level stocks (`[2, 3, 3]` → `[3, 4, 4]` after the first vehicle), the start stock too, and 150 → 225 rounds, full;
- For the computer: its vehicles, not the person's; a respawn refills to 225;
- a pack's `ai/handicaps.json` from disk: its order and default, a null row removed, +5 of a type by id, twice the ammunition.

`tests/front_end_players_check.gd` (engine): the row lists None, For you, For the computer; picking one sets the setting; vs Human greys it.

## Still open

- **vs Human.** Two people could want a handicap too (player 1 or player 2), but the row is vs AI only for now.
- **The harness.** `tools/tests/ai_match_harness.gd` plays both sides by computer, so For the computer would help both; it doesn't take a handicap yet.
