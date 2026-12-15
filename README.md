# Twin Tales — Spot the Difference

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/jackzhu2008/twin-tales-spot-difference-2/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/jackzhu2008/twin-tales-spot-difference-2/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

A spot-the-difference storybook in five chapters, built with an AI agent for
[make.fun](https://make.fun). Two near-identical pictures sit side by side —
the original and its twin — and a handful of sneaky changes hide between them.
Click a difference on either picture to mark it on both.

## Chapters

1. 🎄 Christmas Town — 7 differences
2. 🌅 Sunset Lake — 6 differences
3. ☕ Cozy Café — 7 differences
4. 🚀 Space Station — 5 differences
5. 🍂 Autumn Park — 5 differences

Every scene is drawn procedurally on a canvas — no image files, no network,
one self-contained `game/index.html` that plays offline.

## How to play

- **Mouse / touch**: click a difference on either picture.
- **Combos**: consecutive finds score 100, 125, 150… points.
- **Wrong clicks** cost 5 seconds and break your combo.
- **Hints**: 3 per chapter (button or `H`), −30 points each.
- **Timer**: each chapter counts down; leftover time becomes bonus points.
- **Stars**: finish fast with few mistakes for a 3-star chapter.
- `P` pauses. Your best score is kept in `localStorage`.

![Christmas Town](screenshots/1-christmas-town.jpg)
![Sunset Lake](screenshots/2-sunset-lake.jpg)
![Space Station](screenshots/3-space-station.jpg)

## Run it

Open `game/index.html` in a browser, or serve the folder:

```sh
node serve.ts   # http://localhost:8080
```

Hand-in (copies `game/` + `screenshots/` to `/output` and writes the dossier):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
