# 193. Mod tool 15: proving the build holds no original asset (S7.8, issue #141)

**Question:** openfire-nettest ([document 192](192-mod-tool-14-the-games-repo)) is handed out as a link. Before it is, something must prove it holds nothing of Return Fire's: no file of `packs/original_pc`, and no copy of one that was renamed, re-saved or converted. The proof must run in CI, where the original files are not and must never be. How is that done (issue [#141](https://github.com/alexdia25/openfire/issues/141); tracking [#143](https://github.com/alexdia25/openfire/issues/143))?

**The mod tool series:** S7 builds the mod tool into a toolset that makes a whole game by hand ([document 179](179-mod-tool-1-the-test-game-audit) is the audit, [document 180](180-mod-tool-2-the-s7-plan) the plan). Documents [188](188-mod-tool-10-the-netplay-test-game) to [192](192-mod-tool-14-the-games-repo) are S7.8's design, engine pieces and the game's repo. This document is **the asset check**: the gate in front of the link.

## Glossary

| Term | Meaning |
|---|---|
| **a print** | A SHA-256 hash, in hex, of something in a file. Three kinds: **file** (the file's bytes), **pixels** (an image's drawn pixels), **pcm** (a WAV's samples). |
| **the list** | `packs/registry/original_pc_prints.json` in openfire: the prints of every file of the imported original pack. Hashes and file names only; no asset. |
| **a trivial image** | One with fewer than 3 colours or fewer than 16 drawn pixels: a flat square, a blank frame, a one-colour shadow. It gets no print, on either side. |
| **`.ctex`** | A texture Godot imported and stored in an export (`.godot/imported/*.ctex`). It holds the picture again, in Godot's own wrapper. |

## The answer, up front

1. **An engine class, `AssetPrints`** (`editor/asset_prints.gd`), prints files three ways. A **file** print catches any byte-for-byte copy, renamed or not. A **pixels** print hashes an image's decoded pixels, cropped to the drawn part, with every fully transparent pixel set to one colour: a copy re-saved as another format, without an alpha channel, or padded with an empty border still matches. A **pcm** print hashes a WAV's `data` chunk: a copy with another header still matches.
2. **Trivial images get no print at all.** Anybody draws a flat square or a black shadow; a match on one would prove nothing and would fail the user's own art. Return Fire has many such images, so this matters.
3. **It reads exported Godot packs** (`.pck`, format 2 to 4, i.e. Godot 4.0 to 4.7) directly, with no Godot run of the build: every file as stored, and the textures Godot imported for it (`.ctex`, PNG, WebP or raw data inside).
4. **A command-line tool,** `tools/asset_prints.gd`: `write <folder> <list>` writes or extends a list; `check <list> <pack or folder>...` prints every match and exits 1 on any (2 when something can't be read).
5. **openfire commits the list** (2392 file, 1870 pixel, 35 sound prints, about 470 KB). Its check `tools/tests/asset_prints_list_check.gd` proves the list reads and, on a machine with the imported pack, that every print of the pack is in it, so the list can't silently go stale. In CI, which has no pack, only the first part runs.
6. **openfire-nettest's CI checks its web build** (`tools/check_assets.sh`) after the export and before publishing: it fetches the list from openfire's `main` and fails the build on any match.
7. **A fix to the export:** Godot imported the previous build's icons in `export/web/` and put them into the next build as textures. `tools/web_export.sh` now writes a `.gdignore` into the output folder.

**Checked on real data:** the nettest web build gives 287 file prints and 0 matches. The original pack, checked against its own list as a proof that the tool catches it, gives 4297 matches.

## How the check runs

![The list is written once from the original pack and committed to openfire; nettest's CI checks each web build against it before Pages gets it](images/193-asset-check-flow.svg)

<details><summary>Mermaid source</summary>

```mermaid
flowchart TB
    P[packs/original_pc, on the user's machine only] -- asset_prints.gd write --> L[original_pc_prints.json, hashes only, committed to openfire]
    E[nettest CI: the web export, index.pck] --> C{asset_prints.gd check}
    L -- fetched from openfire main --> C
    C -- no match --> G[GitHub Pages: the link]
    C -- any match --> F[The build fails and names each file]
```

</details>

## The three prints

The prints of one file. An image that is trivial gets neither a pixel print nor a file print; a `.ctex` gets only a pixel print, since its bytes are Godot's wrapper and never match an original file anyway.

```gdscript
# addons/openfire_engine/editor/asset_prints.gd
static func of_bytes(path: String, bytes: PackedByteArray) -> Dictionary:
	var out := {"file": "", "pixels": "", "pcm": ""}
	var ext := path.get_extension().to_lower()
	if ext in IMAGE_EXTENSIONS or ext == "ctex":
		var img := _decode_image(ext, bytes)
		if img == null:
			out["file"] = _sha(bytes) if bytes.size() >= MIN_FILE_BYTES else ""
			return out
		var px := pixels_print(img)
		out["pixels"] = px
		if px != "" and ext != "ctex":   # a trivial image's file is no evidence either
			out["file"] = _sha(bytes)
		return out
	if bytes.size() >= MIN_FILE_BYTES:
		out["file"] = _sha(bytes)
	if ext == "wav":
		out["pcm"] = wav_print(bytes)
	return out
```

The pixel print: any format becomes RGBA8, the picture is cropped to its drawn rectangle (so an empty border doesn't count), and a fully transparent pixel's colour is ignored (one saver keeps it, another zeroes it). The size goes into the hash, so the same bytes in another shape don't match.

```gdscript
# addons/openfire_engine/editor/asset_prints.gd
static func pixels_print(src: Image) -> String:
	var img := src.duplicate() as Image
	if img.is_compressed():
		img.decompress()
	img.convert(Image.FORMAT_RGBA8)
	var used := img.get_used_rect()
	if used.size.x <= 0 or used.size.y <= 0:
		return ""
	img = img.get_region(used)
	var data := img.get_data()
	var colours := {}
	var drawn := 0
	for i in range(0, data.size(), 4):
		if data[i + 3] == 0:
			data[i] = 0
			data[i + 1] = 0
			data[i + 2] = 0
			continue
		drawn += 1
		if colours.size() < MIN_COLOURS:
			colours[data.decode_u32(i)] = true
	if drawn < MIN_DRAWN or colours.size() < MIN_COLOURS:
		return ""
	var head := ("%dx%d:" % [img.get_width(), img.get_height()]).to_utf8_buffer()
	head.append_array(data)
	return _sha(head)
```

**What it does not catch:** a copy that was scaled, recoloured, cropped into or drawn over, or a sound that was resampled. Those are edits, not copies; the check proves no original file and no plain re-save of one is in the build. The user makes all the game's art and sounds by hand ([document 180](180-mod-tool-2-the-s7-plan)), which is the real protection; the check catches a mistake, such as a file copied in for a quick test.

## Reading an exported pack

A Godot 4 `.pck` starts with `GDPC`, a format number, Godot's version, flags and (format 3 on) the directory's offset; each directory entry is a path, an offset, a size, an MD5 and flags. Flag 2 makes the offsets relative to a file base. The reader refuses an encrypted pack rather than passing it.

```gdscript
# addons/openfire_engine/editor/asset_prints.gd: pck_entries, the header
	var fmt := f.get_32()
	f.get_32()
	f.get_32()
	f.get_32()
	var flags := f.get_32()
	if fmt < 2 or fmt > 4:
		error.append("pack format %d is not one this reads" % fmt)
		return []
	if flags & 1:
		error.append("the pack's directory is encrypted")
		return []
	var base := f.get_64()
	var dir_at := f.get_64() if fmt >= 3 else 0
```

An imported texture (`.ctex`, magic `GST2`) has a 36-byte header, then the image: data format (0 raw, 1 PNG, 2 WebP, 3 Basis), width, height, mip count and pixel format. PNG and WebP are decoded as they are; raw data (also VRAM-compressed blocks) is built into an `Image`, which decompresses it for the pixel print. Basis Universal isn't decoded: the web preset doesn't use it.

## The command and the list

```text
godot --headless --path . --script res://addons/openfire_engine/tools/asset_prints.gd -- write packs/original_pc packs/registry/original_pc_prints.json
godot --headless --path . --script res://addons/openfire_engine/tools/asset_prints.gd -- check <list> export/web/index.pck
```

`write` keeps what the list held and adds to it (it reports "N kept from before"), so a list can gather several packs. The list's format:

```json
{"version": 1, "file": {"<sha256>": "sprites/pickup/star/09.png", ...}, "pixels": {...}, "pcm": {...}}
```

The names only say what was matched. A failing check prints a line per match, for example `MATCH  pixels game/art/renamed.webp is art/sprite.png`.

## openfire-nettest's CI step

```bash
# openfire-nettest/tools/check_assets.sh
pck=${1:-export/web/index.pck}
list=${2:-}
if [ -z "$list" ]; then
	list=.godot/original_pc_prints.json
	mkdir -p .godot
	curl -fsSL -o "$list" https://raw.githubusercontent.com/alexdia25/openfire/main/packs/registry/original_pc_prints.json
fi
"$GODOT" --headless --audio-driver Dummy --path . --script res://addons/openfire_engine/tools/asset_prints.gd -- check "$list" "$pck"
```

```yaml
# openfire-nettest/.github/workflows/web.yml, after "Export for the web"
      - name: The build holds no Return Fire asset
        run: bash tools/check_assets.sh export/web/index.pck
```

The step runs before `upload-pages-artifact`, so a build with a match is never published. A missing list (the fetch fails) fails the step too.

## How it was checked

| Check | What it proves |
|---|---|
| engine `tests/asset_prints_check.gd` | A flat shadow gets no print; different art, a flat square and another sound match nothing; a padded lossless WebP copy matches by pixels; a copy re-saved without alpha matches by pixels but not by file; a WAV with an extra `LIST` chunk matches by samples; a renamed JSON matches by file; a copy inside a `PCKPacker` pack is found; a file that is no pack is an error, not a pass. |
| openfire `tools/tests/asset_prints_list_check.gd` | The committed list reads and holds the pack's prints; with the pack present, none of its current prints is missing from the list. |
| the nettest web build, locally | 287 file prints, 0 matches; with `.gdignore`, no `.ctex` of the previous build's icons in the pack. |
| the original pack against its own list | 4297 matches, exit status 1: the tool fails what it should. |
| the engine suite, openfire's checks, nettest's CI | All pass with the new engine. |

## Where the code is (today)

| What | Where |
|---|---|
| The prints, reading packs and textures | `addons/openfire_engine/editor/asset_prints.gd` (`AssetPrints`) |
| The command | `addons/openfire_engine/tools/asset_prints.gd` |
| The engine's check | `addons/openfire_engine/tests/asset_prints_check.gd` |
| The list and its check | openfire `packs/registry/original_pc_prints.json`, `tools/tests/asset_prints_list_check.gd` |
| The game's step | openfire-nettest `tools/check_assets.sh`, `.github/workflows/web.yml`, `tools/web_export.sh` (`.gdignore`) |

**Next:** [#142](https://github.com/alexdia25/openfire/issues/142), the recorded four-player match in CI ([document 194](194-mod-tool-16-the-games-recorded-match)), then netplay.
