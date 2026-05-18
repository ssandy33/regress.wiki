# Roadmap

_Last updated: 2026-05-18_

_See also: [Changelog](Changelog) — everything already delivered, release by release. [Strategy](Strategy) — longer-form vision, the [North Star](Strategy#north-star), and the five [product pillars](Strategy#product-pillars) this roadmap tags each release against._

> **This page looks forward only — planned work, not shipped work.** For what has already been delivered, see the **[Changelog](Changelog)**.

> **Currently shipped:** [**v1.0.2**](https://github.com/ssandy33/regress/releases/tag/v1.0.2) — 2026-05-18. The v1.0 line is the first release intended to run in production and is live. Full release history → [Changelog](Changelog).
>
> **Next up:** **v1.0.3 — Recovery Plan bug fixes** ([#207](https://github.com/ssandy33/regress/issues/207), [#237](https://github.com/ssandy33/regress/issues/237)) — two production defects on the recovery page. Then **v1.0.4 — Per-position sizing cap** ([#234](https://github.com/ssandy33/regress/issues/234)), then **V1.1 — OKR Scorecard**.

This page mirrors the active [GitHub Milestones](https://github.com/ssandy33/regress/milestones). The **source of truth is the issue tracker** — if a milestone, priority, or issue scope changes there, this page is updated to match. Treat any drift as a wiki bug, not a planning bug.

## Planned releases

Each release is tagged with the [product pillar](Strategy#product-pillars) it advances — the five durable strategy bets defined on the [Strategy](Strategy) page. The pillar answers *which part of the trader's cockpit this release makes real*.

| Release | Product pillar | Goal | Issues |
|---|---|---|---|
| **v1.0.3 — Recovery Plan bug fixes** | [Portfolio-aware decision cockpit](Strategy#portfolio-aware-decision-cockpit) | Point release on the 1.0 line. Two recovery-page defects found on production: the "Set target yield →" CTA dead-ends with no way to set a target yield, and the average-down path's months-to-breakeven projection was never implemented. Closes the [V1.0.3 milestone](https://github.com/ssandy33/regress/milestone/20). | [#207](https://github.com/ssandy33/regress/issues/207) (P1), [#237](https://github.com/ssandy33/regress/issues/237) (P2) |
| **v1.0.4 — Per-position sizing cap (% of capital)** | [Configurable trading system](Strategy#configurable-trading-system) | Point release on the 1.0 line. Replace the absolute-dollar per-position sizing cap with a percentage of total trading capital, resolved against the connected Schwab account's net-liquidation value. Closes the [V1.0.4 milestone](https://github.com/ssandy33/regress/milestone/22). | [#234](https://github.com/ssandy33/regress/issues/234) (P2) |
| **V1.1 — OKR Scorecard** | [Configurable trading system](Strategy#configurable-trading-system) · [Portfolio-aware cockpit](Strategy#portfolio-aware-decision-cockpit) | The period-scoped OKR layer on top of V1.0's rules: 6-KR dashboard scorecard above the KPI row, per-trade entry-rule compliance tagging (KR-5), plus the Recovery Plan AI narration layer. Per ADR-001, OKRs read rules — never the reverse. | [#159](https://github.com/ssandy33/regress/issues/159) (P0), [#160](https://github.com/ssandy33/regress/issues/160) (P1), [#181](https://github.com/ssandy33/regress/issues/181) (P1) |
| **V1.2 — Trade Sync & Analytics** | [Trade memory & cycle analytics](Strategy#trade-memory-and-cycle-analytics) | Make the journal stay current automatically and surface wheel-strategy performance. Independent of V1.0; ships after it. | [#161](https://github.com/ssandy33/regress/issues/161) (P0 cycle rollup), [#74](https://github.com/ssandy33/regress/issues/74) (P1, dual-scope: CSV primary / Schwab API stretch), [#52](https://github.com/ssandy33/regress/issues/52) (P1 per-trade) |
| **V1.3 — Platform: Observability & Architecture Docs** | Platform foundation _(not a product pillar)_ | The post-1.0 platform work that is *not* security: Prometheus + Grafana observability (Phase 3 of epic [#64](https://github.com/ssandy33/regress/issues/64)) and C4 architecture documentation. | [#67](https://github.com/ssandy33/regress/issues/67) (P2 observability), [#31](https://github.com/ssandy33/regress/issues/31) (P2 C4 diagrams) |
| **V1.4 — UX polish & PR review follow-ups** | Cross-cutting _(spans pillars)_ | Pay down PR-review debt without context-switching off main themes. Bundle of small (<1 day) items; runs in parallel as fill-in work. | [#115](https://github.com/ssandy33/regress/issues/115) (P3), [#121](https://github.com/ssandy33/regress/issues/121) (P3), [#133](https://github.com/ssandy33/regress/issues/133) (P3), [#86](https://github.com/ssandy33/regress/issues/86) (test backfill), + ~21 more |

_Shipped milestones through V1.0 (v1.0.0) — plus the v1.0.1 hotfix and the v1.0.2 point release — are recorded in the [Changelog](Changelog), not here._

## Sequencing

- Forward order: **v1.0.3 → v1.0.4 → V1.1 → V1.2 → V1.3 → V1.4**.
- **v1.0.3 and v1.0.4 are point releases on the 1.0 line.** v1.0.3 ([milestone V1.0.3](https://github.com/ssandy33/regress/milestone/20)) carries two production bug fixes (#207, #237) — release-carried fixes with no anchoring PRD. v1.0.4 ([milestone V1.0.4](https://github.com/ssandy33/regress/milestone/22)) is the per-position sizing-cap-% feature, anchored to PRD [#209](https://github.com/ssandy33/regress/discussions/209) (Trading Rules Layer) §R4. The bugs ship first — small and urgent — and the L-sized feature follows: version order is ship order. Per the [SDLC](SDLC) model, a release may carry PRD-less fixes; milestone-less releases are only PRD-less hotfixes (e.g. v1.0.1). 1.0.x point releases ship between the numbered minors without consuming a minor number.
- **V1.0 / V1.1 rules-vs-OKR seam.** Per [ADR-001](https://github.com/ssandy33/regress/discussions/210), the configurable layer splits along a rules/OKR seam: `rules_config` (always-on constraints) is the base, `okr_config` (period-scoped objectives) reads it — never the reverse. The Trading Rules Layer shipped in V1.0; the OKR Scorecard is V1.1. The milestones mirror that dependency.
- **V1.4 runs in parallel** as fill-in work between the main milestones — each item is small enough to slot in without blocking the primary track.
- **V1.2 depends on nothing in V1.1** — Trade Sync is independent of the OKR layer and is sequenced after it purely by priority. The original Schwab-API blocker ([#125](https://github.com/ssandy33/regress/issues/125)) was resolved in v0.5.7.1, so the auto-sync path of [#74](https://github.com/ssandy33/regress/issues/74) is unblocked.

---

## v1.0.3 — Recovery Plan bug fixes

**Product pillar:** [Portfolio-aware decision cockpit](Strategy#portfolio-aware-decision-cockpit) — the recovery paths are how the cockpit answers "what are the deterministic alternatives when a position is underwater?" Two of those answers are currently broken on production.

**Goal:** Fix two recovery-page defects the product owner found on production:

- **#207** — the "Set target yield →" CTA dead-ends; there is no way to set a target yield, so the Sell & redeploy path is permanently suppressed for every position. v1.0.3 adds a minimal stopgap target-yield input (the full OKR settings surface remains V1.1 work).
- **#237** — the average-down path's `months_to_breakeven` projection was never implemented (a design-time placeholder), so its best/expected/worst rows are always blank.

**Why a point release:** Two small, urgent, PRD-less bug fixes — release-carried fixes per the [SDLC](SDLC) model. Deliberately split from the L-sized sizing-cap feature (v1.0.4) so the bugs ship fast instead of waiting on it.

**Status:** Planned — next up on the 1.0 line; implementation not yet started.

- [#207](https://github.com/ssandy33/regress/issues/207) (P1) — Recovery Plan "Set target yield →" CTA dead-ends — no way to set a target yield
- [#237](https://github.com/ssandy33/regress/issues/237) (P2) — Average-down recovery path: months_to_breakeven always null — projection never implemented

---

## v1.0.4 — Per-position sizing cap as % of capital

**Product pillar:** [Configurable trading system](Strategy#configurable-trading-system) — `rules_config` is the durable representation of the trader's system; this sharpens the position-sizing rule from an absolute dollar amount into a capital percentage that scales with account size.

**Linked PRD:** [PRD — Trading Rules Layer](https://github.com/ssandy33/regress/discussions/209) §R4 · **ADR:** [ADR-001](https://github.com/ssandy33/regress/discussions/210)

**Goal:** Replace the per-position sizing cap from an absolute dollar amount (`PositionRules.sizing_cap_dollars`, default $5000) with a **percentage of total trading capital** (`sizing_cap_pct`). Total capital resolves against the connected Schwab account's net-liquidation value. An absolute dollar ceiling does not scale with account size; a percentage is the unit that actually expresses single-position concentration risk.

**Why a point release:** A scoped, single-issue change on the 1.0 line — a follow-on slice of V1.0's PRD (#209 §R4), distinct from the V1.1 OKR Scorecard work. It has its own [V1.0.4 milestone](https://github.com/ssandy33/regress/milestone/22) anchored to that PRD section, consistent with the V0.5.x point-release precedent.

**Status:** Planned — sequenced after v1.0.3. Issue filed, UI design spec and implementation plan complete; implementation not yet started. Single PR, backend-led; estimate L (8 pts). The Schwab account-value fetch reuses the existing `SchwabClient.get_accounts()` and `readonly` OAuth scope — no new scope, no re-auth.

**Migration note:** persisted `rules_config` rows store the old dollar cap. There is no honest dollar→percentage conversion without knowing account size at migration time, so the migration **drops the old value and defaults to 10%** — anyone who customized a dollar cap re-sets it as a percentage. This belongs in the release notes.

- [#234](https://github.com/ssandy33/regress/issues/234) (P2) — Trading Rules: per-position sizing cap as % of total capital (Schwab account value), replacing the absolute-dollar field

**Out of scope:** wiring up `max_ticker_concentration_pct` (still inert — separate work); the multi-Schwab-account capital selector (v1.0.4 is single-account); broker execution or any write to the Schwab account (read-only balance fetch only).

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
