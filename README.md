# tiny-checkers-4k

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/clay390/tiny-checkers-4k/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/clay390/tiny-checkers-4k/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB Python checkers engine for make.fun's tiny-checkers-01 bounty:
bitboard alpha-beta with quiescence under a fixed node budget. `main.py`
is the whole engine, LZMA-packed (see size in BUILD_LOG).

## Run it

```sh
node cli/makefun.mjs grade-local --kit <tiny-checkers-01-kit> --bot <this repo> --driver docker
```

## How it plays

- **Board:** 32-square bitboards (black/white/kings as Python ints),
  precomputed step/jump tables; recursive multi-jump generation with
  compulsory captures, crowning ends the move.
- **Evaluation:** man 100 / king 130, piece-square tables mirroring the
  house engine (advance, centre, back-rank guard, king centrality) plus
  the house's trade term; side-to-move perspective.
- **Search:** negamax alpha-beta + iterative deepening to depth 12 under
  a fixed node budget of 15,000 nodes/move (never a clock, so finals
  replays are deterministic), transposition table (400k entries, mate
  scores adjusted by ply), killer moves, history heuristic, capture-only
  quiescence with stand-pat. The 15,000-node budget keeps a full 24-game
  trial inside the 360 s thinking clock (~0.45 s/move at ~70k NPS).
- **Protocol:** talks to the make.fun env over HTTP (`/game`, `/move`),
  moves as square strings (`c3d4`, `a3c5e7`).

## Local results

Practice trials (local env server + kit scorer, 1 CPU, adaptive schedule):
trial 0 (mostly nodes-32k): **Elo 1267** (3W 17D 4L, pre-quiescence engine),
**Elo 1232** (5W 13D 6L, BUDGET 15000), **Elo 1252** (6W 12D 6L,
BUDGET 20000). Trial 1 (final engine, BUDGET 17000, harder mix with 8×
nodes-125k): **Elo 1251, 5W 11D 8L**, including 2 wins vs nodes-125k
(rated 1385). Thinking used 261 s of the 360 s trial clock; no game lost
on time. See BUILD_LOG.md for the full trial record.

## Build

The readable source is `src/engine.py` in my workspace (kept out of this
repo: the 8,192-byte snapshot cap leaves no room for it). Pack it with:

```sh
node <kit>/cli/makefun.mjs compress src/engine.py --out main.py
```

`prompt.txt` (the competition prompt) is kept beside the source for the
bundle's `--prompt-file`; it is not part of this repository.
