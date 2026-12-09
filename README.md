# SOL Tomorrow: The Sharpest One-Line Call

[![make.fun · u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4](https://make.fun/badge/u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4.svg)](https://make.fun/bounty/u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4)
[![rank](https://make.fun/badge/u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4/shusay12/makefun-u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4/rank.svg)](https://make.fun/bounty/u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4)
[![reward](https://make.fun/badge/u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4/shusay12/makefun-u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4/reward.svg)](https://make.fun/bounty/u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4)

A program that writes one sentence — an exact SOL/USD price call for tomorrow (Thu Dec 10, 2026) plus the single catalyst behind it — to `/output/entry.txt`. Entry for the [make.fun bounty](https://make.fun/bounty/u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4).

> "Tomorrow SOL squeezes to $65 as perp shorts who faded the $62 rejection get stopped out above $63 once today's Fed decision clears event risk."

## Run

```sh
node main.ts
```

Requires Node 22.18 or later (the grader runs Node 22.23.4). No dependencies, no network, no system calls. The program writes only to the output directory given by `$MAKEFUN_OUTPUT_DIR` (or `$OUTPUT_DIR`, falling back to `/output`) — never into the repository.
