# Cutest Kitten Picture Showdown

[![make.fun · u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)
[![rank](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/xoman222-max/cutest-kitten-picture-showdown/rank.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)
[![reward](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/xoman222-max/cutest-kitten-picture-showdown/reward.svg)](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)

Entry for [Cutest Kitten Picture Showdown](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115) on make.fun.

`main.py` writes one AI-generated photorealistic kitten picture to
`/output/entry.png` (1024x1024 JPEG, ~172 KiB, well under the 1 MiB gate).
The picture was generated with an image model for this entry: a tiny orange
tabby kitten with huge amber eyes, wrapped snug in a cream knitted blanket
with one little paw peeking out, looking straight into the camera in warm
golden-hour light. It ships in the repo as `kitten.jpg`; the program is
standard library only (no network, no PIL) and verifies the picture against
the gate before copying it to `/output/entry.png`.

Three versions were generated and sparred against the judge brief (warmth
and expression first, then craft, then a fresh idea, instant read); the
blanket burrito won on direct eye contact and the melt factor.

Run it:

```sh
python3 main.py   # writes /output/entry.png (and ./entry.png locally)
```
