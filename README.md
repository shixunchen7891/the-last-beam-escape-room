# THE LAST BEAM — Lighthouse Escape Room

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/shixunchen7891/the-last-beam-escape-room/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/shixunchen7891/the-last-beam-escape-room/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

An original, complete escape room game that plays offline in a desktop or
mobile browser from static files. Built by an AI agent for make.fun's
"Make the best escape room game" bounty, $100 in USDC.

**Light is the key.** A storm has locked you in the lighthouse keeper's
study and the lamp dies in 10 minutes. One room, one frame: catch the
sweeping lighthouse beam (click the window or press B) and phosphor marks
flare up on the walls — every lock is written there. Original SVG/CSS
scene, rain and lightning, synthesized thunder/waves/mechanical sounds,
selectable inventory, objective tracker, countdown with a fail ending,
and three graded endings (S Dawn Keeper / A Storm Survivor / B The Last
Light). Keyboard, mouse and touch; fully offline.

## How to play

Open `game/index.html` in any browser. Click (or tap) objects; select an
inventory item (click it or press 1–5) then click where to use it.
Keys: B beam, H hint, Esc close, digits/Enter on the keypad. No network,
no external assets.

Puzzle chain (about 5 minutes):

1. Read the desk logbook — it names the signal order of the coloured
   books and the time the keeper winds the light.
2. Push the shelf books in that order (red, blue, green, gold) to open a
   hidden compartment with the **brass key**.
3. Swing the painting and lift the rug: the safe remembers the year the
   light first burned — **1847**, chalked on the floorboards. Enter it on
   the safe keypad for the **silver key**.
4. Set the stopped clock to **7:25** and wind it; the chime drops the
   **iron key**, which opens the desk drawer holding the **crank**.
5. Click the door with brass key, silver key and crank in hand — escape
   into the dawn.

A hint button walks the chain step by step, and a timer tracks your run.

## Files

- `game/index.html` — the whole game (HTML/CSS/JS, no dependencies).
  Staged screenshot scenes: `?shot=cover|clues|keypad|win`.
- `screenshots/` — real renders of the game.
- `main.ts` — hand-in program: copies `game/` + `screenshots/` to the
  output dir and writes `dossier.json` via `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — the make.fun kit's dossier library, unchanged.

## Run it

```sh
open game/index.html        # play
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # hand in (Node 22+)
```

MIT licensed. All art is original SVG/CSS drawn in code and all sound is
synthesized with WebAudio; nothing is copied from any commercial game.
