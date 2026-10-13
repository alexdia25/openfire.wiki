# 109. Worked example: the front end and game flow, and the win screen that never appeared

**Question:** the user gave a diagram (2026-09-28) of the game end to end -- title screen, main menu, settings,
multiplayer, campaign, level select, an intro scene, the level, an outro scene, mission failed, a death screen, a
mid-level scene -- and asked that the codebase be set up to support it, with per-level intro/outro (eventually mid-level)
scenes defined in the mod tool and skipped when a level doesn't have one. Design in
[`PORTING_PLAN.md` 2.8](https://github.com/alexdia25/openfire/blob/main/docs/PORTING_PLAN.md).

## Step 1: what the game actually booted into

Before this, `project.godot`'s `run/main_scene` was `game/terrain_view_3d.tscn` directly -- no title, no menu, no
level select, nothing. Checking what depended on that (rather than assuming) found every existing consumer of the
real game scene already loads `terrain_view_3d.tscn` explicitly and by name: the headless tests
(`load("res://game/terrain_view_3d.tscn").instantiate()`), and the editor's "Play this map"
(`OS.create_process(..., ["--path", ..., "res://game/terrain_view_3d.tscn"])`). Nothing anywhere relies on the
project's *default* main scene except a plain `godot --path .` run -- so changing it was safe: it could only affect
manual play-testing, which is exactly what needed the new front end.

## Step 2: the state machine

`game/game_flow.gd` (`GameFlow`, the new main scene) makes every node in the diagram a real, reachable state:

- Title / main menu / settings / multiplayer / mission failed are `PlaceholderScreen` -- a title, a message, a
  column of buttons, the same idiom as `PlaceholderHud`.
- Level select (`LevelSelectScreen`) lists `Pack.list_levels()`.
- Level instantiates `terrain_view_3d.tscn`.
- Intro / outro / mid-level scenes are `StoryScene` -- a title and a sequence of lines, one per key/click, read from
  a pack's `scenes/<id>.json`. A placeholder, deliberately: the user's own direction (2026-09-27) is that these
  become visual-novel style scripted scenes eventually; this gives the data format and the state-machine slot that
  presentation will drop into, without building it early.

A level's own `flow` (`LevelData.flow`, loaded from `level.json` and mergeable from `level.override.json` the same
way the roster and side-colour overrides already work, 2.7.3 step 6) names which scene, if any, plays at each point:

```jsonc
{"flow": {"intro": "rfmap001_intro", "outro": "rfmap001_outro",
          "mid_level": [{"trigger": "some_name", "scene": "rfmap001_mid"}]}}
```

`GameFlow._play_story()` is the one place "skip if absent" lives: no name, or a name with no matching file, just
calls straight through to whatever comes next. None of Return Fire's own levels define any of these, so this is the
path exercised in practice today.

The states and the moves between them, as `GameFlow` first shipped them:

![GameFlow's states: title, main menu, settings, multiplayer, level select, intro, level, outro and mission failed, with the mid-level overlay returning to the same level](images/109-game-flow.svg)

<details><summary>Mermaid source</summary>

```mermaid
stateDiagram-v2
  [*] --> Title
  Title --> MainMenu: Start
  MainMenu --> LevelSelect: Campaign
  MainMenu --> Multiplayer
  MainMenu --> Settings
  Multiplayer --> MainMenu: Back
  Settings --> MainMenu: Back
  LevelSelect --> MainMenu: Back
  LevelSelect --> Intro: level chosen
  Intro --> Level: done, or none named
  state Level {
    [*] --> Playing
    Playing --> MidLevel: trigger_mid_level
    MidLevel --> Playing: unpaused
    Playing --> WinScreen: match_over
    Playing --> LossScreen: out_of_vehicles
  }
  WinScreen --> Outro: Enter (continue_pressed)
  LossScreen --> MissionFailed: Enter (continue_pressed)
  Level --> LevelSelect: Escape, or load failed
  Outro --> LevelSelect: done, or none named
  MissionFailed --> LevelSelect: Back
```

</details>

The death sequence (the skull, the hangar reopening) never leaves `Playing`, and the win and loss screens are the
level's own ribbon and banner, still inside the Level state until Enter is pressed (Step 4).

## Step 3: two things the user corrected once this was up

**"Death Screen" is not a state.** It already lives entirely inside the Level state -- `MatchController`'s death
sequence (the skull, `game/death_skull_view.gd`, document 88; then the vehicle-choice hangar reopening) -- and never
leaves "Level" in the user's own diagram either. Nothing needed building for it; it was already there.

**Mid-level scenes return to the same level, not level select.** `GameFlow.trigger_mid_level(scene_id)` plays a
`StoryScene` as an overlay and pauses the tree, rather than tearing `_level_view` down and reloading:

```gdscript
func trigger_mid_level(scene_id: String) -> void:
	if _level_view == null or _overlay != null:
		return
	var doc := StoryScene.load_doc(pack, scene_id)
	if doc.is_empty():
		return
	var scene := StoryScene.new()
	scene.process_mode = Node.PROCESS_MODE_ALWAYS   # keeps running while get_tree().paused hides everything else
	add_child(scene)
	_overlay = scene
	get_tree().paused = true
	scene.finished.connect(func():
		get_tree().paused = false
		scene.queue_free()
		_overlay = null, CONNECT_ONE_SHOT)
	scene.setup(doc)
```

Nothing calls this yet -- no level, original or otherwise, names a `mid_level` trigger -- but the mechanism, and the
data it reads, both exist and are tested.

## Step 4: "I don't see a win screen upon finishing level 1"

The first version of `GameFlow` connected straight to `MatchController.match_over` and tore the level down inside
that same handler:

```gdscript
view.controller.match_over.connect(_on_level_won.bind(level_id), CONNECT_ONE_SHOT)
# ... _on_level_won cleared _level_view immediately
```

But `TerrainView3D` itself *also* connects to `match_over`, to show the real win presentation
(`PlaceholderHud.show_win()`: the ribbon, the victory jingle, document 101's ribbon/jingle sequence, then a "press
Enter to play again" banner). Both connections fire inside the same `emit()` call, in the order they were made --
`TerrainView3D`'s first (it connects during its own `_ready()`), `GameFlow`'s second (one frame later, once it
awaits the view's `_ready()` to finish) -- so the win screen started rendering and was destroyed by `queue_free()`
in the very same frame it began. The user was right that this was previously built and working; it broke exactly
because `GameFlow` couldn't tell "the outcome is decided" from "the player has actually seen it."

The user's own framing of the fix, once the two states were compared, was direct: **the win/loss screen the user
already sees IS the outro's lead-in** -- Return Fire's win state should "basically be considered an outro scene",
not a separate thing `GameFlow` skips past. So the real end of the Level state isn't `match_over` firing, it's the
player's Enter press once they've seen the result. That prompt already existed
(`PlaceholderHud._unhandled_input`'s `_finished` check) -- it just used to reload the whole scene directly:

```gdscript
# before
func _unhandled_input(event: InputEvent) -> void:
	if _finished and ...:
		Engine.time_scale = 1.0
		get_tree().reload_current_scene()   # reloaded terrain_view_3d.tscn when IT was the main scene -- now reloads GameFlow instead
```

That line was itself a second, related bug: once `TerrainView3D` stopped being the whole scene tree,
`reload_current_scene()` reloads whatever *is* the current scene -- `GameFlow` -- wiping the player back to the
title screen instead of continuing sensibly. Fixed by turning "continue" into a signal and letting whoever owns the
view decide what it means:

```gdscript
# PlaceholderHud
signal continue_pressed
func _unhandled_input(event):
	if _finished and ...:
		continue_pressed.emit()

# TerrainView3D
@export var managed_by_flow: bool = false
signal continue_pressed
# ...
if managed_by_flow:
	_hud.continue_pressed.connect(func(): continue_pressed.emit())
else:
	_hud.continue_pressed.connect(func():
		Engine.time_scale = 1.0
		get_tree().reload_current_scene())
```

`GameFlow` now records the outcome when `match_over`/`out_of_vehicles` fires, but only acts on it when
`continue_pressed` arrives:

```gdscript
var outcome := [-1]   # -1 undecided, -2 lost, >= 0 the winning side
view.controller.match_over.connect(func(w): outcome[0] = w, CONNECT_ONE_SHOT)
view.controller.out_of_vehicles.connect(func(): outcome[0] = -2, CONNECT_ONE_SHOT)
view.continue_pressed.connect(func():
	if outcome[0] == -2:
		_on_level_lost(level_id)
	elif outcome[0] >= 0:
		_on_level_won(outcome[0], level_id)
	, CONNECT_ONE_SHOT)
```

The level itself now sits untouched, ribbon and jingle running, for as long as the player leaves it on screen; only
their Enter press clears it and moves on to the named outro (or straight to level select if none is named).

## Step 5: `managed_by_flow`, and disabling the dev level-switch keys

The same `TerrainView3D` scene serves two callers with different needs -- a standalone run (a headless test, the
editor's "Play this map") should keep working exactly as before, while `GameFlow` needs to own the transition. One
export makes both true: `managed_by_flow` defaults `false`, and `GameFlow` sets it `true` on the instances it
creates. Besides `continue_pressed`'s behaviour above, it also gates the dev level-switch keys (the user asked for
this directly, 2026-09-28: *"can we disable the next level / previous level shortcuts now too?"*), since level
select is how you move between levels once a real front end exists to switch through:

```gdscript
KEY_BRACKETRIGHT, KEY_PAGEDOWN:
	if not managed_by_flow:
		_switch_level(1)
```

A standalone run is untouched: no `GameFlow` ever sets the flag, so both behaviours stay exactly as they were.

## Step 6: confirmation

`tools/tests/game_flow_check.gd` (21 checks): every transition in the diagram; the win screen specifically --
`match_over.emit()` alone does *not* clear `_level_view`, only `continue_pressed.emit()` does, and only then does the
named outro play; the same for a loss, into mission failed; the mid-level overlay pausing and returning to the exact
same `_level_view`, not a fresh one; the dev level-switch keys doing nothing once `managed_by_flow` is set. A dev
screenshot tool, `tools/tests/game_flow_gallery.gd` (needs a real window, not part of the automated suite), confirms
every screen actually renders -- catching, along the way, that a bare `Control` added to the tree outside the normal
scene-instantiation path doesn't inherit the viewport's size from its anchors alone (`size = get_viewport_rect().size`,
deferred, is set explicitly in each screen's `setup()` to work around it).
