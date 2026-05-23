# Project Overview

## What Regress is

Regress is best understood as a self-hosted retail-trading research workbench rather than a polished commercial trading app. It combines three disciplines that most retail tools separate:

- **Regression analysis** — linear, multi-factor OLS, rolling regression, normalized comparison across multiple assets
- **Wheel-strategy options scanner** — cash-secured puts and covered calls with capital, DTE, delta, and earnings-buffer constraints
- **Trade journal** — manual entry, Schwab import, adjusted cost basis, position tracking

The product already has a surprisingly mature core for an early-stage tool: cache-first data handling, stale-data banners, dark mode, statistical warnings, saved sessions, Schwab import support, FRED/Zillow/Yahoo-style data workflows, and wheel-specific mechanics such as adjusted cost basis and 10% covered-call compliance.

## Who it's for

The best-fit user is a self-directed retail trader who wants to:

- Sell options as part of a wheel strategy
- Track wheel cycles end-to-end (CSP → assignment → CC → call-away)
- Test relationships between securities and macro factors using regression
- Learn from completed trades

This user does not need broker execution inside Regress at first — they need better decision support before and after trades.

## How it's used

Regress is built around one execution loop, with a guardrails layer that runs underneath:

```
Constrain (rules, sizing caps, watchlist gate) — always on
      ↓ shapes
Watch → Execute → Manage → Reflect → Learn
                                       ↓ feeds back into Constrain
```

- **Constrain** — the rules engine, sizing caps, and watchlist gate veto bad ideas before they surface.
- **Watch** — what needs attention right now: positions, expirations, scanner candidates, data readiness.
- **Execute** — open a new position through the rule-gated funnel.
- **Manage** — roll, close, assign, recover, journal.
- **Reflect** — scaffolded write-up when a position closes; "did the thesis hold?" prompts; cycle post-mortems.
- **Learn** — patterns across cycles feed back into the rules.

See [[Strategy#product-loop]] for the full treatment. The capability sections below map to stages of this loop.

## Technical stack

| Layer | Technology |
|---|---|
| Backend | FastAPI (Python), SQLAlchemy, SQLite |
| Statistical | statsmodels, pandas, scipy, numpy |
| Frontend | Next.js, React, TypeScript, Tailwind |
| Charts | Plotly |
| Auth | JWT, Schwab OAuth |
| Deployment | Docker Compose, Caddy reverse proxy |
| Data sources | FRED, Schwab, Yahoo-style flows |

## Current capabilities

### Regression analysis

**Loop stage:** Watch (frames the thesis) + Reflect (revisits the thesis after close).

Four analysis modes with stationarity warnings, differencing controls, small-sample warnings, stale-data banners, alignment notes, saved sessions, chart annotations, and statistical interpretation. The product is thoughtful about preventing users from over-trusting weak models.

**Gap:** analysis is not yet connected to trading actions. A regression result should be able to create a watchlist rule, tag a portfolio position, trigger an alert when a spread diverges, or open a scanner pre-filled with tickers that match a hypothesis.

### Options & wheel scanner

**Loop stage:** Watch (surface candidates) + Execute (open the position), filtered by Constrain.

Differentiated because it encodes wheel-trading specifics — cash-secured put budgets, covered-call cost basis, 10% rule compliance, rejected-strike reasons, strategy-specific inputs, and risk/reward summaries. Closer to a strategy assistant than a raw option-chain table.

**Gap:** the scanner answers "what could I open?" but active traders also need "what should I do with what I already have?" Position-aware management is the next logical capability.

### Trade journal

**Loop stage:** Manage (records the action) + Reflect (cycle write-ups) + Learn (cross-cycle patterns).

Has the raw ingredients for a trading system of record: positions, trades, adjusted basis, import preview, manual entry. The most important missing abstraction is a **wheel-cycle object** that links a CSP, assignment, CC, call-away, and final realized return into one lifecycle.

**Vision:** the journal should become the memory layer for the whole product. Every scan result should be explainable in terms of past outcomes, every regression session should be attachable to a trade thesis, and every closed trade should produce a post-mortem.

### Settings, data, and reliability

**Loop stage:** Constrain (rules, sizing caps, watchlist gate) + readiness signal into Watch.

The data-source and cache design is one of Regress's strengths. It explicitly communicates stale data, disconnected services, source status, and cache freshness rather than silently failing.

**Opportunity:** move readiness state from "admin settings" into "trading readiness" — surface broker/data state where the user is making decisions, not in a separate page.

## Positioning

Regress should position itself as a **research-backed trading cockpit for wheel and statistically minded stock traders**. Narrower than competing with TradingView, Koyfin, or full trading journals — but more believable and more differentiated. The unique angle is not that it has charts, options, and a journal; it's that those pieces can become one feedback loop.

## SWOT summary

| Strengths | Weaknesses |
|---|---|
| Deep workflow specificity for regression and wheel trading | Fragmented navigation and no unified trading dashboard |
| Cache-first reliability with explicit stale-data UX | Heavy dependence on external API and brokerage connectivity |
| Strong statistical feature set with user-facing warnings | Scanner finds new opportunities but doesn't manage open positions |
| Journal and Schwab import provide a base for performance learning | No mobile/responsive trading-check experience |
| Self-hosted deployment, backup, auth, security-oriented | Saved sessions and help docs are functional but not yet productized |

| Opportunities | Threats |
|---|---|
| Become a wheel-specific cockpit rather than a generic charting app | Broad platforms already dominate charting, news, alerts, broker integrations |
| Add AI copilots grounded in journal, scanner, and regression outputs | Over-promising predictive AI would reduce trust and increase user risk |
| Turn journal data into personalized coaching and strategy analytics | Data quality, latency, and API failures undermine trading confidence |
| Add alerts and position management to create daily habit formation | OAuth, security, and personal-finance data handling become more demanding as the app grows |

See [[Roadmap]] for sequenced product direction.
