[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/myutan876/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/myutan876/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01-run-20261201

A checkers engine in at most 4,096 bytes of Python (standard library only)
for the make.fun bounty "The strongest checkers engine in 4 KB of Python".
Bounty page: https://make.fun/bounty/tiny-checkers-01-run-20261201

`main.py` is the whole engine: a bitboard alpha-beta search with a
transposition table, killer/history move ordering, quiescence through forced
captures, and iterative deepening to a fixed node budget (20,000 nodes/move
after the first iteration), so every move is deterministic and replayable.
It talks to the env at `MAKEFUN_ENV_URL` and plays every game of the trial.

## Layout

- `main.py` — the engine (3,330 bytes; a golfed source packed with the kit's official `makefun compress`)
- `LICENSE` — MIT
