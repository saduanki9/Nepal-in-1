# Nepal in 1

**All of Nepal in one place:** news, the stock market, business, investment options, the economy and national projects, on one fast page that works on any phone.

Nepal in 1 is a public website, kept separate from any personal dashboard. Every story and figure links to its source.

## What's on it

| Tab | What you get |
|---|---|
| **Start here** | The front page: Nepal's growing sectors ranked by official figures (key number, ways in, money to start where published, and a link to each sector guide), then every sourced way to start ranked by money, a budget box that marks what fits, and links to every feature. Small farm businesses are in the Mentor |
| **Today in Nepal** | The day's key stories from across the country, filterable by topic, each with why it matters |
| **My builds** | A personal plan board for each visitor. **Add from the Mentor** turns any Mentor pick (sector of the week, a sector guide, a way to start with its cost, a growing area or a small farm business) into a build: its first steps become tasks, and its key figures, risks and sources are saved with it, with a link back to the latest guide. Every Mentor card and Start page card has the same **Add to My builds** button. Each build has a stage from Idea to Launched, priority, money to start, target month, tasks with progress, and notes; the page sums builds, progress, tasks done and money to start. Board or list view, search and sort. **Download backup** and **Restore from backup** move builds to another phone |
| **Mentor** | Where to build in Nepal: a **Sector of the week** (a new growing sector every Sunday), the growth table ranking sectors by the latest official figures, and 14 sector guides with key numbers, official steps and risks. At the end, a closed **Small farm businesses** section holds seven farm businesses with published Nepal cost and profit studies (beekeeping, bananas, tunnel tomatoes, broilers, carp ponds, ginger, goats), sized to any budget, with one tap to add one to My builds. Every sector guide and growing-sector card can be added to My builds too |
| **Business** | Business opportunities open now (loans, subsidies, grants, training, tenders, trade fairs, share issues, each with its deadline and source), key indicators, company news and upcoming business dates. The Start page shows the three closing soonest |
| **NEPSE** | Index chart (1M / 3M / all), sector moves, top gainers, losers and most traded, a fundamentals watchlist for banks, IPOs and share issues |
| **Screener** | Every listed NEPSE share (about 280 shares plus mutual funds and promoter shares) with price, today's change, P/E, P/B, ROE, dividend yield, 52-week range, one-year return and market cap. Filter by sector, search and limits, use ready-made screens (value, dividend payers, high ROE, near 52-week low or high, large companies, today's gainers), sort any column and download the results as CSV. Each share carries rule-based **signals** (cheaper or pricier than its sector, strong ROE, pays 3%+ dividend, above or below its 120-day average, loss-making, thin book value, near its 52-week low or high), with a filter and a plain explanation of every rule. Each share also has a **technical rating** (Strong bullish to Strong bearish) from standard trading indicators: price against its 20-, 50- and 200-day averages, the 50/200-day trend and golden or death crosses, MACD (12, 26, 9) and crossovers, RSI (14) and 10-day momentum, plus volume surges, with technical screens (oversold, overbought, MACD crossover, golden or death cross, above 50- and 200-day, volume surge). Signals and ratings describe the figures and price trend; they are deliberately not buy or sell calls |
| **Invest** | A calculator comparing fixed deposits, savings bonds, NEPSE, gold and land: lump sum or monthly, low / expected / high, after tax and inflation; plus places to watch for property |
| **Economy** | GDP paths to 2036, IMF and ADB forecasts, what the economy is made of, hydropower export progress, a growth scorecard |
| **National projects** | Progress, cost and status of 25 national pride and major projects, by sector |

On phones and tablets, where the tab row doesn't fit, a **Menu** button stays on screen and lists every feature. The Start page also lists them all under "Everything on Nepal in 1".

**Made for phones.** Tiles sit two to a row, buttons and "show more" rows are sized for thumbs, long pages have a Back to top button, and the Menu has a Share button (the phone's own share sheet, or a copied link). The site can be kept on the home screen like an app (`site/manifest.webmanifest` and the `icon-*.png` files). The browser check fails if a control is too small to tap or a long page has no way back to the top.

Light and dark mode follow the device setting.

**Visitor counting:** [GoatCounter](https://www.goatcounter.com) counts visits and tab views anonymously, with no cookies and no names. The numbers are at https://nepalin1.goatcounter.com (sign in with the owner's account).

**Where builds are saved:** only in the visitor's own browser, on that device. The site has no accounts and no server, so nobody else can see them, and clearing the browser's data removes them. To keep them or move them to another device, the visitor downloads a backup file and restores it there; a restored file is checked field by field (unknown fields dropped, text kept as text, only https links kept). The calculator remembers its inputs the same way.

**Accessibility of My builds:** each card opens from a real button (Enter or tap anywhere on the card), board columns are headed sections, the list view is a captioned table, the detail sheet keeps keyboard focus inside it until closed with Escape or Close and then returns focus to where it was, task checkboxes have labels, controls are at least 38 px tall on touch screens, and secondary text meets the 4.5:1 contrast minimum in light and dark mode. On phones the stages stack top to bottom instead of scrolling sideways. The browser check adds Mentor picks to My builds at four screen sizes before every publish.

## How it's built

No framework and no build step: just two files.

| Path | What it is |
|---|---|
| `site/index.html` | The whole site: layout, styles and script in one file |
| `site/data.json` | The daily data: news, business, NEPSE, investment rates, places |
| `site/mentor.json` | The Mentor: businesses, growth table and sector guides (updated separately, so weekly suggestions never clash with the daily data) |
| `site/screener.json` | The screener's data: every listed share with price and fundamentals (built by `scripts/update_screener.py`) |
| `.github/workflows/screener.yml` | Refreshes the screener after each trading day (prices) and on Saturdays (prices and every company page), then republishes the site |
| `scripts/check.mjs` | Health check: valid data, every tab wired up, script has no syntax errors |
| `scripts/browser-check.mjs` | Opens the site in a real browser at small-phone, phone, tablet and desktop size and checks every feature can be reached and shows content |
| `.github/workflows/check.yml` | Runs the check on GitHub every time the site changes |
| `.github/workflows/deploy.yml` | Publishes `site/` to GitHub Pages every time it changes on `main` |
| `docs/slsa-generic-generator.yml` | Parked workflow for signing downloadable releases (not active) |

The economy and national-project figures live inside `index.html`. Everything that changes daily lives in `data.json`.

### Run it on your computer

```sh
cd site && python3 -m http.server 8000
# open http://localhost:8000
```

### Update the data

The data updates itself once a day, at about 4:47 pm Nepal time, after the NEPSE close. A scheduled Claude task researches the day's news, business, NEPSE, watchlist prices and investment rates from public sources (every item keeps its link), writes them to a file and runs:

```sh
python3 scripts/update_data.py today.json   # writes site/data.json
node scripts/check.mjs                      # should end with "Site check passed."
```

then commits to `main`, which publishes the site. The script keeps only public parts, never touches the Mentor (`site/mentor.json`), refuses to go backwards in time, and stops if a story is written to one person ("you", "your") so it can be reworded first. If anything fails, nothing is published and the site keeps its previous data.

Two weekly tasks keep the slower-moving parts fresh:

| When (Nepal time) | Task | Publishes |
|---|---|---|
| Saturday, 9:13 am | **Invest refresh:** fixed deposit rates, savings bond issues, inflation, NEPSE growth, gold, land and rent figures, tax changes and places to watch | Straight to `main`, like the daily update |
| Sunday, 10:23 am | **Mentor refresh:** newer official figures for every growth row and sector guide, plus a new business or sector guide when a solid source exists | To the branch `mentor-weekly`; it goes live only after it is reviewed and merged |

The tasks are spaced out so no two run close together.

To update by hand, run the same two commands with a fresh file in the same shape, then commit and push.

### How the mentor's numbers work

Each business in `site/mentor.json` under `ideas` has four figures per unit (one hive, one tunnel, one kattha, one bird):

- `setup`: the one-off cost to build or buy it
- `first_cycle`: running costs until the first sale (a batch for chickens, a year for the others)
- `cost_year`: running costs for a year
- `profit`: profit a year in a cautious, expected and good case, each taken from a named study

The page works out how many units the visitor's budget covers, then multiplies. Every business lists its sources and explains its sums under "How these numbers are worked out".

**How solid are they?** The main figures for every business were checked against the full papers in November 2026: beekeeping (Chitwan 2026, 60 farms), bananas (Chitwan 2025, 135 farms), tunnel tomatoes (Kathmandu 2024, 150 farms), broilers (Rupandehi, 2020 survey, 120 farms), carp ponds (Bara, 2019 survey, 90 farms), ginger (Surkhet 2026, 100 growers) and goats (Banke, 2025 survey, 95 households). Some figures come from elsewhere and say so on the page: the price of a hive with bees, the broiler shed cost (Indian project models), the pond digging rate, and the cautious cases for bees and fish. Conversions from per hectare to per tunnel or per kattha, and the assumption of five chicken batches a year, are ours. Ginger and goats rest on one study each, so they show no range and can't be the Mentor's pick. Looked at and left without numbers: dairy, large cardamom, mushrooms and homestays (thin or dated figures), cauliflower and cucumber (studies whose sales don't match their own yield and price) and potato (the only recent study covers remote Mustang).

**Budget:** there is no default budget. Each business is shown at its starting size (from about Rs 22,200 for 2 ropani of ginger), so anyone can see what it takes. A visitor's own budget, if entered, sizes every business to it and is remembered only in their browser.

**Sector of the week** rotates through the Strong and Moderate rows of the growth table that have a sector guide (farming left out), changing each Sunday (Nepal time). It is worked out in the page from the date, so it needs no job or data update. The small farm businesses sit in a closed section at the end of the Mentor; the Start page, the agriculture guide and the Mentor's jump buttons all open it.

**Adding a business:** add an entry to `ideas` in `site/mentor.json` with figures from a Nepal study you have read in full, then run `node scripts/check.mjs`. Entries in `ideas` appear in the Small farm businesses section. Productive, larger-scale businesses (manufacturing and food processing, IT services, energy services, tourism) are the priority: add their sourced start-up figures to `start_options` and their key numbers to the sector guides, so they show on the Start page and in the main Mentor view.

### Every sector: what it takes to start

The Start page leads with **Where Nepal is growing**: the Strong and Moderate rows of the growth table (farming left out, since small farm businesses live in the Mentor), each with its key figure, ways in, and the cheapest published way to start in that sector. Below it, every sourced way to start is ranked cheapest first, with a filter by sector and a green mark for what fits the visitor's budget. These live in `start_options` in `site/mentor.json`; a line points to the Mentor's small farm businesses. Each item has `id`, `sector` (a sector guide id), `name`, `min` (and `max` if there is a range), `covers` (exactly what the money pays for, and what is extra), `kind` (one of `Study`, `Official rule`, `Market rule`, `Price list`, `News report`, `Adviser estimate`), `source_name` and `source_url`. `financing` is the start-up loan note shown under the list. Sectors with no figure are listed as gaps, so nothing is padded.

**For the weekly Mentor refresh:** prioritise productive sectors over small farm businesses. Each week, try to add one or two `start_options` for sectors listed as gaps (for example retail, IT, health, manufacturing, construction, trade, tourism, media), from an official rule, a published price or a Nepal study you read in full. Re-check that existing items' figures are still current, and drop any whose rule or price has changed without a new source.

### Where the growth is

A compact table on the Mentor ranks sectors as Strong, Moderate or Careful by what the latest official figures show: remittances, IT service exports, electricity exports, the trade gap, school numbers, tourist arrivals, growth, EV imports, cooperative savings and NEPSE's year. Each row has one figure with its source, ideas to explore, and a link to the sector guide. It gives no profit estimates. Data lives in `growth` in `site/mentor.json`; `scripts/check.mjs` checks every row has a level, a figure and a source.

### Sector guides

Below the sized businesses, the Mentor has 14 sector guides covering business across Nepal: farming, import and export, retail and wholesale, IT and online services, tourism, small manufacturing and food processing, construction and real estate, transport, education, health and pharmacy, energy, finance and cooperatives, investing in shares, and media, film and creative work. The weekly Mentor refresh updates their figures and can add a guide. Each gives the key public numbers with sources, the first steps (registrations and licences), and what to watch out for. They give **no profit estimate**, because profit depends on the exact product, place and owner. Data lives in `sectors` in `site/mentor.json`; `scripts/check.mjs` checks every guide has first steps and that every number has a source. Registration details summarised from advisers' guides are labelled as such on the page.

### NEPSE screener data

**Why signals, not buy or sell calls:** in Nepal, investment advice is a licensed activity regulated by SEBON, and a public site telling people to buy or sell named shares could put the owner at legal risk and cost visitors money. The screener therefore shows factual, rule-based signals, the same rules for every company, each explained on the page, and leaves the decision to the reader.

`scripts/update_screener.py` reads each share's daily price history from Merolagani's chart service (about 13 months, adjusted for bonus and right shares) to work out the technical indicators; it refuses to write if history comes back for fewer than 70% of shares. It also reads Merolagani's latest market page (every listed share's price and change) and, in a full run, every company page (sector, EPS, book value, dividends, 52-week range, shares, one-year return). It works out P/E, P/B, ROE and dividend yield from today's price, leaves out corporate debentures, and writes `site/screener.json`; the raw company figures are kept in `data/screener_fund.json` (not published) so the daily run needs only one page. It refuses to write if fewer than 250 shares come back or if its P/E check disagrees with the source for more than a quarter of companies, so the live screener always keeps its last good data. The GitHub Action `screener.yml` runs it on weekdays after the close and in full on Saturdays, then republishes the site. Its main trigger is the daily update's push of `site/data.json` (about 4:48 pm Nepal time, after the close): on a trading day without today's prices it refreshes them within minutes, because GitHub often starts scheduled runs 6 to 21 hours late. The scheduled runs stay as backups. GitHub sometimes skips a scheduled run, so each slot has a backup run about three hours later that does the work only when that day's update is missing. GitHub can also start a run many hours late, so a scheduled run that lands while NEPSE is trading (weekdays, 10:45 am to 3:15 pm Nepal time) stops without writing, and mid-session prices are never stored as a day's close. To run it by hand: `python3 scripts/update_screener.py` (full) or `--prices`.

## Hosting

The site is published with GitHub Pages at **https://saduanki9.github.io/Nepal-in-1/**

One-time setup, in the repo's settings on GitHub:

1. **Settings → General → Danger Zone → Change visibility → Public.** Free GitHub accounts can only publish Pages sites from public repos.
2. **Settings → Pages → Build and deployment → Source: GitHub Actions.**

After that, every change to `site/` on `main` goes live by itself within a minute or two. Before publishing, the deploy runs two checks and stops if either fails, so the previous version stays live:

1. **Health check** (`scripts/check.mjs`): valid data, every tab wired up and listed in the Menu, no script errors.
2. **Browser check** (`scripts/browser-check.mjs`): at four screen sizes, every feature must open from the Menu, from its tab, from a direct link and from the Start page, show content, and not scroll sideways.

If GitHub briefly cannot find the uploaded site package (an intermittent GitHub fault, "No artifacts named github-pages"), the deploy waits 30 seconds and tries once more.

**Visitors always get the newest version.** The deploy stamps a version into the page and writes `version.json`. If a phone is holding an older cached copy, the page reloads itself once when opened; if a new version is published while the page is open, it offers a "Refresh" button. To publish again by hand, open the **Actions** tab, pick **Deploy site** and tap **Run workflow**.

## Roadmap

1. **Grow the mentor:** add more businesses with solid Nepal figures, and recheck prices each year.
2. **A custom domain,** such as a `.com.np` address, in place of the `github.io` one.
3. **Nepali language.** A नेपाली / English switch.
4. **More of Nepal:** weather and air quality by city, exchange rates, gold and silver prices, a festival and holiday calendar, a province-by-province view.
5. **Share cards.** A one-tap image of the day's NEPSE close or top story, for Facebook, Viber and X.

## Disclaimer

For general information only. Nothing here is investment, financial or legal advice. Projections are not promises; market investments can lose money.
