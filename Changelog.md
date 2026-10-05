# Changelog

## Migration required

Versions that require manual user action on upgrade.

- **[v1.9.4](https://github.com/ssandy33/regress/releases/tag/v1.9.4)** — re-save **Settings → Trading Rules** with the covered-call distance rule at **10%**. Saved `rules_config` rows that store `min_call_distance_pct: 5.0` are not migrated to the new 10% default.
- **[v1.0.7](https://github.com/ssandy33/regress/releases/tag/v1.0.7)** — users who had previously customized an absolute-dollar per-position sizing cap must **re-set it as a percentage** on Settings → Trading Rules. A one-time blue informational banner explains this on first post-upgrade load (dismissible; dismissal persists). The `rules_config` v1→v2 migration drops the prior dollar value and defaults to **25%** — no honest dollar→percentage conversion exists without knowing account size at migration time. Also: this release ships **CHAIN-UNVERIFIED** — see the post-tag Schwab verification checklist in the [v1.0.7 release notes](https://github.com/ssandy33/regress/releases/tag/v1.0.7).
- **[v0.5.7.1](https://github.com/ssandy33/regress/releases/tag/v0.5.7.1)** — existing Schwab-connected users must **re-authorize once** so the new token carries the `readonly` scope. Tokens minted before this release will continue to return empty `/transactions` responses. Re-authorize from Settings → Schwab.
- **[v0.5.3](https://github.com/ssandy33/regress/releases/tag/v0.5.3)** — run `make reconcile-positions ARGS=--apply` (or Settings → Reconcile Journal) to refresh any leg whose synthetic calendar `closed_at` was masking a real resolving trade. No-op if you've already reconciled after [#136](https://github.com/ssandy33/regress/pull/136) / [#137](https://github.com/ssandy33/regress/pull/137) and have no stuck synthetic stamps.
- **[v0.5.1](https://github.com/ssandy33/regress/releases/tag/v0.5.1)** — run `make reconcile-positions ARGS=--apply` to re-stamp `Trade.closed_at` on legs closed before this fix.
- **[v0.5.0](https://github.com/ssandy33/regress/releases/tag/v0.5.0)** — run `make reconcile-positions ARGS=--apply` to re-derive position labels and recompute lifecycle state.
- **[v0.3.0](https://github.com/ssandy33/regress/releases/tag/v0.3.0)** — install the Loki Docker plugin and set `GRAFANA_ADMIN_PASSWORD` before deploying.

---

## v1.9.4 — Covered Call scanner: one consistent 10% rule (2026-10-04)

**The Covered Call scanner now explains the 10% rule the same, correct way in the primer, the rejection messages and the "One rule away" hint. Every rejected strike names the dollar strike that would pass.** This is a patch release on the v1.9 line. It closes [#456](https://github.com/ssandy33/regress/issues/456) (PR [#457](https://github.com/ssandy33/regress/pull/457)). It is a **PATCH** bump under the [Versioning model](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) because it is a backward-compatible bug fix. Tagged [`v1.9.4`](https://github.com/ssandy33/regress/releases/tag/v1.9.4) at [`5f0cfeb`](https://github.com/ssandy33/regress/commit/5f0cfeb2bf39e240c06020feea850c5fcaae2c6d). There is no `v1.9.3` tag. The fix planned for v1.9.3, the dashboard badge fix ([#436](https://github.com/ssandy33/regress/issues/436)), reaches prod in this tag.

### Fixed

- **Covered Call scanner: one consistent 10% rule** ([#456](https://github.com/ssandy33/regress/issues/456), PR [#457](https://github.com/ssandy33/regress/pull/457)). The rule is **strike ≥ cost basis × 1.10**. The existing `min_call_distance_pct` trading rule is now the only place that sets it, and its **default goes from 5 to 10**. Worked example for ticker F (basis $13.21): the required strike is **$14.53**.
  - Primer: "~90% of cost basis" becomes "at least 110% of your cost basis, so if your shares are called away, you lock in at least a 10% gain."
  - $10.00 strike, before: "Strike sits -24.3% above your $13.21 basis…" plus a separate cost-basis failure, so the strike was counted twice. Now: "Strike $10.00 is 24.3% below your $13.21 basis. Your 10% rule needs a strike of at least $14.53." It counts as one failure.
  - $12.99 strike: the "One rule away" hint now appears: "Would pass — strike $12.99 is 1.7% below your $13.21 basis. Your 10% rule needs a strike of at least $14.53."
  - **Cent-precision math** (Decimal, half-up) fixes an older float bug: an $11.00 strike on a $10.00 basis used to fail the rule.
  - The `below_cost_basis` check is folded into the 10% rule, not removed. It is hidden only when the 10% rule already rejected the strike and the floor is no stricter than the 10% margin.
- **Dashboard: the reconcile badge now sits inside the Account value tile, and the tiles are the same height again** ([#436](https://github.com/ssandy33/regress/issues/436), PR [#442](https://github.com/ssandy33/regress/pull/442)). This fix has been on QA since 2026-07-30 and reaches prod in this release.

### Notes — prod safety

- **Post-deploy ops step:** saved `rules_config` rows that store `min_call_distance_pct: 5.0` are **not migrated**. Re-save **Settings → Trading Rules** at 10% on prod. The scanner page is not affected because it sends its own value.
- **Not breaking.** Response shapes are unchanged. The OpenAPI snapshot and the generated types changed only one default value and one docstring. No prod DB table gained columns, so the [#424](https://github.com/ssandy33/regress/issues/424) `create_all` gap does not apply.
- **The QA sign-off gate was skipped for this release at the user's explicit request.** Prod still received the exact image digest that QA deployed.

### Also in this tag

- CI: the Playwright shakedown now runs against a real backend and waits for a health check before testing ([#434](https://github.com/ssandy33/regress/pull/434)).
- Dependency bumps:
  - next 16.2.6 → 16.3.8 ([#440](https://github.com/ssandy33/regress/pull/440), [#453](https://github.com/ssandy33/regress/pull/453))
  - next-auth ([#441](https://github.com/ssandy33/regress/pull/441))
  - axios → 1.20.0 ([#435](https://github.com/ssandy33/regress/pull/435), [#451](https://github.com/ssandy33/regress/pull/451))
  - pyjwt → 2.15.0 ([#450](https://github.com/ssandy33/regress/pull/450))
  - ws, nanoid, browserslist, brace-expansion and @babel/core ([#432](https://github.com/ssandy33/regress/pull/432), [#445](https://github.com/ssandy33/regress/pull/445), [#446](https://github.com/ssandy33/regress/pull/446), [#454](https://github.com/ssandy33/regress/pull/454), [#455](https://github.com/ssandy33/regress/pull/455))

### Verification

- **QA:** Deploy run [`37271831947`](https://github.com/ssandy33/regress/actions/runs/37271831947) on `5f0cfeb` succeeded and recorded the `qa-deployed-digests` artifact. It needed two reruns of the failed jobs because of the Schemathesis contract-test flake described below.
- **Prod:** Deploy run [`37273113381`](https://github.com/ssandy33/regress/actions/runs/37273113381), triggered by publishing the release, needed one rerun of the failed jobs for the same flake.
  - `promote-prod` re-tagged the QA-validated digests to `v1.9.4` with **MISMATCH=0**.
  - `deploy-prod` reported `digest-assert OK` for backend `sha256:5677ae1e…39868329` and frontend `sha256:0ea055fb…0b74ff1`.
  - The smoke gate returned HTTP 200.
  - Prod moved from v1.9.2 to v1.9.4 with **no rebuild**.
- **Post-deploy checks** on `regression.shawnjsandy.com`: `/api/health` returned **200** with logging healthy and no flush error. An unauthenticated `GET /api/dashboard` returned **401**.
- **CI flake seen during this release:** `tests/contract/test_contract_master.py` failed intermittently on `PUT /api/journal/positions/{position_id}` and `PUT /api/positions/{position_id}/research/thesis`. In both cases the fuzzer sent a malformed JSON body and FastAPI answered with a 400 that the API spec doesn't list. This is the same pattern as the existing Group E exclusions. The likely trigger is the unpinned `schemathesis>=4.0,<5` requirement, which moved from 4.24.x to 4.29.2. It is unrelated to this release's code.

### Refs

Closed: [#456](https://github.com/ssandy33/regress/issues/456) · PR: [#457](https://github.com/ssandy33/regress/pull/457) · Also shipped: [#442](https://github.com/ssandy33/regress/pull/442) (closes [#436](https://github.com/ssandy33/regress/issues/436)) · Release: [v1.9.4](https://github.com/ssandy33/regress/releases/tag/v1.9.4)

---

## v1.9.2 — Account-summary reconcile against a fresh broker value (2026-07-19)

**The dashboard's account-summary "reconcile" indicator now tells the truth: it stops falsely reporting that your computed account value doesn't match the broker when the two actually agree.** Patch release on the v1.9 line, milestone [v1.9.2 (#53)](https://github.com/ssandy33/regress/milestone/53); closes [#429](https://github.com/ssandy33/regress/issues/429). **PATCH** bump per the [Versioning model](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) — pure bug fix, backward-compatible. Tagged [`v1.9.2`](https://github.com/ssandy33/regress/releases/tag/v1.9.2) at [`1ff97a6`](https://github.com/ssandy33/regress/commit/1ff97a67187cfafceb724757890b62ffd2600a47).

### Fixed

- **Account-summary reconcile reads correctly** ([#429](https://github.com/ssandy33/regress/issues/429), PR [#431](https://github.com/ssandy33/regress/pull/431)). The reconcile indicator was falsely reporting that the computed account value *didn't match the broker* even when the two agreed within ~$2. Root cause: it compared freshly-computed live equity (live quotes + options + cash) against a **15-minute-stale** broker net-liquidation (`liquidationValue`). The comparison is now **freshness-gated** — it reconciles against a freshness-bounded broker value, fetching a fresh `get_account_value(force_refresh=True)` only when the cached one is stale-for-reconcile — and **tri-state**: `reconciled` / `mismatch` / `unavailable`. The computed sum remains the headline figure.

### Notes — prod safety

- **No migration required.** The schema change adds an optional `reconcile_state` field to `DashboardAccountSummary`; the existing `reconciles: bool` is retained → non-breaking. **No prod DB table gained columns**, so the [#424](https://github.com/ssandy33/regress/issues/424) `create_all` migration gap does not apply here.
- The reconcile fix performs at most one bounded extra Schwab account call per dashboard load, and only when the broker value is stale-for-reconcile.

### Test hardening / CI (rode this tag)

- **GHCR image-prune no longer aborts on a non-empty exclusion set** ([#430](https://github.com/ssandy33/regress/issues/430)) — fixes the `${!ARR[*]:-default}` bash trap that made the prune step fail.
- **Auto-merge patch & minor Dependabot PRs once checks pass** ([#372](https://github.com/ssandy33/regress/issues/372)).
- **Test hardening** ([#427](https://github.com/ssandy33/regress/issues/427), [#428](https://github.com/ssandy33/regress/issues/428)).

### Verification

- CI green on release commit [`1ff97a6`](https://github.com/ssandy33/regress/commit/1ff97a67187cfafceb724757890b62ffd2600a47) (CI run [`29721153881`](https://github.com/ssandy33/regress/actions/runs/29721153881)); QA-validated on Deploy run [`29721154003`](https://github.com/ssandy33/regress/actions/runs/29721154003), which recorded the non-expired `qa-deployed-digests` artifact `promote-prod` consumes.
- Prod Deploy run [`29721921560`](https://github.com/ssandy33/regress/actions/runs/29721921560) (release-triggered): `promote-prod` re-tagged the exact QA-validated digests to `v1.9.2` with **MISMATCH=0**, and `deploy-prod` asserted the running image digest equals the QA-validated one (backend `sha256:ab315eee…aa8d2de1`, frontend `sha256:0abd2f6c…b2f8f25`). Prod moves v1.9.1 → v1.9.2 with **no rebuild**. The `Frontend Playwright (shakedown)` job flaked (documented, non-blocking) and did not gate the prod stages.
- Post-deploy checks on `regression.shawnjsandy.com`: `/api/health` **200** (logging healthy) and unauthenticated `GET /api/dashboard` → **401** (auth required, not 500); prod backend logs show no `build_dashboard_payload` or dashboard 500s.

### Refs

Closed: [#429](https://github.com/ssandy33/regress/issues/429) · PR: [#431](https://github.com/ssandy33/regress/pull/431) · Supporting: [#430](https://github.com/ssandy33/regress/pull/430), [#372](https://github.com/ssandy33/regress/pull/372), [#427](https://github.com/ssandy33/regress/pull/427), [#428](https://github.com/ssandy33/regress/pull/428) · Milestone: [#53](https://github.com/ssandy33/regress/milestone/53) · Release: [v1.9.2](https://github.com/ssandy33/regress/releases/tag/v1.9.2)

---

## v1.9.1 — Equity import: put-assignment share double-count fix (2026-07-19)

**Importing a put assignment no longer double-counts the delivered shares — so equity positions carry the right share count, and covered-call sizing built on that basis stops over-sizing.** Patch release on the v1.9 line, milestone [v1.9.1 (#52)](https://github.com/ssandy33/regress/milestone/52); closes [#425](https://github.com/ssandy33/regress/issues/425). **PATCH** bump per the [Versioning model](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) — pure bug fix, backward-compatible. Tagged [`v1.9.1`](https://github.com/ssandy33/regress/releases/tag/v1.9.1) at [`cac49ca`](https://github.com/ssandy33/regress/commit/cac49cadbca5d3585b3b6204b3edc3e30f837c92).

### Fixed

- **Equity import no longer double-counts put-assignment share delivery** ([#425](https://github.com/ssandy33/regress/issues/425)). When a put assignment arrived as a `buy_stock` leg alongside the same-day assignment record, the importer counted the shares twice — inflating the position's share count (e.g. 200 shares where only 100 were delivered) and, in turn, over-sizing the covered-call suggestions built on that inflated basis. The importer now nets the put-assignment delivery leg so shares reconcile to the true delivered quantity. This is the code fix so the double-count can't recur on future imports.

### Notes — existing prod data

- The one affected prod position (F) was **already corrected out-of-band** ahead of this release — shares brought from 200 → 100 and cost basis rederived to **$1,320.66**. This release carries the code fix that prevents the same double-count on future imports; **no data backfill is required**.
- **No migration required.** The schema touches are Pydantic **API models** (`ImportPreviewTrade.is_assignment_leg`, all optional/defaulted → non-breaking) plus a QA seed archetype. **No prod DB table gained columns**, so the [#424](https://github.com/ssandy33/regress/issues/424) `create_all` migration gap does not apply here.

### Test hardening (rode this tag)

- **Weekend-robust dashboard freshness assertion** ([#428](https://github.com/ssandy33/regress/issues/428)) — fixes an integration-test flake where the freshness check failed when the suite ran over a weekend.
- **Production CSP regression guard for `/dashboard`** ([#427](https://github.com/ssandy33/regress/issues/427)) — adds a `securitypolicyviolation` regression guard (covering the now-closed [#405](https://github.com/ssandy33/regress/issues/405) `script-src` block) so a CSP violation on the prod dashboard route is caught by the test suite rather than in production.

### Verification

- CI green on release commit [`cac49ca`](https://github.com/ssandy33/regress/commit/cac49cadbca5d3585b3b6204b3edc3e30f837c92) (CI run [`29178822196`](https://github.com/ssandy33/regress/actions/runs/29178822196)); QA-validated on Deploy run [`29178822231`](https://github.com/ssandy33/regress/actions/runs/29178822231), which recorded the non-expired `qa-deployed-digests` artifact `promote-prod` consumes.
- Prod Deploy run [`29718449740`](https://github.com/ssandy33/regress/actions/runs/29718449740) (release-triggered): `promote-prod` re-tagged the exact QA-validated digests to `v1.9.1` with **MISMATCH=0**, and `deploy-prod` asserted the running image digest equals the QA-validated one (`digest-assert OK` for backend `sha256:d0a896e0…c290bf4e` and frontend `sha256:c1b769f0…266a30e8b`). Prod moves v1.9.0 → v1.9.1 with **no rebuild**. The `Frontend Playwright (shakedown)` job flaked (documented, non-blocking) and did not gate the prod stages.
- Post-deploy checks on `regression.shawnjsandy.com`: `/api/health` **200** (logging healthy) and unauthenticated `GET /api/dashboard` → **401** (auth required, not 500); prod backend logs show no `build_dashboard_payload` or import 500s.

### Known follow-ups

- **QA-deploy token scrub** — on the v1.9.1 QA deploy the QA backend crash-looped on stale `schwab_*` token rows (`EncryptionKeyMissing`, [#379](https://github.com/ssandy33/regress/issues/379)-adjacent); cleared manually and QA re-verified healthy (seed reconciles to 100 shares). QA-only condition — does not affect the prod image or digest. The deploy-time token scrub deadlocks when tokens block startup; hardening tracked as a follow-up.
- **[#424](https://github.com/ssandy33/regress/issues/424)** `create_all` migration gap remains open (does not apply to this release — no prod schema change).

### Refs

Closed: [#425](https://github.com/ssandy33/regress/issues/425) · PRs: [#426](https://github.com/ssandy33/regress/pull/426), [#427](https://github.com/ssandy33/regress/pull/427), [#428](https://github.com/ssandy33/regress/pull/428) · Milestone: [#52](https://github.com/ssandy33/regress/milestone/52) · Release: [v1.9.1](https://github.com/ssandy33/regress/releases/tag/v1.9.1) · Follow-up: [#424](https://github.com/ssandy33/regress/issues/424)

---

## v1.9.0 — Dashboard ↔ Brokerage Account Parity (2026-07-10)

**Your dashboard now reconciles to what your broker actually shows — account value, cash, and day change line up with Schwab; the freshness pill tells the truth about market hours; and P&L is presented on two honest bases so adjusted-cost-basis positions can't quietly mislead you.** Headline milestone [v1.9.0 — Dashboard ↔ Brokerage Account Parity (#51)](https://github.com/ssandy33/regress/milestone/51); anchored to [PRD #415](https://github.com/ssandy33/regress/discussions/415), basis methodology per [ADR #416](https://github.com/ssandy33/regress/discussions/416) (accepted, Option B). Closes [#417](https://github.com/ssandy33/regress/issues/417), [#418](https://github.com/ssandy33/regress/issues/418), [#419](https://github.com/ssandy33/regress/issues/419), [#420](https://github.com/ssandy33/regress/issues/420), [#421](https://github.com/ssandy33/regress/issues/421), [#422](https://github.com/ssandy33/regress/issues/422). Shipped as integration PR [#423](https://github.com/ssandy33/regress/pull/423) (squash-merge, merge commit [`2271fb6`](https://github.com/ssandy33/regress/commit/2271fb6400be3ed47ca537d4cbb9969502538a8f)). **MINOR** bump per the [Versioning model](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) — new dashboard surface, backward-compatible. Tagged [`v1.9.0`](https://github.com/ssandy33/regress/releases/tag/v1.9.0) at `2271fb6`.

### Added — account parity (the headline)

- **Account totals reconcile to the brokerage** ([#420](https://github.com/ssandy33/regress/issues/420)) — account value, the cash line, and options are now included in totals, so the dashboard matches what you see at Schwab.
- **Per-position and account-level day change** ([#421](https://github.com/ssandy33/regress/issues/421)) — every position, and the account as a whole, now shows today's dollar and percent change.
- **Dual-basis P&L with raw-basis review triggers** ([#422](https://github.com/ssandy33/regress/issues/422)) — headline P&L uses adjusted cost basis, with the raw broker basis shown as a secondary line; when the two diverge enough to matter the position surfaces a review trigger, so you're never reading a single basis blindly. Basis methodology per [ADR #416](https://github.com/ssandy33/regress/discussions/416) (Option B).

### Fixed

- **Market-hours-aware freshness pill** ([#417](https://github.com/ssandy33/regress/issues/417)) — stale per-symbol quotes no longer hide under a green "Cache fresh" pill; the pill now reflects real quote age and whether the market is open.
- **DTE off-by-one on option legs** ([#418](https://github.com/ssandy33/regress/issues/418)) — a 13-day expiry no longer displays as 12d.
- **Realized P/L tile** ([#419](https://github.com/ssandy33/regress/issues/419)) — no longer stuck at "0% lifetime" and no longer cross-contaminated by unrealized P&L.

### Notes — prod safety

- **No migration required.** The dual-basis and day-change surfaces are additive; no schema-forcing user action on upgrade.
- **Known follow-up — [#424](https://github.com/ssandy33/regress/issues/424)** (schema drift: `create_all` doesn't add columns to existing tables). Surfaced in QA because [#421](https://github.com/ssandy33/regress/issues/421) added columns to the QA-only `QuoteStub` table and the existing QA DB didn't pick them up. **Does not affect production:** `QuoteStub` is QA-only (`StubSchwabClient` is refused on prod), no prod-read table gained columns this release, and `create_all` creates the fresh table cleanly on a prod DB. Tracked as a durable-migration fix.
- **Internal `FastAPI(version=)` still reads `1.8.0`** — the app self-version deliberately lags the release tag (it last jumped 1.6.1→1.8.0 in [#404](https://github.com/ssandy33/regress/issues/404)); a follow-up version-string bump is a cosmetic loose end, not a functional gap. It was intentionally left un-bumped here because a new commit would have invalidated the QA-validated image digest that prod promotes.
- Prod promotes the **exact QA-validated GHCR digest** by registry re-tag — no rebuild (ADR #338 / #373). QA-validated backend digest `sha256:6804203996…ce0983`, frontend `sha256:c135b057e5…09f8fe4`. Prod moves v1.8.0 → v1.9.0.

### Verification

- CI green on release commit `2271fb6` (CI run [`28822635466`](https://github.com/ssandy33/regress/actions/runs/28822635466)); QA-validated on Deploy run [`28822635665`](https://github.com/ssandy33/regress/actions/runs/28822635665), which recorded the non-expired `qa-deployed-digests` artifact `promote-prod` consumes (expires 2026-10-04).
- Prod Deploy run [`29141877504`](https://github.com/ssandy33/regress/actions/runs/29141877504) (release-triggered): `promote-prod` re-tagged the QA-validated digests to `v1.9.0` and `deploy-prod` asserted the running image digest equals the QA-validated one. Post-deploy checks: `/api/health` 200 and unauthenticated `GET /api/dashboard` → 401 (auth required, not 500) on `regression.shawnjsandy.com`.

### Refs

Closed: [#417](https://github.com/ssandy33/regress/issues/417) · [#418](https://github.com/ssandy33/regress/issues/418) · [#419](https://github.com/ssandy33/regress/issues/419) · [#420](https://github.com/ssandy33/regress/issues/420) · [#421](https://github.com/ssandy33/regress/issues/421) · [#422](https://github.com/ssandy33/regress/issues/422) · PR: [#423](https://github.com/ssandy33/regress/pull/423) · Milestone: [#51](https://github.com/ssandy33/regress/milestone/51) · PRD: [#415](https://github.com/ssandy33/regress/discussions/415) · ADR: [#416](https://github.com/ssandy33/regress/discussions/416) · Release: [v1.9.0](https://github.com/ssandy33/regress/releases/tag/v1.9.0) · Follow-up: [#424](https://github.com/ssandy33/regress/issues/424)

---

## v1.8.0 — Equity Transaction Import (2026-07-04)

**Schwab CSV imports now understand stock buys, sells, and dividends — not just options — so equity positions carry accurate share counts and cost basis, and imported shares count as valid covered-call collateral.** This is the headline milestone [v1.8.0 — Equity Transaction Import (#43)](https://github.com/ssandy33/regress/milestone/43); closes [#382](https://github.com/ssandy33/regress/issues/382), [#385](https://github.com/ssandy33/regress/issues/385), [#386](https://github.com/ssandy33/regress/issues/386), [#387](https://github.com/ssandy33/regress/issues/387), [#388](https://github.com/ssandy33/regress/issues/388), [#389](https://github.com/ssandy33/regress/issues/389), [#390](https://github.com/ssandy33/regress/issues/390). The feature shipped as integration PR [#392](https://github.com/ssandy33/regress/pull/392) (merge commit [`b4d0ad8`](https://github.com/ssandy33/regress/commit/b4d0ad8c1)); follow-on fixes for unmatched-sell surfacing, deploy hardening, the version bump, and three accessibility passes landed on `main` afterward and ride in this tag. **MINOR** bump per the [Versioning model](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) — new product surface, backward-compatible. Tagged [`v1.8.0`](https://github.com/ssandy33/regress/releases/tag/v1.8.0) at `2732bfe`.

### Added — Equity Transaction Import

- **Import stock buys, sells, and dividends from Schwab CSV exports** ([#382](https://github.com/ssandy33/regress/issues/382)) — equity positions get accurate share counts and cost basis.
- **Parser recognizes equity buy/sell + dividend rows** ([#385](https://github.com/ssandy33/regress/issues/385)) — equity rows are never silently dropped on import.
- **Weighted-average basis aggregation + realized P&L on stock sells** ([#386](https://github.com/ssandy33/regress/issues/386)).
- **Dividend income captured in the journal**, attributed to the correct ticker position ([#387](https://github.com/ssandy33/regress/issues/387)).
- **Dedup key extended** so same-day equity lots and dividends aren't collapsed into one record ([#388](https://github.com/ssandy33/regress/issues/388)).
- **Import preview shows equity row count** and renders options-only columns as N/A beside equity rows ([#389](https://github.com/ssandy33/regress/issues/389)).
- **Imported shares proven valid covered-call collateral** via end-to-end coverage ([#390](https://github.com/ssandy33/regress/issues/390)).

### Fixed

- **Import preview + result now surface unmatched sells** (AC3c/Q2) instead of dropping them silently ([#397](https://github.com/ssandy33/regress/issues/397)).
- **Accessibility:** Settings form fields associated with their labels ([#408](https://github.com/ssandy33/regress/issues/408)); Analysis sidebar controls labeled + page `<h1>` added ([#409](https://github.com/ssandy33/regress/issues/409)); option-scanner filters labeled + heading order corrected ([#410](https://github.com/ssandy33/regress/issues/410)).

### Changed — deploy & infrastructure

- **Deploy force-recreates containers and asserts the running image digest** ([#395](https://github.com/ssandy33/regress/issues/395)) — a stale container now fails the deploy instead of silently serving old code.
- **QA token-scrub no longer eats the deploy heredoc's stdin** ([#398](https://github.com/ssandy33/regress/issues/398)) — fixes silent no-op deploys.
- **Digest assertion reads `RepoDigests` from the image, not the container** ([#399](https://github.com/ssandy33/regress/issues/399)).
- **FastAPI `version` bumped to 1.8.0** + OpenAPI snapshot regenerated ([#404](https://github.com/ssandy33/regress/issues/404)) — the snapshot `info.version` diff is the deliberate release marker.

### Notes — prod safety

- **No migration required.** Equity import is additive and opt-in; no schema-forcing user action on upgrade.
- Prod promotes the **exact QA-validated GHCR digest** by registry re-tag — no rebuild (ADR #338 / #373). QA-validated backend digest `sha256:0cda6ca9…f27151e`, frontend `sha256:06aca7d4…8c039e`. Prod moves v1.7.3 → v1.8.0.

### Verification

- CI green on release commit `2732bfe` (CI run [`28278944986`](https://github.com/ssandy33/regress/actions/runs/28278944986)); QA-validated on Deploy run [`28278945090`](https://github.com/ssandy33/regress/actions/runs/28278945090), which recorded the non-expired `qa-deployed-digests` artifact `promote-prod` consumes.
- Prod Deploy run [`28725194577`](https://github.com/ssandy33/regress/actions/runs/28725194577) (release-triggered): promotion of the QA-validated digest to prod.

### Refs

Closed: [#382](https://github.com/ssandy33/regress/issues/382) · [#385](https://github.com/ssandy33/regress/issues/385) · [#386](https://github.com/ssandy33/regress/issues/386) · [#387](https://github.com/ssandy33/regress/issues/387) · [#388](https://github.com/ssandy33/regress/issues/388) · [#389](https://github.com/ssandy33/regress/issues/389) · [#390](https://github.com/ssandy33/regress/issues/390) · [#397](https://github.com/ssandy33/regress/issues/397) · [#408](https://github.com/ssandy33/regress/issues/408) · [#409](https://github.com/ssandy33/regress/issues/409) · [#410](https://github.com/ssandy33/regress/issues/410) · PR: [#392](https://github.com/ssandy33/regress/pull/392) · Milestone: [#43](https://github.com/ssandy33/regress/milestone/43) · Release: [v1.8.0](https://github.com/ssandy33/regress/releases/tag/v1.8.0)

---

## v1.7.3 — Deploy & QA hardening (2026-06-20)

**Closes the deploy-provenance gap flagged on v1.7.2 and routes expiration-urgency actions to a real decision screen.** This is the first release where prod promotes the *exact* QA-validated image digest instead of rebuilding (ADR #338 / #373) — the byte-for-byte QA→prod guarantee the v1.7.2 notes said "did not hold" now holds. Plus two user-visible surfaces (expiration "Review legs" → decision screen, seamless QA data refresh) and a deploy-host hardening bundle. Anchored to milestone [v1.7.3 — Deploy & QA hardening (#47)](https://github.com/ssandy33/regress/milestone/47); closes [#366](https://github.com/ssandy33/regress/issues/366), [#367](https://github.com/ssandy33/regress/issues/367), [#369](https://github.com/ssandy33/regress/issues/369), [#370](https://github.com/ssandy33/regress/issues/370), [#371](https://github.com/ssandy33/regress/issues/371), [#373](https://github.com/ssandy33/regress/issues/373), [#375](https://github.com/ssandy33/regress/issues/375). Shipped as integration PR [#378](https://github.com/ssandy33/regress/pull/378) (squash-merge, merge commit [`659b65d`](https://github.com/ssandy33/regress/commit/659b65d99b267f20a06b5163482515069465d422)). **PATCH** on the v1.7 line per the [Versioning model](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) — UX fixes + deploy/infra hardening, no new product surface. Tagged [`v1.7.3`](https://github.com/ssandy33/regress/releases/tag/v1.7.3).

### Changed — user-visible

- **Expiration-urgency "Review legs" now opens a decision screen** ([#375](https://github.com/ssandy33/regress/issues/375)) — the action previously dead-ended on the Journal table; it now routes straight to the buy-to-close / roll decision flow for the expiring position.
- **QA data refreshes without bouncing the frontend** ([#367](https://github.com/ssandy33/regress/issues/367)) — reseeding QA data updates in place; the frontend container no longer restarts during a refresh, so the app stays up.

### Changed — deploy & infrastructure

- **Prod promotes the QA-validated digest instead of rebuilding** ([#373](https://github.com/ssandy33/regress/issues/373), [ADR #338](https://github.com/ssandy33/regress/discussions/338)) — `promote-prod` downloads the `qa-deployed-digests` artifact recorded by the QA Deploy run for the release commit, re-tags those exact `@sha256:` digests to prod, asserts equality (`Prod promotion verified: backend … == …`), and **fails closed** if the artifact is missing. Rebuild is forbidden. This release is the first to exercise the corrected path — directly closing the v1.7.2 provenance caveat.
- **Deploy smoke gate now checks backend health** ([#370](https://github.com/ssandy33/regress/issues/370)) — the gate previously only verified the frontend page rendered; it now also asserts backend health, closing the gap that required manual backend verification on prior releases.
- **QA auto-seed result is visible in the deploy log** ([#366](https://github.com/ssandy33/regress/issues/366)) — at-a-glance confirmation the QA reseed ran.
- **Docker build cache reclaimed during deploy** ([#369](https://github.com/ssandy33/regress/issues/369)) — prevents disk-full outages on the deploy host.
- **Low-disk-headroom alerting** ([#371](https://github.com/ssandy33/regress/issues/371)) — alerts on the deploy host at ~85% utilization before it becomes an outage.

### Notes — prod safety

- **No migration required.** The user-visible changes (#375 routing, #367 refresh behavior) are UI/deploy-behavior only — no schema or migration change. The deploy/infra bundle (#366/#369/#370/#371/#373) is pipeline-only.
- #380 (QA seed-scrub) and #381 (cryptography bump) on `main` are **not** part of this release — they merged after #378 as separate v1.7.x patches under milestone #46 and ship later. v1.7.3 is tagged at the #378 merge commit `659b65d`.

### Verification

- CI green on the release commit `659b65d` (CI run [`27814162605`](https://github.com/ssandy33/regress/actions/runs/27814162605) + CodeQL success); QA-validated (`/api/health` 200, QA Deploy [`27814162642`](https://github.com/ssandy33/regress/actions/runs/27814162642) recorded the `qa-deployed-digests` artifact). The `Frontend Playwright (shakedown)` job is the known intermittent flake and did not block the QA deploy.
- Prod Deploy run [`27894555114`](https://github.com/ssandy33/regress/actions/runs/27894555114): **green end-to-end** — first run of the corrected #373 path. `promote-prod` **succeeded** (downloaded the `qa-deployed-digests` artifact from the QA Deploy run, re-tagged the recorded `@sha256:` digests, asserted equality — the job fails closed on any mismatch or missing artifact, so success means the `Prod promotion verified: backend … == …` assertion passed; **no rebuild**), `deploy-prod` **succeeded** (pulled the QA-validated digest). Prod healthy post-cutover: `https://regression.shawnjsandy.com/api/health` → **200** `{"status":"ok"}`, Axiom logging flushing cleanly. QA-validated backend digest: `sha256:861f7d08…c1353d`; frontend: `sha256:b9156dc2…e9c94b`. (The aggregated run-log archive was not yet retrievable at release time to quote the literal `Prod promotion verified` line — the job outcome + fail-closed semantics confirm it.)

### Refs

Closed: [#366](https://github.com/ssandy33/regress/issues/366) · [#367](https://github.com/ssandy33/regress/issues/367) · [#369](https://github.com/ssandy33/regress/issues/369) · [#370](https://github.com/ssandy33/regress/issues/370) · [#371](https://github.com/ssandy33/regress/issues/371) · [#373](https://github.com/ssandy33/regress/issues/373) · [#375](https://github.com/ssandy33/regress/issues/375) · ADR: [#338](https://github.com/ssandy33/regress/discussions/338) · PR: [#378](https://github.com/ssandy33/regress/pull/378) · Milestone: [#47](https://github.com/ssandy33/regress/milestone/47) · Release: [v1.7.3](https://github.com/ssandy33/regress/releases/tag/v1.7.3)

---

## v1.7.2 — Covered-call decision language + leg-panel polish (2026-06-19)

**Sharpens the buy-to-close decision surfaces for the wheel, plus internal QA/test-infra hardening.** Three user-visible fixes found during QA validation of the v1.7 surfaces — strategy-aware "called away" wording, a bridge link to the full analysis, and removal of the trade-execution button that didn't belong in a decision-support tool — alongside two behavior-neutral internal hardening tracks. Anchored to milestone [v1.7.2 — QA test-data mechanism hardening (#45)](https://github.com/ssandy33/regress/milestone/45); closes [#360](https://github.com/ssandy33/regress/issues/360), [#362](https://github.com/ssandy33/regress/issues/362), [#363](https://github.com/ssandy33/regress/issues/363), [#364](https://github.com/ssandy33/regress/issues/364), [#355](https://github.com/ssandy33/regress/issues/355). Shipped as integration PR [#365](https://github.com/ssandy33/regress/pull/365) (squash-merge, merge commit [`40a0148`](https://github.com/ssandy33/regress/commit/40a0148a2e793e59227b3214b4257c4c3467c2d5)). **PATCH** on the v1.7 line per the [Versioning model](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) — UX/terminology fixes + internal infra, no new product surface. Tagged [`v1.7.2`](https://github.com/ssandy33/regress/releases/tag/v1.7.2); prod cutover ran green on Deploy run [`27805880101`](https://github.com/ssandy33/regress/actions/runs/27805880101), all prod containers confirmed `Up (healthy)`.

### Changed — user-visible

- **Covered-call BTC analysis now says "called away," not "assigned"** ([#363](https://github.com/ssandy33/regress/issues/363)) — strategy-aware terminology: a short call going ITM is described as the shares being **called away**; a cash-secured put is still **assigned**. The wording now matches the actual mechanics of each leg.
- **"See full analysis →" bridge link from the inline leg panel** ([#362](https://github.com/ssandy33/regress/issues/362)) — the quick inline "Review" panel on a leg now links straight to the full buy-to-close decision screen, closing the decision-view gap.

### Removed — user-visible

- **The "buy to close" action button is gone from the decision surfaces** ([#364](https://github.com/ssandy33/regress/issues/364)) — regress is decision-support + journaling, not trade execution. **"Open in Journal" remains** so a decision can still be recorded after acting in the broker. Supersedes the earlier relabel.

### Added — internal (QA-only / infra)

- **QA test-data mechanism hardening** ([#360](https://github.com/ssandy33/regress/issues/360), [ADR #359](https://github.com/ssandy33/regress/discussions/359)) — `seed-qa` is now an authoritative **full-reset, test-only** QA source (prod-guarded: wipes positions/trades/stubs only, preserves settings/sessions/watchlist); the prod-snapshot restore is retired for QA; auto-seed is reliable + visible (a `seeded=N` gate fails the deploy on mismatch); a qa-frontend cache-bust makes seeded data render without a manual restart. **Gated to QA — no prod behavior change.**
- **Test-traceability infrastructure** ([#355](https://github.com/ssandy33/regress/issues/355), [ADR #356](https://github.com/ssandy33/regress/discussions/356)) — `ac` pytest marker + AC-IDs, an issue-body-derived AC registry with offline sync, a generated `TEST-MATRIX.md` (13/13 covered), and CI drift + coverage gates. Internal tooling only.

### Notes — prod safety + deploy provenance

- **Behavior-neutral on prod.** Both internal tracks (#360 QA seeding, #355 traceability) are QA/CI-only; the prod path emits no new behavior. The three user-visible changes (#362/#363/#364) are UX/terminology only — no schema or migration change.
- **No migration required.**
- **Deploy-provenance caveat (follow-up needed).** Despite the [ADR #338](https://github.com/ssandy33/regress/discussions/338) intent that prod promote the *exact recorded QA digest*, the release-event Deploy run **rebuilt** the images from commit `40a0148` rather than re-tagging the digest recorded by the QA push run — so the backend digest promoted to prod (`sha256:aad11ef…`) differs from the QA-validated backend digest (`sha256:bdf529…`). Same source commit, prod confirmed healthy, but the byte-for-byte QA→prod guarantee did not hold on this run. The frontend image is build-time env-agnostic per ADR #338 so its rebuild is equivalent. Tracked for the deploy-hardening follow-up (#369/#370/#371 lane).

### Verification

- CI green on the release commit `40a0148` (CI + CodeQL + QA Deploy all success); QA-validated (full-reset seed confirmed, #362/#363/#364 eyeballed live on QA).
- Prod Deploy run [`27805880101`](https://github.com/ssandy33/regress/actions/runs/27805880101): `promote-prod` + `deploy-prod` green. **Backend explicitly confirmed `Up (healthy)`** on the box (the smoke gate only checks the frontend page — #370 gap — so backend health was verified directly), frontend healthy, prod disk 56% (post-RCA-#368 cleanup, no pressure).

### Refs

Closed: [#360](https://github.com/ssandy33/regress/issues/360) · [#362](https://github.com/ssandy33/regress/issues/362) · [#363](https://github.com/ssandy33/regress/issues/363) · [#364](https://github.com/ssandy33/regress/issues/364) · [#355](https://github.com/ssandy33/regress/issues/355) · ADRs: [#359](https://github.com/ssandy33/regress/discussions/359), [#356](https://github.com/ssandy33/regress/discussions/356) · PR: [#365](https://github.com/ssandy33/regress/pull/365) · Milestone: [#45](https://github.com/ssandy33/regress/milestone/45) · Release: [v1.7.2](https://github.com/ssandy33/regress/releases/tag/v1.7.2)

---

## v1.7.1 — QA test-data seeding + deterministic stub pricing (2026-06-18)

**Internal test-infrastructure release — no product surface change, behavior-neutral on prod.** Gives QA ([qa.regression.shawnjsandy.com](https://qa.regression.shawnjsandy.com)) a repeatable, prod-safe way to seed the position archetypes that exercise the v1.7.0 covered-call surfaces, so future releases can be acceptance-tested on QA *before* promotion to prod instead of being eyeballed against real prod positions. Anchored to milestone [v1.7.1 (#44)](https://github.com/ssandy33/regress/milestone/44); closes [#349](https://github.com/ssandy33/regress/issues/349). Shipped as integration PR [#351](https://github.com/ssandy33/regress/pull/351) (squash-merge, merge commit [`420cdb9`](https://github.com/ssandy33/regress/commit/420cdb9ab5a45f5fb914dd5123c237d24790de58)). **PATCH** on the v1.7 line per the [Versioning model](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) — internal test infra, no product change. Tagged [`v1.7.1`](https://github.com/ssandy33/regress/releases/tag/v1.7.1); prod cutover ran green on Deploy run [`27746388917`](https://github.com/ssandy33/regress/actions/runs/27746388917) (`promote-prod` re-tagged the recorded QA digest, `deploy-prod` pulled it + smoke gate HTTP 200).

### Added — QA only

- **`seed-qa` CLI** ([#349](https://github.com/ssandy33/regress/issues/349)) — `python -m app.cli seed-qa` seeds 7 synthetic position archetypes (SEEDA–SEEDG) covering the v1.7.0 surfaces: [#318](https://github.com/ssandy33/regress/issues/318) assignment-risk depth (High / Watch / Low), [#319](https://github.com/ssandy33/regress/issues/319) BTC decision panel (populated + degraded `—`), and [#320](https://github.com/ssandy33/regress/issues/320) per-share basis. Idempotent (tagged delete-then-reseed via a sentinel in `Position.notes`, non-destructive to manual QA rows), `--dry-run`, non-zero exit on any archetype failure.
- **Deterministic stub-pricing layer** — #318/#319 compute from a live Schwab feed QA doesn't have, so a QA-gated `StubSchwabClient` now supplies Schwab-shaped synthetic quotes/marks and the *priced* (not just degraded) states render on QA. This makes the `pricing_source="stub"` value already frozen in the OpenAPI schema reachable — **QA-only**, not a contract change (the two stub tables are internal, no route-shape change).
- **Auto-seed on QA deploy** — every merge-to-main QA deploy re-runs `seed-qa`, keeping QA populated for acceptance testing.

### Notes — prod safety

- **Behavior-neutral on prod.** `docker-compose.prod.yml` sets `APP_ENV=production` and never sets `PRICING_MODE` (defaults to `live`), so `StubSchwabClient` is unreachable and `pricing_source="stub"` cannot be emitted on prod. `assert_seed_allowed()` hard-blocks `seed-qa` under `APP_ENV=production` before any DB write. The QA auto-seed deploy step is gated to `environment=qa` and never runs on the prod path.
- **No migration required.** `SchwabClient` re-exported in `dashboard.py` / `btc_detail.py` so all 45 existing monkeypatch targets keep working unchanged.

### Known limitation — follow-up in v1.7.2

The QA seeding **mechanism** still needs hardening — tracked as [#360](https://github.com/ssandy33/regress/issues/360) (per [ADR #359](https://github.com/ssandy33/regress/discussions/359)) in milestone **v1.7.2 — QA test-data mechanism hardening**: retire the prod-snapshot restore in favor of a full-reset test-only synthetic seed as the sole QA data source, make auto-seed reliable + visible in the deploy log, and add a cache bust so seeded data renders immediately. Until #360 lands, treat QA seed state as best-effort — confirm the 7 SEED* archetypes are present before an acceptance pass.

### Verification

- 29 new tests (18 unit / 11 integration); classifier + tdd_red gates clean. Backend suite green (1261 unit / 545 integration).
- Prod deploy promoted the byte-identical QA-validated GHCR digest (re-tag, no rebuild — [ADR #338](https://github.com/ssandy33/regress/discussions/338)); smoke gate on `/auth/signin` returned HTTP 200, all prod containers healthy.

### Refs

Closed: [#349](https://github.com/ssandy33/regress/issues/349) · Follow-up: [#360](https://github.com/ssandy33/regress/issues/360) ([ADR #359](https://github.com/ssandy33/regress/discussions/359)) · PR: [#351](https://github.com/ssandy33/regress/pull/351) · Milestone: [#44](https://github.com/ssandy33/regress/milestone/44) · Release: [v1.7.1](https://github.com/ssandy33/regress/releases/tag/v1.7.1)

---

## v1.7.0 — Covered Call decision support (2026-06-15)

**Covered-call decision support for the wheel: assign-vs-close-vs-roll, made legible.** Three changes to the short-call surfaces — assignment risk that no longer lies on deep-ITM strikes, a buy-to-close decision-math panel, and per-share cost basis in the Positions table. Anchored to milestone [v1.7.0 (#37)](https://github.com/ssandy33/regress/milestone/37); three issues built in parallel on isolated worktrees off `feat/v1.7.0`, merged in dependency order #318 → #319 → #320, shipped as the single integration PR [#348](https://github.com/ssandy33/regress/pull/348) (squash-merge, merge commit [`e69c7f0`](https://github.com/ssandy33/regress/commit/e69c7f005576b1af94a2465ff368c5124cdf91b3)). **MINOR** on the v1 line — first themed feature release after the v1.6.x deploy line, per the [Versioning model](https://github.com/ssandy33/regress/wiki/Roadmap#versioning). Tagged [`v1.7.0`](https://github.com/ssandy33/regress/releases/tag/v1.7.0).

### Added

- **BTC Analysis panel on the buy-to-close detail view** ([#319](https://github.com/ssandy33/regress/issues/319)) — see the buy-to-close math at a glance: intrinsic/extrinsic decomposition, a breakeven line, and an assign-vs-close scenario table at fixed −10% / Flat / +5% / +10% price offsets. New `BtcAnalysis` / `BtcAnalysisScenario` response schemas (`response_model=`, OpenAPI snapshot + `frontend/api/generated/types.ts` regenerated). Scoped strictly to the BTC detail view.
- **Per-share cost basis in the Positions table** ([#320](https://github.com/ssandy33/regress/issues/320)) — broker and adjusted cost basis now render per-share (both render sites), lined up with the per-share Current column so the two are finally comparable. Additive `broker_cost_basis_per_share` / `adjusted_cost_basis_per_share` on `PositionResponse` (single source of truth, `round(total/shares, 4)`); `shares == 0` renders as `—`. Additive-only — no breaking change.

### Changed

- **The misleading `-1187%` "% premium captured" tile is gone** ([#319](https://github.com/ssandy33/regress/issues/319)) — replaced by "Extrinsic % of mid"; the raw value survives as a muted footnote. Scoped to the BTC detail view.

### Fixed

- **Assignment risk no longer reads "Low" on deep-ITM short calls** ([#318](https://github.com/ssandy33/regress/issues/318), P1 bug) — the model was depth-blind: a deep-in-the-money short call past the 14-DTE window showed "Low". It's now delta-primary depth (`abs(delta) ≥ 0.80` deep, `≥ 0.60` moderate) with a moneyness-% fallback for illiquid strikes; final bucket = `max(timing, depth)`. The F $14.50C @ 17 DTE / delta ≈ 0.93 case now correctly reads **High**. No API shape change.

### Notes

- **Roll-comparison ([#347](https://github.com/ssandy33/regress/issues/347)) is a planned fast-follow, not in this release.** Comparing a roll (close-and-reopen economics: net credit + new breakeven against live chain quotes) was deliberately carved out of #319 as a net-new algorithm and sequenced as a fast-follow. Issue stays open.
- **No migration required.** Additive surfaces only; no user action on upgrade.
- **Shared option-leg contract.** #318 owns the leg-index refactor (`build_option_leg_index` / `resolve_leg_delta`, adds `delta` / `delta_source` / `assignment_depth` leg fields); #319 is a pure consumer (zero new fetch). `build_option_mark_index` kept byte-compatible for existing callers.

### Verification

- Backend suite on the merged branch: **1775 passed, 64 skipped**.
- Playwright e2e: #319 panel 19 passed (incl. tie-state), #320 per-share 25 passed. OpenAPI snapshot + generated TS types: no drift post-merge.
- All three branches passed Phase 5 review (finapp-code-reviewer) clean; #319 review-polish (tie-state render, unused prop) applied.

### Refs

Closed: [#318](https://github.com/ssandy33/regress/issues/318), [#319](https://github.com/ssandy33/regress/issues/319), [#320](https://github.com/ssandy33/regress/issues/320) · Fast-follow: [#347](https://github.com/ssandy33/regress/issues/347) · PR: [#348](https://github.com/ssandy33/regress/pull/348) · Milestone: [#37](https://github.com/ssandy33/regress/milestone/37) · Release: [v1.7.0](https://github.com/ssandy33/regress/releases/tag/v1.7.0)

---

## v1.6.5 — Image-pinned promotion (GHCR) (2026-06-14)

**Deploys now ship the exact artifact CI built, and prod runs the same bytes QA validated.** This release rewires *how* code reaches the servers — build-once-in-CI → push to GHCR → pull-by-digest — replacing the old build-on-the-box model. No app, API, or schema change. Anchored to the [Image-pinned deploys milestone (#41)](https://github.com/ssandy33/regress/milestone/41) and [ADR #338](https://github.com/ssandy33/regress/discussions/338); the registry-pinned-deploy half of epic [#324](https://github.com/ssandy33/regress/issues/324) plus its five sub-issues. Shipped as integration PR [#345](https://github.com/ssandy33/regress/pull/345) (squash-merge, auto-closed all six issues) followed by hotfix PR [#346](https://github.com/ssandy33/regress/pull/346); tagged on main HEAD [`c353385`](https://github.com/ssandy33/regress/commit/c353385a047cf58647917d73a035b101126e5eee). PATCH on the v1.6 line per the [Versioning model](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) (deploy-mechanics only). First release cut under the **build-once → digest-promote** model: QA was validated live on Deploy run [`27493667987`](https://github.com/ssandy33/regress/actions/runs/27493667987) (pull-by-digest + smoke gate green) before the prod release was published, and the prod cutover ran green on Deploy run [`27493935488`](https://github.com/ssandy33/regress/actions/runs/27493935488) (`promote-prod` re-tagged the recorded QA digest, `deploy-prod` pulled it + passed the smoke gate).

### Changed — deploy mechanics

- **Build once in CI, deploy that exact artifact** ([#340](https://github.com/ssandy33/regress/issues/340)) — CI builds the frontend + backend images and pushes them to GHCR. Deploys pull those images **by digest** ([#341](https://github.com/ssandy33/regress/issues/341)) — the box no longer builds anything itself. Ends the "green in CI, breaks on the box" drift class.
- **Prod runs the same bytes QA validated** ([#342](https://github.com/ssandy33/regress/issues/342)) — promotion to prod is a registry **re-tag of the QA-validated digest**, never a rebuild. The artifact QA smoke-tested is byte-for-byte what prod serves.
- **Post-deploy smoke gate** ([#343](https://github.com/ssandy33/regress/issues/343)) — a deploy now fails fast if the freshly-deployed app doesn't actually serve. No more silent half-deploys.
- **Deploy-aware weekly GHCR retention prune** ([#344](https://github.com/ssandy33/regress/issues/344)) — a scheduled Action prunes old images while protecting digests still referenced by a live deploy.

### Fixed

- **Deploy `startup_failure` on the GHCR push** ([#346](https://github.com/ssandy33/regress/pull/346)) — the reusable-workflow permission cap blocked the called `ci.yml` build job from pushing to GHCR. `deploy.yml`'s `ci` job now grants `packages: write`. Without this the first push-to-main after the rewrite produced a 0-job `startup_failure`.

### Deploy model (recap)

`push to main` → CI build + push to GHCR → `deploy-qa` pulls by digest → post-deploy smoke gate → `record-qa-digest`. Publishing a release fires `promote-prod` (re-tag the recorded QA digest to the release tag) → `deploy-prod` (pull the promoted digest + smoke gate). Prod jobs only run on `release: published`.

### Notes

- **Known follow-up (non-blocking).** Three CodeRabbit findings to pin GitHub Actions to commit SHAs were deferred to a future repo-wide workflow-hardening pass.
- **No migration required.** Operational change only; no user action on upgrade.

### Refs

- Epic: [#324](https://github.com/ssandy33/regress/issues/324) · Sub-issues: [#340](https://github.com/ssandy33/regress/issues/340), [#341](https://github.com/ssandy33/regress/issues/341), [#342](https://github.com/ssandy33/regress/issues/342), [#343](https://github.com/ssandy33/regress/issues/343), [#344](https://github.com/ssandy33/regress/issues/344) · ADR: [#338](https://github.com/ssandy33/regress/discussions/338) · Release: [v1.6.5](https://github.com/ssandy33/regress/releases/tag/v1.6.5)

---

## v1.6.4 — Deploy hardening (2026-06-14)

**Sign-in robustness, healthcheck honesty, and two backend reliability fixes.** Anchored to the [Deploy hardening milestone (#39)](https://github.com/ssandy33/regress/milestone/39); four issues, four commits, shipped as the single integration PR ([#339](https://github.com/ssandy33/regress/pull/339)), squash-merged 2026-06-14, merge commit [`08db9b8`](https://github.com/ssandy33/regress/commit/08db9b8a716ee7ce7139e972d5532347aa9f662f). PATCH on the v1.6 line per the [Versioning model](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) (deploy/ops + bugfix theme, no user-facing feature). First release cut under the **main→QA, release→prod** promotion model: the #232 healthcheck change was validated live on the QA stack (qa-frontend `Up (healthy)`, probe exit codes `0 0 0`, `/auth/signin`→200 / `/`→307) before the prod release was published.

### Fixed

- **Sign-in no longer renders a dead GitHub button** ([#335](https://github.com/ssandy33/regress/issues/335)) — with `NEXTAUTH_SECRET` set but `GITHUB_ID`/`GITHUB_SECRET` blank (the QA default), the page rendered a "Sign in with GitHub" button that handed off with an empty `client_id` and 404'd. `page.jsx` is now a server component that reads the server-only creds and passes a non-secret `githubConfigured` boolean to a client `SignInForm`; when false it shows a "GitHub OAuth is not configured for this environment" notice. An operator-facing startup warning is emitted in `auth.js` when creds are half-configured. The middleware enforcement gate (keyed on `NEXTAUTH_SECRET` alone) is unchanged.
- **Schwab credential precedence is now per-field, env-wins** ([#221](https://github.com/ssandy33/regress/issues/221)) — `get_schwab_credentials()` only short-circuited when *both* env vars were set; with exactly one set, the DB-fallback branch let a stale `app_settings` row clobber the env-supplied half. The DB is now consulted only for a half the env didn't supply, mirroring `get_fred_api_key` / `get_slack_webhook_url`.
- **Watchlist `add_ticker` is now atomic** ([#326](https://github.com/ssandy33/regress/issues/326)) — a present-check-then-insert race meant two concurrent adds of the same new ticker could both pass the existence check and race to a duplicate `INSERT`, surfacing a 500. The insert is now wrapped in `try/except IntegrityError: db.rollback()` → idempotent no-op (ORM-portable, no dialect-specific `ON CONFLICT`).

### Ops note — frontend healthcheck now probes `/auth/signin` ([#232](https://github.com/ssandy33/regress/issues/232))

- The Docker frontend healthcheck now probes **`/auth/signin`** (a real, middleware-excluded page that returns **200** in both auth-on and auth-off deployments) instead of **`/`** (a **307** redirect that passed `< 400` the instant Next.js was listening — so a dead app reported healthy, [#229](https://github.com/ssandy33/regress/issues/229)). Applied identically to `docker-compose.prod.yml` and `docker-compose.qa.yml`.
- **Revert boundary:** the change is the isolated `/auth/signin` healthcheck lines in `docker-compose.{prod,qa}.yml`. A too-strict probe could mark a working frontend unhealthy — watch the first prod deploy's `docker compose ps` health state; if it flaps, revert just those lines without touching the other three fixes.
- **Scope guard:** a server-side HTTP probe proves the served HTML is a real page, NOT client hydration — #229-class hydration failures remain out of scope (the CI e2e lane).

### Verification

- **Backend:** `1632 passed, 59 skipped`; classifier ✅, `tdd_red` gate ✅, OpenAPI snapshot ✅ (no route-shape changes).
- **QA gate (pre-prod):** live QA stack confirmed `qa-frontend` / `qa-backend` both `Up (healthy)`; running container healthcheck command is the `/auth/signin` probe with recent exit codes `0 0 0`; externally `/auth/signin`→200, `/`→307.

---

## v1.6.3 — QA live-rollout fixes (2026-06-12)

**A bundle of three ops-script bugs surfaced during the live QA-environment rollout on the VPS earlier today (post-v1.6.2).** All three are fixed with regression tests. Deploy/ops tooling only: no user-facing app change, no API or schema change. Released as a PATCH on the v1.6 line per the [Versioning model](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) (fix bundle for v1.6.2's QA rollout). Two issues closed ([#332](https://github.com/ssandy33/regress/issues/332), high; [#334](https://github.com/ssandy33/regress/issues/334), critical), single PR ([#333](https://github.com/ssandy33/regress/pull/333)), squash-merged 2026-06-12, merge commit [`9fc16e0`](https://github.com/ssandy33/regress/commit/9fc16e0c02e8110b1dabc48e82206d90dcbc64db).

### Fixed

- **CRITICAL — cross-environment traffic bleed** ([#334](https://github.com/ssandy33/regress/issues/334)) — the prod Caddy was round-robining live production traffic into the QA backend/frontend because the QA service names collided with prod on the shared external `caddy_net` network. Backend and frontend now **leave `caddy_net`** in `docker-compose.prod.yml` / `docker-compose.qa.yml`, so prod and QA can no longer cross-route. Mitigated live the same day by disconnecting the QA stack from `caddy_net` (window 2026-06-12 ~08:25–08:45 UTC, ~20 min exposure); this release makes the fix permanent in the compose definitions.
- **prod backups refuse to guess the volume** ([#332](https://github.com/ssandy33/regress/issues/332)) — `deploy/backup.sh` selected the SQLite volume with a loose `grep sqlite_data | head -1`, which — now that the QA volume exists — matched `regress-qa_qa_sqlite_data` first (`-` sorts before `_`) and **would have backed up the QA database instead of prod.** Now uses an exact prod-volume name match plus a refuse-to-guess guard that restarts the backend and exits non-zero if the prod volume isn't found.
- **QA DB refresh scrubs Schwab tokens** ([#332](https://github.com/ssandy33/regress/issues/332)) — `deploy/qa-refresh-db.sh` restores a prod snapshot into QA; prod snapshots carry encrypted Schwab tokens in `app_settings`, and the backend's fail-closed startup check raised `EncryptionKeyMissing` (QA's intended degraded mode), which bricked qa-backend. The restore now scrubs the four `ENCRYPTED_SETTING_KEYS` rows before restart so qa-backend boots degraded as intended (and prod's encrypted secrets no longer live in the QA volume). A regression test imports `ENCRYPTED_SETTING_KEYS` from `app.services.encryption` so the script's DELETE list and the canonical key list cannot drift.
- **`python` → `python3` on the host** ([#332](https://github.com/ssandy33/regress/issues/332)) — the VPS has no bare `python` binary; snapshot auto-selection now uses `python3`.

### Notes

- **No cert wipe this release.** `deploy/Caddyfile` did not change, so unlike v1.6.2 this deploy did not wipe `caddy_data` or re-issue TLS certs. `docker-compose.prod.yml` did change (backend/frontend leave `caddy_net`) → prod containers recreated on deploy. Prod verified healthy post-deploy: `https://regression.shawnjsandy.com` → 307 `/dashboard`, `/api/health` → `{"status":"ok"}`.
- **QA intentionally offline (502).** The QA environment is offline until the post-release VPS redeploy, which the orchestrator runs immediately after this release. Expected state, not a regression.

---

## v1.6.2 — QA environment (2026-06-12)

**A dedicated QA environment, stood up as a second Docker Compose stack on the same VPS as prod.** `regress-qa` runs backend + frontend only, served at `qa.regression.shawnjsandy.com`; the existing prod Caddy terminates TLS for the QA subdomain and reverse-proxies to the QA containers across a shared external `caddy_net` network. This is the same-VPS precursor to a future dedicated QA host ([#324](https://github.com/ssandy33/regress/issues/324)) — every artifact is forward-portable. Infra/deploy tooling only: no user-facing app change, no API or schema change. Released as a PATCH on the v1.6 line per the [Versioning model](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) (interleaved point release, no themed milestone). Single issue closed ([#330](https://github.com/ssandy33/regress/issues/330)), single PR ([#331](https://github.com/ssandy33/regress/pull/331)), squash-merged 2026-06-12, merge commit [`f55ce7f`](https://github.com/ssandy33/regress/commit/f55ce7f1fc7b8c848ac52bd1b57b43b70794e2b5).

### Added

- **QA compose stack** (`docker-compose.qa.yml`) — backend + frontend only (no Caddy/Loki/Grafana), namespaced volume `regress-qa_qa_sqlite_data`, tighter memory caps (backend 384M / frontend 192M), Axiom-only observability on a dedicated dataset (`regression-tool-qa`), Schwab in degraded mode.
- **QA site block on prod Caddy** (`deploy/Caddyfile`, `docker-compose.prod.yml`) + shared external `caddy_net` network so the single prod Caddy can serve `qa.<domain>` across both stacks.
- **Operator tooling** — `deploy/qa-deploy.sh` (deploy/update the QA stack), `deploy/qa-refresh-db.sh` (idempotent in-place restore of the QA DB from the latest prod snapshot), `backend/scripts/qa_snapshot.py` (snapshot helper), `deploy/qa/README.md` runbook + `deploy/qa/.env.template`.
- **Tests + CI** — 23 unit tests covering the QA compose config + a `qa-compose-validate` CI job.

### Notes

- **TLS cert re-issuance (completed).** Because `deploy/Caddyfile` changed, this release's prod deploy wiped the `caddy_data` volume and re-issued **all** TLS certs (prod + qa). The prod deploy ran green and prod was verified healthy post-deploy: `https://regression.shawnjsandy.com` serves a fresh valid Let's Encrypt cert (expires 2026-09-10) and `/api/health` returns `ok`.
- **Remaining manual rollout (post-tag gates).** The QA environment is **not live yet**. Until the operator runs the rollout steps, `qa.regression.shawnjsandy.com` returns a Caddy **502** — expected, the QA upstream containers don't exist until deployed. DNS (both domains) and `caddy_net` already exist on the box, and the prod deploy that activates the QA Caddy block already ran via this release. Remaining operator steps: (1) create the QA GitHub OAuth app with callback `https://qa.regression.shawnjsandy.com/api/auth/callback/github`, (2) clone the repo to `/root/regress-qa` and create its `.env` from `deploy/qa/.env.template` (fresh `NEXTAUTH_SECRET`, `AXIOM_DATASET=regression-tool-qa`, no Schwab key), (3) `bash deploy/qa-deploy.sh`, (4) `bash deploy/qa-refresh-db.sh`. Full runbook: `deploy/qa/README.md`.

---

## v1.6.1 — Watchlist promoted to top-level nav item (2026-06-03)

**UX follow-up to the v1.6.0 watchlist gate.** The watchlist now has a dedicated `/watchlist` page reachable from a **top-level nav item** (between Options and Journal) instead of living buried in a Settings tab. The old Settings → Watchlist tab is removed so there's a single home for it. Frontend-only patch; no API, schema, or behavior change to the gate itself. Single issue closed ([#327](https://github.com/ssandy33/regress/issues/327)), single integration branch `feat/v1.6.1`, single PR ([#328](https://github.com/ssandy33/regress/pull/328)), squash-merged 2026-06-03, merge commit [`58ad024`](https://github.com/ssandy33/regress/commit/58ad0245314a617ef15627b67e0ff1a93042cddf).

### Added

- **Top-level Watchlist nav item + dedicated `/watchlist` page** ([#327](https://github.com/ssandy33/regress/issues/327)) — the watchlist is now reachable directly from the top nav (positioned between Options and Journal), backed by a new `frontend/app/watchlist/page.jsx` route + `WatchlistPage` component. No longer requires navigating into Settings.

### Changed

- **Top nav now shows an active-state highlight** on the current page — small consistency polish that landed with the nav-item addition.

### Removed

- **Settings → Watchlist tab removed** — the watchlist now has a single home (the top-level page), so the Settings tab was dropped to avoid two entry points.

### Notes

- **Phase 5.5 review.** CodeRabbit reviewed (rate limit had reset): **1 trivial nitpick, 0 actionable.** The nitpick (a redundant `ssr:false`) was triaged and **rejected** for consistency with sibling pages; rationale documented in a PR comment.
- **Version bump.** `FastAPI(version=...)` bumped `1.6.0` → `1.6.1` to keep the API version aligned with the release tag, even though the change is frontend-only. Only `info.version` changed in `backend/openapi/openapi.json`, the expected diff per CLAUDE.md.
- **Non-required `Frontend Playwright (shakedown)` check** is `continue-on-error` and not a merge gate; all required checks (backend-unit, backend-integration, frontend lint+build, CodeQL/Analyze) were green on the tagged commit.

---

## v1.6.0 — Watchlist (approved-universe gate) (2026-06-03)

**First themed MINOR on the v1.6 line — the watchlist gate.** A persisted list of approved underlyings that the options scanner filters against, so the scanner only surfaces names the trader has already decided they'd own. This ships the *find*-half gate of the [Disciplined opportunity funnel](https://github.com/ssandy33/regress/wiki/Strategy#disciplined-opportunity-funnel) pillar. Implements [PRD #213 — Watchlist Feature](https://github.com/ssandy33/regress/discussions/213) (the approved-universe **gate** only; the scored Opportunities dashboard [#154](https://github.com/ssandy33/regress/issues/154) stays iceboxed pending IV-rank computation + persisted scanner output). **Closes [milestone #36 — V1.6 — Watchlist (approved-universe gate)](https://github.com/ssandy33/regress/milestone/36).** Three issues closed ([#321](https://github.com/ssandy33/regress/issues/321), [#322](https://github.com/ssandy33/regress/issues/322), [#323](https://github.com/ssandy33/regress/issues/323)), single integration branch `feat/v1.6.0`, single PR ([#325](https://github.com/ssandy33/regress/pull/325)), squash-merged 2026-06-03, merge commit [`2949743`](https://github.com/ssandy33/regress/commit/29497431ac132649e35ffd8a8c630cb24c3d2914).

### Added

- **Watchlist tab in Settings** ([#323](https://github.com/ssandy33/regress/issues/323)) — add / remove / view your approved underlyings. New `WatchlistSection.jsx` under Settings.
- **Watchlist data model + REST API** ([#321](https://github.com/ssandy33/regress/issues/321)) — new Internal endpoints under `/api/watchlist` (add / remove / list) with persistence. `response_model` enforced per the API contract discipline; the new `POST /api/watchlist` is registered in the OpenAPI snapshot's Group E contract exclusions.

### Changed

- **Options scanner now filters to the watchlist** ([#322](https://github.com/ssandy33/regress/issues/322)) — the scanner only surfaces candidates for approved tickers. An **empty watchlist returns an explanatory empty result, not an error** — the gate reads as working rather than broken.

### Notes

- **Scope is deliberately the gate, not the dashboard.** PRD #213 keeps V1.6 minimal (add/remove/list + scanner pre-filter). Per-ticker metadata and signals are deferred; the scored Opportunities section ([#154](https://github.com/ssandy33/regress/issues/154)) stays iceboxed.
- **Phase 5.5 review.** CodeRabbit was rate-limited and did not review; a substitute finapp-code-reviewer pass ran with no blocking findings. The one non-blocking finding — `add_ticker` atomicity — was filed as follow-up [#326](https://github.com/ssandy33/regress/issues/326) (P3).
- **All three issues auto-closed on the squash merge** (GitHub's multi-issue close was complete this time; no manual straggler-closing needed — verified per-issue).
- **Version bump.** `FastAPI(version=...)` bumped `1.0.0` → `1.6.0`; the `info.version` change surfaced in `backend/openapi/openapi.json` as expected per CLAUDE.md.

---

## Platform: Contract v1 Wave 3 — openapi-typescript codegen + alias pattern + 2 router families migrated (2026-05-25)

**Platform-lane methodology infrastructure — no SemVer tag** per the Roadmap's [Versioning](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) section. **Closes [milestone #28 — Contract v1 — OpenAPI as Source of Truth](https://github.com/ssandy33/regress/milestone/28).** Wave 3 of 3, anchored to [PRD #262](https://github.com/ssandy33/regress/discussions/262). The user-facing payoff of Contract v1: the frontend now consumes the OpenAPI snapshot as typed responses with IDE autocomplete and a CI drift gate. Single integration branch (`feat/contract-v1-wave-3`), single PR ([#317](https://github.com/ssandy33/regress/pull/317), merge commit [`d07459f`](https://github.com/ssandy33/regress/commit/d07459f8d42636edab3e980d2b49c557bd8ff7ba)), closes [#306](https://github.com/ssandy33/regress/issues/306) + [#307](https://github.com/ssandy33/regress/issues/307) (#307 closed manually post-merge per multi-issue squash auto-close non-determinism).

### Added

- **`frontend/api/generated/types.ts`** — 5,533 LOC committed generated artifact covering 53 paths, produced by `openapi-typescript@^7` against `backend/openapi/openapi.json`. `--alphabetize` for determinism; `.gitattributes` marks it `linguist-generated=true` (collapses in GitHub diff view) and forces LF line endings. ([#306](https://github.com/ssandy33/regress/issues/306))
- **`npm run types:regen` + `npm run types:check`** — symmetric with backend's `python -m openapi.regen` from Wave 1. `types:check` regens to a tmp file and `diff`s; non-zero exit on drift with the AC-5.5 error message. ([#306](https://github.com/ssandy33/regress/issues/306))
- **`Frontend types drift check` CI step** — inside the existing `Frontend checks (lint + build)` job. Fails PRs whose `types.ts` is stale vs the committed `openapi.json`. Mirrors Wave 1's `OpenAPI drift check` pattern; zero branch-protection edits. ([#306](https://github.com/ssandy33/regress/issues/306))
- **`frontend/api/types.js`** — 14 JSDoc `@typedef` aliases over `paths[...]` for the migrated families. JS-friendly pattern (no `@ts-check` headers — JSDoc-only typing). ([#307](https://github.com/ssandy33/regress/issues/307))

### Changed

- **`frontend/api/client.js`** — migrated `positions` (9 functions) + `regression` (4 functions) families to consume the typed aliases. JSDoc-only edits, purely additive (~83 lines added: type-import block + 13 JSDoc blocks above functions). Zero behavior changes — no body edits, no removed code. ([#307](https://github.com/ssandy33/regress/issues/307))
- **CLAUDE.md `## API Contract`** — old Wave 3 stub paragraph replaced with the canonical frontend subsection (regen commands, alias pattern, JSDoc idiom, per-family migration policy, Wave 2.5 sequencing note). Closes AC-7.3 from #304's deferred stub.

### Notes

- **Migrated vs unmigrated rationale.** `positions` (9/9 typed, broad surface, strong Playwright coverage) + `regression` (4/4 typed, exercises POST bodies) chosen because both are byte-identical before/after the Wave 2.5 fixes. Per PRD #262 R-5: "the pattern is the deliverable, not 100% coverage." Remaining 9 router families (`assets`, `dashboard`, `data`, `health`, `journal`, `okrs`, `options`, `sessions`, `settings`) stay unmigrated — JIT during Platform v2 or feature touches. CLAUDE.md §API Contract explicitly forbids speculative migrate-family-X issues.
- **Wave 2.5 punch-list still open under new milestone.** [#311](https://github.com/ssandy33/regress/issues/311) – [#315](https://github.com/ssandy33/regress/issues/315) (Day-1 exclusions) and [#316](https://github.com/ssandy33/regress/issues/316) (Ruff RUF003/ARG001 nits) retargeted to new [milestone #35 — Contract v1 Wave 2.5 polish](https://github.com/ssandy33/regress/milestone/35). They run with the drift gate active — any router shape change now requires both `openapi.regen` AND `types:regen` in the same PR. Milestone #28 is the methodology closing event per PRD #262 ACs 1–7; Wave 2.5 is rolling polish under a separate arc.
- **CodeRabbit rate-limited; no inline review.** Per memory `project_coderabbit_rate_limit.md` the "Review completed" check fired despite the bot returning a `review limit reached` warning. No actionable comments to triage. All CI required checks (backend-unit, backend-integration, frontend lint+build, CodeQL ×3) green; Playwright shakedown stays `continue-on-error: true` per the 48h shakedown window (now expired but the non-blocking flag carried forward).
- **No SemVer tag. No GitHub Release.** Wave 3 is methodology infrastructure with no API-surface change, no schema change, no deployed behavior change. **`contract-v1-shipped` `git log` bookmark applies to merge commit [`d07459f`](https://github.com/ssandy33/regress/commit/d07459f8d42636edab3e980d2b49c557bd8ff7ba).** Contract v1 is architecturally complete.
- **Contributor heads-up:** when you change a route shape, regen BOTH artifacts from the repo root: `cd backend && python -m openapi.regen` then `cd ../frontend && npm run types:regen`. CI enforces both.

---

## Platform: Contract v1 Wave 2 — Schemathesis contract test suite (2026-05-24)

**Platform-lane methodology infrastructure — no SemVer tag** per the Roadmap's [Versioning](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) section. Wave 2 of 3 in **Contract v1 — OpenAPI as Source of Truth** milestone ([#28](https://github.com/ssandy33/regress/milestone/28)). Wires the committed OpenAPI snapshot (Wave 1) into a runtime contract test suite: Schemathesis loads `backend/openapi/openapi.json`, generates Hypothesis examples for every documented operation, and asserts the live FastAPI app's responses conform to the declared status codes + schemas. Single integration branch (`feat/contract-v1-wave-2`), single-issue PR ([#310](https://github.com/ssandy33/regress/pull/310), merge commit [`e87561c`](https://github.com/ssandy33/regress/commit/e87561c3fe32528a393b04e3246371d06d0001b4)), closes [#305](https://github.com/ssandy33/regress/issues/305).

### Added

- **`backend/tests/contract/` test suite** — new pytest module with `conftest.py` + `test_contract_master.py`. Loads the committed OpenAPI snapshot, runs Schemathesis-generated cases against the live FastAPI app (full dependency-override + lifespan-patched stack). **24 passed / 40 skipped / 0 failed (~5s).** Runs in the existing `backend-integration` CI job — no new job, no matrix expansion. ([#305](https://github.com/ssandy33/regress/issues/305))
- **`DAY_1_EXCLUSIONS` punch-list** — 40 endpoints with known contract gaps (missing `response_model=` or undeclared 400/502 error responses). Skipped at the test level with a stable assertion (`len(DAY_1_EXCLUSIONS) == 40`) so any drift — endpoint added or contract backfilled — fails CI and forces a list update. Eventual goal is `len == 0`. Sub-issues filed as a 5-group Wave 2.5 batch: [#311](https://github.com/ssandy33/regress/issues/311) (Group A — settings non-auth, 11), [#312](https://github.com/ssandy33/regress/issues/312) (Group B — settings schwab/health-probe, 4), [#313](https://github.com/ssandy33/regress/issues/313) (Group C — health, 2), [#314](https://github.com/ssandy33/regress/issues/314) (Group D — assets + options, 4), [#315](https://github.com/ssandy33/regress/issues/315) (Group E — undocumented 400/502 on adversarial inputs, 19).

### Changed

- **`tenacity>=9.1.2,<10`** — bumped from `9.0.0` to satisfy Schemathesis 4.x's transitive dep range. Single-line `backend/requirements.txt` change; no behavioral impact on existing retry call-sites.

### Notes

- **Locked decisions for this Wave.** Schemathesis pinned to `>=4.0,<5` (4.x is the current major; 5.x doesn't exist yet but the upper bound prevents a surprise major bump). Hypothesis configured `derandomize=True` + `database=None` for reproducible runs across CI + local + branches — the 40-endpoint exclusion list is stable across runs. Test boundary is the FastAPI `TestClient` with the project's real dependency-override + lifespan-patch stack (same pattern as existing integration tests); no real database, no real Schwab/yfinance/FRED calls.
- **CodeRabbit rate-limited mid-review.** Per memory `project_coderabbit_rate_limit.md`, CodeRabbit returned 2 minor inline comments (Ruff RUF003 ambiguous Unicode `×` + ARG001 unused `client` fixture) before hitting the org's review limit. Both deferred to follow-up issue [#316](https://github.com/ssandy33/regress/issues/316) per the dispatch's "no further code changes for CodeRabbit on this PR" rule.
- **Wave 2.5 punch-list = 5 grouped sub-issues, not 40 individual ones.** Each group is one PR's worth of work scoped to a single router or remediation pattern (Group E is behavioral — declare error responses OR tighten input validation, not just spec backfill). Suggested to split Group E into 3–4 sub-PRs given its size (19 endpoints across journal/regression/options surfaces).
- **No SemVer tag.** Per the Roadmap [Versioning](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) section, Wave 2 is methodology infrastructure with no API-surface change, no schema change, no deployed behavior change. Milestone [#28](https://github.com/ssandy33/regress/milestone/28) stays open until Wave 2.5 sub-issues + Wave 3 close; the `contract-v1-shipped` `git log` bookmark applies to the final wave's merge commit, not this one.
- **Wave 3 unblocked.** [#306](https://github.com/ssandy33/regress/issues/306) (`openapi-typescript` codegen) + [#307](https://github.com/ssandy33/regress/issues/307) (frontend migration to generated types) can now proceed against the committed snapshot.

---

## Platform: Contract v1 Wave 1 — OpenAPI snapshot + CI drift + CLAUDE.md (2026-05-24)

**Platform-lane methodology infrastructure — no SemVer tag** per the Roadmap's [Versioning](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) section, following the precedent set by Quality v1 Wave 1 (2026-05-23). Contract v1 ships the OpenAPI snapshot as the canonical source of truth for the backend's API surface: a committed JSON artifact, a deterministic regen script, and a CI step that fails PRs whose route shapes drift from the committed copy. Wave 1 of 3 in **Contract v1 — OpenAPI as Source of Truth** milestone ([#28](https://github.com/ssandy33/regress/milestone/28)), three issues closed ([#302](https://github.com/ssandy33/regress/issues/302), [#303](https://github.com/ssandy33/regress/issues/303), [#304](https://github.com/ssandy33/regress/issues/304)), one PR ([#309](https://github.com/ssandy33/regress/pull/309), merge commit [`55c9166`](https://github.com/ssandy33/regress/commit/55c916617b1f31058edd20bd36e863f7ae6a29e0)). Anchor PRD: [Discussion #262](https://github.com/ssandy33/regress/discussions/262). Single integration branch (`feat/contract-v1-wave-1`); CodeRabbit Phase 5.5 returned zero comments — clean review on the first pass. Waves 2 ([#305](https://github.com/ssandy33/regress/issues/305) Schemathesis contract tests) and 3 ([#306](https://github.com/ssandy33/regress/issues/306) `openapi-typescript` codegen + [#307](https://github.com/ssandy33/regress/issues/307) frontend migration) remain.

### Added

- **`backend/openapi/openapi.json` snapshot** — committed artifact, **53 paths** (the full current Internal-tier API surface). Generated deterministically from the FastAPI app's `app.openapi()` schema with normalization to keep the JSON byte-stable across runs. No `info.version` override — the spec's version moves with the package version, not a hand-edited bump. ([#302](https://github.com/ssandy33/regress/issues/302))
- **`backend/openapi/regen.py` regen script** — run from `backend/` with `python -m openapi.regen` to refresh the committed snapshot after any route shape change. Idempotent: re-running with no source changes produces no diff. Meta-routes (`/openapi.json`, `/docs`, `/redoc`) are left in the snapshot intentionally — they're part of the real surface FastAPI exposes. ([#302](https://github.com/ssandy33/regress/issues/302))
- **`OpenAPI drift check` CI step** — added inside the existing `backend-unit` job (not a new job — keeps the matrix at three jobs). The step regenerates the snapshot and diffs it against the committed copy; any difference fails the PR with a `git diff backend/openapi/openapi.json` payload in the log + a one-line remediation hint pointing at `python -m openapi.regen`. ([#303](https://github.com/ssandy33/regress/issues/303))

### Changed

- **CLAUDE.md API Contract section** — flipped from interim discipline ("`response_model` is required, schemas live in `schemas.py`, all endpoints Internal") to the real Contract v1 conventions: committed snapshot is the source of truth, contributors regen via `python -m openapi.regen` when they change a route, CI drift check is the gate. PRD #262 still anchors the *why*; CLAUDE.md is now the operational *what*. The Stability-tier rule (every endpoint is Internal under `/api/...` unless explicitly promoted) stays unchanged. ([#304](https://github.com/ssandy33/regress/issues/304))

### Notes

- **Locked decisions for this Wave.** No `info.version` override (spec version follows package version); meta-routes (`/openapi.json`, `/docs`, `/redoc`) left in the snapshot; single integration branch (no parallel-execution DAG needed — Wave was small and the work was sequential by nature); CI step lives inside `backend-unit` rather than as a fourth job (keeps the matrix small).
- **Contributor workflow change.** When a PR changes a route's path, request shape, response shape, or `response_model`, the contributor regenerates the snapshot:
  ```
  cd backend && python -m openapi.regen
  ```
  Commit the resulting `backend/openapi/openapi.json` diff alongside the route change. The CI drift check will block the merge otherwise. Local pre-flight: run the same command and `git status backend/openapi/openapi.json` before pushing.
- **No SemVer tag.** Per the Roadmap [Versioning](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) section, Contract v1 is methodology infrastructure (committed artifact + CI gate + convention) with no API-surface change, no schema change, no deployed behavior change — so it ships without a `vX.Y.Z` tag and without a GitHub Release. Milestone [#28](https://github.com/ssandy33/regress/milestone/28) stays open until Waves 2 and 3 close; the `contract-v1-shipped` `git log` bookmark is applied to the final wave's merge commit, not this one.
- **Multi-issue squash auto-close non-determinism.** GitHub's `closes #N #M` keyword in a multi-issue squash commit auto-closed #302 and #304 but not #303 — the third issue was closed manually with the audit-trail comment `Closed by PR #309, shipped in Contract v1 Wave 1 on 2026-05-24: <merge commit URL>`. Same pattern as prior multi-issue squashes (e.g. PR #260, PR #301); the project's release model treats this as expected.
- **CodeRabbit Phase 5.5: zero comments.** Clean review pass on PR #309 — first Platform-lane Wave to land with no triage cycle.
- **Frontend Playwright shakedown:** failed on the integration branch's PR run with a pre-existing `ECONNREFUSED 127.0.0.1:8000` (backend server not started in shakedown mode). Not a Wave 1 regression; step remains `continue-on-error: true` through the 48h shakedown window (ends 2026-05-25, tomorrow). Required-check status will flip back on after that date.
- **Wave 2 unblocked.** Schemathesis ([#305](https://github.com/ssandy33/regress/issues/305)) kicks off immediately after this Wave merges (Q6 locked).

---

## v1.2.0 — Per-trade entry-rule compliance + Quality v1 GA (2026-05-24)

**First MINOR on the v1.2 line.** Per-trade entry-rule compliance API ships the producer side of KR-5 (closes [#160](https://github.com/ssandy33/regress/issues/160)) and bundles two Platform-lane Wave-3 issues: the TDD methodology pilot retrospective (closes [#271](https://github.com/ssandy33/regress/issues/271)) and the classifier per-test heuristic upgrade (closes [#298](https://github.com/ssandy33/regress/issues/298), deferred from Wave 1's Phase 5.5 triage). This release also **closes [milestone #27 — Quality v1 (TDD Adoption + Test Pyramid)](https://github.com/ssandy33/regress/milestone/27) — Quality v1 GA**: the TDD methodology + test pyramid are now standard practice, not experimental. Phase 5 reviewers check test-coverage conformance during code review going forward. Single PR ([#301](https://github.com/ssandy33/regress/pull/301)), squash-merged on 2026-05-24, merge commit [`d189885`](https://github.com/ssandy33/regress/commit/d1898857d327983789bdedd65f57f4981952ea97). #160 is part of [milestone #9 — V-future OKR Scorecard (rescoped from V1.1)](https://github.com/ssandy33/regress/milestone/9), which stays open — other OKR Scorecard issues remain. CodeRabbit Phase 5.5 triage applied 9 fixes pre-merge: cascade-delete semantics on `trade_entry_compliance`, hint-field validation, ADR [#292](https://github.com/ssandy33/regress/discussions/292) logging compliance (event names + `extra={}` vocabulary), single bounded rolling window in the classifier, unused-logger removal, DB-backed-test reclassification, and narrow exception types where `Exception` was overbroad.

### Added

- **Per-trade entry-rule compliance API** ([#160](https://github.com/ssandy33/regress/issues/160)) — two new Internal endpoints under `/api/okrs/`:
  - `GET /api/okrs/entry-compliance/summary` — aggregate compliance metrics (KR-5 producer-side)
  - `GET /api/okrs/entry-compliance/trades` — per-trade rule evaluation rows
  - New `trade_entry_compliance` DB table (cascade-deleted when parent positions are removed). Table auto-creates on next startup; no manual migration needed. `response_model` enforced on both endpoints per the API contract interim discipline.
- **Optional `_hint` fields on journal-entry form** — let traders annotate rule context at entry time. Fields are optional; existing journal flows unchanged.
- **Classifier per-test heuristic** ([#298](https://github.com/ssandy33/regress/issues/298)) — `backend/scripts/classify_tests.py` now classifies tests individually (per `def test_*`) rather than file-level, so the CI three-job matrix (unit / integration / db-backed) routes tests accurately. Single bounded rolling window prevents memory bloat on large test suites. Reclassifies DB-backed tests correctly per Phase 5.5 review.

### Changed

- **TDD methodology pilot complete** ([#271](https://github.com/ssandy33/regress/issues/271)) — the entry-compliance feature and classifier upgrade were both implemented Red→Green→Refactor. Commit history shows the rhythm end-to-end. Retrospective: pilot ran clean; methodology is no longer experimental and becomes standard practice from this release forward.
- **Phase 5 review checklist** — reviewers now check test-coverage conformance alongside the existing no-raw-exception-messages, ADR #292 logging conformance, and API contract checks.

### Notes

- **Quality v1 GA.** This release **closes [milestone #27 — Quality v1 (TDD Adoption + Test Pyramid)](https://github.com/ssandy33/regress/milestone/27)**. The three-wave arc:
  - **Wave 1** (Platform-lane, 2026-05-23, PR #296) — `unit`/`integration` pytest markers + classifier (`backend/scripts/classify_tests.py`) + three-job CI matrix.
  - **Wave 2** (Platform-lane, 2026-05-23+, PR #300) — `check_tdd_red` CI gate + Playwright `@smoke` / `@e2e` tagging + CLAUDE.md Testing Requirements section. (Not yet recorded in this Changelog as a standalone entry — gap to backfill.)
  - **Wave 3** (this release, bundled into v1.2.0) — TDD methodology pilot + classifier per-test heuristic upgrade.
- **`git log` bookmark `quality-v1-shipped`** applied to the v1.2.0 merge commit [`d189885`](https://github.com/ssandy33/regress/commit/d1898857d327983789bdedd65f57f4981952ea97).
- **OKR engine consumer hand-off.** KR-5 is shipped **producer-side** here. The consumer-side (OKR engine actual-vs-target computation reading from `trade_entry_compliance`) closes the loop in [#157](https://github.com/ssandy33/regress/issues/157).
- **Known follow-up:** `check_tdd_red` gate has a false-positive on multiline string fixtures (Wave 3 W-B report). Tracked for a future Quality v1.x patch — not blocking, the gate still works correctly on standard test bodies.
- **API consumers:** all new endpoints are Internal (UI-only) under `/api/...` per the API contract interim discipline. No deprecation cycle when shapes evolve.

---

## Platform: Quality v1 Wave 3 — TDD methodology pilot + classifier per-test heuristic (2026-05-24)

**Platform-lane methodology pilot — bundled into v1.2.0's SemVer tag** rather than shipping unannounced; the user-visible compliance feature ([#160](https://github.com/ssandy33/regress/issues/160)) shares the same release and the Wave-3 work is documented inline above. Wave 3 of 3 in **Quality v1 — TDD Adoption + Test Pyramid** ([#27](https://github.com/ssandy33/regress/milestone/27)). Two issues closed ([#271](https://github.com/ssandy33/regress/issues/271), [#298](https://github.com/ssandy33/regress/issues/298)), bundled into PR [#301](https://github.com/ssandy33/regress/pull/301), merge commit [`d189885`](https://github.com/ssandy33/regress/commit/d1898857d327983789bdedd65f57f4981952ea97). Anchor PRD: [Discussion #261](https://github.com/ssandy33/regress/discussions/261).

### Added

- **TDD methodology pilot retrospective** ([#271](https://github.com/ssandy33/regress/issues/271)) — Red→Green→Refactor exercised end-to-end on the entry-compliance feature. Pilot succeeded; methodology becomes standard practice from v1.2.0 forward.

### Changed

- **Classifier per-test heuristic upgrade** ([#298](https://github.com/ssandy33/regress/issues/298)) — `backend/scripts/classify_tests.py` switched from file-level to per-`def test_*` classification. Single bounded rolling window prevents memory bloat. Originally deferred from Wave 1's Phase 5.5 CodeRabbit triage; closed here.

### Notes

- **Quality v1 GA.** This wave closes [milestone #27](https://github.com/ssandy33/regress/milestone/27). See the v1.2.0 entry above for the three-wave recap.
- **`git log` bookmark:** `quality-v1-shipped` is applied to v1.2.0's merge commit [`d189885`](https://github.com/ssandy33/regress/commit/d1898857d327983789bdedd65f57f4981952ea97).

---

## Platform: Quality v1 Wave 1 — TDD test pyramid foundation (2026-05-23)

**Platform-lane methodology shift — no SemVer tag** per the Roadmap's [Versioning](https://github.com/ssandy33/regress/wiki/Roadmap#versioning) section. Quality v1 and Contract v1 are internal methodology / tooling milestones — zero API-surface change, zero schema change, zero deployed behavior change — so they ship without burning a SemVer event. This is the first such ship and sets the precedent: Platform-lane releases get a Changelog entry headed `Platform: <Milestone> Wave <N>`, no `vX.Y.Z` tag, no GitHub Release, milestone stays open until all waves close. Wave 1 of 3 in **Quality v1 — TDD Adoption + Test Pyramid** milestone ([#27](https://github.com/ssandy33/regress/milestone/27)), three issues closed ([#265](https://github.com/ssandy33/regress/issues/265), [#266](https://github.com/ssandy33/regress/issues/266), [#267](https://github.com/ssandy33/regress/issues/267)), one PR ([#296](https://github.com/ssandy33/regress/pull/296), merge commit [`566b666`](https://github.com/ssandy33/regress/commit/566b6663e6e1909982d0d30cd5bd0e85c626caad)). Anchor PRD: [Discussion #261](https://github.com/ssandy33/regress/discussions/261). Built via a 3-worker parallel DAG off `feat/quality-v1-wave-1` + Phase 5.5 CodeRabbit triage + 2 hot-fixes on the integration branch. Waves 2 ([#268](https://github.com/ssandy33/regress/issues/268), [#269](https://github.com/ssandy33/regress/issues/269), [#270](https://github.com/ssandy33/regress/issues/270)) and 3 ([#271](https://github.com/ssandy33/regress/issues/271)) remain.

### Added

- **`unit` / `integration` pytest markers + a classifier** that auto-tags backend tests by import surface (`backend/scripts/classify_tests.py`). Plus the marker registry in `backend/pytest.ini`. Classifier has its own test suite ([`test_classify_tests.py`](https://github.com/ssandy33/regress/blob/main/backend/tests/test_classify_tests.py)). ([#265](https://github.com/ssandy33/regress/issues/265))
- **Three-job CI matrix** — `Backend tests (unit)`, `Backend tests (integration)`, `Frontend Playwright (shakedown)` — replacing the prior single backend-tests job. Branch protection on `main` updated to require the new unit + integration check names plus `Frontend checks (lint + build)`. `Frontend Playwright (shakedown)` runs but is NOT required for a 48h shakedown window through 2026-05-25. ([#267](https://github.com/ssandy33/regress/issues/267))

### Changed

- **Every backend test file now carries a `unit` or `integration` marker** (~78 files tagged in this wave). Tagging is mechanical / classifier-driven, not behavioral — no test logic changed. ([#266](https://github.com/ssandy33/regress/issues/266))

### Notes

- **Known shakedown failure:** `e2e/dashboard-time-formatting.spec.js:84` fails on a pre-existing UTC-midnight-boundary timezone bug — filed as [#299](https://github.com/ssandy33/regress/issues/299). Unrelated to PR #296's scope; the shakedown job is non-blocking by branch-protection design.
- **48h shakedown window** runs through 2026-05-25; after that the user re-enables `Frontend Playwright (shakedown)` as a required check on `main`. The classifier per-test analyzer was deferred from Phase 5.5 triage as [#298](https://github.com/ssandy33/regress/issues/298).
- **`git log` bookmark `quality-v1-shipped`** will be applied to the merge commit when all three Quality v1 waves complete — Wave 1 is the foundation, not the milestone-close event.

---

## v1.1.1 — Stock Research polish (2026-05-23)

**Patch release on the v1.1 line.** Restores all 6 sections of the v1.1.0 research page to working order after first-real-world-load triage revealed three stacked upstream-data bugs, plus three deferred CodeRabbit-triage follow-ups from v1.1.0. Closes the **V1.1.1 — Stock Research polish** milestone ([#33](https://github.com/ssandy33/regress/milestone/33)), six issues ([#281](https://github.com/ssandy33/regress/issues/281), [#284](https://github.com/ssandy33/regress/issues/284), [#285](https://github.com/ssandy33/regress/issues/285), [#286](https://github.com/ssandy33/regress/issues/286), [#287](https://github.com/ssandy33/regress/issues/287), [#288](https://github.com/ssandy33/regress/issues/288)), one PR ([#289](https://github.com/ssandy33/regress/pull/289)). Built with the parallel-execution methodology — 3 disjoint-surface workers off `feat/v1.1.1` + an orchestrator-verified Dependabot close.

### Fixed

- **Schwab `pricehistory` 400s broke 3 of 6 sections** (Sections B, C, E). Root cause: missing `periodType=year` query param. Schwab silently defaults to `periodType=DAY`, which is incompatible with `frequencyType=daily`, and returns 400. Also fixed a wasted ~25s retry-on-4xx loop in the Schwab client `@retry` decorator: 4xx responses are no longer retried. Applies to all 6 `@retry`-decorated Schwab methods, not just `pricehistory`. ([#286](https://github.com/ssandy33/regress/issues/286))
- **yfinance CookieCache permission denied in Docker.** The `appuser` container account had no writable HOME, so yfinance couldn't persist its session cookies and was triggering Yahoo Finance rate limits on every call. Section A (business snapshot) and Section D (financials fallback) were the casualties. Cache directory is now overridable via `YFINANCE_CACHE_DIR` (default `/tmp/yfinance-cache`) and explicitly set via `yfinance.set_tz_cache_location()`. ([#287](https://github.com/ssandy33/regress/issues/287))
- **yfinance 429 rate-limits no longer surface as a confusing JSONDecodeError.** Yahoo's throttling response is now narrowly classified as `YFinanceRateLimitedError` (only on `JSONDecodeError("Expecting value: line 1 column 1 (char 0)")` to avoid over-classification). Section A renders "Yahoo Finance is throttling us — try again in a few minutes" via a friendlier `FailureTile` branch; Section D renders "No financial data available for {ticker}" with source attribution when both sources are empty. ([#288](https://github.com/ssandy33/regress/issues/288))

### Changed

- **Cache helper extracted** to `backend/app/services/research_cache_utils.py`. `_read_app_setting` / `_write_app_setting` were duplicated across `research_business.py` and `research_financials.py`; now one home, used by both, with test coverage in the new `test_research_cache_utils.py`. ([#284](https://github.com/ssandy33/regress/issues/284))
- **Regression factor categorizer** — `RegressionInsightCard.categorizeFactor` no longer silently buckets unknown factor names as `sector`. There's an explicit `unknown` bucket with a slate-500 wedge and a `console.warn` so the next mis-bucketing surfaces immediately. ([#285](https://github.com/ssandy33/regress/issues/285))

### Security

- **postcss Dependabot alert verified closed.** `npm ls postcss` on the integrated tip confirmed `postcss@8.4.31` installed transitively via `next@16.2.4` — the v1.0.10 `next 16.2.4 → 16.2.6` bump transitively closed the moderate XSS alert as expected. Pre-tag Dependabot open-alert count: 0. After this deploy rebuilds the frontend image, postcss runs at a non-vulnerable version in production. ([#281](https://github.com/ssandy33/regress/issues/281))

### Forward notes

- Same Next 17 `middleware → proxy` deprecation warning as prior releases — non-blocking, queued for a future major-bump cycle.

[Release notes](https://github.com/ssandy33/regress/releases/tag/v1.1.1) · [Compare to v1.1.0](https://github.com/ssandy33/regress/compare/v1.1.0...v1.1.1)

## v1.1.0 — Per-position Stock Research page (2026-05-23)

**First MINOR on the v1 line.** The dashboard's `Review →` CTA now lands on a real per-position research page at `/positions/{id}/review` instead of the generic trade journal. Six purpose-built sections give operators the context to decide roll / close / hold without leaving the app. Closes the **V1.1.0 — Stock Research page** milestone ([#32](https://github.com/ssandy33/regress/milestone/32)), its only issue [#280](https://github.com/ssandy33/regress/issues/280) (PR [#283](https://github.com/ssandy33/regress/pull/283)). PRD: [Discussion #282](https://github.com/ssandy33/regress/discussions/282).

> **Why this is v1.1.0 (and not the originally-planned OKR Scorecard).** The CPO's v1.0.9-era plan reserved v1.1 for the OKR Scorecard (per-trade entry-rule compliance tagging + KR tile + scorecard section). That theme has been rescoped out of v1.1 — the per-position research workflow took priority once the recovery / rule-monitor surfaces exposed how often operators were context-switching to external research tools mid-decision. The OKR Scorecard issues ([#157](https://github.com/ssandy33/regress/issues/157), [#159](https://github.com/ssandy33/regress/issues/159), [#160](https://github.com/ssandy33/regress/issues/160), [#181](https://github.com/ssandy33/regress/issues/181)) live on under the renamed milestone **V-future — OKR Scorecard (rescoped from V1.1)** ([#9](https://github.com/ssandy33/regress/milestone/9)) and will be scheduled into a future minor.

> **Parallel-execution methodology.** Built with the same multi-worker DAG pattern matured during v1.0.7 / v1.0.8. Five disjoint-surface workers (W-F position_notes + thesis, W-A business + financials services + yfinance dep + sector_etf_map, W-B price-history + earnings, W-D regression + summary rules, W frontend page + endpoint shells + Review CTA rewire) fanned out off the integration branch `feat/v1.1.0` with a V1 contract freeze (test IDs, schema field names, color/token recipes, endpoint shapes) before fan-out. Single PR to main ([#283](https://github.com/ssandy33/regress/pull/283)). No per-worker PRs. Phase 5.5 CodeRabbit triage: 14 items (12 CR + 2 should-fix), 12 fixed in `0d4c9bc`, 2 deferred as follow-ups, 0 rejected.

### Added

- **New page: `/positions/{id}/review`** — per-position Stock Research, six sections wired to the underlying position ([#280](https://github.com/ssandy33/regress/issues/280)):
  - **Business snapshot** — company name, sector, industry, summary, market cap.
  - **Price history (1Y)** — interactive chart overlaid with the position's cost-basis line for entry-context at a glance. Endpoint accepts a `window` param; UI is fixed at 1Y for this release.
  - **Financial scorecard** — revenue growth, margins, debt, cash flow surfaced with health pills.
  - **Regression decomposition** — sector-ETF-relative attribution with a plain-English summary explaining what drove the position's move.
  - **Recent earnings table** — surprise and reaction history.
  - **Thesis editor** — persistent free-text notes per position, stored in the new `position_notes` table.
- **5 new backend endpoints**, all emitting NFR-6 structured logging fields (`position_id`, `ticker`, `source`) so the surface is queryable in Axiom by position:
  - `GET /api/positions/{id}/business`
  - `GET /api/positions/{id}/price-history`
  - `GET /api/positions/{id}/financials`
  - `GET /api/positions/{id}/regression`
  - `GET /api/positions/{id}/thesis` + `PUT /api/positions/{id}/thesis`
- **`position_notes` table** — schema for thesis-editor persistence. Created automatically on next backend startup via the existing `Base.metadata.create_all` hook. No manual migration step required.
- **`yfinance>=0.2.50` Python dependency** — first yfinance dep in the codebase. Powers the business / financials / price-history / earnings surfaces. Pulls `peewee` and `protobuf` as transitives; Docker image grows by a few MB.

### Changed

- **Dashboard `Review →` CTA now routes to `/positions/{id}/review`** (was the trade journal). Operators clicking `Review` on the Positions table land in a different place than before — this is a deliberate, headline visible-behavior change.

### Not in this release (deferred)

- **News-event markers on the price chart** — deferred to a future v1.x.
- **Window picker UI** — endpoints accept the window param, but the UI is fixed at 1Y for this release.
- **Inline regression-basket configurability** — `/positions/{id}/review` uses a fixed sector-ETF basket. Use the `/analysis` page for configurable-basket workflows.

### Deferred follow-ups from triage

- [#284](https://github.com/ssandy33/regress/issues/284) — cache helper dedup across the 5 new endpoints (code cleanup, not behavior).
- [#285](https://github.com/ssandy33/regress/issues/285) — unknown factor bucket in regression decomposition (UX polish on the summary text).

### Operator notes

- **`yfinance` dependency** — first time `yfinance`, `peewee`, and `protobuf` appear in the backend dep tree. Verify the install picks them up on first deploy (`pip install -r requirements.txt`).
- **`position_notes` table** — auto-created on startup. Sanity-check with `sqlite3 backend/app.db '.schema position_notes'` after deploy if desired.
- **NFR-6 Axiom logging** — query the 5 new endpoints in Axiom by `position_id` to trace research-page traffic per position.

### Forward note

- Next 17 `middleware` → `proxy` deprecation warning still present from v1.0.10's Next bump — non-blocking. No new action needed for this release.

[Release notes](https://github.com/ssandy33/regress/releases/tag/v1.1.0) · [Compare to v1.0.10](https://github.com/ssandy33/regress/compare/v1.0.10...v1.1.0)

---

## v1.0.10 — Bug bundle (2026-05-22)

**Point release on the v1.0 line.** Six-issue bug bundle: dashboard, journal, observability, and dependency-security surfaces. Closes the **V1.0.10 — Bug bundle** milestone ([#31](https://github.com/ssandy33/regress/milestone/31)) — issues [#277](https://github.com/ssandy33/regress/issues/277), [#278](https://github.com/ssandy33/regress/issues/278), [#274](https://github.com/ssandy33/regress/issues/274), [#276](https://github.com/ssandy33/regress/issues/276), [#164](https://github.com/ssandy33/regress/issues/164), [#172](https://github.com/ssandy33/regress/issues/172). One PR ([#279](https://github.com/ssandy33/regress/pull/279)).

**Headline wins:**

- **Schwab status pill stops lying green.** During the v1.0.9 ship the broker pill stayed green while every Schwab call was 401'ing on an expired token. v1.0.10 exercises a real Schwab call on every `/api/health` poll and downgrades the pill (amber/red) with the failure reason surfaced to operators.
- **13 Dependabot alerts closed.** `next 16.2.4 → 16.2.6` resolves 1× SSRF, 4× middleware/proxy-bypass class, plus 8 transitive advisories.

### Added

- `/api/health` Axiom block reports the background logger's queue depth, dropped-event count, and last-flush-error — operators can now see when the logging queue is saturated or failing without grepping prod logs ([#274](https://github.com/ssandy33/regress/issues/274)).
- Schwab status pill subsystem on the dashboard exercises a real Schwab API call and downgrades to amber/red on failure, with the failure reason in the tooltip ([#277](https://github.com/ssandy33/regress/issues/277)).

### Changed

- KPI Realized P/L and Premium zero-state renders `$0` (not `+$0.00`) to match the spec — eliminates the misleading green `+` prefix when the day has no realized P&L yet ([#172](https://github.com/ssandy33/regress/issues/172)).
- `large_loser` action-engine subject line tightened (double space → single space) ([#164](https://github.com/ssandy33/regress/issues/164)).
- `compute_min_cc_strike` journal logging no longer emits an info/warning line per position with `shares=0`; warning is now reserved for negative-share math (a real data-integrity signal) ([#278](https://github.com/ssandy33/regress/issues/278)).

### Fixed

- Dashboard "Schwab connected" pill no longer reports `connected` when the underlying broker session is dead (expired refresh token, etc.) ([#277](https://github.com/ssandy33/regress/issues/277)).
- `compute_min_cc_strike` log spam silenced ([#278](https://github.com/ssandy33/regress/issues/278)).
- `/api/health` now reports logging-handler health (previously a blind spot) ([#274](https://github.com/ssandy33/regress/issues/274)).
- `large_loser` action subject formatting ([#164](https://github.com/ssandy33/regress/issues/164)).
- KPI zero-state spec alignment ([#172](https://github.com/ssandy33/regress/issues/172)).

### Security

- 13 Dependabot vulnerabilities resolved by `next 16.2.4 → 16.2.6` — 1× SSRF, 4× middleware/proxy-bypass class, plus 8 transitive advisories ([#276](https://github.com/ssandy33/regress/issues/276)).

### Forward note

Next 17 will rename the `middleware` file convention to `proxy`; v1.0.10's build surfaces the deprecation warning. Non-blocking; tracked for the eventual Next 17 bump.

[Release notes](https://github.com/ssandy33/regress/releases/tag/v1.0.10) · [Compare to v1.0.9](https://github.com/ssandy33/regress/compare/v1.0.9...v1.0.10)

---

## v1.0.9 — Axiom centralized logging (2026-05-22)

**Point release on the v1.0 line.** Adds an optional Axiom log sink to the backend, additive alongside today's JSON-to-stdout `StreamHandler`. Closes the **V1.0.9 — Backend observability (Axiom)** milestone ([#30](https://github.com/ssandy33/regress/milestone/30)). One issue, one PR ([#275](https://github.com/ssandy33/regress/pull/275)).

> **What shipped.** When `AXIOM_API_TOKEN` is set, every Python `logging` event in the backend is also shipped to an Axiom dataset (`AXIOM_DATASET`, default `regression-tool`). When the token is unset, behavior is **byte-for-byte identical to today** — no Axiom handler attached, no worker thread spawned, no `httpx` Axiom client constructed. The existing Loki/Grafana stack is untouched; Axiom is purely additive.

> **Why now.** A 2026-05-20 Schwab silent-failure triage was blocked because local-dev backend logs only go to stdout of the terminal that launched uvicorn — when that terminal closed at 21:57, evidence of after-hours `lastPrice: null` returns was permanently lost. Production has Loki+Grafana wired but that requires SSH/Grafana access and doesn't cover local dev sessions at all. Axiom fixes both: query everything in Axiom's UI without SSH or grep-ing Docker logs.

> **Design pattern.** Mirrors the production logger in the sibling **ado-pulse** project (`ado-pulse/lib/logger.ts`), translated to Python. Same swallow-on-failure semantics: ingestion errors never propagate into application code. A daemon worker thread (`axiom-log-worker`) batches up to 100 events or 2 seconds and POSTs via the already-pinned `httpx==0.28.1` — **no new dependencies added** (rejected `axiom-py` as pre-1.0 with protobuf helpers we don't need; the Axiom ingest API is one POST).

### Added

- **Optional Axiom log sink for the backend** (PR [#275](https://github.com/ssandy33/regress/pull/275), closes [#273](https://github.com/ssandy33/regress/issues/273), P2).
  - New `AxiomHandler` (`backend/app/logging_axiom.py`) attached as a sibling of the existing `StreamHandler` when `AXIOM_API_TOKEN` is set. `emit()` is O(1): converts the record to a JSON-safe dict (preserving the `request_id` injected by `RequestIdFilter`) and `put_nowait`s it onto a bounded `queue.Queue(maxsize=1000)`.
  - Daemon worker thread `axiom-log-worker` batches up to 100 events or 2 seconds and POSTs them via `httpx==0.28.1`. Every failure path (queue full, HTTP error, 4xx, JSON-encode crash, worker-loop crash) is caught and reported via a throttled stderr warning (max 1/min per error type). The handler **never** raises into application code.
  - Loop-guard against `httpx`/`httpcore` self-logs (the worker's own ingest POST emits an INFO record from `httpx._client` which would otherwise be enqueued and trigger another POST → amplification loop). Small deny-prefix list at the top of `emit()`; covered by `TestLoopGuard` (parametrized 5x).
- **Two new optional environment variables.**
  - `AXIOM_API_TOKEN` (default unset) — enables the Axiom log sink when set. **Not** passed to CI/CD pipelines — keeps PR-run logs out of the prod dataset (matches the ado-pulse posture).
  - `AXIOM_DATASET` (default `regression-tool`) — target Axiom dataset name. Override via env var if a different name is desired.
  - Both surfaces are wired in `.env.example` (with explanatory comments) and `docker-compose.prod.yml` (as pass-through env vars on the backend service).
- **Operator doc `deploy/LOGGING.md`** — covers Axiom account/dataset setup, env-var configuration for local dev and prod, ingestion schema, troubleshooting, and rollback steps. Notes that the Vector container-log sidecar path is available as a follow-up (not implemented here).
- **`backend/tests/test_logging_axiom.py`** — 27 tests across 8 classes. Covers every AC plus hardening: handler attachment when token set / not attached when unset (delta-based on `threading.enumerate()` to avoid cross-test pollution), swallow-on-failure across every error path, `request_id` propagation from the contextvar, queue-overflow drop semantics with a single throttled warning, loop-guard against `httpx`/`httpcore` self-logs.

### Changed

- **`backend/app/logging_config.py`** — 7-line conditional wiring: `setup_logging()` now attaches the Axiom handler alongside `StreamHandler` only when `build_axiom_handler()` returns a non-`None` value (i.e. when the token is set). `RequestIdFilter` and existing handler order untouched.
- **`backend/app/config.py`** — `axiom_api_token: Optional[str]` and `axiom_dataset: str` added to the Pydantic Settings model with sensible defaults.

### Not in this release

- **`/api/health` enrichment** (queue depth, dropped count, last-flush-ts) — deferred to follow-up issue [#274](https://github.com/ssandy33/regress/issues/274). The handler tracks these counters internally; surfacing them is a future patch.
- **Vector container-log sidecar** — referenced in `deploy/LOGGING.md` as an optional follow-up for sibling-service stdout/stderr (Loki, Grafana, Postgres). Backend application logs go to Axiom; container-level logs for other services still flow through the existing Loki stack.
- **Frontend (Next.js) log shipping** — a separate concern; not in scope.

### Rollback

Unset `AXIOM_API_TOKEN` in `.env` and run `docker compose up -d --no-deps backend`. The new backend process starts with `build_axiom_handler()` returning `None` — no handler attached, no worker thread spawned. Verified by `test_no_handler_when_token_unset` (delta-based on `threading.enumerate()`).

---

## v1.0.8 — Dashboard panel polish (2026-05-20)

**Point release on the v1.0 line.** Polishes two dashboard surfaces — the Rejected Strikes panel and the Open option legs panel — and clears the two carry-over follow-ups from v1.0.6. Closes the **V1.0.8 — Dashboard panel polish** milestone ([#26](https://github.com/ssandy33/regress/milestone/26)). Five issues, one PR ([#260](https://github.com/ssandy33/regress/pull/260)).

> **What shipped.** The Rejected Strikes panel now sorts closest-to-passing first, surfaces a per-rule summary band, highlights one-rule-away strikes, opens a "Relax to X" preview popover on a clicked rule chip, and collapses rows failing three or more rules by default. The Open option legs panel grows a third coverage state — `partial` — for short calls that have *some* covering shares (`shares < quantity × 100`), distinguishing them from fully-covered and fully-naked positions. The degraded-path **Credit Received** calculation now scales with `quantity` for multi-contract legs (a long-standing fix carried from v1.0.6).

> **Methodology milestone.** Reused v1.0.7's parallel-execution methodology compressed to 5 workers for the smaller surface. Single integration branch `feat/v1.0.8`; sub-branches merged in via DAG order — Design wave → V1 contract → impl wave 1 (W-A #257, W-B #251, W-C #252 in parallel) → impl wave 2 (W-D #258, W-E #259, both gating on W-A). Wall-clock: **~75 minutes** from "plan approved" to "PR opened." The 8→5 compression confirms the methodology scales down cleanly to smaller releases.

### Added

- **Rejected Strikes — sort by failure count, per-rule summary band, one-rule-away highlight** (PR [#260](https://github.com/ssandy33/regress/pull/260), closes [#257](https://github.com/ssandy33/regress/issues/257), P2).
  - Default sort is now `failure_count_asc` — strikes closest to passing rise to the top.
  - Per-rule summary band aggregates failures across the panel; "which rule is doing the most rejecting" is now visible without scrolling.
  - One-rule-away highlight on strikes failing exactly one rule, pairing with the Relax-to popover (#258) for fast loosening.
  - **Side-quest fix:** W-A caught a pre-existing bug where the rule-family extraction regex truncated `fails_10pct_rule` at the digit. Fixed in commit `31d18a7`; every downstream summary that grouped by rule family is now correct.
- **Rejected Strikes — "Relax to X" preview popover for chip-anchored rule loosening** (PR [#260](https://github.com/ssandy33/regress/pull/260), closes [#258](https://github.com/ssandy33/regress/issues/258), P3).
  - First popover primitive in the codebase — ~280 LOC roll-your-own, no new library deps, portal-rendered for stacking-context independence, auto-flips above when anchored near the viewport bottom edge.
  - Binary-rule chips (`itm_put`, `zero_bid`) are disabled with `aria-disabled` and a hover hint — nothing to relax to. The backend returns `400 "rule not relaxable"` as defense in depth.
- **Rejected Strikes — collapse-by-default for strikes failing 3+ rules** (PR [#260](https://github.com/ssandy33/regress/pull/260), closes [#259](https://github.com/ssandy33/regress/issues/259), P3).
  - Single global toggle expands all collapsed rows together. Reuses `ScannerStrategyPrimer`'s collapse pattern verbatim per the designer's "copy-at-two, promote-at-three" rule.
- **Open option legs — partial-coverage tri-state** (PR [#260](https://github.com/ssandy33/regress/pull/260), closes [#251](https://github.com/ssandy33/regress/issues/251), P3; carried over from v1.0.6). New `coverage="partial"` state surfaces short calls with `shares < quantity × 100`. Slate `RISK_VISUALS.low` badge with `⚠ Partial` label; the `⚠` glyph preserves color-blind distinction. The plan-amendment caught at design time also added `"partial"` to the sibling `CoveredCallLegBreakdown.coverage` Literal at `schemas.py:1159`.
- **Open option legs — `quantity` field for quantity-aware degraded-path Credit Received** (PR [#260](https://github.com/ssandy33/regress/pull/260), closes [#252](https://github.com/ssandy33/regress/issues/252), P3; carried over from v1.0.6). `DashboardOpenLeg.quantity` (strict `int = 1`, not `Optional`) exposed so the degraded path scales for multi-contract legs. Pre-v1.0.8 silently treated every leg as a single contract.

### Changed

- **`CoveredCallLegBreakdown.coverage` schema expanded** to include `"partial"` alongside `"covered"` and `"naked"`. `DashboardOpenLeg.coverage` gains the same third value. Any API consumer doing exhaustive matching on the prior two values must handle the third.
- **Default Rejected Strikes sort** changed from insertion order to `failure_count_asc`. No setting to revert.
- **Default Rejected Strikes row state for 3+ failing rules:** collapsed. Single global expand toggle.

### Fixed

- **Rule-family extraction regex** in the Rejected Strikes panel was truncating `fails_10pct_rule` at the digit, causing downstream rule-family summaries to mis-group. Repaired as a hygiene side-quest inside W-A's #257 work (commit `31d18a7`).
- **Degraded-path Credit Received** silently treated every leg as `quantity=1`, so a 3-contract trade with no live mid rendered 1× of the actual credit. Now reads `DashboardOpenLeg.quantity` and scales correctly (#252).

### Notes

- **No DB schema migration.** All changes are JSON-shape additions on response payloads.
- **API consumers** doing exhaustive matching on `coverage` should handle `"partial"` in addition to `"covered"` / `"naked"`. `DashboardOpenLeg.quantity` is new, strict `int`, defaults to `1` — existing consumers can ignore.
- **Backlog-hygiene precedent.** Two follow-ups deferred from v1.0.6 ([#251](https://github.com/ssandy33/regress/issues/251), [#252](https://github.com/ssandy33/regress/issues/252)) were absorbed into v1.0.8's milestone rather than left to drift. Sets the precedent for v1.0.x point releases: carry-over follow-ups roll forward into the next point release's milestone unless explicitly re-deferred.
- **Automated test coverage:** verification at integration commit `17d876e` — **1262 backend pytest passed**, 9 skipped, 0 failed; **47 Playwright** assertions across `scanner-education.spec.js` (24, 11 new for v1.0.8) and `dashboard-open-legs-card.spec.js` (23, 6 new). Lint and build clean.
- **CodeRabbit** reviewed PR [#260](https://github.com/ssandy33/regress/pull/260); actionable items addressed before merge.
- **Multi-issue `closes` keyword limitation.** PR [#260](https://github.com/ssandy33/regress/pull/260) used `closes #251 #252 #257 #258 #259` in the squash-merge commit. GitHub closed only the first issue (#251) automatically; the other four were closed manually post-merge with an audit-trail comment linking back to this release. Future multi-issue PRs should use one `closes #N` per issue (`closes #251, closes #252, …`) to trigger automatic closure on all of them.

**Compare:** [v1.0.7...v1.0.8](https://github.com/ssandy33/regress/compare/v1.0.7...v1.0.8)

---

## v1.0.7 — Per-position sizing cap (2026-05-20)

**Point release on the v1.0 line.** Replaces the per-position sizing cap from an absolute dollar amount with a **percentage of total trading capital**, resolved live against the connected Schwab account's net-liquidation value. Closes the **V1.0.7 — Per-position sizing cap** milestone ([#22](https://github.com/ssandy33/regress/milestone/22)). Single-issue release — [#234](https://github.com/ssandy33/regress/issues/234), shipped in one PR ([#256](https://github.com/ssandy33/regress/pull/256)).

> **What shipped.** The position-sizing rule is now expressed in the unit that actually scales with account size: a percentage of net-liquidation value, not a static dollar ceiling. The Trading Rules form on the Settings page shows the new `%` field with a live resolved-context line beneath it (`= $X,XXX of $YY,YYY (Schwab acct …1234)`), four explicit status variants (`ok` / `disconnected` / `expired` / `error`), a manual **Refresh** button, and — when Schwab returns more than one account — an account selector. A one-time blue informational banner on first post-upgrade load explains the change to anyone who customized a dollar cap. The recovery engine consumes the resolved dollar value at evaluation time; when capital is unavailable the engine keeps recovery paths **eligible** with an explicit *cap unenforceable* assumption surfaced on the path card.

> ⚠️ **Ships CHAIN-UNVERIFIED.** The Schwab `liquidationValue` candidate-key chain in [`backend/app/services/schwab_account_value.py`](https://github.com/ssandy33/regress/blob/v1.0.7/backend/app/services/schwab_account_value.py#L169-L195) is the planner's provisional spec; the pre-implementation V0 capture failed because the dev refresh token expired 65 days ago. The failure mode is graceful — amber `Schwab account value unavailable` in the UI + recovery cap-unenforceable assumption — **no silent corruption**. Post-tag verification: (1) re-auth Schwab via `cd backend && python -m app.cli schwab-auth` or Settings → General → Connect Schwab; (2) hit the new Refresh button on Settings → Trading Rules; (3) read the verdict — `status="ok"` with non-null `total_capital` = chain verified; `status="error"` with everything else healthy = file #234 follow-up with the live response shape. See the [release notes](https://github.com/ssandy33/regress/releases/tag/v1.0.7) for the full checklist.

> **Methodology milestone.** First release on this project assembled via an 8-worker parallel-execution plan — ~85 minutes wall-clock vs the planner's 3-4 hour serial estimate. Workers owned disjoint file sets and merged in DAG order across four waves (V0/V1 contract → A/B/C/D/G → E/F → H/I → J e2e).

### Added

- **Per-position sizing cap is now a percentage of total trading capital** (PR [#256](https://github.com/ssandy33/regress/pull/256), closes [#234](https://github.com/ssandy33/regress/issues/234), P2; implements PRD [#209](https://github.com/ssandy33/regress/discussions/209) §R4).
  - `rules_config.position.sizing_cap_pct` replaces the old `sizing_cap_dollars`. Decimals accepted (e.g. `7.5%`). Default **25%** (user-locked override).
  - Cap **resolved at evaluation time** against the connected Schwab account's net-liquidation value via a new `SchwabAccountValueService`. Two-tier cache (in-memory + DB, 15-minute TTL).
  - The recovery engine consumes the resolved dollar ceiling per position; when capital is unavailable, recovery paths stay **eligible** with an explicit *cap unenforceable* assumption per PRD §6.2.
- **Live resolved-context line, four status variants, and a Refresh button on Settings → Trading Rules** (PR [#256](https://github.com/ssandy33/regress/pull/256)).
  - Below the `%` field: a live `= $X,XXX of $YY,YYY (Schwab acct …1234)` line whenever the cache resolves.
  - Four status variants surface failure cause: **`ok`** (resolved), **`disconnected`** (no Schwab connection), **`expired`** (token expired — links to Settings → General via callback, not a hash anchor), **`error`** (anything else, including `account-zero`). `stale` reserved for forward-compat.
  - Manual **Refresh** button force-refreshes; falls through to freshest hot-cache value on failure per the S2 design contract.
- **Multi-account selector** (PR [#256](https://github.com/ssandy33/regress/pull/256)). When `accounts.length > 1`, a selector appears. `null` = first account; `"sum"` = aggregate; specific = masked account id. Persists in `rules_config.position.sizing_cap_account`.
- **Schema v1→v2 migration with one-time blue informational banner** (PR [#256](https://github.com/ssandy33/regress/pull/256)). Idempotent; writes a marker row so the banner shows exactly once per user. Dismissible; dismissal persists.

### Changed

- **Sizing-cap field unit changed from `$` to `%`** — the most visible user-facing change. Users who had customized an absolute-dollar cap on v1.0.6 or earlier see the migration banner and must re-set the value as a percentage. The migration drops the prior dollar value and defaults to **25%** (no honest dollar→percentage conversion exists without knowing account size at migration time).
- **`RuleField` gains a `contextSlot`** for surfacing live resolved values alongside the input — used by the new resolved-context line.
- **`RecoveryOkrInputs` bumped to v2** to carry the resolved `total_capital` plus its `status` so the recovery engine can branch on the cap-enforceable vs cap-unenforceable assumption without a second fetch.
- **PRD [#209](https://github.com/ssandy33/regress/discussions/209) §R4 edited** in lockstep with this release (worker W-G commits) so the spec and the implementation stay aligned.

### Notes

- No DB schema migration; the change is to `rules_config` JSON. No new environment variables. No new OAuth scopes (the existing `readonly` scope on `SchwabClient.get_accounts()` is sufficient).
- Two inline `# CHAIN-UNVERIFIED` comments mark the call sites at `backend/app/services/schwab_account_value.py:169` and `:188` so a future grep finds them once V0 verification lands.
- Automated test coverage: backend pytest covers the 15-minute TTL cache, the v1→v2 migration, all three failure causes, and the append-only `rules_config` contract; Playwright adds 16 new e2e assertions across `sizing-cap-trading-rules.spec.js` and the recovery-plan spec. Verification snapshot at the integration commit: **1242 backend tests passed, 9 skipped, 0 failed**; **58 frontend e2e passed, 1 skipped**.
- CodeRabbit reviewed PR #256; actionable items addressed before merge.

### Deferred (carried from v1.0.6 review, still unmilestoned)

- [**#251**](https://github.com/ssandy33/regress/issues/251) — Partial coverage on the Open option legs panel (third badge state for `shares < quantity × 100`).
- [**#252**](https://github.com/ssandy33/regress/issues/252) — Expose `quantity` on `DashboardOpenLeg` for the quantity-aware degraded-path Credit-received calculation.

**Compare:** [v1.0.6...v1.0.7](https://github.com/ssandy33/regress/compare/v1.0.6...v1.0.7)

---

## v1.0.6 — Open option legs panel enhancements (2026-05-19)

**Point release on the v1.0 line.** A themed pass over the dashboard "Open option legs" panel that sharpens the trader's at-a-glance read on every open option leg. Closes the **V1.0.6 — Open option legs panel enhancements** milestone ([#25](https://github.com/ssandy33/regress/milestone/25)). Delivered across four PRs ([#250](https://github.com/ssandy33/regress/pull/250), [#253](https://github.com/ssandy33/regress/pull/253), [#254](https://github.com/ssandy33/regress/pull/254), [#255](https://github.com/ssandy33/regress/pull/255)).

> **What shipped.** Two of the four issues materially change how a covered-call decision gets made: a new **covered-call decision screen** (#247) that combines stock + option P&L and an if-assigned projection at the position level, and a **Covered / Naked coverage badge** (#246) on every open option leg that makes the missing severity dimension visible — a covered short call and a naked one no longer render identically. The other two are clarity work: the redundant **Upcoming expirations** panel is retired in favor of an urgency-aware DTE pill on the legs table (#248), and the rule-monitor action-card vocabulary is aligned with its destination — `Inspect rule →` is replaced with `Review buy-to-close →` (#249).

### Added

- **New covered-call decision screen** (PR [#255](https://github.com/ssandy33/regress/pull/255), closes [#247](https://github.com/ssandy33/regress/issues/247), P2).
  - **New route** `/positions/[id]/covered-call` — a per-position decision screen for covered-call structures (`shares > 0` + at least one open short call). It surfaces the **combined unrealized P&L** (stock leg + all open option legs), the **if-assigned projected P&L** (`(strike − cost_basis) × shares + premium_received`), and the by-leg breakdown the dashboard already shows. The structure is the per-position analog of the per-leg buy-to-close screen shipped in v1.0.5.
  - **New endpoint** `GET /api/positions/{position_id}/covered-call`. Naked calls (`shares == 0`), expired legs, and multi-leg positions are handled explicitly. Worked example: F covered call (100 shares unrealized −$5.21 + short 15C +$22.84) → combined +$17.63 unrealized; if-assigned ≈ +$217 realized.
- **Covered / Naked coverage badge + dollar P&L on the Open option legs panel** (PR [#250](https://github.com/ssandy33/regress/pull/250), closes [#246](https://github.com/ssandy33/regress/issues/246), P1).
  - Each leg row now shows whether the short call is **covered** (linked `Position.shares > 0`) or **naked** (`shares == 0`). A naked short call gets a warning treatment — coverage is the *severity* dimension that the `RISK` column (assignment likelihood from DTE + moneyness) never had.
  - The panel now surfaces the **dollar P&L** and **cost-to-close** values that the backend had been computing and discarding. These reconcile with the % CAPT the panel already shows — on the worked F 15C example, credit $38.34 − cost-to-close $15.50 = +$22.84 P&L, agreeing with the 60% CAPT now displayed.
  - `DashboardOpenLeg` gains additive, backward-compatible `coverage`, `pnl_dollars`, and `cost_to_close` fields.

### Changed

- **`% CAPT` now rounds with `Math.round`** (PR [#250](https://github.com/ssandy33/regress/pull/250)) — this is a pre-existing math behavior in the panel, but it now lives next to the new dollar P&L value, so the rounding is visible: on the worked F 15C example the panel previously showed `59%` and now shows `60%` (22.84 / 38.34 = 59.6%). The dollar P&L (+$22.84) is the unrounded source-of-truth value; the percentage is the rounded display value.
- **Urgency-aware DTE pill in the Open option legs table** (PR [#254](https://github.com/ssandy33/regress/pull/254), closes [#248](https://github.com/ssandy33/regress/issues/248), P2).
  - The `DTE` cell is now color-coded by urgency: red at ≤ 7 DTE, amber at ≤ 14 DTE, neutral beyond 14. Thresholds match the 7/14-day boundaries already used by `compute_assignment_risk()` — no magic numbers diverging from the backend.
- **Rule-monitor action-card vocabulary aligned with the buy-to-close destination** (PR [#253](https://github.com/ssandy33/regress/pull/253), closes [#249](https://github.com/ssandy33/regress/issues/249), P3).
  - The action card on the dashboard is renamed **`Buy-to-close review`** (was `Profit-take review`) and its CTA is **`Review buy-to-close →`** (was `Inspect rule →`). Card title, CTA, and destination page title now use one consistent vocabulary. Pure copy + assertion update; no functional change.

### Removed

- **`Upcoming expirations` panel** (PR [#254](https://github.com/ssandy33/regress/pull/254)) — the dedicated panel was a strict subset of the Open option legs table and was empty whenever the nearest expiry sat beyond 14 days. Its only genuine value — an at-a-glance "expiring soon" affordance — is now folded into the urgency-aware DTE pill. The `UpcomingExpirationsCard.jsx` component and its Playwright spec (`dashboard-expirations-card.spec.js`) are deleted.

### Notes

- No DB migrations. No new environment variables. No user action required.
- New backend fields on `DashboardOpenLeg` (`coverage`, `pnl_dollars`, `cost_to_close`) are nullable and additive — older clients ignoring them remain payload-valid.
- Automated test coverage: `test_covered_call_service.py` (new), `test_covered_call_endpoint.py` (new), extended `test_dashboard_legs.py` / `test_integration_dashboard.py`, plus `covered-call.spec.js` (new Playwright spec) and `dashboard-dte-pill.spec.js` (new Playwright spec).
- CodeRabbit reviewed each PR; actionable items addressed before merge.

### Deferred follow-ups

Two narrow improvements were carved out during review and tracked as separate follow-up issues (not in this release):

- [**#251**](https://github.com/ssandy33/regress/issues/251) — Partial coverage on the Open option legs panel: a short call that has *some* covering shares (`shares < quantity × 100`) currently buckets identically with a fully-covered call. The badge needs a third state.
- [**#252**](https://github.com/ssandy33/regress/issues/252) — Expose `quantity` on `DashboardOpenLeg` for the quantity-aware degraded-path Credit-received calculation. Today the degraded path assumes `quantity = 1`.

[Full release notes](https://github.com/ssandy33/regress/releases/tag/v1.0.6) · [Compare to v1.0.5](https://github.com/ssandy33/regress/compare/v1.0.5...v1.0.6)

---

## v1.0.5 — Buy-to-close detail screen (2026-05-19)

**Point release on the v1.0 line.** Adds a dedicated per-leg buy-to-close (BTC) decision screen and fixes the dead "Inspect rule →" CTA shipped in v1.0.4. Closes the **V1.0.5 — Buy-to-close detail screen** milestone ([#24](https://github.com/ssandy33/regress/milestone/24)), its only issue [#244](https://github.com/ssandy33/regress/issues/244), delivered in PR [#245](https://github.com/ssandy33/regress/pull/245).

> **The gap.** v1.0.4's rule monitor added an "Inspect rule →" CTA on the dashboard's driven action cards, but it linked to a `/dashboard#leg-{id}` deep-link that never fired on a same-page click — the CTA was effectively dead. There was also no per-leg surface answering *should I buy to close this option leg, and why?* — the per-leg analog of the per-position recovery screen.

### Added

- **Dedicated buy-to-close (BTC) leg detail screen** (PR [#245](https://github.com/ssandy33/regress/pull/245), closes [#244](https://github.com/ssandy33/regress/issues/244)).
  - **New route** `/positions/[id]/legs/[legId]/btc` — a per-leg decision screen, the structural twin of the per-position recovery screen. It composes the leg header, the recommended-action block, an always-open **BTC economics panel** (cost-to-close, original credit, estimated P/L), and an always-open **rule-audit panel** checked against the user's Management Triggers.
  - **New endpoint** `GET /api/positions/{position_id}/legs/{leg_id}/btc` in a leg-scoped router. It reuses `derive_open_legs()` — the exact function the dashboard calls, which itself drives the `rule_monitor` engine — so the rule audit agrees with the dashboard `ACTION` and `% CAPT` columns by construction; `captured_pct` is lifted from the existing `% CAPT` signal, not recomputed.
  - **404** for an unknown / closed / position-mismatched leg, surfaced as a distinct `not-found` state (not a network error); **generic 500** on a Schwab failure (no `str(e)` leak). When no live option mark matches the contract, pricing-dependent fields degrade to `null` with `pricing_source: "unavailable"`.
- **Journal close-leg pre-fill** (PR [#245](https://github.com/ssandy33/regress/pull/245)).
  - The "Buy to close" button now opens the journal with a pre-filled inverse buy-to-close trade entry (`buy_put_close` / `buy_call_close`, strike, expiration, quantity). Degrades gracefully when the leg param is missing or does not resolve.

### Fixed

- **The dead "Inspect rule →" CTA from v1.0.4 now resolves** (PR [#245](https://github.com/ssandy33/regress/pull/245)).
  - Both rule-monitor action-card CTAs in `action_engine.py` are repointed from the dead `/dashboard#leg-{id}` deep-link to the new `/positions/{position_id}/legs/{leg_id}/btc` route.

### Removed

- **Dead `#leg-{id}` hash deep-link code.** `parseLegHash` and `hashLegId` are removed from `DashboardPage.jsx`, and the deep-link seeding / scroll wiring is removed from `OpenLegsCard.jsx`. The inline expandable inspect row is unchanged.

### Notes

- No DB migrations. No new environment variables. No user action required.
- The `current_mid` / `premium` / `quantity` passthrough added to the `derive_open_legs` leg dict is additive — the dashboard ignores it, so v1.0.4's rule monitor cannot regress.
- Automated test coverage: `test_btc_detail_endpoint.py`, `test_btc_detail_service.py`, a `current_mid` assertion in `test_dashboard_legs.py`, the action-engine CTA href update, and a new `btc-detail.spec.js` Playwright spec; `dashboard-rule-monitor.spec.js` now asserts the dead hash no longer auto-expands a row.
- CodeRabbit reviewed PR #245; 3 actionable items were fixed and a re-review posted no new comments.

[Full release notes](https://github.com/ssandy33/regress/releases/tag/v1.0.5) · [Compare to v1.0.4](https://github.com/ssandy33/regress/compare/v1.0.4...v1.0.5)

---

## v1.0.4 — Dashboard rule monitoring (2026-05-19)

**Point release on the v1.0 line.** Wires the Trading Rules Layer ManagementTriggers (§R6) into the dashboard — a per-leg rule monitor in the Open option legs table plus driven action cards. Closes the **V1.0.4 — Dashboard rule monitoring** milestone ([#23](https://github.com/ssandy33/regress/milestone/23)). Delivered across two PRs (#241, #242).

### Added

- **`% CAPT` profit-target signal lit up on the dashboard** (PR [#241](https://github.com/ssandy33/regress/pull/241)).
  - The Open option legs table now surfaces a real `% CAPT` (percent of capture toward the profit target) signal per leg, replacing the prior placeholder.
- **Per-leg rule-monitor verdict layer + action cards** (PR [#242](https://github.com/ssandy33/regress/pull/242), closes [#240](https://github.com/ssandy33/regress/issues/240), P1).
  - Every open option leg is now evaluated against the four ManagementTriggers §R6 rules. One evaluation feeds three render sites: the new `ACTION` verdict column, an expandable inspect-rules row, and two new NextActions cards.
  - **`ACTION` verdict column** — server-rendered verdict per leg (`Hold` / `Review · 50%` / `Review · 21d` / `Close · exp` / `Close · ITM`); the threshold suffix interpolates the user's own configured `ManagementTriggers` value.
  - **Inspect-rules row** — expandable `Metric / Value / Your rule / Triggered?` audit table with tri-state `Yes` / `Not yet` / `No`, a plain-language reasoning sentence, and `Buy to close` / `Open in Journal` CTAs. Supports multi-open expansion and a `#leg-{id}` hash deep-link.
  - **Two new action cards** — `leg.profit_take_review` (P1, opportunity-toned, emerald) and `leg.dte_review` (P2). Rule precedence (`7d ITM assignment > 7d expiration > profit-take 50% > 21d DTE review`) is resolved once, so a leg emits exactly one card and never double-emits alongside existing `expiration.*` cards.
  - All verdicts are framed as the user's own ruleset ("Your 50% profit-take rule triggered"), never as app advice — codified as a backend advice-framing assertion.

### Notes

- No DB migrations. No new environment variables. No user action required.
- Backend changes are fully additive — every existing dashboard card and payload stays schema-valid and byte-identical; `action_engine.py`'s existing `expiration.*` builders were not modified.
- Both PRs carry automated test coverage: `test_rule_monitor.py` (new), extended `test_action_engine.py` / `test_dashboard_legs.py` / `test_integration_dashboard.py`, and `dashboard-rule-monitor.spec.js` (new Playwright spec).
- CodeRabbit reviewed both PRs; #242's 3 actionable items were fixed, 2 nitpicks rejected (CodeRabbit concurred).

[Full release notes](https://github.com/ssandy33/regress/releases/tag/v1.0.4) · [Compare to v1.0.3](https://github.com/ssandy33/regress/compare/v1.0.3...v1.0.4)

---

## v1.0.3 — Recovery Plan bug fixes (2026-05-19)

**Point release on the v1.0 line.** Two production defects on the Recovery Plan page, found by the product owner — release-carried bug fixes with no anchoring PRD, per the [SDLC](SDLC) model. Closes the **V1.0.3 — Recovery Plan bug fixes** milestone ([#20](https://github.com/ssandy33/regress/milestone/20)), whose issues were [#207](https://github.com/ssandy33/regress/issues/207) and [#237](https://github.com/ssandy33/regress/issues/237).

> **The gaps.** Two recovery paths were effectively dead on production. The average-down path's `months_to_breakeven` projection was a design-time placeholder that was never implemented — it returned `null`, so the path's projection rows rendered permanently blank. The Sell & redeploy path was suppressed for every position because its "Set target yield →" CTA dead-ended — there was no setting anywhere to provide a target yield.

### Fixed

- **Average-down recovery path now shows a deterministic months-to-breakeven projection** (PR [#238](https://github.com/ssandy33/regress/pull/238), closes [#237](https://github.com/ssandy33/regress/issues/237), P2).
  - The recovery engine now computes a deterministic `months_to_breakeven` value instead of returning `null`. The average-down card's best/expected/worst rows render real numbers instead of `—`.
- **Recovery Plan "Set target yield →" CTA now resolves** (PR [#239](https://github.com/ssandy33/regress/pull/239), closes [#207](https://github.com/ssandy33/regress/issues/207), P1).
  - Adds a new **Settings → Trading Objectives** tab with a minimal stopgap target-yield input. The "Set target yield →" CTA deep-links there; once a target yield is set, the **Sell & redeploy** path is un-suppressed and renders its computed capital / breakeven / opportunity-cost figures.
  - This is a deliberate minimal stopgap — the full OKR settings surface remains V1.1 work.

### Notes

- No DB migrations. No new environment variables. No user action required.
- Both fixes carry automated test coverage (`backend/tests/test_recovery_engine.py`, `frontend/e2e/recovery-plan.spec.js`).
- CodeRabbit reviewed #238 cleanly; CodeRabbit was unavailable for #239 and the product owner approved proceeding without it.

[Full release notes](https://github.com/ssandy33/regress/releases/tag/v1.0.3) · [Compare to v1.0.2](https://github.com/ssandy33/regress/compare/v1.0.2...v1.0.3)

---

## v1.0.2 — Recovery page honors the Trading Rules Layer (2026-05-18)

**Point release on the v1.0 line.** A scoped, single-issue bug fix that completes V1.0's Trading Rules Layer PRD ([#209](https://github.com/ssandy33/regress/discussions/209) §R5) — it makes the configurable rules layer actually reach the Recovery Plan surface. Closes the **V1.0.2 — Recovery page honors the Trading Rules Layer** milestone ([#21](https://github.com/ssandy33/regress/milestone/21)), whose only issue was [#235](https://github.com/ssandy33/regress/issues/235).

> **The gap.** V1.0 shipped the Trading Rules Layer — one configurable `rules_config` every engine reads from — but the Recovery Plan page only partially honored it. Its flag gate (whether a position gets a recovery plan at all) used a hardcoded −5% / −$1,000 threshold and ignored `risk.loss_review_threshold_pct`; the entire `RiskRules` group had no consumers. The one rule the page did read — the per-position sizing cap — was mislabeled to the user as an OKR and linked to a dead anchor.

### Fixed

- **Recovery Plan page now fully honors the V1.0 Trading Rules Layer** (PR [#236](https://github.com/ssandy33/regress/pull/236), closes [#235](https://github.com/ssandy33/regress/issues/235), P1).
  - **Flag gate reads the configured threshold.** The recovery flag gate — and the dashboard's largest-loser card — now resolve the loss-review threshold from `rules_config.risk.loss_review_threshold_pct` instead of a hardcoded −5%.
  - **Sizing cap correctly attributed.** The per-position sizing cap is now attributed to **Settings → Trading Rules**, not "OKRs". Its CTAs deep-link to `/settings?tab=rules` instead of the dead `/settings#okrs` anchor.

### Changed

- **Behavior change — which positions show a recovery plan.** Recovery plans now render based on the **configured** loss-review threshold rather than a hardcoded −5%.
  - **Before v1.0.2:** any position down ≥5% showed a recovery plan.
  - **After v1.0.2:** a recovery plan appears only when a position hits the configured loss-review threshold (**default −15%**) or **−$1,000 absolute**.
  - For users on the default rules, **fewer positions will show a recovery plan**. This is the intended fix — the page now respects the threshold set in Settings → Trading Rules. To surface recovery plans on shallower losses, lower the loss-review threshold there.

### Notes

- No DB migrations. No new environment variables. No user action required.
- 13 files changed, +535/−51.

[Full release notes](https://github.com/ssandy33/regress/releases/tag/v1.0.2) · [Compare to v1.0.1](https://github.com/ssandy33/regress/compare/v1.0.1...v1.0.2)

---

## v1.0.1 — Hotfix: force-dynamic rendering restores production dashboard (2026-05-18)

**P0 production hotfix.** Restores the production dashboard, which never loaded after v1.0.0. A patch on top of the v1.0 line — closes no milestone (issue [#229](https://github.com/ssandy33/regress/issues/229) was filed without one).

> **The regression.** v1.0.0 introduced a nonce-based CSP for `script-src` ([#33](https://github.com/ssandy33/regress/issues/33)), replacing `unsafe-inline` with a per-request, server-generated nonce. But `/dashboard` was statically prerendered at build time, so its inline React hydration scripts were baked into static HTML with no nonce attribute. At runtime the browser's CSP enforcement blocked every inline script, the dashboard never hydrated, and https://regression.shawnjsandy.com/ was down.

### Fixed

- **Force-dynamic rendering so the nonce CSP reaches inline scripts** (PR [#230](https://github.com/ssandy33/regress/pull/230), closes [#229](https://github.com/ssandy33/regress/issues/229)).
  - `frontend/app/layout.jsx`: `export const dynamic = 'force-dynamic'` on the root layout forces every route to be server-rendered per request, so inline hydration scripts receive the live per-request nonce the CSP header authorizes.
  - `frontend/e2e/csp-nonce.prod.spec.js` + `frontend/playwright.prod.config.js`: new production-build regression suite, run via `npm run test:e2e:prod`. It builds the app in production mode and asserts inline scripts carry a CSP-valid nonce — a class of bug the standard dev-mode Playwright run cannot catch, since static prerendering only happens in a production build.

### Notes

- No DB migrations. No new environment variables.
- 6 files changed, +229/-0.
- Issue [#229](https://github.com/ssandy33/regress/issues/229) had no milestone — there was no milestone to close.
- The new `test:e2e:prod` suite is **not** wired into CI — it is a manual pre-flight check. Run it before future CSP or rendering changes.
- Follow-up [#231](https://github.com/ssandy33/regress/issues/231) was filed from code review (a docstring nit, corrected in this same PR).

[Full release notes](https://github.com/ssandy33/regress/releases/tag/v1.0.1) · [Compare to v1.0.0](https://github.com/ssandy33/regress/compare/v1.0.0...v1.0.1)

---

## v1.0.0 — Trading Rules Layer + Ship-Ready Hardening (2026-05-17)

**The project's first release intended to run in production.** v1.0.0 lands the **Trading Rules Layer** — a single, user-editable `rules_config` that the analysis engines now read from instead of hard-coded constants scattered across service files — and a round of **Ship-Ready Hardening** covering content-security policy, deployment posture, and security test coverage. Closes the **V1.0 — Trading Rules Layer + Ship-Ready Hardening** milestone.

> No data migration, no new env vars, no breaking changes.

### Added

- **`rules_config` persistence + shared reader** — the Trading Rules Layer keystone (PR [#224](https://github.com/ssandy33/regress/pull/224), closes [#156](https://github.com/ssandy33/regress/issues/156)). A typed `RulesConfig` model with `schema_version` stamping, persisted as stored overrides merged onto defaults via a shared `load_rules_config` reader — the single source of truth every downstream engine reads from.
- **Settings → Trading Rules section** (PR [#228](https://github.com/ssandy33/regress/pull/228), closes [#158](https://github.com/ssandy33/regress/issues/158)). A dedicated, tabbed Trading Rules panel in Settings: typed numeric/select fields with inline validation mirroring the backend Pydantic validators, optional-field clear support, min/max range pairs, reset-to-defaults, and a typed `GET`/`PUT /api/settings/rules` endpoint. No JSON editing required.
- **PRD & ADR discussion category templates** (PRs [#212](https://github.com/ssandy33/regress/pull/212), [#214](https://github.com/ssandy33/regress/pull/214)) — GitHub Discussion form templates for product requirement docs and architecture decision records.

### Changed

- **Scanner + recovery engine read `rules_config`** (closes [#211](https://github.com/ssandy33/regress/issues/211)). The Options Scanner and the Recovery Plan engine no longer carry hard-coded thresholds — they resolve their parameters through the shared rules reader, so a change in Settings propagates everywhere and the prior scanner-vs-catalog threshold drift is reconciled.
- **PRD reconciliation** (closes [#217](https://github.com/ssandy33/regress/issues/217)) — the Trading Rules Layer PRD was re-synced to remove stale milestone/file references and a cost-basis rule inaccuracy.

### Fixed

- **`Settings` model now ignores unknown environment variables** — `extra="ignore"` on `model_config` (PR [#226](https://github.com/ssandy33/regress/pull/226), closes [#222](https://github.com/ssandy33/regress/issues/222)). Previously, extra env vars broke pytest collection when run from `backend/` and risked printing `GITHUB_SECRET` into tracebacks.

### Security

- **Nonce-based CSP for `script-src`** (PR [#223](https://github.com/ssandy33/regress/pull/223), closes [#33](https://github.com/ssandy33/regress/issues/33)) — replaces `unsafe-inline` with a per-request nonce, closing the inline-script injection surface.
- **Deployment hardening documentation** (PR [#218](https://github.com/ssandy33/regress/pull/218), closes [#22](https://github.com/ssandy33/regress/issues/22), [#23](https://github.com/ssandy33/regress/issues/23), [#24](https://github.com/ssandy33/regress/issues/24)) — documents the production deployment requirements: DB file permissions and service-account model, non-root container user, and the reverse proxy as a security requirement.
- **Security & credential test coverage** (PR [#219](https://github.com/ssandy33/regress/pull/219), closes [#85](https://github.com/ssandy33/regress/issues/85)) — automated tests for config credential retrieval and `main.py` security checks.

### Notes

- **First production-intended release.** v1.0 means *ship-ready*: it bundles the Trading Rules Layer with the genuine security hardening needed to deploy 1.0 safely, so the version number tells the truth.
- No data migration required — `rules_config` persists as overrides merged onto defaults; an absent or partial config is valid and falls back to defaults.
- No new environment variables — the `Settings extra="ignore"` change makes the app tolerant of *additional* env vars rather than requiring any.
- The CSP nonce is generated per request server-side; no operator action needed. If you front the app with a reverse proxy, confirm it does not strip or rewrite the `Content-Security-Policy` header. Production deployment should follow the new hardening docs ([#218](https://github.com/ssandy33/regress/pull/218)): non-root user, restricted DB file permissions, reverse proxy in front.
- The OKR computation engine ([#157](https://github.com/ssandy33/regress/issues/157)) and the OKR Scorecard were re-scoped to **V1.1** per the ADR-002 rules/OKR seam — V1.0 shipped the rules-layer half only. OKRs read the rules layer, never the reverse.
- [Full release notes](https://github.com/ssandy33/regress/releases/tag/v1.0.0) · [Compare to v0.5.8](https://github.com/ssandy33/regress/compare/v0.5.8...v1.0.0)

---

## v0.5.8 — Recovery Plan engine (2026-05-16)

The Recovery Plan engine. Gives every underwater position a deterministic, side-by-side comparison of four ways out — and a rules-based "best fit" recommendation. No LLM anywhere in the request path; every number is a unit-tested computation. Closes the **V0.5.8** milestone (1 issue: [#182](https://github.com/ssandy33/regress/issues/182)).

> No data migration, no new env vars, no breaking changes.

### Added

- **Recovery Plan engine + recommendation layer** (PR [#206](https://github.com/ssandy33/regress/pull/206), closes [#182](https://github.com/ssandy33/regress/issues/182)).
  - **Recovery Plan panel** at `/positions/[id]/recovery` — a suggested-fit banner, a 4-up comparison grid, a collapsible full scoring matrix, an assumptions audit panel, and a persistent disclaimer.
  - **Four recovery paths**, each fully computed: sell & redeploy, wheel covered calls, average down, hold & monitor. The recommended path is emphasized; suppressed paths are de-emphasized with the reason shown inline.
  - **Rules-based recommendation.** A "best fit" path is ranked against configured OKR preferences with templated "Why this fits" reasons. Degrades gracefully to "No clear best fit" on ties and "No eligible path" when everything is suppressed.
  - **Next-Actions CTA flip.** The largest-loser dashboard CTA now routes to the new Recovery Plan panel.
  - New backend services: `recovery_engine.py` (the deterministic 4-path engine) and `recovery_scoring.py` (rules-based scoring with frozen template snapshots).
  - New endpoint `POST /api/positions/{id}/recovery-plan`.
  - 7 new recovery frontend components plus a `useRecoveryPlan` fetch hook and API client call.
  - Backend pytest coverage for the path engine, scoring engine, router, and snapshot-frozen templates; Playwright e2e for the panel, banner, matrix expansion, suppressed cards, disclaimer, and the no-clear-best-fit degradation state.

### Notes

- No data migration, no new env vars, no breaking changes.
- No LLM in the request path — every recovery number is a deterministic, unit-tested computation. The AI narration layer ([#181](https://github.com/ssandy33/regress/issues/181)) is separate and lands in V0.6 on top of this deterministic engine.
- Test results: backend pytest 913 passed / 8 skipped; Playwright full suite 200 passed (1 pre-existing flaky toast-timing test, unrelated); lint green, no new warnings.
- [Full release notes](https://github.com/ssandy33/regress/releases/tag/v0.5.8) · [Compare to v0.5.7.2](https://github.com/ssandy33/regress/compare/v0.5.7.2...v0.5.8)

---

## v0.5.7.2 — Schwab token-expiring threshold fix (2026-05-14)

Patch on top of v0.5.7.1 that resolves a P2 false-positive on the Decision Dashboard introduced with the v0.5 dashboard work. Both `TOKEN_EXPIRING_DAYS` constants were set to **7 days** — equal to the Schwab refresh-token lifetime — so the yellow Data Readiness banner and the P1 "Renew Schwab token" Next Action card fired immediately after every Schwab re-auth and never cleared during the token's lifetime. Surfaced live by the v0.5.7.1 deploy earlier today: after the OAuth scope hotfix, users re-authorized, then immediately saw the false-urgency warning surfaces. Closes the **V0.5.7.2** milestone (1 issue: [#204](https://github.com/ssandy33/regress/issues/204)).

> No migration required. The banner will go silent for all users on deploy and only re-appears within 48 hours of actual token expiry.

### Fixed

- **Lower Schwab token-expiring threshold below the token lifetime** (PR [#205](https://github.com/ssandy33/regress/pull/205), closes [#204](https://github.com/ssandy33/regress/issues/204)).
  - `backend/app/services/action_engine.py`: `TOKEN_EXPIRING_DAYS` lowered from `7` to `2`, matching the existing 48-hour log threshold in `schwab_auth._refresh_tokens`. Threshold check converted from `delta.days > N` to `delta.total_seconds() > N * 86400` to avoid `timedelta.days` floor truncation at the boundary.
  - `frontend/components/dashboard/DataReadinessBanner.jsx`: `TOKEN_EXPIRING_DAYS` lowered from `7` to `2`; JSDoc + inline comments updated.
  - `backend/tests/test_action_engine.py`: renamed misleading `within_seven_days` tests to reflect the new 2-day semantics; added regression `test_does_not_emit_immediately_after_fresh_seven_day_grant` proving the P1 card stays suppressed for a fresh 7-day grant.
  - `frontend/e2e/dashboard-readiness-banner.spec.js`: adjusted an existing 2-day-delta test and added regression `warn banner is hidden for a fresh 7-day Schwab token`.

### Notes

- No migrations, no new env vars, no user action required.
- Follow-up consideration captured in [#204](https://github.com/ssandy33/regress/issues/204): the "in N days" rendering still uses `delta.days` floor truncation, so a 47h-remaining token reads "in 1 day." Not blocking this fix; could be addressed later via rounded/ceil-based display.
- [Full release notes](https://github.com/ssandy33/regress/releases/tag/v0.5.7.2) · [Compare to v0.5.7.1](https://github.com/ssandy33/regress/compare/v0.5.7.1...v0.5.7.2)

---

## v0.5.7.1 — Schwab OAuth scope=readonly hotfix (2026-05-14)

Hotfix on top of v0.5.7 that restores Schwab transaction import after a week-long P0 outage where `/trader/v1/accounts/{hash}/transactions` returned `200 OK` with `[]` for accounts that had verified trade activity in the Schwab web UI. The OAuth grant issued by our authorize URL was lacking transaction-read permission because no `scope` parameter was being requested; Schwab silently downgraded the token's access tier. Closes the **V0.5.7.1** milestone (1 issue: [#125](https://github.com/ssandy33/regress/issues/125)).

> **Migration required.** Existing Schwab-connected users must re-authorize once (Settings → Schwab) so the new token carries the `readonly` scope. Tokens minted before this release will continue to return empty `/transactions` responses.

### Fixed

- **Add `scope=readonly` to Schwab OAuth authorize URL** (PR [#203](https://github.com/ssandy33/regress/pull/203), closes [#125](https://github.com/ssandy33/regress/issues/125)).
  - `backend/app/services/schwab_auth.py`: new `SCHWAB_OAUTH_SCOPE = "readonly"` constant; scope is logged during token refresh.
  - `backend/app/cli.py`: CLI authorize URL appends `&scope=readonly`; granted scope printed after exchange.
  - `backend/app/routers/settings.py`: Settings UI auth-url appends `&scope=readonly`; granted scope logged in callback.
  - `backend/tests/test_schwab_settings_auth.py`: regression test asserting `scope=readonly` is present in the auth-url response.

### Notes

- No DB migrations.
- No new environment variables.
- 4 files changed, +25/-1.
- Issue [#125](https://github.com/ssandy33/regress/issues/125) was filed against the **V0.7 — Trade Sync & Analytics** milestone (broader sync-reliability initiative). This hotfix patches the current 0.5.7 line; the rest of V0.7 follows.

[Release notes][rn-0571] · [Compare][cmp-0571]

---

## v0.5.7 — Options Scanner education layer (2026-05-14)

Phase A of the Options Scanner education layer. The scanner results table now teaches the wheel-strategy mental model alongside the numbers — strategy primer, per-column glossary, plain-English row commitment, and humanized rejected-strike reasons. Closes the **V0.5.7** milestone (1 issue: [#190](https://github.com/ssandy33/regress/issues/190)).

### Added

- **Strategy primer card** (top of scanner). Collapsible per-strategy explainer — what a covered call or cash-secured put obligates, what "good" looks like for the strategy, what can go wrong. Collapse state persists per-strategy in localStorage (`scanner-primer-collapsed-cc`, `scanner-primer-collapsed-csp`). Defaults to collapsed on first visit.
- **Column tooltips** on 9 scanner columns. Strike, DTE, Delta, OI, Bid/Ask, Premium, Return%, Annualized%, Distance% — each column header now has a dedicated `ⓘ` button revealing a 3-part tooltip: definition / good range / why it matters. The `ⓘ` button is keyboard-reachable and the tooltip closes on outside click or Escape.
- **Expandable strike row** ([`ScannerStrikeRowExpansion`](https://github.com/ssandy33/regress/blob/main/frontend/components/options/ScannerStrikeRowExpansion.jsx)). Click any row to expand the trade in plain English — the obligation, the premium you collect, the breakeven, and three outcome scenarios (called away / expired worthless / closed early).
- **Humanized rejected strikes drawer.** The rejected-strikes section now shows operator-readable reasons (e.g. "Strike $13 is below 10% above your $14.30 cost basis") sourced from a new backend mapper. The drawer wires the reason list to the rejected count via `aria-describedby` for screen readers.
- **Backend rejected-reason mapper** ([`rejection_messages.py`](https://github.com/ssandy33/regress/blob/main/backend/app/services/rejection_messages.py)). 7 reason codes — 10% rule, DTE bounds, delta band, earnings buffer, OI floor, missing price data, premium too low. Populates a new `human_reasons: list[str]` field on `RejectedStrike` at all 3 construction sites in `options_scanner.py`.

### Changed

- 4 production frontend components replace the Phase 1.5 mocks shipped in v0.5.6.3: `ScannerStrategyPrimer`, `ScannerColumnHeader`, `ScannerStrikeRowExpansion`, `ScannerRejectedStrikes`. The Storybook stories for these components were updated to reflect production APIs.
- Column tooltip copy lives in a shared module ([`scannerColumnTooltips.js`](https://github.com/ssandy33/regress/blob/main/frontend/components/options/scannerColumnTooltips.js)) so future copy edits are single-source.

### Fixed

- **`ScannerColumnHeader` no longer renders a dead button when no sort handler is provided.** The `BidAskHeader` adapter is a real non-sortable caller; the header now renders a `<span>` for non-sortable columns instead of a focusable no-op button. Addressed during PR review.

### Operator notes

- **No data migration.** No new env vars. No breaking changes.
- New localStorage keys (`scanner-primer-collapsed-cc`, `scanner-primer-collapsed-csp`) are harmless if absent.

### Tests

- Backend pytest: **847 passed, 8 skipped** (21 new tests in `test_rejection_messages.py`, `test_options_scanner.py` updated for `human_reasons` propagation).
- Playwright full suite: **191 passed** (7 new cases in `frontend/e2e/scanner-education.spec.js` covering primer collapse persistence, tooltip toggle, row expansion, rejected-strikes drawer).
- Lint: green (1 pre-existing `<img>` warning untouched). Storybook build: green.

### Known follow-ups (V0.7.x)

Minor spec/scope drift items intentionally deferred from this release:

1. `earnings_in_window` rendering path is currently unreachable — backend filters earnings-window expirations before scoring. Either re-add the signal or remove the dead branch.
2. Per-block test IDs on the row expansion (spec §7) consolidated under `scanner-strike-row-commitment`. Either backfill granular IDs or update the spec.
3. `Contracts` and `Max Income` columns (capital-aware mode) don't yet get tooltips per spec §3.3.
4. Spec §3.3 said `Strike` wouldn't get a tooltip; implementation added one.

[Full release notes][rn-057] · [Compare][cmp-057]

---

## v0.5.6.3 — Dev tooling: Storybook + design artifacts (2026-05-13)

**Dev-only release.** No end-user behavior changed. Tagged to mark the Storybook infrastructure and Phase 1.5 design artifacts that landed after v0.5.6.2. Closes the **V0.5.6.3** milestone (1 issue: [#196](https://github.com/ssandy33/regress/issues/196)).

### Added (dev tooling)

- **Storybook 10 infrastructure** ([#196](https://github.com/ssandy33/regress/issues/196), PR [#197](https://github.com/ssandy33/regress/pull/197)). New `npm run storybook` boots a local component-mock server on port 6006 with dark-mode toolbar toggle and one example story (`StatCard`) validating the setup. Stories live colocated next to their components as `*.stories.jsx`.
- **Design artifacts for V0.5.7 scanner education** (PR [#199](https://github.com/ssandy33/regress/pull/199), refs [#190](https://github.com/ssandy33/regress/issues/190)). Adds the canonical design spec at `frontend/design-specs/scanner-education-v0.5.7.md` plus 17 Storybook variants across 4 placeholder components for the four scanner-education affordances (strategy primer, column tooltips, per-row expansion, humanized rejected strikes). Placeholders are marked for Phase 3 replacement. [#190](https://github.com/ssandy33/regress/issues/190) itself remains open until implementation lands in V0.5.7.

### Operator notes

- No data migration. No new env vars. No production behavior change.
- To view the design mocks: `cd frontend && npm install && npm run storybook` → navigate to `Options/Scanner*` in the sidebar.

[Full release notes][rn-0563] · [Compare][cmp-0563]

---

## v0.5.6.2 — Cost basis rounding hotfix (2026-05-13)

Quick follow-on to v0.5.6.1 to clean up IEEE 754 float-noise in the scanner pre-fill.

### Fixed

- **Per-share cost basis URL param no longer leaks float noise** ([#188](https://github.com/ssandy33/regress/issues/188)). `broker_cost_basis / shares_int` for non-round divisors produced values like `13.206600000000002` for F (100 shares × $1,320.66 total). Now rounded to 4 decimals before stringifying, matching the precision convention used elsewhere in `recompute_position_state`. Scanner Cost Basis field shows a clean `13.2066`.

> **No migration required.** Pure forward-compat hotfix.

[Full release notes][rn-0562] · [Compare][cmp-0562]

---

## v0.5.6.1 — Cost basis pre-fill hotfix (2026-05-13)

Hotfix for a P1 regression introduced in v0.5.5 ([#179](https://github.com/ssandy33/regress/issues/179)): the Next Actions → Options Scanner pre-fill emitted total cost basis instead of per-share, causing the scanner's 10% rule to reject every realistic strike.

### Fixed

- **Action engine emits per-share cost basis to the scanner** ([#186](https://github.com/ssandy33/regress/issues/186)). `_cc_candidate_actions` now divides `broker_cost_basis` by `shares` before adding `cost_basis` to the CTA href. F (100 shares, $1,320.66 total basis) now correctly pre-fills `cost_basis=13.2066` per-share; pre-fix it sent `1320.66` which the scanner treated as a per-share floor and rejected every strike with `fails_10pct_rule: strike -99.6% above basis`.

### Why this slipped past v0.5.5/v0.5.6

The original #179 e2e test asserted the input field rendered the raw URL value but never wired through to a scan response — the unit mismatch was invisible until a real position with multi-dollar share price hit it. Regression test (`test_cc_candidate_href_emits_per_share_basis_canonical_f_case`) now locks the canonical F case at the action-engine level.

### Operator note

No data migration needed. Refresh the dashboard and clicking *Scan F →* (or any `position.cc_candidate` CTA) on a multi-dollar wheel position should now return non-rejected strikes.

[Full release notes][rn-0561] · [Compare][cmp-0561]

---

## v0.5.5 — Options Scanner URL pre-fill (2026-05-13)

Retroactively tagged from commit `46fb675` (merge of PR [#180](https://github.com/ssandy33/regress/pull/180)) to keep release history accurate. This release was deployed but never tagged at the time.

### Added

- **Options Scanner pre-fills from URL query params** ([#179](https://github.com/ssandy33/regress/issues/179)). Clicking the "Scan F →" CTA on a `position.cc_candidate` Next Actions card now lands on a pre-filled scanner: `ticker`, `strategy`, `sharesHeld`, and `costBasis` all populate from URL params. Strategy is whitelisted (`cash_secured_put` / `covered_call`); shares parses as a positive whole integer (else default 100); cost_basis parses as numeric (else empty). URL params apply once on mount via lazy initializers — subsequent edits aren't clobbered.

### Action engine

- `position.cc_candidate` action href now emits `/options?ticker={t}&strategy=covered_call&shares={n}&cost_basis={cb}` (was: ticker only). `cost_basis` is omitted when the position has no `broker_cost_basis`.

### Tests

- New Playwright spec `frontend/e2e/options-prefill-from-url.spec.js` covering ticker/strategy/shares/cost_basis pre-fill, validation fallbacks, normalization, default state, post-prefill editability, and a deterministic no-auto-scan-on-mount assertion.

[Full release notes][rn-055] · [Compare][cmp-055]

---

## v0.5.6 — Cost basis accuracy (2026-05-13)

### Fixed
- **broker_cost_basis now matches Schwab/IRS basis on assigned positions** ([#183](https://github.com/ssandy33/regress/issues/183)). When a Sell Put gets assigned, the originating put's net premium is now subtracted from the cost basis of the resulting shares. Canonical case: F at 100 shares from a $13.50 assignment with $0.30/share + $0.66 fees now correctly reports $1,320.66 (was $1,350.00).
- **Schwab import preserves gross premium** ([#184](https://github.com/ssandy33/regress/issues/184)). Prior import path divided netAmount (post-fee) by qty*100, understating per-share premium by `fees / (qty*100)`. New import prefers `transferItem.price` when present and gross-ups the netAmount fallback. Display now shows the actual fill price.

### Operator notes
- **After deploy**, run Settings → Reconcile journal → Apply to retroactively correct `broker_cost_basis` on existing assigned-from-put positions. The first reconcile preview will show a `basis_corrections` count — that's the retroactive fix surfacing.
- **For full precision**, also re-import Schwab transactions on affected positions — stored premium values in old trade rows still reflect the pre-fix rounding (off by `fees / (qty*100)` per share, typically $0.01). Reconcile alone gets within ~$1 of Schwab; re-import + reconcile gets exact.
- Realized P/L magnitudes on previously-closed assigned-from-put positions will shift slightly — that's the bug being corrected.

Release notes: <https://github.com/ssandy33/regress/releases/tag/v0.5.6>

---

## v0.5.4 — Decision Dashboard (2026-05-12)

### Highlights

- **Dashboard now answers "what should I do next?"** The dashboard transforms from a passive overview into a ranked, action-oriented decision surface. A new Next Actions section surfaces the highest-priority work, the KPI row expands from 4 to 7 tiles, every card was upgraded with richer detail, and a new Data Readiness Banner makes data-quality gaps visible before they cause bad calls.
- **Closes the V0.5.4 — Decision Dashboard milestone** (8 issues, 6 PRs).

### Added

- Backend foundation — action engine, KPI extensions, and signal fields on `/api/dashboard` ([#163](https://github.com/ssandy33/regress/pull/163), closes [#146](https://github.com/ssandy33/regress/issues/146)).
- Data Readiness Banner with severity ranking and session dismiss ([#167](https://github.com/ssandy33/regress/pull/167), closes [#147](https://github.com/ssandy33/regress/issues/147)).
- Next Actions section with priority-ranked cards (up to 5 actions) ([#168](https://github.com/ssandy33/regress/pull/168), closes [#152](https://github.com/ssandy33/regress/issues/152)).

### Changed

- KPI row extended from 4 to 7 tiles — adds `largest_risk`, `premium_collected`, `realized_pl`, `largest_loser`; Upcoming Expirations card upgraded with earnings, premium-remaining, and suggested-window lines; Open Legs card upgraded with %-captured, risk, and action columns ([#169](https://github.com/ssandy33/regress/pull/169), closes [#148](https://github.com/ssandy33/regress/issues/148), [#149](https://github.com/ssandy33/regress/issues/149), [#150](https://github.com/ssandy33/regress/issues/150)).
- Positions card refactored into a triage table with cost-basis dual-line, %P/L, status, and next-action columns ([#174](https://github.com/ssandy33/regress/pull/174), closes [#151](https://github.com/ssandy33/regress/issues/151)).
- Recent Activity card refactored with filter chips and ticker search, repositioned lower on the page to make room for action-oriented surfaces ([#178](https://github.com/ssandy33/regress/pull/178), closes [#153](https://github.com/ssandy33/regress/issues/153)).

> **No migration required.** Frontend-only changes except the additive backend foundation in [#163](https://github.com/ssandy33/regress/pull/163) — no schema changes, no new env vars, no breaking API changes.

### Known issues

- [#125](https://github.com/ssandy33/regress/issues/125) — Schwab Trader API returns 0 transactions despite real account activity. Blocked on Schwab-side permission/scope investigation. CSV import is the workaround.
- [#133](https://github.com/ssandy33/regress/issues/133) — Dashboard notional value can show a small (~$24, ~0.4%) discrepancy vs Schwab's reported market value. Cosmetic; under investigation.

[Full release notes][rn-054] · [Compare][cmp-054]

---

## v0.5.3 (2026-05-09)

### Highlights

- **Real resolution events now overwrite earlier synthetic calendar stamps** ([#155](https://github.com/ssandy33/regress/pull/155), closes [#138](https://github.com/ssandy33/regress/issues/138)). The lifecycle finalizer (`recompute_position_state`) previously short-circuited any later write once a leg had any `closed_at`, which masked the real economic close when a synthetic post-expiration stamp was applied first and the resolving BTC / assignment / called-away trade was imported later. Real resolution now takes precedence over synthetic placeholders regardless of import order.
- **Closes the V0.4 — Journal Reliability milestone.** Together with [#136](https://github.com/ssandy33/regress/pull/136), [#137](https://github.com/ssandy33/regress/pull/137), [#139](https://github.com/ssandy33/regress/issues/139), and [#140](https://github.com/ssandy33/regress/pull/140), the journal is now trustworthy across the lifecycle edge cases tracked under V0.4.

### Fixed

- `recompute_position_state` no longer treats a synthetic calendar `closed_at` as a finalized state. Real resolution events (BTC, assignment, called-away) correctly overwrite synthetic stamps on already-closed legs ([#155](https://github.com/ssandy33/regress/pull/155)).

> **Migration:** run `make reconcile-positions ARGS=--apply` (or Settings → Reconcile Journal) to refresh any leg whose synthetic stamp may be masking a real close. If you've already reconciled after [#136](https://github.com/ssandy33/regress/pull/136) / [#137](https://github.com/ssandy33/regress/pull/137) and have no stuck synthetic stamps, this is a no-op.

### Known issues

- [#125](https://github.com/ssandy33/regress/issues/125) — Schwab Trader API returns 0 transactions despite real account activity. Blocked on Schwab-side permission/scope investigation. CSV import is the workaround.
- [#133](https://github.com/ssandy33/regress/issues/133) — Dashboard notional value can show a small (~$24, ~0.4%) discrepancy vs Schwab's reported market value. Cosmetic; under investigation.

[Full release notes][rn-053] · [Compare][cmp-053]

---

## v0.5.2 (2026-05-09)

### Highlights

- **Reconcile Journal action in Settings** ([#140](https://github.com/ssandy33/regress/pull/140), closes [#139](https://github.com/ssandy33/regress/issues/139)). The position-lifecycle reconcile that was previously CLI-only (`backend/scripts/reconcile_positions.py`) is now exposed as a non-destructive UI surface in Settings, above the Danger Zone. Operators can preview the diff and explicitly Apply — same Preview/Apply pattern as Sync. Fixes the workflow where users with stale `Trade.closed_at` values (e.g. the zombie legs structurally fixed in [#136](https://github.com/ssandy33/regress/pull/136)) had to SSH or run a local script to clean up their journal.

### Added

- New endpoint `POST /api/journal/reconcile` to perform the reconcile transactionally. The existing `GET /api/journal/reconcile/preview` is unchanged.
- New Settings UI section "Reconcile Journal" above the Danger Zone, with Preview and Apply controls.

### Changed

- `backend/scripts/reconcile_positions.py` is now a thin wrapper around the shared `reconcile` service so UI and CLI behavior stay in lockstep.

> **No migration required.** Pure addition: new endpoint, new UI section, no schema changes, no breaking changes. Users still carrying legs with `NULL` `closed_at` from before [#136](https://github.com/ssandy33/regress/pull/136) can now run Settings → Reconcile Journal (Preview, then Apply) instead of SSH-ing to run `make reconcile-positions`.

### Known issues

- [#125](https://github.com/ssandy33/regress/issues/125) — Schwab Trader API returns 0 transactions despite real account activity. Blocked on Schwab-side permission/scope investigation. CSV import ([#126](https://github.com/ssandy33/regress/pull/126)) is the workaround.
- [#133](https://github.com/ssandy33/regress/issues/133) — Dashboard notional value can show a small (~$24, ~0.4%) discrepancy vs Schwab's reported market value. Cosmetic; under investigation.

[Full release notes][rn-052] · [Compare][cmp-052]

---

## v0.5.1 (2026-05-09)

### Highlights

- **Persist `Trade.closed_at` on consumed legs** ([#136](https://github.com/ssandy33/regress/pull/136)). Fixes a bug where closed option legs kept a `NULL` `closed_at` value, leaving them visible as zombies in the dashboard's "Open legs" panel even after the position was fully wheeled out and re-imported. Reported when 17 legs survived a clean + reimport cycle. The closing trade's timestamp is now stamped onto every leg it consumes (FIFO + assignment/called-away + expiration paths).

> **Migration required.** After deploying, run `cd backend && python -m scripts.reconcile_positions --apply` (or `make reconcile-positions ARGS=--apply`) to re-stamp `Trade.closed_at` on existing legs that were closed before this fix shipped. The dashboard's "Open legs" KPI should drop accordingly.

### Known issues

- [#125](https://github.com/ssandy33/regress/issues/125) — Schwab Trader API returns 0 transactions despite real account activity. Blocked on Schwab-side permission/scope investigation. CSV import ([#126](https://github.com/ssandy33/regress/pull/126)) is the workaround.
- [#133](https://github.com/ssandy33/regress/issues/133) — Dashboard notional value can show a small (~$24, ~0.4%) discrepancy vs Schwab's reported market value. Cosmetic; under investigation.

[Full release notes][rn-051] · [Compare][cmp-051]

---

## v0.5.0 (2026-05-09)

### Highlights

- **CSV import for historical Schwab options trades** ([#126](https://github.com/ssandy33/regress/pull/126)). Workaround for accounts where the Schwab Trader API returns 0 trades — upload an exported transactions CSV directly.
- **Position lifecycle tracking** ([#127](https://github.com/ssandy33/regress/pull/127)). Imports now correctly track position state, equity legs, and aggregated shares across rolls and partial fills. Includes a one-shot reconciliation script (`make reconcile-positions ARGS=--apply`) for cleaning up existing journals.
- **Data-management UI** ([#128](https://github.com/ssandy33/regress/pull/128)). New page to delete individual positions, individual trades, or clear the entire journal — no more raw SQL needed to recover from bad imports.
- **Position labels derived from state** ([#131](https://github.com/ssandy33/regress/pull/131)). Strategy dropdown removed from import and trade form; position labels (`csp` / `cc` / `wheel` / `holding`) are now computed automatically from the trade ledger.

> **Migration required.** After deploying, run `cd backend && python -m scripts.reconcile_positions --apply` (or `make reconcile-positions ARGS=--apply`) to re-derive labels and recompute lifecycle state on existing positions.

### Known issues

- [#125](https://github.com/ssandy33/regress/issues/125) — Schwab Trader API returns 0 transactions despite real account activity. Blocked on Schwab-side permission/scope investigation. CSV import ([#126](https://github.com/ssandy33/regress/pull/126)) is the workaround.
- [#133](https://github.com/ssandy33/regress/issues/133) — Dashboard notional value can show a small (~$24, ~0.4%) discrepancy vs Schwab's reported market value. Cosmetic; under investigation.

[Full release notes][rn-050] · [Compare][cmp-050]

---

## v0.4.2 — Schwab Import Fix (2026-05-06)

Patch release. Fixes a P0 bug where Schwab import returned 0 trades for users with real account activity, leaving the new dashboard empty.

### Fixed

- **Schwab import was returning 0 trades for users with real account activity** ([#120](https://github.com/ssandy33/regress/pull/120), closes [#119](https://github.com/ssandy33/regress/issues/119)) — the import path silently dropped data for accounts whose recent activity included assignments / called-away events, or whose activity was older than 30 days. Three contributing causes fixed:
  - **Backend transaction-types filter widened** in `schwab_client.py` — the request to Schwab's transactions endpoint now includes `RECEIVE_AND_DELIVER` alongside `TRADE`, so assignments and called-away events are returned. Previously only `TRADE` was requested, which made the existing `RECEIVE_DELIVER → assignment / called_away` mappings in `_INSTRUCTION_MAP` unreachable.
  - **Default date range widened from 30 to 90 days** in `ImportModal.jsx` (server cap remains 365 from [#75](https://github.com/ssandy33/regress/pull/75)), so accounts whose latest activity is older than a month aren't silently empty on first import.
  - **Empty-preview escape hatch** — when a preview returns 0 trades, an inline banner now offers a one-click **"Look back 365 days"** button that re-runs the preview against the maximum allowed window, instead of forcing the user to cancel and start over.

### Notes

- No breaking changes; no migrations; no new env vars.
- This unblocks the unified Dashboard ([0.4.0](#040--2026-05-05--unified-dashboard) headline) for users who were seeing empty cards because their import was silently dropping data. P0 bug.

[Full release notes][rn-042] · [Compare][cmp-042]

---

## v0.4.1 — Dark Mode Toggle Fix (2026-05-05)

Patch release. Single fix to make the in-app dark-mode toggle actually drive every `dark:` component variant.

### Fixed

- **Dark-mode toggle now drives every `dark:` component variant** ([#118](https://github.com/ssandy33/regress/pull/118), closes [#117](https://github.com/ssandy33/regress/issues/117)) — the toggle in the header was previously only flipping the body background; component cards, tables, and banners stayed in their light style because Tailwind v4's `dark:` variant defaulted to OS preference instead of the in-app `.dark` class. One-line styling fix in `frontend/app/globals.css` adds `@custom-variant dark (&:where(.dark, .dark *));` to re-bind the `dark:` variant to the class strategy that drives 512 component-level variants throughout the app. Adds a `data-testid` on the toggle and two new Playwright e2e tests covering OS-light-with-toggle and OS-dark-with-toggle flows.

### Notes

- No breaking changes; no migrations; no new env vars.
- Visual change is what users were *expecting* the toggle to do all along.

[Full release notes][rn-041] · [Compare][cmp-041]

---

## v0.4.0 — Unified Dashboard (2026-05-05)

First minor release since v0.3.x. Introduces a unified Dashboard as the default landing experience, summarizing positions, open legs, upcoming expirations, data readiness, and recent activity at a glance.

### Added

- **Unified Dashboard at `/dashboard`** ([#116](https://github.com/ssandy33/regress/pull/116), closes [#114](https://github.com/ssandy33/regress/issues/114)) — new default landing route with a five-card layout: Positions, Open Legs, Upcoming Expirations, Data Readiness, Recent Activity.
- **New `/api/dashboard` endpoint** aggregating all five cards' data in a single response.
- **Parallelized Schwab quote fan-out** via `ThreadPoolExecutor` so dashboard loads do not serialize one quote-per-position.
- **`?position=` deep-link consumer in `JournalPage`** so dashboard rows can link directly to the relevant journal entry.

### Changed

- **Route reshuffle** — Analysis moved from `/` to `/analysis`; `/` now redirects to `/dashboard`. Bookmarked `/?session=X` URLs are preserved (the redirect carries `session` through).
- **Header nav** updated with a new **Analysis** link alongside Dashboard / Journal.

### Notes

- No breaking API changes; no migrations; no new env vars.
- Follow-up: [#115](https://github.com/ssandy33/regress/issues/115) tracks consolidating inline Card/StatCard usages introduced alongside this work.

[Full release notes][rn-040] · [Compare][cmp-040]

---

## v0.3.2 — Dependency Updates & Schwab Fixes (2026-05-05)

### Changed

- Dependency bumps (security + routine maintenance) — pytest 8.3.4 → 9.0.3 (with pytest-asyncio 0.25.0 → 1.3.0 to resolve compatibility), cryptography 46.0.5 → 46.0.7, python-dotenv 1.0.1 → 1.2.2, next 16.1.7 → 16.2.4, axios 1.13.6 → 1.15.2, follow-redirects 1.15.11 → 1.16.0, protocol-buffers-schema 3.6.0 → 3.6.1, picomatch ([#105](https://github.com/ssandy33/regress/pull/105), [#107](https://github.com/ssandy33/regress/pull/107), [#108](https://github.com/ssandy33/regress/pull/108), [#109](https://github.com/ssandy33/regress/pull/109), [#110](https://github.com/ssandy33/regress/pull/110), [#111](https://github.com/ssandy33/regress/pull/111), [#112](https://github.com/ssandy33/regress/pull/112), [#113](https://github.com/ssandy33/regress/pull/113))

### Fixed

- Schwab import: use `/accounts/accountNumbers` endpoint for hash ([#103](https://github.com/ssandy33/regress/pull/103))
- Account hash validation now allows hyphens and underscores ([#102](https://github.com/ssandy33/regress/pull/102), closes [#98](https://github.com/ssandy33/regress/issues/98))
- Add `SCHWAB_ENCRYPTION_KEY` to backend environment in `docker-compose.prod.yml` ([#101](https://github.com/ssandy33/regress/pull/101))

[Full release notes][rn-032] · [Compare][cmp-032]

---

## v0.3.1 — Deploy & Observability Fixes (2026-03-22)

### Fixed

- **Caddy DNS resolution in Docker container** ([#96](https://github.com/ssandy33/regress/pull/96)) — Caddy couldn't reach Let's Encrypt due to systemd-resolved being inaccessible from inside the container. Added explicit DNS servers (Cloudflare + Google).
- **Deploy directory mismatch** ([#97](https://github.com/ssandy33/regress/pull/97), closes [#95](https://github.com/ssandy33/regress/issues/95)) — CI/CD was deploying to `/opt/regression-tool` but containers run from `~/regress`, making every deploy a no-op.
- **`SchwabClientError` logging in journal import handlers** ([#100](https://github.com/ssandy33/regress/pull/100), closes [#99](https://github.com/ssandy33/regress/issues/99)) — Error was silently swallowed, making 502s impossible to diagnose from production logs.
- **Frontend Docker build** ([#94](https://github.com/ssandy33/regress/pull/94)) — `COPY --from=build /app/public ./public` failed when no `public/` directory exists. Added `mkdir -p public` to the build step.

### Added

- **Slack webhook notifications** ([#94](https://github.com/ssandy33/regress/pull/94)) — `SlackNotifier` service for deploy/startup and health degradation events. Reads `SLACK_WEBHOOK_URL` from environment.

[Full release notes][rn-031] · [Compare][cmp-031]

---

## v0.3.0 — Observability: Loki + Grafana Log Aggregation (2026-03-22)

Phase 2 of the observability epic ([#64](https://github.com/ssandy33/regress/issues/64)). Adds centralized log aggregation, replacing the need for SSH + `docker logs` to debug production issues.

### Added

- **Loki + Grafana for centralized log aggregation** ([#93](https://github.com/ssandy33/regress/pull/93), closes [#66](https://github.com/ssandy33/regress/issues/66))
  - Loki 3.4.2 with local filesystem storage and 14-day retention
  - Grafana 11.5.2 with pre-provisioned dashboards and alerting
  - Docker Loki log driver on backend + frontend containers
  - Caddy reverse proxy route at `/grafana/`
- **Pre-built dashboards** — "Application Logs" (filterable by container, level, module) and "Errors" (ERROR/WARNING level with stat panels)
- **Alerting** — error rate alert rule (>5 errors in 5 min) wired to Slack contact point
- **New env vars** — `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD` (required), `GRAFANA_ROOT_URL`, `SLACK_WEBHOOK_URL`
- New backend dependency: `PyYAML==6.0.2` (config validation tests)

> **Deployment notes.** Install the Loki Docker plugin before deploying:
> ```
> docker plugin install grafana/loki-docker-driver:latest --alias loki --grant-all-permissions
> ```
> Grafana accessible at `https://<domain>/grafana/` after deployment. `GRAFANA_ADMIN_PASSWORD` must be set — service will not start without it. No DB migrations; no breaking API changes.

### Tests

- 46 config validation tests added; 3 infrastructure tests skipped (require running Docker environment).

[Full release notes][rn-030] · [Compare][cmp-030]

---

## v0.2.0 — Bug Fixes & Code Quality (2026-03-22)

### Changed

- **Removed `GITHUB_ID`/`GITHUB_SECRET` from backend container** ([#81](https://github.com/ssandy33/regress/pull/81), closes [#28](https://github.com/ssandy33/regress/issues/28)) — eliminates unnecessary OAuth secrets from the backend Docker image; these are only needed by the Next.js frontend for NextAuth.
- **Aligned frontend auth middleware to check only `NEXTAUTH_SECRET`** ([#87](https://github.com/ssandy33/regress/pull/87), closes [#80](https://github.com/ssandy33/regress/issues/80)) — matches the backend's simplified auth check.
- **GitHub Actions upgraded to Node.js 24-compatible versions** ([#91](https://github.com/ssandy33/regress/pull/91), closes [#79](https://github.com/ssandy33/regress/issues/79)) — ahead of the June 2026 deprecation deadline.

### Added (tests)

- Unit tests for `CacheService` ([#88](https://github.com/ssandy33/regress/pull/88), closes [#82](https://github.com/ssandy33/regress/issues/82)) — 22 tests covering get, set, TTL expiration, stale cache, large payloads, edge cases.
- Unit tests for transforms and parsing utilities ([#89](https://github.com/ssandy33/regress/pull/89), closes [#83](https://github.com/ssandy33/regress/issues/83)) — 60 tests covering `align_datasets()`, `_infer_frequency()`, `parse_date()`, `to_float()`, `to_int()`. Documents a known `IndexError` in `align_datasets()` when all data is NaN after alignment.
- Expanded settings router test coverage ([#90](https://github.com/ssandy33/regress/pull/90), closes [#84](https://github.com/ssandy33/regress/issues/84)) — 26 tests for 8 previously untested endpoints: cache clear/freshness, health checks, backup/restore, cache refresh.

### Notes

- All 13 issues in the V0.2 milestone closed.
- No breaking changes, no new env vars, no migrations.
- 108 new tests added (total suite 414+).

[Full release notes][rn-020] · [Compare][cmp-020]

---

## v0.1.1 — Bug Fixes (2026-03-22)

First tagged release.

### Fixed

- **Schwab import 502 on large date ranges** ([#75](https://github.com/ssandy33/regress/pull/75), closes [#73](https://github.com/ssandy33/regress/issues/73)) — adds 365-day date range validation to import endpoints, returning a clear 422 instead of a generic 502. Hardens date validation and logs Schwab error response bodies for debugging.
- **Import modal dismiss via ESC and backdrop click** ([#76](https://github.com/ssandy33/regress/pull/76), closes [#72](https://github.com/ssandy33/regress/issues/72)) — adds keyboard + backdrop handlers with guards to prevent accidental dismissal during active imports; accessibility improvements (`aria-label` on backdrop).
- **Refactored `SchwabAuthError` to use error codes** ([#77](https://github.com/ssandy33/regress/pull/77), closes [#71](https://github.com/ssandy33/regress/issues/71)) — introduces a `SchwabAuthCode` enum with 7 stable error codes, replacing brittle substring matching in auth error handling. All raise sites tagged with appropriate codes.

### Notes

- No breaking changes, no new env vars, no migrations.

[Full release notes][rn-011] _(no Compare link — first tagged release)_

---

## Maintaining this page

When a new release is cut:

1. Move the **Unreleased** section's bullets under a new version heading with the release date.
2. Reset **Unreleased** to empty subsections (`Added`, `Changed`, `Fixed`, `Removed`, `Security`).
3. Add a "Full release notes" link to the corresponding GitHub Release.
4. Add a row to the **Versions at a glance** table at the top of the page.
5. Add a **Migration required** entry under that callout if the release needs a reconcile, env var, or other deploy-time action.

When a PR merges to `main` between releases, append a one-line entry under the appropriate **Unreleased** subsection with the PR number.

<!-- Reference-style links: keep at bottom for clean diffs. -->
[rn-0571]: https://github.com/ssandy33/regress/releases/tag/v0.5.7.1
[rn-057]: https://github.com/ssandy33/regress/releases/tag/v0.5.7
[rn-0563]: https://github.com/ssandy33/regress/releases/tag/v0.5.6.3
[rn-0562]: https://github.com/ssandy33/regress/releases/tag/v0.5.6.2
[rn-0561]: https://github.com/ssandy33/regress/releases/tag/v0.5.6.1
[rn-055]: https://github.com/ssandy33/regress/releases/tag/v0.5.5
[rn-054]: https://github.com/ssandy33/regress/releases/tag/v0.5.4
[rn-053]: https://github.com/ssandy33/regress/releases/tag/v0.5.3
[rn-052]: https://github.com/ssandy33/regress/releases/tag/v0.5.2
[rn-051]: https://github.com/ssandy33/regress/releases/tag/v0.5.1
[rn-050]: https://github.com/ssandy33/regress/releases/tag/v0.5.0
[rn-042]: https://github.com/ssandy33/regress/releases/tag/v0.4.2
[rn-041]: https://github.com/ssandy33/regress/releases/tag/v0.4.1
[rn-040]: https://github.com/ssandy33/regress/releases/tag/v0.4.0
[rn-032]: https://github.com/ssandy33/regress/releases/tag/v0.3.2
[rn-031]: https://github.com/ssandy33/regress/releases/tag/v0.3.1
[rn-030]: https://github.com/ssandy33/regress/releases/tag/v0.3.0
[rn-020]: https://github.com/ssandy33/regress/releases/tag/v0.2.0
[rn-011]: https://github.com/ssandy33/regress/releases/tag/v0.1.1

[cmp-0571]: https://github.com/ssandy33/regress/compare/v0.5.7...v0.5.7.1
[cmp-057]: https://github.com/ssandy33/regress/compare/v0.5.6.3...v0.5.7
[cmp-0563]: https://github.com/ssandy33/regress/compare/v0.5.6.2...v0.5.6.3
[cmp-0562]: https://github.com/ssandy33/regress/compare/v0.5.6.1...v0.5.6.2
[cmp-0561]: https://github.com/ssandy33/regress/compare/v0.5.6...v0.5.6.1
[cmp-055]: https://github.com/ssandy33/regress/compare/v0.5.4...v0.5.5
[cmp-054]: https://github.com/ssandy33/regress/compare/v0.5.3...v0.5.4
[cmp-053]: https://github.com/ssandy33/regress/compare/v0.5.2...v0.5.3
[cmp-052]: https://github.com/ssandy33/regress/compare/v0.5.1...v0.5.2
[cmp-051]: https://github.com/ssandy33/regress/compare/v0.5.0...v0.5.1
[cmp-050]: https://github.com/ssandy33/regress/compare/v0.4.2...v0.5.0
[cmp-042]: https://github.com/ssandy33/regress/compare/v0.4.1...v0.4.2
[cmp-041]: https://github.com/ssandy33/regress/compare/v0.4.0...v0.4.1
[cmp-040]: https://github.com/ssandy33/regress/compare/v0.3.2...v0.4.0
[cmp-032]: https://github.com/ssandy33/regress/compare/v0.3.1...v0.3.2
[cmp-031]: https://github.com/ssandy33/regress/compare/v0.3.0...v0.3.1
[cmp-030]: https://github.com/ssandy33/regress/compare/v0.2.0...v0.3.0
[cmp-020]: https://github.com/ssandy33/regress/compare/v0.1.1...v0.2.0
