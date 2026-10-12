# 141. Worked example: the Player Selector and the Controls screen

**Question:** step 5 of the two-player roadmap (issue #72): make two-player play complete from the menus. That needs two things:

- somewhere to type the players' names: the original's Player Selector, issue #85. [Document 128](128-worked-example-how-the-original-unlocked-and-recorded-levels) answered what its Training / Tournament choice does; what the names are used for was still open.
- a screen to rebind both players' controls (issue #121). The bindings were traced in [document 137](137-worked-example-the-controls-keys-joysticks-and-the-config-program).

The Hall of Fame's Tournament table (#84, [document 133](133-worked-example-the-hall-of-fame)) is written since step 4 ([document 140](140-worked-example-the-two-player-rules)). Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

**Short answer:**

- **The names are used only by the Hall of Fame.** Name 1 must also be non-empty for the Level Selector to reopen by itself after a game.
- At start-up name 1 is the Windows user name and name 2 is empty. The name boxes take 40 characters, and the second box shows only for Tournament.
- Cancel puts everything back.
- After a game the Level Selector comes back without the Player Selector.
- The port puts the names in a **Register player** window on the level select. Its defaults are the side colours, a port choice. What a player types is saved.
- **Controls** in Settings is laid out like the original's configuration program, CONFIG.BIN.

## Step 1: every reader of the names

`absrange.py RFIRE.BIN 48adb0 48adfb` (every instruction whose operand falls in the two name buffers, `0x48adb0` and `0x48add9`) finds 21. They fall in six places:

| Where | What | Document |
|---|---|---|
| `0x4014b0`-`0x4015de` | the Hall of Fame record, `FUN_00401470` | 133 |
| `0x41a49c` | start-up: `FUN_00424d40(..., &struct)` | Step 2 |
| `0x420c79` | the New Game command: `FUN_00421ba0(..., &struct)` | Step 3 |
| `0x420d49`-`0x420d77` | Swap Sides | 136 |
| `0x421bf4`-`0x421d03` | `FUN_00421ba0` hands the struct to the dialogs (`FUN_00424c80`) | Step 3 |
| `0x4220f5`-`0x42211f` | after a game: best time, done mark, and a check of name 1 | Step 4 |

The dialog procedure `FUN_00425d00` reaches the struct through the pointer `DAT_0046a8ec`, which `FUN_00424c80` sets. **Nothing in the game itself reads a name:** no banner, panel or ribbon. The names are for the Hall of Fame.

## Step 2: the names at start-up

`FUN_00424d40` (`DecompileMany.java 0x00424d40`), called once from the start-up `FUN_0041a400`:

```c
for (i = 0; i < 0x99; i++) ((int *)st)[i] = 0;      // the whole struct cleared: name 2 is empty
...
size = 0x29;
WNetGetUserA(NULL, st, &size);                     // name 1 = the Windows user name
st[0x25b] = 1;                                     // the mode: Training
st[0x25a] = FUN_004280b0(1);                       // the current level: the highest one open (document 128)
```

*Translation:* the original never asked for a name before the first game. Name 1 is whoever is logged in to Windows, name 2 is empty, and the mode is Training. Nothing is read from the registry: the names are not saved (document 136).

## Step 3: the dialog, and the chain it is in

The dialog resource (`dlg.py RFIRE.BIN 2001`, a `DLGTEMPLATE` dump with `pefile`):

```
dialog (0, 0, 219, 82) 'Player Selector', MS Sans Serif 8
  BUTTON   0x3ea (41,8,47,10)    'Training'      (auto radio)
  BUTTON   0x3eb (101,8,54,10)   'Tournament'
  STATIC   0x3f5 (8,26,29,8)     'Brown:'
  EDIT     0x3e8 (41,23,170,12)
  STATIC   0x3f6 (8,43,29,8)     'Green:'
  EDIT     0x3e9 (41,41,170,12)
  BUTTON   1 '&OK', 2 '&Cancel', 9 '&Help'
```

Its procedure, `FUN_00425d00` (`DecompileMany.java 0x00425d00`), trimmed:

```c
case WM_INITDIALOG:
  CheckRadioButton(dlg, 0x3ea, 0x3eb, 0x3e9 + st[0x25b]);          // Training (1) or Tournament (2)
  show = (st[0x25b] == 2) ? SW_SHOW : SW_HIDE;
  ShowWindow(GetDlgItem(dlg, 0x3f6), show);                          // "Green:" ...
  ShowWindow(GetDlgItem(dlg, 0x3e9), show);                          // ... and its box: Tournament only
  SendDlgItemMessageA(dlg, 1000, EM_LIMITTEXT, 0x28, 0);             // 40 characters each
  SendDlgItemMessageA(dlg, 0x3e9, EM_LIMITTEXT, 0x28, 0);
  SetDlgItemTextA(dlg, 1000, st);  SetDlgItemTextA(dlg, 0x3e9, st + 0x29);
case WM_COMMAND:
  0x3ea / 0x3eb: show or hide the second box and its label;
  1 (OK):  st[0x25b] = Tournament checked ? 2 : 1;
           GetDlgItemTextA(dlg, 1000, st, 0x29);  GetDlgItemTextA(dlg, 0x3e9, st + 0x29, 0x29);
           if the mode changed: st[0x25a] = FUN_004280b0(mode), and its Active value is written (document 128);
           EndDialog(dlg, 1);
  2 (Cancel): EndDialog(dlg, 0);
  9 (Help):   WinHelpA(dlg, "RFire.hlp", HELP_CONTEXT, 0xce4);
```

It is opened by `FUN_00424c80` (`DecompileMany.java 0x00424c80`), which `FUN_00421ba0` calls with the struct:

```c
copy = *st;                                                        // 0x99 dwords kept
if (st->skip_selector == 0)                                        // +0x25c (0x48b00c)
  ok = DialogBoxParamA(inst, 2001, wnd, FUN_00425d00, 0) > 0;      // the Player Selector
if (st->skip_selector != 0 || ok)
  if (DialogBoxParamA(inst, 2002, wnd, FUN_00425490, 0) > 0)       // the Level Selector
    return 1;
*st = copy;                                                        // either Cancel: everything back
return 0;
```

*Translation:* New Game shows the Player Selector, then the Level Selector. A Cancel in **either** one puts the names and the mode back as they were.

## Step 4: after a game

The end of a game (`DisasmForce.java 0x4220d0 0x422150`):

```
004220e6  CALL 0x401470            ; the Hall of Fame (document 133)
004220fa  CALL 0x428340            ; the best time (document 128)
0042210e  CALL 0x427340            ; the done mark
00422116  TEST byte [0x48b010],1   ; the game was started from the nine levels
0042211f  CMP byte [0x48adb0],0    ; and name 1 is not empty
00422131  MOV dword [0x48b00c],1   ; skip the Player Selector
0042213b  PostMessage(wnd, WM_COMMAND, 0x3eb, 0)   ; New Game
```

*Translation:* after a game started from the Level Selector's nine levels, with a name 1, the original opens New Game again **without the Player Selector**. The next map is picked straight away. The menu's New Game is a different command, `0x401` ("New Game\tF2" in the menu resource; F2 in the accelerator table). Its case in the window procedure `FUN_0041fe50` clears the flag and falls into `0x3eb`:

```c
case 0x401: if (DAT_00448d08 != 0) return 0;  st->skip_selector = 0;   // the menu / F2: ask for the players
case 0x3eb: if (DAT_00448d08 == 0 && DAT_00449500 == 2) { FUN_00421ba0(inst, wnd);  st->skip_selector = 0; }
```

So choosing New Game always asks for the players, and only the posted `0x3eb` skips them.

## Step 5: the configuration program's lists

CONFIG.BIN's two dialogs, 129 "Configuration - 1 Player" and 130 "Configuration - 2 Player" (document 137), dumped the same way, have these parts:

- **Headings:** ACTION, KEY, JOYSTICK in dialog 129. Dialog 130 has PLAYER 1 / PLAYER 2 over KEY, JOY pairs.
- **Rows:** Forward, Reverse, Right, Left, Bank Left, Bank Right, Fire Down, Fire Straight, Switch Guns.
- **Buttons:** OK, Help, Default, Cancel, plus `Install Joystick...`.

The joystick combo boxes are filled from the dialog's initial data (`RT_DLGINIT`, `CB_ADDSTRING` records). Each gets `*NONE*`, then per joystick its stick `Up`, `Down`, `Right`, `Left`, `Button A`-`D` and `POV Up`, `Left`, `Right`, `Down` (" 1 Up" ... " 2POV Down").

**From a list entry to a code.** The dialog's set-up and its OK put the block's halfwords straight into the boxes and back (a capstone dump of `CONFIG.BIN` `0x403360`-`0x403a90`):

```
0040336d  MOV AX, word [0x4251fe]      ; a halfword of the block (0x425198 + 2 * 51: two-player player 1's joystick Forward)
0040337a  PUSH 0x14e                   ; CB_SETCURSEL: that number is the box's selected row
...
004038f8  PUSH 0x147                   ; CB_GETCURSEL on OK
00403900  MOV word [0x4251fe], AX      ; the selected row back into the block
```

So the code is the row number. The rows are not in the order they were added: every joystick box has the style `0x50210102`, which includes `CBS_SORT` (`0x100`), so Windows sorts them. Sorted, the list is

| Row | Entry | | Row | Entry |
|---|---|---|---|---|
| 0 | 1 Down | | 8 | 1POV Down |
| 1 | 1 Left | | 9 | 1POV Left |
| 2 | 1 Right | | 10 | 1POV Right |
| 3 | 1 Up | | 11 | 1POV Up |
| 4-7 | 1Button A-D | | 12-23 | the same for joystick 2 |
| | | | 24 | \*NONE\* |

which is exactly document 137's codes: 0 stick back, 1 left, 2 right, 3 forward, 4-7 buttons 1-4, 8-11 the hat down, left, right, up, then joystick 2. `*NONE*` is 24, which the game's reader `FUN_0041cb00` rejects (codes above 23 read nothing). **The port's names by code are therefore the original's own mapping.** Nothing changes: the port stores "no joystick input" as no `joy:` entry rather than as 24.

## Applied in the port

**The names** (`GameSettings`, engine). A name nobody has typed is the pack's default. A typed one wins, and only a typed one is saved (`user://settings.cfg`, `[players]`):

```gdscript
static func use_default_names(names: Array) -> void:
	for i in mini(names.size(), 2):
		if not names_typed[i]:
			if i == 0:
				player_name_1 = String(names[i])
			else:
				player_name_2 = String(names[i])
```

`GameFlow` applies the pack's defaults at start. The Hall of Fame keeps the traced rule that an empty name records nothing (`HighScores.record_win` / `record_match`).

**The Register player window** (`LevelSelectScreen`). It sits under the level preview, with a row per player: a label and a 40-character name box. On the Multiplayer list both rows are always there, so the window keeps its size (user, 2026-10-12). With vs AI the second box is greyed, because the computer plays that side. Each row also has its player's **colour**, the side they play. Picking one player's colour gives the other player the other side. What a player types is the name at once:

```gdscript
var e := LineEdit.new()
e.max_length = int(players_window.get("max_length", 40))
e.text = GameSettings.player_name(i)
e.text_changed.connect(func(t: String): GameSettings.set_player_name(i, t))
...
if players == 2:
	var c := OptionButton.new()   # the sides' names: Brown, Green
	...
	c.item_selected.connect(func(k: int): _pick_side(k if i == 0 else 1 - k))
```

The colour is `GameSettings.player_side`, saved. `GameFlow` hands it to the level (`TerrainView3D.player_side` → `MatchController.first_side`): player 1 starts at that side's spawn point, and player 2, or the computer opponent with vs AI, at the other. Views, columns and controls stay by player: player 1 is still the left half and the WASD keys. A win is a side, so `GameFlow` turns it back into a player (`MatchController.player_of_side`) before counting it in the Tournament table. The **Opponent** choice (vs AI / vs Human) moved to the top of the Level Selector window.

The window's title, labels, side names and default names come from the pack, so the engine names no game. They live in `ui/menus.json` under `"players"` (`MenuDef.players`). The engine's own are "Register player", "Player 1:" / "Player 2:", the column headings "Name" / "Colour" and the sides "Side 1" / "Side 2". Return Fire's pack (`tools/data/ui_menus.json`) declares the sides Brown and Green, the original's field labels, with the same default names. A name nobody typed is the name of its player's side, so if player 1 picks Green the defaults read Green / Brown. The title is "Register player", with "Name" and "Colour" over the columns (user, 2026-10-12), not the original's "Player Selector": the window takes names and colours, and the choice of game is the list.

**Port choices:**

- **Training / Tournament:** the original's two radios are the Campaign and Multiplayer lists.
- **Colours:** each player picks a side (user, 2026-10-12). The original's player 1 is always Brown (document 134), which is why its fields were labelled by colour.
- **Default names:** the side colours (user, 2026-10-12), where the original used the Windows user name and an empty name 2. Typed names are saved.
- **Cancel:** the names are not put back on Cancel.

**The Controls screen** (`ControlsScreen`, engine; Settings → Controls in the engine's default menus). It is one window with a radio per page: 1 Player (`one_player`) and 2 Player (`two_player_1`, `two_player_2` side by side). Each control row has, per set:

- **a key box**, showing the control's key;
- **a joystick box**, showing its joystick input, or None.

**One player uses keys and pad together, as in the original** (which ORs a set's key and joystick input, `FUN_0041b890`, document 137). **In a two-player game each player picks one device** (user, 2026-10-12; a port choice). On the 2 Player page each set's KEY and JOY headings are a radio pair. The other column is greyed, and in a game only that column's bindings are read (`GameSettings.control_device`, `[control_devices]` in `user://settings.cfg`; keyboard unless the player picks the gamepad). Swap Sides trades it with the set. `PlayerControls._down` skips the other device's bindings:

```gdscript
func _down(names: Array) -> bool:
	for name in names:
		var n := String(name)
		var joy := n.begins_with("joy:")
		if device != "both" and joy != (device == "pad"):   # a two-player set reads only its player's device
			continue
		...
```

`for_player` gives the one-player set `"both"` (`PlayerControls.picks_device`).

Click a box and press what you want (user, 2026-10-12; CONFIG.BIN had a hotkey box and a drop-down list). A key box takes a key, and a joystick box takes a pad input. Escape gives up; Backspace or Delete clears the box. A pad input is one of the original's 24 (`PlayerControls.joy_code`, the reverse of `joy_input_down`):

```gdscript
static func joy_code(event: InputEvent, pads: Array) -> int:
	var stick := pads.find(event.device) if event is InputEventJoypadButton or event is InputEventJoypadMotion else -1
	if stick < 0 or stick > 1:
		return -1
	if event is InputEventJoypadButton:
		if not event.pressed:
			return -1
		if event.button_index >= 0 and event.button_index <= 3:
			return stick * 12 + 4 + event.button_index      # buttons 1-4
		var hat := HAT_BUTTONS.find(event.button_index)
		return stick * 12 + 8 + hat if hat >= 0 else -1    # the d-pad is the hat
	if absf(event.axis_value) <= STICK_THRESHOLD:
		return -1
	match event.axis:
		JOY_AXIS_LEFT_Y:
			return stick * 12 + (0 if event.axis_value > 0.0 else 3)
		JOY_AXIS_LEFT_X:
			return stick * 12 + (2 if event.axis_value > 0.0 else 1)
	return -1
```

So it takes buttons 1-4, the d-pad, and the left stick past the threshold, on the first two pads. Anything else (a fifth button, the right stick, a third pad) has no code in the original, and the box keeps waiting.

A key bound twice on a page is named under the rows. Both players share one keyboard, so the 2 Player page checks across both sets that are played on the keyboard. **Default** puts the page back to the pack's sets and the keyboard, **OK** keeps the edits and **Cancel** forgets them:

```gdscript
func apply() -> void:
	for s in edits:
		var pack_set := PlayerControls.pack_set(_pack, String(s))
		GameSettings.set_control_set(String(s), null if edits[s] == pack_set else edits[s])
	closed.emit()
```

The game reads the player's own set first (`GameSettings.control_sets`, `[controls]` in `user://settings.cfg`), then the pack's, then the engine's:

```gdscript
static func for_player(pack: Pack, players: int, player: int) -> PlayerControls:
	var name := set_for(players, player)
	var c := PlayerControls.new()
	c.set_bindings(GameSettings.control_sets.get(name, pack_set(pack, name)))
	return c
```

The screen's rows, pages, headings and joystick names are the pack's `input/controls.json` `"editor"` (`Pack.controls_editor`). The engine's are generic ("Up:", "Button A:", "Pad 1 Button 1"). Return Fire's pack (`tools/data/input_controls.json`) declares CONFIG.BIN's: "Configuration", Forward ... Switch Guns, ACTION / KEY / JOYSTICK, PLAYER 1 / PLAYER 2, `*NONE*` and " 1 Up" ... " 2POV Down". The Win95 skin draws the key boxes as sunken fields like the original's hotkey controls, and gained a sunken edit box (`LineEdit`).

The Settings screen now always lists **Controls** above the game's own entries.

**The menus with a gamepad** (user, 2026-10-12). Godot's focus moves already follow the d-pad and left stick, because they are in `ui_up` / `ui_down` / `ui_left` / `ui_right`. `GameFlow` adds a pad's A to `ui_accept` and B to `ui_cancel`. In a game the actions' pad events are ignored, so a pad still drives a vehicle only through its `joy:` codes:

```gdscript
static func add_pad_to_ui() -> void:
	for pair in [["ui_accept", JOY_BUTTON_A], ["ui_cancel", JOY_BUTTON_B]]:
		... unless the action has it: InputMap.action_add_event(pair[0], a JoypadButton on any device)
```

So A presses the focused button, picks a list row or toggles a radio, and B is Back. Any screen may name a `"back"` screen in its menu data, which Back (Escape or B) shows. The engine's Settings goes back to the main menu and Mission failed to the level list; on Controls, Back is Cancel. Other pad inputs:

- **The title** begins on A or Start.
- **The match's end prompt and the story scenes** continue on A or Start.
- **Every screen** opens with something focused.
- **On the level select,** right from the list reaches the name boxes.
- **Rows of radio buttons** (vs AI / vs Human, the Controls pages, KEY / JOY) are linked left and right (`UiSkin.link_row`). Godot's own search goes by distance, and left from vs Human reached the Difficulty choice below.
- **A held direction repeats** (`GameFlow._process`). A d-pad or stick sends one event when pushed and none while it stays, so a list only moved while the stick moved. After 0.4 s a held direction is sent again every 0.1 s, as a held arrow key repeats, and it stops while a Controls box waits for a press.
- **While a Controls box waits,** Start gives up and Back clears it. Both have no joystick code; every other button binds.

**Found while testing: the d-pad turned the Tank as well as its turret.** The one-player set binds turning to the input actions `ui_left` / `ui_right` (the port's arrow keys) and Bank Left / Right to the hat (`joy:9` / `joy:10`, the original's default). Godot's `ui_*` actions also carry the d-pad, so one d-pad press set both bits. A pad reaches a binding set only through its `joy:` codes, as in the original, so an action binding now counts only its keys (`PlayerControls._action_down`, in the engine):

```gdscript
static func _action_down(action: String) -> bool:
	if not Input.is_action_pressed(action):
		return false
	var by_pad := false
	for e in InputMap.action_get_events(action):
		if e is InputEventKey:
			if (e.keycode != KEY_NONE and Input.is_key_pressed(e.keycode)) or (e.physical_keycode != KEY_NONE and Input.is_physical_key_pressed(e.physical_keycode)):
				return true
		elif e is InputEventJoypadButton or e is InputEventJoypadMotion:
			... by_pad = true when one of the action's pad inputs is held
	return not by_pad   # pressed with no key and no pad: a script's Input.action_press, which counts
```

`tests/player_controls_check.gd` checks that a d-pad press leaves the turn bit clear, that a script's `action_press` still sets it, and that a set played on the gamepad reads no keys.

Checks:

- the engine's `tests/front_end_players_check.gd` (41 checks):
  - names: the defaults, a typed name winning and being saved alone;
  - the window: one name for Campaign; two for Multiplayer, the second greyed for vs AI; the colours, the untyped names following them, and the opponent choice at the top;
  - the editor: binding a key, Escape, the double-key warning, the device radios greying a column, binding pad buttons, the d-pad and the stick (inputs without a code are not taken, a box takes only its own kind), Delete, Default, OK, Cancel, and the game reading the edited set and device.
- the engine's `tests/menu_pad_check.gd`: the front end driven by pad presses (A on the title, the d-pad, A, B back, Controls' B as Cancel, Start and Back while a box waits).
- `tests/game_flow_settings_check.gd`, updated for the Controls item.
- Screenshots on the original pack at 1280 x 960: the Multiplayer and Campaign lists with the window, and both Controls pages.

## Step 6: Help

`WinHelpA` (import `0x48e750`) is called four times, always with the game's help file `RFire.hlp` (`0x449574`; `RFIRE.HLP` and its contents file `RFIRE.CNT` are in the install):

| Call | From | Command | Context |
|---|---|---|---|
| `0x42029a` | the Help menu's **Help Topics** (`0x3f2`, Alt+F1) | `HELP_FINDER` (0xb) | the contents |
| `0x422d2d` | the **Configuration** dialog's Help (resource 103, procedure `0x422920`) | `HELP_CONTEXT` | `0xcc6` |
| `0x425b5b` | the **Level Selector**'s Help (2002, `FUN_00425490`) | `HELP_CONTEXT` | `0xcda` |
| `0x4260cb` | the **Player Selector**'s Help (2001, `FUN_00425d00`) | `HELP_CONTEXT` | `0xce4` |

The help file maps a context number to a topic in its `|CTXOMAP` file, and names the topics in `|TTLBTREE`. A small WinHelp reader (the internal directory B+ tree, then those two files) gives:

```
CTXOMAP  0xcda -> 0x8392   Level Selection Screen
         0xce4 -> 0x8000   Player Selection Screen
         0xcc6 -> 0x20190  Configuration Screen
         0x20081, 0x20082, 0x20066 -> 0x20190   Configuration Screen   (CONFIG.BIN's dialogs 129 / 130 and its main window: MFC's 0x20000 + the resource id)
         0xcbc -> Return Fire Installation, 0xcd0 -> AutoRun Screen, 0xcb2 -> AutoRun Change Folder, 0xcee -> Your Mission
```

*Translation:* each dialog's Help opens its own page of the manual: the Player Selector opens "Player Selection Screen", the Level Selector "Level Selection Screen", and the Configuration dialog and CONFIG.BIN's key dialogs both "Configuration Screen". Help Topics opens the contents, `RFIRE.CNT`. That has 25 topics in four books: Getting Started, Playing The Game (Your Mission, Controls, The Bunker ...), Vehicles (one page per vehicle, Vehicle Summary, Damage Control) and General (The Art of Warfare, Configuration Screen, Warranty, Credits), plus an AutoRun book. The menu's other two items are System Info (`0x3f3`, Shift+F1) and About (`0x3f4`, Ctrl+F1). **Nothing of this is built:** the pages are text and pictures in WinHelp's compressed format (`|TOPIC`, `|PhrIndex` / `|PhrImage`, the `|bm` pictures), so showing them would need an extractor first.

## Not done

- Help (Step 6): traced, not built. CONFIG.BIN's `Install Joystick...` (it opens Windows' joystick control panel) is not wanted.
- Reopening the level select by itself after a game: the port's flow already returns to it (the user's flow diagram, PORTING_PLAN 2.8).
- The name 1 check before that reopening: the port's flow does not need it.

**Next:** back to the [issues list](https://github.com/alexdia25/openfire/issues).
