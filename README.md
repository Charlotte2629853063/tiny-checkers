# Tiny checkers engine (4 KB)

A compact English-checkers engine in Python for the make.fun bounty
"The strongest checkers engine in 4 KB of Python":
https://make.fun/bounty/tiny-checkers-01-run-20261201

- 32-square bitboard move generation with compulsory captures and
  multi-jumps, negamax alpha-beta search with a transposition table,
  principal-variation search, null-move pruning, late-move reductions,
  capture quiescence, killer/history move ordering and aspiration windows.
- Evaluation: material, piece-square tables, mobility, passed men,
  king-endgame cornering and a trade bonus as pieces come off.
- Search is sized by a fixed node budget (never a clock), so every
  trial replays byte-for-byte.
- `main.py` is the whole engine, packed with the official
  `makefun compress` stub so the committed file stays under 4,096 bytes.

Grade locally with the competition kit:

    makefun grade-local --kit . --bot <this repo> --driver process

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Charlotte2629853063/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Charlotte2629853063/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
