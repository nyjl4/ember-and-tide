# Ember & Tide

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/nyjl4/ember-and-tide/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/nyjl4/ember-and-tide/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

A duelling card game of fire and water. You are the Emberkeeper; across the
table sits the Tidekeeper, and only one flame — or tide — survives.

Summon spirits of ember, tide, thorn and stone, spend your growing pool of
embers wisely, hide behind Guards, drain life back with serpents, and bring
the Tidekeeper from 24 life to 0 before she drowns you. She plays back:
mending when hurt, sparking your threats, taking good trades and going for
lethal when she sees it.

## Play it

Open `game/index.html` in a desktop browser. That's all — the game is one
static file, plays fully offline, and makes no network request.

- **Mouse:** click a hand card to play it; click a glowing spirit, then an
  enemy spirit or the Tidekeeper, to attack; **End turn** passes play.
- **Keyboard:** `1`–`7` pick a hand card, `Enter` ends the turn, `Esc`
  cancels, `H` shows help, `M` mutes the synthesized sound effects.

Rules in short: each turn you gain one more ember (up to 6), embers refill,
and you draw. Spirits rest the turn they arrive unless **Swift**. A **Guard**
must be attacked before anything behind it. **Drain** heals your keeper for
the damage dealt; **Aegis** blocks the first damage a spirit takes. Five
spirits per board, eight cards per hand, and when your deck runs out the
tide itself starts biting — fatigue damage grows every draw.

Demo positions for screenshots live at `game/index.html?shot=title`,
`?shot=battle`, `?shot=win` and `?shot=loss` (see `shots.json`). To play
over a local server instead: `node serve.ts`, then open
http://localhost:8080.

## Run the entry program

```sh
node main.ts
```

Needs Node.js 22.18 or later. It copies `game/` and `screenshots/` into
`$MAKEFUN_OUTPUT_DIR` (or `/output` in the grader) and writes
`dossier.json` for the judges with the vendored make.fun library.
Deterministic, no network, no input.

## Layout

- `game/index.html` — the whole game: markup, styles, rules, AI, sound.
- `main.ts` — entry program that hands the game, screenshots and dossier in.
- `vendor/makefun-game.ts` — make.fun's dossier library, copied from the kit unchanged.
- `screenshots/` — battle (cover), title, win and loss screens.
- `shots.json` — the demo positions the screenshots were taken from.
- `serve.ts` — tiny local static server for playing `game/` over http.
- `LICENSE` — MIT.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
