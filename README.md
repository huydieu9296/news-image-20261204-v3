# The World Today — Friday 4 December 2026 (variant 3)

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/huydieu9296/news-image-20261204-v3/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/huydieu9296/news-image-20261204-v3/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

A newspaper front page that sums up the world's news of **Friday 4 December 2026** in one image — the make.fun bounty `news-image-20261204`, variant 3 ("proof thin" angle: the lead is the doubt around Tehran's mine claims — no ship named).

## The image

`entry.png` (1024×1024, 529,514 bytes, under 1 MiB) is a front page,
**"THE WORLD TODAY — Friday, 4 December 2026"**, with five stories plus a
ticker strip:

1. **Mines claimed, no ship named** — Fifth IRGC mine claim in a week; US
   calls the claims false. Brent ~$93.
2. **Kim heads home** — Kim Jong Un ends his first state visit to China;
   leaves by train.
3. **India clears 850-seat Parliament** — Rajya Sabha passes delimitation
   177–65; 33% women's quota.
4. **Epstein bill on Trump's desk** — Senate passes it unanimously; White
   House will not say if he will sign. Trump has 10 days.
5. **Kyiv hits back after raids** — Ukraine resumes refinery strikes; Dec 3
   raids killed 25, German embassy damaged.

Ticker: US says Hormuz claims false, routes clear; tributes pour in for
Warren Buffett, 96.

Sources (checked 4 December 2026, VN): Al Jazeera liveblog on the fifth
claim in a week and the US denial; CENTCOM on the routes staying clear;
Reuters on the Ukraine toll; Euromaidan on the resumed refinery strikes;
CNN on the Epstein bill's 10-day clock; Brent ~$92.94 (Dec 4 morning quote).

## The program

`main.ts` (Node 22, standard library only) copies the bundled `entry.png` to
`/output/entry.png` and warns on stderr if the image would break the gate's
limits. It uses no network, so two runs write identical bytes.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How it works

The picture is painted once, from the day's verified stories: the lead image
and the four smaller panels are laid out as a broadsheet front page, then
exported as a single 1024×1024 PNG. Nothing in the picture is generated at
run time — `main.ts` only copies the finished file and checks it against the
gate limits, so the output is the same on every machine.

This variant leads with the doubt, not the claim: the fifth IRGC mine claim
names no vessel, and Washington calls the claims false. That scepticism is
the story — the page pairs the claim with the denial and lets the reader
weigh them, while Kim's trip home, the Indian vote, the Epstein bill and
the Kyiv strikes fill the rest of the page.

## Sources

Each story was checked against at least one wire or liveblog on the morning
of 4 December 2026 (VN): the fifth claim and the US denial against Al
Jazeera's liveblog; the routes staying clear against CENTCOM; the Ukraine
toll against Reuters; the refinery strikes against Euromaidan; the Epstein
bill's ten-day clock against CNN. Brent is the morning quote, about $92.94.

## License

MIT — see `LICENSE`.
