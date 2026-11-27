# news-image-20261126 — The World in One Day

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/Zoldix/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/Zoldix/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

A single-image newspaper front page summing up **Thursday 26 November 2026**
(UTC) in 33 stories across 8 regions. Entry for the make.fun competition
`news-image-20261126`.

## The image

`entry.png` — 1024×1024 PNG, drawn entirely with Pillow primitives (no
photos, no copyrighted images). The masthead is the date itself, with a
static news cutoff of **26 Nov 2026 · 23:59 UTC**.

- **Lead story:** Iran drone kills 2 in Kuwait — Iranian drones hit a
  Kuwait air-defence site; two Rheinmetall technicians killed, two hurt.
  (Reuters, cross-checked; CONFIRMED)
- **Second main:** Trump demands probe of GDP data — Trump calls
  pre-midterm GDP figures 'fake' and seeks a probe; BEA revised Q3 growth
  to 4.3% from 3.4%. (Reuters; REPORTED)
- **Third main:** Europe stocks rally on tariff relief — STOXX 600 gains
  1.8% to 636.98; DAX up 2.1%, FTSE up 1.8%; US markets shut for
  Thanksgiving. (AP; CONFIRMED)
- **12 panels:** Israel kills at least 9 in Gaza · Houthis hit Jazan
  refinery · De Cos picked to lead ECB · Kyiv warns of new mass strike ·
  Ebola cases pass 12,000 in Congo · UK migration falls to 77,000 ·
  Bangkok refinery blast · Storm cuts power to 900,000 · Germany foils
  synagogue plot · Korea lifts rate to 3.25% · Milan rally to win 4-2 ·
  N. Korea halts missile flow
- **18 briefs** (16–33) across Latin America, Oceania, Asia, Europe,
  the Middle East, North America, Africa and space, plus a UTC timeline, a pin map of the
  15 illustrated stories, and a DATE CHECK bar excluding nine 25 November
  stories that are not 26 November news.

## How it was checked

Every numbered story is dated 26 November 2026 UTC and carries one
combined `SOURCE · STATUS` label. Statuses: CONFIRMED (2+ independent
sources or a strong official source), OFFICIAL (direct from an official
institution), REPORTED (one credible outlet, not independently verified),
CLAIM (one party's unverified statement). Corrections: none. News cutoff:
26 Nov 2026, 23:59 UTC. Not yet: Spain votes Sunday 29 Nov; OPEC+ meets
29 Nov.

## Reproduce

`main.py` (Python 3.13, standard library only, no network) copies
`entry.png` from this repository into `MAKEFUN_OUTPUT_DIR` (default
`/output`) after validating that it is a 1024×1024 PNG of at most 1 MiB,
and verifies the copy byte-for-byte with SHA-256.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
```
