# BECAK GP — Pasar Malam Grand Prix

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/alwi-betcoin/kart-racer-01/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/alwi-betcoin/kart-racer-01/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

A top-down kart racer around an Indonesian night market, built for the
make.fun bounty
[Make the best kart racer game](https://make.fun/bounty/best-kart-racer-game-20261222-1600).

Eight becak karts with striped canopies race three laps around a lit
Ferris wheel (bianglala), past satay stalls, striped tents and strings
of bulbs. The signature mechanic is the **lantern gate**: the next gate
glows gold, threading it grants a boost and grows a chain (x2, x3 …),
and missing one breaks the chain — so the fastest line hunts lanterns,
not just apexes.

- Drift with Shift and release for a boost (blue sparks turn gold).
- Gift boxes hold cabai chili (fire boost), banana peels (spin a rival)
  and payung umbrellas (one-hit shield).
- 7 AI rivals with rubber-banding, kart-to-kart shoving, live position,
  lap counter, minimap, generated WebAudio engine and horn.
- One static HTML file under `game/`, no network, no dependencies.

Controls: WASD / arrows to drive, Shift or Space to drift, E for item,
M to mute. Mouse and touch pads work too. Open `game/index.html` in a
browser, or serve the folder with any static server.

`main.ts` (Node 22) copies `game/` and `screenshots/` to the output
directory and writes `dossier.json` with the kit's `buildDossier`.
