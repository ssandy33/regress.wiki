# Strategy

## North Star — Regress 1.0

> Regress 1.0 is a personal wheel-strategy cockpit that helps me consistently find, manage, and learn from trades using configurable rules, portfolio-aware alerts, and cycle-level performance tracking.

This is the V1.0 destination. Every milestone (V0.4 → V0.6 → V0.7 → V0.8 → V1.0) earns its place by moving toward this statement: **find** trades that fit configurable rules, **manage** them with portfolio-aware alerts, and **learn** from them via cycle-level performance tracking.

---

_This page captures the longer-form strategic narrative for the project — vision, themes, and exploratory directions. For the concrete near-term execution plan, see [Roadmap](Roadmap)._

_Lifted from the previous Roadmap.md on 2026-05-09._

The recommended sequence moves Regress from "five tools sharing a header" to a daily decision-support cockpit. Near-term work establishes the missing trading context and lifecycle. Medium-term work makes the product position-aware. Longer-term work layers AI on top of grounded data.

## Near term

### Add a dashboard

Make the app open on portfolio state, open option legs, upcoming expirations, data-source readiness, and top alerts. This should be the **default route** because it answers what the user should pay attention to today — instead of opening into a research page before any portfolio context is established.

### Unify onboarding

Merge FRED and Schwab setup into one **readiness flow** with a skip path and a clear explanation of what each integration unlocks. Add a demo/sample-data mode so the product can show its value before credentials are connected.

Today, FRED setup appears as a first-run flow while Schwab OAuth lives under Settings — that creates hidden friction because the options scanner and import workflows are materially constrained until brokerage access is configured.

### Add wheel-cycle tracking

Introduce **cycle-level entities** in the journal that link a cash-secured put, assignment, covered call, roll, and call-away into one lifecycle. Calculate:

- Realized return per cycle
- Effective entry price
- Premium kept vs. assigned
- Days in trade
- Assignment events
- Rule adherence (e.g., 10% rule)

This converts journal entries from a ledger into strategy-level performance.

### Improve navigation

Replace the thin header with a persistent left rail (or stronger top nav) showing active states, recent sessions, saved views, and portfolio context. The current navigation makes Analysis, Options, Journal, Settings, and Help feel like five tools in a row rather than one workflow.

---

## Medium term

### Build position-aware actions

Let a user select an open position and generate **close, roll, hold, or new-leg alternatives**. Show the math, assumptions, DTE, strike distance, IV, risk, and trade-offs.

This extends the scanner from "what could I open?" to "what should I do with what I already have?" — which is more valuable for active wheel traders.

### Create watchlists and screeners

Add persistent watchlists that combine:

- Price and IV rank
- Earnings proximity
- Regression signals
- Wheel eligibility
- User-defined tags

Watchlists become the persistent idea funnel between research and trading decisions.

### Add alerts

Use the existing notifier foundation for:

- Expiration windows
- Profit targets
- Assignment risk
- IV spikes
- Earnings proximity
- Stale-data events
- Regression-threshold changes

This turns passive analysis into an operating system that pages the user when action is warranted.

### Enhance option analytics

Add:

- Probability of profit (POP)
- Expected value (EV)
- Breakeven display
- IV rank and IV percentile
- P/L-at-expiration visuals

These add option-quality context beyond raw premium and delta.

---

## Longer term

### Layer in AI copilots

Start with use cases that are **grounded in existing data**, not predictive. Safer and more valuable than raw buy/sell prediction:

| AI feature | What it does | Guardrails |
|---|---|---|
| Trade-cycle post-mortem summarizer | Converts journal history into lessons: premium kept, assignment context, effective entry, mistakes, rule adherence | Ground in journal + market data only; no forward-looking claims |
| Natural-language scanner | "Find CSPs under $50 with high IV, 30–45 DTE, no earnings, 1.5% monthly return" | Translate to deterministic filters; show the generated filter set before results |
| Position-aware roll explainer | Ranks close/roll/hold/do-nothing with trade-offs | Show metrics, assumptions, alternatives; never auto-execute |
| Regression explainer | Explains R², p-values, stationarity, differencing, VIF, spurious-correlation risk in plain English | Ground in model output; show uncertainty prominently |
| Regression feature suggester | Suggests candidate independent variables for a target ticker | Keep provenance for each factor; compare against baseline |
| Earnings/news summarizer | Summarizes what changed for held/watched tickers; maps to open risk | Cite underlying news; separate facts from interpretation |
| Macro-regime classifier | Tags sessions and trades by rate, volatility, inflation, market regime | Transparent rules first, AI narration second |
| Data-quality narrator | Explains stale, resampled, missing, aligned-data warnings in one paragraph | Always surface the raw warning next to the AI explanation |

### Personalize from trade history

Use the journal to identify patterns: poor exits, concentration risk, earnings exposure, over-rolling, strategies with weak realized return.

### Create thesis memory

Attach every trade to a thesis, evidence, and outcome — so Regress becomes a personal trading knowledge base over time.

### Prepare for multi-user or hosted mode

If the product moves beyond a personal tool: account isolation, permissions, audit logs, and harder-edged secure data handling.

---

## Product loop the roadmap is building toward

> Monitor dashboard → find candidates → inspect research → open or manage a position → journal the action → receive alerts → close or roll → learn from the post-mortem.

Each loop creates more structured data for the next loop. That's the flywheel AI can amplify — not by predicting price direction, but by making the existing regression, scanner, and journal data easier to act on.

See [[Project-Overview]] for current state and positioning context.
