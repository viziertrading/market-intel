# Market Intel

A live market dashboard for US index futures (NQ, ES, YM), oil and metals.
GitHub updates it about every five minutes while the market is open, so no PC is needed.

**Open the page:** https://viziertrading.github.io/market-intel/

## What it shows

- **US:** NQ, ES and YM with the main news, sectors and the economic calendar
- **Oil:** WTI crude with the news that moves it
- **Metals:** gold and silver with the news that moves them

## Files

| File | What it does |
|---|---|
| `intel_bot.py` | US screen and shared helpers |
| `oil_intel.py`, `metals_intel.py` | Oil and metals screens |
| `econ_calendar.py` | Economic calendar |
| `us_opinion.py` | Rule-based market summary |
| `cloud_build.py`, `phone_server.py` | Build the web page |
| `auto_sync.py` | Keeps a PC copy up to date |

The code runs on standard Python 3.10+ with no required extra packages.

Market context only. This is not financial advice.
