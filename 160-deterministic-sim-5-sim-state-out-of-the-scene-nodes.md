# 160. Deterministic sim 5: sim state out of the scene nodes (stage S4)

**Question:** how do the vehicles, shots, mines and flags stop being Godot scene nodes, so that the simulation is plain data the match owns and steps, without changing what happens in a match ([document 155](155-design-a-deterministic-fixed-point-simulation), issue [#133](https://github.com/alexdia25/openfire/issues/133))?

**The deterministic simulation series:** [document 155](155-design-a-deterministic-fixed-point-simulation) is the plan; [document 156](156-deterministic-sim-1-the-harness) is stage S0, the harness; [document 157](157-deterministic-sim-2-one-fixed-tick) is stage S1, one fixed tick; [document 158](158-deterministic-sim-3-the-sims-own-random-numbers) is stage S2, the sim's own random numbers; [document 159](159-deterministic-sim-4-the-fixed-point-toolkit) is stage S3, the fixed-point toolkit; this document is stage S4.

This stage is a port restructuring, not a trace: nothing in RFIRE.BIN changes meaning. In the original, every game object is a record in one object list, stepped by the main loop (documents 113 and 114), and drawn by separate code. After S4 the port has the same shape.

## Glossary

| Term | Meaning |
|---|---|
| **scene node** | A Godot `Node`: it lives in the scene tree, Godot calls its `_process` every frame, and it is destroyed with `free()` or `queue_free()`. |
| **plain object** | A `RefCounted` script object: no scene tree, no automatic frames. It exists while something holds a reference to it. |
| **view** | A node that draws a sim object and owns nothing the game decides: `VehicleRender3D`, `ProjectileBillboard3D`, `MineView3D`, `FlagMarker3D`. |
| **`sim_driven`** | A vehicle's or shot's flag: the match steps it, so its own `run_frames` does nothing. |
| **`removed`, `gone`** | A shot's, mine's or flag's signal and flag for "the match took it out of the world". |
| **ring** | Two or more plain objects that hold each other (a vehicle and the shot it was last hit by), so none is released on its own. |

## The answer, up front

1. **`Vehicle`, `Projectile`, `Mine` and `FlagMarker` now `extend RefCounted`.** The plan named only the vehicle and the shot. The mine and the flag were the last two scene nodes holding sim state, so they were converted too. Each keeps its own `position` (a `Vector2` field, what `Node2D.position` was).
2. **The match no longer puts them in the scene tree.** `MatchController` creates them, keeps them in its lists, steps them in `step()` and announces each with the signals the views already used. The `_adopt` hook, which marked anything added to `world` as stepped by the match, is gone.
3. **Taking one out is a call, not a `queue_free`.** `remove()` sets `gone` and emits `removed`. The view frees itself on that signal (it used to wait for the node's `tree_exited`). Every "is it still there?" test (`is_instance_valid(p) and not p.is_queued_for_deletion()`) became `not p.gone`.
4. **A vehicle or shot no match steps** (a check, a tool, the editor's preview) runs with `run_frames(delta)`, which was its `_process`.
5. **The rings are cut on purpose.** Freeing a node used to release everything around it. Now a removed object drops its listeners, and a match being destroyed cuts every link its objects hold (`SimLinks`).
6. **One consistency fix:** a vehicle in a match now always rolls the match's own dice (`mc.rng`, [document 158](158-deterministic-sim-3-the-sims-own-random-numbers)). Before, the `_adopt` hook handed it the dice only when `world` was in the scene tree. In the game it always is, so the game is unchanged; some checks run a match outside the tree, and their vehicles rolled their own dice until now.
7. **Nothing moved:** the determinism check and all engine and openfire checks pass unchanged, and the vehicle behaviour trace still matches its recording.

![The match owns the plain sim objects and steps them; each view node reads one and frees itself when it is removed](images/160-objects-and-views.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  subgraph Before["before S4"]
    direction TB
    BW["world (a scene node)"] --> BV["Vehicle, Projectile,<br/>Mine, FlagMarker<br/>(Node2D children)"]
    BM["MatchController"] -. "steps them<br/>(_adopt: sim_driven)" .-> BV
    BV -. "tree_exited" .-> BR["views free themselves"]
  end
  subgraph After["after S4"]
    direction TB
    AM["MatchController"] --> AL["its lists: slots, _projectiles,<br/>mines, flags"]
    AL --> AV["Vehicle, Projectile,<br/>Mine, FlagMarker<br/>(plain RefCounted)"]
    AV -- "read each frame" --> AR["VehicleRender3D,<br/>ProjectileBillboard3D,<br/>MineView3D, FlagMarker3D"]
    AV -. "removed" .-> AR
  end
```

</details>

## Step 1: the classes

The four classes change their base and gain the fields a `Node2D` used to provide. From `game/projectile.gd`:

```gdscript
class_name Projectile
extends RefCounted
## A plain object, not a scene node (stage S4, document 160): the match steps it and tests its hits; ProjectileBillboard3D draws it.

const TICK_HZ := 62.5
var position := Vector2.ZERO   ## world units, as Node2D.position was until stage S4
```

*Translation:* a shot is now a plain object with its own position, in the same world units as before (1/32 of a tile, x right, y down). Nothing else about it changed.

Only `position` was needed. No sim object used the node's `rotation`, `scale` or `global_position` for anything except as another name for `position` (the match's three `p.global_position =` became `p.position =`). The `@export` markers on `Vehicle.pack_path` and `team` went too, because only nodes are edited in the inspector.

## Step 2: removing an object

A shot, mine and flag share this block:

```gdscript
## Emitted once when the match takes this out of the world (what the scene tree's `tree_exited` was while this was a node, stage S4,
## document 160): its view goes with it.
signal removed
var gone := false   ## removed from the world: nothing steps or hits it any more, its view is gone


func remove() -> void:
	if gone:
		return
	gone = true
	removed.emit()
	SimLinks.drop_listeners(self)   # a handler that names this object would otherwise keep it alive (document 160)
```

*Translation:*
1. The first `remove()` marks the object as gone and tells its view; any later call does nothing.
2. Then every handler connected to the object's signals is disconnected, so a handler that refers to the object cannot keep it alive (see step 5).

The view's side, from `game/mine_view_3d.gd`:

```gdscript
	m.removed.connect(queue_free)
...
	if mine == null or mine.gone:
```

*Translation:* the view frees itself when its mine is removed, and stops drawing if it notices first.

`is_instance_valid` is no longer the right test. A plain object stays valid as long as anything holds it, including the list the match is about to filter. So every place that asked whether a shot was still there now asks for `gone`. In the match's step, from `game/match_controller.gd`:

```gdscript
	var flying: Array = _projectiles.filter(func(p): return not p.gone)
...
		if not p.gone:
			p.sim_driven = true
			if not p.sim_step():
				p.remove()
...
	_projectiles = _projectiles.filter(func(p): return not p.gone)
```

*Translation:* the shots still in flight are stepped; one whose life ends is removed; the removed ones are dropped from the list at the end of the tick, as the freed nodes used to be.

The holders that point at a vehicle or a shot (a soldier's, Drone's or turret's `target`, the edge guard's `rocket`, the sound manager's listener, the camera's followed shot) were typed `Node2D`. They are now typed `Object`, or `Vehicle` where only a vehicle can be there. The edge guard waits for its rocket with `rocket == null or rocket.get("gone") == true`, where it used to call `is_queued_for_deletion()`.

## Step 3: the match owns them

When a player's vehicle is created, from `_spawn_player_vehicle` in `game/match_controller.gd`:

```gdscript
	v.colour = level.side_colour(ps.index)
	v.sim_driven = true   # the match steps it (step), and it rolls the match's dice
	v.rng = rng
```

*Translation:* the vehicle is marked as stepped by the match and given the match's random number stream, directly. Before, this line was `world.add_child(v)`, and a hook on `world` (`_adopt`) did the same two things when the node entered the scene tree.

Shots, mines and flags lose their `world.add_child(...)` line the same way. `step()` also sets both fields on any vehicle a check hands it in `enemy_vehicles`, so a vehicle that bypasses the spawn function is still stepped and rolls the same dice.

### The dice fix

`_adopt` ran only when `world` entered the scene tree. In the game it always does, so every vehicle there had the match's dice. Several engine checks build a match whose `world` is never in the tree. Their vehicles kept their own fresh stream, and the S0 hash found them under the `slots` part only by accident. Now every vehicle in a match rolls `mc.rng`, in or out of the tree, which is what the plan wanted: the match decides, not the scene tree.

`SimHash` had to follow. A vehicle now holds the match's `rng`, which is the match's own top-level part (`rng`). Hashed through the vehicle as well, it would be counted under whichever part reached it first, and the determinism check's "one roll changes the hash in that part" test would name the wrong part. `Vehicle.rng` is added to `SKIP_VARS`:

```gdscript
	# draw_alpha: how far the frame is into the next tick, a view value, different on every machine; rng: the match's own stream
	# (MatchController.rng), hashed once as its own part
	"Vehicle": ["draw_alpha", "rng"],
```

`SimHash` also no longer needs its list of sim classes that are nodes (`SIM_NODES`), or the code that added a node's `position` and `rotation`. Since S4, every `Node` it meets is presentation and is skipped.

## Step 4: stepping one on its own

From `game/vehicle.gd` (`game/projectile.gd` is the same, and removes itself when its life ends):

```gdscript
## A vehicle no match steps (a test, a tool): runs the whole ticks `delta` seconds hold, as the match's own clock does.
func run_frames(delta: float) -> void:
	if sim_driven:
		return
	if _own_clock == null:
```

*Translation:* this is the old `_process(delta)` under a new name. Godot used to call it every frame; now whoever holds the vehicle calls it. A vehicle in a match ignores it, exactly as its `_process` did.

The editor's vehicle preview used to keep replaced vehicles in a `_retired` list and `free()` them a frame later, after their renderer let go. That list is gone: the old vehicle is released when its old renderer drops it.

## Step 5: rings

A node is destroyed when it is freed, whoever still points at it. A reference-counted object is destroyed when nothing points at it any more. So two objects that point at each other are never destroyed. The full engine run showed this: `ai_combat_check`, which builds several matches one after another, ended with 95 objects still alive (none before S4). The rings:

- a vehicle's `last_shot_by` holds the shot that hit it, and the shot's `shooter` holds the vehicle that fired it;
- a mine's `beep` signal is connected to a handler that plays the beep at the mine's position, so the mine holds a handler that holds the mine.

`game/sim/sim_links.gd` cuts them:

```gdscript
## Disconnects everything connected to `o`'s signals.
static func drop_listeners(o: Object) -> void:
	for s in o.get_signal_list():
		for c in o.get_signal_connection_list(s["name"]):
			o.disconnect(s["name"], c["callable"])


## Drops `o`'s listeners and empties its script variables that hold objects or callables, so no ring through it survives.
static func cut(o: Object) -> void:
	if o == null:
		return
	drop_listeners(o)
	for p in o.get_property_list():
		if not (p["usage"] & PROPERTY_USAGE_SCRIPT_VARIABLE):
			continue
		match p["type"]:
			TYPE_OBJECT:
				o.set(p["name"], null)
			TYPE_CALLABLE:
				o.set(p["name"], Callable())
```

and the match calls it when it is destroyed:

```gdscript
func _notification(what: int) -> void:
	if what != NOTIFICATION_PREDELETE:
		return
	var objects: Array = all_vehicles() + _projectiles + mines + flags.values()
	for o in objects:
		SimLinks.cut(o)
```

*Translation:*
1. `remove()` drops the removed object's listeners (step 2), so an exploded mine is released during the match, not at its end.
2. When the match itself is destroyed, every vehicle, shot, mine and flag it still holds loses all its signal connections and every field that points at an object or a function. A shot that is only held by a vehicle's `last_shot_by` goes with that vehicle.

After this, `ai_combat_check` ends with no objects left, as before S4.

## What did not change

- **Behaviour.** No rule, number or order of updates changed. The match already stepped every vehicle and shot itself from S1 on ([document 157](157-deterministic-sim-2-one-fixed-tick)); S4 only removes the scene tree from around them.
- **The views.** They read the same fields each frame as before; only their "is it gone?" test changed.
- **`MatchController` is still a node.** It is the scene's way to run the match each frame and to build the views. What the sim decides no longer depends on that: no sim object needs the tree, and the dice no longer depend on it. Splitting it into a pure `Sim` and a node that runs it stays a later, optional step (document 155).

## Tests

- **The determinism check passes unchanged** (1,500 ticks; shots on 762 ticks, 3 hits, 3 deaths, 6 soldiers moved, 3 grenades): the same log replayed twice in one process, the recorded match against its replay, and a replay in a second Godot process all agree on every tick.
- **Engine checks** that put vehicles or shots in the tree were updated:
  - calls to `_process` became `run_frames` or were dropped (a vehicle in a match ignored them anyway);
  - `add_child`, `free` and `queue_free` were dropped, or replaced with `remove()`;
  - `is_queued_for_deletion()` became `gone`.

  Two checks needed more:
  - `edge_guard_check` now gives its guard a real `Projectile` as the rocket and removes it, instead of freeing a stand-in node;
  - `two_player_check` now steps the match, which steps both vehicles, where it used to call each vehicle's `_process`.
- **`float_lint_check`:** each of the four classes now declares its own `position` (a `Vector2` the lint counts, where the inherited one was invisible to it). `soldier.gd` needed one explicitly typed `Vector2`. Baseline **2,233** (5 more vector uses than S3's 2,228; none new in what the sim computes).
- **All 55 engine checks pass,** and the openfire checks pass with the engine bumped, including the vehicle behaviour trace against its recording.

## Where the code is

In the engine (`alexdia25/openfire-engine`):
- `game/vehicle.gd`, `game/projectile.gd`, `game/mine.gd`, `game/flag_marker.gd`: the four plain objects
- `game/match_controller.gd`: spawning, `step()`, `_notification`
- `game/sim/sim_links.gd`: `SimLinks`
- `game/sim/sim_hash.gd`: no more sim nodes; `Vehicle.rng` skipped
- the views: `game/vehicle_render_3d.gd`, `game/projectile_billboard_3d.gd`, `game/mine_view_3d.gd`, `game/flag_marker_3d.gd`
- `editor/vehicle_preview.gd`: no more `_retired` list
- `docs/ARCHITECTURE.md`, `tests/README.md`: updated

**Next: S5, converting the entities to fixed-point ([document 161](161-deterministic-sim-6-vehicle-movement) is the first part).** With the state in plain objects, each one's floats become 16.16 integers and angle units, using `Fx` ([document 159](159-deterministic-sim-4-the-fixed-point-toolkit)).
