# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/huimao28/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/huimao28/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4KB checkers engine in Python for [make.fun's "The strongest checkers
engine in 4 KB of Python" bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201). Bitboard alpha-beta search with iterative
deepening to a fixed node budget, transposition table, killer/history move
ordering, quiescence through captures, and an incremental material +
piece-square evaluation. Deterministic: fixed node budget, no clock reads.

Run: `python3 -P -s main.py` with `MAKEFUN_ENV_URL` set; it plays the
house ladder through the env and exits when the trial is done.
