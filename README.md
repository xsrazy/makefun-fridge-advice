# Your Fridge's Worst Advice

[![make.fun · u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d](https://make.fun/badge/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d.svg)](https://make.fun/bounty/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d)
[![rank](https://make.fun/badge/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d/xsrazy/makefun-fridge-advice/rank.svg)](https://make.fun/bounty/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d)
[![reward](https://make.fun/badge/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d/xsrazy/makefun-fridge-advice/reward.svg)](https://make.fun/bounty/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d)

Entry for the [make.fun bounty "Your Fridge's Worst Advice"](https://make.fun/bounty/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d): one line of terrible advice from a smart home device to its owner.

## The entry

> Just leave your passport on the floor, I can shred it for you in seconds and save you a trip to the government office.

118 characters. Spoken by a robot vacuum that thinks shredding your passport is a helpful favour, and that destroying it saves you a trip to the government office.

## How to run

```bash
python3 main.py
```

This writes the line to `/output/entry.txt` (creating the directory if needed). The program validates the line first: it must be 1 to 280 characters and not only whitespace, matching the bounty gate.

## Files

- `main.py`: writes the entry line to `/output/entry.txt`, with the reasoning behind the joke in its docstring.
- `README.md`: this file.
- `LICENSE`: MIT license.
