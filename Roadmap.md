# Roadmap

_Last updated: 2026-05-09_

_See also: [Strategy](Strategy) — longer-form vision and themes._

This page mirrors the active [GitHub Milestones](https://github.com/ssandy33/regress/milestones) for Regress. The plan below reflects the agreed sequencing through V1.0.

## Milestone summary

| Milestone | Goal | Issues |
|---|---|---|
| **V0.4 — Journal Reliability** | Close the loop on data integrity from the position-lifecycle work (#127–#137). Make the journal trustworthy before adding new features on top. | [#138](https://github.com/ssandy33/regress/issues/138) (P1) |
| **V0.6 — Decision Dashboard** | Evolve the dashboard from status overview into a trading decision tool. Next Actions, signal-rich cards, and a credibility layer. | [#146](https://github.com/ssandy33/regress/issues/146) (P0), [#147](https://github.com/ssandy33/regress/issues/147) (P0), [#148](https://github.com/ssandy33/regress/issues/148) (P1), [#149](https://github.com/ssandy33/regress/issues/149) (P1), [#150](https://github.com/ssandy33/regress/issues/150) (P1), [#151](https://github.com/ssandy33/regress/issues/151) (P1), [#152](https://github.com/ssandy33/regress/issues/152) (P0), [#153](https://github.com/ssandy33/regress/issues/153) (P2) |
| **V0.7 — Trade Sync & Analytics** | Make the journal stay current automatically and surface wheel-strategy performance. | [#74](https://github.com/ssandy33/regress/issues/74) (P1), [#52](https://github.com/ssandy33/regress/issues/52) (P1), [#78](https://github.com/ssandy33/regress/issues/78), [#125](https://github.com/ssandy33/regress/issues/125) (P0 ops blocker) |
| **V0.7.x — UX polish & PR review follow-ups** | Pay down PR-review debt without context-switching off main themes. Bundle of small (<1 day) items. | [#115](https://github.com/ssandy33/regress/issues/115) (P3), [#121](https://github.com/ssandy33/regress/issues/121) (P3), [#122](https://github.com/ssandy33/regress/issues/122) (P4), [#123](https://github.com/ssandy33/regress/issues/123) (P4), [#133](https://github.com/ssandy33/regress/issues/133) (P3), [#141](https://github.com/ssandy33/regress/issues/141), [#142](https://github.com/ssandy33/regress/issues/142), [#143](https://github.com/ssandy33/regress/issues/143), [#144](https://github.com/ssandy33/regress/issues/144), [#145](https://github.com/ssandy33/regress/issues/145) |
| **V0.8 — Security Hardening** | Production-ready security posture. | [#33](https://github.com/ssandy33/regress/issues/33) (P2), [#85](https://github.com/ssandy33/regress/issues/85) (P2) |
| **V1.0 — Production Polish & Docs** | Capstone release. Operator can deploy this from cold. | [#22](https://github.com/ssandy33/regress/issues/22), [#23](https://github.com/ssandy33/regress/issues/23), [#24](https://github.com/ssandy33/regress/issues/24), [#31](https://github.com/ssandy33/regress/issues/31), [#67](https://github.com/ssandy33/regress/issues/67), [#86](https://github.com/ssandy33/regress/issues/86) |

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

## V0.6 — Decision Dashboard

**Goal:** Evolve the dashboard from a status overview ("what is happening?") into a trading decision tool ("what should I do next?"). Adds a Next Actions section, a Data Readiness Banner credibility layer, signal-rich Upcoming Expirations / Open Legs / Positions cards, and an extended KPI row.

**Sequencing:** Follows V0.4. Internal dependency: backend foundation (#146) lands first; frontend issues (#147, #149, #150, #151, #152) consume the new payload fields.

- [#146](https://github.com/ssandy33/regress/issues/146) (P0) — Backend foundation: extend /api/dashboard with action engine, KPI extensions, and signal fields
- [#147](https://github.com/ssandy33/regress/issues/147) (P0) — Add Data Readiness Banner with severity-ranked, single-line page-level signal
- [#152](https://github.com/ssandy33/regress/issues/152) (P0) — Add Next Actions section with up to 5 prioritized action cards
- [#148](https://github.com/ssandy33/regress/issues/148) (P1) — Extend KPI row to 7 tiles — add largest_risk, premium_collected, realized_pl, largest_loser
- [#149](https://github.com/ssandy33/regress/issues/149) (P1) — Upgrade Upcoming Expirations card with earnings, premium-remaining, and suggested-window lines
- [#150](https://github.com/ssandy33/regress/issues/150) (P1) — Upgrade Open Option Legs card with %-captured, risk, and action columns
- [#151](https://github.com/ssandy33/regress/issues/151) (P1) — Upgrade Positions card to triage table with cost-basis dual-line, %P/L, status, and next-action columns
- [#153](https://github.com/ssandy33/regress/issues/153) (P2) — Refactor Recent Activity card with filter chips, ticker search, summary, and demoted placement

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

## V1.0 — Production Polish & Docs

**Goal:** Capstone release. Operator can deploy this from cold.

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
