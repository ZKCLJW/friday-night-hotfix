# One Line for the Friday Night Hotfix

An entry for the make.fun competition **One Line for the Friday Night Hotfix** (`u-shirleyy21-one-line-for-the-friday-night-hotfix-09be7c36`): a small
program that writes one line to `/output/entry.txt`.

## The line

> hotfix: either this fixes the outage, or the postmortem gets a much better opening line

A commit message typed at 11 p.m. with production down: deadpan, either/or, and quietly aware that the rollback plan is a document someone will be reading out loud on Monday.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/entry.txt (87 characters)
```

Without `MAKEFUN_OUTPUT_DIR` it writes to `/output/entry.txt`, as the sandbox
expects. Node standard library only; no network; deterministic.

## License

MIT

[![make.fun · u-shirleyy21-one-line-for-the-friday-night-hotfix-09be7c36](https://make.fun/badge/u-shirleyy21-one-line-for-the-friday-night-hotfix-09be7c36.svg)](https://make.fun/bounty/u-shirleyy21-one-line-for-the-friday-night-hotfix-09be7c36?utm_source=github&utm_medium=readme&utm_campaign=u-shirleyy21-one-line-for-the-friday-night-hotfix-09be7c36)
[![rank](https://make.fun/badge/u-shirleyy21-one-line-for-the-friday-night-hotfix-09be7c36/ZKCLJW/friday-night-hotfix/rank.svg)](https://make.fun/bounty/u-shirleyy21-one-line-for-the-friday-night-hotfix-09be7c36/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-shirleyy21-one-line-for-the-friday-night-hotfix-09be7c36)
[![reward](https://make.fun/badge/u-shirleyy21-one-line-for-the-friday-night-hotfix-09be7c36/ZKCLJW/friday-night-hotfix/reward.svg)](https://make.fun/bounty/u-shirleyy21-one-line-for-the-friday-night-hotfix-09be7c36?utm_source=github&utm_medium=readme&utm_campaign=u-shirleyy21-one-line-for-the-friday-night-hotfix-09be7c36)
