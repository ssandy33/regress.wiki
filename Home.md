# Regress Wiki

> **North Star (V1.0):** Regress 1.0 is a personal wheel-strategy cockpit that helps me consistently find, manage, and learn from trades using configurable rules, portfolio-aware alerts, and cycle-level performance tracking.

**Regress** is a self-hosted retail-trading research workbench that combines regression analysis, a wheel-strategy options scanner, and a trade journal in one product surface.

The strongest product idea is the fusion of macro/statistical analysis with practical wheel-trading workflows — most retail tools separate research, option screening, and journaling into different products. Regress brings them into a single feedback loop.

## Quick links

- [Getting Started](Getting-Started) — orientation, first-run path, where to find things
- [Project Overview](Project-Overview) — what Regress is, who it's for, current capabilities
- [Roadmap](Roadmap) — near/medium/longer-term direction
- [SDLC](SDLC) — how a change moves from idea to shipped code
- [Changelog](Changelog) — versioned history of releases and unreleased work

## At a glance

| Dimension | Summary |
|---|---|
| Product type | Self-hosted trading research and journaling workbench for a single user or small trusted group |
| Core workflows | Regression analysis, wheel options scanner, trade journal, settings/onboarding, help |
| Technical stack | FastAPI, SQLite, statsmodels/pandas/scipy, Next.js, React, Tailwind, Plotly, Docker/Caddy |
| Current positioning | Research plus options workflow — not broker execution, robo-advisor, or generic portfolio tracker |
| Main UX gap | No unified home/dashboard combining positions, expirations, opportunities, and recent research |
| Main product gap | No position-aware loop for managing existing trades — scanner finds entries but doesn't guide management |

## Bottom line

Regress already has enough substance to be more than a calculator or notebook. The strategic move is to make it a daily decision-support cockpit: start with the user's positions and watchlist, surface the next trade-management decision, link every decision back to research, and then use AI to explain, summarize, and automate the boring parts. The best AI additions are grounded copilots that make existing regression, scanner, and journal data easier to act on — not black-box predictions.

---

_This wiki is bootstrapped from the May 2026 Regress product teardown. This is product/UX strategy, not financial advice._
