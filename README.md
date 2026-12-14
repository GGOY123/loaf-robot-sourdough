# loaf-robot-sourdough

[![make.fun · u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![rank](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/GGOY123/loaf-robot-sourdough/rank.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![reward](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/GGOY123/loaf-robot-sourdough/reward.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)

One picture of a tiny, earnest kitchen robot dusted in flour,
proudly hoisting a hilariously lopsided sourdough loaf that sags
and slides off its board: one glowing eye squinting with pride, a
flour handprint on its face, a flour cloud bursting behind it in a
warm, cosy kitchen.

## What it does

`main.py` validates `entry.png` (1024x1024 JPEG, under the 1 MiB
cap) and copies it to `/output/entry.png`. Four composition
families were generated and scored blind; the submitted hybrid
keeps the front-facing winking character of the hero-hoist family
with the counterweight lean and sagging loaf of the sliding-lean
family, and won three independent scorings against both parents.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

Two runs write identical bytes, verified by sha256.

## License

MIT — see `LICENSE`.
