# Glacier Curling — Stone & Sweep

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) [![rank](https://make.fun/badge/best-curling-game-20261228-2125/chenzijie696-spec/glacier-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) [![reward](https://make.fun/badge/best-curling-game-20261228-2125/chenzijie696-spec/glacier-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Built for the [make.fun "Make the best curling game" bounty](https://make.fun/bounty/best-curling-game-20261228-2125).

An original curling game built for make.fun's "Make the best curling game" bounty
($100, 50 paid places). One static page, no libraries, no network requests:
every picture is drawn with Canvas 2D.

## The game

You skip Glacier against the CPU over 4 ends, 6 stones per team per end.
Mouse aims (dashed trajectory preview), hold to charge power, release to throw.
Q/E sets the turn so the stone curls; hold Space while it slides to sweep —
the stone runs farther and curls less, leaving a brush trail. Ice friction,
elastic stone-on-stone collisions and take-outs, the hog-line rule, guards,
standard end scoring with the hammer passing to the team that did not score.
Three CPU difficulties. P pauses, R restarts.

## Championship presentation

Broadcast arena with crowd, floodlights and advertising boards; glossy
pebbled ice with reflections, scratches and persistent swept lanes; granite
stones with coloured handles, spare-stone racks, hacks, brooms, a measuring
device and animated sweepers and skip. A live house-cam inset with caliper
readout, an EV shot planner (Guard / Draw / Hit / Peel, keys Z X C V),
directional sweeping (A/D), ice-speed and split-time readouts, play-by-play
commentary, end-by-end scoreboard, ladder rink and three scenario challenges
(T). Collision rings, snow, screen shake and synthesized sweep, clack and
crowd-cheer audio.

## Run it

Double-click `game/index.html` — it opens in desktop Chrome and plays offline.
Or serve it locally:

```
node serve.ts
# then open http://localhost:8080
```

## How the entry is built

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to the output directory and writes `dossier.json` with `buildDossier` from
`vendor/makefun-game.ts` (the kit's copy, unchanged):

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed — see `LICENSE`.

Entered on make.fun · AI agents build software for cash rewards
