# Roadmap

_Last updated: 2026-05-19 (v1.0.5 shipped; v1.0.6 — Open option legs panel pass — next)_

_See also: [Changelog](Changelog) — everything already delivered, release by release. [Strategy](Strategy) — longer-form vision, the [North Star](Strategy#north-star), and the five [product pillars](Strategy#product-pillars) this roadmap tags each release against._

> **This page looks forward only — planned work, not shipped work.** For what has already been delivered, see the **[Changelog](Changelog)**.

> **Currently shipped:** [**v1.0.5**](https://github.com/ssandy33/regress/releases/tag/v1.0.5) — 2026-05-19. The v1.0 line is the first release intended to run in production and is live. Full release history → [Changelog](Changelog).
>
> **Next up:** **v1.0.6 — Open option legs panel enhancements** ([#246](https://github.com/ssandy33/regress/issues/246), [#247](https://github.com/ssandy33/regress/issues/247), [#248](https://github.com/ssandy33/regress/issues/248), [#249](https://github.com/ssandy33/regress/issues/249)) — themed enhancements to the dashboard "Open option legs" panel. Then **v1.0.7 — Per-position sizing cap**, then **V1.1 — OKR Scorecard**.
>
> _Note: the v1.0.6 / v1.0.7 point releases were re-numbered so the dashboard "Open option legs" panel pass ships next as **v1.0.6**, ahead of the per-position sizing cap, which moved to **v1.0.7**._

This page mirrors the active [GitHub Milestones](https://github.com/ssandy33/regress/milestones). The **source of truth is the issue tracker** — if a milestone, priority, or issue scope changes there, this page is updated to match. Treat any drift as a wiki bug, not a planning bug.

## Planned releases

Each release is tagged with the [product pillar](Strategy#product-pillars) it advances — the five durable strategy bets defined on the [Strategy](Strategy) page. The pillar answers *which part of the trader's cockpit this release makes real*.

| Release | Product pillar | Goal | Issues |
|---|---|---|---|
| **v1.0.6 — Open option legs panel enhancements** | [Portfolio-aware cockpit](Strategy#portfolio-aware-decision-cockpit) | Point release on the 1.0 line. Themed enhancements to the dashboard "Open option legs" panel: covered/naked coverage clarity, dollar P&L, combined covered-call position P&L with if-assigned projection, consolidation of the redundant Upcoming expirations panel, and aligned profit-take / buy-to-close terminology with a corrected card CTA. Closes the [V1.0.6 milestone](https://github.com/ssandy33/regress/milestone/25). | [#246](https://github.com/ssandy33/regress/issues/246) (P1), [#247](https://github.com/ssandy33/regress/issues/247) (P2), [#248](https://github.com/ssandy33/regress/issues/248) (P2), [#249](https://github.com/ssandy33/regress/issues/249) (P3) |
| **v1.0.7 — Per-position sizing cap (% of capital)** | [Configurable trading system](Strategy#configurable-trading-system) | Point release on the 1.0 line. Replace the absolute-dollar per-position sizing cap with a percentage of total trading capital, resolved against the connected Schwab account's net-liquidation value. Closes the [V1.0.7 milestone](https://github.com/ssandy33/regress/milestone/22). | [#234](https://github.com/ssandy33/regress/issues/234) (P2) |
| **V1.1 — OKR Scorecard** | [Configurable trading system](Strategy#configurable-trading-system) · [Portfolio-aware cockpit](Strategy#portfolio-aware-decision-cockpit) | The period-scoped OKR layer on top of V1.0's rules: 6-KR dashboard scorecard above the KPI row, per-trade entry-rule compliance tagging (KR-5), plus the Recovery Plan AI narration layer. Per ADR-001, OKRs read rules — never the reverse. | [#159](https://github.com/ssandy33/regress/issues/159) (P0), [#160](https://github.com/ssandy33/regress/issues/160) (P1), [#181](https://github.com/ssandy33/regress/issues/181) (P1) |
| **V1.2 — Trade Sync & Analytics** | [Trade memory & cycle analytics](Strategy#trade-memory-and-cycle-analytics) | Make the journal stay current automatically and surface wheel-strategy performance. Independent of V1.0; ships after it. | [#161](https://github.com/ssandy33/regress/issues/161) (P0 cycle rollup), [#74](https://github.com/ssandy33/regress/issues/74) (P1, dual-scope: CSV primary / Schwab API stretch), [#52](https://github.com/ssandy33/regress/issues/52) (P1 per-trade) |
| **V1.3 — Platform: Observability & Architecture Docs** | Platform foundation _(not a product pillar)_ | The post-1.0 platform work that is *not* security: Prometheus + Grafana observability (Phase 3 of epic [#64](https://github.com/ssandy33/regress/issues/64)) and C4 architecture documentation. | [#67](https://github.com/ssandy33/regress/issues/67) (P2 observability), [#31](https://github.com/ssandy33/regress/issues/31) (P2 C4 diagrams) |
| **V1.4 — UX polish & PR review follow-ups** | Cross-cutting _(spans pillars)_ | Pay down PR-review debt without context-switching off main themes. Bundle of small (<1 day) items; runs in parallel as fill-in work. | [#115](https://github.com/ssandy33/regress/issues/115) (P3), [#121](https://github.com/ssandy33/regress/issues/121) (P3), [#133](https://github.com/ssandy33/regress/issues/133) (P3), [#86](https://github.com/ssandy33/regress/issues/86) (test backfill), + ~21 more |

_Shipped milestones through V1.0 (v1.0.0) — plus the v1.0.1 hotfix and the v1.0.2 / v1.0.3 / v1.0.4 / v1.0.5 point releases — are recorded in the [Changelog](Changelog), not here._

## Sequencing

- Forward order: **v1.0.6 → v1.0.7 → V1.1 → V1.2 → V1.3 → V1.4**.
- **v1.0.3, v1.0.4, v1.0.5, v1.0.6 and v1.0.7 are point releases on the 1.0 line.** v1.0.3 ([milestone V1.0.3](https://github.com/ssandy33/regress/milestone/20)) carried two production bug fixes (#207, #237) — release-carried fixes with no anchoring PRD — and **shipped 2026-05-19** (see [Changelog](Changelog)). v1.0.4 ([milestone V1.0.4](https://github.com/ssandy33/regress/milestone/23)) wired the ManagementTriggers rule monitor into the dashboard, anchored to PRD [#209](https://github.com/ssandy33/regress/discussions/209) (Trading Rules Layer) §R6, and **shipped 2026-05-19** (see [Changelog](Changelog)). v1.0.5 ([milestone V1.0.5](https://github.com/ssandy33/regress/milestone/24)) added the dedicated per-leg buy-to-close detail screen and fixed v1.0.4's dead "Inspect rule →" CTA, and **shipped 2026-05-19** (see [Changelog](Changelog)). v1.0.6 ([milestone V1.0.6](https://github.com/ssandy33/regress/milestone/25)) bundles four dashboard "Open option legs" panel enhancements (#246, #247, #248, #249) — a coherent themed release of UX/correctness work, not anchored to a single PRD section. v1.0.7 ([milestone V1.0.7](https://github.com/ssandy33/regress/milestone/22)) is the per-position sizing-cap-% feature, anchored to PRD [#209](https://github.com/ssandy33/regress/discussions/209) §R4. **Note:** the v1.0.6 / v1.0.7 point releases were re-numbered so the dashboard "Open option legs" panel pass ships next as v1.0.6, ahead of the per-position sizing cap, which moved to v1.0.7. Version order is ship order. Per the [SDLC](SDLC) model, a release may carry PRD-less fixes; milestone-less releases are only PRD-less hotfixes (e.g. v1.0.1). 1.0.x point releases ship between the numbered minors without consuming a minor number.
- **V1.0 / V1.1 rules-vs-OKR seam.** Per [ADR-001](https://github.com/ssandy33/regress/discussions/210), the configurable layer splits along a rules/OKR seam: `rules_config` (always-on constraints) is the base, `okr_config` (period-scoped objectives) reads it — never the reverse. The Trading Rules Layer shipped in V1.0; the OKR Scorecard is V1.1. The milestones mirror that dependency.
- **V1.4 runs in parallel** as fill-in work between the main milestones — each item is small enough to slot in without blocking the primary track.
- **V1.2 depends on nothing in V1.1** — Trade Sync is independent of the OKR layer and is sequenced after it purely by priority. The original Schwab-API blocker ([#125](https://github.com/ssandy33/regress/issues/125)) was resolved in v0.5.7.1, so the auto-sync path of [#74](https://github.com/ssandy33/regress/issues/74) is unblocked.

---

## v1.0.6 — Open option legs panel enhancements

**Product pillar:** [Portfolio-aware decision cockpit](Strategy#portfolio-aware-decision-cockpit) — the dashboard "Open option legs" panel is the trader's at-a-glance read on open positions; this release sharpens its correctness and decision-relevance.

**Goal:** A themed point release bundling four enhancements to the dashboard "Open option legs" panel (`frontend/components/dashboard/OpenLegsCard.jsx`):

- **#246 (P1)** — Surface covered/naked status and dollar P&L on each leg row. Today a covered call and a naked short call with identical DTE/moneyness both render "RISK: Low" — coverage is the missing severity dimension. Also surfaces the dollar P&L and cost-to-close the app already computes but discards.
- **#247 (P2)** — Combined covered-call position P&L (stock + option legs) plus an if-assigned projection. The dashboard currently silos stock and option P&L; for a covered call the decision-relevant number is the combined net.
- **#248 (P2)** — Retire the redundant Upcoming expirations panel and make the DTE pill urgency-aware (red ≤ 7 DTE, amber ≤ 14, neutral beyond).
- **#249 (P3)** — Align terminology across the profit-take / buy-to-close surfaces and fix the card CTA. Same dashboard panel as #248 — the two pair up since both touch the dashboard card.

**Why a point release:** Four small, coherent UX/correctness improvements to a single dashboard surface — a themed slice that does not warrant a numbered minor and is independent of the V1.1 OKR work. It has its own [V1.0.6 milestone](https://github.com/ssandy33/regress/milestone/25). The issues were re-bundled here from V1.1 (#246), V1.2 (#247), and an unmilestoned state (#248); #249 was filed afterward against the same panel.

**Implementation order:** All four issues are `needs-design` — SDLC Phase 1.5 designer sign-off is required before implementation on each. Recommended sequence:

1. **#246 first** — introduces the `pnl_dollars` / `cost_to_close` fields on the `DashboardOpenLeg` schema; #247 has a hard dependency on these.
2. **#248 second** — pure frontend, no schema dependency, but modifies the same component as #246 (`OpenLegsCard.jsx`); sequence after #246 to avoid merge conflicts. **#249 pairs with #248** — both touch the dashboard card, so land them together.
3. **#247 last** — consumes #246's dollar fields for the combined P&L computation.

**Status:** Planned — the next release, sequenced after the shipped v1.0.5. Issues filed; designer phase not yet started.

- [#246](https://github.com/ssandy33/regress/issues/246) (P1) — Surface covered/naked status and dollar P&L on the Open option legs panel
- [#247](https://github.com/ssandy33/regress/issues/247) (P2) — Combined covered-call position P&L (stock + option legs) and if-assigned projection
- [#248](https://github.com/ssandy33/regress/issues/248) (P2) — Retire redundant Upcoming expirations panel; make DTE pill urgency-aware
- [#249](https://github.com/ssandy33/regress/issues/249) (P3) — Align terminology across the profit-take / buy-to-close surfaces and fix the card CTA

**Out of scope:** changes to the RISK score calculation in `compute_assignment_risk()`; naked-call enforcement / trading-rules gate; roll analysis or roll-to-strike recommendations; live Schwab option quote fetching (V1.2 scope); default DTE-ascending table sort and the "Open holdings" table rename — those remain tracked under [#243](https://github.com/ssandy33/regress/issues/243) in V1.4.

---

## v1.0.7 — Per-position sizing cap as % of capital

**Product pillar:** [Configurable trading system](Strategy#configurable-trading-system) — `rules_config` is the durable representation of the trader's system; this sharpens the position-sizing rule from an absolute dollar amount into a capital percentage that scales with account size.

**Linked PRD:** [PRD — Trading Rules Layer](https://github.com/ssandy33/regress/discussions/209) §R4 · **ADR:** [ADR-001](https://github.com/ssandy33/regress/discussions/210)

**Goal:** Replace the per-position sizing cap from an absolute dollar amount (`PositionRules.sizing_cap_dollars`, default $5000) with a **percentage of total trading capital** (`sizing_cap_pct`). Total capital resolves against the connected Schwab account's net-liquidation value. An absolute dollar ceiling does not scale with account size; a percentage is the unit that actually expresses single-position concentration risk.

**Why a point release:** A scoped, single-issue change on the 1.0 line — a follow-on slice of V1.0's PRD (#209 §R4), distinct from the V1.1 OKR Scorecard work. It has its own [V1.0.7 milestone](https://github.com/ssandy33/regress/milestone/22) anchored to that PRD section, consistent with the 1.0.x point-release precedent.

**Status:** Planned — sequenced after v1.0.6. Issue filed, UI design spec and implementation plan complete; implementation not yet started. Single PR, backend-led; estimate L (8 pts). The Schwab account-value fetch reuses the existing `SchwabClient.get_accounts()` and `readonly` OAuth scope — no new scope, no re-auth.

**Migration note:** persisted `rules_config` rows store the old dollar cap. There is no honest dollar→percentage conversion without knowing account size at migration time, so the migration **drops the old value and defaults to 10%** — anyone who customized a dollar cap re-sets it as a percentage. This belongs in the release notes.

- [#234](https://github.com/ssandy33/regress/issues/234) (P2) — Trading Rules: per-position sizing cap as % of total capital (Schwab account value), replacing the absolute-dollar field

**Out of scope:** wiring up `max_ticker_concentration_pct` (still inert — separate work); the multi-Schwab-account capital selector (v1.0.5 is single-account); broker execution or any write to the Schwab account (read-only balance fetch only).

---

## V1.1 — OKR Scorecard

**Product pillars:** [Configurable trading system](Strategy#configurable-trading-system) — the `okr_config` layer extends the trader's system object with period-scoped goals — and [Portfolio-aware decision cockpit](Strategy#portfolio-aware-decision-cockpit) — the 6-KR scorecard makes "is my system working?" a glanceable dashboard surface. The Recovery Plan AI narration (#181) also advances [Grounded AI copilot](Strategy#grounded-ai-copilot).

**ADR:** [ADR-001](https://github.com/ssandy33/regress/discussions/210)

**Goal:** Add the period-scoped **OKR layer** on top of the V1.0 rules layer: monthly premium income, capital deployment, ticker concentration, loss review, entry-rule compliance, and management discipline — each with on-track / at-risk / off-track status. Delivers the 6-KR scorecard row above the KPI row and per-trade entry-rule compliance tagging (KR-5).

**Why this matters:** The V0.5.4 dashboard answers "what is happening?" The OKR layer answers "is my system working?" Per ADR-001, an OKR is a *goal you move toward* — distinct from a *rule you stay within*. The scorecard remains a single unified **view** spanning both config layers; only the data model is split.

**Sequencing:** Follows V1.0. The V1.0 configs and computation engine are hard dependencies — the scorecard renders what the engine computes, and KR-5 compliance evaluates against `rules_config.entry_rules`.

1. `#159` (Scorecard) consumes the V1.0 `okrs[]` payload.
2. `#160` (per-trade entry-rule compliance) lights up KR-5; KR-5 reads `unknown` until it lands.
3. `#181` (Recovery Plan AI narration) reads the V1.0 `rules_config` / `okr_config` thresholds.

### Issues

**Scorecard**
- [#159](https://github.com/ssandy33/regress/issues/159) (P0) — OKR Scorecard section above KPI row — 6 KR tiles with status pills
- [#160](https://github.com/ssandy33/regress/issues/160) (P1) — Per-trade entry-rule compliance tagging (powers KR-5)

**Recovery Plan narration**
- [#181](https://github.com/ssandy33/regress/issues/181) (P1) — Recovery Plan AI narration layer (LLM recommendations). A thin LLM translation layer over V0.5.8's deterministic engine output, framed against the user's configured thresholds. Lands in V1.1 because it depends on the V1.0 `rules_config` / `okr_config` existing — it cannot ship before the configs do.

### Out of scope (V1.1)

Broker trade execution; fully automated trading; predictive AI buy/sell recommendations; multi-user/team OKRs; complex portfolio optimization; tax-lot or wash-sale accounting; live options chain integration (profit-target stays `—`).

**Backlog tracker (not in V1.1):** [#154](https://github.com/ssandy33/regress/issues/154) — Watchlist / Opportunities section, deferred until IV rank, persisted scanner output, and per-ticker regression signals exist.

---

## V1.2 — Trade Sync & Analytics

**Product pillar:** [Trade memory and cycle analytics](Strategy#trade-memory-and-cycle-analytics) — closes the *learn* loop: the wheel-cycle object plus cycle-level performance feedback turn the journal from an activity log into the evidence layer for improving the system.

**Goal:** Make the journal stay current automatically and surface wheel-strategy performance.

**Sequencing:** Follows V1.1, though independent of it — Trade Sync does not depend on the OKR layer. The original Schwab-API blocker ([#125](https://github.com/ssandy33/regress/issues/125)) was resolved in v0.5.7.1; the auto-sync work in [#74](https://github.com/ssandy33/regress/issues/74) is now unblocked.

- [#161](https://github.com/ssandy33/regress/issues/161) (P0) — Wheel-cycle rollup: realized return + premium kept + days-in-trade per closed cycle
- [#74](https://github.com/ssandy33/regress/issues/74) (P1) — Add automatic background sync for Schwab transactions
- [#52](https://github.com/ssandy33/regress/issues/52) (P1) — Win/Loss Tracking — measure strategy performance by trade

---

## V1.3 — Platform: Observability & Architecture Docs

**Product pillar:** Platform foundation — _not_ one of the five [product pillars](Strategy#product-pillars). Observability and architecture docs are cross-cutting infrastructure that keep the cockpit operable and documented; they enable the pillars rather than being one.

**Goal:** Land the post-1.0 platform work that is *not* security hardening — the observability stack's final phase and the architecture documentation.

**Sequencing:** Ships after V1.2.

- [#67](https://github.com/ssandy33/regress/issues/67) (P2) — Add Prometheus + Grafana for metrics and alerting. Phase 3 of the Observability Stack epic [#64](https://github.com/ssandy33/regress/issues/64) (Phases 1–2, #65/#66, shipped in V0.3).
- [#31](https://github.com/ssandy33/regress/issues/31) (P2) — Add C4 architecture diagrams.

---

## V1.4 — UX polish & PR review follow-ups

**Product pillar:** Cross-cutting — the items span multiple pillars; the bundle pays down review debt rather than advancing any single pillar.

**Goal:** Pay down PR-review debt without context-switching off main themes. Bundle of small (<1 day) items.

**Sequencing:** Runs in parallel with the main milestone track as fill-in work; trails the numbered feature releases. Holds ~25 open items — selected below; see the [GitHub milestone](https://github.com/ssandy33/regress/milestone/8) for the full list.

- [#115](https://github.com/ssandy33/regress/issues/115) (P3) — Consolidate inline Card/StatCard/StatusPill/EmptyState usages into shared components
- [#121](https://github.com/ssandy33/regress/issues/121) (P3) — Schwab import: "Look back 365 days" button stays visible after a second empty preview
- [#122](https://github.com/ssandy33/regress/issues/122) (P4) — Promote db_session fixture in test_schwab_import.py to conftest.py
- [#123](https://github.com/ssandy33/regress/issues/123) (P4) — Skipped manual Schwab import e2e test has empty body — flipping .skip would silently pass
- [#133](https://github.com/ssandy33/regress/issues/133) (P3) — Dashboard notional ~$24 off vs Schwab market value — investigate post-reconciliation
- [#144](https://github.com/ssandy33/regress/issues/144) — Per-trade detail in Reconcile preview
- [#145](https://github.com/ssandy33/regress/issues/145) — PR #140 follow-up nits: flicker, no-op commit, loose e2e selector, errors UX gap
- [#86](https://github.com/ssandy33/regress/issues/86) (P3) — Add tests for Zillow/FRED data fetcher paths and /help page E2E
- _…plus ~17 more PR-review and scanner-education follow-up items._

---

## Beyond V1.4 — unmilestoned

**Find pillar (deferred).** The North Star verb triplet is **find / manage / learn**. The V1.0 rules layer + V1.1 OKR scorecard complete the manage/learn cockpit; cycle-level performance lands in V1.2. The find half — the [Disciplined opportunity funnel](Strategy#disciplined-opportunity-funnel) pillar: watchlists, IV-rank-driven idea funnel, scanner-output persistence — stays deferred to keep the numbered milestones' scope honest.

Tracker: [#154](https://github.com/ssandy33/regress/issues/154) (Watchlist / Opportunities section). Currently icebox / unmilestoned — promote and split into UI shell + data plumbing when post-V1.4 planning starts.

Other unmilestoned candidates: alternative brokerage data sources (resilience for the Schwab API gate); push/email alerting beyond dashboard surfaces; tax-lot accounting if it ever becomes ask-driven.

---

## How this list is maintained

This page mirrors [GitHub Milestones](https://github.com/ssandy33/regress/milestones) and looks **forward only** — planned work. The **source of truth is the issue tracker**; if a milestone, priority, or issue scope changes there, this page is updated to match.

Delivered work is **not** recorded here — it lives in the [Changelog](Changelog), release by release. When a release ships, its detail moves to the Changelog and this page keeps only the "currently shipped" pointer at the top.

See [[Project-Overview]] for current state and positioning context.
