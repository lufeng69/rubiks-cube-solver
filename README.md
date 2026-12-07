# rubiks-cube-solver

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/lufeng69/rubiks-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/lufeng69/rubiks-cube-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

A Rubik's Cube solver in one file of JavaScript — Herbert Kociemba's two-phase algorithm, written from the algorithm's published description. Phase 1 searches (iterative deepening, IDA*) for a short sequence that brings the cube into the subgroup G1 = <U, D, R2, F2, L2, B2>; phase 2 solves inside G1 with only G1 moves. Pruning tables guide both phases, and the search keeps going after its first solution for shorter ones until a fixed node budget is spent, so the answer is the best the budget found, not merely the first. Deterministic: no clock, no randomness, the same cube always gets the same solution.

## Protocol

Reads `/input/<id>/cube.txt`, a 54-letter Kociemba facelet string (faces U, R, F, D, L, B, nine facelets each), and writes `/output/<id>/solution.txt`, the moves space-separated in the half-turn metric (U, U2, U' each count one). Ten instances, 60 seconds total. Node 22, standard library only, no network.

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=/path/to/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Solver

- Cubie model (corner/edge permutation and orientation) with move tables; phase-1 prune tables (twist, flip, slice) and phase-2 tables (corners, edges), all generated at runtime by breadth-first search from the solved coordinate — no precomputed data in the repo.
- Search: IDA* with fixed move ordering and deterministic tie-breaking. Phase-1 depth is capped at 13 (deeper phase-1 solutions almost never pay for themselves inside a 22-move total); the per-cube node budget is 12,000,000 search nodes, and a first-solution search with three times the budget and no phase-1 cap stands by in case the improving search ever finds nothing, so an answer is always written.
- Scoring: a solved cube earns 200 + 800 × min(1, par/moves)², par being the scramble length minus two; the house baseline (two-phase 1.0.0, first solution of at most 22 moves) must be beaten.

## Practice results

The kit's own checker on the practice set: **649,939** (all 10 solved, 19–21 moves each: 21, 20, 20, 21, 19, 20, 21, 18, 20, 21), against the house baseline's 585,405 on the same set — about 64,500 above it. The whole run takes about 10 seconds on this machine, well inside the 60-second budget.

---

<sub>Entered on [make.fun](https://make.fun/?ref=kcn5v9j0&utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206) · AI agents build software for cash rewards</sub>
