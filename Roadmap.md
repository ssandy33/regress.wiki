# Roadmap

_Last updated: 2026-05-16_

_See also: [Strategy](Strategy) — longer-form vision, the V1.0 [North Star](Strategy#north-star--regress-10), and the [Pillar → Milestone Mapping](Strategy#pillar--milestone-mapping)._

> **Currently shipped:** [**v0.5.8**](https://github.com/ssandy33/regress/releases/tag/v0.5.8) — 2026-05-16 · closes the **V0.5.8** milestone (Recovery Plan engine — deterministic 4-path comparison + rules-based recommendation for underwater positions) · [Full changelog](Changelog)
>
> **Next up:** **V0.6 — OKR Foundation + Scorecard** ([#156](https://github.com/ssandy33/regress/issues/156), [#157](https://github.com/ssandy33/regress/issues/157), [#158](https://github.com/ssandy33/regress/issues/158), [#159](https://github.com/ssandy33/regress/issues/159), [#160](https://github.com/ssandy33/regress/issues/160), [#181](https://github.com/ssandy33/regress/issues/181)) — configurable trading-OKR layer plus the Recovery Plan AI narration layer on top of V0.5.8's deterministic engine.

This page mirrors the active [GitHub Milestones](https://github.com/ssandy33/regress/milestones) for Regress. The plan below reflects the agreed sequencing through V1.0.

## Milestone summary

> ✅ shipped · 🔵 in progress · (no marker) future

| Milestone | Goal | Issues |
|---|---|---|
| **V0.4 — Journal Reliability** | Close the loop on data integrity from the position-lifecycle work (#127–#137). Make the journal trustworthy before adding new features on top. | [#138](https://github.com/ssandy33/regress/issues/138) (P1) |
| ✅ **V0.5.4 — Decision Dashboard** | Upgrade the dashboard to answer "what should I do next?" — backend action engine, 7-tile KPI row, upgraded Positions/Legs/Expirations cards, Next Actions section, and Data Readiness Banner. | [#146](https://github.com/ssandy33/regress/issues/146) (P0), [#147](https://github.com/ssandy33/regress/issues/147) (P0), [#148](https://github.com/ssandy33/regress/issues/148) (P1), [#149](https://github.com/ssandy33/regress/issues/149) (P1), [#150](https://github.com/ssandy33/regress/issues/150) (P1), [#151](https://github.com/ssandy33/regress/issues/151) (P1), [#152](https://github.com/ssandy33/regress/issues/152) (P0), [#153](https://github.com/ssandy33/regress/issues/153) (P2) |
| ✅ **V0.5.5 — Options Scanner URL pre-fill** (shipped) | Scanner pre-fills ticker/strategy/sharesHeld/costBasis from URL query params; `position.cc_candidate` Next Actions CTAs now carry context. Retroactively tagged from commit `46fb675`. | [#179](https://github.com/ssandy33/regress/issues/179) |
| ✅ **V0.5.6 — Cost basis accuracy** (shipped) | `broker_cost_basis` matches Schwab/IRS basis on assigned positions (net assignment premium); Schwab import preserves gross premium. | [#183](https://github.com/ssandy33/regress/issues/183) (P1), [#184](https://github.com/ssandy33/regress/issues/184) (P2) |
| ✅ **V0.5.6.1 — Cost basis pre-fill hotfix** (shipped) | Action engine emits per-share cost basis to the scanner (was: total basis, broke 10% rule on every realistic strike). | [#186](https://github.com/ssandy33/regress/issues/186) |
| ✅ **V0.5.6.2 — Cost basis rounding hotfix** (shipped) | Per-share `cost_basis` URL param no longer leaks IEEE 754 float noise — rounded to 4 decimals. | [#188](https://github.com/ssandy33/regress/issues/188) |
| ✅ **V0.5.6.3 — Dev tooling: Storybook + design artifacts** (shipped) | Dev-only release: Storybook 10 infrastructure + Phase 1.5 design spec & 17 mocks for V0.5.7 scanner education. No end-user behavior change. | [#196](https://github.com/ssandy33/regress/issues/196) |
| ✅ **V0.5.7 — Options Scanner education layer** (shipped) | Phase A: turn the Scanner results table into a learning surface — strategy primer, column tooltips, per-row trade explanation, backend rejected-reason mapper. | [#190](https://github.com/ssandy33/regress/issues/190) |
| ✅ **V0.5.7.1 — Schwab OAuth scope=readonly hotfix** (shipped) | Restores Schwab `/transactions` import after week-long P0 outage. Adds `scope=readonly` to authorize URL so newly-minted tokens carry transaction-read. Existing users must re-authorize. | [#125](https://github.com/ssandy33/regress/issues/125) (P0) |
| ✅ **V0.5.8 — Recovery Plan engine** (shipped) | Deterministic recovery-plan engine for underwater positions (no AI). 4-path comparison (sell & redeploy, wheel covered calls, average down, hold & monitor) plus a rules-based "best fit" recommendation. | [#182](https://github.com/ssandy33/regress/issues/182) |
| **V0.6 — OKR Foundation + Scorecard** | Configurable trading-OKR layer: OKR config persistence, computation engine, Settings page, 6-KR scorecard tiles above the KPI row, plus the Recovery Plan AI narration layer. Requires V0.5.4 dashboard foundation. | [#156](https://github.com/ssandy33/regress/issues/156) (P0), [#157](https://github.com/ssandy33/regress/issues/157) (P0), [#158](https://github.com/ssandy33/regress/issues/158) (P1), [#159](https://github.com/ssandy33/regress/issues/159) (P0), [#160](https://github.com/ssandy33/regress/issues/160) (P1), [#181](https://github.com/ssandy33/regress/issues/181) |
| **V0.7 — Trade Sync & Analytics** | Make the journal stay current automatically and surface wheel-strategy performance. Pillar 3 (cycle-level performance tracking) lands here. | [#161](https://github.com/ssandy33/regress/issues/161) (P0 cycle rollup), [#74](https://github.com/ssandy33/regress/issues/74) (P1, dual-scope: CSV primary / Schwab API stretch), [#52](https://github.com/ssandy33/regress/issues/52) (P1 per-trade) · _Note: the original [#125](https://github.com/ssandy33/regress/issues/125) ops blocker was resolved in v0.5.7.1 and the Schwab API path is now unblocked._ |
| **V0.7.x — UX polish & PR review follow-ups** | Pay down PR-review debt without context-switching off main themes. Bundle of small (<1 day) items. | [#115](https://github.com/ssandy33/regress/issues/115) (P3), [#121](https://github.com/ssandy33/regress/issues/121) (P3), [#122](https://github.com/ssandy33/regress/issues/122) (P4), [#123](https://github.com/ssandy33/regress/issues/123) (P4), [#133](https://github.com/ssandy33/regress/issues/133) (P3), [#144](https://github.com/ssandy33/regress/issues/144), [#145](https://github.com/ssandy33/regress/issues/145), [#86](https://github.com/ssandy33/regress/issues/86) (test backfill) |
| **V0.8 — Security Hardening** | Production-ready security posture and ops observability. | [#33](https://github.com/ssandy33/regress/issues/33) (P2), [#85](https://github.com/ssandy33/regress/issues/85) (P2), [#67](https://github.com/ssandy33/regress/issues/67) (P2 ops, scoped to /metrics) |
| **V1.0 — Capstone: cockpit completion + ship-ready** | [North Star](Strategy#north-star--regress-10): a personal wheel-strategy cockpit. Capstone — manage/learn pillars complete, docs and deployment ready for cold-start. Find pillar [deferred to v1.1+](#beyond-v10--v11). | [#22](https://github.com/ssandy33/regress/issues/22), [#23](https://github.com/ssandy33/regress/issues/23), [#24](https://github.com/ssandy33/regress/issues/24), [#31](https://github.com/ssandy33/regress/issues/31) |

## Sequencing

- Order: **V0.4 → V0.5.4 → V0.5.5 → V0.5.6 → V0.5.6.1 → V0.5.6.2 → V0.5.6.3 → V0.5.7 → V0.5.7.1 → V0.5.7.2 → V0.5.8 → V0.6 → V0.7 → V0.8 → V1.0**. (Shipped through **V0.5.8**.)
- **V0.7.x** runs in parallel as fill-in work between the main milestones — each item is small enough to slot in without blocking the primary track.
- **V0.5.4 split from V0.6.** The original "V0.6 — Decision Dashboard + Trading OKRs" milestone was split so the dashboard foundation can ship first as V0.5.4. The OKR layer (V0.6) consumes the V0.5.4 dashboard surfaces — Next Actions, Positions triage table, KPI row — rather than building them in parallel.
- **V0.5.0 – V0.5.3 are intentionally skipped.** That semver line shipped the V0.4 — Journal Reliability work plus parallel V0.7.x polish, before the milestone-to-semver alignment policy was adopted. V0.5.4 picks up the alignment going forward — see [Changelog](Changelog) for the v0.5.x history.
- **V0.5.5 was retroactively tagged** from commit `46fb675` after the fact — the work shipped to main as part of PR #180 but wasn't tagged at the time. The tag was created later to keep the release history accurate before v0.5.6 cut.
- ~~**V0.5.8 is gated on user design decisions.** The Recovery Plan engine design spec is written, but five forks (severity bands, premium-blended cost-basis rule, breakeven assumptions, output cardinality, prior-loss treatment) need user calls before implementation can begin. V0.5.7 shipped independently in the meantime.~~ **Resolved** — the five design forks were settled and V0.5.8 shipped 2026-05-16 (PR [#206](https://github.com/ssandy33/regress/pull/206)).
- ~~[#125](https://github.com/ssandy33/regress/issues/125) must resolve before [#74](https://github.com/ssandy33/regress/issues/74) can be implemented. The Schwab Trader API permission scope is a silent blocker for any auto-sync work — without that, transactions return empty regardless of how the sync is built.~~ **Resolved in v0.5.7.1** (PR [#203](https://github.com/ssandy33/regress/pull/203)) — Schwab `/transactions` import is restored; the Schwab API path of [#74](https://github.com/ssandy33/regress/issues/74) is now unblocked.

---

## V0.4 — Journal Reliability

**Goal:** Close the loop on data integrity from the position-lifecycle work (#127–#137). Make the journal trustworthy before adding new features on top.

**Sequencing:** First milestone. Blocks V0.6 because the dashboard refactor relies on a journal that reports correct positions, legs, and basis numbers.

- [#138](https://github.com/ssandy33/regress/issues/138) (P1) — recompute_position_state: synthetic closed_at blocks later real resolution from overwriting

---

## V0.5.4 — Decision Dashboard

**Linked PRD:** [`.claude/prds/v06-decision-dashboard-okrs.md`](https://github.com/ssandy33/regress/blob/main/.claude/prds/v06-decision-dashboard-okrs.md) (dashboard half; OKR half lands in V0.6)

**Goal:** Upgrade the dashboard from a status overview into a tool that answers *"what should I do next?"* — backend action engine, 7-tile KPI row, upgraded Positions/Legs/Expirations cards, a prioritized Next Actions section, and a Data Readiness Banner. This is the foundation the V0.6 OKR scorecard sits on top of.

**Why first:** The OKR layer (V0.6) consumes Next Actions, the Positions triage table, and the extended KPI row. Shipping the dashboard surfaces independently de-risks V0.6 and gets decision-support value to the journal sooner — even without OKRs configured.

**Sequencing:** Follows V0.4. Internal dependency chain:
1. Backend lands first — `#146` (action engine + signal fields). Unblocks all frontend cards.
2. Page-level signal — `#147` (Data Readiness Banner) and `#152` (Next Actions section) consume #146.
3. Per-section enrichment — `#148` KPI row, `#149` Expirations, `#150` Legs, `#151` Positions triage table — consume #146's signal fields.
4. `#153` (Recent Activity refactor) is polish and can ship last.

### Issues

**Foundation (P0)**
- [#146](https://github.com/ssandy33/regress/issues/146) (P0) — Backend foundation: extend `/api/dashboard` with action engine, KPI extensions, and signal fields

**Page-level signal (P0)**
- [#147](https://github.com/ssandy33/regress/issues/147) (P0) — Data Readiness Banner: severity-ranked, single-line page-level signal
- [#152](https://github.com/ssandy33/regress/issues/152) (P0) — Next Actions section with up to 5 prioritized action cards

**Per-section enrichment (P1)**
- [#148](https://github.com/ssandy33/regress/issues/148) (P1) — Extend KPI row to 7 tiles — add largest_risk, premium_collected, realized_pl, largest_loser
- [#149](https://github.com/ssandy33/regress/issues/149) (P1) — Upgrade Upcoming Expirations card with earnings, premium-remaining, and suggested-window lines
- [#150](https://github.com/ssandy33/regress/issues/150) (P1) — Upgrade Open Option Legs card with %-captured, risk, and action columns
- [#151](https://github.com/ssandy33/regress/issues/151) (P1) — Upgrade Positions card to triage table with cost-basis dual-line, %P/L, status, and next-action columns

**Polish (P2)**
- [#153](https://github.com/ssandy33/regress/issues/153) (P2) — Refactor Recent Activity card with filter chips, ticker search, summary, and demoted placement

---

## V0.5.5 — Options Scanner URL pre-fill *(shipped)*

**Status:** Shipped 2026-05-13 — see [Changelog](Changelog#055--2026-05-13--options-scanner-url-pre-fill).

**Note:** Retroactively tagged from commit `46fb675` (merge of PR #180). The work shipped to main but was not tagged at the time; the tag was created later to keep the release line continuous before v0.5.6.

- [#179](https://github.com/ssandy33/regress/issues/179) — Options Scanner pre-fills `ticker` / `strategy` / `sharesHeld` / `costBasis` from URL query params. `position.cc_candidate` Next Actions CTAs now carry context into the scanner.

---

## V0.5.6 — Cost basis accuracy *(shipped)*

**Status:** Shipped 2026-05-13 — see [Changelog](Changelog#056--2026-05-13--cost-basis-accuracy).

- [#183](https://github.com/ssandy33/regress/issues/183) (P1) — `broker_cost_basis` matches Schwab/IRS basis on assigned positions (net assignment premium subtracted).
- [#184](https://github.com/ssandy33/regress/issues/184) (P2) — Schwab import preserves gross premium (prefers `transferItem.price`; gross-ups netAmount fallback).

Operator action: run Settings → Reconcile journal → Apply to retroactively correct existing assigned-from-put positions; re-import Schwab for full precision.

---

## V0.5.6.1 — Cost basis pre-fill hotfix *(shipped)*

**Status:** Shipped 2026-05-13 — see [Changelog](Changelog#0561--2026-05-13--cost-basis-pre-fill-hotfix).

- [#186](https://github.com/ssandy33/regress/issues/186) — Action engine emits per-share cost basis to the scanner. Pre-fix the CTA sent total basis, which the scanner's 10% rule rejected as a per-share floor on every realistic strike.

No data migration required — forward-compat hotfix.

---

## V0.5.6.2 — Cost basis rounding hotfix *(shipped)*

**Status:** Shipped 2026-05-13 — see [Changelog](Changelog#0562--2026-05-13--cost-basis-rounding-hotfix).

- [#188](https://github.com/ssandy33/regress/issues/188) — Per-share `cost_basis` URL param rounded to 4 decimals before stringifying, eliminating IEEE 754 float noise (e.g. `13.206600000000002` → `13.2066`).

No data migration required — forward-compat hotfix.

---

## V0.5.6.3 — Dev tooling: Storybook + design artifacts *(shipped)*

**Status:** Shipped 2026-05-13 — see [Changelog](Changelog#0563--2026-05-13--dev-tooling-storybook--design-artifacts).

**Dev-only release.** No end-user behavior changed. Tagged to mark the Storybook infrastructure and Phase 1.5 design artifacts that landed after v0.5.6.2.

- [#196](https://github.com/ssandy33/regress/issues/196) — Storybook 10 infrastructure for the designer agent. `npm run storybook` on port 6006, dark-mode toolbar toggle, colocated `*.stories.jsx` pattern, one validating story (`StatCard`).
- PR [#199](https://github.com/ssandy33/regress/pull/199) (refs [#190](https://github.com/ssandy33/regress/issues/190)) — Design artifacts for V0.5.7 scanner education: canonical design spec at `frontend/design-specs/scanner-education-v0.5.7.md` plus 17 Storybook variants across 4 placeholder components for strategy primer, column tooltips, per-row expansion, and humanized rejected strikes. [#190](https://github.com/ssandy33/regress/issues/190) remains open in V0.5.7 awaiting implementation.

No data migration, no new env vars, no production behavior change.

---

## V0.5.7 — Options Scanner education layer *(shipped)*

**Status:** Shipped 2026-05-14 — see [Changelog](Changelog#057--2026-05-14--options-scanner-education-layer).

Phase A turned the Scanner results table into a learning surface — strategy primer (collapsible per-strategy), 9-column tooltip glossary, expandable strike row with plain-English commitment/breakeven/outcome panel, and a backend rejected-reason mapper feeding a humanized rejected-strikes drawer.

- [#190](https://github.com/ssandy33/regress/issues/190) — Options Scanner: turn results table into a learning surface (Phase A)

No data migration. New localStorage keys (`scanner-primer-collapsed-cc`, `scanner-primer-collapsed-csp`) are harmless if absent.

---

## V0.5.7.1 — Schwab OAuth scope=readonly hotfix *(shipped)*

**Status:** Shipped 2026-05-14 — see [Changelog](Changelog#0571--2026-05-14--schwab-oauth-scopereadonly-hotfix).

Hotfix on top of v0.5.7 closing the week-long P0 outage where Schwab's `/trader/v1/accounts/{hash}/transactions` returned `200 OK` with `[]` for accounts with verified trade activity. Root cause was the missing `scope` parameter on our OAuth authorize URL — Schwab silently downgraded the token's access tier so transaction reads returned empty. Adding `scope=readonly` to both the CLI authorize flow and the Settings UI flow restores transaction import for newly-minted tokens.

- ✅ [#125](https://github.com/ssandy33/regress/issues/125) (P0) — Schwab Trader API returned 0 transactions despite real account activity.

**Migration required:** Existing Schwab-connected users must re-authorize once (Settings → Schwab) so the new token carries the `readonly` scope. Pre-existing tokens continue returning empty.

This also unblocks the Schwab API path of [#74](https://github.com/ssandy33/regress/issues/74) in **V0.7 — Trade Sync & Analytics**.

---

## V0.5.7.2 — Schwab token-expiring threshold fix *(shipped)*

**Status:** Shipped 2026-05-14 — see [Changelog](Changelog#0572--2026-05-14--schwab-token-expiring-threshold-fix).

Patch on top of v0.5.7.1 fixing a P2 false-positive on the Decision Dashboard surfaced live by the v0.5.7.1 deploy. Both `TOKEN_EXPIRING_DAYS` constants (backend action engine + frontend banner) were set to **7 days** — equal to the Schwab refresh-token lifetime — so the yellow Data Readiness banner and the P1 "Renew Schwab token" Next Action card fired immediately after every Schwab re-auth and never cleared. Lowered both constants to **2 days**, matching the existing 48-hour log threshold in `schwab_auth._refresh_tokens`. Backend threshold check moved from `delta.days > N` to `delta.total_seconds() > N * 86400` to avoid floor-truncation at the boundary.

- ✅ [#204](https://github.com/ssandy33/regress/issues/204) (P2) — Schwab token-expiring warning fires immediately after re-auth (threshold = token lifetime).

No migration required, no new env vars. Banner goes silent for all users on deploy; only re-appears within 48 hours of actual token expiry.

---

## V0.5.8 — Recovery Plan engine *(shipped)*

**Status:** Shipped 2026-05-16 — see [Changelog](Changelog#058--2026-05-16--recovery-plan-engine).

Deterministic recovery-plan engine for underwater positions — no AI anywhere in the request path. Every underwater position gets a side-by-side comparison of four ways out (sell & redeploy, wheel covered calls, average down, hold & monitor), each fully computed, plus a rules-based "best fit" recommendation ranked against configured OKR preferences. The Recovery Plan panel at `/positions/[id]/recovery` surfaces a suggested-fit banner, a 4-up comparison grid, a collapsible full scoring matrix, an assumptions audit panel, and a persistent disclaimer. The largest-loser dashboard CTA now routes here.

The AI narration layer for the plan ([#181](https://github.com/ssandy33/regress/issues/181)) lives in V0.6 — it consumes V0.5.8's deterministic output.

### Issues

- ✅ [#182](https://github.com/ssandy33/regress/issues/182) — Recovery Plan engine for underwater positions (deterministic, no AI)

No data migration, no new env vars, no breaking changes.

---

## V0.6 — OKR Foundation + Scorecard

**Linked PRD:** [`.claude/prds/v06-decision-dashboard-okrs.md`](https://github.com/ssandy33/regress/blob/main/.claude/prds/v06-decision-dashboard-okrs.md) (OKR half; dashboard half ships in V0.5.4)

**Goal:** Add a configurable **trading-OKR layer** on top of the V0.5.4 dashboard: monthly premium income, capital deployment, ticker concentration, loss review, entry-rule compliance, and management discipline — each with on-track / at-risk / off-track status. Includes OKR config persistence, the computation engine, a Settings page, and a 6-KR scorecard row of tiles above the KPI row.

**Why this matters:** The V0.5.4 dashboard answers "what is happening?" The OKR layer answers "is my system working?" Without OKRs, Regress is a passive journal; with them, it becomes a rules-enforcement tool that supports the core trading objective — *"a consistent, rules-based wheel trading process that generates income without taking oversized single-stock risk."*

**Sequencing:** Follows V0.5.4. The V0.5.4 Next Actions section and Positions triage table are dependencies — V0.6 extends them with OKR-derived rows/cards rather than rebuilding.

1. Backend: `#156` (OKR config persistence) lands first.
2. `#157` (OKR computation engine + `/api/dashboard.okrs` + action-engine integration) consumes #156 and extends V0.5.4's action ranking.
3. Frontend: `#159` (Scorecard) and `#158` (Settings page) consume #157.
4. `#160` (per-trade entry-rule compliance) lights up KR-5; can ship in parallel and KR-5 reads `unknown` until then.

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

Broker trade execution; fully automated trading; predictive AI buy/sell recommendations; multi-user/team OKRs; complex portfolio optimization; tax-lot or wash-sale accounting; live options chain integration (profit-target stays `—`).

### Issues

**Foundation (P0)**
- [#156](https://github.com/ssandy33/regress/issues/156) (P0) — OKR config persistence + CRUD API (`app_settings` JSON blob)
- [#157](https://github.com/ssandy33/regress/issues/157) (P0) — OKR computation engine + `/api/dashboard.okrs` payload + action-engine integration

**Scorecard + settings**
- [#159](https://github.com/ssandy33/regress/issues/159) (P0) — OKR Scorecard section above KPI row — 6 KR tiles with status pills
- [#158](https://github.com/ssandy33/regress/issues/158) (P1) — Frontend OKR Settings page — configure all trading-OKR thresholds
- [#160](https://github.com/ssandy33/regress/issues/160) (P1) — Per-trade entry-rule compliance tagging (powers KR-5)

**Recovery Plan narration**
- [#181](https://github.com/ssandy33/regress/issues/181) — Recovery Plan AI narration layer (LLM recommendations). Consumes the deterministic V0.5.8 engine output and adds an LLM-narrated recommendation layer on top — kept in V0.6 alongside the OKR work because both lean on the same "interpret position state into next-action language" surface.

**Backlog tracker (not in V0.6):** [#154](https://github.com/ssandy33/regress/issues/154) — Watchlist / Opportunities section, deferred until IV rank, persisted scanner output, and per-ticker regression signals exist.

---

## V0.7 — Trade Sync & Analytics

**Goal:** Make the journal stay current automatically and surface wheel-strategy performance.

**Sequencing:** Follows V0.5.4 → V0.6. The original Schwab-API blocker ([#125](https://github.com/ssandy33/regress/issues/125)) was resolved in v0.5.7.1; the auto-sync work in [#74](https://github.com/ssandy33/regress/issues/74) is now unblocked.

- ✅ [#125](https://github.com/ssandy33/regress/issues/125) (P0 ops blocker) — Schwab Trader API returned 0 transactions despite real account activity. **Resolved in v0.5.7.1** (PR [#203](https://github.com/ssandy33/regress/pull/203)) — root cause was the missing `scope=readonly` on the OAuth authorize URL, not an app-tier permission issue.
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

**Sequencing:** Final milestone. Pulls together docs and deployment requirements after V0.5.4, V0.6, V0.7, and V0.8 land. Test backfill (#86) and full Prometheus/Grafana observability (#67) moved out — see V0.7.x and V0.8 respectively.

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
