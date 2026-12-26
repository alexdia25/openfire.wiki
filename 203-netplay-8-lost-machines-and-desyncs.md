# 203. Netplay 8: lost machines, desyncs and statistics (N7, issue #155)

**Question:** up to [document 201](201-netplay-7-room-codes) a netplay match works as long as every machine stays. If one closes its laptop, the others' matches stop a few ticks later and stand still for ever. If two machines ever compute different matches, each only counts it and plays on. And nobody can say afterwards how good the link was. What should happen when a machine goes away, how do the others keep playing *the same* match without it, and what does a desync leave behind that lets us find its cause (issue [#155](https://github.com/alexdia25/openfire/issues/155), stage N7; tracking [#43](https://github.com/alexdia25/openfire/issues/43))?

**The netplay series:** [195](195-netplay-1-the-plan) is the plan (stages N1 to N8); [196](196-netplay-2-save-and-restore) is N1, save and restore; [197](197-netplay-3-the-rollback-session) is N2, the rollback session; [198](198-netplay-4-webrtc-and-link-codes) is N3, WebRTC and link codes; [199](199-netplay-5-the-handshake) is N4, the handshake; [200](200-netplay-6-the-room) is N5, the room; [201](201-netplay-7-room-codes) is N6, room codes. This document is **N7**. All of it is port code: Return Fire has nothing like it.

## Glossary

| Term | Meaning |
|---|---|
| **word** | One player's input for one tick, 32 bits ([document 197](197-netplay-3-the-rollback-session)). |
| **confirmed tick** | A tick for which a machine has every player's word, so it is run for good. |
| **away** | A machine whose link is down, or that sent nothing for 3 seconds. The match waits for it. |
| **gone** | A machine the others stopped waiting for. |
| **policy** | The host's choice in the room of what happens to a gone machine's players: `computer`, `out` or `end`. |
| **cut** | Per player of a gone machine, the last tick for which its own words count. |
| **arbiter** | The machine that settles what happens to a gone one: the lowest-numbered machine that is not away. |
| **hand-over** | Giving a gone machine's players to another machine, just before the tick after the cut. |
| **desync** | Two machines' hashes of the same confirmed tick differ: they no longer run the same match. |

## The answer, up front

1. **The match already pauses by itself.** No words from a machine means no confirmed ticks, and a session runs at most `window` ticks past the last one. N7 adds the message on screen, with a countdown.
2. **Coming back in time costs nothing.** Every packet carries every word not yet acknowledged, so once packets flow again the match goes on from where it stood. A broken browser link is made again through the room server.
3. **A machine that stays away is given up on the same tick everywhere.** The machines left may have received different last words of it. One of them, the arbiter, asks all the others, takes the most anyone has, and tells everyone.
4. **The policy then decides:** a computer player takes over (the default), its players are out, or the match ends.
5. **The host is not special.** If the host goes, the next machine is the arbiter and runs the host's computer players too.
6. **A desync stops the match on every machine, and each writes a report:** the setup, every word, and the hash part by part, so it names the variables that differ and can be played again offline.
7. **Statistics** go to the log every 10 seconds: round trips measured on the match's own packets, and how many rollbacks there were and how long.

## Giving a machine up

The hard part is not noticing. It is that the machines left must agree. Say machine 3's last packet reached the host but not machine 2: the host has its words through tick 159, machine 2 only through tick 155. If each simply put a computer player in from the first tick it is missing, the two would play different matches.

![The host and machine 2 stop hearing machine 3 and pause with a countdown; after the time limit the host, as arbiter, asks machine 2 what it has of machine 3's words, machine 2 stops taking more and answers through tick 155, the host has them through tick 159 and so makes 159 the cut and sends the decision with the words up to it, repeating it until machine 2 acknowledges; both hand player 3 over just before tick 160 and play on](images/203-giving-up.svg)

<details><summary>Mermaid source</summary>

```mermaid
sequenceDiagram
  participant A as Host (arbiter)
  participant B as Machine 2
  participant C as Machine 3
  C-xB: its last packets are lost
  C-xA: then the link to the host goes too
  Note over A,B: both stop confirming ticks and show the countdown
  Note over A,B: the time limit passes
  A->>B: match_ask {peer 3}
  Note over B: takes no more words of machine 3
  B->>A: match_have {through 155}
  Note over A: has them through 159, so the cut is 159
  A->>B: match_drop {cut 159, the words up to it, role}
  B->>A: match_ack
  Note over A,B: both hand player 3 over just before tick 160
```

</details>

The cut is safe because no machine can have *confirmed* a tick past it: that would need a word nobody has. A machine may have run past it on guesses, and then it goes back as for any wrong guess. The hand-over itself is an event tied to a tick, so it happens again if that tick is run again:

```gdscript
# addons/openfire_engine/game/net/net_session.gd
func hand_over(peer: int, players: Dictionary, to: int) -> void:
	if gone.has(peer):
		return
	gone[peer] = true
	for p in players:
		var d: Dictionary = players[p]
		var cut: int = d["cut"]
		var w: Array = d["words"]
		for k in w.size():
			_receive_word(p, int(d["from"]) + k, int(w[k]))
		owner[p] = to
		for q in peer_count:
			_acked[q][p] = cut
		var list: Array = _events.get(cut + 1, [])
		list.append([d["role"], p])
		_events[cut + 1] = list
		if head > cut:
			_mismatch = mini(_mismatch, cut + 1)
		computer[p] = d["role"] == "computer"
		if to != me:
			continue
		if computer[p]:
			var ps: PlayerSlot = mc.slots[p]
			_controls[p].inner = AIControls.new(mc, ps, AIBrain.new(mc.ai_profile_for(p)))
		else:
			local_input[p] = func(_t: int) -> int: return 0
			for t in range(cut + 1, now + input_delay + 1):
				_put_word(p, t, 0)
```

```gdscript
# the same file: just before a tick runs, for the first time or again
func _step(confirm: bool) -> void:
	for e in _events.get(mc.sim_tick + 1, []):
		if e[0] == "computer":
			mc.computer_takes_over(e[1])
		else:
			mc.player_leaves(e[1])
	mc.step()
```

The arbiter's side, in `NetWatch`, one per match beside the session:

```gdscript
# addons/openfire_engine/game/net/net_watch.gd, _decide(q)
for p in _have[me]:
	var best: Dictionary = {}
	for r in _have:
		var h: Dictionary = _have[r].get(p, {})
		if not h.is_empty() and (best.is_empty() or h["through"] > best["through"]):
			best = h
	var role := "out" if policy == "out" and not session.computer[p] and not session.mc.match_finished else "computer"
	players[str(p)] = {"cut": best["through"], "from": best["from"], "words": best["words"], "role": role}
```

### Who is the arbiter, and the awkward cases

- **The host goes.** The arbiter is the lowest machine not away, so the next one takes over, with no election.
- **The arbiter goes while asking.** The next one asks again. A machine that already has the first decision answers with that decision, and every decision is passed on until each machine left has acknowledged it.
- **Only the link between two joiners breaks.** Both still reach the host. Each reports the other (`match_lost`); the one reported first goes and is told so. Without this both would wait for ever.
- **A machine that slept.** A paused browser tab runs no frames, so on waking it might think everyone *else* went away. `NetWatch` counts a frame as one second at most, less than the 3 seconds of quiet that mean "away", so it doesn't. (The first version said 100 ms. A browser drawing two frames a second then counted the 15 seconds down in over a minute.) If the others gave it up meanwhile, it learns that and stops: "The others went on without you."
- **A player who leaves on purpose** (Escape, or Back) says `match_leave`, and nobody waits.

## The three policies

| Policy | In the room | What happens |
|---|---|---|
| `computer` (default) | a computer takes over | A computer player drives on with the same vehicle, stock and score, run by the arbiter. |
| `out` (new) | its players are out | The player leaves. If its side has nobody else, the side is out as if knocked out, and the last side left wins. |
| `end` | the match ends | The match stops on every machine, with a Back button to the room. |

The room gained "Wait for it, seconds" beside the policy: 15 to start with. The gone machine's own computer players always go on, whatever the policy, unless the match ends.

"Out" reuses what a captured flag does to a side. The part of `_knock_out_side` that puts one player out (death phases 6 to 8, [document 189](189-mod-tool-11-up-to-four-sides)) moved into `_put_out(ps)` unchanged, so one player of a team can leave too:

```gdscript
# addons/openfire_engine/game/match_controller.gd
func player_leaves(p: int) -> void:
	if match_finished:
		return
	var ps: PlayerSlot = slots[p]
	if ps.death_phase < 6 or ps.death_phase > 8:
		_put_out(ps)
	if not slots.any(func(o): return o != ps and o.side == ps.side and not (o.death_phase >= 6 and o.death_phase <= 8)):
		_knock_out_side(ps.side)
	elif not side_shares_stock:
		ps.stock.fill(0)   # its vehicles are not a teammate's to win with (death_outcome)
	var left: Array = sides_in_play.filter(func(s): return side_alive(s))
	if left.size() == 1:
		_declare_win(left[0])
	elif _people_in_play() == 0:
		_end_people_out()
```

## Making a link again

A browser keeps trying a broken link for a while by itself. After 2 seconds, and then every 6, `NetWatch` asks the transport to make a new one. Both machines are still in the room server's room during the match (document 201), so the lower-numbered one sends a fresh offer through it. Offers are now numbered and the answer carries the number back, so a late answer to an older offer is not taken for the newest one's.

The handshake forgets a machine whose link broke, so the new link starts with hello again: whoever opens it must show the same build and gameplay data. The room (`NetRoom.in_match`) keeps a lost machine's rows while a match runs, and clears out the ones still missing when everyone returns for a rematch.

## The room screen scrolls

The new "Wait for it" row pushed Start to the bottom edge of an 850-pixel window, and off a smaller one. The rows of the side-pick screen now scroll when the window is too low for them, and the status line, Back and Start stay below them in sight (`SidePickScreen._fit`).

## Desync reports

The sessions already compared hashes (document 197). Now a difference halts every machine. They send each other their part, and each writes `user://net_reports/desync_<seed>_machine<n>_tick<t>.json`. On the web, where that folder is out of the player's reach, a "Save the report" button downloads it.

| In the report | What it answers |
|---|---|
| `setup` (with the seed), every machine's words | The whole match again, offline: a match is its setup and its words. |
| `tick`, `agreed` | The first hashed tick that differs, and the last that did not. |
| `differs` | Which of the match's variables differ, from the hash's parts: `["slots", "vehicle_stock"]`, say. |
| `words_differ` | Whether the machines ran different words. If so the network layer is at fault; if not, the match itself is. |
| `drops`, `log` | Who was handed over and when, and the statistics. |

Words are stored as runs of equal values, deflated. The check's report of a four-player match about 155 ticks long is 12 KB with all three machines' parts.

## Statistics

Session packets (now version 2) carry the sender's clock, the newest stamp it got from the receiver, and how long it held that stamp. So each machine measures the round trip without the two clocks having to agree. From the browser run below:

```
[net 1] tick 497 | machine 2: round trip 24 ms (2 to 49, mean 12) | 113 rollbacks (73 wrong guesses), longest 8 ticks, 192 ticks run again, 124 stalled | delay 2, window 8
```

## How it was checked

| Check | What it proves |
|---|---|
| engine `net_watch_check`, ten cases, two to four machines over `LoopbackNet` with late, lost and doubled packets | Cut and mended in time: nothing handed over. Each policy after a cut for good. The host going. A second machine (the host) going while the first is being settled. Only the link between two joiners breaking. A machine asleep past the limit, and one whose frame comes 20 seconds late. A player leaving. Where the match goes on, the machines left agree on every hash to tick 500, and in four of the cases the match is played again offline from its words and hand-overs with the same hashes |
| the same check, the forced desync | One machine's stock is changed behind its back: all three stop, the reports name the tick and `slots` / `vehicle_stock`, and the match replayed from the saved file has the host's hash and not the changed machine's |
| engine `net_link_check`, two real level scenes | While the link is down each says who it waits for; then why it stopped, with a Back button that works |
| engine `net_room_check` | In a 900 by 480 window the rows scroll and Start is in sight. A link lost during a match keeps the rows; one lost in the room takes them out; linked again, the machine says hello and joins again |
| two browser pages through the local room server, link closed at tick 200 | They link again and both still play 600 identical ticks. nettest's CI now does this too, against the recording |
| by hand, the whole game in two frames of one page, the local room server | Room code, sides, Ready, Start; machine 2 is closed 8 seconds in. Machine 1 counts down, then its log says `machine 2 is gone: its players (2) go on from tick 498 as computer on machine 1`. The match goes on, and the computer now playing blue destroys the idle red vehicle |

## Not done here

- **A reloaded page cannot come back into its match.** It would need the match's state sent to it and proof that it is the same machine. To the others it is a machine that went away.
- **A machine whose own connection to the room server broke as well** (a change of Wi-Fi network, say) cannot make a new link. It can only come back if the old link heals.
- **Two groups cut off from each other** each go on by themselves, since neither can know the other still plays. With two machines, both players end up against computers.
- **The policy the game starts with** is `computer`: the user's choice (2026-12-26).

## Where the code is (today)

| What | Where |
|---|---|
| Noticing, waiting, settling, statistics | `addons/openfire_engine/game/net/net_watch.gd` (`NetWatch`) |
| The report | `game/net/net_report.gd` (`NetReport`) |
| Hand-over, round trips | `game/net/net_session.gd` (`hand_over`, `_timed`) |
| What the match does | `game/match_controller.gd` (`computer_takes_over`, `player_leaves`, `_put_out`) |
| New links | `game/net/webrtc_transport.gd` (`reconnect`, `is_broken`), `game/net/net_handshake.gd` (`_forget`) |
| On screen | `game/net/net_overlay.gd` (`NetOverlay`), `game/terrain_view_3d.gd`, `game/side_pick_screen.gd` |
| The checks | `tests/net_watch_check.gd`; openfire-nettest `tests/recorded_match/net_pair.gd` (`?cut=`), `.github/workflows/web.yml`; the engine's `tools/ci/web_pair.mjs` |

**Next:** N8, [#156](https://github.com/alexdia25/openfire/issues/156): the try-out over the internet.
