# AI Peek for Fatality (CS2)

AI Peek is a Lua script for Fatality's CS2 Lua API. Hold one key behind cover. It finds a spot where you can hit an enemy, peeks there (jump peeks on nospread servers), lets Fatality's ragebot take the shot, and brings you back.

This repository is the **update log** for now. The script itself isn't published yet. It will be uploaded here once it's in a state worth sharing.

- [CHANGELOG.md](CHANGELOG.md) lists every version, newest first.

## What it does today (v0.1.185)

- **Peeks:**
  - Ground and jump peeks in 7 directions, plus the 22.5° angles in between.
  - Jump peeks with the SSG 08, and with every gun except the Zeus on nospread servers.
  - Spots are checked with the game's own bullet simulation where it can give a number.
  - The shortest peek with a good-enough shot wins, and jumps where the shot only opens late are skipped, so you spend less time in the open.
  - Max peek distance is a hard limit, including the drift past the spot on the way back.
- **Jump simulation:** before each jump it plays the jump out tick by tick, from your own measured jumps, to check that a shot opens along it. Far, standing enemies with no shot along the jump are skipped. An enemy who is crossing, swinging or within 400u is always peeked when a spot sees him.
- **Quick return:** a jump peek heads back as soon as the first shot is fired, and also if a jump gets knocked well past its spot.
- **Reaction speed:** between full scans it re-checks the spots it last tested every tick. When one starts to see an enemy, the full scan runs on that same tick, and the jump goes out on the tick it's decided.
- **Punish window:** right after an enemy fires his scout or AWP (once his double tap is spent), his bolt is cycling and he can't shoot back. AI Peek peeks him straight away, without the bait checks.
- **Prediction:** for enemies moving steadily at 200+ u/s, it jumps for where the enemy will be when you get there. Bunny-hoppers are led only when they haven't stopped or turned back in the last 3 seconds.
- **Bait guards:**
  - A moving enemy's shot has to show up on two scans in a row.
  - Against someone swinging back and forth, the shot has to stay open for 0.25 s while he's nearly still.
  - Only turns a real player can make count as baiting. Jumpy positions from lag or fake lag don't.
- **Minimum damage:** never peeks for less than the ragebot's own SSG-08 minimum damage, binds included.
- **Hopping in place:** it keeps scanning in the air and peeks as soon as you land.
- **Manual anti-aim:** while the key is held, it uses Fatality's manual anti-aim override as freestanding. It puts your head on the side a wall hides from the enemy nearest your crosshair, and away from the direction of a peek. Keep "Manual AA: flip side" off.
- **Force shoot:** turned on for the SSG 08 during jump peeks.
- **Visuals:** target marker, peek path, trail, an AI PEEK indicator row, and a velocity graph with WASD keys.
- **Chat:** kill say, and lines about a player you pick.
- **Menu:** its own AI Peek tab with Peek, Visuals and Chat subtabs.

Built only on Fatality's documented Lua API. It needs no insecure mode and no FFI.
