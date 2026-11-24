# 187. Mod tool 9: the front end and HUD (stage S7.7)

**Question:** after S7.6 a game made with the mod tool has its own art, maps, vehicles, sounds and world, but it still starts on the menus, skin, title picture and HUD of the layers below, and changing them means editing `ui/menus.json`, `ui/skin.json`, `ui/progression.json` and the `hud/` files by hand. What does the mod tool need so the user can give the game its own title screen, menus, look, unlocks and HUD, see each change as the game will show it, and walk from the title to a level and back, all without the Godot editor (issue [#139](https://github.com/alexdia25/openfire/issues/139); tracking issue [#143](https://github.com/alexdia25/openfire/issues/143))?

**The mod tool series:** stage S7 builds the mod tool into a toolset that makes a whole game by hand. It began as the last stage of the [deterministic simulation plan](155-design-a-deterministic-fixed-point-simulation) (whose stages S0 to S6 are documents [156](156-deterministic-sim-1-the-harness) to [178](178-deterministic-sim-23-determinism-in-ci)), because netplay is tested on a game made with the tool, but the work is the mod tool's. S7 began with the audit ([document 179](179-mod-tool-1-the-test-game-audit)) and the plan for the rest of S7 ([document 180](180-mod-tool-2-the-s7-plan)). [Document 181](181-mod-tool-3-the-engine-names-no-game) is S7.1, [document 182](182-mod-tool-4-drawing-art) is S7.2, [document 183](183-mod-tool-5-tiles-and-maps) is S7.3, [document 184](184-mod-tool-6-vehicles-and-weapons) is S7.4, [document 185](185-mod-tool-7-the-vehicle-assembler) is S7.5 and [document 186](186-mod-tool-8-sounds-and-the-world) is S7.6. This document is **S7.7, the front end and HUD**.

The tables are the ones the port's front end already runs on: the menus as data (`MenuDef`, [document 127](127-worked-example-the-front-end-menus-as-pack-data)), the skin (`UiSkin`, [document 122](122-worked-example-the-front-end-the-original-returns-to)), the progression ([document 128](128-worked-example-how-the-original-unlocked-and-recorded-levels)), the player names window ([document 141](141-worked-example-the-player-selector-and-the-controls-screen)), and the HUD's panels, vehicle-choice screen and radar ([documents 69](69-worked-example-radar-bitmap-and-blips), [70](70-worked-example-hud-panel-per-vehicle) and [78](78-worked-example-the-hangar-screen)). This stage adds two tabs that write them, moves the title screen's prompt from engine constants into the skin, and lets the game's front end run inside the tool as a live preview. The mod tool is the port's own: there is no decompiled code to quote, only the port's.

## Glossary

| Term | Meaning |
|---|---|
| **screen** | One entry of `ui/menus.json` `screens`: a title, a dialog of buttons, a level select, the Hall of Fame or the Controls screen. A mod's screen replaces the one below with the same id. |
| **action** | What a button does: show a screen, start a level, run a hook (a function the game registered by name), or put the game's own settings entries there. |
| **first screen** | `ui/menus.json` `start`: the screen the game opens on. |
| **skin** | `ui/skin.json`: plain or bevel windows, their colours, the text size and font, the level list's marks, and the title screen's prompt. |
| **progression** | `ui/progression.json`: which levels are open, what opens the others (groups, unlock rules), and per game mode. |
| **single value** | A top-level value of a file whose other keys are tables (`start` in `ui/menus.json`; `locked` and `started_counts` in `ui/progression.json`). The mod's value replaces the one below; the tool sets it apart from the tables beside it. |
| **preview** | The game's own `GameFlow` running inside the tool on the live pack, unsaved edits and imports included. |
| **HUD table** | `hud/panels.json`, `hud/selector.json` or `hud/radar.json`. With none of them the engine draws its plain HUD. |
| **picture** | A PNG the engine loads by name: the title picture, the HUD strips and dividers, the compass lamps, a win banner per team colour, the list marks. |

## The answer, up front

1. **A Front end tab** (after World) edits five things, picked at the top: **Screens**, **Player names**, **Skin**, **Progression** and **Pictures**.
2. **Screens** lists every screen the game has (the engine's defaults with every layer over them), marks the mod's own and the first screen, and edits one in a form: its type, title, message, next and back screens, the level select's filter, and its **buttons**: label, what it does and its target, added, removed and moved up or down. *Add* makes a new dialog screen; *First screen* makes the game start on it.
3. **Skin** sets the style, the eight colours, the text size, a **font** imported from a TrueType, OpenType or WOFF file, the level list's marks (a picture), and the **title prompt**: its text (or none), height, colour and outline. The prompt was two engine constants; it is skin data now, and Return Fire's pack declares the original's.
4. **Progression** sets whether locked levels show or hide and how many starts count as done, and edits groups, unlock rules and modes as JSON, with the game's own problem list under them.
5. **Pictures** lists every picture the engine loads, with where each comes from. *Import...* takes any picture file and keeps it as a PNG; the game shows it at once, before Save.
6. On the right the **game's own front end runs on the mod**. Every edit shows there as the game will show it; its buttons work. Where the game would start a level or run a game's hook, it shows a note instead. *Play from the title* saves and runs the whole game on the mod.
7. **A HUD tab** (after Front end) edits the vehicle panels, the vehicle-choice screen and the radar key by key, the way the World tab does.
8. Every edit is **one undo step**; Validate lists menu and progression mistakes, a button that starts a level no layer has, a font or list-mark picture that cannot be read, and HUD sprite ids that do not exist.

![How the front end is edited: the Front end and HUD tabs call ModWorkspace, one undo step each; tables and single values go into the mod's documents and the live pack; imported pictures and fonts are held in the workspace and the pack reads them before the layers; the game's GameFlow preview reads the live pack and is refreshed after each edit; Save writes the files](images/187-flow.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
  F["Front end tab<br/>Screens, Player names, Skin,<br/>Progression, Pictures"] --> WS["ModWorkspace<br/>set_entry, set_doc_key,<br/>import_picture, import_font<br/>one undo step each"]
  H["HUD tab<br/>panels, vehicle choice, radar"] --> WS
  WS --> D["the mod's documents<br/>ui/menus.json, ui/skin.json,<br/>ui/progression.json, hud/*.json"]
  WS --> P["the live Pack<br/>ui_menus, ui_skin, ui_progression,<br/>hud_panels, selector_data, radar_data"]
  WS --> U["unsaved files<br/>hud/*.png, ui/font"]
  U --> P
  P --> G["GameFlow preview<br/>the game's own screens"]
  WS -- "changed" --> G
  D -- "Save" --> DISK["the mod's folder"]
  U -- "Save: only what is used" --> DISK
```

</details>

## Step 1: tables and single values in one file

`ui/menus.json` holds the screens, the player names window and the first screen together; `ui/progression.json` holds groups, unlock rules and modes beside two single values. The workspace's tables ([document 183](183-mod-tool-5-tiles-and-maps)) each name a file, a key in it and the pack property it fills, so the front end's are:

```gdscript
# engine editor/workspace.gd (TABLES)
	"menus": ["ui/menus.json", "screens", "ui_menus.screens"],
	"menu_players": ["ui/menus.json", "players", "ui_menus.players"],
	"skin": ["ui/skin.json", "", "ui_skin"],
	"prog_groups": ["ui/progression.json", "groups", "ui_progression.groups"],
	"prog_unlock": ["ui/progression.json", "unlock", "ui_progression.unlock"],
	"prog_modes": ["ui/progression.json", "modes", "ui_progression.modes"],
	"hud_panels": ["hud/panels.json", "", "hud_panels"],
	"selector": ["hud/selector.json", "", "selector_data"],
	"radar": ["hud/radar.json", "", "radar_data"],
```

*Translation:* a screen, a group, a rule or a mode is an entry of its table, replacing the one below with the same id, so editing one screen never touches the others or the player names window in the same file. The skin's and the HUD tables' keys are entries of a table that is the whole file. The single values cannot be a table entry without the table being the whole file (which would wipe the screens on a reload), so they get their own list:

```gdscript
# engine editor/workspace.gd
const DOC_KEYS := {
	"menu_start": ["ui/menus.json", "start", "ui_menus"],
	"locked": ["ui/progression.json", "locked", "ui_progression"],
	"started_counts": ["ui/progression.json", "started_counts", "ui_progression"],
}

func set_doc_key(name: String, value: Variant, action := "") -> void:
	var dk: Array = DOC_KEYS[name]
	var doc: Dictionary = mod_docs[dk[0]]
	var before: Array = [doc.has(dk[1]), doc.get(dk[1])]
	undo.create_action(action if action != "" else "Set %s" % dk[1])
	undo.add_do_method(_apply_doc_key.bind(name, [value != null, value]))
	undo.add_undo_method(_apply_doc_key.bind(name, before))
	undo.commit_action()
```

*Translation:* setting the first screen writes `start` into the mod's copy of `ui/menus.json` and into the live pack, as one undo step. `null` means the mod stops setting it: `_apply_doc_key` then reads the layers below, top first, and puts back the value the game would see without the mod. A reload puts the mod's unsaved single values back over the freshly read pack, as it does for the tables.

## Step 2: pictures and fonts before the save

A picture is made elsewhere (in a paint program, or drawn in S7.2 and exported); the tool imports it. The game loaded every front-end and HUD picture straight from disk, so an import could not show until Save. `Pack` now has a place for the tool's unsaved files, read before the layers:

```gdscript
# engine game/pack.gd
var unsaved_files: Dictionary = {}

func image(rel: String) -> Image:
	if unsaved_files.has(rel) and not (unsaved_files[rel] as PackedByteArray).is_empty():
		var img := Image.new()
		return img if img.load_png_from_buffer(unsaved_files[rel]) == OK else null
	var path := find_file(rel)
	return Image.load_from_file(path) if path != "" else null
```

*Translation:* `unsaved_files` is empty in the game. In the tool it is the workspace's own dictionary of imports, so the title screen, the win banner and the HUD strips (all loaded through `HudLayout.load_pack_image`, which now calls `pack.image`) show an import at once. Empty bytes mean "the mod drops its own copy": `find_file` then skips the mod's layer, so the picture from below shows again.

```gdscript
# engine editor/workspace.gd
func import_picture(src_path: String, rel: String, skin_key := "") -> bool:
	if not src_path.get_extension().to_lower() in PICTURE_TYPES:
		return false
	var img := Image.load_from_file(src_path)
	if img == null or img.is_empty():
		return false
	var bytes := img.save_png_to_buffer()
	undo.create_action("Import %s" % rel.get_file())
	undo.add_do_method(_set_pending_file.bind(rel, bytes))
	undo.add_undo_method(_set_pending_file.bind(rel, _file_state(rel)))
	...
	undo.commit_action()
	return true
```

*Translation:* any picture Godot reads (PNG, JPEG, WebP, BMP, TGA, SVG) is checked by loading it and kept as PNG bytes, one undo step. The undo puts back what the mod had: an earlier import, or the saved file's bytes, or "drop" if the mod had none. So an undo after a Save still works: the next Save sends the file it wrote to the recycle bin. Save writes every `hud/` import, and the font and list-mark files only while the skin names them.

A font is checked the same way, by loading its bytes as a `FontFile` (no import step, as for sounds):

```gdscript
# engine game/ui_skin.gd
static func load_font(bytes: PackedByteArray) -> Font:
	if bytes.size() < 4:
		return null
	var f := FontFile.new()
	f.data = bytes
	return f if f.get_font_name() != "" or f.get_supported_chars().length() > 0 else null
```

*Translation:* the skin's `font` names a file in the pack (`ui/<name>.ttf`); `UiSkin.from_dict` loads it through the pack, so an unsaved import works, and both styles use it: the bevel theme and the plain style's windows get it as their default font, the title prompt too.

## Step 3: the title prompt is skin data

The title screen drew "Press Enter to begin" in black on the picture's bottom bar, from two constants. A game of the user's own has another picture, and maybe another word for "begin". The skin now carries it:

```gdscript
# engine game/title_screen.gd
	prompt.text = _skin.title_prompt
	prompt.visible = _skin.title_prompt != ""
	if _skin.font != null:
		prompt.add_theme_font_override("font", _skin.font)
	prompt.add_theme_color_override("font_color", _skin.title_prompt_colour)
	if _skin.title_prompt_outline.a > 0.0:
		prompt.add_theme_color_override("font_outline_color", _skin.title_prompt_outline)
		prompt.add_theme_constant_override("outline_size", 6)
	...
	_prompt.position = Vector2(origin.x, origin.y + shown.y * _skin.title_prompt_at - _prompt.size.y * 0.5)
```

*Translation:* the text, whether it shows, its font, colour and outline, and its height on the picture all come from `ui/skin.json` (`title_prompt`, `title_prompt_at`, `title_prompt_colour`, `title_prompt_outline`). The engine's default is white with a black outline, which reads on any picture. Return Fire's pack (openfire `tools/data/ui_skin.json`) declares the original's: the same words, black, no outline, at 466/480. The win banner, likewise, now takes the winning side's colour from the level (`side_colour`) instead of assuming tan and green.

## Step 4: the game's front end as the preview

`GameFlow` is the game's own front end: title, menus, level select, player names, Hall of Fame, Controls. The tab runs it, unchanged, in a `SubViewport`, on the workspace's live pack:

```gdscript
# engine game/game_flow.gd
func _ready() -> void:
	add_pad_to_ui()
	if preview_pack != null:
		pack = preview_pack
		_read_pack()
		show_screen(_menus.start)
		return
	...

func refresh(id := "") -> void:
	_read_pack()
	show_screen(id if id != "" else (_screen_id if _menus.screens.has(_screen_id) else _menus.start))
```

*Translation:* with `preview_pack` set the flow loads nothing, plays no music and ignores pads; it reads the pack's menus, progression, skin and title picture, and shows the first screen. After each edit the tab calls `refresh()`, which reads them again and shows the same screen, so a changed colour or button appears where the user is looking. Picking a screen in the list shows it. Its buttons work as in the game, except three, which show a note with a Back button: starting a level ("Here the game starts the level ..."), running a game's hook, and a screen that does not exist. Keyboard input reaches the preview only after it is clicked, so typing in the forms never presses its buttons.

![The Front end tab on the engine's test pack: the Screens list with main selected (in blue, set by this mod), its form (type dialog, title "Fixture game", four buttons, the third "How to play -> screen help" selected), and on the right the game's own main menu in the mod's bevel skin over a code-made gradient title picture](images/187-front-end-screens.png)

![The Skin page: style bevel, the eight colour buttons, text size, the font (the engine's own) and list marks, the title prompt's text "Click to start", height, colour and no outline; on the right the preview on the title screen showing the prompt on the picture's bar](images/187-front-end-skin.png)

![The Pictures page: the pictures the engine loads with where each comes from (title_large.png from this mod, the rest none), and the selected title picture shown, 320 x 240](images/187-front-end-pictures.png)

## Step 5: the HUD tables

The HUD tables are Return Fire-shaped: positions in the original's panel pixels, sprite ids of its cels, the lift's animation scripts in 16.16 numbers ([documents 69](69-worked-example-radar-bitmap-and-blips), [70](70-worked-example-hud-panel-per-vehicle), [78](78-worked-example-the-hangar-screen)). A game of the user's own either draws its own panels in that shape or ships none and gets the engine's plain HUD. So the HUD tab is the World tab's panel on three more tables, with every key the engine reads listed and explained:

```gdscript
# engine editor/world_format.gd
const HUD_TABLES := [
	["hud_panels", "Vehicle panels", "The panel under each view (hud/panels.json): ... With no file the engine's plain HUD shows."],
	["selector", "Vehicle-choice screen", "The screen shown while a vehicle waits in its hangar (hud/selector.json): ... With no file a vehicle starts straight on the map."],
	["radar", "Radar", "The radar in a panel and the level select's map preview (hud/radar.json): ... With no file no radar is drawn."],
]
```

*Translation:* each table's keys (`WorldFormat.KEYS`) carry their default and meaning; a key Return Fire's pack keeps only for reference (`fuel_colour_words`, `cels` ...) is listed as such. The World check's source scan now also reads the HUD's code (`hud_panel.gd`, `selector_screen.gd`, `radar_view.gd`, `level_preview.gd`, `match_controller.gd`), so a key the engine starts to read without a line here fails the check. Sprite ids in a HUD value are checked like a world table's.

![The HUD tab on Radar: its keys listed (rgb, land and water in blue, set by this mod; the rest not set), and the selected rgb: "{colour index: [r, g, b]}", "Set by this mod.", as JSON](images/187-hud-tab.png)

## Step 6: the checks Validate adds

```gdscript
# engine editor/validator.gd
static func check_front_end(ws: ModWorkspace) -> Array[Dictionary]:
	...
	if not ws.mod_table("menus").is_empty() or ws.mod_sets_doc_key("menu_start"):
		var menus := MenuDef.from_pack(ws.pack.ui_menus)
		for p in menus.problems():
			add.call("error", "menus: %s" % p, "Screens", _screen_named(p))
		var levels := ws.pack.list_levels()
		... a button whose action is start_level and names a level not in `levels` is an error
	... Progression.from_pack(ws.pack).problems(), when the mod sets any of the progression
	... the skin's font or list marks that cannot be read; list marks smaller than 48 x 16; an unknown style
```

*Translation:* the problems the game itself logs when it starts (a screen that names a missing screen, an unknown type or action, a rule that names nothing) are shown while editing, once the mod sets any menus or progression. A finding opens the Front end tab on its screen.

## The checks

**Engine, `tests/front_end_editing_check.gd`** (64 checks, on the engine's synthetic test pack, with pictures the test makes in code and the engine's built-in font): a layer below with a screen, the player names window, a first screen and a group; the mod sets two screens, a window key, the skin, a group, a rule, a mode, a key of each HUD table, the first screen and the starts that count; all live, kept by a reload, saved into the same files as the tables beside them, reopened identical. A single value the mod stops setting comes from below again. A picture imported: shown by the live pack, not on disk; written by Save; an undo past the Save hides it and the next Save sends it to the recycle bin; a redo brings it back. A font imported and loaded by the skin. Then the engine's front end on that pack: it starts on the mod's title screen with the imported picture, the skin's prompt text, colour and font; goes on to the mod's main menu, whose buttons are the mod's, drawn in the skin's face colour and font; an edit shows on the same screen; a start-level button shows the note and Back returns; the plain style takes the font too. Validate on a bad back screen, a missing level, a bad rule, a missing list-mark picture and a HUD sprite that does not exist. Every step undone. Then the tabs: a screen's title typed, a button added, set and moved, the preview showing it, Add and Remove screen, the Skin page, a progression group as JSON, a picture imported in the Pictures page, the win banners listed, and a radar key edited in the HUD tab; all undone.

**Engine, `tests/world_editing_check.gd`**: the source scan covers the HUD tables too.

**Suites:** see the closing comment on [#143](https://github.com/alexdia25/openfire/issues/143) for the run that went with this document.

## Try it

Open the mod tool on your game.

1. **Front end** tab, **Pictures**: pick `title_large.png` and *Import...* a title picture you made. It shows at once in the preview on the right.
2. **Skin**: pick *bevel* (or stay *plain*), set the colours, *Import...* a font, and set the title prompt's words, height and colour on your picture.
3. **Screens**: pick *main*; rename its buttons, add one that shows a new screen (*Add* a screen first), or one that starts a level directly. Click through them in the preview.
4. **Progression**: add a group of your first levels and an unlock rule for the rest.
5. **HUD** tab: if your game has its own panels, set their keys; otherwise leave it, and the engine's plain HUD shows.
6. *Play from the title*: walk from your title screen to a level and back.

## Changed from the plan

- The plan's **window frames** are the bevel style's, drawn by code; frames drawn as pictures are not done.
- Fonts are TrueType, OpenType or WOFF; **bitmap fonts** (BMFont) and fonts drawn as a sprite sheet in S7.2 are not done.
- The HUD tables are edited **key by key** in the World tab's panel, not in a visual layout editor: they are positions in the original's panel pixels and cel ids, and a game of the user's own may well ship none. A visual editor can follow if the try-out wants one.
- The title prompt and the win banner's colours moved from engine constants into pack data, which the plan did not list: the engine must not say Return Fire's words on another game's title.

## Not done here

- A **visual HUD layout** editor (dragging a panel's bars on its picture).
- **Bitmap and sprite-sheet fonts**; **picture window frames**.
- `ui/menus.json`'s Hall of Fame `tabs` and a dialog's `empty_message` keep their values but have no field; they are kept when a screen is edited.
- Removing one of the **engine's own** screens: `MenuDef` puts its defaults back under a layer's `null`, so the tab refuses and says to change or leave it unused.

## Where the code is

- Engine `game/pack.gd`: `unsaved_files`, `find_file`, `file_bytes`, `image`.
- Engine `game/ui_skin.gd`: `font`, `load_font`, `FONT_TYPES`, the `title_prompt` keys, the plain style's desktop and font.
- Engine `game/title_screen.gd`, `game/game_flow.gd` (`preview_pack`, `refresh`, `screen_id`, `_preview_note`), `game/hud_layout.gd`, `game/win_ribbon.gd`, `game/placeholder_hud.gd`, `game/progression.gd`.
- Engine `editor/workspace.gd`: the front-end and HUD `TABLES`, `DOC_KEYS`, `doc_key`, `set_doc_key`, `import_picture`, `drop_picture`, `import_font`, `file_origin`.
- Engine `editor/front_end_panel.gd` (new): the Front end tab. Engine `editor/world_format.gd` (`HUD_TABLES`) and `editor/world_panel.gd` (`tables`): the HUD tab. Engine `editor/editor_main.gd`: the tabs, `RF_EDITOR_FRONT`, `RF_EDITOR_HUD`.
- Engine `editor/validator.gd`: `check_front_end`; `check_world` over the HUD tables.
- Engine `tests/front_end_editing_check.gd` (new), `tests/world_editing_check.gd`.
- openfire `tools/data/ui_skin.json` (the original's title prompt), `docs/EDITOR_PLAN.md`.

**Next: S7.8, the game, its build and its checks ([#140](https://github.com/alexdia25/openfire/issues/140), [#141](https://github.com/alexdia25/openfire/issues/141), [#142](https://github.com/alexdia25/openfire/issues/142)), after the user's try-out.**
