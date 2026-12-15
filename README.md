# Twin Tales — Spot the Difference

[![make.fun](https://img.shields.io/badge/make.fun-best--spot--the--difference--game-ff8fab)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

Two pictures, almost twins. Spot every difference before time runs out!

A complete, original browser game built with an AI agent for the make.fun bounty
"Make the best spot-the-difference game". It plays offline in a desktop (or mobile)
browser from a single file — no dependencies, no network requests, no external images:
every scene is drawn procedurally on canvas.

## How to play

Open `game/index.html` in Chrome (or run `node serve.ts` and open http://localhost:8080).

- **5 hand-drawn scenes**, difficulty rising: 🎄 Christmas Town (7 differences),
  🌅 Sunset Lake (6), ☕ Cozy Café (7), 🚀 Space Station (5), 🍂 Autumn Park (5).
- Tap **either** picture — a found difference gets circled on **both** panels with a
  particle burst and a floating score popup.
- **Combo scoring**: consecutive finds are worth more (100, 125, 150, …).
- **Wrong taps cost 5 seconds** and reset your combo. The clock is always ticking.
- **3 hints** for the whole run: a pulsing dashed ring shows one remaining difference.
- Each scene ends with a **star rating** (speed matters) and a time bonus; the final
  screen is a leaderboard-style score table with your best score saved locally.
- Synthesized WebAudio sound effects (found / wrong / hint / win / countdown ticks),
  screen shake on mistakes, fully playable with mouse or touch.

## Screenshots

![Christmas Town](screenshots/1-christmas-town.jpg)
![Sunset Lake](screenshots/2-sunset-lake.jpg)
![Space Station](screenshots/3-space-station.jpg)

## Tech

- Single-file `game/index.html` (~33 KB): canvas 2D procedural art (seeded randomness
  so both twins match pixel-for-pixel except the planted differences), WebAudio SFX,
  `localStorage` best score. No libraries, no assets, works offline.
- `main.ts` is the make.fun hand-in (Node 22+, standard library only): it copies
  `game/` and `screenshots/` to the output directory and writes `dossier.json`
  with the vendored library in `vendor/`.
- `serve.ts` is a tiny static server for local play.

## License

MIT — see `LICENSE`.
