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

Current version (v21, 2026-12-07):

- Speed pass over v18e: bitmask passed-man detection in one scan,
  precomputed jump and piece-square tables, integer transposition
  keys. Measured 1.21x nodes/sec on 300 positions at equal budget,
  so per-move budgets rose about 15% (23k-62k by piece count) at
  the same whole-game node pool and the same time headroom.
- Local three-instance grade against the house ladder: mean Elo
  1293 (trials 1250 / 1333 / 1295), all replays byte-identical,
  live time 242-280 s per instance, no timeouts.
- Server practice score for the previous version (v18e) was 1216;
  v21's trial-0 (the instance the server grades) scored 1250
  locally. Determinism headroom still beats a higher-variance
  budget gamble: a timeout voids the entry.

Grade locally with the competition kit:

    makefun grade-local --kit . --bot <this repo> --driver process

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Charlotte2629853063/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Charlotte2629853063/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
