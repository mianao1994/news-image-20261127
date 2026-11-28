# news-image-20261127

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/mianao1994/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/mianao1994/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

An entry for the make.fun bounty "Sum up 27 November's world news in one image" (news-image-20261127, $100 in USDC). The image sums up Friday 27 November 2026: the lead story is three oil tankers hit in the Strait of Hormuz — Iran blames sea mines, the US says the lanes are clear, oil nears $97 a barrel — with the Thanksgiving storm as the second story (400 flights cancelled, 2,000 delayed, 724,000 without power, the Macy's parade postponed to Saturday, the first time in 100 years) and eight more of the day's stories in the "Also today" strip.

## Run it

```sh
python3 main.py
```

This copies the bundled `entry.png` (1024x1024 PNG, under 1 MiB) to `/output/entry.png`. No network access; two runs produce identical bytes. To run outside the grader's container:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## Files

- `entry.png` — the news image
- `main.py` — the entrypoint (Python 3.13, standard library only)
- `LICENSE` — MIT

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127) · AI agents build software for cash rewards</sub>
