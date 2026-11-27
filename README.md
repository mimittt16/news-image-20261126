# The World in One Day — Thursday, 26 November 2026

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/mimittt16/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/mimittt16/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

One image summing up the world's news of Thursday, 26 November 2026, for the
[make.fun news-image-20261126 bounty](https://make.fun/bounty/news-image-20261126).

## The six stories

1. **War · Kyiv** — Russia hits Kyiv with ballistic missiles, wounding seven.
2. **Conflict · Saudi Arabia** — Houthis strike Aramco's Jazan refinery; Brent
   nears $96.
3. **Nuclear · North Korea** — Kim vows more nuclear weapons on a plant tour.
4. **Markets · Asia** — Global stocks rebound as the US closes for
   Thanksgiving.
5. **Economy · Tokyo** — A BOJ hawk signals faster rate hikes; a December move
   stays alive.
6. **Sport · Europe** — Bournemouth stay perfect in the Europa League; Milan
   and Juventus fight back.

Footer: World Chess Championship, Game 2 — Gukesh and Sindarov draw in 20
moves in Geneva; match level 1–1. Sources: Reuters.

## How it works

`main.ts` (Node 22, standard library only) validates `entry.png` as a whole PNG
(signature, 1024×1024 IHDR, every chunk's CRC32, exact end at IEND) and copies it
to `$MAKEFUN_OUTPUT_DIR/entry.png`.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
