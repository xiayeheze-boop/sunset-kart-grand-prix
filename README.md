# sunset-kart-grand-prix

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/xiayeheze-boop/sunset-kart-grand-prix/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/xiayeheze-boop/sunset-kart-grand-prix/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

An original top-down kart racer in a single static HTML file. Eight karts line
up on the grid at golden hour; you start 5th, and over 3 laps you drift through
hairpins, grab star item boxes, and fight Vega, Milo, Juno, Rex, Ivy, Otto and
Luna for the chequered flag. Cross the finish line first to win the Grand Prix.

## How to play

Open `game/index.html` in a desktop browser — no build step, no network, works
fully offline. Pick a difficulty (Rookie / Pro / Legend) and hit **START RACE**.

| Action | Keys |
| --- | --- |
| Drive / brake / reverse | `W A S D` or arrow keys |
| Drift (hold while steering, release for a mini-turbo) | `Shift` |
| Use item | `Space` (or `X`) |
| Pause | `P` or `Esc` |
| Restart (from pause / results) | `R` |
| Sound on/off | `M` |

Buttons (start, difficulty, resume, race again) are mouse-clickable.

## Features

- **Full race loop** — title screen with the whole circuit, 3-2-1-GO countdown
  on a two-column starting grid, 3 laps with lap counter, live position
  (1st–8th), race clock, per-lap times and best lap, final-lap banner, and a
  results table with everyone's finishing time or gap.
- **7 AI rivals** with individual skill, racing lines, corner braking,
  rubber-band balancing, oil avoidance, and item use of their own.
- **Star item boxes** you pick up on track, with a roulette reveal and four
  items: **Turbo Can** (boost), **Bubble Shield** (blocks one hit),
  **Oil Slick** (drop a spin-out trap behind you) and **Seeker Spark**
  (a homing orb that spins out the kart ahead). Trailing racers draw stronger
  items, so comebacks are always on.
- **Drifting** with smoke, skid marks and a mini-turbo on release; cyan
  **boost pads**, grass slowdown, tyre-wall boundaries, kart-to-kart bumps,
  spin-outs and a wrong-way warning.
- **A hand-built circuit** — spline track with red/white kerbs, sand runoff,
  chequered start line under a gantry banner, grandstand, billboards, flags,
  tyre stacks and long sunset shadows, all drawn procedurally on canvas.
- **HUD** — lap counter, position, live standings strip, minimap with every
  kart, item slot, and a speedometer.
- **Synthesised sound** (WebAudio, no audio files): engine, drift screech,
  countdown beeps, item jingles and a finish fanfare. `M` mutes.

## Tech

One self-contained `game/index.html` (inline CSS/JS, Canvas 2D, no libraries,
no external requests). `main.ts` is the make.fun hand-in program: it copies
`game/` and `screenshots/` to `/output` (or `MAKEFUN_OUTPUT_DIR`) and writes
`dossier.json` with the vendored library in `vendor/`.

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=5hbhcmy1&utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
