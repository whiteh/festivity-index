# How festive is the UK? 🎄

A tiny website that gives a daily verdict on how festive the nation is. The measure:
Google searches for *All I Want for Christmas Is You*, which climb every year as
Christmas approaches.

- **Festivity Index** — the last 7 days of search interest as a percentage of an
  average past Christmas peak (100 = a typical Christmas week). It maps to a verdict,
  from *Bah humbug* to *Peak Christmas*.
- Comparisons with the same date last year and with a 5-year average.
- **Festive lift-off** — the first day this season searches reached 10% of a typical peak
  and stayed above it for a week. Once that week has passed the date is locked in
  `data/liftoff.json` and never recalculated.
- A chart overlaying every season since 2021.

## How it works

`scripts/fetch_trends.py` uses [pytrends](https://github.com/GeneralMills/pytrends)
to pull five years of weekly data and the last 90 days of daily data from Google
Trends. Because Trends normalises every request to 0–100, the daily series is rescaled
onto the weekly scale (least-squares fit over the weeks they share). The result
goes to `site/data/trends.json`; everything else happens in the browser (`site/app.js`).

Google samples searches, so the same request gives slightly different numbers a few
hours apart, and now and then a daily response drops a day to zero in a busy week.
The scraper treats those days as missing (up to 3 per response), rejects responses
whose weekly totals don't match the weekly data (keeping the previous data), and
uses each day's median across the last week of archived responses. A day missing
from every response falls back to its week's figure.

Each run also saves the raw responses to `data/archive/YYYY-MM-DD.json`. The 5-year
window rolls forward, so weeks that drop out of it are restored from older archive
files (rescaled the same way). The chart keeps every season indefinitely.

## Run it locally

```sh
pip install -r requirements.txt
python scripts/fetch_trends.py           # refresh site/data/trends.json
python -m http.server -d site 8000       # open http://localhost:8000
```

Change region with `TRENDS_GEO` (`GB` by default; `US`, `IE`, or empty for worldwide).

## Hosting

GitHub Pages, deployed by `.github/workflows/update.yml`. It runs daily at 06:17 UTC:
scrapes Trends, commits the data and archive, then publishes `site/`. It also redeploys
whenever `site/` changes, and can be run by hand from the Actions tab.

Set a repository variable `TRENDS_GEO` to change region.

Google Trends has no official API and blocks some cloud IPs (it rejects requests from
Cloudflare's network, for example). The script retries with back-off; if a run still
fails, the site keeps the previous day's data.
