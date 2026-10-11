# 132. Worked example: the debug screen behind the zoom toggle

**Question:** [issue #105](https://github.com/alexdia25/openfire/issues/105). While closing #91 ([document 129](129-worked-example-the-camera-in-normal-play)) we found a camera toggle in the vehicle's per-tick `FUN_0040b980`. It only works when `DAT_00442afc == 1`, and nothing obvious ever sets that. What turns it on, and should the port build the toggle? Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

**Answer:** `DAT_00442afc` is the **"Display FPS"** switch on the developers' **debug screen**. That screen opens on a three-button chord. The PC can't produce the third button: no key, CONFIG.BIN control or joystick button is bound to it. So in the retail PC game the toggle can't be reached. It is not built.

## Step 1: the toggle

`0x40bc0f` (in `FUN_0040b980`, after the decoder has filled `state+8` with the vehicle's input word):

```c
if (DAT_00442afc == 1 && (state->input & 0x120) == 0x120) {        // A pressed and B pressed, this tick
    state->rest_height = (state->rest_height == rec->+0x130) ? rec->+0x2d0 : rec->+0x130;
    state->input &= 0xfffff81f;                                       // drop the A/B press, hold and release bits: nothing fires
}
```

The decoder ([document 113](113-worked-example-the-originals-computer-opponents), `FUN_0042ce40`) turns button A (`0x8000000`) into `0x20 / 0x40 / 0x80` (press / hold / release) and B (`0x4000000`) into `0x100 / 0x200 / 0x400`. So the toggle is "press the first two action buttons on the same tick". It swaps the rest height between `+0x130` (0; Heli 60) and `+0x2d0` (-200; Heli -150).

## Step 2: who writes DAT_00442afc

A capstone sweep for the displacement `0x442afc` (`scan_disp.py`) finds eleven uses. Ten are in `FUN_004065c0` and `FUN_00406cb0`; the eleventh is the toggle above. The only constants ever stored are 0 and 1. `FUN_004065c0` reads the value on entry and compares it again on exit, but never writes a new value itself. So the new value comes through a pointer. The pointer is in the table `FUN_004065c0` walks: four 0x24-byte records at `0x442b38`.

| Record | Label (`+8`) | Value names (`+0xc`) | Variable (`+0x1c`) | min / max (`+2`, `+3`) |
|---|---|---|---|---|
| `0x442b38` | `AUDIO SCREEN` | — | — (handler `0x405720` at `+0x20`) | |
| `0x442b5c` | `Flag in first building: %s` | `0x442b30` = {"Off", "On "} | `0x442b00` | 0 / 1 |
| `0x442b80` | `Display FPS: %s` | `0x442b30` | **`0x442afc`** | 0 / 1 |
| `0x442ba4` | `EXIT` | — | — | |

The edit code is in `FUN_004065c0`. Up and down move between items (the links at `+0x10..+0x13`). On an item, pressing A or right steps the pointed-to variable up to its max, and pressing left steps it down to its min:

```c
piVar2 = *(int **)(item + 0x1c);
if (A pressed || right pressed)    { *piVar2 += 1; if (item[3] < *piVar2) *piVar2 = item[3]; }
if (left pressed)                  { *piVar2 -= 1; if (*piVar2 < item[2]) *piVar2 = item[2]; }
```

**So `DAT_00442afc` is the menu's "Display FPS" item, which is Off or On.** The 3DO disc's symbol table (`rfire.sym`, [#94](https://github.com/alexdia25/openfire/issues/94)) names a `Debug_DisplayFPS`, a `Debug_FirstFlag`, a `displayDebugScreen`, a `Debug_ControlRoutine` and an `fps_CCB`. Those names fit, but the symbol file isn't parsed yet, so the match to these addresses is by name only, not proven.

## Step 3: what the debug screen is

`FUN_004065c0` is a modal screen. It draws text in a debug font and loops until EXIT. Text it prints (format strings found by disassembling the pushes):

```
RFire Ver: G406.1.0.00 Win95 x86
Map: "%s"
GameNumber: %06d
      0x%02x                     <- only after a secret sequence, below
Objects: Free %3d, Active %3d, Inactive %3d, Use...
Total: %3d                       <- drawn in another colour unless it is 511
AUDIO SCREEN / Flag in first building / Display FPS / EXIT
```

The `0x200000` and `0x400000` buttons (Q and E by default) shift a 1 or a 0 into `DAT_0048caf8`. When the last eleven are `0x6c6`, the screen shows the byte at `0x4466fb` as an extra line. "Flag in first building" (`0x442b00`) is read once, in the flag-reveal function `FUN_00432710` ([document 129](129-worked-example-the-camera-in-normal-play), #104). At `0x432751`, when it is on, the countdown is skipped and the first flag building destroyed reveals the flag.

`FUN_00406cb0` runs every frame from the terrain blitter `FUN_00408d60`. Two things happen there:
- **The FPS counter.** While `DAT_00442afc` is on, it counts frames (`DAT_00457238`). Every 60 ticks it draws the count (capped at 60) as one 16 x 8 tile of cel 2140: column `n & 7`, row `n >> 3` (`0x406db6`). The counter is drawn at x = 32, y = 170, or a little higher in some modes (`DAT_0045722c`, `DAT_00457230`).
- **Opening the screen.** For each player's input word it checks:

```c
if ((*word & 0x1600000) == 0x1600000) {      // 0x1000000 + 0x400000 + 0x200000 together
    *word &= ~0x1000000;
    FUN_004065c0(word, previous_word);       // the debug screen
}
```

Cel 2140 is a picture of the numbers 0-109. The registry had called it `effect.static_noise.01`, a visual guess; document 80 had already doubted that.

## Step 4: can the PC press 0x1600000?

The input word is built by `FUN_0041b890`. The keyboard path is `FUN_0041bce0`, and each slot of the per-player key table (`0x480db0 + player * 0x94`) adds one bit:

| Slot | `+0x2c` | `+0x30` | `+0x34` | `+0x38` | `+0x3c` | `+0x40` | `+0x44` | `+0x48` ... `+0x54` |
|---|---|---|---|---|---|---|---|---|
| Bit | `0x8000000` A | `0x4000000` B | `0x2000000` C | `0x200000` | `0x400000` | **`0x1000000`** | `0x800000` | up, down, left, right |
| 1-player default (`FUN_0041c990`) | H | J | K | Q | E | **none** | none | W, S, A, D |

`FUN_0041c630` copies eleven halfwords per player into the table. `FUN_0041c990` fills the defaults, and `FUN_0041c810` reads the saved bindings from the registry value under `Software\Silent Software, Inc.\Return Fire\1.0`. The defaults never set halfwords 5 and 6 (bits `0x1000000` and `0x800000`) for either player, in either layout. CONFIG.BIN's keyboard pages (dialogs 129 and 130) have nine keys per player: Forward, Reverse, Right, Left, Bank Left, Bank Right, Fire Down, Fire Straight, Switch Guns. So there are eleven slots and nine controls. The joystick path reads the buttons at `0x480e08..0x480e18` and the directions at `0x480e24..0x480e30`, and skips `0x480e1c` and `0x480e20`. So **no joystick button makes `0x1000000` either**. The only other source is the replay reader `FUN_00401150`, which plays back words that were recorded from the same input.

The bit layout looks like the 3DO control pad's: A, B, C, the two shoulder buttons, P (start) and X (stop), then the four directions. Read that way, the PC never mapped P or X, and on a 3DO the screen would be both shoulder buttons + P. That reading comes from the 3DO pad layout, not from tracing the 3DO code.

Not traced: what CONFIG.BIN writes into halfwords 5 and 6. On a first run, `FUN_0041c630` saves its stack buffer to the registry, and halfwords 5 and 6 are left uninitialised in it. So in theory leftover bytes there could name a real key. Nothing assigns one on purpose.

## Applied in the port

Nothing is built. The toggle depends on a developer screen the retail PC game can't open, so it isn't part of PC parity. The pack keeps `camera.zoom_height` (record `+0x2d0`) in case a debug feature ever wants it. The notes now say why (engine `game/camera_rig.gd`):

```gdscript
## Not modelled: the two-button zoom toggle (0x40bc24, `zoom_height`). It only works while DAT_00442afc, the "Display FPS" switch of the
## developers' debug screen (3DO symbol Debug_DisplayFPS), is on, and that screen needs a button the PC never binds to a key or a
## joystick button, so the retail game never reaches it (openfire issue #105, document 132).
```

and `tools/extract_vehicle_types.py`:

```python
        "zoom_height": fixed(t, 0x2D0),            # record +0x2d0: what the debug-only two-button toggle (0x40bc24) swaps rest_height to; never reached in the PC game, not built (document 132)
```

The registry renames cel 2140 (`AUDIT15` in `tools/registry/classify_batch2.py`, mirrored by hand in `packs/registry/asset_ids.json`):

```python
AUDIT15 = [
    (2140, "ui.debug.number_sheet", "ui", "the numbers 0-109 on 16 x 8 tiles, eight to a row: the debug screen's frame counter draws tile n "
     "for the n frames drawn in the last 60 ticks, capped at 60 (FUN_00406cb0 at 0x406db6, CCB 0x23870 / 68; the 3DO symbols include an fps_CCB; document 132). "
     "Was mislabelled effect.static_noise.01", "code_verified"),
]
```

PORTING_PLAN 1.14 records the result. No game code reads cel 2140, so the rename changes only the pack's sprite name.

**Next:** back to the [issues list](https://github.com/alexdia25/openfire/issues).
