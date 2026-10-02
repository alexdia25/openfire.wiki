# 122. Worked example: the front end the original returns to

**Question:** [document 101](101-worked-example-the-victory-jingles-and-what-follows-the-ribbon) found that after the ribbon the original hands the game loop to `0x422160` and then `0x421fe0`, "the front end's menu handler", and left what that offers untraced. What is it? (Issue #51.)

## Step 1: the handler draws a picture; the menu is the Windows menu bar

`0x421fe0` (`DisasmForce.java 0x421fe0 0x422160`) asks for music line `0x11` (Drums) once the stream pump `FUN_00431820` has finished, draws **one full-screen picture** with `FUN_004304f0`, fades up (`FUN_0042fdd0`, 500 ms) and then waits. There is no menu drawn by the game. The only menu is the window's own, resource `STATICAPP` in RFIRE.BIN (`RT_MENU`):

| Menu | Items (command id) |
| --- | --- |
| Game | New Game F2 (`0x401`), Restart F6 (`0x3ff`), Pause/Resume F3 (`0x3ec`), High Scores (`0x3ed`), Exit Esc (`0x3e9`) |
| Options | Screen: Full Screen F4 (`0x3fc`), 640x480 (`0x3f9`), 320x240 (`0x3fa`); Music (`0x3f0`); Swap Sides Alt+3; Config... (`0x400`) |
| Help | Help Topics, System Info, About |

and dialog resources: *Player Selector* (2001: Training / Tournament, names for "Brown" and "Green"), *Level Selector* (2002: buttons Level 1-9, an Add-Ons list, Details), *Hall of Fame* (104: Training and Tournament tables), *World Info* (3100), *Configuration* (103). Choosing New Game opens the player selector, then the level selector, then the game. So after a win the original shows the title picture with the Drums line and waits for **F2** (the code at `0x422128` also posts command `0x3eb` when a world file name is already set).

## Step 2: which picture

The picture is `ART\NEWREQLG.RFA` (640 x 480) or `ART\NEWREQSM.RFA` (320 x 240) (strings at `0x449594` / `0x449580`, chosen by `DAT_00448d58`): the tan Tank firing at the green MSV and a turret, with a grey bar at the bottom reading "PRESS 'F2' TO BEGIN". The same function can instead load `ART\PS480.RFA` / `PS240.RFA` (strings at `0x449550` / `0x449560`) under a condition on `DAT_00448d08` bit 1 and the display mode `DAT_00448d5c` outside 4-7 that was not traced; document 15 found those two in the pause code, and they hold a US Army recruiting picture. The port does not extract them.

## Applied in the port

- `RFExtras.hud_strips` (and `tools/extract_hud_strip.py`) write `hud/title_large.png` and `hud/title_small.png`: the NEWREQ pictures with the bottom bar cut off (rows from 453 and 227), since the port writes its own prompt.
- `TitleScreen` (`game/title_screen.gd`) shows `title_large.png` scaled to the window with the prompt "Press Enter to begin"; F2 (the original's key), Enter, Space or a click goes on to the main menu. `GameFlow._show_title` uses it when the pack has the picture, else the placeholder. The Drums line already plays under it (document 98).
- The look is a skin, not hard-coded: `UiSkin` (`ui/skin.json`: `style` plain or bevel, the colours, the font size). The engine's default is plain; the original's pack declares the Windows 95 bevel look (`tools/data/ui_skin.json`, written by both importers). The main menu, settings and the level select are drawn as dialogs over the title picture in that skin.
- After a win the port's flow (user diagram, PORTING_PLAN 2.8) goes to the level select, not the title; the original's New Game / Player Selector / Level Selector chain is the model for the main menu and level select screens, which stay placeholders.

## Still open

- High Scores (the Hall of Fame tables, the file `0x3ed` reads), the two-player "Swap Sides", the Player Selector's names, and the condition that picks the Army picture.
