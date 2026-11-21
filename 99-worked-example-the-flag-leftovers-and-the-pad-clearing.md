# 99. Worked example: the flag's leftovers: its sound, the own-flag return, and what the lift does to things lying at the pad

> **Update ([document 176](176-deterministic-sim-21-dock-test-and-match-controller)):** the lift (`FUN_0042ec50`) scans the pad's cell and its eight neighbours (table 0x44df90): a mine there goes when its whole-unit squared distance (`FUN_0042cda0`) is under 400; any flag in those cells is returned or captured, with no distance test.

**Question:** the open list for the flag (issue #20) named a direction arrow, the own-flag return at the base, the flag sounds and the radar blip. Which of them are real, and what does the original do? Scripts and field names are in the [tracing cheat sheet](TRACING_CHEATSHEET).

## Two of the four were already done

- **The direction arrow:** document 57 said the Jeep's state handler "does the direction arrow"; [document 71](71-worked-example-jeep-compass-and-announcer) traced what that is: the Jeep panel's compass ring (the target cels 1969 / 1971), built in the port. The radar has no separate arrow for the Jeep (the Jeep's panel shows the compass, not the radar).
- **The radar blip:** the flag's pole-and-pennant blip, blinking every 15 ticks, is document 69 and is drawn by `game/radar_view.gd`.

## Step 1: the flag sound is `Ding`, played when a flag is taken, never when it is dropped

`FUN_00432d00`, the flag's object-collision callback (decompiled, `DecompileMany.java 0x00432d00 0x00432fa0`):

```c
if (other is a vehicle && it is a Jeep (record[0] == 1) && flag->touching = other, flag not carried, no dropper ...) {
    for (i = 0; i < 2; i++) if (DAT_0045ae48[i] && DAT_0045ae48[i]->carrier == other) return 0;   // already carries one
    FUN_004232d0(1, (int)PTR_PTR_0044b9c8, (int)other, 0);   // enqueue a sound on the Jeep
    FUN_0042cc50(flag, other);                                 // attach
    FUN_004295f0(other, flag);
}
```

`PTR_PTR_0044b9c8` is the pointer stored at `0x44b9c8` (`DumpDwords.java 0x44b9c8 12`): `0x44b670`, the **Ding** descriptor of document 82. `FindPointerRefsMulti.java 0044b9c8` finds four readers: the collision callback, the ruin's tile callback `FUN_00432d80` (document 67), and `FUN_00432e40` twice (the action button's two takes). So every way of taking a flag plays Ding on the Jeep. The drop branch of `FUN_00432e40` (`0x432e62`) calls `FUN_0040f2a0(carrier)` (it invalidates the music line's source serial, document 98) and `FUN_0042cc50(flag, 0)`: **no sound.**

## Step 2: the own-flag return, `FUN_0040e090`

`FUN_0040e090` is the Jeep's record `+0x258` (`FindPointerRefsMulti.java 0040e090` finds it at `0x445bf8`), the handler that runs when the Jeep docks. `DisasmForce.java 0x40e090 0x40e0e0`:

```
0040e097  MOV EAX,[ESI+0x10]                 ; the Jeep's player
0040e09a  MOV EAX,[EAX*4 + 0x45ae48]         ; that player's OWN pool's flag object
0040e0a3  JZ  skip
0040e0a5  CMP [EAX+0x2c],ESI ; JNZ skip      ; ... carried by this Jeep?
0040e0aa  PUSH 0,0,0x44b670,1 ; CALL 0x004232d0    ; Ding
0040e0c1  CALL 0x00432600                    ; FUN_00432600(player)
0040e0ca  CALL 0x0042f110                    ; then the dock itself (document 77)
```

`FUN_00432600(pool)` (decompiled) counts the pool's candidate tiles that are still intact buildings (coastal id 22, `(word & 0x3f80) == 0xb00`), and:

```c
if (intact == 0) {                          // none left: the flag is moved onto a random candidate tile
    pos = tile position of candidates[FUN_0041d3d0(count)];  FUN_0042c720(flag, pos);  return 0;
}
// otherwise a random intact candidate becomes the pool's active target again and the flag object is destroyed
DAT_0045ae50[pool] = that candidate;  FUN_0042c4d0(flag);  DAT_0045ae48[pool] = 0;  return 1;
```

It is the same function document 26 reads for the rotation of targets. One-player levels have an empty own pool, so the own flag never exists there; the port plays one side of two-player levels, where it can.

## Step 3: what the lift does to things at the pad, `FUN_0042ec50`

The lift objects' shared update (document 89: it runs every tick a dock or undock object is alive) begins by scanning the objects in the cells around the pad (`FUN_0042bd40` builds the cell list at `0x44df90`) and acts by class. `DisasmForce.java 0x42ec50 0x42edd0`:

```
class 10 (a mine):  if squared distance to the lift < 0x190 (20 units): mark it silent (obj+0xc |= 0x200), destroy it (FUN_0042c4d0), [0x458e38] = 1
class 12 (a flag):  if flag.pool == lift.team:  Ding (0x44b670), FUN_00432600(pool)       ; the pad's own flag lying here is returned
                    else:                       FUN_0040b370(lift.team)                    ; the OTHER team's flag here: the pad's team has won
class 17 (?):       if squared distance < (radius + 16)^2 (radius from its descriptor): destroy it and start an explosion (FUN_0042e080)
```

`FUN_0040b370` is `FUN_004225d0(winner)` (document 92): the capture. So **an enemy flag lying by your pad when you dock or undock is a win**, whether or not a Jeep carries it; the Jeep's own check (`FUN_0040d990`, document 57) is the other way to the same end. This is also what document 89's open item "`[0x458e38]`, set when the pad is cleared of class-10 objects" is: mines at the pad are removed.

## Applied in the port

```gdscript
func _attach_flag(flag: FlagMarker, v: Vehicle) -> void:
	flag.carrier = v
	flag.dropper = null
	v.sound_cue.emit("Ding")   # taken by touch, the ruin's callback or the action button; dropping is silent
```
```gdscript
func _do_dock() -> void:
	_return_own_flag(vehicle)   # FUN_0040e090 first returns its own team's flag if it carries it
	...
func _pad_clear() -> void:   # every frame the pad is open
	for m in mines.duplicate():
		if m.position.distance_squared_to(_pad_centre) < 0x190:
			mines.erase(m); mine_tiles.erase(_tile_of(m.position)); m.queue_free()
	...
		if idx == vehicle.player_index():
			vehicle.sound_cue.emit("Ding"); _return_flag(idx)
		else:
			_declare_win(vehicle.player_index()); return
```

`TargetPool.reactivate()` and `random_candidate()` are the two branches of `FUN_00432600`. `tools/tests/flag_pad_check.gd` (7 checks): taking a flag plays Ding; a closed pad clears nothing, an open one destroys the mine within 20 units and keeps the one 100 away; the other team's flag by the pad is a win for the pad's team; on a two-player level (RFMAP101) a Jeep docking with its own flag gets Ding, the flag is removed and a target is active again, and with no intact candidate the flag moves onto a candidate tile. The level playthrough, `dock_check`, `pad_hatch_check`, `ruin_access` and the behaviour trace check still pass.

## Not done / untraced

The following three items are now traced (issue #50); none needed a port change, for the reasons given.

- **Class 17, identified.** Every class table reachable from `FUN_0042c290`'s call sites was dumped (`0x4438e0`, class `0x11` = 17: init/destroy/update at `0x40ac00`/`0x40ac10`/`0x40ac20`). Its only creator, `FUN_0040ad10`, is called from two places: a vehicle's own state function (`FUN_0040cd00`, an unrelated death-adjacent path) and, far more clearly, **class 14's object-collision callback** (`FUN_00433c60`, whose class table `0x44eb38` sits in the same `0x433xxx` cluster as the explosion-script interpreter, document 50/51 -- the same functions that show up as callers of the shared RNG helper). That callback: on touching a vehicle, plays sound `0x44b718`, and **only on land, not in water**, spawns one of three team-coloured class-17 variants (`FUN_0041d3d0(3)`, table `0x4438b0`) with a 60-tick lifetime, then destroys itself. So: ~~class 14 is a small flying explosion-debris/shrapnel piece; class 17 is the short-lived ground-splash marker it leaves where it lands on a vehicle.~~ **Correction ([document 113](113-worked-example-the-originals-computer-opponents), [116](116-worked-example-the-infantry-and-their-grenades)): class 14's name string (`0x44e440`) is `MAN`: it is a foot soldier. "Touching a vehicle" is the soldier being run over (sound `ManCrush`), and class 17 (`Stay`) is the mark it leaves, so the pad-clearing sweep removes bodies, not shrapnel.** The original text, kept for the record: That also explains why the lift's own cleanup (Step 3) reuses the *exact* `0x444740`/`0x444840` ground-impact record pair and the same "radius < 16 -> shell-style" rule already found for the missile's own landing (document 61): a class-17 marker sitting near the pad is swept away by re-playing the same "something just landed here" effect a real impact would. The port does not model explosion shrapnel/debris at all, so there is nothing to destroy near the pad yet -- this closes the identification, not the feature gap.
- **"The cells around the pad", bounded, not solved bit-for-bit.** `FUN_0042bd40` (disassembled) is not a fixed 3x3 scan: it always tests the lift's own tile, then conditionally the tile above/below (and, symmetrically, one more test gated by a global flag) *only* when the lift's radius reaches past that tile's edge -- a tight, position- and radius-dependent expansion, not a blanket 3x3. The exact signed-comparison conditions were not fully pinned to the byte (a similar risk to `FUN_0042f5b0`'s earlier "compiler-garbled" caveat), but the practical question is moot either way: every class the lift acts on has its own small, fixed radius (mine 20 units, class 17 `radius+16`, both well under one 32-unit tile), and the port's `_pad_clear` already checks every live object's *direct* distance to the pad centre, unfiltered by tile membership. That is provably at least as inclusive as any tile-bounded scan for radii this small, so the 3x3 assumption's only possible failure mode (missing an object the original would have caught) cannot happen in the port.
- **The lift objects' lifetime, resolved by re-reading document 89.** `FUN_0042ec50` is shared by exactly two classes (both numbered 5): the undock and dock lift objects (document 89, Step 3), each created only at the start of its own rise/sink and self-destroying (`FUN_0042c0f0`) the instant that finishes. Document 89 already traced the undock object's creation point (`FUN_0042ee50`, called once the confirm script hands off after the hangar/choice screen) and lifetime (~107 ticks rising) precisely, and the dock object's symmetric ~70-tick sink. Neither exists during the choice screen itself -- that screen ends *before* the lift object is created. So "while the pad is open" was too broad a stand-in in one direction (the object doesn't live the whole time the hole is visible during a slow rise... it does, in fact, since `pad_open` in the port spans exactly that rise/sink window already) but the suspicion that it also spans the choice screen is now ruled out. The port's existing `pad_rising`/`pad_age` window already matches this; no change needed.

- A Jeep docking while carrying the *enemy* flag is covered by the capture (the Jeep is on its home art first); the port's placeholder that drops any carried flag at the dock stays for the cases nothing traced covers.
- `FUN_0040f2a0` (the music's source-serial invalidation on a drop) is not applied; document 98's source-object rule is not modelled either.

**Next:** issues #19 (the victory jingle) and #32 (the frame-by-frame comparison).
