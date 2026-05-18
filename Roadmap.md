# Roadmap

_Last updated: 2026-05-18_

_See also: [Strategy](Strategy) — longer-form vision, the V1.0 [North Star](Strategy#north-star--regress-10), and the [Pillar → Milestone Mapping](Strategy#pillar--milestone-mapping)._

> **Currently shipped:** [**v1.0.1**](https://github.com/ssandy33/regress/releases/tag/v1.0.1) — 2026-05-18 · P0 hotfix on the v1.0 line restoring the production dashboard after v1.0.0's nonce CSP broke statically-prerendered routes ([#229](https://github.com/ssandy33/regress/issues/229)) · the prior milestone release was [**v1.0.0**](https://github.com/ssandy33/regress/releases/tag/v1.0.0) — 2026-05-17, which closes the **V1.0 — Trading Rules Layer + Ship-Ready Hardening** milestone and is the first release intended to run in production · [Full changelog](Changelog)
>
> **Next up:** **V1.1 — OKR Scorecard** — the period-scoped OKR layer on top of V1.0's rules: the 6-KR dashboard scorecard, per-trade entry-rule compliance tagging (KR-5), and the Recovery Plan AI narration layer ([#159](https://github.com/ssandy33/regress/issues/159), [#157](https://github.com/ssandy33/regress/issues/157), [#160](https://github.com/ssandy33/regress/issues/160), [#181](https://github.com/ssandy33/regress/issues/181)). Per ADR-001, OKRs read the rules layer — never the reverse.

This page mirrors the active [GitHub Milestones](https://github.com/ssandy33/regress/milestones) for Regress. The plan below reflects the agreed sequencing through V1.4.

> **2026-05-16 — V1.0 redefinition + renumber to ship order.** Two decisions landed today:
>
> 1. **V1.0 means "ship-ready," not just "the rules feature is done."** V1.0 is now the **Trading Rules Layer + the genuine security hardening** required to deploy 1.0 safely. The real security work from the former "V0.8 — Security Hardening" milestone — nonce-based CSP (#33), deployment hardening docs (#22/#23/#24), and security-check tests (#85) — folds into V1.0. Work in that milestone that is *not* security (Prometheus/Grafana #67, C4 diagrams #31) does not.
> 2. **Version order now equals ship order.** A milestone numbered 0.7 or 0.8 that ships *after* the 1.0 capstone is wrong, so everything post-1.0 is renumbered monotonically: **V0.7 — Trade Sync → V1.2**, the repurposed **V0.8 shell → V1.3 — Platform**, and **V0.7.x — UX polish → V1.4**. V1.1 — OKR Scorecard keeps its number.
>
> The former "V0.8 — Security Hardening" milestone was **not deleted** — once its real security work moved to V1.0 it held only observability (#67) and architecture-docs (#31) work, so it was **repurposed in place** as **V1.3 — Platform: Observability & Architecture Docs**. (This supersedes the prior 2026-05-16 renumber note, which kept V0.7/V0.8 pre-1.0.)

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
| ✅ **V1.0 — Trading Rules Layer + Ship-Ready Hardening** (shipped) | [North Star](Strategy#north-star--regress-10) capstone and the first production-ready release. (1) Rules layer: one configurable `rules_config` every engine reads from — entry rules, position/risk rules, management triggers — replacing hard-coded constants across four service files. Per [ADR-001](https://github.com/ssandy33/regress/discussions/210), the base layer the OKR scorecard reads. (2) Ship-ready hardening: the genuine security work required to deploy 1.0 safely. _Note: the OKR computation engine #157, listed pre-split on this milestone, was re-scoped to V1.1 per the ADR-002 rules/OKR seam — V1.0 shipped the rules-layer half only._ | [#156](https://github.com/ssandy33/regress/issues/156) (P0), [#158](https://github.com/ssandy33/regress/issues/158) (P1), [#211](https://github.com/ssandy33/regress/issues/211) (P2), [#217](https://github.com/ssandy33/regress/issues/217) (P3 docs), [#33](https://github.com/ssandy33/regress/issues/33) (P2 CSP), [#22](https://github.com/ssandy33/regress/issues/22) (P2 docs), [#23](https://github.com/ssandy33/regress/issues/23) (P2 docs), [#24](https://github.com/ssandy33/regress/issues/24) (P2 docs), [#85](https://github.com/ssandy33/regress/issues/85) (P2 tests) |
| **V1.1 — OKR Scorecard** | The period-scoped OKR layer on top of V1.0's rules: 6-KR dashboard scorecard above the KPI row, per-trade entry-rule compliance tagging (KR-5), plus the Recovery Plan AI narration layer. Per ADR-001, OKRs read rules — never the reverse. | [#159](https://github.com/ssandy33/regress/issues/159) (P0), [#160](https://github.com/ssandy33/regress/issues/160) (P1), [#181](https://github.com/ssandy33/regress/issues/181) (P1) |
| **V1.2 — Trade Sync & Analytics** | Make the journal stay current automatically and surface wheel-strategy performance. Independent of V1.0; ships after it. Renumbered from V0.7. | [#161](https://github.com/ssandy33/regress/issues/161) (P0 cycle rollup), [#74](https://github.com/ssandy33/regress/issues/74) (P1, dual-scope: CSV primary / Schwab API stretch), [#52](https://github.com/ssandy33/regress/issues/52) (P1 per-trade) · _Note: the original [#125](https://github.com/ssandy33/regress/issues/125) ops blocker was resolved in v0.5.7.1 and the Schwab API path is now unblocked._ |
| **V1.3 — Platform: Observability & Architecture Docs** | Repurposed from the former "V0.8 — Security Hardening" shell. Holds the work that was *not* security: Prometheus + Grafana observability (Phase 3 of epic [#64](https://github.com/ssandy33/regress/issues/64)) and C4 architecture documentation. | [#67](https://github.com/ssandy33/regress/issues/67) (P2 observability), [#31](https://github.com/ssandy33/regress/issues/31) (P2 C4 diagrams) |
| **V1.4 — UX polish & PR review follow-ups** | Pay down PR-review debt without context-switching off main themes. Bundle of small (<1 day) items. Renumbered from V0.7.x. | [#115](https://github.com/ssandy33/regress/issues/115) (P3), [#121](https://github.com/ssandy33/regress/issues/121) (P3), [#122](https://github.com/ssandy33/regress/issues/122) (P4), [#123](https://github.com/ssandy33/regress/issues/123) (P4), [#133](https://github.com/ssandy33/regress/issues/133) (P3), [#144](https://github.com/ssandy33/regress/issues/144), [#145](https://github.com/ssandy33/regress/issues/145), [#86](https://github.com/ssandy33/regress/issues/86) (test backfill), + 17 more |

## Sequencing

- Order: **V0.4 → V0.5.4 → V0.5.5 → V0.5.6 → V0.5.6.1 → V0.5.6.2 → V0.5.6.3 → V0.5.7 → V0.5.7.1 → V0.5.7.2 → V0.5.8 → V0.5.8.1 → V1.0 → V1.1 → V1.2 → V1.3 → V1.4**. (Shipped through **V1.0** — the first production-intended release; the v1.0 line was patched by the **v1.0.1** P0 hotfix on 2026-05-18, which closed no milestone.)
- **V1.4** runs in parallel as fill-in work between the main milestones — each item is small enough to slot in without blocking the primary track.
- **V1.0 redefined as "ship-ready" (2026-05-16).** V1.0 is the first release intended to run in production, so it is not just the rules feature — it is the **Trading Rules Layer + the genuine security hardening** required to deploy 1.0 safely. The real security work from the former "V0.8 — Security Hardening" milestone folded into V1.0: nonce-based CSP (#33, a real XSS-hardening code fix), the deployment hardening docs (#22 DB permissions / #23 non-root user / #24 reverse-proxy requirement), and the security-check test coverage (#85).
- **V1.0 / V1.1 rules-vs-OKR seam.** Per [ADR-001](https://github.com/ssandy33/regress/discussions/210), the configurable layer splits along a rules/OKR seam: `rules_config` (always-on constraints) is the base, `okr_config` (period-scoped objectives) reads it. The milestones mirror that dependency — the **Trading Rules Layer is V1.0**, the **OKR Scorecard is V1.1**. The old "V0.6 — OKR Foundation + Scorecard" milestone was the *same issues* (#156–#160 re-scoped in place via ADR-001); it was not deleted but renamed to V1.1, with the rules/foundational issues split out to V1.0.
- **Renumber to ship order (2026-05-16).** Version order must equal ship order. **V0.7 — Trade Sync** is independent of V1.0 and ships *after* the 1.0 capstone, so it is renumbered **V1.2**. **V0.7.x — UX polish** trails the numbered releases as a cleanup bundle, renumbered **V1.4**. A milestone numbered 0.7 shipping after 1.0 would falsely imply it predates the capstone.
- **The "V0.8 — Security Hardening" shell was repurposed, not deleted.** Once #33/#22/#23/#24/#85 moved to V1.0, the only issues left in it were Prometheus + Grafana (#67) and C4 architecture diagrams (#31) — neither of which is security. #67 is *observability* (Phase 3 of the Observability Stack epic #64; Phases 1–2 shipped in V0.3) and #31 is architecture *documentation*. Both are post-1.0 platform concerns, so the milestone was renamed in place to **V1.3 — Platform: Observability & Architecture Docs**.
- **V0.5.4 split from the original V0.6.** The original "V0.6 — Decision Dashboard + Trading OKRs" milestone was split so the dashboard foundation could ship first as V0.5.4. The OKR/rules layer (now V1.0/V1.1) consumes the V0.5.4 dashboard surfaces — Next Actions, Positions triage table, KPI row — rather than building them in parallel.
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

This also unblocks the Schwab API path of [#74](https://github.com/ssandy33/regress/issues/74) in **V1.2 — Trade Sync & Analytics**.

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

The AI narration layer for the plan ([#181](https://github.com/ssandy33/regress/issues/181)) lives in V1.1 — it consumes V0.5.8's deterministic output and the V1.0 config thresholds.

### Issues

- ✅ [#182](https://github.com/ssandy33/regress/issues/182) — Recovery Plan engine for underwater positions (deterministic, no AI)

No data migration, no new env vars, no breaking changes.

---

## V0.5.8.1 — Recovery Plan dead-CTA patch

**Goal:** Minimal V0.5.8 patch — fix the Recovery Plan suppression CTAs that dead-end because the Settings page has no `#okrs` anchor or inputs for target yield / sizing cap.

**Sequencing:** A targeted stopgap. Per [ADR-001](https://github.com/ssandy33/regress/discussions/210), #207 is the **first slice of the Trading Rules layer** — its two settings split into `rules_config` (sizing cap) and `okr_config` (target yield). The full typed configs in V1.0 (#156/#158) supersede this patch and fold its flat keys in.

> **⚠ Under review (2026-05-16).** #207 builds a throwaway `#trading-rules` Settings section that V1.0's #158 immediately replaces. Recommendation pending the user's decision: drop the standalone V0.5.8.1 release and fold #207's dead-CTA fix into V1.0's #158, retiring this milestone. This page will be updated once that call is confirmed — until then V0.5.8.1 stands as scoped.

- [#207](https://github.com/ssandy33/regress/issues/207) (P1) — Recovery Plan suppression CTAs dead-end — no settings UI for target yield / sizing cap

---

## ✅ V1.0 — Trading Rules Layer + Ship-Ready Hardening (shipped 2026-05-17)

> **Shipped as [v1.0.0](https://github.com/ssandy33/regress/releases/tag/v1.0.0) on 2026-05-17** — the project's first release intended to run in production. Milestone closed. The rules-layer half (#156 keystone, #211 engine reconciliation, #158 Settings UI, #217 PRD docs) and the ship-ready hardening half (#33 nonce CSP, #22/#23/#24 deployment docs, #85 security tests) all landed. The OKR computation engine #157 was re-scoped to V1.1 per the ADR-002 rules/OKR seam.

**Linked PRD:** [PRD — Trading Rules Layer](https://github.com/ssandy33/regress/discussions/209) · **ADR:** [ADR-001 — Separate Trading Rules from OKRs](https://github.com/ssandy33/regress/discussions/210)

**Goal:** Ship a production-ready 1.0. V1.0 has two halves:

1. **Trading Rules Layer.** Make the trader's system an explicit, single, configurable object. Today the trading rules — entry filters in the options scanner, management triggers in the action engine, sizing/yield guardrails in the recovery engine — live as **hard-coded constants scattered across four service files**, none user-configurable, and they disagree with each other (scanner DTE `25–50` vs the catalog's `21–45`). V1.0 introduces one `rules_config` that every engine reads from: entry rules, position rules, risk rules, management triggers.
2. **Ship-ready hardening.** V1.0 is the first release intended to run in production, so it bundles the genuine security work needed to deploy it safely — not as a separate later milestone. Shipping a 1.0 with a known-weak CSP, no deployment-hardening guidance, and untested security checks would mean shipping unsafe.

**Why this matters:** A wheel-strategy trader's edge is a *consistent, rules-based process*. Regress positions itself as a tool that supports that discipline — but it cannot, while the trader can't encode *their* system and the rules silently drift. V1.0 is the capstone that makes the "rules-based discipline tool" positioning real — its North Star already reads "...using configurable rules." "1.0" also signals *ship-ready*: bundling the hardening means the version number tells the truth. Per ADR-001, the rules layer is the **base layer**: the OKR scorecard (V1.1) reads it, never the reverse.

**Sequencing:** Ships next as the capstone. Internal dependency chain for the rules-layer half:

1. Backend: `#156` defines the `rules_config` schema + shared reader (and CRUD) — the keystone; lands first.
2. `#157` (computation engine) consumes #156.
3. `#158` (Settings page) consumes #156's CRUD.
4. `#211` (scanner + recovery engine read `rules_config`) reconciles the hard-coded threshold drift; consumes #156.

The hardening half (#33/#22/#23/#24/#85) is independent of the rules-layer chain and can land in parallel.

### Issues — Rules layer

**Foundation (P0)**
- [#156](https://github.com/ssandy33/regress/issues/156) (P0) — `rules_config` persistence + shared reader — the Trading Rules Layer keystone (one `app_settings` JSON blob)
- [#157](https://github.com/ssandy33/regress/issues/157) (P0) — Computation engine + `/api/dashboard.okrs` payload + action-engine integration

**Settings + reconciliation**
- [#158](https://github.com/ssandy33/regress/issues/158) (P1) — Frontend Settings page — Trading Rules section + OKRs section
- [#211](https://github.com/ssandy33/regress/issues/211) (P2) — Scanner + recovery engine read `rules_config` (reconcile hard-coded thresholds)

### Issues — Ship-ready hardening

Folded in from the former "V0.8 — Security Hardening" milestone — this is the work that is *genuinely* security:

- [#33](https://github.com/ssandy33/regress/issues/33) (P2) — Implement nonce-based CSP instead of `unsafe-inline` for `script-src` (a real XSS-hardening code fix)
- [#22](https://github.com/ssandy33/regress/issues/22) (P2) — Document DB file permissions and service account requirements
- [#23](https://github.com/ssandy33/regress/issues/23) (P2) — Document non-root user requirement for production deployment
- [#24](https://github.com/ssandy33/regress/issues/24) (P2) — Document reverse proxy as a security requirement
- [#85](https://github.com/ssandy33/regress/issues/85) (P2) — Add tests for config credential retrieval and `main.py` security checks

> **Note on the rules-layer issues:** #156 has been re-synced to [ADR-002](https://github.com/ssandy33/regress/discussions/216) — it builds the `rules_config` layer only (schema + shared reader; one `app_settings` JSON blob). `okr_config` is **V1.1 scope** — created from the OKR PRD ([#215](https://github.com/ssandy33/regress/discussions/215)) when V1.1 is planned, not part of V1.0. #157 and #158 still carry stale, pre-split bodies; each needs the same planner re-sync before implementation, which confirms its exact V1.0 scope.

---

## V1.1 — OKR Scorecard

**Linked PRD:** [`.claude/prds/v06-decision-dashboard-okrs.md`](https://github.com/ssandy33/regress/blob/main/.claude/prds/v06-decision-dashboard-okrs.md) (OKR half) · **ADR:** [ADR-001](https://github.com/ssandy33/regress/discussions/210)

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

**Goal:** Make the journal stay current automatically and surface wheel-strategy performance.

**Sequencing:** Follows V1.1. Renumbered from V0.7 — this work is independent of the V1.0 capstone and ships after it, so version order now equals ship order. The original Schwab-API blocker ([#125](https://github.com/ssandy33/regress/issues/125)) was resolved in v0.5.7.1; the auto-sync work in [#74](https://github.com/ssandy33/regress/issues/74) is now unblocked.

- ✅ [#125](https://github.com/ssandy33/regress/issues/125) (P0 ops blocker) — Schwab Trader API returned 0 transactions despite real account activity. **Resolved in v0.5.7.1** (PR [#203](https://github.com/ssandy33/regress/pull/203)) — root cause was the missing `scope=readonly` on the OAuth authorize URL, not an app-tier permission issue.
- [#161](https://github.com/ssandy33/regress/issues/161) (P0) — Wheel-cycle rollup: realized return + premium kept + days-in-trade per closed cycle
- [#74](https://github.com/ssandy33/regress/issues/74) (P1) — Add automatic background sync for Schwab transactions
- [#52](https://github.com/ssandy33/regress/issues/52) (P1) — Win/Loss Tracking — Measure Strategy Performance by Trade

---

## V1.3 — Platform: Observability & Architecture Docs

**Goal:** Land the post-1.0 platform work that is *not* security hardening — the observability stack's final phase and the architecture documentation.

**Sequencing:** Repurposed in place from the former "V0.8 — Security Hardening" milestone. When the genuine security work (#33/#22/#23/#24/#85) folded into V1.0, the only issues left in the shell were #67 and #31 — neither of which is security. Rather than delete the milestone, it was renamed to reflect what actually remained. Ships after V1.2.

- [#67](https://github.com/ssandy33/regress/issues/67) (P2) — Add Prometheus + Grafana for metrics and alerting. **Observability, not security** — explicitly Phase 3 of the Observability Stack epic [#64](https://github.com/ssandy33/regress/issues/64) (Phases 1–2, #65/#66, shipped in V0.3). Epic #64 is closed; this milestone is its coherent post-1.0 home.
- [#31](https://github.com/ssandy33/regress/issues/31) (P2) — Add C4 architecture diagrams. Architecture **documentation**, not security hardening.

---

## V1.4 — UX polish & PR review follow-ups

**Goal:** Pay down PR-review debt without context-switching off main themes. Bundle of small (<1 day) items.

**Sequencing:** Renumbered from V0.7.x. Runs in parallel with the main milestone track as fill-in work; trails the numbered feature releases. Holds 25 open items — selected below; see the [GitHub milestone](https://github.com/ssandy33/regress/milestone/8) for the full list.

- [#115](https://github.com/ssandy33/regress/issues/115) (P3) — Consolidate inline Card/StatCard/StatusPill/EmptyState usages into shared components
- [#121](https://github.com/ssandy33/regress/issues/121) (P3) — Schwab import: "Look back 365 days" button stays visible after a second empty preview
- [#122](https://github.com/ssandy33/regress/issues/122) (P4) — Promote db_session fixture in test_schwab_import.py to conftest.py
- [#123](https://github.com/ssandy33/regress/issues/123) (P4) — Skipped manual Schwab import e2e test has empty body — flipping .skip would silently pass
- [#133](https://github.com/ssandy33/regress/issues/133) (P3) — Dashboard notional ~$24 off vs Schwab market value — investigate post-reconciliation
- [#144](https://github.com/ssandy33/regress/issues/144) — Per-trade detail in Reconcile preview
- [#145](https://github.com/ssandy33/regress/issues/145) — PR #140 follow-up nits: flicker, no-op commit, loose e2e selector, errors UX gap
- [#86](https://github.com/ssandy33/regress/issues/86) (P3) — Add tests for Zillow/FRED data fetcher paths and /help page E2E
- _…plus 17 more PR-review and scanner-education follow-up items._

---

## How this list is maintained

This page mirrors [GitHub Milestones](https://github.com/ssandy33/regress/milestones). The **source of truth is the issue tracker** — if a milestone, priority, or issue scope changes there, this page is updated to match. Treat any drift between this page and GitHub as a wiki bug, not a planning bug.

See [[Project-Overview]] for current state and positioning context.

---

## Beyond V1.4 — unmilestoned

**Find pillar (deferred).** The North Star verb triplet is **find / manage / learn**. The V1.0 rules layer + V1.1 OKR scorecard complete the manage/learn cockpit; cycle-level performance lands in V1.2. The find half — watchlists, IV-rank-driven idea funnel, scanner-output persistence — stays deferred to keep the numbered milestones' scope honest.

Tracker: [#154](https://github.com/ssandy33/regress/issues/154) (Watchlist / Opportunities section). Currently icebox / unmilestoned — promote and split into UI shell + data plumbing when post-V1.4 planning starts.

Other unmilestoned candidates that fall out of the audit: alternative brokerage data sources (resilience for the Schwab API gate); push/email alerting beyond dashboard surfaces; tax-lot accounting if it ever becomes ask-driven.
