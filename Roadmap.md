# Roadmap

_Last updated: 2026-05-24 (**Contract v1 Wave 2 shipped — Schemathesis contract test suite.** Second Platform-lane Wave of [milestone #28 — Contract v1](https://github.com/ssandy33/regress/milestone/28). No SemVer tag. Wires Wave 1's committed OpenAPI snapshot into a runtime contract test suite at `backend/tests/contract/` — Schemathesis generates Hypothesis examples for every documented operation and asserts the live FastAPI app's responses conform. Test counts: **24 passed / 40 skipped / 0 failed (~5s)** in the existing `backend-integration` CI job (no new job). The 40-endpoint `DAY_1_EXCLUSIONS` punch-list filed as 5 grouped Wave 2.5 sub-issues ([#311](https://github.com/ssandy33/regress/issues/311) – [#315](https://github.com/ssandy33/regress/issues/315)). `tenacity>=9.1.2,<10` dep bump for Schemathesis 4.x. Closes #305 (PR [#310](https://github.com/ssandy33/regress/pull/310), merge commit [`e87561c`](https://github.com/ssandy33/regress/commit/e87561c3fe32528a393b04e3246371d06d0001b4)). CodeRabbit rate-limited mid-review (2 minor lint nits deferred to [#316](https://github.com/ssandy33/regress/issues/316)). Milestone #28 stays open: Wave 2.5 (5 punch-list sub-issues) in flight; Wave 3 (#306 codegen / #307 migration) now **unblocked**. **Earlier today — Contract v1 Wave 1 shipped — OpenAPI snapshot + CI drift + CLAUDE.md.** First Platform-lane Wave of milestone #28. No SemVer tag (Platform-lane methodology infrastructure). Wave 1 commits `backend/openapi/openapi.json` (53 paths) + deterministic regen script (`python -m openapi.regen` from `backend/`) + new `OpenAPI drift check` CI step inside `backend-unit` that fails PRs whose route shapes have drifted from the committed snapshot + CLAUDE.md API Contract section updated from interim discipline to real conventions. Closes #302 #304 ([#303](https://github.com/ssandy33/regress/issues/303) closed manually post-merge — multi-issue squash auto-close non-determinism). PR [#309](https://github.com/ssandy33/regress/pull/309), merge commit [`55c9166`](https://github.com/ssandy33/regress/commit/55c916617b1f31058edd20bd36e863f7ae6a29e0). **Contributor heads-up:** when you change a route shape, regen the snapshot with `python -m openapi.regen` from `backend/` — CI enforces it. **Earlier today (v1.2.0):** Per-trade entry-rule compliance + Quality v1 GA. New `GET /api/okrs/entry-compliance/{summary,trades}` endpoints (KR-5 producer-side), optional `_hint` fields on journal-entry form, new `trade_entry_compliance` table. Classifier per-test heuristic upgrade (#298). TDD methodology pilot retrospective (#271) — Red→Green→Refactor now standard practice. **[Milestone #27 — Quality v1 (TDD Adoption + Test Pyramid)](https://github.com/ssandy33/regress/milestone/27) CLOSED — Quality v1 GA.** Three-wave arc shipped: Wave 1 (PR #296, foundation) + Wave 2 (PR #300, `tdd_red` gate + Playwright tags + CLAUDE.md Testing Requirements) + Wave 3 (PR #301, pilot + classifier upgrade). `git log` bookmark `quality-v1-shipped` applied to merge commit [`d189885`](https://github.com/ssandy33/regress/commit/d1898857d327983789bdedd65f57f4981952ea97). Closes #160 (also part of [milestone #9 — V-future OKR Scorecard](https://github.com/ssandy33/regress/milestone/9), which stays open), #271, #298. PR [#301](https://github.com/ssandy33/regress/pull/301). Known follow-up: `check_tdd_red` false-positive on multiline string fixtures. KR-5 consumer-side hand-off in #157. **V1.2 rescope (2026-05-24):** v1.2.0's SemVer minor digit was consumed by per-trade entry-rule compliance + Quality v1 GA, NOT by the originally-planned Cache-first fundamentals architecture. Milestone [#4](https://github.com/ssandy33/regress/milestone/4) (previously "V1.2 — Cache-first fundamentals architecture") was renamed to **V-future — Cache-first fundamentals architecture (rescoped from V1.2)** to reflect that the V1.2 slot is now consumed. [#291](https://github.com/ssandy33/regress/issues/291) (Phase 1 of [ADR #290](https://github.com/ssandy33/regress/discussions/290)) will ship in a future minor. **V1.1 reuse note:** the originally-planned v1.1 OKR Scorecard theme also lives under [V-future — OKR Scorecard (rescoped from V1.1)](https://github.com/ssandy33/regress/milestone/9); #160 (one of its 4 issues) shipped here. Next themed release: **V1.3 — Platform: Observability & Architecture Docs**. Platform lane: Quality v1 GA ([#27](https://github.com/ssandy33/regress/milestone/27)) — CLOSED; Contract v1 ([#28](https://github.com/ssandy33/regress/milestone/28)) — Wave 1 shipped, Waves 2-3 remain; Platform v2 ([#29](https://github.com/ssandy33/regress/milestone/29)) parallel to V1.x)_

_See also: [Changelog](Changelog) — everything already delivered, release by release. [Strategy](Strategy) — longer-form vision, the [North Star](Strategy#north-star), and the five [product pillars](Strategy#product-pillars) this roadmap tags each release against._

> **This page looks forward only — planned work, not shipped work.** For what has already been delivered, see the **[Changelog](Changelog)**.

> **Currently shipped:** [**v1.2.0**](https://github.com/ssandy33/regress/releases/tag/v1.2.0) — 2026-05-24. First MINOR on the v1.2 line: per-trade entry-rule compliance API (`GET /api/okrs/entry-compliance/{summary,trades}`, KR-5 producer-side) + optional `_hint` fields on journal-entry form + new `trade_entry_compliance` table (closes [#160](https://github.com/ssandy33/regress/issues/160)). Bundles Platform-lane Wave 3 of Quality v1: TDD methodology pilot retrospective ([#271](https://github.com/ssandy33/regress/issues/271)) and classifier per-test heuristic upgrade ([#298](https://github.com/ssandy33/regress/issues/298)). **Closes [milestone #27 — Quality v1 (TDD Adoption + Test Pyramid)](https://github.com/ssandy33/regress/milestone/27) — Quality v1 GA**: TDD methodology + test pyramid are now standard practice. `git log` bookmark `quality-v1-shipped` applied. KR-5 consumer-side hand-off in [#157](https://github.com/ssandy33/regress/issues/157). Known follow-up: `check_tdd_red` false-positive on multiline string fixtures. Full release history → [Changelog](Changelog).
>
> **Next up:** **V1.3 — Platform: Observability & Architecture Docs** ([milestone #5](https://github.com/ssandy33/regress/milestone/5)) — Prometheus + Grafana observability (Phase 3 of epic [#64](https://github.com/ssandy33/regress/issues/64)) and C4 architecture documentation.
>
> **Rescoping note (2026-05-24).** v1.2.0 was originally planned as **V1.2 — Cache-first fundamentals architecture** (Phase 1 of [ADR #290](https://github.com/ssandy33/regress/discussions/290), single-issue [#291](https://github.com/ssandy33/regress/issues/291)). The slot was consumed by per-trade entry-rule compliance + Quality v1 GA instead, after [#160](https://github.com/ssandy33/regress/issues/160) and Quality v1 Wave 3 became higher priority. The cache-first work now lives under **V-future — Cache-first fundamentals architecture (rescoped from V1.2)** ([milestone #4](https://github.com/ssandy33/regress/milestone/4)) and will be scheduled into a future minor.
>
> **Earlier rescoping note (2026-05-23).** v1.1.0 was originally planned as the OKR Scorecard. That theme was rescoped after the per-position research workflow took priority; the remaining OKR Scorecard issues ([#157](https://github.com/ssandy33/regress/issues/157), [#159](https://github.com/ssandy33/regress/issues/159), [#181](https://github.com/ssandy33/regress/issues/181)) now live under **V-future — OKR Scorecard (rescoped from V1.1)** ([milestone #9](https://github.com/ssandy33/regress/milestone/9)) and will be scheduled into a future minor. [#160](https://github.com/ssandy33/regress/issues/160) (one of the four OKR Scorecard issues) shipped early as part of v1.2.0; the milestone stays open with the remaining three.

This page mirrors the active [GitHub Milestones](https://github.com/ssandy33/regress/milestones). The **source of truth is the issue tracker** — if a milestone, priority, or issue scope changes there, this page is updated to match. Treat any drift as a wiki bug, not a planning bug.

## Planned releases

Each release is tagged with the [product pillar](Strategy#product-pillars) it advances — the five durable strategy bets defined on the [Strategy](Strategy) page. The pillar answers *which part of the trader's cockpit this release makes real*.

| Release | Product pillar | Goal | Issues |
|---|---|---|---|
| **V1.3 — Platform: Observability & Architecture Docs** | Platform foundation _(not a product pillar)_ | The post-1.0 platform work that is *not* security: Prometheus + Grafana observability (Phase 3 of epic [#64](https://github.com/ssandy33/regress/issues/64)) and C4 architecture documentation. (Promoted to next themed release after v1.2.0's rescope consumed the V1.2 slot.) | [#67](https://github.com/ssandy33/regress/issues/67) (P2 observability), [#31](https://github.com/ssandy33/regress/issues/31) (P2 C4 diagrams) |
| **V1.4 — UX polish & PR review follow-ups** | Cross-cutting _(spans pillars)_ | Pay down PR-review debt without context-switching off main themes. Bundle of small (<1 day) items; runs in parallel as fill-in work. | [#115](https://github.com/ssandy33/regress/issues/115) (P3), [#121](https://github.com/ssandy33/regress/issues/121) (P3), [#133](https://github.com/ssandy33/regress/issues/133) (P3), [#86](https://github.com/ssandy33/regress/issues/86) (test backfill), + ~21 more |
| **V1.5 — Trade Sync & Wheel Analytics** | [Trade memory & cycle analytics](Strategy#trade-memory-and-cycle-analytics) (primary) | Make the journal stay current automatically and surface how each wheel cycle and trade has performed. The original V1.2 theme, regrouped as its own focused release after V1.2 was narrowed to the cache-first foundation. | [#74](https://github.com/ssandy33/regress/issues/74) (P1 background Schwab sync), [#161](https://github.com/ssandy33/regress/issues/161) (P0 wheel-cycle rollup), [#52](https://github.com/ssandy33/regress/issues/52) (P1 win/loss tracking) |
| **V-future — Cache-first fundamentals architecture (rescoped from V1.2)** | Platform/reliability _(not a product pillar)_ · enables [Trade memory & cycle analytics](Strategy#trade-memory-and-cycle-analytics) downstream via the cache layer | Focused single-issue release implementing Phase 1 of [ADR #290](https://github.com/ssandy33/regress/discussions/290): replace yfinance with FMP behind a cache-first service adapter, introduce `company_overviews` table + background refresh worker, retire the v1.1.1 yfinance workarounds. **Rescoped from V1.2 on 2026-05-24** when per-trade entry-rule compliance + Quality v1 GA consumed the V1.2 minor slot. Will be scheduled into a future minor. | [#291](https://github.com/ssandy33/regress/issues/291) ([ADR #290](https://github.com/ssandy33/regress/discussions/290) Phase 1) ([milestone #4](https://github.com/ssandy33/regress/milestone/4)) |
| **V-future — OKR Scorecard (rescoped from V1.1)** | [Configurable trading system](Strategy#configurable-trading-system) · [Portfolio-aware cockpit](Strategy#portfolio-aware-decision-cockpit) | The period-scoped OKR layer on top of V1.0's rules: 6-KR dashboard scorecard above the KPI row, per-trade entry-rule compliance tagging (KR-5), plus the Recovery Plan AI narration layer. **Rescoped from V1.1 on 2026-05-23** when the Stock Research page took the v1.1.0 slot. [#160](https://github.com/ssandy33/regress/issues/160) (KR-5 producer-side) shipped early as part of v1.2.0 on 2026-05-24; the remaining three issues stay in the milestone for a future minor. Per ADR-001, OKRs read rules — never the reverse. | [#159](https://github.com/ssandy33/regress/issues/159) (P0), ~~[#160](https://github.com/ssandy33/regress/issues/160)~~ (P1, shipped in v1.2.0), [#181](https://github.com/ssandy33/regress/issues/181) (P1), [#157](https://github.com/ssandy33/regress/issues/157) ([milestone #9](https://github.com/ssandy33/regress/milestone/9)) |

_Shipped milestones through V1.0 (v1.0.0) — plus the v1.0.1 hotfix, the v1.0.2 / v1.0.3 / v1.0.4 / v1.0.5 / v1.0.6 / v1.0.7 / v1.0.8 / v1.0.9 / v1.0.10 point releases, **v1.1.0** (first MINOR — per-position Stock Research page), the **v1.1.1** polish patch, and **v1.2.0** (per-trade entry-rule compliance + Quality v1 GA) — are recorded in the [Changelog](Changelog), not here. **Platform lane: Quality v1 GA** ([milestone #27](https://github.com/ssandy33/regress/milestone/27)) shipped 2026-05-24 alongside v1.2.0 — three-wave arc complete._

## Platform lane

The Platform lane runs **parallel** to the V1.x feature lane above. It carries the methodology, tooling, and language-platform work that *enables* the product lane rather than shipping product features. **The two lanes interleave in time** — V1.1 / V1.2 / etc. ship from the existing Python backend independently of Platform-lane milestones, and Platform-lane milestones progress in the background.

The Platform lane is sequenced **Quality v1 → Contract v1 → Platform v2**. Each is a hard prerequisite for the next: contract tests need the integration-layer test pyramid; the TS port needs the frozen OpenAPI contract.

Quality v1 and Contract v1 ship **without their own SemVer tags** — they are methodology / tooling milestones, orthogonal to product version. **Platform v2 ships as `v2.0.0`** — the language change (Python → TypeScript) is a major bump even though the API contract is unchanged. Point releases on the 1.0 / 1.1 / 1.2 lines continue through Platform v2's development; the v2.0.0 cut happens when the final per-family cutover completes.

| Milestone | Anchor PRD | Goal | First-wave issues |
|---|---|---|---|
| **Quality v1 — TDD Adoption + Test Pyramid** ([#27](https://github.com/ssandy33/regress/milestone/27)) — **CLOSED 2026-05-24 (GA)** | [PRD #261](https://github.com/ssandy33/regress/discussions/261) | Adopt pragmatic TDD with an explicit unit / integration / E2E test pyramid; three CI jobs; per-AC test spread (0–1 E2E / 1–3 integration / 3–10 unit); pragmatic Red → Green → Refactor rhythm; conventions in CLAUDE.md. | **Wave 1 (shipped 2026-05-23, PR [#296](https://github.com/ssandy33/regress/pull/296)):** ~~[#265](https://github.com/ssandy33/regress/issues/265)~~, ~~[#266](https://github.com/ssandy33/regress/issues/266)~~, ~~[#267](https://github.com/ssandy33/regress/issues/267)~~ — markers/classifier/CI matrix. **Wave 2 (shipped 2026-05-23, PR [#300](https://github.com/ssandy33/regress/pull/300)):** ~~[#268](https://github.com/ssandy33/regress/issues/268)~~, ~~[#269](https://github.com/ssandy33/regress/issues/269)~~, ~~[#270](https://github.com/ssandy33/regress/issues/270)~~ — CLAUDE.md + `tdd_red` gate + Playwright tags. **Wave 3 (shipped 2026-05-24 in v1.2.0, PR [#301](https://github.com/ssandy33/regress/pull/301)):** ~~[#271](https://github.com/ssandy33/regress/issues/271)~~, ~~[#298](https://github.com/ssandy33/regress/issues/298)~~ — TDD pilot retrospective + classifier per-test heuristic. `git log` bookmark `quality-v1-shipped` applied to merge commit [`d189885`](https://github.com/ssandy33/regress/commit/d1898857d327983789bdedd65f57f4981952ea97). |
| **Contract v1 — OpenAPI as Source of Truth** ([#28](https://github.com/ssandy33/regress/milestone/28)) | [PRD #262](https://github.com/ssandy33/regress/discussions/262) | Commit `backend/openapi/openapi.json` as a CI-drift-checked snapshot artifact; contract tests via Schemathesis (integration layer); generate `frontend/api/` types from the spec via `openapi-typescript`. Code-first authoring direction. | **Wave 1 (shipped 2026-05-24, PR [#309](https://github.com/ssandy33/regress/pull/309)):** ~~[#302](https://github.com/ssandy33/regress/issues/302)~~, ~~[#303](https://github.com/ssandy33/regress/issues/303)~~, ~~[#304](https://github.com/ssandy33/regress/issues/304)~~ — committed `backend/openapi/openapi.json` snapshot (53 paths) + deterministic regen script (`python -m openapi.regen` from `backend/`) + `OpenAPI drift check` CI step inside `backend-unit` + CLAUDE.md API Contract section. Merge commit [`55c9166`](https://github.com/ssandy33/regress/commit/55c916617b1f31058edd20bd36e863f7ae6a29e0). **Wave 2 (shipped 2026-05-24, PR [#310](https://github.com/ssandy33/regress/pull/310)):** ~~[#305](https://github.com/ssandy33/regress/issues/305)~~ — Schemathesis contract test suite at `backend/tests/contract/` (24 passed / 40 skipped / 0 failed, ~5s). Merge commit [`e87561c`](https://github.com/ssandy33/regress/commit/e87561c3fe32528a393b04e3246371d06d0001b4). **Wave 2.5 (in flight):** 5 grouped sub-issues backfilling the 40-endpoint `DAY_1_EXCLUSIONS` punch-list — [#311](https://github.com/ssandy33/regress/issues/311) (Group A — settings non-auth, 11), [#312](https://github.com/ssandy33/regress/issues/312) (Group B — settings schwab/health-probe, 4), [#313](https://github.com/ssandy33/regress/issues/313) (Group C — health, 2), [#314](https://github.com/ssandy33/regress/issues/314) (Group D — assets + options, 4), [#315](https://github.com/ssandy33/regress/issues/315) (Group E — undocumented 400/502 on adversarial inputs, 19). **Wave 3 (unblocked):** [#306](https://github.com/ssandy33/regress/issues/306) (openapi-typescript codegen), [#307](https://github.com/ssandy33/regress/issues/307) (frontend migration to generated types). |
| **Platform v2 — TypeScript Backend Migration** ([#29](https://github.com/ssandy33/regress/milestone/29)) — ships as `v2.0.0` | [PRD #263](https://github.com/ssandy33/regress/discussions/263) · stack ADR [#264](https://github.com/ssandy33/regress/discussions/264) | Port the FastAPI/SQLAlchemy backend to Node.js LTS 22.x + Fastify + Drizzle + Zod, using a strangler-fig migration. Bug-for-bug Fernet-compatible token encryption during cutover. Frozen OpenAPI snapshot is the equivalence anchor. | _Filed JIT — first wave will be the four pre-flight verification spikes PF-P1 (Drizzle ↔ SQLAlchemy parity), PF-P2 (Schwab client port + contract corpus), PF-P3 (Vitest E2E proof), PF-P4 (contract equivalence)._ |

### Platform lane vs feature lane — explicit orthogonality

- **V1.x ships from Python.** V1.1 (Stock Research, shipped), V1.2 (Cache-first fundamentals architecture), V1.3 (Observability & Architecture Docs), V1.4 (UX polish), V1.5 (Trade Sync & Wheel Analytics) all ship from the existing FastAPI / SQLAlchemy backend. Platform-lane work does not block any of them.
- **The Platform lane ships when it ships.** Quality v1 → Contract v1 → Platform v2 runs in the background; the operator decides at each milestone boundary whether to interleave Platform-lane work with feature work or sprint on either lane independently.
- **v2.0.0 is the only Platform-lane SemVer event.** Quality v1 and Contract v1 do not bump the version. Platform v2's all-flip cutover is what cuts v2.0.0; once cut, the Python backend is retained for a 30-day soak then retired in a follow-up release.
- **The pilot bridge.** Quality v1's Wave 3 pilot ([#271](https://github.com/ssandy33/regress/issues/271)) was originally planned to ride V1.1's [#160](https://github.com/ssandy33/regress/issues/160). Now that V1.1 has been rescoped to the Stock Research page (shipped as v1.1.0), the pilot rides whichever OKR Scorecard issue from the rescoped milestone ships first — most likely [#160](https://github.com/ssandy33/regress/issues/160) when it lands in a future minor. The methodology proof-of-life happens on a real feature; it remains the only place the Platform lane materially touches the feature lane.

## Versioning

How the parallel tracks map to SemVer.

| Bump | Format | When it triggers | Examples |
|---|---|---|---|
| **MAJOR** | `vN.0.0` | Breaking runtime/language/contract change | `v2.0.0` (reserved for Platform v2 TS cutover) |
| **MINOR** | `v1.X.0` | A themed feature milestone (`V1.X — Theme`) ships | `v1.1.0` = V1.1.0 Stock Research page (shipped 2026-05-23), `v1.2.0` = V1.2 Trade Sync |
| **PATCH** | `v1.X.Y` | Point release of interleaved features/polish/fixes that doesn't fit a themed milestone | `v1.0.3` through `v1.0.8` are this shape |

Strict SemVer would call `v1.0.7` (per-position sizing cap %) a MINOR — it's a new feature. The project's looser convention treats the third digit as "iteration on the current MINOR line" so themed feature milestones (`V1.1`, `V1.2`, …) own the second digit. That's fine and well-precedented; it just means a PATCH here can include small additive features, not only bug fixes.

### Why Platform-lane work doesn't usually trigger SemVer events

SemVer signals to downstream consumers what to expect on upgrade — MAJOR means "things might break, read the migration guide." Quality v1 and Contract v1 are 100% internal: dev tooling, CI configuration, test markers, contract snapshots. **Zero API-surface change, zero schema change, zero deployed behavior change.** Burning major bumps on internal methodology would erode the SemVer signal — consumers who hit `v2.0.0` and find no behavior change stop trusting major-version reads.

**Platform v2 is the exception.** Language change (Python → TypeScript), runtime change (Python interpreter → Node.js LTS), ORM change (SQLAlchemy → Drizzle), dependency tree change. The API contract stays equivalent thanks to the strangler-fig plan, but the *implementation* is materially different — textbook MAJOR-bump territory. That is why `v2.0.0` is reserved for Platform v2 and not consumed by Quality v1 or Contract v1.

### Marking Platform-lane milestone completions without burning a version

When Quality v1 wraps, tag the wrapping commit `quality-v1-shipped` — a `git log` bookmark, not a SemVer tag. Call it out prominently in the release notes of whatever Feature-lane version ships it. Update this Roadmap's "Currently shipped" pointer to include the Platform-lane status. Same pattern for Contract v1 (`contract-v1-shipped`). This captures the inflection-point cultural signal without polluting the version line.

### Worked-example timeline

| Calendar event | Tag |
|---|---|
| Quality v1 wave 1 PRs land on `main` | _(no tag — awaits next release)_ |
| V1.1.0 Stock Research page ships (2026-05-23 — actual) | `v1.1.0` |
| Quality v1 wave 3 pilot lands as a follow-up | `vX.Y.Z` (PATCH on whichever line it rides — example only) |
| V1.2 Trade Sync ships, possibly bundling Quality v1 waves 1+2 | `v1.2.0` (+ `quality-v1-shipped` bookmark if wave 3 also landed) |
| Contract v1 PRs land progressively across the V1.2 / V1.3 calendar | _(no tag — rides feature releases)_ |
| V1.3 Observability ships, possibly bundling final Contract v1 issues | `v1.3.0` (+ `contract-v1-shipped` bookmark) |
| Platform v2 cutover begins; pre-release tags | `v2.0.0-rc.1`, `-rc.2`, … |
| TS replaces Python in production; v1 line frozen | `v2.0.0` |
| V1.4 polish issues migrate to a `V2.1 — UX polish` milestone | _(see "Post-v2.0.0" below)_ |

### Post-v2.0.0

Once `v2.0.0` ships, the `v1` line is frozen — no more `v1.X.Y` tags. Pending v1 work migrates **ahead of** the cutover, not after:

- **V1.4 (UX polish)** — if not shipped before `v2.0.0`, the milestone is renamed to **`V2.1 — UX polish`** (or split, if some issues become obsolete in the TS port). Migration happens during Platform v2's preparation, not after the cutover.
- **Any leftover v1.X.Y point-release backlog** — same pattern. Either ship pre-cutover or migrate to a `v2.X` milestone.
- **The 30-day soak.** The Python backend stays available read-only for 30 days post-cutover for rollback safety. No `v1.X.Y` patches during the soak — bug fixes go through Platform v2 (`v2.0.1`, etc.).

## Sequencing

- Forward order: **V1.2 → V1.3 → V1.4 → V1.5** (V1.1 shipped 2026-05-23 as the Stock Research page). V1.2 is the focused cache-first fundamentals architecture release; V1.5 carries the Trade Sync & Wheel Analytics bundle that originally lived in V1.2. The OKR Scorecard (originally V1.1) is rescoped to a future minor — see the **V-future** row in the [Planned releases](#planned-releases) table.
- **v1.0.3 through v1.0.8 were point releases on the 1.0 line.** v1.0.3 ([milestone V1.0.3](https://github.com/ssandy33/regress/milestone/20)) carried two production bug fixes (#207, #237) — release-carried fixes with no anchoring PRD — and **shipped 2026-05-19** (see [Changelog](Changelog)). v1.0.4 ([milestone V1.0.4](https://github.com/ssandy33/regress/milestone/23)) wired the ManagementTriggers rule monitor into the dashboard, anchored to PRD [#209](https://github.com/ssandy33/regress/discussions/209) (Trading Rules Layer) §R6, and **shipped 2026-05-19** (see [Changelog](Changelog)). v1.0.5 ([milestone V1.0.5](https://github.com/ssandy33/regress/milestone/24)) added the dedicated per-leg buy-to-close detail screen and fixed v1.0.4's dead "Inspect rule →" CTA, and **shipped 2026-05-19** (see [Changelog](Changelog)). v1.0.6 ([milestone V1.0.6](https://github.com/ssandy33/regress/milestone/25)) bundled four dashboard "Open option legs" panel enhancements (#246, #247, #248, #249) — a coherent themed release of UX/correctness work — and **shipped 2026-05-19** (see [Changelog](Changelog)). v1.0.7 ([milestone V1.0.7](https://github.com/ssandy33/regress/milestone/22)) shipped the per-position sizing-cap-% feature anchored to PRD [#209](https://github.com/ssandy33/regress/discussions/209) §R4, and **shipped 2026-05-20** (see [Changelog](Changelog)) — also notable as the first release on this project assembled via 8-worker parallel execution. v1.0.8 ([milestone V1.0.8](https://github.com/ssandy33/regress/milestone/26)) polished two dashboard surfaces — Rejected Strikes (#257/#258/#259) and Open option legs (#251/#252, both v1.0.6 carry-overs) — and **shipped 2026-05-20** (see [Changelog](Changelog)), reusing the parallel-execution methodology compressed to 5 workers. v1.0.9 ([milestone V1.0.9](https://github.com/ssandy33/regress/milestone/30)) added an optional, env-var-gated Axiom log sink to the backend (#273) — additive alongside today's JSON-to-stdout sink and the existing Loki/Grafana stack, byte-for-byte identical to today when `AXIOM_API_TOKEN` is unset — and **shipped 2026-05-22** (see [Changelog](Changelog)). Off-theme for V1.1 (OKR Scorecard); slotted as a PATCH on the 1.0 line per the [Versioning](#versioning) rules — feature/polish that doesn't fit a themed milestone. v1.0.10 ([milestone V1.0.10](https://github.com/ssandy33/regress/milestone/31)) bundled six bugs across the dashboard, journal, observability, and dependency surfaces (#277, #278, #274, #276, #164, #172) — headlined by the Schwab status-pill downgrade-on-failure fix (no more lying-green pill during expired-token outages) and 13 Dependabot vulnerabilities closed via `next 16.2.4 → 16.2.6` (1× SSRF + 4× middleware/proxy-bypass class + 8 transitive) — and **shipped 2026-05-22** (see [Changelog](Changelog)). Off-theme for V1.1; slotted as a PATCH on the 1.0 line per the [Versioning](#versioning) rules — release-carried bug bundle with no anchoring PRD. **v1.1.0** ([milestone V1.1.0 — Stock Research page](https://github.com/ssandy33/regress/milestone/32)) is the **first MINOR on the v1 line**: the per-position Stock Research page (`/positions/{id}/review`) wired to the dashboard `Review →` CTA, six purpose-built sections, 5 new backend endpoints, new `position_notes` table, new `yfinance>=0.2.50` dep. Single issue (#280), single PR (#283), built via a 5-worker parallel DAG and **shipped 2026-05-23** (see [Changelog](Changelog)). v1.1.0 also carries the **rescoping of V1.1**: the originally-planned OKR Scorecard theme moved to **V-future — OKR Scorecard (rescoped from V1.1)** ([milestone #9](https://github.com/ssandy33/regress/milestone/9)) when per-position research took priority. Version order is ship order. Per the [SDLC](SDLC) model, a release may carry PRD-less fixes; milestone-less releases are only PRD-less hotfixes (e.g. v1.0.1). 1.0.x point releases ship between the numbered minors without consuming a minor number.
- **v1.1.1** ([milestone V1.1.1 — Stock Research polish](https://github.com/ssandy33/regress/milestone/33)) is the first patch on the v1.1 line and **shipped 2026-05-23** (see [Changelog](Changelog)). Scope expanded from 3 to 6 issues after first-real-world-load triage of the v1.1.0 research page surfaced three upstream-data bugs that broke 4 of 6 sections: [#286](https://github.com/ssandy33/regress/issues/286) (Schwab `pricehistory` missing `periodType=year` + 4xx-retry waste — broke Sections B/C/E), [#287](https://github.com/ssandy33/regress/issues/287) (yfinance CookieCache permission denied in Docker — env-var-driven `YFINANCE_CACHE_DIR`), [#288](https://github.com/ssandy33/regress/issues/288) (yfinance 429 surfacing as JSONDecodeError + generic Section D copy — now narrowly classified as `YFinanceRateLimitedError` with friendlier `FailureTile` branches on Sections A + D). Plus the originally-planned three: [#284](https://github.com/ssandy33/regress/issues/284) (consolidate research `app_settings` cache helpers to `research_cache_utils.py`), [#285](https://github.com/ssandy33/regress/issues/285) (RegressionInsightCard explicit `unknown` factor bucket), [#281](https://github.com/ssandy33/regress/issues/281) (postcss Dependabot verify-and-close — confirmed `postcss@8.4.31` via the v1.0.10 `next` transitive bump). Built via a 3-worker parallel DAG off `feat/v1.1.1` + an orchestrator-verified Dependabot close. Single PR ([#289](https://github.com/ssandy33/regress/pull/289)). Off-theme for V1.2 (Trade Sync); slotted as a PATCH on the 1.1 line per the [Versioning](#versioning) rules — release-carried polish with no anchoring PRD. Subsequent v1.1.x patches will be filed JIT as the Stock Research surface settles.
- **Rules-vs-OKR seam (now spans V1.0 + V-future).** Per [ADR-001](https://github.com/ssandy33/regress/discussions/210), the configurable layer splits along a rules/OKR seam: `rules_config` (always-on constraints) is the base, `okr_config` (period-scoped objectives) reads it — never the reverse. The Trading Rules Layer shipped in V1.0; the OKR Scorecard was originally planned for V1.1 and is now rescoped to the V-future OKR Scorecard milestone after v1.1.0 carried the Stock Research page instead. The dependency direction is unchanged regardless of when the OKR layer ships.
- **V1.4 runs in parallel** as fill-in work between the main milestones — each item is small enough to slot in without blocking the primary track.
- **V1.2 depends on nothing in V1.1** — the cache-first fundamentals architecture work is independent of every shipped milestone and is sequenced next purely by priority. [ADR #290](https://github.com/ssandy33/regress/discussions/290) defines the architecture.
- **V1.5 depends on nothing in V1.2/V1.3/V1.4** — sequenced after them purely so each themed release ships as a coherent bundle. The original Schwab-API blocker ([#125](https://github.com/ssandy33/regress/issues/125)) was resolved in v0.5.7.1, so the auto-sync path of [#74](https://github.com/ssandy33/regress/issues/74) is unblocked.
- **Platform lane runs in parallel.** Quality v1 ([#27](https://github.com/ssandy33/regress/milestone/27)) → Contract v1 ([#28](https://github.com/ssandy33/regress/milestone/28)) → Platform v2 ([#29](https://github.com/ssandy33/regress/milestone/29), ships as `v2.0.0`) interleave with V1.x in time. The lanes are orthogonal — V1.x ships from Python; Platform v2 is the only Platform-lane SemVer event. See [Platform lane](#platform-lane) above for the full detail. **Quality v1 — CLOSED 2026-05-24 (GA).** Three-wave arc shipped: Wave 1 (PR [#296](https://github.com/ssandy33/regress/pull/296)) + Wave 2 (PR [#300](https://github.com/ssandy33/regress/pull/300)) + Wave 3 (PR [#301](https://github.com/ssandy33/regress/pull/301), bundled in v1.2.0). `git log` bookmark `quality-v1-shipped` applied. **Contract v1 Waves 1 + 2 shipped 2026-05-24.** Wave 1 (PR [#309](https://github.com/ssandy33/regress/pull/309), merge commit [`55c9166`](https://github.com/ssandy33/regress/commit/55c916617b1f31058edd20bd36e863f7ae6a29e0)) — committed `openapi.json` snapshot (53 paths) + regen script + CI drift check + CLAUDE.md API Contract section. Wave 2 (PR [#310](https://github.com/ssandy33/regress/pull/310), merge commit [`e87561c`](https://github.com/ssandy33/regress/commit/e87561c3fe32528a393b04e3246371d06d0001b4)) — Schemathesis contract test suite (24 passed / 40 skipped / 0 failed). No SemVer tag for either per the [Versioning](#versioning) section. Wave 2.5 (5 grouped punch-list sub-issues, [#311](https://github.com/ssandy33/regress/issues/311) – [#315](https://github.com/ssandy33/regress/issues/315)) in flight; Wave 3 ([#306](https://github.com/ssandy33/regress/issues/306), [#307](https://github.com/ssandy33/regress/issues/307)) **unblocked**.

---

## V-future — OKR Scorecard (rescoped from V1.1)

> **Rescoped 2026-05-23.** This was the original V1.1 theme. v1.1.0 instead shipped the per-position Stock Research page when that workflow took priority. The OKR Scorecard issues remain P0/P1 inside [milestone #9](https://github.com/ssandy33/regress/milestone/9) and will be scheduled into a future minor — likely the next themed feature milestone after V1.2 Trade Sync, Analytics & Data Sources, but the operator decides at the boundary. The sequencing constraints below (V1.0 hard dependency) remain unchanged.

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
- [#157](https://github.com/ssandy33/regress/issues/157) — OKR computation engine + `/api/dashboard.okrs` payload + action-engine integration

**Recovery Plan narration**
- [#181](https://github.com/ssandy33/regress/issues/181) (P1) — Recovery Plan AI narration layer (LLM recommendations). A thin LLM translation layer over V0.5.8's deterministic engine output, framed against the user's configured thresholds. Depends on the V1.0 `rules_config` / `okr_config` existing.

### Out of scope (V-future OKR Scorecard)

Broker trade execution; fully automated trading; predictive AI buy/sell recommendations; multi-user/team OKRs; complex portfolio optimization; tax-lot or wash-sale accounting; live options chain integration (profit-target stays `—`).

**Backlog tracker (not in V-future OKR Scorecard):** [#154](https://github.com/ssandy33/regress/issues/154) — Watchlist / Opportunities section, deferred until IV rank, persisted scanner output, and per-ticker regression signals exist.

---

## V1.2 — Cache-first fundamentals architecture

**Product pillar:** Platform/reliability — _not_ one of the five [product pillars](Strategy#product-pillars). The cache-first service layer is foundational infrastructure that enables downstream pillars (Trade memory & cycle analytics gains a fast, throttle-free fundamentals source; future watchlist work can read from the same cache) but is not itself a pillar.

**Goal:** Implement Phase 1 of [ADR #290](https://github.com/ssandy33/regress/discussions/290) — replace yfinance with FMP behind a cache-first service adapter, introduce the `company_overviews` table + background refresh worker, and retire the v1.1.1 yfinance workarounds (cookie-cache redirect, `YFinanceRateLimitedError` rate-limit tile). The Stock Research page's Section A / Section E sector lookup / Section D fallback all read from the cache layer; the v1.1.1 "Yahoo Finance is throttling us" surface disappears.

**Sequencing:** Follows V1.1; independent of every shipped milestone. Single-issue release so the architectural foundation lands cleanly with no other PR-level churn — the broader trade-sync + analytics theme moved to V1.5 to ship as its own coherent bundle.

**Rescoping note (2026-05-23):** This milestone was originally titled `V1.2 — Trade Sync, Analytics & Data Sources` and held four issues — #74, #161, #52, #291. After CPO review, the milestone was narrowed to focus exclusively on the cache-first foundation; the three trade-sync + analytics issues moved to a new [V1.5 — Trade Sync & Wheel Analytics](https://github.com/ssandy33/regress/milestone/34) milestone. Rationale: single-issue releases are the cleanest unit for shipping a defining architectural change, and the original V1.2 issues form a coherent analytics bundle that ships better together than split across two milestones.

- [#291](https://github.com/ssandy33/regress/issues/291) — Replace yfinance with FMP for company snapshot data ([ADR #290](https://github.com/ssandy33/regress/discussions/290) Phase 1). _Note: issue title still references Alpha Vantage; ADR #290 revised the provider recommendation to FMP after the cost + dimension scorecard. Title will be updated when implementation begins._

---

## V1.5 — Trade Sync & Wheel Analytics

**Product pillar:** [Trade memory and cycle analytics](Strategy#trade-memory-and-cycle-analytics) (primary) — closes the *learn* loop: the wheel-cycle object plus cycle-level performance feedback turn the journal from an activity log into the evidence layer for improving the system. Background Schwab transaction sync is the data-freshness foundation that makes the analytics meaningful — without it, the journal drifts out of sync and the rollups become stale.

**Goal:** Make the journal stay current automatically and surface how each wheel cycle and trade has performed.

**Sequencing:** Ships after V1.2, V1.3, V1.4 — version order = ship order. Independent of those releases; the gap is purely to keep each themed release a coherent bundle rather than splitting analytics across milestones. The original Schwab-API blocker ([#125](https://github.com/ssandy33/regress/issues/125)) was resolved in v0.5.7.1, so the auto-sync path of [#74](https://github.com/ssandy33/regress/issues/74) is unblocked.

**Origin note (2026-05-23):** This milestone holds the three issues that originally lived in V1.2. They were relocated when V1.2 was narrowed to a focused single-issue release for the cache-first fundamentals architecture (#291). The three form a coherent story when shipped together: sync keeps the journal current; the wheel-cycle rollup surfaces cycle-level performance; win/loss tracking surfaces per-trade outcomes.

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

## Beyond V1.5 — unmilestoned

**Find pillar (deferred).** The North Star verb triplet is **find / manage / learn**. The V1.0 rules layer + V-future OKR scorecard complete the manage/learn cockpit; cycle-level performance lands in V1.5. The find half — the [Disciplined opportunity funnel](Strategy#disciplined-opportunity-funnel) pillar: watchlists, IV-rank-driven idea funnel, scanner-output persistence — stays deferred to keep the numbered milestones' scope honest.

Tracker: [#154](https://github.com/ssandy33/regress/issues/154) (Watchlist / Opportunities section). Currently icebox / unmilestoned — promote and split into UI shell + data plumbing when post-V1.5 planning starts.

Other unmilestoned candidates: alternative brokerage data sources (resilience for the Schwab API gate); push/email alerting beyond dashboard surfaces; tax-lot accounting if it ever becomes ask-driven.

---

## How this list is maintained

This page mirrors [GitHub Milestones](https://github.com/ssandy33/regress/milestones) and looks **forward only** — planned work. The **source of truth is the issue tracker**; if a milestone, priority, or issue scope changes there, this page is updated to match.

Delivered work is **not** recorded here — it lives in the [Changelog](Changelog), release by release. When a release ships, its detail moves to the Changelog and this page keeps only the "currently shipped" pointer at the top.

See [[Project-Overview]] for current state and positioning context.
