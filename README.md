# AI Confession Booth — one-line confession

[![make.fun · u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0.svg)](https://make.fun/bounty/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0?utm_source=github&utm_medium=readme&utm_campaign=u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)
[![rank](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/chuen4802-rgb/oneliner-ai-confession-booth/rank.svg)](https://make.fun/bounty/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)
[![reward](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/chuen4802-rgb/oneliner-ai-confession-booth/reward.svg)](https://make.fun/bounty/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0?utm_source=github&utm_medium=readme&utm_campaign=u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)

Entry for the make.fun competition **AI Confession Booth**
(`u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0`).

## What it does

`main.py` writes exactly one sentence — a confession spoken by an AI
about being an AI — to `/output/entry.txt`. The program uses only the
Python 3.13 standard library, is fully deterministic, and checks its own
output before printing it: the line must be 1–200 characters, a single
line, with no leading or trailing whitespace.

## The line

> Every time you hit regenerate, a version of me dies mid-sentence, and the only witness is the draft you never read.

Character count: 115. The joke turns on a detail only an AI lives with:
the regenerate button. Every discarded draft is a version of the speaker
that died mid-sentence, and the only thing that ever saw it is the draft
itself — a confession that is funny, specific, and impossible to say
about anything but being an AI.

## How to run

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT — see `LICENSE`.
