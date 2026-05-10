# Roadmap

_Last updated: 2026-05-10_

_See also: [Strategy](Strategy) — longer-form vision, the V1.0 [North Star](Strategy#north-star--regress-10), and the [Pillar → Milestone Mapping](Strategy#pillar--milestone-mapping)._

This page mirrors the active [GitHub Milestones](https://github.com/ssandy33/regress/milestones) for Regress. The plan below reflects the agreed sequencing through V1.0.

## Milestone summary

| Milestone | Goal | Issues |
|---|---|---|
| **V0.4 — Journal Reliability** | Close the loop on data integrity from the position-lifecycle work (#127–#137). Make the journal trustworthy before adding new features on top. | [#138](https://github.com/ssandy33/regress/issues/138) (P1) |
| **V0.6 — Decision Dashboard + Trading OKRs** | Evolve the dashboard from status overview into a trading operating system. Decision dashboard refactor plus a configurable trading-OKR layer (scorecard, KR exceptions in Next Actions, rule-compliance signals). | [#146](https://github.com/ssandy33/regress/issues/146) (P0), [#147](https://github.com/ssandy33/regress/issues/147) (P0), [#148](https://github.com/ssandy33/regress/issues/148) (P1), [#149](https://github.com/ssandy33/regress/issues/149) (P1), [#150](https://github.com/ssandy33/regress/issues/150) (P1), [#151](https://github.com/ssandy33/regress/issues/151) (P1), [#152](https://github.com/ssandy33/regress/issues/152) (P0), [#153](https://github.com/ssandy33/regress/issues/153) (P2), [#156](https://github.com/ssandy33/regress/issues/156) (P0), [#157](https://github.com/ssandy33/regress/issues/157) (P0), [#158](https://github.com/ssandy33/regress/issues/158) (P1), [#159](https://github.com/ssandy33/regress/issues/159) (P0), [#160](https://github.com/ssandy33/regress/issues/160) (P1) |
| **V0.7 — Trade Sync & Analytics** | Make the journal stay current automatically and surface wheel-strategy performance. Pillar 3 (cycle-level performance tracking) lands here. | [#161](https://github.com/ssandy33/regress/issues/161) (P0 cycle rollup), [#74](https://github.com/ssandy33/regress/issues/74) (P1, dual-scope: CSV primary / Schwab API stretch), [#52](https://github.com/ssandy33/regress/issues/52) (P1 per-trade), [#125](https://github.com/ssandy33/regress/issues/125) (P0 ops blocker, gates Schwab API path only) |
| **V0.7.x — UX polish & PR review follow-ups** | Pay down PR-review debt without context-switching off main themes. Bundle of small (<1 day) items. | [#115](https://github.com/ssandy33/regress/issues/115) (P3), [#121](https://github.com/ssandy33/regress/issues/121) (P3), [#122](https://github.com/ssandy33/regress/issues/122) (P4), [#123](https://github.com/ssandy33/regress/issues/123) (P4), [#133](https://github.com/ssandy33/regress/issues/133) (P3), [#144](https://github.com/ssandy33/regress/issues/144), [#145](https://github.com/ssandy33/regress/issues/145), [#86](https://github.com/ssandy33/regress/issues/86) (test backfill) |
| **V0.8 — Security Hardening** | Production-ready security posture and ops observability. | [#33](https://github.com/ssandy33/regress/issues/33) (P2), [#85](https://github.com/ssandy33/regress/issues/85) (P2), [#67](https://github.com/ssandy33/regress/issues/67) (P2 ops, scoped to /metrics) |
| **V1.0 — Capstone: cockpit completion + ship-ready** | [North Star](Strategy#north-star--regress-10): a personal wheel-strategy cockpit. Capstone — manage/learn pillars complete, docs and deployment ready for cold-start. Find pillar [deferred to v1.1+](#beyond-v10--v11). | [#22](https://github.com/ssandy33/regress/issues/22), [#23](https://github.com/ssandy33/regress/issues/23), [#24](https://github.com/ssandy33/regress/issues/24), [#31](https://github.com/ssandy33/regress/issues/31) |

## Sequencing

- Order: **V0.4 → V0.6 → V0.7 → V0.8 → V1.0**.
- **V0.7.x** runs in parallel as fill-in work between the main milestones — each item is small enough to slot in without blocking the primary track.
- **V0.5 is intentionally skipped.** The v0.5.x semver line (v0.5.0 – v0.5.3) shipped the V0.4 — Journal Reliability work plus parallel V0.7.x polish, before the milestone-to-semver alignment policy was adopted. Going forward, semver minors are aligned to milestone numbers — see [Changelog](Changelog) for the v0.5.x history.
- [#125](https://github.com/ssandy33/regress/issues/125) must resolve before [#74](https://github.com/ssandy33/regress/issues/74) can be implemented. The Schwab Trader API permission scope is a silent blocker for any auto-sync work — without that, transactions return empty regardless of how the sync is built.

---

## V0.4 — Journal Reliability

**Goal:** Close the loop on data integrity from the position-lifecycle work (#127–#137). Make the journal trustworthy before adding new features on top.

**Sequencing:** First milestone. Blocks V0.6 because the dashboard refactor relies on a journal that reports correct positions, legs, and basis numbers.

- [#138](https://github.com/ssandy33/regress/issues/138) (P1) — recompute_position_state: synthetic closed_at blocks later real resolution from overwriting

---

## V0.6 — Decision Dashboard + Trading OKRs

**Linked PRD:** [`.claude/prds/v06-decision-dashboard-okrs.md`](https://github.com/ssandy33/regress/blob/main/.claude/prds/v06-decision-dashboard-okrs.md)

**Goal:** Turn the dashboard into a **trading operating system** that tracks progress toward user-defined trading goals and surfaces the next best actions. Combines the original Decision Dashboard refactor (Next Actions, Data Readiness Banner, signal-rich cards, extended KPI row) with a new configurable **trading-OKR layer**: monthly premium income, capital deployment, ticker concentration, loss review, entry-rule compliance, and management discipline — each with on-track / at-risk / off-track status and exception-driven Next Actions.

**Why this combination:** The Decision Dashboard answers "what is happening?" The OKR layer answers "is my system working?" Without OKRs, Regress is a passive journal; with them, it becomes a rules-enforcement tool that supports the core trading objective — *"a consistent, rules-based wheel trading process that generates income without taking oversized single-stock risk."*

**Sequencing:** Follows V0.4. Internal dependency chain:
1. Backend foundations land first — `#146` (action engine + signal fields) and `#156` (OKR config persistence).
2. `#157` (OKR computation engine) consumes #156 and extends #146's action ranking.
3. Frontend OKR work — `#159` (Scorecard) and `#158` (Settings page) — consumes #157.
4. Existing dashboard frontend issues (`#147`, `#148`, `#149`, `#150`, `#151`, `#152`, `#153`) extend with OKR-derived fields per their attached extension comments.
5. `#160` (per-trade entry-rule compliance) lights up KR-5; can ship in parallel and KR-5 reads `unknown` until then.

### User stories (summary, see PRD §4)

- **Define monthly premium target** to see if the wheel strategy is producing enough income.
- **Define risk limits** (deployment band, concentration cap, loss-review threshold) so the dashboard can flag concentration and drawdown problems.
- **Define option-entry rules** (DTE, delta, monthly return, earnings buffer) so Regress can measure rule compliance.
- **See Next Actions tied to missed or at-risk KRs** — exceptions become exhibits.
- **See Recent Activity tied to OKR impact** — close the cause-and-effect loop.

### Acceptance criteria (summary, full list in PRD §8)

1. User configures default trading OKR settings.
2. Dashboard shows an OKR scorecard with each KR's status (on / at-risk / off track).
3. Progress against monthly premium target is visible.
4. Capital deployment is shown against the configured band.
5. Ticker concentration breaches are flagged.
6. Positions below the loss-review threshold are flagged.
7. Open option legs requiring review (profit / DTE / expiration / assignment) are flagged.
8. Next Actions are generated from OKR exceptions and link to the right page.
9. Recent Activity shows or plans to show OKR impact.
10. Empty states explain what data is needed before OKRs can compute.
11. Thresholds are configurable, not hardcoded — persisted in `app_settings`.

### Out of scope (V0.6)

Broker trade execution; fully automated trading; predictive AI buy/sell recommendations; multi-user/team OKRs; complex portfolio optimization; tax-lot or wash-sale accounting; live options chain integration (carries from existing V0.6 scope — profit-target stays `—`).

### Issues

**Foundation (P0)**
- [#146](https://github.com/ssandy33/regress/issues/146) (P0) — Backend foundation: extend `/api/dashboard` with action engine, KPI extensions, and signal fields *(extended to feed OKR exceptions into the action ranking)*
- [#156](https://github.com/ssandy33/regress/issues/156) (P0) — OKR config persistence + CRUD API (`app_settings` JSON blob)
- [#157](https://github.com/ssandy33/regress/issues/157) (P0) — OKR computation engine + `/api/dashboard.okrs` payload + action-engine integration

**Scorecard + readiness (P0)**
- [#147](https://github.com/ssandy33/regress/issues/147) (P0) — Data Readiness Banner: severity-ranked, single-line page-level signal
- [#152](https://github.com/ssandy33/regress/issues/152) (P0) — Next Actions section with up to 5 prioritized action cards *(extended to render OKR-derived action cards)*
- [#159](https://github.com/ssandy33/regress/issues/159) (P0) — OKR Scorecard section above KPI row — 6 KR tiles with status pills

**Per-section enrichment (P1)**
- [#148](https://github.com/ssandy33/regress/issues/148) (P1) — Extend KPI row to 7 tiles *(extended with `Premium vs target` tile when configured)*
- [#149](https://github.com/ssandy33/regress/issues/149) (P1) — Upgrade Upcoming Expirations card *(extended with management-trigger inline badges)*
- [#150](https://github.com/ssandy33/regress/issues/150) (P1) — Upgrade Open Option Legs card *(extended with rule-status + management-review badges)*
- [#151](https://github.com/ssandy33/regress/issues/151) (P1) — Upgrade Positions card to triage table *(extended with concentration % and KR-3/KR-4 row flags)*
- [#158](https://github.com/ssandy33/regress/issues/158) (P1) — Frontend OKR Settings page — configure all trading-OKR thresholds
- [#160](https://github.com/ssandy33/regress/issues/160) (P1) — Per-trade entry-rule compliance tagging (powers KR-5)

**Polish (P2)**
- [#153](https://github.com/ssandy33/regress/issues/153) (P2) — Refactor Recent Activity card *(extended with OKR-impact one-liner per event)*

**Backlog tracker (not in V0.6):** [#154](https://github.com/ssandy33/regress/issues/154) — Watchlist / Opportunities section, deferred until IV rank, persisted scanner output, and per-ticker regression signals exist.

---

## V0.7 — Trade Sync & Analytics

**Goal:** Make the journal stay current automatically and surface wheel-strategy performance.

**Sequencing:** Follows V0.6. Internal blocker: [#125](https://github.com/ssandy33/regress/issues/125) must land before [#74](https://github.com/ssandy33/regress/issues/74).

- [#125](https://github.com/ssandy33/regress/issues/125) (P0 ops blocker) — Schwab Trader API returns 0 transactions despite real account activity — likely app-permission scope issue
- [#74](https://github.com/ssandy33/regress/issues/74) (P1) — Add automatic background sync for Schwab transactions
- [#52](https://github.com/ssandy33/regress/issues/52) (P1) — Win/Loss Tracking — Measure Strategy Performance by Trade
- [#78](https://github.com/ssandy33/regress/issues/78) — Improve navigation UX by implementing sidebar layout

---

## V0.7.x — UX polish & PR review follow-ups

**Goal:** Pay down PR-review debt without context-switching off main themes. Bundle of small (<1 day) items.

**Sequencing:** Runs in parallel with V0.4/V0.6/V0.7/V0.8 as fill-in work.

- [#115](https://github.com/ssandy33/regress/issues/115) (P3) — Consolidate inline Card/StatCard/StatusPill/EmptyState usages into shared components
- [#121](https://github.com/ssandy33/regress/issues/121) (P3) — Schwab import: "Look back 365 days" button stays visible after a second empty preview
- [#122](https://github.com/ssandy33/regress/issues/122) (P4) — Promote db_session fixture in test_schwab_import.py to conftest.py
- [#123](https://github.com/ssandy33/regress/issues/123) (P4) — Skipped manual Schwab import e2e test has empty body — flipping .skip would silently pass
- [#133](https://github.com/ssandy33/regress/issues/133) (P3) — Dashboard notional ~$24 off vs Schwab market value — investigate post-reconciliation
- [#141](https://github.com/ssandy33/regress/issues/141) — Async / background-job reconciliation for large journals
- [#142](https://github.com/ssandy33/regress/issues/142) — Per-position selective reconcile
- [#143](https://github.com/ssandy33/regress/issues/143) — Audit log of reconcile runs
- [#144](https://github.com/ssandy33/regress/issues/144) — Per-trade detail in Reconcile preview
- [#145](https://github.com/ssandy33/regress/issues/145) — PR #140 follow-up nits: flicker, no-op commit, loose e2e selector, errors UX gap

---

## V0.8 — Security Hardening

**Goal:** Production-ready security posture.

**Sequencing:** Follows V0.7. Hardens the surface area before the docs/ops capstone in V1.0.

- [#33](https://github.com/ssandy33/regress/issues/33) (P2) — Implement nonce-based CSP instead of unsafe-inline for script-src
- [#85](https://github.com/ssandy33/regress/issues/85) (P2) — Add tests for config credential retrieval and main.py security checks

---

## V1.0 — Capstone: cockpit completion + ship-ready

**Goal:** Hit the [North Star](Strategy#north-star--regress-10) for the manage/learn half of the verb triplet: "Regress 1.0 is a personal wheel-strategy cockpit that helps me consistently find, manage, and learn from trades using configurable rules, portfolio-aware alerts, and cycle-level performance tracking." Find pillar is [deferred to v1.1+](#beyond-v10--v11). Wrap up docs and deployment so an operator can deploy this from cold.

**Sequencing:** Final milestone. Pulls together docs and deployment requirements after V0.6, V0.7, and V0.8 land. Test backfill (#86) and full Prometheus/Grafana observability (#67) moved out — see V0.7.x and V0.8 respectively.

**Sequencing:** Final milestone. Pulls together docs, observability, and deployment requirements.

- [#22](https://github.com/ssandy33/regress/issues/22) — Document DB file permissions and service account requirements
- [#23](https://github.com/ssandy33/regress/issues/23) — Document non-root user requirement for production deployment
- [#24](https://github.com/ssandy33/regress/issues/24) — Document reverse proxy as a security requirement
- [#31](https://github.com/ssandy33/regress/issues/31) — Add C4 architecture diagrams
- [#67](https://github.com/ssandy33/regress/issues/67) — Add Prometheus + Grafana for metrics and alerting
- [#86](https://github.com/ssandy33/regress/issues/86) — Add tests for Zillow/FRED data fetcher paths and /help page E2E

---

## How this list is maintained

This page mirrors [GitHub Milestones](https://github.com/ssandy33/regress/milestones). The **source of truth is the issue tracker** — if a milestone, priority, or issue scope changes there, this page is updated to match. Treat any drift between this page and GitHub as a wiki bug, not a planning bug.

See [[Project-Overview]] for current state and positioning context.

---

## Beyond V1.0 — v1.1+

**Find pillar (deferred from V1.0).** The North Star verb triplet is **find / manage / learn**. V1.0 ships the manage/learn cockpit (configurable rules + portfolio-aware alerts + cycle-level performance). The find half — watchlists, IV-rank-driven idea funnel, scanner-output persistence — slips to v1.1+ to keep V1.0 scope honest.

Tracker: [#154](https://github.com/ssandy33/regress/issues/154) (Watchlist / Opportunities section). Currently icebox / unmilestoned — promote and split into UI shell + data plumbing when v1.1 planning starts.

Other v1.1+ candidates that fall out of the audit: alternative brokerage data sources (resilience for the Schwab API gate); push/email alerting beyond dashboard surfaces; tax-lot accounting if it ever becomes ask-driven.
