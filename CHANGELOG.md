# Changelog

Newest first. Dates are when the version was built.

## 14 Dec 2026

**v0.1.185**
- **Doesn't let crossing enemies go.** Before a jump peek, AI Peek simulates the jump and used to cancel it when the simulation found no shot along the way, even though the scan could see the enemy from the spot. That let people cross and swing on you unanswered. Now an enemy who is moving (crossing or swinging) or within 400u is always peeked when the scan sees him. The simulation can still cancel jumps at far, standing enemies, where a jump without a shot would only expose you.

## 13 Dec 2026

**v0.1.184**
- **Leads bunny-hoppers.** Enemies hopping out at high speed, for example jumping out of Palace, are now predicted, so the peek starts before they show. A hopper who stopped or turned back in the last 3 seconds is not led, so a fake doesn't pull you out.

**v0.1.183**
- **Peeks through the boxes.** Behind some boxes the damage check read 0 even though the ragebot shoots straight through them, so AI Peek let enemies walk past. Those spots now count as unmeasured and get peeked like other unmeasured spots.

**v0.1.182**
- **No more flying out after the shot.** In a jump peek, AI Peek now heads back as soon as the first shot is fired. Before, with double tap on, it kept pushing out for a moment waiting for the second shot, and autostrafe turned that into a lot of speed. It also heads back if a jump gets knocked off course and ends up well past the planned distance.

**v0.1.181**
- **Short, fast peeks first.** Jump peeks where the shot only opens late, after about 190 ms in the air, are skipped. By then you are far out in the open, and those peeks got a shot far less often. Shorter spots are also preferred more strongly than before.

**v0.1.180**
- **Max peek distance is now a hard limit.** With peek assist on, a jump peek kept drifting past its spot before coming back. An 80u peek ended about 120u out. AI Peek now only picks jump spots where the spot plus that drift stays within Max peek distance, and it learns the drift from your own peeks.

**v0.1.179**
- **No more repeat peeks on a guessed shot.** When the game's damage check says 0 but nothing seems to be in the way, AI Peek guesses the damage from the gun's stats. Sometimes the 0 was right (something only bullets collide with), so it jumped out, the ragebot didn't shoot, and it jumped out again. Now, once a guessed shot leads to a peek with no shot, AI Peek stops guessing from that spot for 5 minutes.

**v0.1.178**
- **Jump peeks with every gun on nospread servers.** Jump peeks were only offered with the SSG 08, the one gun that is accurate in the air. On nospread every gun is, so pistols, rifles and the AWP now jump peek too (not the Zeus). Without nospread it is still scout only.

**v0.1.177**
- **Freestanding puts your head on the right side.** The manual override left/right was the wrong way round: "override left" puts the head on the left, and AI Peek had assumed the opposite. It now uses the override on the side your head should go, and keeps your head away from the direction of a peek. Keep "Manual AA: flip side" off.

**v0.1.176**
- **Freestanding follows the enemy you're looking at.** It used to work out the safe side from the nearest enemy. When that enemy was behind a wall and couldn't see you, it could still decide the side and push your head out toward the enemy you were actually fighting. Now the enemy nearest your crosshair decides, using the walls between you and him. Other enemies only matter when he can't tell either side apart, and an enemy behind a wall that can't see you no longer has a say.

**v0.1.175**
- **Jump peeks reach their spot again.** v0.1.174 turned back a little before the spot, expecting your speed to carry you the rest of the way. At normal peek distances it didn't: every early turn stopped short of the spot and none of them got a shot, including one on an enemy crossing in the open. The early turn is removed. Jumps go all the way to the spot before coming back, as before v0.1.174.

**v0.1.174**
- **Far jump peeks stop at the spot instead of flying past it.** With peek assist on, the way back from a jump presses no keys and lets peek assist swing you around. At the speed a long jump has built up, you kept going about 40u past the spot (an 80u peek ended up 120u out) before coming back. AI Peek now starts the way back a little before the spot, so your speed carries you to the spot and no further. It also measures each return and adjusts when to turn.
- **Both enemies get checked when they're far away.** AI Peek checks the two nearest enemies, nearest first, but the nearer one could use up all the checks every time, so the other one was never looked at. When both are 800u or more away, they now take turns going first. A closer enemy still always goes first.

## 11 Dec 2026

**v0.1.173**
- **No longer skips jump peeks it could have taken.** Before each jump, AI Peek simulates the jump to check that a shot will open. The simulation had the jump going straight out the whole way, but the real jump turns back at its spot and is still rising on the way back, which is often where the shot opens. So it could decide "no shot" and skip a peek on an enemy standing in the open. The simulation now follows the real path: out to the spot, then back.

**v0.1.172**
- **Keeps looking after a peek that didn't shoot.** With "Repeat while held" off, AI Peek used to stop after every peek until you let go of the key, even when the peek didn't fire. Now, if a peek ends without a shot, it goes straight back to looking while you hold the key. After a peek that did shoot, "Repeat while held" still decides.

**v0.1.171**
- **Back to checking every 4th command.** Checking every 2nd command (v0.1.170) made about one frame in four or five slower and felt like hesitation, so it is undone.

**v0.1.170**
- **Checks for a shot twice as often.** AI Peek now looks every 2nd command instead of every 4th, so an enemy who comes into view is noticed up to about 30 ms sooner. Each check costs about 3 ms on the frame it runs in, which happens on roughly 8% of frames. The wait that makes sure a shot is still there a moment later (about 60 ms) is unchanged.

**v0.1.169**
- **Walking enemies are no longer treated as swinging.** A change of direction counted as a bait even at walking speed, so an enemy just walking or jiggling back and forth could be marked as edging. That limited him to measured shots and made AI Peek wait on every open shot at him. Now a turn only counts if he was moving faster than walking speed (150 u/s) just before it.

## 10 Dec 2026

**v0.1.168**
- **Freestanding checks every nearby enemy, not just the closest one.** It used to pick your head side from the nearest enemy only. If he couldn't see either side, it fell back to tucking your head against the nearest wall, even when another enemy could see that side. Now the 4 nearest enemies are all checked, including where a moving enemy will be a moment later, and your head goes to the side fewer of them can see.

## 9 Dec 2026

**v0.1.167**
- **Led jump peeks are checked by the simulation too.** When AI Peek jumps to meet an enemy where he is about to be, it now plays out the jump against where he will be at each tick. If there is no shot anywhere along it, it does not jump. Before, those jumps skipped the check, and a strafing enemy could catch you on the way down.

## 8 Dec 2026

**v0.1.166**
- **Fixed: freestanding could get stuck on one side.** If the game closed while AI Peek had a manual override on, the override stayed on, and AI Peek then took it for yours and left it alone, so your head never changed sides. AI Peek now remembers which override it turned on and switches it off at the next load. Overrides you turn on yourself are still left alone.

**v0.1.165**
- **Jump peeks use the simulation.** Before jumping, AI Peek plays out the jump. If there's no shot anywhere along it, it doesn't jump. If the shot appears partway out, it stays out a few ticks past that so the ragebot can fire, instead of turning back right before the shot. It only does this once it knows how your jumps move on that server.

**v0.1.164**
- Debug log: the shot traces now tell apart ticks where the server wasn't sending you an enemy's position (hidden behind walls) from ticks where his updates were held back (fake lag).

**v0.1.163**
- **The peek simulation learns how far your jumps actually go.** This server lets you build speed in the air very fast, so the stock math said a jump peek gets about 5u out by tick 12 when you really get about 64u. The simulation now starts from your measured jumps and keeps learning from every jump peek, remembered across restarts. It's still in test mode and doesn't make decisions yet.

**v0.1.162**
- **Peek simulation, test phase.** On every peek AI Peek now plays out your own jump or walk tick by tick, using the server's movement settings, and checks for a shot from each tick. It logs that next to your real path so it can be checked before it makes any decisions. Two new sliders set how many ticks it simulates: Jump sim ticks and Walk sim ticks.

**v0.1.161**
- Debug log: whenever an enemy within range fires, the log shows how he moved over the last 0.75 s, tick by tick, including ticks where the game got no new position for him (fake lag). It's for working out how some auto peeks get there so fast. It doesn't change peeking.

**v0.1.160**
- **Leads running enemies.** AI Peek now starts the jump before a running enemy comes out from cover, so it arrives as he shows instead of about 0.15 s after. Before, only players moving 1200+ u/s were led. Shift-walkers and ordinary bunny-hop speeds still aren't.

**v0.1.159**
- **Counter for players whose auto peek waits for you to jump.** If someone keeps moving out at the same delay after your jumps, AI Peek marks them as reactive. The next time they start moving after your jump, it peeks them right away, without waiting for a second look or for their swing to settle.

**v0.1.158**
- **Manual AA freestanding picks the side the enemy can't see by stepping out.** When your head was covered on both sides, it went toward the nearest wall beside you, which at a doorway is the door frame right next to the opening. Now it checks where the enemy can move to and keeps your head on the side he wouldn't see from there.

**v0.1.157**
- Debug log: when you jump, it notes which enemies were standing still and logs anyone who starts moving within 0.6 s, with how long it took and how often that player has done it. It's for checking whether someone's auto peek waits for you to move first. It doesn't change peeking.

**v0.1.156**
- **The Bug report log now saves its own file.** No launch options needed anymore: tick "Bug report log", and the last 1500 lines are saved to `game\csgo\fatality\resource\<number>\aipeek_bugreport`. It's saved at every round start and every 20 s or so when no peek is running, and it's still there after you restart the game.

## 7 Dec 2026

**v0.1.155**
- **Peeks a moving enemy as soon as the shot opens.** It used to wait one more scan to make sure the shot was still there, which lost brief shots (one cost a 71-damage shot in the open). Enemies swinging back and forth still get the extra check.

**v0.1.154**
- **Manual AA freestanding no longer flips your head out.** When both sides were covered, it picked the side with the nearer wall, and moving around made it switch back and forth. Now it keeps the side it picked until the enemy can actually see one side.

**v0.1.153**
- **Peeks enemies the damage check wrongly read as 0.** The clipped re-check in v0.1.152 didn't help: every 0 stayed 0, even on heads the ragebot then hit for 286. When the line from the peek spot reaches the enemy with nothing in the way, AI Peek now works out the damage from the gun's own stats instead of trusting the 0.

**v0.1.152**
- **Damage checks no longer read 0 on clear shots.** About half the low-damage readings were exactly 0, even with a clear line to the enemy's head, so real headshots were skipped. A reading of 0 is now checked again with the bullet simulation clipped to the player's hitboxes, and the real damage is used.

**v0.1.151**
- **Manual AA freestanding comes on as soon as you hold the key.** Behind full cover, both sides of your head were hidden from the enemy, so it couldn't pick a side and waited for the peek. Now it puts your head toward the nearer wall beside you.

**v0.1.150**
- **Bug report log:** a new switch in the AI Peek tab, off by default. With it on and CS2 started with `-condebug`, everything AI Peek sees and decides is saved to `game\csgo\console.log`, ready to send with a bug report. Every line carries the version.

**v0.1.149**
- **Fixed: the punish window never worked.** After an enemy's scout shot, AI Peek is meant to peek him right away while his bolt cycles. It never matched the shot to the right player, so it waited and ran the bait checks instead. It now finds the shooter correctly.

**v0.1.148**
- **Rebuilt how baiting is detected.** The old check could only see network jitter, never a real turn-around, so it held back peeks on fast players and still let real swingers through. It now follows each enemy's actual movement and only counts a turn-around a real player could make. Jumpy network data is ignored.
- Debug log: when a spot that sees an enemy measures 0 damage, the log says what the line hit.

**v0.1.147**
- **Fast runners aren't mistaken for baiters anymore.** When a runner's position jumped back once because of network lag, it counted as him turning around. That marked him as baiting, and peeks on him were held back. Now a turn-around only counts if he was really going the other way before it. Real baits still count.
- Debug log: the target list no longer repeats every second when someone has an animated name.

**v0.1.146**
- Debug log fixes:
  - A hit now shows the time since the enemy's previous shot, so a double tap reads correctly.
  - Only peeks from the last 5 s are mentioned.
  - Self or world damage is named as such.
  - Kills during an AI peek are logged as kills. They used to show as "target gone".

**v0.1.145**
- Debug log: every hit you take and every death, with who, how much, from how far, whether he could see you, and what AI Peek was doing at that moment.

**v0.1.144**
- An enemy's speed is now measured along the path he actually moves, not as a straight line, so air-strafing bhoppers on a curve aren't read as slower than they are.
- Where he'll be is still worked out from his overall movement, as before.

**v0.1.143**
- **Shorter peeks first.** Any shot that meets the minimum damage counts as good enough, so the closest spot with such a shot wins. Less distance means less time in the open, especially when the peek gets no shot.
- "Prefer covered peek side" is a tiebreak between equal spots again.

**v0.1.142**
- With the scout, AI Peek never peeks for less than the ragebot's own minimum damage, so it can't go out for a shot the ragebot won't take.
- The double-tap wait is now 0.2 s, set from measured double-tap timings.

**v0.1.141**
- **The punish window waits out the enemy's double tap.** It opens after his second shot, or 0.35 s after a single shot if no second one follows.
- Enemy shots are logged with the time between them.

**v0.1.140**
- **Punish window.** Right after an enemy fires a scout or AWP, his bolt is cycling and he can't shoot back. AI Peek scans on the next tick and peeks him straight away, without the bait checks.
- **Debug lines for the backtrack question:** the server's lag-compensation limit, and how long each enemy stayed visible from a peek spot.

## 6 Dec 2026

**v0.1.139**
- **Watch check.** Between full scans, it re-checks the spots the last scan tested (about 8 traces per tick). When one of them starts to see an enemy, the full scan runs on that same tick.
- **Benchmark:** a shot that opens on a still enemy is now acted on the same tick (was up to 3 ticks late, 1.5 on average). Fast runners are also acted on the same tick (was up to 1).
- Every decision still comes from the full scan with all its checks. The bait check still waits the full 4 ticks.

**v0.1.138**
- Fixed the per-peek latency measurement: each repeat peek is now measured on its own.
- First in-game numbers: the jump or move goes out on the same tick as the decision, and a full scan costs about 2–3 ms.

**v0.1.137**
- **Performance and latency measurement.** A repeatable benchmark measures reaction delay in ticks against a zero-delay reference, with average, p95, p99 and worst case.
- **In-game debug lines** for each peek's delay, plus a summary every 10 s of work per scan and frame times.
- How it plays is unchanged.

**v0.1.136**
- **Bait reads have to hold.** An enemy only counts as stopped or turned around if he still is 3 ticks later. One frozen or jittery network update can no longer mark him as baiting or edging. That used to block every peek, mostly in 1v1s.
- **Log spam fixed:** enemy debug lines are limited per player, so scrolling names can't flood the console.
- **Clearer hop status:** pressing the key mid-air now says when you're moving too fast sideways.

**v0.1.135**
- **Prediction works with real network data.** The 1200 u/s minimum now applies to the enemy's average speed over 8 ticks, because uneven position updates kept the old check from ever passing.
- **Enemies running through at 1000+ u/s** in one direction are peeked on the first scan that sees the shot.
- **Scans twice as often** while such a runner is within 2500u.

**v0.1.134**
- **Own "AI Peek" menu tab** with Peek, Visuals and Chat subtabs. It falls back to the Lua tab if the menu can't make tabs.

## 5 Dec 2026

- **v0.1.133:** pressing the key mid-hop uses the floor under you as your start spot.
- **v0.1.132:**
  - Against an enemy swinging back and forth, the shot has to stay open for 0.25 s and he has to be under 100 u/s.
  - Your start spot is now read every tick while you hop.
- **v0.1.131:** debug lines show whether it's scanning mid-hop, or why not.
- **v0.1.130:** velocity graph and WASD keys near the bottom of the screen.
- **v0.1.129:** keeps scanning while you hop in place, and starts the peek on landing.
- **v0.1.128:** movement keys no longer cancel a peek. Letting go of the key still does.
- **v0.1.127:** jump peeks also try the 22.5° angles between the main directions.
- **v0.1.126:** prediction starts at 1200 u/s.
- **v0.1.125:** prediction reaches further for very fast enemies crossing a gap.
- **v0.1.124:** a moving enemy's shot has to show up on two scans in a row, so quick head flashes are ignored.
- **v0.1.123:** fixed hold time removed. It waits while the shot is there and leaves once it's gone.
- **v0.1.122:** head multi-point: the edges of the head count, not just the centre.
- **v0.1.121:** fewer missed peeks (more air checks). Only turn-arounds count toward edging.
- **v0.1.120:** fast bhoppers on the way down are predicted.
- **v0.1.119:** manual anti-aim override fix, plus general polish.
- **v0.1.118:** jump paths get out of corners (retries off both walls).

## 4 Dec 2026

- **v0.1.117:** kill say leaves server points and clan tags out of names.
- **v0.1.116:** fixed no peeks after rejoining a server (clock went backwards).
- **v0.1.115:** the in-air return hands off to Fatality's peek assist.
- **v0.1.114:** unmeasured spots need a body part that can reach your minimum damage.
- **v0.1.113:**
  - Prediction only for 1000+ u/s.
  - Air peeks never wait past their spot.
- **v0.1.111–112:** target player list built from controllers, sorted enemies first.
- **v0.1.110:** enemies flicking in and out (edging) only get peeked for a measured shot.
- **v0.1.108–109:** target lines follow the player through name changes and across rounds.
- **v0.1.107:** slow falling enemies aren't predicted.
- **v0.1.105–106:**
  - Fixed a round-start crash.
  - Won't drop off something it can't climb back onto.
  - Network freezes are detected.
- **v0.1.104:** never starts a peek before the scout can fire.
- **v0.1.103:** kill say never mentions the script.
- **v0.1.102:** baiting enemies (stop or turn around) aren't predicted, and a predicted peek on them turns back.
- **v0.1.101:** enemies tracked every tick, and a debug line for fast enemies.
- **v0.1.100:** enemy movement prediction for jump peeks.
- **v0.1.98–99:** force shoot (SSG-08) during jump peeks.
- **v0.1.97:** ground peeks stop just past where the shot opens.

## 3 Dec 2026

- **v0.1.96:** every jump direction checked on every scan.
- **v0.1.95:** looks for a better peek when the visible shot is too weak.
- **v0.1.94:** a spot that measured too low stays skipped for a while.
- **v0.1.93:**
  - Handles stairs.
  - No more damage halving with double tap.
- **v0.1.92:** nearest enemy first.
- **v0.1.90–91:** boxes and bins: back diagonals, up to 160u, fairer scan budget.

## 2 Dec 2026

- **v0.1.87–89:** manual anti-aim before the peek too, with the side picked from nearby walls.
- **v0.1.83–86:** "Target shit talk": a chat line every time a chosen player dies.
- **v0.1.82:** legs, feet and arms included in the scan when a limb hit can do enough damage.
- **v0.1.81:** goes back right away when there's no shot at the spot.
- **v0.1.80:** Fatality's manual anti-aim override used during peeks.
- **v0.1.77:** kill say.
- **v0.1.76:** new default settings.
- **v0.1.73–75:** fixes for holding the peek in the air and coming back.
- **v0.1.72:** first shareable release build.
- **v0.1.71:** new target marker and a Source 2 particle ring.
- **v0.1.70:** menu polish: tooltips, grouped settings, units, greyed-out rows.
- **v0.1.65–69:** in-air return for every jump peek.
- **v0.1.63–64:** debug recorder that logs manual peeks.
- **v0.1.44–62:**
  - Jump-strafe paths for bins, trash cans and ramps.
  - Low jumps under ceilings.
  - Sliding along walls.
  - Short hop peeks when boxed in.

## 1 Dec 2026

- **v0.1.40–43:** freestanding during peeks (later replaced by manual anti-aim).
- **v0.1.33–39:**
  - Forward-diagonal jump-strafe peeks.
  - Wider reach.
  - Scan budget.
  - Peek path visuals.
- **v0.1.29–32:** target visuals and particles.
- **v0.1.16–28:**
  - Reliable return to the start spot.
  - Air-strafe jump peeks.
  - Climbing back onto boxes.

## 30 Nov 2026

- **v0.1.3–15:**
  - Runs in Fatality's sandbox.
  - Indicator row that matches the native ones.
  - Jump-scout peeks, including straight up in place.
  - Nospread mode.

## 29 Nov 2026

- **v0.1.0–2:** first build.
