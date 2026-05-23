# Strategy

This page defines the durable product strategy for Regress: the customer, the product thesis, the strategic bets, the product pillars, and the decision rules that govern scope. For milestone sequencing and issue-level execution, see [Roadmap](Roadmap). For current capabilities and technical context, see [Project Overview](Project-Overview). This is product strategy, not financial advice.

## Strategic thesis

Regress is a personal trading operating system for disciplined wheel-strategy traders. Its job is not to execute trades, predict prices, or replace a broker. Its job is to help a trader consistently do four things:

- **Define the system:** Encode the trader's rules, goals, watchlist, and risk limits in one place.
- **Run the system:** Surface what needs attention across open positions, option legs, expirations, and data readiness.
- **Find disciplined entries:** Only surface candidates that pass the trader's approved-underlying gate and configured entry rules.
- **Learn from outcomes:** Turn completed wheel cycles into performance, rule-adherence, and post-mortem feedback.

The product bet is that retail wheel traders do not mainly need another chart, option-chain table, or journal. They need a feedback loop that connects research, entries, management decisions, and outcomes into one disciplined process.

## North Star

> Regress helps a disciplined wheel trader consistently find, manage, and learn from trades by turning their strategy into configurable rules, portfolio-aware alerts, and cycle-level performance feedback.

This North Star is broader than a single release. V1.0 makes rules and hardening real; V1.1 shipped the per-position Stock Research page (the OKR Scorecard theme was rescoped to **V-future** — see [Roadmap](Roadmap)); V1.2 closes the learning loop with cycle analytics. See [Roadmap](Roadmap) for the authoritative sequence.

## Primary user

### Initial customer

The initial customer is one self-directed, technically comfortable wheel-strategy trader who wants to run a consistent process rather than trade by feel. This user sells cash-secured puts and covered calls, accepts assignment only on names they would own, and wants to understand whether their system is actually working over time.

This user is comfortable self-hosting, connecting data sources, reviewing warnings, and making final trade decisions outside Regress. They value control, transparency, and auditability more than polish or automation.

### Non-users

Regress is not for day traders, fully automated trading, options gamblers chasing premium on any ticker, passive portfolio trackers, tax-accounting users, or people who want broker execution inside the product. Serving those users would dilute the wedge.

## Positioning

**For** self-directed wheel-strategy traders who want to run a consistent, rules-based process, **Regress is** a personal trading cockpit that connects research, option scanning, position management, and trade journaling into one feedback loop. **Unlike** charting platforms, broker tools, generic journals, or raw option scanners, **Regress** encodes the trader's own rules and uses them to drive daily action, exception review, and cycle-level learning.

### Category

Regress should be positioned as a **wheel-strategy cockpit** or **trading operating system**, not as a generic regression tool, generic options scanner, broker, robo-advisor, or portfolio tracker.

### Differentiation

- **Workflow specificity:** Regress understands cash-secured puts, covered calls, assignment, adjusted basis, recovery paths, and wheel cycles.
- **Rules as product architecture:** The trader's rules become a shared system object, not scattered constants or mental notes.
- **Research-to-action loop:** Regression and macro research should connect to watchlists, trade theses, scanner filters, and post-mortems.
- **Journal as memory:** The journal is not only recordkeeping; it becomes the source of truth for learning, rule compliance, and AI-assisted summaries.
- **Self-hosted trust model:** The product starts as a controlled personal tool rather than a hosted financial-data platform with multi-user complexity.

## Product pillars

### Configurable trading system

Regress chooses discipline over prediction: the product should help the trader follow their own system, not claim to forecast prices or pick winners.

Regress needs one durable representation of the trader's system:

- **Rules:** Always-on constraints for entry, position sizing, risk review, and management triggers.
- **OKRs:** Period-scoped goals for premium income, capital deployment, compliance, and yield.
- **Watchlist:** Approved underlyings the trader is willing to own.
- **Settings and defaults:** User-editable values with safe fallbacks and clear source-of-truth ownership.

**Strategic outcome:** The trader can change their process once and trust that every engine reads the same values.

**Current design anchor:** [PRD #209 - Trading Rules Layer](https://github.com/ssandy33/regress/discussions/209), [ADR-001 - Separate Trading Rules from OKRs](https://github.com/ssandy33/regress/discussions/210), and [ADR-002 - Trading Rules Layer implementation architecture](https://github.com/ssandy33/regress/discussions/216).

### Portfolio-aware decision cockpit

Regress chooses exception management over dashboard sprawl: the dashboard should answer "what needs attention now?" before it tries to show everything.

Regress should make the portfolio actionable:

- **Data readiness:** Can the trader trust today's view?
- **Next actions:** Which positions, legs, expirations, or settings need attention?
- **Risk exceptions:** Which rules or OKRs are breached or nearing breach?
- **Recovery paths:** What are the deterministic alternatives when a position is underwater?

**Strategic outcome:** The trader can triage their portfolio in minutes without mentally reconciling raw tables against unwritten rules.

**Current design anchor:** [PRD #215 - Decision Dashboard + Trading OKRs](https://github.com/ssandy33/regress/discussions/215) and V0.5.8 Recovery Plan engine work.

### Disciplined opportunity funnel

Regress chooses watchlist-gated scanning over open-ended opportunity chasing: "find" means finding candidates that fit the trader's system, not simply finding the highest premium.

Regress should help the trader find candidates without encouraging undisciplined yield-chasing:

- **Approved universe first:** Watchlist membership is the first gate.
- **Rule-based scanner second:** DTE, delta, return, earnings buffer, liquidity, IV regime, and cost-basis rules filter the actual option candidates.
- **Research context third:** Regression sessions and macro factors should inform watchlist theses and candidate evaluation.

**Strategic outcome:** The scanner only searches names the trader has already decided they would own.

**Current design anchor:** [PRD #213 - Watchlist Feature](https://github.com/ssandy33/regress/discussions/213).

### Trade memory and cycle analytics

Regress chooses learning loops over activity logs: the journal should become the evidence layer for improving the system, not just a place where trades are recorded.

Regress should learn from what actually happened:

- **Wheel-cycle object:** Link CSP, assignment, CC, call-away or expiration, premiums, days in trade, and final realized return.
- **Rule adherence:** Capture whether each trade followed the configured rules at the time of entry and management.
- **Post-mortems:** Summarize what worked, what failed, and whether the thesis held.
- **Performance feedback:** Show premium kept, capital tied up, adjusted basis, realized return, and rule compliance by cycle.

**Strategic outcome:** The trader can improve their process from evidence instead of anecdotes.

### Grounded AI copilot

Regress chooses deterministic trust before AI leverage: AI should explain, summarize, and query grounded data, but deterministic calculations remain the source of truth.

AI should be layered on top of deterministic, inspectable data:

- **Explain:** Translate regression output, recovery-plan alternatives, and data-quality warnings into plain English.
- **Summarize:** Produce trade-cycle post-mortems, journal summaries, and position-risk narratives.
- **Query:** Let the trader ask natural-language questions that compile deterministic filters or retrieve grounded history.
- **Guardrail:** Cite the underlying data, show assumptions, and never auto-execute.

**Strategic outcome:** AI makes the cockpit easier to use without becoming the decision engine.

## Product loop

Regress is built around one execution loop, with a guardrails layer that runs in parallel beneath it:

```
Constrain (rules, sizing caps, watchlist gate) — always on
      ↓ shapes
Watch → Execute → Manage → Reflect → Learn
                                       ↓
                              feeds back into Constrain
```

The stages:

- **Constrain** (background, always-on) — The Trading Rules Layer, sizing caps, recovery thresholds, and watchlist gate are not a step in sequence; they're a parallel filter that shapes what surfaces in Watch and what gets blocked at Execute. The wheel's failure mode isn't usually picking bad trades — it's emotional over-allocation when something looks juicy, or hanging on too long when a thesis broke. Constrain is the operator's pre-commitment device, made visible and unskippable.
- **Watch** — Surface what needs attention: scan approved candidates, inspect research, read exception alerts and data-readiness signals.
- **Execute** — Open a position through the rule-gated funnel (watchlist → scanner → entry compliance).
- **Manage** — Decide what to do with what's already open: roll, close, assign, recover, journal the action.
- **Reflect** — A deliberate act, not a passive byproduct. The thesis-note editor, the "did the thesis hold?" prompt at close, and the post-cycle write-up are reflection scaffolding. Without an explicit Reflect step, "learn as we go" collapses into "look at the chart and move on."
- **Learn** — Notice patterns across multiple reflections (Win/Loss tracking, wheel-cycle rollup, periodic review). Learning is the abstract output; Reflect is the deliberate act that produces it. Learn feeds back into Constrain — rules adjust based on what worked.

Every turn of the loop should create structured data for the next turn. The strategic flywheel is not "AI predicts better trades." The flywheel is "the trader's own process becomes more explicit, measurable, and teachable over time."

### Pillars-to-stages mapping

| Pillar | Stages served |
|---|---|
| Configurable trading system | Constrain |
| Portfolio-aware decision cockpit | Watch, Manage |
| Disciplined opportunity funnel | Watch, Execute |
| Trade memory and cycle analytics | Reflect, Learn |
| Grounded AI copilot | Cross-cutting — explains and summarizes at every stage |

## Strategic metrics

Milestone completion is not enough. Regress strategy should be evaluated by whether the product makes the trading process more consistent, visible, and learnable.

| Area | Metric | Why it matters |
|---|---|---|
| Rule consistency | % of scanner, action, recovery, and OKR thresholds sourced from `rules_config` | Measures whether the product has eliminated silent rule drift |
| Daily triage | Time to answer "what needs attention?" from the dashboard | Measures whether Regress is a cockpit rather than another data table |
| Rule adherence | % of new option trades with entry-rule compliance captured | Measures whether the trader is following the system |
| Management discipline | % of triggered legs reviewed before expiration or assignment risk window | Measures whether alerts are creating action |
| Cycle learning | % of closed wheel cycles with complete rollup and post-mortem | Measures whether the journal became a learning layer |
| Watchlist discipline | % of scanner candidates drawn from approved watchlist names | Measures whether "only trade names I'd own" is operational |
| Production trust | Passing security checks, deployment docs, backup path, and recovery path | Measures whether the product is safe to run for real use |

## Scope guardrails

### In scope

- Wheel-strategy rules, scanner, journal, dashboard, alerts, recovery, and analytics.
- Self-hosted or personal deployment.
- Broker/data integrations for decision support and journal import.
- Deterministic engines with transparent assumptions.
- AI narration and summarization grounded in Regress data.

### Out of scope for the near term

- Broker trade execution.
- Fully automated trading or auto-rolls.
- Predictive AI recommendations.
- Generic charting-platform competition.
- Full tax-lot accounting and wash-sale optimization.
- Multi-user hosted SaaS, teams, permissions, and billing.
- Broad personal-finance or portfolio-management workflows.
- Social/community trading features.

## Decision rules for new work

When a new feature, issue, or PRD is proposed, ask:

1. **Which product loop step does it improve?** Define rules, find candidates, manage positions, journal actions, learn from outcomes, or operate safely.
2. **Which pillar does it advance?** Configurable system, decision cockpit, opportunity funnel, trade memory, or grounded AI.
3. **Does it reinforce the wheel wedge?** If it makes Regress broader but not better for wheel trading, defer it.
4. **Does it preserve deterministic trust?** AI can explain or summarize, but deterministic data and transparent assumptions must remain visible.
5. **Does it belong in Strategy, Roadmap, PRD, or ADR?** Durable direction goes in Strategy; sequencing goes in Roadmap; feature requirements go in PRDs; architecture decisions go in ADRs.
6. **Does it create a new source of truth?** If yes, stop. Regress should reduce fragmented rule, goal, and journal state, not add more.
