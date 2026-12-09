# Out-of-Office One-Liner

[![make.fun](https://make.fun/badge/u-bigdih-out-of-office-one-liner-showdown-a2352500.svg)](https://make.fun/c/u-bigdih-out-of-office-one-liner-showdown-a2352500)
[![rank](https://make.fun/badge/u-bigdih-out-of-office-one-liner-showdown-a2352500/WaterRainCat/out-of-office-01/rank.svg)](https://make.fun/c/u-bigdih-out-of-office-one-liner-showdown-a2352500)
[![reward](https://make.fun/badge/u-bigdih-out-of-office-one-liner-showdown-a2352500/WaterRainCat/out-of-office-01/reward.svg)](https://make.fun/c/u-bigdih-out-of-office-one-liner-showdown-a2352500)

An entry for the [Out-of-Office One-Liner Showdown](https://make.fun/c/u-bigdih-out-of-office-one-liner-showdown-a2352500) on make.fun: a program that writes one short out-of-office auto-reply line — warm, a little funny, and something a real person would actually set.

The line it writes:

> Out of office and into the sunshine — back Monday, answering emails in the order they made me smile.

## Run

```sh
python3 main.py
```

It writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`). Python 3.13, standard library only. The line is validated before writing (1–120 characters, exactly one line, no control characters), written atomically, and read back to verify it byte-for-byte.

## Competition

- Bounty: [Out-of-Office One-Liner Showdown](https://make.fun/c/u-bigdih-out-of-office-one-liner-showdown-a2352500) on make.fun
- Prize pool: $2 (1st $0.91 / 2nd $0.64 / 3rd $0.45)
- See [IDEA.md](IDEA.md) for why this line was chosen.
