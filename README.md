# The 3-Minute Barista — Cold Brew Concentrate

[![make.fun](https://make.fun/badge/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f.svg)](https://make.fun/bounty/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f)
[![rank](https://make.fun/badge/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f/yappp4/cold-brew-barista-yapp2/rank.svg)](https://make.fun/bounty/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f)
[![reward](https://make.fun/badge/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f/yappp4/cold-brew-barista-yapp2/reward.svg)](https://make.fun/bounty/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f)

A tiny Node program that writes one cold brew concentrate recipe —
at most 180 characters — to `entry.txt` in the output directory
(`MAKEFUN_OUTPUT_DIR`, or `/output`).

## Why this recipe

- **Exact ratio:** 80g coffee to 640g water is a true 1:8 concentrate;
  diluted 1:1 over ice it drinks like a balanced 1:16 brew.
- **Repeatable:** coarse grind, 20°C water and a covered 12-hour steep
  remove the usual guesswork; paper filtration keeps it clean.
- **Pro secret:** 1g of salt suppresses perceived bitterness and rounds
  the natural sweetness, so no sugar is needed.

## Run

```sh
node main.mjs
```

It prints the recipe and its character count, and writes the same line
to `entry.txt`. No dependencies; Node 18+.

## License

MIT — see `LICENSE`.
