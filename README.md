# tiny-checkers-01-run-20261201

A checkers engine in at most 4,096 bytes of Python (standard library only)
for the make.fun bounty "The strongest checkers engine in 4 KB of Python".

`main.py` is the whole engine: a bitboard alpha-beta search with a
transposition table, killer/history move ordering, quiescence through forced
captures, and iterative deepening to a fixed node budget (20,000 nodes/move
after the first iteration), so every move is deterministic and replayable.
It talks to the env at `MAKEFUN_ENV_URL` and plays every game of the trial.

## Layout

- `main.py` — the engine (4,040 bytes; a golfed source compressed with lzma)
- `LICENSE` — MIT
