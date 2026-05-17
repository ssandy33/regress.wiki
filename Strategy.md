# Strategy

_This page is the strategic "why" layer for Regress — the North Star, the pillar-governance lens, and the long-term vision. For the concrete milestone-by-milestone execution plan, see [Roadmap](Roadmap). When the two seem to disagree, Roadmap and the [GitHub issue tracker](https://github.com/ssandy33/regress/milestones) are the source of truth._

## North Star — Regress 1.0

> Regress 1.0 is a personal wheel-strategy cockpit that helps me consistently **find**, **manage**, and **learn from** trades using configurable rules, portfolio-aware alerts, and cycle-level performance tracking.

V1.0 — **Trading Rules Layer + Ship-Ready Hardening** ([milestone #6](https://github.com/ssandy33/regress/milestone/6)) — is the release that makes this statement true and ships it to production for the first time. Every milestone earns its place by moving the product toward the North Star: **manage** and **learn** are delivered by V1.0–V1.2; **find** follows once its foundations exist.

## Pillars and how they govern scope

The North Star names three product pillars. Each one has a primary milestone, a measurable "done when," and a documented design (PRDs and ADRs now live as **GitHub Discussions** — see [Doc model](#doc-model) below). The table is a governance contract: a scope change should be checked against it before it is added.

| Pillar | Primary milestone | Done when | Design |
|---|---|---|---|
| **Configurable rules** — encode the wheel strategy as one machine-readable object every engine reads from | [V1.0 — Trading Rules Layer + Ship-Ready Hardening](https://github.com/ssandy33/regress/milestone/6) | One `rules_config` (entry rules, position/risk rules, management triggers) replaces hard-coded constants scattered across four service files, is user-editable from a Settings page, and the scanner / action engine / recovery engine all read it — no silent threshold drift. | [PRD #209](https://github.com/ssandy33/regress/discussions/209), [ADR-001 #210](https://github.com/ssandy33/regress/discussions/210), [ADR-002 #216](https://github.com/ssandy33/regress/discussions/216) |
| **Portfolio-aware alerts** — surface what needs attention based on current portfolio state vs the configured system | [V1.1 — OKR Scorecard](https://github.com/ssandy33/regress/milestone/9) | The dashboard's Next Actions and the 6-KR scorecard render cards driven by OKR breaches and rule-based management triggers (50% profit, 21/7 DTE, assignment risk, concentration, loss-review). Each card cites a reason and links to the impacted position or leg. | [PRD #215](https://github.com/ssandy33/regress/discussions/215), [ADR-001 #210](https://github.com/ssandy33/regress/discussions/210) |
| **Cycle-level performance tracking** — measure how each wheel cycle performed end-to-end | [V1.2 — Trade Sync & Analytics](https://github.com/ssandy33/regress/milestone/4) | Each closed wheel cycle (CSP → assignment → CC → called-away or expiration) produces one rollup: realized return, premium kept vs assigned, days in trade, rule adherence, outcome. | [#161](https://github.com/ssandy33/regress/issues/161), [#52](https://github.com/ssandy33/regress/issues/52) |

### The rules / OKR split — the architecture that defines V1.0

The "configurable rules" pillar was once scoped as a single OKR Settings page holding ~18 thresholds. **[ADR-001](https://github.com/ssandy33/regress/discussions/210) superseded that design.** The configurable layer splits along a rules-vs-OKR seam:

- **`rules_config`** — always-on constraints the trader stays *within* (entry filters, position/risk limits, management triggers). This is the **base layer**, and it is the whole of **V1.0 — Trading Rules Layer**.
- **`okr_config`** — period-scoped objectives the trader measures progress *toward* (monthly premium target, capital deployment band, entry-rule compliance rate, portfolio yield). This is the layer on top, delivered by **V1.1 — OKR Scorecard**.

The dependency only ever points one way: OKRs read rules, never the reverse. The milestones mirror that — V1.1 hard-depends on V1.0. The scorecard remains a single unified *view* spanning both layers; only the data model is split. [ADR-002 #216](https://github.com/ssandy33/regress/discussions/216) covers the implementation architecture of the rules layer.

### Enabling work — milestones that harden the pillars rather than deliver one

- **V0.5.4 — Decision Dashboard** *(shipped)* — built the Next Actions panel, Positions triage table, and KPI row that V1.0/V1.1 consume. Shipping it first de-risked the OKR work.
- **V0.5.8 — Recovery Plan engine** *(shipped)* — deterministic four-path recovery comparison for underwater positions. V1.1's AI narration layer ([#181](https://github.com/ssandy33/regress/issues/181)) sits on top of it.
- **[V1.3 — Platform: Observability & Architecture Docs](https://github.com/ssandy33/regress/milestone/5)** — post-1.0 platform work: Prometheus/Grafana metrics and C4 architecture diagrams. Keeps the cockpit operable as it matures.
- **[V1.4 — UX polish & PR review follow-ups](https://github.com/ssandy33/regress/milestone/8)** — the parallel polish track that pays down review debt without context-switching off the main themes.

> **Why V1.0 is the capstone, not a feature drop.** A wheel trader's edge is a *consistent, rules-based process*. Regress can only claim to support that discipline once the trader can encode *their* system and the rules stop silently drifting. V1.0 also bundles the genuine security hardening (CSP, deployment-hardening docs, security tests) required to run in production — so the version number tells the truth: "1.0" means ship-ready.

### How this mapping governs new work

When an issue is filed or a scope change is proposed, ask:

1. **Which pillar does this advance?** If none, it is enabling work or out of scope — say which.
2. **Does it move that pillar's "done when" closer?** If not, defer or rescope.
3. **Does it duplicate work already in another milestone?** If so, fold it in rather than opening a parallel track.
4. **Which layer does it touch — `rules_config` or `okr_config`?** Per ADR-001, anything that adds an always-on constraint belongs in the rules layer (V1.0); anything period-scoped and goal-shaped belongs in the OKR layer (V1.1).

If a pillar's "done when" cannot be met within the current milestone scope, raise it before adding issues — the answer is usually to extend the milestone, not to invent a new one.

## The "find" pillar — foundations before the feature

The North Star verb triplet is **find / manage / learn**. V1.0–V1.2 deliver **manage** and **learn**. The **find** half — a watchlist / opportunities funnel with IV rank, persisted scanner output, and per-ticker regression signals — is sequenced *after* the manage/learn cockpit, deliberately, to keep the numbered milestones' scope honest.

It is no longer just an icebox issue. The find pillar now has a real design: **[PRD #213 — Watchlist Feature](https://github.com/ssandy33/regress/discussions/213)**. The PRD's core insight is that the watchlist is the *operational form* of the wheel strategy's founding premise — "only sell puts on names I'd voluntarily own." It turns a mental gate into a system gate: the scanner only surfaces candidates from the approved universe. PRD #213 targets **V1.2 — Trade Sync & Analytics**; the legacy backlog tracker [#154](https://github.com/ssandy33/regress/issues/154) (currently icebox) is superseded by it and should be folded into the V1.2 watchlist work when V1.2 planning starts.

<a id="doc-model"></a>
## Doc model — where strategy is written down

Product design now lives as **GitHub Discussions**, not files in the repo:

- **PRD category** — the "what and why" of a feature. Current PRDs: [#209 Trading Rules Layer](https://github.com/ssandy33/regress/discussions/209), [#213 Watchlist Feature](https://github.com/ssandy33/regress/discussions/213), [#215 Decision Dashboard + Trading OKRs](https://github.com/ssandy33/regress/discussions/215).
- **ADR category** — architecture decisions, with the alternatives weighed and the rationale. Current ADRs: [#210 ADR-001 — Separate Trading Rules from OKRs](https://github.com/ssandy33/regress/discussions/210), [#216 ADR-002 — Trading Rules Layer implementation architecture](https://github.com/ssandy33/regress/discussions/216).

When a milestone's scope is unclear, the PRD/ADR is authoritative over both this page and any issue body.

## Longer-term vision — the AI copilot layer

Everything above is grounded, deterministic product. The longer-term bet is to layer AI *on top of* that grounded data — not as a black-box predictor, but as a copilot that makes the existing regression, scanner, and journal data easier to act on. The first AI feature already has a home: the **Recovery Plan AI narration layer** ([#181](https://github.com/ssandy33/regress/issues/181), V1.1) — a thin LLM translation layer over the deterministic V0.5.8 engine, framed against the trader's configured V1.0 thresholds. That pattern — deterministic engine first, AI narration second — is the template for every copilot below.

| AI feature | What it does | Guardrails |
|---|---|---|
| Trade-cycle post-mortem summarizer | Converts journal history into lessons: premium kept, assignment context, effective entry, mistakes, rule adherence | Ground in journal + market data only; no forward-looking claims |
| Natural-language scanner | "Find CSPs under $50 with high IV, 30–45 DTE, no earnings, 1.5% monthly return" | Translate to deterministic filters; show the generated filter set before results |
| Position-aware roll explainer | Ranks close / roll / hold / do-nothing with trade-offs | Show metrics, assumptions, alternatives; never auto-execute |
| Regression explainer | Explains R², p-values, stationarity, differencing, VIF, spurious-correlation risk in plain English | Ground in model output; surface uncertainty prominently |
| Regression feature suggester | Suggests candidate independent variables for a target ticker | Keep provenance for each factor; compare against a baseline |
| Earnings / news summarizer | Summarizes what changed for held / watched tickers; maps to open risk | Cite underlying news; separate facts from interpretation |
| Macro-regime classifier | Tags sessions and trades by rate, volatility, inflation, market regime | Transparent rules first, AI narration second |
| Data-quality narrator | Explains stale, resampled, missing, aligned-data warnings in one paragraph | Always surface the raw warning next to the AI explanation |

Beyond copilots, the long-horizon directions are: **personalize from trade history** (detect poor exits, concentration, over-rolling), **thesis memory** (attach every trade to a thesis, evidence, and outcome so Regress becomes a personal trading knowledge base), and — only if Regress ever moves beyond a personal tool — **multi-user / hosted mode** with account isolation, permissions, and audit logs.

## The product loop the roadmap is building toward

> Monitor dashboard → find candidates → inspect research → open or manage a position → journal the action → receive alerts → close or roll → learn from the post-mortem.

Each turn of the loop produces more structured data for the next turn. That is the flywheel AI amplifies — not by predicting price direction, but by making the regression, scanner, and journal data the trader already has easier to act on.

---

_See [[Roadmap]] for the milestone plan, [[Project-Overview]] for current capabilities, and [[Home]] for orientation. This is product/UX strategy, not financial advice._
