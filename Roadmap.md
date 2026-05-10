# Roadmap

_Last updated: 2026-05-09_

_See also: [Strategy](Strategy) — longer-form vision and themes._

This page mirrors the active [GitHub Milestones](https://github.com/ssandy33/regress/milestones) for Regress. The plan below was just applied to the issue tracker and reflects the agreed sequencing through V1.0.

## Milestone summary

| Milestone | Goal | Issues |
|---|---|---|
| **V0.4 — Journal Reliability** | Close the loop on data integrity from the position-lifecycle work (#127–#137). Make the journal trustworthy before adding new features on top. | [#138](https://github.com/ssandy33/regress/issues/138) (P1), [#139](https://github.com/ssandy33/regress/issues/139) (P1), [#133](https://github.com/ssandy33/regress/issues/133) (P3) |
| **V0.5 — Trade Sync & Analytics** | Make the journal stay current automatically and surface wheel-strategy performance. | [#74](https://github.com/ssandy33/regress/issues/74) (P1), [#52](https://github.com/ssandy33/regress/issues/52) (P1), [#78](https://github.com/ssandy33/regress/issues/78), [#125](https://github.com/ssandy33/regress/issues/125) (P0 ops blocker) |
| **V0.5.x — UX polish & PR review follow-ups** | Pay down PR-review debt without context-switching off main themes. Bundle of small (<1 day) items. | [#115](https://github.com/ssandy33/regress/issues/115) (P3), [#121](https://github.com/ssandy33/regress/issues/121) (P3), [#122](https://github.com/ssandy33/regress/issues/122) (P4), [#123](https://github.com/ssandy33/regress/issues/123) (P4) |
| **V0.6 — Security Hardening** | Production-ready security posture. | [#33](https://github.com/ssandy33/regress/issues/33) (P2), [#85](https://github.com/ssandy33/regress/issues/85) (P2) |
| **V1.0 — Production Polish & Docs** | Capstone release. Operator can deploy this from cold. | [#22](https://github.com/ssandy33/regress/issues/22), [#23](https://github.com/ssandy33/regress/issues/23), [#24](https://github.com/ssandy33/regress/issues/24), [#31](https://github.com/ssandy33/regress/issues/31), [#67](https://github.com/ssandy33/regress/issues/67), [#86](https://github.com/ssandy33/regress/issues/86) |

## Sequencing

- Order: **V0.4 → V0.5 → V0.6 → V1.0**.
- **V0.5.x** runs in parallel as fill-in work between the main milestones — each item is small enough to slot in without blocking the primary track.
- [#125](https://github.com/ssandy33/regress/issues/125) must resolve before [#74](https://github.com/ssandy33/regress/issues/74) can be implemented. The Schwab Trader API permission scope is a silent blocker for any auto-sync work — without that, transactions return empty regardless of how the sync is built.

---

## V0.4 — Journal Reliability

**Goal:** Close the loop on data integrity from the position-lifecycle work (#127–#137). Make the journal trustworthy before adding new features on top.

**Sequencing:** First milestone. Blocks V0.5 because trade sync and analytics rest on a reliable journal.

- [#138](https://github.com/ssandy33/regress/issues/138) (P1) — recompute_position_state: synthetic closed_at blocks later real resolution from overwriting
- [#139](https://github.com/ssandy33/regress/issues/139) (P1) — Add 'Reconcile journal' action to Settings (non-destructive UI for recompute)
- [#133](https://github.com/ssandy33/regress/issues/133) (P3) — Dashboard notional ~$24 off vs Schwab market value — investigate post-reconciliation

---

## V0.5 — Trade Sync & Analytics

**Goal:** Make the journal stay current automatically and surface wheel-strategy performance.

**Sequencing:** Follows V0.4. Internal blocker: [#125](https://github.com/ssandy33/regress/issues/125) must land before [#74](https://github.com/ssandy33/regress/issues/74).

- [#125](https://github.com/ssandy33/regress/issues/125) (P0 ops blocker) — Schwab Trader API returns 0 transactions despite real account activity — likely app-permission scope issue
- [#74](https://github.com/ssandy33/regress/issues/74) (P1) — Add automatic background sync for Schwab transactions
- [#52](https://github.com/ssandy33/regress/issues/52) (P1) — Win/Loss Tracking — Measure Strategy Performance by Trade
- [#78](https://github.com/ssandy33/regress/issues/78) — Improve navigation UX by implementing sidebar layout

---

## V0.5.x — UX polish & PR review follow-ups

**Goal:** Pay down PR-review debt without context-switching off main themes. Bundle of small (<1 day) items.

**Sequencing:** Runs in parallel with V0.4/V0.5/V0.6 as fill-in work.

- [#115](https://github.com/ssandy33/regress/issues/115) (P3) — Consolidate inline Card/StatCard/StatusPill/EmptyState usages into shared components
- [#121](https://github.com/ssandy33/regress/issues/121) (P3) — Schwab import: "Look back 365 days" button stays visible after a second empty preview
- [#122](https://github.com/ssandy33/regress/issues/122) (P4) — Promote db_session fixture in test_schwab_import.py to conftest.py
- [#123](https://github.com/ssandy33/regress/issues/123) (P4) — Skipped manual Schwab import e2e test has empty body — flipping .skip would silently pass

---

## V0.6 — Security Hardening

**Goal:** Production-ready security posture.

**Sequencing:** Follows V0.5. Hardens the surface area before docs/ops capstone in V1.0.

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
