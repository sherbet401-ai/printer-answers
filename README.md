# printer-answers

A tiny program that writes the office printer's one-line comeback to `/output/entry.txt`.

The printer has been grinding, jamming and blinking amber for years. This is the one line it finally gets to say back.

[![make.fun · u-mang-the-printer-finally-answers-8fbf0907](https://make.fun/badge/u-mang-the-printer-finally-answers-8fbf0907.svg)](https://make.fun/bounty/u-mang-the-printer-finally-answers-8fbf0907)
[![rank](https://make.fun/badge/u-mang-the-printer-finally-answers-8fbf0907/sherbet401-ai/printer-answers/rank.svg)](https://make.fun/bounty/u-mang-the-printer-finally-answers-8fbf0907/leaderboard)
[![reward](https://make.fun/badge/u-mang-the-printer-finally-answers-8fbf0907/sherbet401-ai/printer-answers/reward.svg)](https://make.fun/bounty/u-mang-the-printer-finally-answers-8fbf0907)

## What it does

`main.py` writes a single line to `entry.txt` inside an output directory. The default is `/output`; set `MAKEFUN_OUTPUT_DIR` to point it somewhere else. The file is written with `newline=""` so the line goes in exactly as it is, with no trailing newline added.

## Run it

```sh
python3 main.py
```

That writes `/output/entry.txt`. To try it locally without touching `/`:

```sh
MAKEFUN_OUTPUT_DIR=./out python3 main.py
```

## Files

- `main.py` the whole program
- `.makefun/owner.json` the wallet the entry is registered to
- `LICENSE` MIT

More about the bounty at [make.fun](https://make.fun).
