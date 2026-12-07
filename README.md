# AI Peek for Fatality (CS2)

AI Peek is a Lua script for Fatality's CS2 Lua API. Hold one key behind cover. It finds a spot where you can hit an enemy, peeks there (jump peeks on nospread servers), lets Fatality's ragebot take the shot, and brings you back.

This repository is the **update log** for now. The script itself isn't published yet. It will be uploaded here once it's in a state worth sharing.

- [CHANGELOG.md](CHANGELOG.md) lists every version, newest first.

## What it does today (v0.1.136)

- **Peeks:** ground and jump peeks in 7 directions, plus the 22.5° angles in between. Spots are checked with the game's own bullet simulation where it can give a number.
- **Prediction:** for enemies averaging 1200+ u/s, it jumps for where the enemy will be when you get there.
- **Bait guards:**
  - A moving enemy's shot has to show up on two scans in a row.
  - Against someone swinging back and forth, the shot has to stay open for 0.25 s.
  - One bad network update can't make an enemy look like he's baiting.
- **Hopping in place:** it keeps scanning in the air and peeks as soon as you land.
- **Manual anti-aim:** while the key is held, it uses Fatality's manual anti-aim override as freestanding, putting your head on the side a wall hides.
- **Force shoot:** turned on for the SSG-08 during jump peeks.
- **Visuals:** target marker, peek path, trail, an AI PEEK indicator row, and a velocity graph with WASD keys.
- **Chat:** kill say, and lines about a player you pick.
- **Menu:** its own AI Peek tab with Peek, Visuals and Chat subtabs.

Built only on Fatality's documented Lua API. It needs no insecure mode and no FFI.
