# STARLIGHT SALVAGE — Make the best space exploration game

**Twist in one line:** Setiap kerukan membuat Seroja makin redup. Aku menambang cahaya yang kupakai untuk pulang.

A complete, original space exploration game that plays offline in a desktop
browser from its own files. No network, no CDN, no external fonts, images or
audio files. Art is canvas/CSS only; sound is synthesised WebAudio.

**Look (de-slop, 2026-12-07):** no generic purple-blue gradients, no neon glow,
no emoji icons, no template panels. Palette is deliberate and consistent —
charcoal black #14100b, bone #e8ddc4, turmeric yellow #d9a521, brick red #b3402a.
Panels are flat with hard corners and a hard shadow; HUD and log are monospace,
like a ship's manifest. Planets are hand-drawn on canvas with seeded irregular
outlines, off-centre craters and one unique feature each (Kala's cracked ring,
Karat's mining scars, Es Retak's cracks, Debu Kuning's dunes, Makam Kapal's
wreck shard). The ship is a patched salvage tug with a bent antenna. Log lines
are written as a tired captain's notes, not template copy.

## How to play

- **Goal:** collect at least 120 points and return to Dermaga Seroja, the last dock, before the dying star goes out.
- **Move:** WASD / arrow keys to thrust, click or tap a point to autopilot there, drag on touch to thrust.
- **Mine or slingshot:** fly slow (<120) near a planet to land and mine it automatically (3s channel) — +points and +light, but Seroja shrinks. Fly past fast near a planet for a free gravity slingshot and a combo.
- **Planets with a past:** Kala (old iron mine, crew left 1974), Embun Asam (acid rain), Karat (mined-out rust), Es Retak (ice cracked to the core), Debu Kuning (endless dust storm), Makam Kapal (ship graveyard, 20 wrecks). Relics are lost things with owners — a cracked helmet, the Kencana's black box, a 1974 crew photo.
- **Balance v2 (2026-12-07):** planets are spread across their own 60° sectors, all 6 planets total only 95 points (relics/slingshots are REQUIRED to reach 120), thrust is slower and fuel burns faster, combo multiplier is capped at 2×.
- **Flare:** Space burns 10 light to light the whole map for 1 second and reveal hidden relics.
- **Pause:** Esc / P. **Mute:** M. **Restart:** R.
- **Lose:** light hits 0, hull hits 0, or the timer runs out away from Dermaga Seroja.

## Files

- `game/index.html` — the whole game, single file, inline CSS/JS.
- `main.ts` — Node 22 entrypoint the grader runs; copies `game/` and `screenshots/` into the output directory and writes `dossier.json` with `buildDossier` from `vendor/makefun-game.ts`, deterministically.
- `screenshots/` — 4 real renders of the game running (1280×720, each under 256 KiB).
- `DOSSIER.md` — title, twist, rules, controls, scoring, seed.
- `vendor/makefun-game.ts` — kit copy, unchanged (sha256 dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129).

[![make.fun](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/makmoer3101-a11y/starlight-salvage/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/makmoer3101-a11y/starlight-salvage/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)

Repo: https://github.com/makmoer3101-a11y/starlight-salvage

## Run locally

Open `game/index.html` in Chrome (file:// works, offline). Or run the entrypoint:

```
node main.ts   # writes game + screenshots + dossier to $MAKEFUN_OUTPUT_DIR (default /output)
```

Seed: default 20261207, visible on the start screen. Same seed = same planets, relics and asteroids (mulberry32).

## Bounty

make.fun — "Make the best space exploration game" — $175, 50 places paid, ends Mon Dec 7 2026 12:00 UTC (19:00 WIB). Free to enter. Payout wallet (Ayu, public address only): `k24bPAnSGwnEW5fNSDLP6v4dCEswsWNpUAgQUkN9nCG`.
