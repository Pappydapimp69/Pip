# Pip's Room

The companion game for [OVERDRIVE 75](https://github.com/Pappydapimp69/OD75) —
raise and train your Pip between runs.

**Play:** https://pappydapimp69.github.io/Pip/

Feed Pip stardust snacks (they restock over real time), pet it, fling the
ball, and train together in three drills — Wish Chase (Loving), Hype Drill
(Supportive), Guard Drill (Compassionate). Earn stardust to decorate the
room, collect keepsakes, and let Pip live its little life: it naps when
tired, stargazes at night, doodles, and bats the ball back.

## Partner app to OD75

Pip's Room keeps its own save (`overdrive75_pip_companion_v1`) and reads
OVERDRIVE 75's own keys — lifetime heart bits, star echo, and Pip's sound
collection — to show your arena history in the **OD75 Record** panel. It
**never writes** the game's saves: OD75's run-based Pip growth stays
untouched.

Browser storage is per-origin, so the arena data only appears when the
companion is served from the same origin as the game. Hosted on its own
Pages site it plays fully but shows no run history; served alongside OD75
it reads the real numbers.

Single self-contained `index.html` — no build step, no dependencies.
Deployed to GitHub Pages by `.github/workflows/pages.yml` on every push
to `main`.
