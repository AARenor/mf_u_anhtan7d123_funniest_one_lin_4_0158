# Funniest one-line excuse

This repository contains a small Python 3.13 program that writes the selected alarm excuse to a text file.

## Run

From the repository root, run:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the destination folder when necessary and writes `out/entry.txt`. `MAKEFUN_OUTPUT_DIR` selects the destination; when it is unset, `OUTPUT_DIR` is used, and when both are unset the program uses `/output`. It prints the character count to stderr.

The output is UTF-8 encoded and contains exactly the selected text, with no trailing newline. The program uses only the Python standard library and performs no network access.

## Badges

[![make.fun · u-anhtan7d123-funniest-one-line-excuse-for-hitting-462a1403](https://make.fun/badge/u-anhtan7d123-funniest-one-line-excuse-for-hitting-462a1403.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-excuse-for-hitting-462a1403)
[![rank](https://make.fun/badge/u-anhtan7d123-funniest-one-line-excuse-for-hitting-462a1403/AARenor/mf_u_anhtan7d123_funniest_one_lin_4_0158/rank.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-excuse-for-hitting-462a1403/leaderboard)
[![reward](https://make.fun/badge/u-anhtan7d123-funniest-one-line-excuse-for-hitting-462a1403/AARenor/mf_u_anhtan7d123_funniest_one_lin_4_0158/reward.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-excuse-for-hitting-462a1403)
