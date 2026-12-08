# AI Peek for Fatality (CS2)

AI Peek is a Lua script for Fatality's CS2 Lua API. Hold one key behind cover. It finds a spot where you can hit an enemy, peeks there (jump peeks on nospread servers), lets Fatality's ragebot take the shot, and brings you back.

This repository is the **update log** for now. The script itself isn't published yet. It will be uploaded here once it's in a state worth sharing.

- [CHANGELOG.md](CHANGELOG.md) lists every version, newest first.

## What it does today (v0.1.149)

- **Peeks:**
  - Ground and jump peeks in 7 directions, plus the 22.5° angles in between.
  - Spots are checked with the game's own bullet simulation where it can give a number.
  - The shortest peek with a good-enough shot wins, so you spend less time in the open.
- **Reaction speed:** between full scans it re-checks the spots it last tested every tick. When one starts to see an enemy, the full scan runs on that same tick, and the jump goes out on the tick it's decided.
- **Punish window:** right after an enemy fires his scout or AWP (once his double tap is spent), his bolt is cycling and he can't shoot back. AI Peek peeks him straight away, without the bait checks.
- **Prediction:** for enemies moving 1200+ u/s along their path, it jumps for where the enemy will be when you get there.
- **Bait guards:**
  - A moving enemy's shot has to show up on two scans in a row.
  - Against someone swinging back and forth, the shot has to stay open for 0.25 s while he's nearly still.
  - Only turns a real player can make count as baiting. Jumpy positions from lag or fake lag don't.
- **Minimum damage:** never peeks for less than the ragebot's own SSG-08 minimum damage, binds included.
- **Hopping in place:** it keeps scanning in the air and peeks as soon as you land.
- **Manual anti-aim:** while the key is held, it uses Fatality's manual anti-aim override as freestanding, putting your head on the side a wall hides.
- **Force shoot:** turned on for the SSG-08 during jump peeks.
- **Visuals:** target marker, peek path, trail, an AI PEEK indicator row, and a velocity graph with WASD keys.
- **Chat:** kill say, and lines about a player you pick.
- **Menu:** its own AI Peek tab with Peek, Visuals and Chat subtabs.

Built only on Fatality's documented Lua API. It needs no insecure mode and no FFI.
