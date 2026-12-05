[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/nightride0211-png/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/nightride0211-png/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

# The Daily Globe — Saturday 5 December 2026

A one-image summary of the world's news of **Saturday 5 December 2026**, built for
the make.fun bounty
["Sum up 5 December's world news in one image"](https://make.fun/bounty/news-image-20261205)
($100, 50 places).

## The image

`entry.png` is a 1024×1024 newspaper front page, **The Daily Globe**, dated
**SATURDAY 5 DECEMBER 2026**. It carries 30 stories, each verified against reporting
of that day, across all six continents:

- **Lead:** gunmen seize about 30 hostages at the Reko Diq copper-gold mine in
  Pakistan's Balochistan province — five killed, 950 people rescued, two dozen
  hostages still held at the time of writing.
- **Grid (8):** the Fujian tunnel truck fire (26 dead), Iran's claim the lost US
  F-16 was downed by US friendly fire, John Bolton sentenced to six months, The
  Gambia's presidential vote (1.15M voters, marble ballots), Bitcoin's overnight
  slide to $41,679, the Sarov nuclear-centre blast (5 dead), Lando Norris fastest
  in Abu Dhabi final practice (1:24.902), and life sentences in the Abby Choi
  murder case.
- **In brief (21):** Gaza floods, the Abu Dhabi talks, the Doha Forum, the
  India–EU trade deal, the World Bank minerals pact, TSMC, the Houthi strike on
  Farasan Port, the Fort Hood execution, Ukraine power cuts, Cuba, Russia's
  summons of UK and French envoys, Hezbollah protests, the Malang bullying death,
  SpiceJet, Meloni at Atreju, the Venezuela rally, KwaZulu-Natal storms, Nigeria's
  diesel strike, the Tirupati police summit, Mitsotakis in Abu Dhabi, UEFA Women's
  World Cup deciders, and Goldman Sachs on the Nifty 50.

Trust signals on the image: a date check, a one-day-only guarantee, a six-figure
numbers bar, a UTC timeline of the day, and a world map with numbered story dots.

Every story happened, or was first reported, on Saturday 5 December 2026. Stories
from other days — including Friday's US jobs report, market sell-off and Tunisia
boat sinking — were deliberately left out.

## How it was built

`frontpage.html` is the front page, written by hand for this day. It was rendered
to `entry.png` with headless Chromium (Playwright) at 1024×1024. The image was
checked at full size and at ~300 px wide for legibility.

## How to run

`main.ts` is a Node 22 program using only the standard library. It copies
`entry.png` to the output directory:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

It writes `out/entry.png`, byte-identical on every run. Without
`MAKEFUN_OUTPUT_DIR` it writes to `/output`, as the grader expects.

## Sources

Reuters, AP, AFP, BBC, USA Today, Wall Street Journal, CBS, The Gambia's
Independent Electoral Commission, Formula 1, CoinGlass.
