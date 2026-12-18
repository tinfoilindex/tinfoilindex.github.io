# Tinfoil Index

How paranoid is the internet today? One number a day, from 0 to 100. 50 is a normal day.

**The page: https://tinfoilindex.com**

Daily readings: [Telegram, English](https://t.me/tinfoilindex), [Telegram, Russian](https://t.me/indexfolgi), [X](https://x.com/tinfoilindex).

## How the number is made

1. Every day we count how many people read Wikipedia's articles on 26 conspiracy theories. English and Russian Wikipedia each have their own basket and their own index.
2. A theory's readers are taken as a share of all Wikipedia reading that day, and compared with that theory's own past year. A theory whose article moved to a new title keeps the readers of the old ones.
3. Each day is set against what is usual for that day of the week.
4. The index is the same comparison for the whole basket. 50 is a normal day, 73 is unusual, 88 is rare.
5. Bots do not count. Wikipedia sorts its readers into people and bots, and we read people only. Its sorting misses some bots, so a theory is set aside for a day when three things come together: Wikipedia counted at least as many bot views of its article as people's views, the people's views are above their recent usual, and that rise is lopsided, nearly all from desktops or nearly all from phones, which a real crowd is not. On such a day the page lists the theory under "Set aside", and `out/latest.json` gives both counts.

It measures attention, not belief. Reading about lizard people does not make you one.

## What is in this repository

- `index.html`: the page.
- `assets/fonts/`: the page's typeface, JetBrains Mono, with its licence.
- `out/latest.json`: the latest reading, with every theory's own reading and its target for the next one.
- `out/history_en.csv` and `out/history_ru.csv`: every daily reading since December 2015.
- `share_en.png` and `share_ru.png`: the picture a pasted link shows, redrawn with each reading.
- `ru/`: the address for Russian readers, https://tinfoilindex.com/ru/. It opens the page in Russian.
- `2026/`: the year on one page, https://tinfoilindex.com/2026/. It works everything out from the two files below and the history.
- `out/year_2026_en.json` and `out/year_2026_ru.json`: the year's readings, each with that day's hottest theory and how many times its usual attention it had.
- `year_2026_en.png`: the picture a pasted link to the year's page shows.
- `sitemap.xml` and `robots.txt`: the list of the site's pages, for search engines.
- `404.html`: the page a wrong address gets.

The files are updated automatically after each reading. A reading appears here once it has been posted to its Telegram channel. A day's reading comes the day after, because Wikipedia publishes a day's numbers the next morning (UTC). The page says when the next one is due.

Under the reading stands the way to the trading desk, a game on a page of its own, https://tinfoilindex.com/desk/. There you go long or short on the next reading, or buy a theory and hold it, with play money and no prizes.

Under that you can call the next reading: higher or lower. Your calls and your run of right ones are kept in your own browser. They are sent nowhere, and there is no account.

Below the call you can hold a basket of five theories. Every theory gets a target for the next reading: where it usually lands from where it stands, judged by its own last year. When three of your five land above their targets, you win the day. It is for hats only, the basket is kept in your own browser, and a theory with fewer than 100 readers on a usual day cannot be held. Neither can one that had no number on one of the last days, until it has a target again.

Data: Wikimedia pageviews, CC0. Parody. Not financial advice.
