# 101. Worked example: the victory jingles: the `.STM` format, which one plays, and what follows the ribbon

**Question:** [document 92](92-worked-example-what-happens-after-the-flag-comes-home) left the victory jingle (`TITLE\Win*.stm`, "an undecoded `auds` stream on the CD image") and what the game does after the ribbon (issue #19) open. What is in the files, which one plays, and where does the game go next? Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## Step 1: the file format

`WIN.STM`, `WIN1.STM`, `WIN2.STM`, `WIN3.STM` are in the ISO's `TITLE` directory (the ISO 9660 record is found the way `tools/extract_music.py` finds `SCORE.WAV`: 20.5, 3.0, 6.8 and 6.2 MB). `xxd` of the first bytes of `WIN1.STM`:

```
0000  00 10 00 00 00 00 01 00 2e 00 00 00 61 75 64 73   ............auds
0020  04 00 00 00 88 58 01 00 00 00 00 00 5e f8 03 00   .....X......^...        +0x24: 4  +0x28: 0x15888 = 88200  +0x2c: 0x3f85e = 260190
0050  00 00 00 00 00 00 00 00 77 69 6e 31 2e 61 76 69   ........win1.avi        "win1.avi Audio #1"
0090  9c fd 64 00 df 2d 40 00 01 00 02 00 22 56 00 00   ..d..-@.........        +0x98: WAVEFORMATEX: tag 1 (PCM), 2 channels, 0x5622 = 22050 Hz,
00a0  88 58 01 00 04 00 10 00 ...  76 69 64 73 63 76 69 64   ....  vidscvid   avg 88200 B/s, block 4, 16 bits;  then a "vids" / "cvid" (Cinepak) stream header
```

An AVI stream header, converted into the game's own container: the file is a 0x1000-byte header (name, the two stream formats, the 320 x 240 x 24 Cinepak video's palette) followed by **64 KB blocks**. Every block starts with a 32-byte header; its dwords at `+8` and `+12` are, from the numbers, the byte offset of the block's audio inside the block and the audio's length in 4-byte frames:

| block | `+8` | `+12` | check |
|---|---|---|---|
| 0, 1 | 32 | 16376 | 32 + 16376 x 4 = 65536: all audio |
| 2 | 55532 | 2501 | 55532 + 2501 x 4 = 65536: video first, audio at the end |
| 3 | 37360 | 7044 | 37360 + 7044 x 4 = 65536 |

(The rest of a block is Cinepak video: classified by 4 KB page, blocks 0 and 1 are all audio and every later block is video pages followed by audio pages.) Concatenating the audio of the blocks in order gives **exactly the frame count in the header at `+0x2c`** for all four files (260190, 499785, 493920 and 1533202 frames: 11.8, 22.7, 22.4 and 69.5 s), the step between samples at the block seams is as small as inside a block (no seams), and the spectrograms show harmonic music with note onsets, a cymbal wash at the end of `WIN1`: it is right. `WIN1` is the same signal in both channels; the others are true stereo.

Whether the game draws the video is **untraced**: the ribbon sequence (`FUN_00430b10`, document 92) blits only the ribbon bitmap and pumps the stream (`FUN_004361c0`).

## Step 2: which file plays

`FUN_00430b10`, frame 0 (`DisasmForce.java 0x430c80 0x430cb0`):

```
00430c8f  MOV EAX,[0x00458fe8]            ; the tier, 0-3 (FUN_00430620, document 92)
00430c94  MOV ECX,dword ptr [EAX*4 + 0x44e110]     ; the tier's file name pointer
00430c9c  CALL 0x00435010                 ; open the stream
00430ca4  CALL 0x00435ee0                 ; start it
```

`DumpDwords.java 0x44e110 4` reads the four pointers `0x44e0c0`, `0x44e0b0`, `0x44e0a0`, `0x44e090`; the strings at those addresses (`0x44e090 + 0x10 * n`, decoded) are `TITLE\Win.stm`, `Win3.stm`, `Win2.stm`, `Win1.stm`. **So the tiers are 0 = `Win1`, 1 = `Win2`, 2 = `Win3`, 3 = `Win`**: document 92 listed them in the order they sit in memory, which is the reverse of the table's. The tier comes from the byte table at `0x44e120`, `{0,1,1,1,1,2,2,2,3,3}`, indexed by `[0x442fc0]`, clamped to 0-9 (`FUN_00430620`).

## Step 3: `[0x442fc0]` is the level's LEVL

Document 92 called it "a level byte, which field is untraced": it is `LEVL`, the level's difficulty number the port already reads (documents 73, 75). The map-chunk loader `FUN_00414130` compares each chunk's tag with the string at `0x44882c` (`LEVL`, document 11):

```c
if (bVar18) {                                  // the tag matched
    DAT_00442fc0 = local_10[uVar5 + 8] - 1;    // the chunk's payload byte, minus one
    if (DAT_00442fc0 < 9) DAT_0048b010 = DAT_0048b010 | 2;
    else                  DAT_00442fc0 = 8;
    break;
}
```

(Other writers: the game-setup dialog's field at `0x48b00a` minus one, `FUN_00421ba0`; the command line's `-l<n>`.) So **LEVL 0 plays `Win1` (11.8 s), LEVL 1-4 `Win2` (22.7 s), 5-7 `Win3` (22.4 s) and the last level, LEVL 8, the 69.5-second `Win`**. The level 1 of the campaign (LEVL 0) gets the short one.

## Step 4: how long the ribbon stays, and what follows it

From document 92: `FUN_00436520` returns the stream's "playing" flag; while it is set the ribbon stays; then the sequence fades out over 500 ms. When the sequence is over the win handler `0x4222a0` sets its state to -1 (`00422545  MOV dword ptr [0x00449518],0xffffffff`); a state above 6 is the handler's default branch (`0x4222b6`):

```
004222b6  PUSH 0 / PUSH 0 / CALL 0x0042fdd0        ; fade to black
004222c7  MOV dword ptr [0x00449510],0x422160       ; the game's per-tick handler becomes 0x422160
            ... re-disables the window's game menu items (messages 0x3e9 .. 0x401) ...
00422364  MOV byte ptr [0x00449500],0x2
```

`0x449510` is the pointer the process's main loop (`FUN_0041eef0`, its `PeekMessage` loop) calls once a pass: `(*PTR_LAB_00449510)(); FUN_004300e0(0);`. The new handler `0x422160` (`DisasmForce.java 0x422160 0x422250`) is the shell between games: it draws the front end's picture (`FUN_004304f0` with the resource at `0x449550` / `0x449560` / `0x449580` / `0x449594`, by the display mode), calls `FUN_00431820`, and when that has finished (`EAX == 0`) does `FUN_0040f1c0(0x11, 0x32, 0)`, **a music request for line `0x11`, the "Drums" line** (documents 71 and 98; its first track is the front end's), and hands over to `0x421fe0`, the front end's menu handler. **After a win the original returns to the title screen with its music.** The port has no front end.

## Applied in the port

```python
# tools/extract_win_jingles.py: the audio of each stream, in block order
for b in range((len(stm) - 0x1000) // 0x10000):
    o = 0x1000 + b * 0x10000
    off, frames = struct.unpack_from("<II", stm, o + 8)
    parts.append(stm[o + off: o + off + frames * 4])
assert len(b"".join(parts)) == struct.unpack_from("<I", stm, 0x2c)[0] * 4
```

It reads the file names and the tier table from RFIRE.BIN through `tools/rfexe.py` and writes `music/win_<tier>.ogg` and `music/jingles.json` into the pack.

```gdscript
# game/win_ribbon.gd
var tier := mini(int(by_levl[clampi(levl, 0, by_levl.size() - 1)]), tiers.size() - 1)     # FUN_00430620
...
	if _jingle != null and not _jingle_started and fade_in >= 1.0:
		_jingle_started = true   # the ribbon sequence (FUN_00430b10) starts the stream with the ribbon
		_player.stream = _jingle
		_player.play()
	if _out_t >= 0.0:            # the jingle has ended: the ribbon fades out over 500 ms, then `sequence_done`
```
```gdscript
# game/placeholder_hud.gd, show_win(): the ribbon and jingle take the level's LEVL; the restart hint comes when the sequence is over
	if _ribbon.start(winner_idx, mc.level.levl_value):
```

`tools/tests/win_jingle_check.gd` (9 checks: LEVL 0, 1-4, 5-7, 8, 9 and out-of-range pick the four jingles by their lengths; winner 1, the second player, drives the exact same sequence as winner 0; the jingle starts the instant the ribbon phase begins; the ribbon is held while it plays; the 500 ms fade-out; `sequence_done`). The level playthrough and the flag/pad checks still pass; a real run through the win prints `[win] jingle started` and `[win] sequence done` (`RF_DEBUG_MUSIC=1`).

## Addendum (issue #51): the four leftover items

All four resolved: start timing, volume and two-player coverage outright; the video stream was wrongly marked resolved in an earlier version of this addendum, then genuinely built after the correction (real-time Cinepak decode, `tools/tests/cinepak_decoder_check.gd`).

- **When exactly the jingle starts, fixed.** Rereading `FUN_00430b10`'s frame 0 (Step 3) shows the stream is opened and started (`FUN_00435010`/`FUN_00435ee0`) the *same frame* the bitmap is drawn, and the step table's own fade-in field (`entry+0xc`) is 0 -- the ribbon appears at once in the original, with no fade at all. The port's 0.5 s ribbon fade-in was already marked as its own invention (document 92), but it had also been used to gate the jingle's start, adding a full extra 0.5 s of silence nothing in the original has. `game/win_ribbon.gd` now starts the jingle the instant the ribbon phase begins (`_t >= FADE_OUT_S`), independent of its own cosmetic fade-in.
- **The jingle's volume, confirmed rather than untraced.** `FUN_004361c0` (the shared stream pump, also used by the boot slideshow per this document's Step 1) does tie the stream's volume to a shared fade variable (`DAT_0044e0d8`, hundredths of a dB, `(fade * 4000 >> 16) - 4000`, i.e. 0 dB at full fade down to -40 dB at black) through a vtable call on the AVI stream's own audio interface -- a *different* mechanism from document 100's `FUN_00423af0` (checked: the jingle's call site is not among its callers). But that fade variable is already at "full" (`0x10000`) by the time the ribbon sequence -- and so the jingle -- ever starts (states 1-2 finish fading it back up before state 4 begins), and doesn't move again until the jingle has already stopped playing (the ribbon's own fade-out only starts once `FUN_00436520` reports the stream silent). So this ducking mechanism exists in the shared code but is never audible for the win jingle specifically: it always plays at a plain, un-attenuated 0 dB. The port's existing 0 dB was already correct, not a guess.
- **The video stream: retracted, then built.** The original "confirmed unread" line was wrong, caught by the user, who had actually seen the original play video behind the ribbon. Re-tracing past `FUN_00435820` (which does only read the compressed sample, as said) found what it feeds: `FUN_00435b90`, called every frame from the same stream pump, walks the buffered sample list and calls `ICSendMessage(hic, 0x403c / 0x403e, ...)` per sample -- real ICM decompress messages, with frame-drop/catch-up bookkeeping -- unmistakably a real, timed video-decode pump, not a discard. `ICOpen`/`ICClose`/`ICSendMessage` are the only VFW imports (no `AVIStreamGetFrameOpen`/`ICDecompress`), so the game drives the codec directly. Given the user wanted this as a genuine engine capability (a shipped binary plus an unpack script, so the format itself should be something the engine understands, not a one-off transcode), issue #60 built a full real-time Cinepak decoder: `tools/extract_win_jingles.py` now also pulls each tier's raw Cinepak elementary stream (the container framing -- frame/strip/chunk headers, masked vs full codebook updates, verified against all four `Win*.stm` files pulled off the ISO) into `win_<tier>.cvid`; `game/cinepak_decoder.gd` decodes it (the codec itself is public, unrelated to Return Fire's own code, and was written from its own spec, not RFIRE.BIN) and was checked pixel-for-pixel against ffmpeg's own mature Cinepak decoder across all 1865 real frames of all four tiers -- zero error. `game/stm_video.gd` plays it back in sync with the jingle's own `AudioStreamPlayer` position (measured ~19 ms/frame on the longest tier, comfortably inline-decodable at 15 fps), and `game/win_ribbon.gd` shows it full-screen behind the ribbon, matching the original's inferred paint order. The original's own exact decompression *target* surface inside RFIRE.BIN was never pinned down (a `0x459c8c` buffer with no direct xrefs elsewhere, likely reached only through an indirect pointer) -- moot for the port, which decodes into its own buffer regardless.
- **Two-player wins, exercised.** `win_jingle_check.gd` now also drives `start(1, ...)` (the second player, green ribbon) through the same jingle-start and sequence-done checks as winner 0.
- **The front end** is unchanged: still a larger feature (title/menu screens), not a trace gap, per the issue itself.
- **A loss:** no ribbon, no jingle (document 95); unchanged. **The 10th LEVL:** still capped at 8, entry 9 never plays (unchanged, not a bug -- matches `FUN_00430620`'s own clamp).
