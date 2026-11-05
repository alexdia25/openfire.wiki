# 149. Computer players, part 7: skill levels and the computer's half

**Question:** phase 6 of [document 142](142-design-a-computer-opponent-for-vs-ai): how does a computer player become easier or harder without a second brain, and without cheating? Can a person playing *vs AI* see the computer's side of the game, as they would a person's? Issue [#77](https://github.com/alexdia25/openfire/issues/77).

| Document | Covers |
|---|---|
| [142](142-design-a-computer-opponent-for-vs-ai) | The plan: the layers, skill levels, the order of work |
| [143](143-computer-players-1-what-a-computer-player-is-and-how-it-plugs-in) | What a computer player is, and how it plugs in where a person would be |
| [144](144-computer-players-2-the-brain) | The brain: what it decides each tick |
| [145](145-computer-players-3-navigation) | Navigation: the map of where a vehicle can drive, the path, following it, breaching, getting unstuck, the harness |
| [146](146-computer-players-4-combat) | Combat: targets, leading, the turret, flying a copy of the shot, turrets, the Drone, no spawn camping |
| [147](147-computer-players-5-the-objective) | The objective: the three plans, the orders, the vehicle choice, docking for another vehicle |
| [148](148-computer-players-6-logistics-and-the-other-vehicles) | Logistics and the other vehicles: reach by type, the Heli, the swimming Jeep, refuelling, rearming, mines |
| **149 (this one)** | Skill levels: the profile table, reaction, aim, fire discipline, knockback, the search for the active target; the computer's half in split screen |

**A port feature.** The original has no computer-driven vehicle ([document 113](113-worked-example-the-originals-computer-opponents)). Nothing here is traced. Two rules it relies on are:
- the target pools ([document 10](10-worked-example-target-respawn) and PORTING_PLAN 1.5): every candidate is the same building, and only one counts at a time;
- the Heli's hit reaction ([document 118](118-worked-example-the-wreck-the-fall-and-the-hit-reaction)), the only push a hit gives in the game.

## The answer, up front

1. **A skill level is a row of knobs, not a second brain.** `AIProfile` covers reaction, aim error, sight, how often it reviews the plan, how closely it follows the plan's scores, how often it takes the wrong vehicle, fire discipline, target tracking, and how it searches. The built-in levels are easy, normal and hard; a pack can change them, add to them or remove them with `ai/profiles.json`. Normal is the default.
2. **No level cheats.** Every level has a person's stock, ammunition and knowledge. That meant taking knowledge away: it used to read which candidate was the other side's active target. Now it searches, as a person must (step 6).
3. **Its shots really miss.** The gun wanders off the lead point, and the gunner fires as if it were on (step 3). Below the top level a target pushed by a hit is led with the motion it had before, so the shot misses behind the push. This is the user's knockback rule (step 5).
4. **Reaction is a delay before it fights, not a delay on every control.** A delayed control word would also have broken parking on a pad (step 2).
5. **The levels differ in a fight.** In 21 maps of straight duels, hard killed 38 to easy's 23 and 33 to normal's 21, and normal killed 32 to easy's 17 (step 8).
6. **In a whole game the map decides more than the level.** Most five-minute games still end with no winner, and the few wins come from the same maps. Hard isn't the better objective player (step 8).
7. ***vs AI* can split the screen like a two-person game.** The computer's half shows its vehicle, its HUD and its hangar. Player 1 keeps the sound and the music (step 7).
8. **The harness found a defender that brushed the no-camping rule on a small map, and it's fixed** (step 6).

## Step 1: one brain, a table of knobs

A skill level is a row of knobs, `AIProfile`. The brain, its gunner and its strategy all read the same one. There's no "easy brain".

![Where each knob takes effect: the table gives one AIProfile to the brain, which shares it with its gunner and its strategy](images/149-knobs.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  T["ai/profiles.json<br/>(or the built-in rows)"] --> P["AIProfile.named(pack, id)"]
  S["GameSettings.ai_skill<br/>(the Skill row)"] --> P
  P --> B["AIBrain<br/>sight_px · reaction_ticks"]
  B --> G["AIGunner<br/>aim_error_deg · checks_line · tracks_pushes"]
  B --> St["AIStrategy<br/>review_ticks · focus · vehicle_slip · search"]
```

</details>

The built-in levels:

| Knob | What it changes | Easy | Normal | Hard |
|---|---|---|---|---|
| `reaction_ticks` | ticks from seeing a target to fighting it (step 2) | 45 (0.7 s) | 20 (0.3 s) | 6 (0.1 s) |
| `aim_error_deg` | how far the gun wanders off the lead point (step 3) | ±8° | ±4° | ±1° |
| `sight_px` | how far it sees another vehicle or a Drone | 320 | 420 | 500 |
| `review_ticks` | how often the strategy looks at the match again | 90 | 45 | 30 |
| `focus` | how closely the plan follows its scores (0 even, 1 as scored, more for the best) | 0.4 | 1.0 | 1.5 |
| `vehicle_slip` | the chance it takes any vehicle in stock, not the one the plan wants | 0.35 | 0.1 | 0 |
| `checks_line` | fire discipline (step 4) | no | yes | yes |
| `tracks_pushes` | leads a target through a push from a hit (step 5) | no | no | yes |
| `search` | which of the other side's candidates it breaks first (step 6) | any | nearest | nearest |

Normal is the default.

**The table is pack data.** The engine names no game, so the levels are a pack table, `ai/profiles.json`. A pack row overlays the built-in row of the same id, knob by knob. A new id adds a level, and `null` removes one. A pack without the table plays the built-in easy, normal and hard.

```json
{"default": "normal", "order": ["easy", "normal", "hard"],
 "profiles": {"hard": {"sight_px": 640}, "brutal": {"name": "Brutal", "reaction_ticks": 0, "aim_error_deg": 0}}}
```

```gdscript
## game/ai/ai_profile.gd
static func named(pack: Pack, which: String) -> AIProfile:
	if which == EXACT_ID:
		return exact()
	var rows := table(pack)
	if not rows.has(which):
		which = default_id(pack)
	var p := AIProfile.new()
	p.id = which
	var row: Dictionary = rows.get(which, {})
	for k in row:
		if k in p and k != "id":
			p.set(k, row[k])
	return p
```

**No level cheats.** Every level gets the same stock, ammunition, and knowledge a person has (step 6). Document 142 planned a handicap, such as more stock for the computer, as a separate, explicit setting. It isn't built.

**The checks use a level of their own.** `AIProfile.exact()` has no reaction time and no aim error. The engine's checks from phases 1 to 5 test the brain's mechanics, so they now set `mc.ai_skill = AIProfile.EXACT_ID`. No list shows it.

**Where it's set.** `MatchController.ai_skill` sets every computer player's level. `ai_skill_of` sets it per player, so the harness can play easy against hard. `GameSettings.ai_skill` holds the player's choice, `RF_AI_SKILL` overrides it for one run, and `MatchController` hands each `AIControls` a brain built with `ai_profile_for`.

## Step 2: reaction

Document 142 planned a queue: the brain's word would pass through a delay of N ticks. I didn't build it that way. A delayed word would delay everything, including parking on a pad with 4 px of tolerance, and the brain's control loops would overshoot. What a person is slow at is noticing. So the delay sits between seeing a target and fighting it:

```gdscript
## game/ai/ai_brain.gd
func _react(seen: AITarget) -> AITarget:
	if seen == null or not seen.same_as(_noticed):
		_noticed = seen
		_noticed_ticks = 0
	else:
		_noticed = seen
		_noticed_ticks += 1
	return seen if seen != null and _noticed_ticks >= profile.reaction_ticks else null
```

A new target, or losing the old one, starts the count again. Until then the brain carries on with its order, as if it hadn't noticed. **Sight** (`sight_px`) is the other half of perception: how far away it sees another vehicle or a Drone. 500 px, about a screen, was phase 3's fixed figure, and it's now the top level's.

## Step 3: aim error, as a person's hand

Phase 3's gunner flies a copy of the shot before it fires, and only fires when the copy hits ([document 146](146-computer-players-4-combat)). Noise on the aim alone would only make it fire less often, never miss. So the error is split in two: where the gun really points, and where the gunner believes it points.

![The gun wanders off the lead point by the aim error; the copy is flown from where it believes the gun points, so it fires and misses](images/149-aim.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TD
  L["lead point<br/>(where the target will be)"] --> A["aim at the lead point turned by aim_off_deg<br/>(wanders within ±aim_error_deg)"]
  A --> C{"gun within 12°?"}
  C -- no --> W["keep turning"]
  C -- yes --> F["fly a copy of the shot<br/>as it believes it is:<br/>heading − aim_off_deg"]
  F --> H{"copy hits the target?"}
  H -- yes --> X["fire: the real shell goes<br/>where the gun really points"]
  H -- no --> W
```

</details>

```gdscript
## game/ai/ai_gunner.gd, aim_and_fire
var lead := v.position + (lead_point(mc, v, target) - v.position).rotated(deg_to_rad(aim_off_deg))   # where its hand puts the gun
...
last_flight = fly(mc, v, _believed(v, v.shot_spec(false)), target)

func _believed(v: Vehicle, spec: Dictionary) -> Dictionary:
	if spec.is_empty() or aim_off_deg == 0.0:
		return spec
	return pointed(spec, v.position, float(spec["heading"]) - aim_off_deg)
```

The error drifts. Every 40 ticks it picks a new offset within the level's range, and it moves there at a quarter of a degree a tick. So shots in a burst miss on the same side, as a person's do.

## Step 4: fire discipline

With `checks_line`, nothing changes from phase 3: it fires only when the copy hits the target first. Without it, it sprays. It also fires when the copy would land on open ground or run out of life, so it wastes shells on near misses. It still never fires into a wall, a building or a vehicle that isn't the target, since that would hurt its own side.

```gdscript
## game/ai/ai_gunner.gd
func _would_fire(what: String, fits: bool) -> bool:
	return what == "target" or (fits and not profile.checks_line and (what == "none" or what == "ground"))
```

`fits` is false for a level shot at a target up high, such as a Drone or a flying Heli. Spraying a level shot there would never reach it, and it would stop the gunner trying the raised one.

## Step 5: target tracking, and knockback

This is the user's rule from 2026-10-15: below the top level, the lead must not compensate for a target being knocked about by hits.

The only push in the game is the Heli's hit reaction ([document 118](118-worked-example-the-wreck-the-fall-and-the-hit-reaction)). A hit that leaves it alive replaces its velocity with a push of 0.25 to 0.75 units a tick along the shot's heading, and the push eases off over 8 to 25 ticks. The gunner learns a target's velocity from what it sees, so a phase 3 gunner learned the push too, and led the Heli to where the push was taking it.

Now, without `tracks_pushes`, the gunner notices that a vehicle with a hit reaction has just lost hit points, and for 25 ticks it keeps the velocity it had before:

```gdscript
## game/ai/ai_gunner.gd, observe
if not profile.tracks_pushes and o.hp < float(tr["hp"]) and o.drive != null and o.drive.has_method("on_hit"):
	tr["pushed"] = PUSH_TICKS
if int(tr["pushed"]) > 0:
	tr["pushed"] = int(tr["pushed"]) - 1   # pushed: what it sees moving is not where the target means to go
else:
	tr["vel"] = (tr["vel"] as Vector2).lerp(moved, TRACK_SMOOTHING)
```

It leads the Heli where it meant to fly, and the shot misses behind the push. Only the top level (hard) tracks every push.

## Step 6: what it may know

Phase 4 let the computer read which of the other side's candidates was the active target. A person can't. I checked all 2,201 candidates in the 104 two-sided maps: every one is the same building, coastal id 22. Every one can be destroyed, and only the active one counts.

So now it searches, as a person must:

![The search: break a standing candidate, nearest first (or any, at easy); when the pool is done the flag comes out](images/149-search.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TD
  A["the other side's pool"] --> B{"flag out?<br/>(pool done)"}
  B -- yes --> F["fetch the flag (document 147)"]
  B -- no --> C{"still breaking<br/>a standing candidate<br/>a vehicle can reach?"}
  C -- yes --> D["keep shooting it"]
  C -- no --> E["pick the next standing one:<br/>nearest (normal, hard)<br/>or any (easy)<br/>among those a vehicle in stock gets near"]
  E --> D
  D --> G{"it falls"}
  G --> B
```

</details>

```gdscript
## game/ai/ai_strategy.gd, target_tile
var i := pool.candidates.find(_search)
if i >= 0 and pool.intact[i] and _means_for(mc, ps, _search, false) >= 0:
	return _search
var standing := []
for k in pool.candidates.size():
	if pool.intact[k]:
		standing.append(pool.candidates[k])
if profile.search == "random":
	standing.shuffle()
else:
	var from := ps.vehicle.position / float(mc.pack.tile_size_px)   # in tiles
	standing.sort_custom(func(a: Vector2i, b: Vector2i): return from.distance_squared_to(Vector2(a)) < from.distance_squared_to(Vector2(b)))
```

`intact` is fair to read: a person sees which buildings are still standing. Defend can't tell which of its own candidates is active either. It guards the standing one nearest the other side's base, the one an attacker reaches first.

That moved the guard post nearer the other side on small maps, and the harness caught it brushing the no-camping rule ([document 146](146-computer-players-4-combat)). On RFMAP101 a mine-laying defender chased the other vehicle up to its pad. That vehicle then went down and was protected, and the defender spent 248 ticks turning there (the limit is 250). There are two fixes:
- the guard post and every mine spot stay `RING_MARGIN_PX` (48 px) outside the ring round the other side's pad;
- a defender inside a protected vehicle's ring withdraws to its post before it does anything else.

Its longest stay by that pad fell to 62 ticks.

```gdscript
## game/ai/ai_strategy.gd, _defend_order
var at := guard_point(mc, ps)
var foe := _foe(mc, ps)
if foe != null and brain.protected(mc, foe) and v.position.distance_to(foe.spawn_px) < AIBrain.keep_out_px(mc, foe):
	return Order.new("withdraw", Do.GO, at)   # a chase that ended by their pad: back to its post before anything else (no spawn camping)
```

The rest of what it knows was already a person's:

| It knows | A person's source |
|---|---|
| the flags | the radar's flag blips |
| the scattered mines (`mine_tiles`) | the radar shows them |
| mines it laid itself | it laid them |
| enemy vehicles within `sight_px` | the view, about a screen |
| what either side has in stock | the stock display |
| turrets aiming at it | it sees them turn |

It doesn't know where the other side's laid mines are, and doesn't avoid them. That's less than a person who saw one go down, never more.

## Step 7: the computer's half

The user's direction (2026-10-15) was that AI play should be available in split screen, "to mimic the feel of a human player". They chose to show the AI's half. With *vs AI*, the screen now splits as in a two-person game. The left half is player 1's. The right half follows the computer's vehicle, with its own HUD and its own hangar, so you watch it pick a vehicle and rise.

![vs AI in split screen: player 1 in the hangar on the left, the computer's MSV on the right with its own panel](images/149-split.png)

`MatchController.watched()` gives the views, and with `show_computer` the computer players join it, two views at most. The ears and the music must stay with player 1, so there's a separate list, `ears()`:

```gdscript
## game/match_controller.gd
func watched() -> Array[PlayerSlot]:
	var out := people()
	if show_computer:
		for ps in slots:
			if ps.ai and out.size() < 2:
				out.append(ps)
	if out.is_empty() and not slots.is_empty():
		out.append(slots[0])
	return out


func ears() -> Array[PlayerSlot]:
	var out := people()
	if out.is_empty() and not slots.is_empty():
		out.append(slots[0])
	return out
```

The music follows `ears()`, so it doesn't wait on the computer's vehicle choice. The sound listener is the first view's vehicle, player 1's. The computer's flat sounds stay silent, as in phase 1.

![The Level Selector's Opponent group: vs AI / vs Human, the skill level, and Split / Full screen](images/149-level-select.png)

The Opponent group at the top of the Multiplayer Level Selector has two new rows. **Skill** has one radio button per level, in the table's order. **Screen** offers *Split* (the default) or *Full*. Both are greyed with *vs Human* and saved in `user://settings.cfg` (`[players] ai_skill`, `show_computer`). `GameFlow` passes them to the level, and `RF_AI_SKILL` and `RF_SHOW_AI=1` set them for one run.

## Step 8: the results, plainly

The harness ran on the original pack, with every computer player seeded the same way for each map. The two levels trade sides from map to map, so neither always has the better base. "Every 5th map" is 21 of the 104 two-sided maps.

**Duels.** These runs had both players keep the Hunt plan for 12,000 ticks (3.2 minutes). "Kills" counts the other vehicle's deaths where the last shell to reach it came from this player. "Lost" counts its own vehicles lost to anything, turrets and mines included.

| Run | Kills | Lost |
|---|---|---|
| hard against easy | **38** to 23 | 32 to 52 |
| hard against normal | **33** to 21 | 28 to 48 |
| normal against easy | **32** to 17 | 33 to 48 |

Each step up kills 1.6 to 1.9 times as many, and loses a third to two-fifths fewer vehicles. The order is the one the table promises.

**Whole games.** These runs let both players choose their plans for 20,000 ticks (5.3 minutes):

| Run | Wins | Targets broken | Kills | Lost |
|---|---|---|---|---|
| normal against hard | normal 3, hard 0 | 8 to 6 | 15 to 18 | 61 to 58 |
| easy against hard | easy 2, hard 0 | | | |
| hard against hard | 3 | | | |
| normal, all 104 maps, 6,000 ticks | 4 | | | |

Hard winning nothing looks wrong, so I checked. Normal's three wins were on RFMAP101, 116 and 161. Every rerun's wins came from those three maps too. Both levels lost about 60 vehicles, and only 33 of those 119 to the other player's shells; the rest went to turrets, Drones and mines. They broke about as many targets. Three runs then gave hard one of normal's knobs each: normal's sight, normal's plan focus, or normal's reaction and review speed. None of them won a game. So nothing on hard's row costs it games. With 2 or 3 wins in 21 maps, which maps get won depends on the map, and five minutes is too short for most. Hard does fight better, and the harness now counts that per level.

**No camping, no long sticks.** The runs in the whole-games table, all 104 maps at normal included, found no camped pad and no long stick. The camp before the fix in step 6 was 248 ticks, against a limit of 250.

## What is still missing

| What | Where |
|---|---|
| a long stick on RFMAP121: in one tuning run a vehicle drove at the same corner through ten recovery moves. The navigator doesn't remember a waypoint it keeps failing to reach. | open, with the RFMAP104 10 s stick ([document 145](145-computer-players-3-navigation)) |
| use a Jeep as the gun where nothing else reaches the target (RFMAP156) | not planned yet |
| carry on after a Heli's turret fight: it is shot down near well-guarded targets | not planned yet |
| a handicap (more stock or ammunition for one side) as its own setting | not planned yet (document 142) |
| win more five-minute games: most games run out of time with both sides still breaking targets | not planned yet |

## Tests

- **Engine, `tests/ai_skill_check.gd`** (new, 34 checks on the synthetic pack):
  - the built-in table; a pack's row overlays knob by knob, adds a level, removes one; the exact profile isn't listed;
  - the skill reaches the brain, its gunner and its strategy; per player;
  - reaction: a target is fought after `reaction_ticks`; a new one, or losing it, starts over;
  - aim error: it wanders within the level's range; the copy is flown from where it believes the gun is;
  - fire discipline: spraying fires at open ground but never at a wall, a building or another vehicle;
  - knockback: normal keeps the pre-hit velocity of a pushed target; hard follows the push;
  - search: the nearest standing candidate, then the next; easy picks any; nothing once the pool is done; Defend guards the candidate nearest the other side, clear of the ring round their pad, and withdraws to it from a protected pad;
  - the computer's half: two views, player 1's first; the ears stay with player 1.
- **Engine, `tests/front_end_players_check.gd`:** the Skill and Screen rows, what picking sets, greyed with *vs Human*.
- **Engine, the checks of phases 1-5:** now run at `AIProfile.EXACT_ID`.
- **Openfire:** the harness takes `RF_AI_SKILL` (one level, or two that trade sides from map to map) and `RF_AI_PROFILES` (a skill table for one run, to tune a knob). It counts wins, targets broken, kills by shell and vehicles lost by level, and says where and when a long stick starts.

## Where the code is

| File | What |
|---|---|
| `game/ai/ai_profile.gd` | `AIProfile`: the knobs, `BUILT_IN`, `named`, `table`, `ids`, `exact` |
| `game/ai/ai_brain.gd` | `profile`, `_react`, sight |
| `game/ai/ai_gunner.gd` | `aim_off_deg`, `_believed`, `_would_fire`, the push in `observe` |
| `game/ai/ai_strategy.gd` | `review_ticks`, `focus`, the slip in `choose` / `wanted_vehicle`, `target_tile` (the search), `guard_point`, `RING_MARGIN_PX`, the withdraw in `_defend_order` |
| `game/pack.gd` | `ai_profiles` (`ai/profiles.json`) |
| `game/match_controller.gd` | `ai_skill`, `ai_skill_of`, `ai_profile_for`, `show_computer`, `watched`, `ears` |
| `game/game_settings.gd` | `ai_skill`, `show_computer` |
| `game/level_select_screen.gd` | the Skill and Screen rows |
| `game/game_flow.gd`, `game/terrain_view_3d.gd` | passing them to the match |
| `game/music_manager.gd` | follows `ears()` |
| `tools/tests/ai_match_harness.gd` (openfire) | `RF_AI_SKILL`, `RF_AI_PROFILES`; wins, targets, kills and losses by level; where a long stick starts |
