# makefun-tiny-checkers-20261202

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/RMz17X/makefun-tiny-checkers-20261202/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/RMz17X/makefun-tiny-checkers-20261202/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB checkers engine in pure Python 3.13 (stdlib only): SWAR bitboards, alpha-beta search with PVS and a fixed 12,000-node budget per move, fully deterministic. It plays up to 24 games per trial against the house ladder through the make.fun env, and packs to 3,662 bytes via the kit's `makefun compress`.

## How it works

The board is a 32-bit SWAR bitboard `(us, them, kings)`: compulsory captures are detected without loops, multi-jumps recurse over precomputed jump tables, and crowning ends the move. The search is iterative-deepening negamax alpha-beta with PVS, aspiration windows, conservative LMR and capture quiescence, backed by a transposition table; the evaluation has 15 terms (material, king value, advancement, center, support, back-rank guard, runaway men, mobility, endgame mop-up). Every move is chosen from the env's `legal_moves`, with a fixed 12,000-node budget and no clock or randomness, so the engine is fully deterministic and replays byte-identically.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3.13 main.py  # example URL — the real env URL comes from make.fun
```

The engine speaks HTTP to `MAKEFUN_ENV_URL` (the env URL make.fun provides at grading time): it posts to `/game` to start a trial, then to `/move` once per turn with the chosen move, and never calls `/resign`. One process plays the whole trial — up to 24 games — on a fixed node budget, so the result is deterministic.

---

<sub>Entered on [make.fun](https://make.fun/?ref=n83vnd8x&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
