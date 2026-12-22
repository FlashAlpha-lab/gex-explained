# What is Gamma Exposure (GEX) and Why It Moves Markets

[![CI](https://github.com/FlashAlpha-lab/gex-explained/actions/workflows/ci.yml/badge.svg)](https://github.com/FlashAlpha-lab/gex-explained/actions/workflows/ci.yml)

This repository explains Gamma Exposure (GEX) from first principles — the math behind it, how it shapes market microstructure, and how to compute it yourself from a raw options chain. All code is runnable with publicly available data.

---

## Prerequisites

You should know what options are, what the Greeks mean, and roughly how market makers work. You do not need to be a quant.

---

## What is GEX?

Gamma Exposure is a measure of how much directional hedging pressure options dealers face as the underlying price moves.

Every time a retail trader or institution buys an option, a market maker (dealer) sells it and immediately hedges the resulting delta. That delta hedge is not static — it changes continuously as spot moves. The rate of change of delta with respect to spot is **gamma**. Dealers who are net short options are short gamma; their delta hedges move against price, forcing them to buy into rallies and sell into declines — or more precisely, to buy more as price falls and sell more as price rises. This is the source of GEX's market impact.

**GEX aggregates gamma across all strikes and expirations**, scaled to the notional dollar value each contract controls, giving you a single number (or a profile by strike) that represents how much dollar-hedging activity a one-percent move in the underlying would trigger.

---

## The Formula

The standard SpotGamma convention for dollar GEX per strike is:

```
GEX = gamma * OI * 100 * spot^2 * 0.01
```

Where:
- `gamma` — the Black-Scholes gamma of the contract (per share, per dollar of underlying)
- `OI` — open interest in contracts
- `100` — shares per contract
- `spot^2` — converts from per-share gamma to dollar-delta sensitivity
- `0.01` — represents a 1% move in spot (scaling convention)

For **calls**, GEX is positive (dealers are long calls when customers buy them, so dealers are long gamma and act as stabilizers).

For **puts**, GEX is negated: dealers who sold puts to customers are short those puts, meaning they are short gamma on the put side.

```
call_gex = gamma * OI * 100 * spot^2 * 0.01
put_gex  = -1 * gamma * OI * 100 * spot^2 * 0.01
```

Net GEX at a given strike is the sum of call and put GEX at that strike. Total market GEX is the sum across all strikes and expirations.

See [theory/gamma-exposure.md](theory/gamma-exposure.md) for the full derivation.

---

## Why GEX Matters: Dealer Hedging Regimes

When aggregate GEX is **positive**, dealers in aggregate are long gamma. As spot rises, their delta increases, so they sell to rehedge. As spot falls, their delta decreases, so they buy. This is counter-cyclical — it dampens volatility and creates mean-reversion behavior around high-GEX strikes.

When aggregate GEX is **negative**, dealers are short gamma. As spot rises, their short-gamma position means their delta is getting shorter, so they buy to rehedge. As spot falls, they must sell. This is pro-cyclical — it amplifies moves and creates momentum-like behavior.

The practical implication: positive-GEX regimes tend to see range-bound, low-volatility trading. Negative-GEX regimes tend to see sharp, trending moves with elevated realized volatility.

See [theory/dealer-hedging.md](theory/dealer-hedging.md) and [theory/gex-regimes.md](theory/gex-regimes.md) for detail.

---

## The Gamma Flip

The **gamma flip** is the spot price at which aggregate dealer GEX crosses from positive to negative (or vice versa). It is arguably the most actionable level produced by GEX analysis.

- Above the gamma flip: positive gamma, dealers stabilize price
- Below the gamma flip: negative gamma, dealers amplify price moves

Traders watch the gamma flip as a regime boundary. Sustained price action above it suggests a low-vol, mean-reverting environment. A break below it (especially with conviction) can trigger a volatility expansion as dealer hedging becomes pro-cyclical.

---

## Data provenance: `data_as_of`

Every FlashAlpha API response carries `data_as_of`, reporting when each upstream feed last
delivered to the node that answered, plus `endpoint_version` identifying the deployment
that produced it.

```json
"endpoint_version": "2026.08.25",
"data_as_of": {
  "node": "fa2",
  "equity_feed": "2026-08-25T18:48:58.204Z",
  "equity_options_feed": "2026-08-25T18:48:57.900Z",
  "index_feed": null,
  "index_options_feed": null,
  "futures_feed": null,
  "futures_options_feed": null,
  "flow_feed": "2026-08-25T18:48:55.100Z",
  "oi_feed": "2026-08-24T20:00:00.000Z",
  "macro_feed": "2026-08-25T18:45:00.000Z"
}
```

Spot and options are reported separately because they arrive over different pipes and fail
independently - an index chain can be current while the index level behind it is not, and
one timestamp cannot express that.

Read each feed against its **own cadence**, not against `as_of`. `oi_feed` at the previous
session's close is correct: settled open interest is published once per session, so on a
Monday the newest figure that exists is Friday's. An options feed an hour behind during
the regular session is not correct. A `null` means that node has not seen that feed, not
that it is broken.

The field evidences that a feed delivered recently. It does not assert that every contract
in a chain is equally current: an illiquid strike may not have quoted for hours while its
feed is healthy.

Full reference: <https://flashalpha.com/docs/lab-api-overview#response-envelope>

## Key Levels

Beyond the gamma flip, GEX analysis identifies:

- **Call Wall** — the strike with the highest positive GEX from calls. Dealers have maximum long-gamma exposure here; it often acts as a ceiling because dealer selling pressure intensifies as spot approaches it.
- **Put Wall** — the strike with the highest negative GEX from puts. Dealers have maximum short-gamma exposure here; it often acts as a floor (or a trap door if breached).

To see the call wall, put wall and gamma flip move bar by bar on a live candlestick chart, use [TradingView GEX by FlashAlpha](https://github.com/FlashAlpha-lab/tradingview-gex-flashalpha) ([live demo](https://flashalpha-lab.github.io/tradingview-gex-flashalpha/)).

To see these levels on FlashAlpha, open the [SPY](https://flashalpha.com/stock/spy/gamma?utm_source=github&utm_medium=readme&utm_campaign=repo-gex-explained&utm_content=key-levels), [QQQ](https://flashalpha.com/stock/qqq/gamma?utm_source=github&utm_medium=readme&utm_campaign=repo-gex-explained&utm_content=key-levels) or [SPX](https://flashalpha.com/stock/spx/gamma?utm_source=github&utm_medium=readme&utm_campaign=repo-gex-explained&utm_content=key-levels) gamma exposure page.

---

## Code in This Repo

### Core: from-scratch GEX computation

| File | What it does |
|------|-------------|
| [code/compute_gex.py](code/compute_gex.py) | Computes GEX from a raw CSV options chain |
| [code/plot_gex.py](code/plot_gex.py) | Bar chart of GEX by strike with key levels marked |
| [code/compare_with_api.py](code/compare_with_api.py) | Compares manual calculation against the FlashAlpha API |
| [data/sample_chain.csv](data/sample_chain.csv) | Sample SPY options chain (~25 rows, realistic prices) |

### API examples: live GEX data via FlashAlpha

| File | What it does |
|------|-------------|
| [code/gamma_exposure_by_strike.py](code/gamma_exposure_by_strike.py) | Full GEX profile by strike — call GEX, put GEX, net GEX, OI, volume |
| [code/dealer_hedging_flow_analysis.py](code/dealer_hedging_flow_analysis.py) | Dealer hedging estimates at ±1% moves — shares, direction, notional |
| [code/gamma_flip_level_tracker.py](code/gamma_flip_level_tracker.py) | Track gamma flip, call wall, put wall, max pain, 0DTE magnet |
| [code/call_wall_put_wall_finder.py](code/call_wall_put_wall_finder.py) | Scan multiple symbols (SPY, QQQ, AAPL, TSLA, NVDA) for wall levels |
| [code/gex_trading_spy_tsla_qqq.py](code/gex_trading_spy_tsla_qqq.py) | Comprehensive GEX trading analysis for SPY, TSLA, and QQQ |
| [code/exposure_narrative_analysis.py](code/exposure_narrative_analysis.py) | AI-powered narrative: regime, flow, vanna, charm, 0DTE, outlook |
| [code/delta_vanna_charm_exposure.py](code/delta_vanna_charm_exposure.py) | DEX, VEX, CHEX — delta, vanna, and charm exposure beyond gamma |

### Tests

| File | What it does |
|------|-------------|
| [tests/test_compute_gex.py](tests/test_compute_gex.py) | Unit tests for the from-scratch GEX computation logic |
| [tests/test_unit.py](tests/test_unit.py) | Unit tests for FlashAlpha API response parsing (mocked, no key required) |
| [tests/test_integration.py](tests/test_integration.py) | Integration tests against the live FlashAlpha API |

Run the compute script:

```bash
pip install numpy scipy matplotlib requests
python code/compute_gex.py
```

Run unit tests (no API key required):

```bash
pip install flashalpha pytest
pytest tests/test_compute_gex.py tests/test_unit.py -v
```

Run all tests including live API tests:

```bash
export FLASHALPHA_API_KEY=your_key_here
pytest tests/ -v -m integration
```

---

## GEX Trading Guide

For a complete walkthrough of how to use GEX data to trade SPY, TSLA, and QQQ — including regime identification, level tracking, and dealer hedging flow analysis — see:

[GEX Trading Guide: Gamma Exposure API for SPY, TSLA, QQQ](https://flashalpha.com/articles/gex-trading-guide-gamma-exposure-api-spy-tsla)

---

## Skip the Math

If you want production GEX data without implementing any of this yourself:

```bash
pip install flashalpha
```

```python
import os
from flashalpha import FlashAlpha

fa = FlashAlpha(os.environ["FLASHALPHA_API_KEY"])

# Key levels for a stock. Works on a Free API key.
levels = fa.exposure_levels("AAPL")["levels"]
print(levels["call_wall"], levels["put_wall"])

# Use gamma_flip as a level only when its status is "available".
if levels["gamma_flip_status"] == "available":
    print(levels["gamma_flip"])

# GEX by strike for the full SPY chain. Needs a Growth key.
gex = fa.gex("SPY")
```

The API is at `https://lab.flashalpha.com`. Auth via `X-Api-Key` header. See [code/compare_with_api.py](code/compare_with_api.py) for a raw-requests example.

---

## Live GEX & Dealer-Exposure Endpoints

Beyond the basic `gex` profile, FlashAlpha exposes a family of gamma-exposure and dealer-positioning endpoints purpose-built for the analysis in this repo — per-strike GEX by strike, gamma flip and call/put walls, and live dealer hedging flow. All paths below are under `https://lab.flashalpha.com` with `X-Api-Key` auth.

| Endpoint | What it gives you |
|----------|-------------------|
| `GET /v1/exposure/sheet/{symbol}` | Unified per-strike exposure sheet — GEX, DEX, VEX, CHEX, and DAG (dealer-adjusted gamma) in one call, plus the largest-impact strike (LIS) and gamma/delta peaks. The single best endpoint for a full GEX-by-strike dealer-positioning snapshot. |
| `GET /v1/exposure/term-structure/{symbol}` | Gamma exposure, delta, vanna, and charm exposure bucketed by DTE and broken out per expiry — see how dealer gamma is distributed across the curve, from 0DTE out to back-month tenors. |
| `GET /v1/exposure/basket` | Cross-symbol weighted GEX aggregate. Combine SPY, QQQ, and single names into one dealer-gamma signal for index-level positioning and gamma-flip context. |
| `GET /v1/exposure/oi-diff/{symbol}` | Day-over-day open-interest deltas by strike — surfaces where new dealer gamma is being built or unwound and which strikes are reshaping the call wall and put wall. |
| `GET /v1/flow/gex/{symbol}` | Live, simulation-aware gamma exposure that re-prices intraday option flow against the settled chain — see how today's trading is shifting net dealer gamma and the gamma flip in real time. |
| `GET /v1/flow/dealer-risk/{symbol}` | Live dealer hedging risk: estimated dealer gamma positioning and the directional hedging pressure (buy-into-strength vs sell-into-weakness) implied by current flow versus settled exposure. |
| `GET /v1/strategies/dealer-regime/{symbol}` | Gamma-regime classifier signal — labels the current long-gamma vs short-gamma dealer regime and gamma-flip proximity, the actionable read derived from the exposure data above. |

**Selling options?** [sell-window](https://flashalpha.com/docs/lab-api-strategies-sell-window?utm_source=github&utm_medium=readme&utm_campaign=repo-gex-explained&utm_content=sell-window) answers "should you sell options today?" for SPY, QQQ and IWM: sell or skip per expiry, with the strikes, quotes and exit rule on a sell. More than 5 million backtests led to it. See [every backtested trade](https://flashalpha.com/articles/sell-window-backtest-every-trade-2018-2026?utm_source=github&utm_medium=readme&utm_campaign=repo-gex-explained&utm_content=sell-window).

These endpoints are on the **Growth+** tier. See [flashalpha.com/for-quant-teams](https://flashalpha.com/for-quant-teams?utm_source=github&utm_medium=readme&utm_campaign=repo-gex-explained) for full coverage and point-in-time history.

---

## Related Repositories

- [FlashAlpha Python SDK](https://github.com/FlashAlpha-lab/flashalpha-python) — `pip install flashalpha`
- [0DTE Options Analytics](https://github.com/FlashAlpha-lab/0dte-options-analytics) — 0DTE pin risk, expected move, dealer hedging
- [Volatility Surface Python](https://github.com/FlashAlpha-lab/volatility-surface-python) — SVI, variance swap, skew analysis
- [Examples](https://github.com/FlashAlpha-lab/flashalpha-examples) — more tutorials
- [TradingView GEX by FlashAlpha](https://github.com/FlashAlpha-lab/tradingview-gex-flashalpha) - call wall, put wall, gamma flip and max pain on a live candlestick chart
- [Awesome Options Analytics](https://github.com/FlashAlpha-lab/awesome-options-analytics) — curated resource list

## Beyond the basics

This repo computes the math from scratch and against the live API. Production
workloads (full-universe coverage, the full point-in-time archive, aggregate vanna/charm)
run on the **Alpha tier**: [flashalpha.com/for-quant-teams](https://flashalpha.com/for-quant-teams?utm_source=github&utm_medium=readme&utm_campaign=repo-gex-explained)
