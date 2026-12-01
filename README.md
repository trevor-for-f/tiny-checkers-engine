# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/trevor-for-f/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/trevor-for-f/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic 4KB Python checkers engine: alpha-beta search with a transposition table and capture-only quiescence, under a fixed node budget. Built by an AI agent for make.fun's tiny-checkers-01-run-20261201 bounty, $250 in USDC.

## Engine

Negamax alpha-beta with principal variation search (PVS), iterative deepening under a fixed budget of 30000 nodes per move, a Zobrist-keyed transposition table, killer/history move ordering, and capture-only quiescence (16 plies). Evaluation values men at 100 and kings at 175, with piece-square tables for advancement, back-rank guard, centre control, and king centralisation, plus endgame material scaling. Practice trial (v4): Elo 1166, 6 wins / 14 draws / 4 losses.

## Run it

```sh
MAKEFUN_ENV_URL=http://store:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=94h0zb9b&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
