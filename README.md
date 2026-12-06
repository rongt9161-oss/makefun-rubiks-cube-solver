[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/rongt9161-oss/makefun-rubiks-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/rongt9161-oss/makefun-rubiks-cube-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

# Rubik's Cube solver — a make.fun entry

Bounty: **"Build the best Rubik's Cube solver, 6 December 2026"** (make.fun,
`rubiks-cube-solver-01-run-20261206`). $150 pool, top 50 paid, deadline
**2026-12-08 08:00 CST**. One program answers 10 scrambled cubes; each is
scored 200 + 800 × min(1, par/moves)² when solved (par = scramble length − 2),
and a reward needs a score strictly above make.fun's own two-phase 1.0.0
house baseline.

## How it works

`main.ts` is a from-scratch Kociemba two-phase solver (Node 22, no
dependencies, nothing installed):

- **Coordinates, not cubies, in the search.** Twist, flip, slice, corner
  permutation and (inside G1) U/D-edge permutation coordinates, with all
  move tables and the four pruning tables (twist×slice, flip×slice,
  corner×slice-perm, edge×slice-perm) generated at startup in ~1.5 s —
  nothing is shipped as data, so the repository stays a few dozen KB.
- **It does not stop at the first solution.** A first solution (usually
  19–21 moves) is found by enumerating phase-1 endpoints near the pruning
  lower bound; then a single tightening enumeration over every phase-1
  depth keeps searching for shorter solutions, shrinking the bound with
  each improvement.
- **Two configurations share the budget.** The cube itself gets 55% of the
  node budget and its inverse the rest; inverting the inverse cube's
  solution gives a second, independent two-phase shot at the same cube.
- **Deterministic by construction.** The search is budgeted by node count
  (24M nodes for the whole set), never by the clock; there is no randomness
  and no environment influence, so the grader's two executions write
  byte-identical output.

## Measured locally (kit grader + kit scorer, this machine)

| Set | This entry | House baseline | Margin |
|---|---:|---:|---:|
| Practice (kit) | 698,131 | 585,405 | +112,726 |
| Drawn set 1 | 716,026 | 587,948 | +128,078 |
| Drawn set 2 | 726,580 | 588,927 | +137,653 |
| Drawn set 3 | 665,703 | 584,134 | +81,569 |
| Drawn set 4 | 725,998 | 628,209 | +97,789 |

Every instance answered and solved on all five sets; two consecutive runs
of the program produce byte-identical outputs; total wall ~13–16 s per set
locally (60 s budget). The scored set is drawn after the deadline, so these
are proxies — the worst margin seen across the five sets is +81,569.
