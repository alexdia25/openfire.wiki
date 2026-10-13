# 137. Worked example: the controls, the keys, the joysticks and the Config program

**Question:** issue [#121](https://github.com/alexdia25/openfire/issues/121) wants rebindable controls for both players, keyboard or gamepad each. Before building it: where does the original keep its bindings, what are the defaults for each player, what does each control do, and how does a player pick keyboard or joystick? Documents [113](113-worked-example-the-originals-computer-opponents), [132](132-worked-example-the-debug-screen-behind-the-zoom-toggle) and [136](136-worked-example-swap-sides) traced the input word and the key table; this finishes the job. Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## The answer in one paragraph

**The bindings are one 132-byte registry value that a separate program, `CONFIG.BIN`, edits and `RFIRE.BIN` reads.** The game has no binding screen of its own. The value holds six sets of eleven halfwords: three keyboard sets and three joystick sets (one-player, two-player player 1, two-player player 2). Each set binds nine controls (Forward, Reverse, Left, Right, Bank Left, Bank Right and three fire buttons) to a keyboard key (key sets) or to one joystick input (joystick sets); two more slots in every set are never bound. **There is no choice of device: a player's keyboard keys and joystick are both live all the time and their buttons are ORed into one input word.** Player 1 defaults to W A S D, Q E, H J K; player 2 defaults to the numeric keypad. In a two-player game the default joystick of player 1 is joystick 0 and of player 2 is joystick 1.

## Step 1: where the bindings live

`FUN_0041c810(block)` (`DecompileMany.java 0x0041c810 0x0041c811`) is the loader:

```c
LoadStringA(inst, 0x138f, key, 200);   // "Software\Silent Software, Inc.\Return Fire\1.0"
RegCreateKeyExA(HKCU, key, ..., &k1, &disposition);
LoadStringA(inst, 0x1391, key, 200);   // "Configuration"
RegCreateKeyExA(k1, key, ..., &k2, &disposition);
LoadStringA(inst, 0x1392, key, 200);   // "Keyboard and Joystick"
if (disposition == 1) RegSetValueExA(k2, key, 0, REG_BINARY, block, 0x84);   // new key: write the defaults first
size = 0x84;
if (RegQueryValueExA(k2, key, 0, &type, block, &size) != 0) { /* missing: keep the defaults */ }
```

The strings come from `RT_STRING` (`tools/rf_strings.py`). So the value is `HKCU\Software\Silent Software, Inc.\Return Fire\1.0\Configuration\Keyboard and Joystick`, `0x84` bytes = **66 halfwords**. It is read at the start of every game: `FUN_0041c630` (keys, sets `DAT_00480ed8 = 1`) and `FUN_0041c2e0` (joysticks, also asks Windows which are plugged in) both call the loader, then copy the halfwords into the per-player table.

**`CONFIG.BIN` is the editor.** It is the program behind the AutoRun front end's `&Config` button (document 132's addendum). Its dialogs 129 (one player) and 130 (two players) hold, per player, nine hotkey controls (`msctls_hotkey32`, ids 1047-1055 for player 1 and 1056-1064 for player 2) and nine joystick combo boxes (1066-1074, 1075-1083), with rows labelled by ids 1084-1092: **Forward, Reverse, Right, Left, Bank Left, Bank Right, Fire Down, Fire Straight, Switch Guns**. Buttons: OK, Cancel, Default, Help and `Install Joystick...` (which sends the player to the Windows control panel). A VEHICLE radio group (Helicopter, Tank, ASV, Jeep) picks which vehicle's controls the picture beside the dialog shows; it does not store anything per vehicle (the block has no room for that). The hotkey ids are bound to the dialog object's members at `0x4028d6`-`0x402a08` and `0x406ce4`-`0x406d74` (`push 0x41f` ... `push 0x417`, ids 1055 down to 1047), and the code at `0x403100`-`0x40335a` fills each member from the block's halfword.

## Step 2: the layout of the 66 halfwords

Six sets of **eleven** halfwords. Within a set, slot `k` feeds one bit of the input word (`FUN_0041bce0` for keys, `FUN_0041b890` for joysticks) and one dialog row:

| `k` | Table offset (`0x480db0 + p * 0x94 +`) keys / joystick | Input bit | Dialog row | Meaning |
|---|---|---|---|---|
| 0 | `+0x2c` / `+0x58` | `0x8000000` (A) | **Fire Down** | first fire button |
| 1 | `+0x30` / `+0x5c` | `0x4000000` (B) | **Fire Straight** | second fire button |
| 2 | `+0x34` / `+0x60` | `0x2000000` (C) | **Switch Guns** | third button |
| 3 | `+0x38` / `+0x64` | `0x200000` | **Bank Left** | turret left, Heli strafe left |
| 4 | `+0x3c` / `+0x68` | `0x400000` | **Bank Right** | turret right, Heli strafe right |
| 5 | `+0x40` / `+0x6c` | `0x1000000` | none | never bound (document 132) |
| 6 | `+0x44` / `+0x70` | `0x800000` | none | never bound |
| 7 | `+0x48` / `+0x74` | `0x40000000` | **Forward** | up |
| 8 | `+0x4c` / `+0x78` | `0x80000000` | **Reverse** | down |
| 9 | `+0x50` / `+0x7c` | `0x10000000` | **Left** | left |
| 10 | `+0x54` / `+0x80` | `0x20000000` | **Right** | right |

The halfword index in the block is `set * 11 + k`: keys one-player `0-10`, keys two-player player 1 `11-21`, keys two-player player 2 `22-32`, joystick one-player `33-43`, joystick two-player player 1 `44-54`, joystick two-player player 2 `55-65`. `FUN_0041c630` copies the keys: with one player (`DAT_00442fbc == 1`) the table's player 0 gets halfwords `0-10`, with two it gets `11-21`; player 1 always gets `22-32`. `FUN_0041c2e0` does the same for the joysticks (`33-43` / `44-54` / `55-65`).

The row-to-slot link was read from `CONFIG.BIN` (a capstone dump of `0x403090-0x403360`): the Forward row (id 1047) is filled from halfword 18 (`0x4251bc` = `0x425198 + 2 * 18`, the block's address in `CONFIG.BIN`), Reverse (1048) from 19, Right (1049) from 21, Left (1050) from 20, Bank Left (1051) from 14, Bank Right (1052) from 15, Fire Down (1053) from 11, Fire Straight (1054) from 12 and Switch Guns (1055) from 13: those are `k` = 7, 8, 10, 9, 3, 4, 0, 1, 2 of the two-player player-1 set, as in the table.

## Step 3: the defaults

`CONFIG.BIN` writes them in `0x401050` (one player) and `0x4010d0` (the two two-player sets); `RFIRE.BIN` has the same in `FUN_0041c990` (keys) and `FUN_0041ca40` (joysticks), used when the registry key is new. The values are Windows virtual-key codes:

```c
// FUN_0041c990, trimmed: the halfword index and the virtual key
[0]=0x48 H  [1]=0x4a J  [2]=0x4b K  [3]=0x51 Q  [4]=0x45 E  [7]=0x57 W  [8]=0x53 S  [9]=0x41 A  [10]=0x44 D     // one player
[11]=0x48   [12]=0x4a   [13]=0x4b   [14]=0x51   [15]=0x45   [18]=0x57   [19]=0x53   [20]=0x41   [21]=0x44        // two players, player 1
[22]=0x6d   [23]=0x6b   [24]=0x0d   [25]=0x67   [26]=0x69   [29]=0x68   [30]=0x65   [31]=0x64   [32]=0x66        // two players, player 2
```

| Control | Player 1 (one or two players) | Player 2 |
|---|---|---|
| Forward / Reverse / Left / Right | **W / S / A / D** | keypad **8 / 5 / 4 / 6** |
| Bank Left / Bank Right | **Q / E** | keypad **7 / 9** |
| Fire Down / Fire Straight / Switch Guns | **H / J / K** | keypad **- / + / Enter** |

`0x6d` is the keypad minus (VK_SUBTRACT), `0x6b` plus, `0x0d` Enter (either Enter key). **The keypad keys work with Num Lock on or off:** `FUN_0041bce0` first remaps the keypad digit codes `0x60-0x69` to the navigation keys they become with Num Lock off (`0x60 -> 0x2d` Insert, `0x61 -> 0x23` End, `0x62 -> 0x28` Down, `0x63 -> 0x22` Page Down, `0x64 -> 0x25` Left, `0x65 -> 0xc` Clear, `0x66 -> 0x27` Right, `0x67 -> 0x24` Home, `0x68 -> 0x26` Up, `0x69 -> 0x21` Page Up) when the toggle bit of `DAT_00480ff0` is clear (that address is the `GetKeyboardState` array `0x480f60` entry `0x90`, Num Lock; read from the index, not from a name). The unbound slots (`k` = 5, 6 of each set) are never set by the defaults.

Joystick defaults (`FUN_0041ca40`; the value is a **joystick input code**, Step 4):

| Control | One player | Two players, player 1 | Two players, player 2 |
|---|---|---|---|
| Fire Down / Fire Straight / Switch Guns | 4 / 5 / 6 | 4 / 5 / 6 | `0x10 / 0x11 / 0x12` |
| Bank Left / Bank Right | 9 / 10 | 9 / 10 | `0x15 / 0x16` |
| Forward / Reverse / Left / Right | 3 / 0 / 1 / 2 | 3 / 0 / 1 / 2 | `0xf / 0xc / 0xd / 0xe` |

*In the port* (built in [document 138](138-worked-example-input-per-player)) the defaults are the pack's
`input/controls.json`, written by both importers. `PlayerControls.DEFAULTS` holds the same sets for a pack without
one. The two-player sets are these keys; the one-player set's keys are a port choice:

```gdscript
# game/player_controls.gd
const DEFAULTS := {
	"one_player": {"up": ["ui_up", "joy:3"], "down": ["ui_down", "joy:0"], "left": ["ui_left", "joy:1"], "right": ["ui_right", "joy:2"],
		"a": ["ui_accept", "joy:4"], "b": ["Z", "joy:5"], "c": ["X", "joy:6"], "l": ["Q", "joy:9"], "r": ["E", "joy:10"]},
	"two_player_1": {"up": ["W", "joy:3"], "down": ["S", "joy:0"], "left": ["A", "joy:1"], "right": ["D", "joy:2"],
		"a": ["H", "joy:4"], "b": ["J", "joy:5"], "c": ["K", "joy:6"], "l": ["Q", "joy:9"], "r": ["E", "joy:10"]},
	"two_player_2": {"up": ["Kp 8", "joy:15"], "down": ["Kp 5", "joy:12"], "left": ["Kp 4", "joy:13"], "right": ["Kp 6", "joy:14"],
		"a": ["Kp Subtract", "joy:16"], "b": ["Kp Add", "joy:17"], "c": ["Kp Enter", "Enter", "joy:18"], "l": ["Kp 7", "joy:21"], "r": ["Kp 9", "joy:22"]},
}
```

## Step 4: what a joystick binding can be

`FUN_0041cb00(code)` (`DecompileMany.java 0x0041cb00 0x0041cb01`) answers "is this joystick input pressed?" for 24 codes, so each joystick slot can name an input of **either** joystick:

| Joystick 0 | Joystick 1 | Meaning |
|---|---|---|
| `0, 1, 2, 3` | `0xc, 0xd, 0xe, 0xf` | the stick: back (Y high), left (X low), right (X high), forward (Y low), each once past a quarter of the axis range from its end (`DAT_00480e34..e40` and `0x480ec8..ed4`: `min + range / 4`, `max - range / 4`) |
| `4, 5, 6, 7` | `0x10-0x13` | buttons 1-4, only if the device reports that many buttons (`joyGetDevCaps`) |
| `8, 9, 10, 11` | `0x14-0x17` | the hat (point-of-view): 18000 (down), 27000 (left), 9000 (right), 0 (up), only on a device that reports one (`caps & 0x30`) |

Everything is digital: a stick past the threshold is a pressed direction. Which joystick a player uses is **not fixed by the player number: it is whatever codes the player's set holds** (the defaults give player 1 joystick 0 and player 2 joystick 1). `FUN_0041c2e0` asks Windows once per game start (`joyGetDevCapsA(0 and 1)`, then `joyGetPosEx`): a joystick that fails either is marked absent (`DAT_00480ee0` / `ee4` = 0), and `FUN_0041b890` skips an absent device, so a game with no pad just sees no joystick bits. Nothing watches for a pad plugged in later.

*In the port* `FUN_0041cb00` is `PlayerControls.joy_input_down`. Joystick n is the n-th connected Godot joypad, its
buttons 1-4 Godot's buttons 0-3 and its hat Godot's d-pad, and pads are looked up every frame rather than once a
game (port choices, in the class's header):

```gdscript
# game/player_controls.gd
## A stick direction counts once past a quarter of the axis range from its end (FUN_0041cb00: min + range / 4, max - range / 4).
const STICK_THRESHOLD := 0.5
const HAT_BUTTONS := [JOY_BUTTON_DPAD_DOWN, JOY_BUTTON_DPAD_LEFT, JOY_BUTTON_DPAD_RIGHT, JOY_BUTTON_DPAD_UP]

static func joy_input_down(code: int) -> bool:
	if code < 0 or code > 23:
		return false
	var pads := Input.get_connected_joypads()
	var stick := code / 12                         # 0-11 joystick 0, 12-23 joystick 1
	if stick >= pads.size():
		return false                               # absent: no joystick bits
	var dev: int = pads[stick]
	var k := code % 12
	match k:
		0: return Input.get_joy_axis(dev, JOY_AXIS_LEFT_Y) > STICK_THRESHOLD    # back
		1: return Input.get_joy_axis(dev, JOY_AXIS_LEFT_X) < -STICK_THRESHOLD   # left
		2: return Input.get_joy_axis(dev, JOY_AXIS_LEFT_X) > STICK_THRESHOLD    # right
		3: return Input.get_joy_axis(dev, JOY_AXIS_LEFT_Y) < -STICK_THRESHOLD   # forward
		4, 5, 6, 7: return Input.is_joy_button_pressed(dev, k - 4)              # buttons 1-4
		_: return Input.is_joy_button_pressed(dev, HAT_BUTTONS[k - 8])          # the hat
```

## Step 5: keyboard and joystick are ORed, there is no device choice

`FUN_0041b890(joysticks, state, player)` builds the word (the swap at its start is document 136):

```
0041b8b2  CMP byte ptr [0x00448d04],0x0 ; JZ ; XOR EDI,0x1            ; Swap Sides: the other player's set
0041b8c0  CMP dword ptr [0x00480ed8],ESI ; JZ 0x41b911                  ; "keyboard on"
          ...  GetKeyboardState(0x480f60)  ->  FUN_0041bce0(table + EDI * 0x94)  ->  ESI = the key bits
0041b918  CMP dword ptr [EDI*4 + 0x480ee0],0 ; JZ 0x41ba4d             ; a joystick is present for this set
          ...  joyGetPosEx  ->  EBX = the joystick bits (FUN_0041cb00 per slot)   ;  OR ESI,EBX
```

`ESI |= EBX` at `0x41ba4b`: **a key press and a joystick press both set the same bit.** Then for the two direction pairs (`0x30000000` left/right, `0xc0000000` up/down) it also sets the analog bytes (`OR ESI,0xff` / `0xff00`) so the digital word also reads as a full stick deflection. Nothing in the dialogs or the code selects "keyboard" or "joystick" for a player.

*In the port* `FUN_0041b890` is `PlayerControls.read_word`. A control's bit is set when any of its bindings is
down, key or joystick:

```gdscript
# game/player_controls.gd
func read_word() -> int:
	var w := 0
	for control in bindings:
		var bit: int = InputWord.CONTROLS.get(control, 0)
		if bit != 0 and _down(bindings[control]):
			w |= bit                                   # ESI |= EBX: either device sets the same bit
	return w

func _down(names: Array) -> bool:
	for name in names:
		var n := String(name)
		var joy := n.begins_with("joy:")
		if device != "both" and joy != (device == "pad"):   # a two-player set reads only its player's device (a port choice: the original ORs both)
			continue
		if joy:
			if joy_input_down(int(n.substr(4))):
				return true
		elif InputMap.has_action(n):
			if _action_down(n):
				return true
		elif _keys.has(n) and (Input.is_key_pressed(_keys[n]) or Input.is_physical_key_pressed(_keys[n])):
			return true
	return false
```

A one-player game ORs both devices as the original does. In a two-player game each player picks one device: a
choice the user made for the port (2026-10-12), not the original's rule.

## Step 6: what the three fire buttons do, per vehicle

Each vehicle record has three button handlers at `+0x17c`, `+0x180`, `+0x184` (document 60), run for the press bits of A, B and C. `DumpDwords.java` at `record + 0x17c` for the four records (`0x4456b8 + type * 0x2e8`):

| Vehicle | A (`+0x17c`) | B (`+0x180`) | C (`+0x184`) |
|---|---|---|---|
| Tank | `0x40d240`, slot 0: the shell, level | `0x40d240`, slot -1: raises the gun and fires 40 degrees up (document 64) | none |
| Jeep | `0x40df00`: the lobbed missile (document 61) | `0x40dfe0`: swim mode on / off (document 117) | `0x40e070`: grab / drop the flag (document 57) |
| MSV | `0x40d520`: rockets | `0x40d520`: rockets | `0x40d820`: the mine layer, two players only (document 75) |
| Heli | `0x40e600`: guns **toed in and depressed 39.4 degrees** (document 63) | `0x40e600`: guns **level** | `0x40e7a0`: switch weapon (document 63) |

So the dialog's rows are named for the Heli: **Fire Down** is the first button, **Fire Straight** the second, **Switch Guns** the third. Any of the three also docks a vehicle standing on its pad (document 77). Bank Left / Bank Right are the `0x4000` / `0x8000` inputs: the Tank's turret and the Heli's strafe (documents 63, 64). The Tank's recentre input (`0x1000`) has no slot of its own (document 64: any of the three that is not exactly left or right).

## Step 7: the per-vehicle decode setting is always 0

The word is turned into the vehicle's flags by one of two decoders, chosen per player and per vehicle slot by `FUN_0042d1a0`: `setting = DAT_0048c930[player * 0xd0 + slot]` (the byte at `+0xb0 + slot` of the player struct `0x48c880 + p * 0xd0`), the decoder `[0x44baa8 + (slot * 3 + setting) * 4]` (setting 0 and 2 digital `0x42ce40`, setting 1 absolute-heading `0x42cf30`, document 113). The player struct is initialised from five dwords at `0x443010` (player 0) and `0x443024` (player 1), copied to `+0xac` (document 134). The dump:

```
00443010  00000000   -> +0xac
00443014  00000000   -> +0xb0   the setting bytes for slots 0-3: all 0
00443018  00000000   -> +0xb4
0044301c  01020302   -> +0xb8   the vehicle stock per type (2, 3, 2, 1 here; document 73)
00443020  0000001e   -> +0xbc   the mine reserve, 30 (document 135)
```

(`0x01020302` is the vehicle stock, `+0xb8`, which `0x40b82e` reads as `[player + slot + 0xb8]`; an earlier reading of it as the decode setting was wrong.) `FindDispOps.java 0x401000 0x440000 "0x48c93"` finds readers only (`0x40b282`, `0x40b2ea`, `0x40b5e6`, `0x40b650` read the stock at `+0xb9`, `0x40f311` at `+0xb8`, `0x42d1b9` the setting), and the stores to `+0xb0` that exist (`0x416cd3`, `0x421b70`, `0x42d0ed`) belong to other structs (a camera, a window rectangle, the state block). So **every player's setting is 0 and nothing changes it: the retail PC game always uses the digital decoder, for every vehicle, and `CONFIG.BIN` only ever writes the 132-byte block.** The absolute-heading decoder (`0x42cf30`, the analog stick) is never selected; a pad's stick is read through the thresholds of Step 4, not as an analog heading.

## Step 8: what this means for the port and for #121

- **Binding sets:** per player, **two** sets: one for a one-player game and one for a two-player game, since the original keeps them separate (player 1 in a two-player game is a different set from the one-player one, even though the defaults agree). The nine controls are the model; the two never-bound slots can be dropped.
- **Each control holds two bindings** (a key and a joystick input), both live, ORed. A pack declares defaults; the player edits them.
- **Defaults:** player 1 `W A S D`, `Q E`, `H J K`; player 2 keypad `8 5 4 6`, `7 9`, `- + Enter`, and the joystick codes above. The port's current keys (arrows, Space, `Z`, `Q E R`, `M`, `F`, `B`, `X`, `V`) are **port choices**, and so are its separate keys for swim, mine, flag and Heli weapon: the original has only the three buttons, and each vehicle's buttons do those jobs (Step 6). The port also binds a recentre key (`R`) that the original does not have.
- **Swap Sides** ([document 136](136-worked-example-swap-sides)) swaps which set a player reads, joystick presence included.
- The binding editor itself is the port's own (the original's is a separate program). Its model is `CONFIG.BIN`'s dialog: a row per control, a key box and a joystick box per player, `Default`, `OK`, `Cancel`.

## Applied in the port

**Since built** ([document 138](138-worked-example-input-per-player), issue #113; the port code is quoted under
Steps 3-5 above). The pack file below kept its name, but its shape changed: the controls are the input word's names
(`a`, `b`, `c`, `l`, `r`, `up` ...), and each control lists its key and joystick bindings together. The plan as
first written:

> Nothing is built; issue [#121](https://github.com/alexdia25/openfire/issues/121) is the work. The data it should read, as a pack file (`input/controls.json`; the shape is a plan, the values are Steps 2-4 with joystick codes in decimal):

```json
{
  "controls": ["fire_down", "fire_straight", "switch_guns", "bank_left", "bank_right", "forward", "reverse", "left", "right"],
  "sets": {
    "one_player":   { "keys": ["H", "J", "K", "Q", "E", "W", "S", "A", "D"],
                      "joystick": [4, 5, 6, 9, 10, 3, 0, 1, 2] },
    "two_player_1": { "keys": ["H", "J", "K", "Q", "E", "W", "S", "A", "D"],
                      "joystick": [4, 5, 6, 9, 10, 3, 0, 1, 2] },
    "two_player_2": { "keys": ["KP_SUBTRACT", "KP_ADD", "ENTER", "KP_7", "KP_9", "KP_8", "KP_5", "KP_4", "KP_6"],
                      "joystick": [16, 17, 18, 21, 22, 15, 12, 13, 14] }
  }
}
```

## Still open

- Whether the absolute-heading decoder is reachable at all (Step 7 finds nothing that sets its setting; the 3DO build may use it, issue #94).
- The vehicle-choice screen's own key use (which input word drives its cursor) is not traced here.
