# 🏮 Lantern Grand Prix — Kampung Kart Racing

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/irawananis3-pixel/mini-kart-racer/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/irawananis3-pixel/mini-kart-racer/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

Race night has come to the kampung. Paper lanterns line a winding village
circuit — past warungs, houses, trees, a moonlit pond and a cheering crowd —
and eight karts are on the grid. You are **Raka**, starting 5th, behind
Bu Sri, Pak Darto, Mira and Joko. Three laps, one Lantern Cup: cross the
chequered line first.

- 🏁 **Full race**: countdown on a two-column grid, 7 AI rivals with their own
  lines, braking and rubber-banding, live position (1st–8th), lap counter
  (1/3 → final lap), race clock, best lap, standings strip and a minimap.
- 🎁 **Item boxes** all over the track: 🌶️ *Sambal Boost*, 🍌 *Banana Peel*,
  🫧 *Bubble Shield* and a homing 🚀 *Bamboo Rocket* — the AI uses them too.
- 🔥 **Drift** through the bends to charge a mini-boost, ride the red-white
  apron, but grass slows you down and the tyre wall bites.
- 🔊 Synthesized WebAudio engine, countdown beeps, item jingles and a little
  pentatonic race tune. No audio files.
- 🏆 Finish screen with the full classification, your time and best lap.

Everything is original: one hand-drawn canvas circuit, no libraries, no
network, no assets — a single static `game/index.html` that plays offline in
desktop Chrome at 1280×800 (responsive scaling). Tip: hold a drift through
the long pond bend and release on the straight for the longest boost.

## How to play

| Input | Action |
|---|---|
| Click / Enter | Start the countdown |
| WASD / arrow keys | Drive |
| Shift (while steering) | Drift — release for a boost |
| Space / E / click item box | Use item |
| Hold mouse | Steer toward cursor + gas |
| P / Esc | Pause · R restart · M mute |

## Run it

Play in a browser (any static server, or just open the file):

```sh
cd game && python3 -m http.server 8000   # then open http://localhost:8000
```

Build the make.fun submission output (`game/` + `screenshots/` + `dossier.json`):

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts      # Node 22+, no install step
```

Screenshot states are built in for the record: `game/index.html?shot=1..4`
(grid countdown, mid-race, final-lap drift boost, finish results).

## Layout

- `game/index.html` — the entire game (inline CSS/JS, canvas, WebAudio)
- `screenshots/` — four 1280×800 renders of the real game; the first is the cover
- `main.ts` — copies `game/` and `screenshots/` to the output dir, writes `dossier.json`
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged
- `shots.json` — the screenshot states, for the record

## License

MIT — see [LICENSE](LICENSE).
