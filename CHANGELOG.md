# Changelog

Newest first. Dates are when the version was built.

## 6 Dec 2026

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
