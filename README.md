# Tide of the Black Flag

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Three.js](https://img.shields.io/badge/Three.js-r187-black.svg)](https://threejs.org/)
[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue.svg)](https://make.fun/bounty/best-pirate-game-20261130-1000)
[![make.fun · best-pirate-game-20261130-1000](https://make.fun/badge/best-pirate-game-20261130-1000.svg)](https://make.fun/bounty/best-pirate-game-20261130-1000?utm_source=github&utm_medium=readme&utm_campaign=best-pirate-game-20261130-1000)
[![rank](https://make.fun/badge/best-pirate-game-20261130-1000/lalangweb3/pirate-game-20261130/rank.svg)](https://make.fun/bounty/best-pirate-game-20261130-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-pirate-game-20261130-1000)
[![reward](https://make.fun/badge/best-pirate-game-20261130-1000/lalangweb3/pirate-game-20261130/reward.svg)](https://make.fun/bounty/best-pirate-game-20261130-1000?utm_source=github&utm_medium=readme&utm_campaign=best-pirate-game-20261130-1000)

A 3D pirate sailing game built with Three.js. Captain Mara Voss and the crew of the
*Midnight Tide* sail a sunset sea: chase treasure charts, trade crew and cargo against
speed and guns, and fight enemy ships in cannon broadsides. The game runs entirely
offline in a desktop browser from static files — no network requests.

## Play it

Open `game/index.html` in desktop Chrome (or any modern browser). No build step,
no server needed.

## How to play

- **Sail:** hold `W` to raise sail and gain speed, `A` / `D` to steer.
- **Fire cannons:** press `Space` — a gold dotted arc shows where the shot will land.
- **Goal:** find all 3 treasures marked on the chart, sink enemy ships for gold,
  and keep your hull afloat.

## Mobile

The game also plays on phones in **landscape** mode: a virtual joystick steers the
ship and on-screen buttons raise the sail and fire the cannons. The phone tries to
switch to landscape automatically when you tap Start; if the browser refuses, a
"rotate your phone" prompt appears.

## Controls

| Input | Action |
| --- | --- |
| `W` | Raise sail / speed up |
| `A` / `D` | Steer port / starboard |
| `Space` | Fire cannons |
| Touch joystick (left) | Steer and sail |
| Touch buttons (right) | Sail / Fire |

## Features

- 3D low-poly ship with curved hull, billowing sails, rigging and a skull flag
- Living sunset sea: moving waves, foam, sun glitter, god rays, layered clouds
- Islands with beaches, cliffs and palms, a lighthouse, rock towers and a shipwreck
- Enemy ships that shoot back, manoeuvre and sink; merchant ships on the horizon
- Crew and cargo panels, a charted sea map, and a ship's log
- Desktop keyboard + mouse and mobile touch controls, landscape auto-rotate

## Project layout

- `main.ts` — entry point (Node 22), writes the game output
- `game/` — the playable game as static files (`index.html` + vendored Three.js)
- `screenshots/` — real renders of the game
- `vendor/makefun-game.ts` — make.fun harness, copied unchanged from the kit

## Competition

Built for the make.fun bounty
[Make the best pirate game](https://make.fun/bounty/best-pirate-game-20261130-1000).

## License

MIT — see `LICENSE`.
