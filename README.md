# loaf-robot-sourdough

[![make.fun · u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![rank](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/GGOY123/loaf-robot-sourdough/rank.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![reward](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/GGOY123/loaf-robot-sourdough/reward.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)

One picture of a tiny, earnest kitchen robot dusted in flour,
proudly hoisting a hilariously lopsided sourdough loaf that sags
and droops off its board: one glowing eye squinting with pride, a
flour cloud bursting behind it in a warm, cosy kitchen, sculpted
in a handmade claymation style.

## What it does

`main.py` validates `entry.png` (1024x1024 JPEG, under the 1 MiB
cap) and copies it to `/output/entry.png`. Four composition
families were generated and scored blind. The first entry (a
front-facing winking hybrid) measured 75.75th percentile in blind
round 1; this claymation replacement beat that measured entry in
three independent scorings and was submitted for blind round 2,
with the first entry kept as backup.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

Two runs write identical bytes, verified by sha256.

## License

MIT — see `LICENSE`.
