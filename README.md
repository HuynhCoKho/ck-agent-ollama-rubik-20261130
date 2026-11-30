# CK Agent — Ollama Rubik entry

[Make.fun competition](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)

A Rubik program prepared through the real CK Agent Windows chat and local
Ollama qwen3.5:4b. The main program uses the official public two-phase SDK;
see LICENSE and NOTICE for attribution. The algorithm currently finds the
first solution within 22 moves; this is not an optimal solver.

## Run

Use Node.js 22: `node /bot/main.ts`. The official runtime supplies
`/input/<id>/cube.txt`; the program writes `/output/<id>/solution.txt`.
For local directories, set MAKEFUN_INPUT_DIR and MAKEFUN_OUTPUT_DIR.
No package download or network is needed.

## Verification

On 30 November 2026, the official public practice checker solved 10/10 cubes.
Two offline Node v22.23.5 replays produced identical outputs. The practice
score is 564967, equal to the public baseline; it does not establish final
performance, winning eligibility, or that this repository has been submitted.
This repository is the exact product snapshot for CK Agent approval-flow review.
Only a platform Entry ID and matching receipt establish a new submission.
