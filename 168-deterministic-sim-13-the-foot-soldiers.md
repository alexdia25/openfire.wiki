# 168. Deterministic sim 13: the foot soldiers in 16.16 (stage S5.5c)

**Question:** how does the foot soldier (class 14, "MAN") step on the original's integers? And what changes when the port steps it the same way ([document 155](155-design-a-deterministic-fixed-point-simulation), issue [#133](https://github.com/alexdia25/openfire/issues/133))?

**The deterministic simulation series:** [document 155](155-design-a-deterministic-fixed-point-simulation) is the plan. Documents [156](156-deterministic-sim-1-the-harness) to [160](160-deterministic-sim-5-sim-state-out-of-the-scene-nodes) are stages S0 to S4. Documents [161](161-deterministic-sim-6-vehicle-movement) to [165](165-deterministic-sim-10-damage-fuel-and-ammunition) are S5.1 to S5.4. [Document 166](166-deterministic-sim-11-mines-gates-flags-and-the-edge-guard) is S5.5a (the mine, the gate, the flag and the edge guard) and [document 167](167-deterministic-sim-12-the-gun-turrets) is S5.5b (the gun turrets). This is S5.5c; the Drones are S5.5d.

The soldier was first traced in [document 116](116-worked-example-the-infantry-and-their-grenades) and built from it (issue [#74](https://github.com/alexdia25/openfire/issues/74)). This document re-reads its behaviours, its animation, its release from a building and the random-number function under all of them, for their exact integer form. It found seven things the port did differently, three of them bugs in the original that the port now keeps. Document 116 is updated.

## Glossary

| Term | Meaning |
|---|---|
| **16.16**, **raw** | As in [document 161](161-deterministic-sim-6-vehicle-movement): 0x10000 is one unit. A **raw unit** is 1/65536. |
| **angle** | 22 bits: 0x400000 is a full turn, 0 is north, clockwise. A **step** is 0x10000 (5.625 degrees, 1/64 of a turn). |
| **row** | One of the 64 heading rows at `0x481390` (the unit vector of a whole step), picked by `angle >> 16`. |
| **`rand(n)`** | `FUN_0041d3d0`, the game's dice on the C runtime's `rand` (the match's `CrtRand`, [document 158](158-deterministic-sim-3-the-sims-own-random-numbers)). |
| **the move test** | `FUN_0042c830(obj, delta)`: tries the object at its place plus `delta` against the cells round it; the object's callbacks decide what blocks. Returns 0 and moves the object if nothing blocked. `FUN_0042bd40(obj)` is the same test in place. |
| **met tile**, **met object** | What the soldier's callbacks wrote during the last test: the tile in `obj+0x68`, the object in `obj+0x58`. `DAT_0047c918` is the last shape any pair test met. |
| **passing** | The soldier's flag `0x1000000` (`obj+0xc`): its callbacks still note tiles and objects but block for nothing but a vehicle. |
| **view** | A float property that reads an integer one (`position` of `pos_fx`), kept for drawing and the tests. |

## The answer, up front

1. **The soldier is integers now:** `pos_fx`, `heading_fx` (22 bits), `phase_fx` (the animation frame, 16.16) and whole-tick clocks `now`, `_timer`, `undrawn`. `position`, `heading` and `phase` stay as views.
2. **It walks along the exact bearing.** `FUN_00422e70` (the bearing) is the 22-bit arctangent, not whole steps. The soldier faces `bearing + 0x200000 + offset << 16` and steps `mul(0x3333, row)`. The port had rounded the bearing down to a step.
3. **Due west slides north.** Blocked by a tile it is beside in x, the soldier slides north when its heading is above `0x2fffff` or below `0x100000`. The port's test was `> 48` steps, which sent a soldier heading exactly west (48) south.
4. **Born inside a tile, it walks out.** `FUN_00434460` steps along the heading 4 units at a time, with the passing flag set, until a step meets no tile. The port stepped once.
5. **The "walk away from home" behaviour is dead code.** `FUN_00434460` would set `FUN_004345d0` only when the met tile is non-zero, but its own loop has just ended because it is zero. The port had a HOME state; it is gone.
6. **The throw rolls the dice four times even when the scatter is 0.** `rand(d >> 18)` is called four times, also when `d >> 18` is 0. The port skipped the rolls under 4 units, which shifted the match's random numbers.
7. **`rand(n)` is a 32-bit product.** `FUN_0041d3d0` computes `((2 * rand * n) mod 2^32) >> 16`, so its answer is always below 65536. `CrtRand.below` now cuts the same way. One consequence is an original bug: a building's soldiers are released with a y scatter of `rand(-top) & 0xffff0000`, which is **always 0**, so every soldier of a building stands on the same row (point 9 of the golden check).
8. **The animation wraps exactly as `FUN_00433ab0`.** Walking takes the remainder at frame 6; wading and standing in water wrap inside their frame ranges by masks; the frame is the phase's high half.
9. **No pack-format change.** The pack's speed and frame rate (0.1999969 units a tick) are exactly 0x3333.

## Step 1: `rand(n)`, `FUN_0041d3d0`

```asm
; FUN_0041d3d0(n)
0041d3d3  CALL 0x00437340        ; rand: 0 .. 0x7fff
0041d3d8  SHL  EAX,0x11          ; r = rand << 17
0041d3de  MOV  EDX,EAX
0041d3e0  AND  EAX,0xffff        ; lo = r & 0xffff: always 0 (the low 17 bits are clear)
0041d3e5  SHR  EDX,0x10          ; hi = r >> 16 = 2 * rand
0041d3e9  IMUL EAX,ECX           ; lo * n
0041d3ec  IMUL EDX,ECX           ; hi * n, 32 bits: the high bits are lost
0041d3ef  SHR  EAX,0x10
0041d3f2  ADD  EAX,EDX
0041d3f4  SHR  EAX,0x10          ; unsigned: the answer is below 0x10000
```

*Translation:* the function splits `rand << 17` into halves and multiplies each by `n` with a 32-bit `IMUL`. The low half is always 0, so the answer is `((2 * rand * n) mod 2^32) >> 16`. For `n` up to 65537 this is the expected `rand * n / 32768`, below `n`. Above that the product wraps, and the answer is never 65536 or more. The soldier code calls it with a large argument in one place: the building release's y roll, which is passed a raw 16.16 number.

```gdscript
# game/crt_rand.gd
func below(n: int) -> int:
	return (((next() & 0x7FFF) * 2 * n) & 0xFFFFFFFF) >> 16
```

## Step 2: the release from a building, `FUN_00434980`

```c
team = (*tile & 0xc000) >> 14;  if (entry[3] & 0x8000) team ^= 1;
n = ((entry[3] & 0xf00000) >> 20) - ((entry[3] & 0xf0000) >> 16);
if (n < 1) return 0;
count = n + FUN_0041d3d0(n);
FUN_0042e480(tile, &c);                                   // the tile's centre, 16.16, no decoration jitter
shape = entry[2]->+8;                                      // the building's first shape
if (shape != 0) {
    c.x += shape->off.x;  c.y += shape->off.y;
    for (; count > 0; count--) {
        rx = FUN_0041d3d0((shape->box.right - shape->box.left) >> 17);   // half the width, in whole units
        ry = FUN_0041d3d0(-shape->box.top);                              // the raw 16.16 number
        FUN_0042c290(0x44eb38, team, c.x + shape->box.left + rx * 0x10000, c.y - (ry & 0xffff0000), 0, 0);
    }
}
else for (; count > 0; count--) FUN_0042c290(0x44eb38, team, c.x, c.y, 0, 0);
```

*Translation:* x is the box's left edge plus a whole number of units across the left half of the box. y was meant to be "up by a random whole number of units within the box's top", but `rand` of a raw number is below 65536 (Step 1), so `ry & 0xffff0000` is 0. All soldiers of a building start on the row of the shape's origin. [Document 116](116-worked-example-the-infantry-and-their-grenades) had read this as "scatter over the footprint" and the port scattered in y.

```gdscript
# game/match_controller.gd, _release_soldiers
var c := Vector2i(t.x * CELL_FX + 0x100000, t.y * CELL_FX + 0x100000)
...
	var sh := Collision.shape_fx(shapes[0])
	var box: PackedInt32Array = sh["box"]
	var base: Vector2i = c + (sh["off"] as Vector2i)
	var rx := rng.below((box[2] - box[0]) >> 17)
	var ry := rng.below(-box[1])
	at = Vector2i(Fx.wrap32(base.x + box[0] + (rx << 16)), Fx.wrap32(base.y - (ry & 0xffff0000)))
_new_soldier(at, side)
```

## Step 3: getting out, `FUN_00434460`

```c
obj->+0x68 = 0;  obj->+0x58 = 0;
FUN_0042bd40(obj);                                     // the move test in place
tile = obj->+0x68;
if (tile != 0) step = (row(obj->heading).x << 2, row(obj->heading).y << 2, 0);   // 4 units along the heading
obj->+0xc |= 0x1000000;                                // passing
while (tile != 0) {
    obj->+0x68 = 0;  obj->+0x58 = 0;
    FUN_0042c830(obj, &step);
    tile = obj->+0x68;
}
obj->+0xc &= ~0x1000000;
other = obj->+0x58;
if (other != 0) {
    if (other->class->id != 0xe) { obj->behaviour = 0; return 1; }   // not a soldier: removed
    for (i = 0; ; i++) {
        d = other->pos - obj->pos + offsets[i];          // 0x44ead8: (-4,0) (4,0) (-4,-3) (4,-3) (0,-3) (-4,1) (4,1) (0,1)
        if (FUN_0042c830(obj, &d) == 0) break;
        obj->+0x68 = 0;  obj->+0x58 = 0;
        if (FUN_0042c830(obj, &d) == 0) break;           // the same place again
        if (i >= 7) { obj->behaviour = 0; return 1; }
    }
}
obj->behaviour = FUN_00434350;                         // ACQUIRE
return 1;
```

*Translation:* a soldier born inside a tile's shape walks out along its heading, 4 units at a time, until a step lands clear. With the passing flag only a vehicle stops a step (and crushes it). Then, if an object was met on the last test: a soldier means "try the 8 places round it, the first free one wins"; anything else, or no free place, removes the new soldier. The second test of the same place cannot give another answer, so the port tests once.

**Why `FUN_004345d0` is never reached.** The code that would set it (address `0x4345ab`) runs only when `obj+0x68` is non-zero after the loop. The loop above exits only when it is zero. `FindDataXrefs.java` finds no other reference to `0x4345d0`. So the original's "walk away from the building for 120 ticks" is unreachable; the port's HOME state, built from [document 116](116-worked-example-the-infantry-and-their-grenades)'s reading, is removed.

```gdscript
# game/soldier.gd
func _first() -> bool:
	_test(pos_fx)
	if finished:
		return true
	if _met_tile != null:
		var d := Vehicle.dir_fx(heading_fx)
		var step := Vector2i(d.x << 2, d.y << 2)
		for _n in 256:   # the original loops until clear; a soldier is never 1024 units deep in tiles
			pos_fx = Vector2i(Fx.wrap32(pos_fx.x + step.x), Fx.wrap32(pos_fx.y + step.y))
			_test(pos_fx, true)
			if finished:
				return true
			if _met_tile == null:
				break
	if _met_object != null:
		if not (_met_object is Soldier):
			finished = true
			return true
		var other_at := _met_object_at
		var placed := false
		for off in cfg.get("separation_offsets", []):
			var to := Vector2i(Fx.wrap32(other_at.x + Pack.fx(off[0])), Fx.wrap32(other_at.y + Pack.fx(off[1])))
			var blocked := _test(to)   # the original tests the same place twice; the answer cannot change in between
			if finished:
				return true
			if not blocked:
				pos_fx = to
				placed = true
				break
		if not placed:
			finished = true
			return true
	state = State.ACQUIRE
	return true
```

The world side is `MatchController._soldier_probe`: per cell of the scan (reach 4 units, the draw descriptor `0x44e928`'s `+0xc`), the tile's shape chain, then the vehicles (a crush), the gate's bars and the other soldiers. It returns the met tile's centre, the last shape met, and the met object and its position.

## Step 4: ACQUIRE, `FUN_00434350`, and the distance

```c
best = 0;  best_d = 0x7fffffff;
for each vehicle v:  { d = FUN_0042cd70(obj, v);  if (d < best_d) { best_d = d; best = v; } }
obj->+0x2c = best;
obj->behaviour = (best != 0 && best_d <= 0x1000000) ? FUN_00433d80 : FUN_00433d40;    // WALK within 256 units, else IDLE
obj->+0x60 = now + FUN_0041d3d0(90) + 30;
if (walking) obj->+0x71 = FUN_0041d3d0(5) - 2;           // the one-tick steering offset
return 1;
```

*Translation:* `FUN_0042cd70` is the whole-unit distance of [document 167](167-deterministic-sim-12-the-gun-turrets): each difference (vehicle minus soldier) is shifted down to whole units before squaring, so 256.5 units east is 256 (walk) and 256.5 units west is 257 (stand). The port already had the order; it now uses `Projectile.distance_fx`.

## Step 5: WALK, `FUN_00433d80`

```c
if (target == 0 || obj->+0x60 < now) {
    if (target != 0 && target->team != obj->team && obj->grenades > 0 && !FUN_0042f280(obj) && FUN_0041d3d0(3) == 0) {
        d = FUN_0042cd70();
        if (d < 0x600000 && 0x400000 < d) { obj->behaviour = FUN_00434220; return 1; }     // THROW
    }
    obj->behaviour = FUN_00434350;  return 1;                                               // ACQUIRE
}
h = (obj->+0x71 + 0x20) * 0x10000 + FUN_00422e70(&obj->pos, &target->pos) & 0x3fffff;    // the exact bearing + a half turn
obj->+0x73 = FUN_0042f280(obj);                         // water, where it stands BEFORE the step
s = 0x3333 * dt;
obj->heading = h;
moved = FUN_0042c830(obj, (mul(s, row(h).x), mul(s, row(h).y), 0)) == 0;   // clears +0x68, +0x71, +0x58 first
if (!moved && obj->+0x68 != 0 && DAT_0047c918 != 0) {                         // a tile blocked
    o = FUN_0042e480(obj->+0x68) + DAT_0047c918->off;
    if (obj->x < box.left + o.x || box.right + o.x < obj->x)                    // beside it in x
        moved = step(h > 0x2fffff || h < 0x100000 ? 0 : 0x200000);              // north or south
    if (!moved && (obj->y < DAT_0047c918->box.top + o.y || DAT_0047c918->box.bottom + o.y < obj->y))   // re-read
        moved = step(h >= 0x200000 ? 0x300000 : 0x100000);                      // west or east
}
else if (!moved && obj->+0x58 != 0) {                                          // an object blocked
    a = FUN_00422e70(&obj->pos, &obj->+0x58->pos) + 0x200000;                   // away from it
    for c in (a, a + 0x100000, a + 0x300000)
        if ((h - c) & 0x3fffff is outside (0x100000, 0x300000)) { moved = step(c); if (moved) break; }
}
obj->anim = moved ? (obj->+0x73 ? 3 : 0) : (obj->+0x73 ? 4 : 1);
if (!moved && target->team != obj->team && obj->grenades > 0 && obj->phase == 0x90000 && obj->anim == 1
    && FUN_0042cd70() < 0x600000) { obj->behaviour = FUN_00434220; return 1; }      // cornered: throw, no dice
return 0;
```

*Translation:* the heading is the exact bearing from the vehicle, turned a half turn (away), plus the steering offset for one tick. The step is the speed times the row of the heading's whole step. Blocked by a tile, the soldier works out the tile's box from the tile's centre and the last shape the test met. If it is beside the box in x, it tries north or south; if it is beside it in y (the shape re-read, since the first slide's test may have met another), west or east. Blocked by an object, it tries away from it, then a quarter turn either side, each only when that direction is within a quarter turn of where it wanted to go. The animation uses the water flag of where the soldier stood before the step.

```gdscript
# game/soldier.gd
func _walk(ticks: int) -> bool:
	if target == null or _timer < now:
		if _hostile() and grenades > 0 and not _wet() and rng.below(3) == 0:
			var d := _dist()
			if d < _fx("throw_max", 96.0) and _fx("throw_min", 64.0) < d:
				state = State.THROW
				return true
		state = State.ACQUIRE
		return true
	var away := ((jitter + 32) << 16) + Projectile.bearing_fx(pos_fx, target.get("pos_fx"))
	in_water = _wet()   # obj+0x73, where it stands before the step: the animation below uses it
	jitter = 0          # obj+0x71 is cleared by every step it tries
	var moved := _slide(away & 0x3fffff, ticks)
	if finished:
		return false
	_set_walk_anim(moved)
	if not moved and _hostile() and grenades > 0 and phase_fx == 0x90000 and anim == Anim.STAND and _dist() < _fx("throw_max", 96.0):
		state = State.THROW
		return true
	return false


func _slide(h: int, ticks: int) -> bool:
	if _step(h, ticks):
		return true
	if finished:
		return false
	if _met_tile != null:
		var c: Vector2i = _met_tile
		var o: Vector2i = c + (_met_shape["off"] as Vector2i)
		var box: PackedInt32Array = _met_shape["box"]
		if pos_fx.x < box[0] + o.x or box[2] + o.x < pos_fx.x:
			var hh := 0 if (h > 0x2fffff or h < 0x100000) else 0x200000
			if _step(hh, ticks):
				return true
			if finished:
				return false
		box = _met_shape["box"]   # DAT_0047c918 read again
		if pos_fx.y < box[1] + o.y or box[3] + o.y < pos_fx.y:
			if _step(0x300000 if h >= 0x200000 else 0x100000, ticks):
				return true
		return false
	if _met_object != null:
		var away := (Projectile.bearing_fx(pos_fx, _met_object_at) + 0x200000) & 0x3fffff
		for c in [away, (away + 0x100000) & 0x3fffff, (away + 0x300000) & 0x3fffff]:
			var d: int = (h - int(c)) & 0x3fffff
			if d > 0x300000 or d < 0x100000:
				if _step(int(c), ticks):
					return true
				if finished:
					return false
	return false
```

`_step(h, ticks)` is `FUN_004341c0`: face `h`, then the move test of `mul(0x3333 * ticks, row(h))`.

**The cornered throw** ([document 116](116-worked-example-the-infantry-and-their-grenades) left it "read, not understood"): `anim == 1` is STAND on land after a blocked step, and the phase reaches exactly `0x90000` when the STAND animation has run to its end (Step 7). So a soldier that has been stuck for about 15 ticks, on land, with an enemy within 96 units, throws without the 1-in-3 roll and without the 64-unit minimum.

## Step 6: THROW, `FUN_00434220`

```c
if (target == 0) { obj->behaviour = FUN_00434350; return 1; }
obj->anim = 2;
if (obj->phase < 0x60001) {
    obj->grenades--;
    r = FUN_0041d3d0(60);
    obj->phase = 0x60000;
    obj->behaviour = FUN_00434320;                         // PAUSE
    obj->+0x60 = now + r + 120;
    aim = target->pos;
    d = FUN_0042cd70();
    if (0x600000 < d) { obj->behaviour = FUN_00434350; return 1; }
    s = d >> 18;                                           // a quarter of the whole-unit distance
    aim.x += (FUN_0041d3d0(s) - FUN_0041d3d0(s)) * 0x10000;
    aim.y += (FUN_0041d3d0(s) - FUN_0041d3d0(s)) * 0x10000;
    FUN_004159a0(obj, 0, &aim);                            // the grenade, from the soldier's own place and height
}
return 0;
```

*Translation:* the four rolls happen whatever `s` is. `rand(0)` still draws a number from the C runtime (and answers 0), so a soldier closer than 4 units advances the match's random numbers four times. `FUN_004159a0` reads only the aim's x and y.

```gdscript
func _throw() -> bool:
	if target == null:
		state = State.ACQUIRE
		return true
	anim = Anim.THROW
	if phase_fx <= 0x60000:
		grenades -= 1
		var r := rng.below(_i("pause_random", 60))
		phase_fx = 0x60000
		state = State.PAUSE
		_timer = now + r + _i("pause_ticks", 120)
		var aim: Vector2i = target.get("pos_fx")
		var d := _dist()
		if d > _fx("throw_max", 96.0):
			state = State.ACQUIRE
			return true
		var s := d >> 18
		var ax := rng.below(s)
		ax -= rng.below(s)
		var ay := rng.below(s)
		ay -= rng.below(s)
		aim = Vector2i(Fx.wrap32(aim.x + (ax << 16)), Fx.wrap32(aim.y + (ay << 16)))
		if thrower.is_valid():
			thrower.call(self, aim)
	return false
```

`MatchController._soldier_throw` launches it with `Projectile.start_lob_fx(s.pos_fx, 0, aim)`, the same lob as the Jeep's ([document 61](61-worked-example-jeep-missile)).

## Step 7: the tick and the animation, `FUN_00433ab0`

```c
do {
    if (obj->behaviour == 0) { FUN_0042c0f0(obj); return; }   // removed
    chain = obj->behaviour(obj, chain);
} while (chain != 0);
if (obj->+0x5c + 0x78 < now) { FUN_0042c0f0(obj); return; }  // not drawn for 120 ticks
u = obj->phase + 0x3333 * dt;
switch (obj->anim) {
case 0: obj->phase = u > 0x5ffff ? u % 0x60000 : u;  break;                          // walk: frames 0-5
case 1: obj->phase = u > 0x8ffff ? 0x90000 : u;  break;                              // stand: on to 9 and stop
case 2: obj->phase = phase < 0x60000 ? min(u, 0x60000) : max(phase - 0x3333 * dt, 0x60000);  break;  // throw: back to 6
case 3: if (u > 0x11ffff) u -= (u - 0xa0000) & 0xfff80000;  obj->phase = max(u, 0xa0000);  break;     // wade: 10-17
case 4: if (u > 0x13ffff) u -= (u - 0x120000) & 0xfffe0000; obj->phase = max(u, 0x120000); break;    // wade standing: 18-19
default: obj->anim = 0;  obj->phase = 0;
}
```

*Translation:* the masks take whole multiples of 8 frames (`0x80000`) and 2 frames (`0x20000`) off the part above the range's first frame. Cases 3 and 4 also switch the draw descriptor to `0x44e9c0` (the ripple). The port's `_animate` is the same switch, line for line; its draw octant is `FUN_00433950`'s `((heading + 0x40000) & 0x380000) >> 19`.

```gdscript
func _animate(ticks: int) -> void:
	var step := _rate_fx * ticks
	var u := phase_fx + step
	match anim:
		Anim.WALK:
			phase_fx = u % 0x60000 if u > 0x5ffff else u
		Anim.STAND:
			phase_fx = 0x90000 if u > 0x8ffff else u
		Anim.THROW:
			if phase_fx < 0x60000:
				phase_fx = mini(u, 0x60000)
			else:
				phase_fx = maxi(phase_fx - step, 0x60000)
		Anim.WADE:
			if u > 0x11ffff:
				u -= (u - 0xa0000) & 0xfff80000
			phase_fx = maxi(u, 0xa0000)
		Anim.WADE_STAND:
			if u > 0x13ffff:
				u -= (u - 0x120000) & 0xfffe0000
			phase_fx = maxi(u, 0x120000)
		_:
			anim = Anim.WALK
			phase_fx = 0
```

## Step 8: the soldier in the rest of the world

- **Shells** now meet soldiers inside `shell_hits_fx`, the integer shot test of [document 164](164-deterministic-sim-9-collision): each scanned cell adds a `{"soldier": s}` hit for every soldier in it whose shape the shot's move meets (the shooter excluded). `_apply_shell_hits` kills it with the small-explosion effect. The old float check `_shell_hits_soldier` is gone, so a turret's or Drone's tracer now sees a soldier as an object (answer 0, as `FUN_00415060` gives).
- **Crushing** (`FUN_00433c60`): a vehicle whose chain meets the soldier's, or the soldier walking into a vehicle, removes it. Both are `Collision.chains_hit_fx` now.
- **The crewman** of a wreck steps out along the wreck's heading less a quarter turn, `3 * row` at a time.
- `SimHash` skips the soldier's float views.

## The golden check

Six scenes on RFMAP001 with the match seed fixed, logging every soldier's position, heading, state, animation and grenades every tick, and every throw:
- a Tank standing among released soldiers (own side, and enemy, near and far);
- an enemy Tank driving past a building that releases them;
- a squad of six placed directly near tile (79, 68), with a Tank standing and driving.

Before and after:
1. **Release positions:** every soldier of a building now starts on one row (the y roll is 0), so they crowd. FIRST then places each on one of the 8 places round the one under it, or removes it. The ±4-unit places always touch the other soldier's 4-unit-wide box (touching counts in the box test), so they are blocked; only the rows above and below can be free. In the own-side scene 14 are created and 3 survive the first tick (all 14 did before). In the driving scene 15 are created against 66: fewer soldiers means fewer grenade hits on the building, and the old run's chain of releases does not happen.
2. **Directly placed soldiers:** positions differ from the old run by under 1 to about 7 units over the first thousand ticks: the exact bearing against the whole step.
3. **Soldier 4** of the squad is born inside a tile's shape. The old code stepped 4 units once and went HOME, then threw at tick 335. The new one walks about 16 units out until clear, never meets the HOME code, and does not throw. From there the match's random numbers are drawn in a different order and the later states differ (from tick 1000 or so).
4. **Throws:** enemy-near 3 against 3; enemy-driving 17 against 15; squad standing 15 against 14; squad driving 4 against 3.

Every difference above is one of the seven findings; none is unexplained.

## Tests

- New engine check `soldier_fx_check`:
  - `CrtRand.below` against the 32-bit product for 2000 rolls, and always below 0x10000;
  - the walk heading is the exact bearing plus a half turn and the offset; one step is `mul(0x3333, row)`; the offset is used once;
  - the water flag is read before the step;
  - born 10 units deep in a tile: three 4-unit steps out, the first test blocking and the rest passing, then no HOME;
  - the 8 places: ±4 blocked, (0, -3) taken; no free place or a non-soldier removes it;
  - due west blocked by a tile slides north;
  - 256.5 units east walks, 257 stands, 256.5 west stands;
  - the throw at 2 units lands on the target after 1 + 4 rolls; at 80 units it scatters by whole units under 20;
  - each animation case's wrap, and the draw octants.
- `soldier_check` uses the 16.16 fields, `bearing_fx` and `dir_fx`, and the integer shot test.
- `determinism_check` places its squad in 16.16. `SimHash` no longer passes an empty packed array to the hashing context (which refused it with an error, though the hash was the same).
- `float_lint_check`: `soldier.gd` drops from 72 floats to 17 and from 7 maths calls to 0; `match_controller.gd` from 444 to 400; `drone.gd` gains 3, because the float `step_vector` moved there from `Soldier` (until S5.5d). 1868 uses in all to 1728.
- Engine 60 of 60, openfire 73 of 73.

## Known differences from the original, kept

- **The crewman's wreck test** (`FUN_0041e4c0`) still overlaps the wreck's float polygon; the wreck is a later stage.
- **The explosion box** that kills soldiers in a blast (`_box_kill_soldiers`) is still floats, as `ExplosionBox` is.
- **The order of objects inside a cell** is not the original's linked list: the probe meets vehicles, then the gate, then soldiers. It matters only when a move meets two objects at once.
- **The soldier's probe** does not meet wrecks or mines.
- **"Drawn"** is still the port's stand-in (within 512 units of a live vehicle, issue #74), not the draw callback's stamp.
- **The behaviour loop** stops after 8 behaviours in one tick; the original has no cap, but its behaviours never chain that long (each chain ends in a behaviour that returns 0 once its timer is set).
- **Off the map blocks** in the port; the original's maps are walled by their border tiles.
- **The throw sound** is picked with the effects' random numbers (`FxRand`, [document 158](158-deterministic-sim-3-the-sims-own-random-numbers)). `FUN_004159a0` draws it from the game's `rand(3)`, so the original's stream has one more roll per grenade than the port's.

## Where the code is

- Engine `game/soldier.gd`: `pos_fx`, `heading_fx`, `phase_fx`, `tick`, `_test`, `_step`, `_first`, `_acquire`, `_idle`, `_walk`, `_slide`, `_throw`, `_pause`, `_animate`, `draw_frame`.
- Engine `game/crt_rand.gd`: `below`.
- Engine `game/match_controller.gd`: `_release_soldiers`, `_new_soldier`, `_soldier_probe`, `_soldier_chain`, `_update_soldiers`, `_soldier_undrawn`, `_spawn_crewman`, `_soldier_vs_vehicles`, `_soldier_throw`, `shell_hits_fx`, `_apply_shell_hits`.
- Engine `game/drone.gd`: `step_vector` (the float step, moved from `Soldier`).
- Engine `tests/soldier_fx_check.gd`.

Commits: engine `fbc49ba`, openfire `fe20339`.

**Next: S5.5d, the Drones ([document 169](169-deterministic-sim-14-the-drones)).**
