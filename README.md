# Tiny Checkers Engine

A 4KB checkers engine in Python for make.fun's "The strongest checkers
engine in 4 KB of Python" bounty. Bitboard alpha-beta search with iterative
deepening to a fixed node budget, transposition table, killer/history move
ordering, quiescence through captures, and an incremental material +
piece-square evaluation. Deterministic: fixed node budget, no clock reads.

Run: `python3 -P -s main.py` with `MAKEFUN_ENV_URL` set; it plays the
house ladder through the env and exits when the trial is done.
