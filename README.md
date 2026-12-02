# Google Finance Scraper — Quotes, Financials and Analyst Targets in Python

[![tests](https://github.com/2scraper/google-finance-scraper/actions/workflows/tests.yml/badge.svg)](https://github.com/2scraper/google-finance-scraper/actions/workflows/tests.yml)
[![canary](https://github.com/2scraper/google-finance-scraper/actions/workflows/canary.yml/badge.svg)](https://github.com/2scraper/google-finance-scraper/actions/workflows/canary.yml)
[![python](https://img.shields.io/badge/python-3.9%20%E2%80%93%203.13-blue)](pyproject.toml)
[![licence](https://img.shields.io/badge/licence-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/engines-Playwright%20%7C%20Selenium%20%7C%20Puppeteer-informational)](#engines)
[![runs without an account](https://img.shields.io/badge/runs-without%20an%20account-success)](#what-you-actually-need)

**Google Finance scraper** — an open-source (MIT) Python tool that reads Google Finance's server-rendered pages and writes instrument quotes, quarterly financials, analyst ratings and price targets, OHLCV bars, market strips, the day's gainers and losers and the earnings calendar to JSON or CSV. Measured on 2026-09-22 from one datacentre address with no credential of any kind, every mode returned rows; from a region Google does not serve Finance in (a Russian exit was refused with HTTP 403) you need a `--proxy` or a Scraping Browser API exit in a supported region. Use it to build a quotes or financials dataset, or compare two runs of the same mode with the included diff tool.

Scrapes **Google Finance** — instrument quotes, quarterly financials, analyst
ratings and price targets, OHLCV bars, the market index and sector strips,
currency, crypto and futures, the day's gainers and losers, and the earnings
calendar — with Playwright, Selenium, Puppeteer, or the 2Captcha **Scraping
Browser API** over CDP. JSON and CSV out.

Seven modes, all reading the page's own server-rendered payload. **No key, no
proxy, no account.**

---

## Example output

Two rows from `sample_output.json`, an index and a cryptocurrency:

```json
[
  {
    "source": "google.com/finance",
    "scraped_at": "2026-09-22T09:14:42.176220+00:00",
    "url": "https://www.google.com/finance/beta/quote/.INX:INDEXSP",
    "sku": ".INX:INDEXSP",
    "title": "S&P 500",
    "price": 7764.7,
    "currency": null,
    "ticker": ".INX",
    "exchange": "INDEXSP",
    "instrument_type": "index",
    "prev_close": 7650.5,
    "open": null,
    "day_high": null,
    "day_low": null,
    "change": 114.200195,
    "change_pct": 1.4927155,
    "volume": null,
    "market_cap": null,
    "industry": null,
    "country": null,
    "timezone": "America/New_York",
    "utc_offset": -14400,
    "quoted_at": null,
    "after_hours_price": null,
    "after_hours_change": null,
    "after_hours_change_pct": null,
    "listing": "index",
    "market": "US",
    "entity_id": "/m/016yss",
    "price_source": "af_list",
    "page": 1,
    "position": 2
  },
  {
    "source": "google.com/finance",
    "scraped_at": "2026-09-22T09:14:42.176469+00:00",
    "url": "https://www.google.com/finance/beta/quote/BTC-USD",
    "sku": "BTC-USD",
    "title": "Bitcoin (BTC / USD)",
    "price": 85949.85,
    "currency": "USD",
    "ticker": "BTC",
    "exchange": null,
    "instrument_type": "crypto",
    "prev_close": 86576.95420000001,
    "open": null,
    "day_high": null,
    "day_low": null,
    "change": -627.1042,
    "change_pct": -0.7243315,
    "volume": null,
    "market_cap": null,
    "industry": null,
    "country": null,
    "timezone": null,
    "utc_offset": null,
    "quoted_at": "2026-09-22T09:14:00+00:00",
    "after_hours_price": null,
    "after_hours_change": null,
    "after_hours_change_pct": null,
    "listing": "crypto",
    "market": "US",
    "entity_id": "/g/11bvvxp7st",
    "price_source": "af_list",
    "page": 1,
    "position": 26
  }
]
```

Full sample: [sample_output.json](sample_output.json) · 46 rows of `--mode markets --market US` (indices, sectors, currencies, crypto, futures), 32 columns, collected 2026-09-22 from a datacentre address with no credentials. An index has `currency` set to `null`: its level is not money.

## Requirements and access

| | |
|---|---|
| Runtime | Python 3.9 or newer (the offline suite runs on 3.9 and 3.12 in CI); Playwright with its Chromium (primary); Selenium or pyppeteer as alternatives — one engine per virtualenv |
| Coverage | Google Finance: quotes for stocks, indices, currencies, crypto and futures; quarterly financials (seven identified figures); analyst consensus and every published action; OHLCV bars; the market page's strips; a preview of the day's movers; the earnings calendar. Which market you read is `--market`, not your address. See [Coverage and limitations](#coverage-and-limitations) |
| Required for the documented scenario | **Nothing, from a region Google serves Finance in.** No key, no proxy, no account, no `.env` |
| From a refused region | An exit in a supported one: a `--proxy`, or the `country-` segment of a Scraping Browser API endpoint. A Russian exit got HTTP 403 "not supported in your region" on 4 of 4 fetches, and `--market` does not get past it; US, DE, FR, HU, PL, CZ and AT exits were served (2026-09-24) |
| The client | A browser User-Agent is required: curl's own was redirected to an "unsupported" page with no data. Every engine sets one |
| Optional: a proxy | `--proxy` / `--proxy-file`: access from a refused region, and volume across exits |
| Optional: 2Captcha Scraping Browser API | `--cdp-endpoint`: no local browser to install or keep patched, and a persistent profile (Playwright and pyppeteer; Selenium cannot authenticate one) |
| Optional: fingerprint | `--fingerprint`: a consistent device identity |
| Captcha solving | Not needed in testing: no captcha in 11 captures (2026-09-22). Google's `/sorry/index` interstitial is recognised, and the solver stays wired for it (`--solve-captcha when-blocked`) |
| Measured | 2026-12-02 at commit `cf64cca`, a Hetzner datacentre address, no credentials; every mode on 2026-09-22; the weekly canary on a GitHub runner. See [Verification](#verification) |

## Quick start

```bash
git clone https://github.com/2scraper/google-finance-scraper
cd google-finance-scraper
python3 -m venv .venv
./.venv/bin/pip install -r requirements.txt -r requirements-playwright.txt
./.venv/bin/playwright install chromium

./.venv/bin/python playwright_scraper.py --mode quote \
    --symbols GOOGL:NASDAQ,BMW:ETR,EUR-USD --out quotes
```

No key, no proxy, no account, no `.env`. Write currency pairs and crypto as
`EUR-USD`, not `EURUSD:CURRENCY` — see
[Symbol spelling, and the one trap](#symbol-spelling-and-the-one-trap).

It writes three files to the current directory:

* `quotes.json` and `quotes.csv` — one row per symbol;
* `quotes.meta.json` — `status`, `stop_reason`, the mode and the market.

If the run does not end with exit 0:

* **exit 3, blocked** — Google does not serve Finance in your exit's region
  (`region_unavailable`: use an exit in a supported one), or it showed its
  `/sorry/index` interstitial to your address. A run that was sent to the
  "unsupported" page is reported as `unsupported_client`, not as a block.
* **exit 4, zero rows** — the page was fetched and held nothing, such as an
  empty market list. A symbol Google does not have is reported as
  `not_found` with the symbol named.
* **exit 5 or 6, not obtained or partial** — 5: the content was never
  obtained (a dead proxy, a timeout); 6: some symbols came back and some
  did not. See [Exit codes](#exit-codes).

Setup, `.env` and exit codes for the whole family:
[How to run the 2scraper scrapers](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers).

## Coverage and limitations

- **`movers` is a preview**, the top 1 to 4 of each list, not a ranking:
  Google retired the standalone gainers, losers and most-active pages.
- **The chart is one session at five minutes plus about a month of daily
  bars**; `--window` does not deepen it.
- **`financials` gives seven figures per period**, not a full statement;
  EPS is null where Google publishes none.
- **The market page is geo-selected**: runs with different `--market`
  values are two samples, and `diff_runs.py` refuses to compare them.
- **No pagination anywhere**: `--pages` above 1 is refused.
- **Regions Google does not serve** need an exit elsewhere.

See [Three limitations worth reading before you plan around them](#three-limitations-worth-reading-before-you-plan-around-them).

## Examples

- [Google Finance scraper on 2scraper.com](https://2scraper.com/scrapers/google-finance-scraper/) — what it collects, requirements and related scrapers on one page.
- [How to run the 2scraper scrapers: setup, proxies, exit codes and access modes](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers) — installation, `.env`, `.meta.json` for the whole family.
<!-- guide link when published -->

Commands for every mode — markets, movers, financials, analysts, chart and
earnings — are under [Use](#use).

## Verification

| Date, commit | Check | Conditions | Result |
|---|---|---|---|
| 2026-12-02, `cf64cca` | Quick start install | a fresh virtualenv, Python 3.13, `requirements.txt` + `requirements-playwright.txt` (Playwright 1.65.3) | installs; every flag in the Quick start command is in `--help` |
| 2026-12-02, `cf64cca` | Quick start, as written above | headless Playwright, no key, proxy, account or `.env`, one Hetzner datacentre address | **3 rows** — GOOGL:NASDAQ in USD, BMW:ETR in EUR, EUR-USD — `status: complete`, exit 0; the same 32 columns in the same order as `sample_output.json` |
| 2026-12-02, `cf64cca` | Offline suite | `smoke_test.py` and `.github/ci_checks.py --all`, core requirements only | passed |
| 2026-09-22 | Every mode, live | one Hetzner datacentre address, no credential of any kind | markets 46 rows, movers 11, four quotes in 8.3 s, financials 90 quarters, analysts 44 actions, chart 99 bars, earnings 5; the three engines gave identical rows |
| 2026-09-24 | Regions | pinned residential exits, one request each | RU refused with HTTP 403 (4 of 4); US, DE, FR, HU, PL, CZ, AT served |
| 2026-10-15 to 2026-12-01 | [Canary](https://github.com/2scraper/google-finance-scraper/actions/workflows/canary.yml), weekly | a GitHub runner with no secrets, `--market US`: markets, four quotes, movers and earnings | green on every scheduled run; the last: 46 market rows, 4 quotes, 12 movers and 4 earnings rows, each `complete` |

## What you actually need

**No key, no account, no browser infrastructure — and no proxy, from a
region Google serves Finance in.**

That last clause is not hedging. A third-party audit hit it on 2026-09-24,
and it was then measured directly through pinned residential exits — ten
countries, one request each:

| exit | result |
|---|---|
| **RU** | **HTTP 403, refused** (4 of 4: three quote fetches and the market page) |
| US, DE, FR, HU, PL, CZ, AT | HTTP 200, served |

What a refused region gets:

```
403. That's an error.
Google Finance is currently not supported in your region.
```

**`--market` does not get you past that**, and the distinction matters
because the flag looks like it should. Verified from the refused exit:
`?gl=US&hl=en` answered 403 with the same message, on both the quote route
and the market page. `gl` selects WHICH market's data you are served; the
regional gate decides whether you are served at all, and it is checked
first.

From a refused region you need an exit in a supported one — a `--proxy`, or
the `country-` segment of a Scraping Browser endpoint. From a supported
region you need nothing.

The scraper now recognises that page as `region_unavailable` and reports
exit 3 with advice naming the country axis, rather than the exit 4 it used
to report, which means "the page loaded and the market is empty".

Everything below was measured from one datacentre address (Hetzner,
Helsinki, AS24940) on **2026-09-22**, with no credential of any kind:

| command | result |
|---|---|
| `--mode markets --market US` | **46 rows**, every one priced |
| `--mode movers --market US` | **11 rows** across three lists |
| `--mode quote --symbols GOOGL:NASDAQ,BMW:ETR,EUR-USD,BTC-USD` | **4 rows in 8.3 s** |
| `--mode financials --symbols GOOGL:NASDAQ` | **90 quarters**, back to 2004 |
| `--mode analysts --symbols GOOGL:NASDAQ` | **44 analyst actions** + the consensus |
| `--mode chart --symbols GOOGL:NASDAQ` | **99 bars** — 79 intraday, 20 daily |
| `--mode earnings --market US` | **5 upcoming announcements** |

Within a supported region, the site is unusually open, and the reason is
worth stating plainly because it changes what the paid products are for:
**which market you read is a query parameter, not a property of your exit
address.** `--market US` from a Finnish address returns NASDAQ movers and
CBOE sector indices; `--market DE` returns ETR and STOXX; with no `--market`
at all you get whatever market your exit IP sits in. Measured, one fetch
each, same address.

So one usual reason to buy an exit — *"I need to see the American market"* —
does not apply. The other one does: if your own region is refused, an exit
is the only way in. What the 2Captcha products buy:

* **proxies** — access from a refused region, and volume. Spreading a large
  run across exits is what keeps any one address from being scored.
* the **Scraping Browser API** — no local browser to install or keep
  patched, and a persistent profile.
* **captcha solving** — see [Captchas](#captchas). None was met in testing;
  the detection is wired for the day one is.
* **fingerprints** — a consistent device identity.

---

## Install

One engine, in its own virtualenv. The three engines' pins are mutually
unsatisfiable (`pyee <12` vs `>=13`, `urllib3 <2.0` vs `>=2.6`), so install
exactly one per environment:

```bash
git clone https://github.com/2scraper/google-finance-scraper
cd google-finance-scraper
python3 -m venv .venv
./.venv/bin/pip install -r requirements.txt -r requirements-playwright.txt
./.venv/bin/playwright install chromium
./.venv/bin/python smoke_test.py          # offline checks, no network
```

## Use

```bash
# one instrument, or several — the unit of work on this site is the SYMBOL
python3 playwright_scraper.py --mode quote \
    --symbols GOOGL:NASDAQ,BMW:ETR,EUR-USD --out quotes

# every strip the market page publishes: indices, sectors, FX, crypto, futures
python3 playwright_scraper.py --mode markets --market US --out markets

# just one strip
python3 playwright_scraper.py --mode markets --market DE --category currency

# the day's movers
python3 playwright_scraper.py --mode movers --market GB --out movers

# quarterly financials, back to 2004 on a large cap
python3 playwright_scraper.py --mode financials --symbols GOOGL:NASDAQ

# the consensus, the target range, and every published analyst action
python3 playwright_scraper.py --mode analysts --symbols GOOGL:NASDAQ

# OHLCV — the latest session at 5-minute resolution AND a month of daily
# bars, in one run with no extra fetch
python3 playwright_scraper.py --mode chart --symbols GOOGL:NASDAQ,BMW:ETR

# who reports this week
python3 playwright_scraper.py --mode earnings --market US
```

### Symbol spelling, and the one trap

| kind | form | example |
|---|---|---|
| equity, index, futures | `TICKER:EXCHANGE` | `GOOGL:NASDAQ`, `.INX:INDEXSP`, `GCW00:COMEX` |
| currency pair, crypto | `BASE-QUOTE` | `EUR-USD`, `BTC-USD` |

**The colon form of a pair is the trap.** `EURUSD:CURRENCY` does not error —
it returns HTTP 200 with Google's own *Page Not Found*, and the string
`EURUSD` still appears 17 times in those bytes. The scraper reports
`not_found` with the symbol named, rather than an empty result.

---

## Modes

**Instrument modes** — one `--symbols` entry each, one page fetch each:

| mode | reads | rows (GOOGL:NASDAQ, 2026-09-22) |
|---|---|---|
| `quote` | the current quote | **1** — open/high/low, volume, market cap, industry, extended hours |
| `financials` | one row per reporting period | **90** quarters back to 2004 — revenue, net income, operating expense, EBITDA, EPS, net margin, effective tax rate, and what the street estimated |
| `analysts` | the consensus and every published action | **44** — verdict, buy/hold/sell split, 12-month target range, plus each firm, date, rating and price target |
| `chart` | every OHLCV bar the page carries | **99** — 79 intraday (5-minute) and 20 daily |

**Market modes** — one page fetch, geo-selected by `--market`:

| mode | reads | rows (gl=US, 2026-09-22) |
|---|---|---|
| `markets` | every strip on the market page | **46** — 20 indices, 11 sectors, 5 FX, 5 crypto, 5 futures |
| `movers` | that page's gainers / losers / most-active | **11** |
| `earnings` | its upcoming announcements calendar | **5**, with revenue and EPS estimates |

Everything above comes out of the **same first response**. The site's
Overview / Analysis / Earnings / Financials tabs are rendered client-side
from data that already arrived, so `--mode financials` costs exactly one
page fetch — the same one `--mode quote` makes.

### Three limitations worth reading before you plan around them

**`movers` returns a PREVIEW, not a ranking.** Google retired the standalone
`/finance/markets/gainers`, `/losers`, `/most-active`, `/currencies`,
`/cryptocurrencies`, `/climate-leaders` and `/indexes` pages — all seven now
redirect to the market page, checked 2026-09-22 — and what that page
publishes is the top 1 to 4 of each list, measured across six markets. A
full top-50 gainers ranking is not available from this site, at any price,
to anyone. This repo reads what Google publishes and says so rather than
letting you infer a truncation bug.

The same change is why `markets` is the valuable mode here: the currency,
crypto and futures strips it returns **are** what those retired URLs used to
serve, and they are still published in full.

**`--window` does not deepen the chart.** Every value from `5D` to `MAX`
returns the same ~20 daily bars, because the deeper history is fetched
client-side by an endpoint this repo does not implement. What you get for
free is one full session at five-minute resolution plus about a month of
daily bars.

**`financials` exposes seven figures, not a full statement.** Google
publishes 106 unlabelled numbers per quarter; seven of them were identified
by matching the page's own rendered rows against every slot across four
periods on four instruments in four currencies. The other 99 are left alone,
because a mislabelled financial figure is worse than a missing one. EPS is
null on instruments where Google publishes none — measured 0 of 88 periods
on `7203:TYO`, against 90 of 90 on `GOOGL:NASDAQ` — and is deliberately not
filled in from the adjacent basic-EPS slot, which is a different measure.

---

## Output

Five row classes, one per kind of thing. `quote`, `markets` and `movers`
share `Quote` (32 columns); `financials`, `analysts`, `earnings` and `chart`
each have their own. All five open with the same five columns — `source`,
`scraped_at`, `url`, `sku`, `title` — so `sku` joins every mode to every
other, and `diff_runs.py` refuses to compare two modes.

The quote row, 32 columns, same JSON and CSV field order. See
[`sample_output.json`](sample_output.json) — cut from a real run, not
written by hand.

```json
{
  "source": "google.com/finance",
  "url": "https://www.google.com/finance/beta/quote/GOOGL:NASDAQ",
  "sku": "GOOGL:NASDAQ",
  "title": "Alphabet Inc Class A",
  "price": 354.97, "currency": "USD",
  "ticker": "GOOGL", "exchange": "NASDAQ", "instrument_type": "stock",
  "prev_close": 349.54, "open": 350.64, "day_high": 357.61, "day_low": 349.1,
  "volume": 152020, "market_cap": 4312487948430.176,
  "industry": "Interactive media", "country": "US",
  "timezone": "America/New_York",
  "after_hours_price": 356.95,
  "listing": null, "market": null, "price_source": "af_quote"
}
```

Notes that will save you a wrong conclusion:

* **`sku` is Google's own canonical symbol**, read out of the payload rather
  than rebuilt from the URL — because a URL's symbol is whatever you typed,
  and you can type one the site does not have.
* **`market_cap` and `volume` are `null`, never `0`.** Google writes `0`
  where it means "there is none" — on every index, currency, crypto and
  futures row measured. Written through, that zero drags any average you
  compute, so both are nulled at the sentinel.
* **`prev_close` is not an `original_price`.** A quote below its previous
  close is not discounted; there is deliberately no `discount_pct` column
  here.
* **`quoted_at` is Google's as-of, `scraped_at` is ours.** A stale quote is
  visible only in the difference.
* **`currency` is null on an index.** An index level is not money, and
  nothing here defaults to `"USD"`.
* **`market` is load-bearing.** The market page's lists are geo-selected, so
  a `gl=US` run and a `gl=DE` run are two SAMPLES, not a before and an
  after. `diff_runs.py` refuses to compare across it.

### Exit codes

`0` ok · `1` crash · `2` bad usage · `3` blocked · `4` zero rows from a page
that *was* fetched · `5` the content was never obtained · `6` partial.

`4` and `5` are deliberately different: an empty market and a dead proxy must
not be one value to a pipeline.

---

## How it reads the page

Google Finance renders its whole payload into `AF_initDataCallback({key:
'ds:N', data:[...]})` blobs — plain nested JSON, fully server-rendered, in
the first response. There is **no JSON-LD at all**: measured **zero**
`application/ld+json` blocks across 11 captures.

**The parser never anchors on `ds:N`, and that is measured.** The key
numbering is stable across repeated fetches of the same URL and **shifts the
moment a query parameter changes the page**: `?window=5D` produces 23 keys
instead of 22 and moves every key up by one. Anchoring on a key number is
the same mistake as anchoring on a build-hash CSS class, so everything is
found by the SHAPE of the record instead. The suite pins this by renumbering
every key in a real fixture and asserting no row changes.

Because the payload is in the first response, there is no scroll loop and no
hydration wait — an HTTP client with a browser User-Agent and headless
Chromium parse to the same rows.

### There is no pagination, anywhere

A quote page is one instrument; the market page carries its lists in full.
`--pages` above 1 is **refused with the reason** rather than honoured, which
would fetch one page three times and report a complete three-page run.
`--concurrency` splits **symbols**, not pages.

---

## Blocks, and what actually gets refused

The thing Google refuses here is usually **the client, not the address** —
and the direction is the opposite of what this family's other sites taught.
Same address, same URL, one fetch each, 2026-09-22:

| client | result |
|---|---|
| curl, curl's own User-Agent | redirected to `/finance/beta/unsupported`, 657 KB, **no data** |
| curl, a Chrome User-Agent | the real page, **1.31 MB** |
| headless Chromium | the real page |

`Sec-Fetch-Dest/Mode/Site` made no difference either way. So on this site a
browser User-Agent is *required*, where a sibling site refuses curl
precisely **for** wearing one. Every engine here sets one, so if you ever
see `unsupported_client` in the sidecar, something overrode it — that state
is reported as its own thing and **never as a block**, because no proxy,
exit country or captcha solve would change it.

A real block is Google's `/sorry/index` interstitial, which is about the
address. None was met in 11 fetches from a datacentre address.

## Captchas

**No captcha was rendered in testing.** Every candidate marker scored
**zero** across all 11 captures, served and refused alike.

That is a measurement from one address on one day, and explicitly **not** a
claim that Google does not challenge scrapers. It serves `/sorry/index` with
a reCAPTCHA to addresses it scores badly; this repo recognises that page, and
2Captcha solves that task type (`RecaptchaV2TaskProxyless` /
`RecaptchaV3TaskProxyless`). The solver stays wired and costs nothing while
no challenge appears — `--solve-captcha when-blocked` is the default and
counts instrument links on the spot rather than paying for a page whose rows
are already there.

---

## Engines

All three produce **identical rows**: verified 2026-09-22 on the same URL,
46 rows each, **zero** differing stable columns between Playwright and its
twins.

| engine | notes |
|---|---|
| **Playwright** | primary. The only one with `--concurrency`. |
| **Selenium** | cannot use an authenticated remote CDP endpoint (`debuggerAddress` takes a bare `host:port`), and `--proxy-server` cannot authenticate at all — credentials are stripped with a warning. |
| **Puppeteer** (pyppeteer) | effectively unmaintained upstream; its own README points at Playwright. Adds `--chromium-path`. |

## Configuration

Credentials go in `.env` beside the scripts, **never on a command line** —
anything that can run `ps` reads an argv, and shell history keeps it.

```bash
cp .env.example .env
python3 env_config.py     # prints what was picked up, without printing secrets
```

Precedence, highest first: **explicit flag → exported environment variable →
`.env` → default.** A copied `.env.example` reads as *unset*: every
placeholder still containing `{...}` is treated as absent, so it is never
sent to an API as if it were a key.

---

## Development

```bash
python3 smoke_test.py            # offline checks, no network
python3 .github/ci_checks.py --all
python3 make_fixtures.py         # regenerate fixtures from your own captures
```

Fixtures live in `fixtures_generated.json`, cut from real captures by
`make_fixtures.py`, which **proves** each trimmed fixture parses identically
to the capture it came from — column for column — before writing it.

`captures/` is deliberately not in the repository: eleven captures of this
site are 13 MB.

## FAQ

### Does Google Finance have a public API?

This repository does not use one. Google Finance server-renders its whole
payload into the page as `AF_initDataCallback` records in the first
response, and the parser reads those records by their shape; there is no
JSON-LD on the site. See [How it reads the page](#how-it-reads-the-page).

### Is there a Google Finance scraper API?

No hosted API: this is a command-line tool you run yourself, and one command
writes the rows to JSON or CSV with a `.meta.json` file beside them that
records whether the run completed. To run it on a schedule, put the
[Quick start](#quick-start) command in cron or a CI job.

### Do I need a key or a proxy?

Not from a region Google serves Finance in. Every mode returned rows from a
datacentre address with no credential on 2026-09-22, and the Quick start
did again from a Hetzner server on 2026-12-02. From a refused region — a
Russian exit got HTTP 403 on 2026-09-24 — you need an exit in a supported
one; `--market` does not get past that gate.

### Is it legal to scrape google.com/finance?

This is not legal advice. Scraping public pages is permitted in many
jurisdictions, but Google's terms of service, the data providers' rights in
market data, and data-protection law differ between countries. The tool
reads pages Google serves to any visitor and does not log in; it is not
affiliated with Google. Keep the request rate low and respect the site's
terms and the law where you operate.

### Why does Google Finance block headless browsers or datacenter IPs?

In testing it did not block either: headless Chromium from a datacentre
address got the real page. What Google refused was the client and the
region — curl's own User-Agent was redirected to an "unsupported" page with
no data, and a Russian exit got HTTP 403. A real block is Google's
`/sorry/index` interstitial, which is about the address; none was met in 11
fetches from a datacentre address.

### How do I run the Google Finance scraper on a server?

Exactly as in the [Quick start](#quick-start), from a region Google serves:
headless is the default, and no display, key, proxy or `.env` is needed.
The weekly canary runs four modes that way on a GitHub runner. Branch on
the exit code and on `status` in the `.meta.json`, and keep `--market` the
same across runs you mean to compare.

### What fields does the scraper return?

`quote`, `markets` and `movers` rows have 32 columns — `sku` (Google's own
symbol), `title`, `price`, `currency`, `ticker`, `exchange`,
`instrument_type`, `prev_close`, `open`, `day_high`, `day_low`, `change`,
`volume`, `market_cap`, `industry` and more; `financials`, `analysts`,
`earnings` and `chart` have row classes of their own. All open with
`source`, `scraped_at`, `url`, `sku` and `title`. See [Output](#output).

### How often does it break when google.com/finance changes?

A weekly canary reads the US market page, four quotes, the movers and the
earnings calendar from a GitHub runner with no secrets; it was green on
every scheduled run from 2026-10-15 to 2026-12-01.

## Related scrapers

Same CLI conventions, same output contract (one row per item, JSON or CSV, a `.meta.json` sidecar and shared exit codes):

- [OpenSea scraper](https://github.com/2scraper/opensea-scraper) — NFT items, collection rankings and activity feeds…
- [Polymarket scraper](https://github.com/2scraper/polymarket-scraper) — Prediction-market prices, order books, volumes and on-chain…
- [Screener.in scraper](https://github.com/2scraper/screener-scraper) — Any screener.in stock screen or sector listing
- [TipRanks scraper](https://github.com/2scraper/tipranks-scraper) — Smart Score, analyst consensus and price targets for any…
- [Binance scraper](https://github.com/2scraper/binance-scraper) — P2P adverts, copy-trading portfolios and announcements…
- [Google Play scraper](https://github.com/2scraper/googleplay-scraper) — Apps, installs, rating histograms and unbounded reviews…

All scrapers: [github.com/2scraper](https://github.com/2scraper) · Need another site? [Open a request](https://github.com/2scraper/.github/issues/new?title=%5BScraper%20request%5D%20)

## Licence

MIT. Not affiliated with, endorsed by, or connected to Google. Respect the
site's terms and the law where you operate; this is a tool, and what you do
with it is yours.
