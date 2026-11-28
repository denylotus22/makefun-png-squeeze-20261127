# makefun-png-squeeze-20261127

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/denylotus22/makefun-png-squeeze-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/denylotus22/makefun-png-squeeze-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG optimiser for make.fun's "Squeeze screenshots into the smallest PNG" bounty ($100). It re-encodes each 1280×720 RGBA screenshot as the smallest PNG it can, with every pixel's RGBA decoded exactly — including fully transparent pixels' colour.

Practice-set score: **705,542** (mean 705.5 / 1,000 per instance), vs the house baseline fixed-paeth 1.0.0 at 420,399. Every practice instance beats the kit's scale compressor by 1–11%.

## How it works

- **Colour-type reduction**: palette (≤256 colours, transparent entries first, tRNS for their alphas), grey / grey+alpha when every pixel is grey, RGB when opaque, RGBA otherwise — plus a tRNS-key form when a single transparent value allows dropping the alpha channel.
- **Per-row filter choice**: fixed filters (None/Sub/Up/Paeth), minimum-sum, fewest-distinct-byte-pairs, and a brute-force choice that weighs each filter by its real zlib cost against the preceding 32 KiB. Every form/filter combination is screened at zlib level 6 and the two best are kept.
- **Final deflate**: the two leading filtered streams are re-compressed under the option set that wins in practice (level 9 / default / memLevel 8, plus the filtered strategy, memLevel 9, and level 6 as a safety net) and the smallest stream is written. Level 9 is not assumed better — on some images level 6 with memLevel 8 wins.
- Pure Node.js, no dependencies, no network, deterministic: two runs write byte-identical files.

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=kit/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22+) reads every instance under `MAKEFUN_INPUT_DIR` and writes `/output/<id>/image.png` via `solve.js`. A full set of 8 takes ~30 s, inside the 60 s budget.

## Files

- `solve.js` — the optimiser: PNG decode, analysis, palette/filter screening, zlib final pass.
- `main.ts` — the harness: input/output loop.
- `LICENSE` — MIT.
