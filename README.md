# Deal Watch

Deal alerts that stay quiet unless a price is worth acting on, with a tested Python rules engine.

No live demo: it is a command-line tool and a set of agent prompts. This is real output from the
example data in the repo:

```console
$ python3 dealwatch.py examples/deals.csv --today 2026-11-24 --out sheet.csv
Deal Watch run for 2026-11-24
  kept 3, removed 2, rejected 2
  removed:  Example monitor arm (expired 2026-11-15)
  removed:  Example headphones (price last seen 2026-11-12)
  rejected: Example power station (no source link)
  rejected: Example desk lamp (no price)
Alerts:
  - Example 4-bay NAS: $527.99 (was $729.99), on your wishlist
    https://example.com/nas
  - Example mechanical keyboard: $65.00 (was $140.00), 53.6% off
    https://example.com/keyboard
```

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

The repo has no CI workflow yet, so there is no build badge.

> **Data notice.** `dealwatch.py` reads one local CSV of deals you give it, prints a summary and,
> with `--out`, writes a cleaned CSV. It makes no network calls, needs no accounts, keys or email
> access, and does not call the Claude API. The agent prototype (the prompts in this repo, run as
> scheduled tasks in Claude) is different: each run sends the prompt, your buyer profile
> (`profile.md`) and the sheet's contents to Claude, and uses web search to read public deal
> coverage. Nothing in this repo signs in to a store, adds to a cart or buys anything, and the
> prompts forbid it. The alerts are not financial advice.

## Contents

- [What and why](#what-and-why)
- [Quick start](#quick-start)
- [Architecture](#architecture)
- [Key decisions](#key-decisions)
- [Tech stack](#tech-stack)
- [Run it locally](#run-it-locally)
- [Testing and quality](#testing-and-quality)
- [Data sources and terms](#data-sources-and-terms)
- [Where to look](#where-to-look)
- [Limitations, lessons and what's next](#limitations-lessons-and-whats-next)
- [Licence](#licence)

## What and why

Checking deal sites by hand during a sale is slow, and most "deals" are noise. Deal Watch looks
for deals that match what you plan to buy, keeps them on one sheet, and only notifies you when one
is worth it: a wishlist match, or a saving of $100 or 30% or more.

It has two parts:

1. **The prototype (no code):** scheduled Claude agents with web search. Each run reads the sheet,
   researches, writes new finds and stays silent unless something notable happened. The prompt is
   [`prompts/sale-run.md`](prompts/sale-run.md).
2. **The rules engine (the code here):** [`dealwatch.py`](dealwatch.py) is the decision logic
   pulled out of that prompt into plain Python, so it can be tested and reused when the collector
   stops being an agent.

**Status:** prototype, running as scheduled Claude agents since November 2026; the rules engine is small,
tested and standard-library only. There is no packaged release, no hosted service and no alert
delivery from the engine (it prints to the terminal).

## Quick start

Needs Python 3.10 or later and nothing else.

```bash
git clone https://github.com/justcallmepratt/deal-watch.git
cd deal-watch
python3 dealwatch.py examples/deals.csv --today 2026-11-24
```

You should see `kept 3, removed 2, rejected 2` and two alerts, as in the output above. The
USB-C cable in the example saves a dollar, so it stays on the sheet and sends nothing.

## Architecture

```mermaid
flowchart LR
    P[profile.md<br/>buyer profile] --> A
    A[Scheduled Claude agent<br/>prompts/sale-run.md<br/>+ web search] -->|writes rows| S[(Deals sheet<br/>one tab per sale)]
    S -->|export CSV| E[dealwatch.py<br/>review rules]
    E --> K[Cleaned CSV<br/>--out sheet.csv]
    E --> T[Terminal summary<br/>and alerts]
```

`dealwatch.py` applies its rules in this order:

1. No item name, no `http(s)` source link, no price, no `seen_on` date or an unreadable value:
   **rejected**. A price is never estimated.
2. `expires_on` before today: **removed** as expired (a deal ending today stays).
3. `seen_on` more than 3 days ago: **removed** as stale.
4. Otherwise **kept**, sorted by dollars saved, and an **alert** only if it is on the wishlist or
   saves at least $100 or 30%.

The thresholds are constants at the top of `dealwatch.py`: `MAX_AGE_DAYS`, `MIN_SAVING_USD`,
`MIN_SAVING_PCT`. A separate `docs/architecture.md` isn't needed at this size.

## Key decisions

- **A row needs a price and the link it was read from, or it is rejected.** Agents can make up
  prices; refusing unsourced rows is cheaper than checking each one.
- **Rank by dollars saved, not percent off.** "Regular" prices can be inflated, so percent-off is
  only as honest as the list price.
- **Pull the rules out of the prompt into tested Python.** The decision logic can then be checked
  with unit tests and reused when the agent collector is replaced.

There is no `docs/decisions/` folder.

## Tech stack

| Choice | Version | Why |
|---|---|---|
| Python, standard library only (`csv`, `argparse`, `dataclasses`, `datetime`) | 3.10 or later; tests pass on 3.11, 3.12 and 3.14 | Runs anywhere with no install step. |
| `unittest` | bundled with Python | No test dependency to install. |
| Claude scheduled tasks with web search (prototype only) | not pinned | The collector needed judgment (is this a real deal, is the maker reliable) more than code. |

The repo pins no Claude model: there is no model id in any config file, because the code never
calls the API. The prototype uses whatever model the Claude scheduled task is set to.

## Run it locally

**Prerequisites:** Python 3.10 or later. No packages, no environment variables, no secrets, so
there is no `.env.example`.

```bash
# Review the example data as of a fixed date and write the cleaned sheet
python3 dealwatch.py examples/deals.csv --today 2026-11-24 --out sheet.csv

# Review your own export as of today
python3 dealwatch.py deals.csv --out sheet.csv
```

The input CSV needs these columns: `item, price, regular_price, source_url, seen_on, expires_on,
wishlist`. Dates are `YYYY-MM-DD`; `wishlist` accepts `yes`, `y`, `true` or `1`. `sheet.csv` and
`profile.md` are git-ignored.

**Set up the agents with Claude.** Open this folder in Claude Code and say **"Follow PROMPT.md."**
[`PROMPT.md`](PROMPT.md) has Claude ask what you plan to buy, fill in `profile.md` from
[`profile.example.md`](profile.example.md), make the sheet, and schedule one run per sale. It asks
before creating any scheduled task and tests the first run with `dealwatch.py`.

## Testing and quality

```bash
python3 -m unittest discover tests -v
```

12 tests in [`tests/test_dealwatch.py`](tests/test_dealwatch.py) cover the alert thresholds
(wishlist, $100, 30%, small savings stay quiet), expiry and staleness boundaries (ending today and
3-day-old prices are kept), rejection of rows with no link or no price, no saving claimed without a
regular price, and sorting by dollars saved. Not covered: the CLI output, CSV writing, and rows
missing an item name or date or holding an unreadable value. There is no linter config or CI.

## Data sources and terms

| Source | Used by | Terms and limits, as far as the repo shows |
|---|---|---|
| Your local CSV | `dealwatch.py` | Your own file; nothing leaves the machine. |
| Web search results and public deal coverage | Prototype agent | No specific sites are named. The prompts tell the agent not to work around retailers that block automated readers and to use their prices only when recent coverage states them. |
| cpsc.gov (US recalls) | Prototype agent, via `profile.example.md` | Suggested for recall checks; no rate limits are recorded. |
| Claude (scheduled tasks) | Prototype agent | Cost per run wasn't measured. Each run uses about 25 to 35 tool calls, per the prompt. |

## Where to look

| Feature | File |
|---|---|
| Rules, thresholds and CLI | [`dealwatch.py`](dealwatch.py) |
| Row parsing and rejection reasons | `parse_row` in [`dealwatch.py`](dealwatch.py) |
| Expiry, staleness and alert choice | `review`, `worth_an_alert` in [`dealwatch.py`](dealwatch.py) |
| Unit tests | [`tests/test_dealwatch.py`](tests/test_dealwatch.py) |
| Example data | [`examples/deals.csv`](examples/deals.csv) |
| Agent prompt for each sale run | [`prompts/sale-run.md`](prompts/sale-run.md) |
| Buyer profile template | [`profile.example.md`](profile.example.md) |
| Claude setup walkthrough | [`PROMPT.md`](PROMPT.md) |

## Limitations, lessons and what's next

**Limitations**

- The engine only reviews a CSV. Collecting deals and sending notifications happen in the agent
  prototype, not in code.
- The prompt also notifies when a recorded deal ends or moves by $50 or more; the engine doesn't
  track price changes between runs, so it doesn't implement that rule.
- Prices are in US dollars only.

**What I learned**

- **Some large retailers block automated readers.** The prototype doesn't work around that. A real
  build should use sources that allow it, such as retailer product APIs or a price-history service.
- **"Regular" prices can be inflated**, so the sheet sorts by dollars saved.
- **Agent-reported prices need spot checks.** One reported price was about half of what the maker's
  own page showed, and was dropped. Most rows were never re-checked by hand.
- **Test an unattended run before trusting it.** The first task was fired by hand before the
  schedule was trusted.
- Across three generations of one laptop line, a fall launch got its first real discount (about
  10 to 12.5%) by its first Black Friday, and the next big drop came when a successor launched.
  Three generations is a small sample, not a price-tracker dataset.

**What's next**

1. Replace the agent collector with a scheduled Spring Boot job that reads from sources with an API.
2. Publish each check as a "price observed" event to Kafka and store it in Postgres.
3. Move these rules into a Kafka consumer that sends the alerts.
4. A public price-history page on my site.

## Licence

MIT. See [LICENSE](LICENSE).
