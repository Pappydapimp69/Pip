# Pip's Room

The companion game for [OVERDRIVE 75](https://github.com/Pappydapimp69/OD75) —
raise and train your Pip between runs.

**Play:** https://pappydapimp69.github.io/Pip/

Feed Pip stardust snacks (they restock over real time), pet it, fling the
ball, and train together in three drills — Wish Chase (Loving), Hype Drill
(Supportive), Guard Drill (Compassionate). Earn stardust to decorate the
room, collect keepsakes, and let Pip live its little life: it naps when
tired, stargazes at night, doodles, and bats the ball back.

Pip's Room keeps its own save (`overdrive75_pip_companion_v1`). It reads the
arena's lifetime totals for the flight log but **never writes the game's
saves** — OD75's run-based Pip growth stays untouched. When both are served
from the same origin, the flight log remembers your arena history.

Single self-contained `index.html` — no build step, no dependencies.
Deployed to GitHub Pages by `.github/workflows/pages.yml` on every push
to `main`.
