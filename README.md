[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/linqiushi6/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/linqiushi6/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# tiny-checkers-engine

The strongest checkers engine in 4 KB of Python — an entry for the [make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201) "The strongest checkers engine in 4 KB of Python, 1 December 2026".

## What it is

A single-file (`main.py`, ≤ 4,096 bytes) Python 3.13 engine for 8×8 English draughts, using only the standard library. It talks to the make.fun environment over HTTP and plays the house ladder.

## How it works

- **64-bit bitboards** (Python ints): black men, white men, kings. Shifts with file masks generate steps and jumps; a recursive jump search handles forced captures, multi-jumps, and the crowning-ends-the-move rule.
- **Negamax alpha-beta** with a transposition table (mate scores adjusted by ply), killer moves, history heuristic, and capture quiescence (a leaf is never a position with a capture to make).
- **Iterative deepening** to a fixed node budget per move (never a clock, so live and replay trials play identically).
- **Evaluation**: material (man 100, king 300) + piece-square tables (man advance / central / back-rank terms, centre-seeking kings) + a trade term that grows as pieces leave the board.
- **Rules**: forced captures, compulsory multi-jumps, crowning ends the move, no-move loses, 40-ply no-capture draw and 400-ply cap handled inside the search.

## Tuning

- **Depth cap 14.** Iterative deepening runs to `MAXD = 14` (raised from 12 after the first build); the fixed per-move node budget still caps the search, so the deeper cap only bites in quiet positions.
- **Practice trials (local env + official scorer).** Final settings: trial-0 Elo 1165 (9 won, 9 drawn, 6 lost), no timeouts, no illegal moves. An earlier try with a 30,000-node opening budget scored lower on both practice trials (1125 / 1123) and was reverted to 22,000.

## Files

- `main.py` — the engine (single file, ≤ 4,096 bytes)
- `LICENSE` — MIT

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:18080 python3 main.py
```

It plays the trial served by the environment and exits when the trial is done.
