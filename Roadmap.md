# Roadmap

The roadmap has two layers:

- **Strategic initiatives** (top section) — the durable product bets that span one or more versions, in the order we're building them. Aligned to the five [product pillars](Strategy#product-pillars) and the [Constrain → Watch → Execute → Manage → Reflect → Learn](Strategy#product-loop) product loop on [Strategy](Strategy).
- **Version milestones** (sections below) — release-shaped open work that isn't itself a strategic initiative (UX polish, deferred backlog). Shipped releases live in [Changelog](Changelog) — this page is forward-looking only.

**Product strategy (recap):** five pillars (Configurable system / Decision cockpit / Opportunity funnel / Trade memory & cycle analytics / Grounded AI) inside a six-stage loop (Constrain → Watch → Execute → Manage → Reflect → Learn). See [Strategy](Strategy) for the framing and [Project Overview](Project-Overview) for the current technical context.

---

## Version-cutting strategy

A simple rule governs version numbers:

- **MAJOR (`vN.0.0`)** — breaking runtime/language/contract change. `v2.0.0` is reserved for **Platform v2** (Python → TypeScript cutover).
- **MINOR (`v1.X.0`)** — a themed feature milestone (`V1.X — Theme`) ships. The semver minor digit maps directly to the milestone number.
- **PATCH (`v1.X.Y`)** — interleaved point release that doesn't fit a themed milestone. `v1.0.3` through `v1.0.10` are this shape; small additive features inside a patch are accepted under the project's looser convention.
- **Platform-lane ships without SemVer tags.** Quality v1 + Contract v1 are 100% internal — zero API change, zero schema change. Each Platform-lane milestone gets a `<milestone>-shipped` `git log` bookmark instead. Platform v2 is the exception — it ships as `v2.0.0`.

See [Versioning details](#versioning-details) below for the why and worked-example timeline.

---

## Strategic build order

Six initiatives, sequenced. Each is composed of phases that map to version releases when scheduled.

### 1. Cache-first fundamentals architecture (next themed feature, V-future from V1.2 rescope)

**Anchor:** [ADR #290](https://github.com/ssandy33/regress/discussions/290) Phase 1 · **Milestone:** [#4](https://github.com/ssandy33/regress/milestone/4) · **Pillar:** Platform/reliability (not itself a product pillar; enables [Trade memory & cycle analytics](Strategy#trade-memory-and-cycle-analytics) downstream)

Replace yfinance with FMP behind a cache-first service adapter. Introduces the `company_overviews` table + background refresh worker. Retires the v1.1.1 yfinance workarounds (cookie-cache redirect, `YFinanceRateLimitedError` rate-limit tile). Stock Research page's Section A / Section E sector lookup / Section D fallback all read from the cache layer.

| Phase | Focus | Status |
| --- | --- | --- |
| 1.1 — Cache + FMP adapter | `company_overviews` table, FMP adapter behind cache-first service interface, background refresh worker, v1.1.1 yfinance workarounds retired<br>_The fast, throttle-free fundamentals foundation every later analytics surface reads from._ | Open ([#291](https://github.com/ssandy33/regress/issues/291)) — title still references Alpha Vantage; ADR #290 revised to FMP after the cost + dimension scorecard. |

**Rescoping note (2026-05-24).** This was originally **V1.2 — Cache-first fundamentals architecture**. The V1.2 minor slot was consumed by per-trade entry-rule compliance + Quality v1 GA (v1.2.0) when [#160](https://github.com/ssandy33/regress/issues/160) and Quality v1 Wave 3 took priority. Will be scheduled into a future minor.

### 2. Observability & Architecture Docs (V1.3 — next themed release)

**Anchor:** Observability Stack epic [#64](https://github.com/ssandy33/regress/issues/64) (Phases 1–2 shipped in V0.3) · **Milestone:** [#5](https://github.com/ssandy33/regress/milestone/5) · **Pillar:** Platform foundation (not itself a product pillar)

Post-1.0 platform work that is *not* security — the observability stack's final phase and the architecture documentation. Promoted to next themed release after v1.2.0's rescope consumed the V1.2 slot.

| Phase | Focus | Status |
| --- | --- | --- |
| 2.1 — Prometheus + Grafana | Phase 3 of [#64](https://github.com/ssandy33/regress/issues/64) — metrics scrape + Grafana dashboards alongside the existing Axiom log sink<br>_Makes "is the cockpit healthy right now?" a glanceable question instead of a log-grep exercise._ | Open ([#67](https://github.com/ssandy33/regress/issues/67), P2) |
| 2.2 — C4 architecture diagrams | Component-level architecture docs (C4 model) checked into the repo<br>_Onboards future contributors (and future-self) without re-deriving the system from code._ | Open ([#31](https://github.com/ssandy33/regress/issues/31), P2) |

### 3. Trade Sync & Wheel Analytics (V1.5)

**Milestone:** [#34](https://github.com/ssandy33/regress/milestone/34) · **Pillar:** [Trade memory and cycle analytics](Strategy#trade-memory-and-cycle-analytics) (primary)

Closes the *Reflect* / *Learn* loop. The wheel-cycle object plus cycle-level performance feedback turn the journal from an activity log into the evidence layer for improving the system. Background Schwab transaction sync is the data-freshness foundation that makes the analytics meaningful.

| Phase | Focus | Status |
| --- | --- | --- |
| 3.1 — Wheel-cycle rollup | Realized return + premium kept + days-in-trade per closed cycle<br>_Turns the journal into evidence for "is my system working?" at the cycle level — not just per-trade or per-day._ | Open ([#161](https://github.com/ssandy33/regress/issues/161), P0) |
| 3.2 — Background Schwab sync | Automatic background sync for Schwab transactions (#125 API blocker resolved in v0.5.7.1)<br>_Keeps the journal current without manual import — the data-freshness foundation cycle analytics depend on._ | Open ([#74](https://github.com/ssandy33/regress/issues/74), P1) |
| 3.3 — Win/Loss tracking | Per-trade strategy performance — win-rate, average premium kept, average days-in-trade by underlying / strategy<br>_Surfaces what's actually working at the per-trade grain so the system can adapt._ | Open ([#52](https://github.com/ssandy33/regress/issues/52), P1) |

**Origin note (2026-05-23).** This initiative holds the three issues originally in V1.2 — relocated when V1.2 was narrowed to the cache-first single-issue release. The three form a coherent story when shipped together.

### 4. OKR Scorecard + Recovery Plan AI narration (V-future, rescoped from V1.1)

**Anchor:** [ADR-001](https://github.com/ssandy33/regress/discussions/210) (rules ⊕ OKRs seam) · **Milestone:** [#9](https://github.com/ssandy33/regress/milestone/9) · **Pillars:** [Configurable trading system](Strategy#configurable-trading-system) + [Portfolio-aware decision cockpit](Strategy#portfolio-aware-decision-cockpit) + [Grounded AI copilot](Strategy#grounded-ai-copilot)

The period-scoped OKR layer on top of V1.0's rules layer: monthly premium income, capital deployment, ticker concentration, loss review, entry-rule compliance, management discipline. Per ADR-001: OKRs read rules, never the reverse.

| Phase | Focus | Status |
| --- | --- | --- |
| 4.1 — KR-5 producer (compliance tagging) | Per-trade entry-rule compliance tagging — lights up KR-5<br>_The first OKR the system can compute deterministically from journal evidence._ | **Shipped 2026-05-24 in v1.2.0** ([#160](https://github.com/ssandy33/regress/issues/160)) |
| 4.2 — OKR computation engine | `/api/dashboard.okrs` payload, action-engine integration, KR-5 consumer side reads from `trade_entry_compliance`<br>_The engine that turns raw compliance data into the 6-KR scorecard inputs._ | Open ([#157](https://github.com/ssandy33/regress/issues/157)) |
| 4.3 — Scorecard surface | 6-KR tile row above the dashboard KPI row with on-track / at-risk / off-track status pills<br>_Answers "is my system working?" at a glance — distinct from "what is happening?" (V1.0 dashboard answers that)._ | Open ([#159](https://github.com/ssandy33/regress/issues/159), P0) |
| 4.4 — Recovery Plan AI narration | LLM translation layer over the V0.5.8 deterministic recovery engine, framed against `rules_config` / `okr_config` thresholds<br>_The first Grounded-AI surface — explains the deterministic recovery options in the trader's own threshold vocabulary._ | Open ([#181](https://github.com/ssandy33/regress/issues/181), P1) |

**Rescoping note (2026-05-23).** This was the original V1.1 theme. v1.1.0 shipped the per-position Stock Research page instead when that workflow took priority. [#160](https://github.com/ssandy33/regress/issues/160) shipped early as part of v1.2.0; the remaining three issues stay in the milestone for a future minor.

### 5. Platform v2 — TypeScript Backend Migration (ships as v2.0.0)

**Anchor:** [PRD #263](https://github.com/ssandy33/regress/discussions/263) · **Stack ADR:** [#264](https://github.com/ssandy33/regress/discussions/264) · **Milestone:** [#29](https://github.com/ssandy33/regress/milestone/29) · **Pillar:** Platform foundation

Port the FastAPI/SQLAlchemy backend to Node.js LTS 22.x + Fastify + Drizzle + Zod, using a strangler-fig migration. Bug-for-bug Fernet-compatible token encryption during cutover. Frozen OpenAPI snapshot is the equivalence anchor. **Quality v1 + Contract v1 are hard prerequisites — both CLOSED** (see [Changelog](Changelog) for shipped detail).

| Phase | Focus | Status |
| --- | --- | --- |
| 5.1 — Pre-flight verification spikes | PF-P1 (Drizzle ↔ SQLAlchemy parity), PF-P2 (Schwab client port + contract corpus), PF-P3 (Vitest E2E proof), PF-P4 (contract equivalence)<br>_De-risks the cutover before any production code moves — the four open questions a TS port can't answer until they're spiked._ | Forward — issues filed JIT |
| 5.2 — Per-family strangler cutover | Route families migrated one at a time behind the OpenAPI contract; Schwab encryption shim ensures token portability<br>_Each family ships independently — no big-bang cutover; Python stays canonical until the final flip._ | Forward |
| 5.3 — Cutover + 30-day soak | `v2.0.0` tag when the final per-family cutover completes. Python backend retained read-only for 30 days then retired in a follow-up release<br>_The only Platform-lane SemVer event — the language change is materially different even though the API contract is unchanged._ | Forward |

**Discipline:** the platform lane is sequenced **Quality v1 → Contract v1 → Platform v2**, each a hard prerequisite for the next. Contract tests need the integration-layer test pyramid; the TS port needs the frozen OpenAPI contract.

### 6. Disciplined opportunity funnel (deferred / icebox)

**Anchor:** [PRD #213 — Watchlist Feature](https://github.com/ssandy33/regress/discussions/213) · **Pillar:** [Disciplined opportunity funnel](Strategy#disciplined-opportunity-funnel)

The currently-deferred *find* half of the North Star verb triplet. V1.0 + V-future OKR Scorecard complete the *manage* / *learn* cockpit; cycle-level performance lands in V1.5. The *find* half stays icebox to keep the numbered milestones' scope honest.

| Phase | Focus | Status |
| --- | --- | --- |
| 6.1 — Watchlist / Opportunities section | UI shell + data plumbing — promote and split when post-V1.5 planning starts. Depends on IV rank, persisted scanner output, and per-ticker regression signals existing<br>_Closes the "approved-universe-first" gate at the dashboard surface — what the trader would own becomes a first-class input, not a mental note._ | Icebox ([#154](https://github.com/ssandy33/regress/issues/154)) |

---

## Version milestones

Release-shaped open work that isn't itself a strategic initiative.

## V1.4 — UX polish & PR review follow-ups

**Milestone:** [#8](https://github.com/ssandy33/regress/milestone/8) · **Pillar:** Cross-cutting (spans pillars)

**Why this line matters:** pays down PR-review debt without context-switching off main themes. Each item is small (<1 day); the line runs in parallel with the main milestone track as fill-in work between themed releases.

| Milestone | Focus | Status |
| --- | --- | --- |
| V1.4.0 — UX polish bundle (~25 items) | Shared-component consolidation ([#115](https://github.com/ssandy33/regress/issues/115)), Schwab import edge cases ([#121](https://github.com/ssandy33/regress/issues/121)), test-coverage backfill ([#86](https://github.com/ssandy33/regress/issues/86), [#122](https://github.com/ssandy33/regress/issues/122), [#123](https://github.com/ssandy33/regress/issues/123)), dashboard notional reconciliation ([#133](https://github.com/ssandy33/regress/issues/133)), Reconcile preview detail ([#144](https://github.com/ssandy33/regress/issues/144)), PR #140 follow-ups ([#145](https://github.com/ssandy33/regress/issues/145)), plus ~17 more<br>_Keeps the cockpit polished without holding any themed release hostage to small items._ | Open |

---

## Beyond V1.5 — unmilestoned

| Bet | Status |
| --- | --- |
| Alternative brokerage data sources (resilience for the Schwab API gate) | Unmilestoned |
| Push / email alerting beyond dashboard surfaces | Unmilestoned |
| Tax-lot accounting | Unmilestoned (only if it becomes ask-driven) |

---

## Versioning details

How the parallel tracks map to SemVer.

| Bump | Format | When it triggers | Examples |
| --- | --- | --- | --- |
| **MAJOR** | `vN.0.0` | Breaking runtime/language/contract change | `v2.0.0` (reserved for Platform v2 TS cutover) |
| **MINOR** | `v1.X.0` | A themed feature milestone (`V1.X — Theme`) ships | `v1.1.0` Stock Research page (shipped 2026-05-23), `v1.2.0` per-trade entry-rule compliance + Quality v1 GA (shipped 2026-05-24) |
| **PATCH** | `v1.X.Y` | Interleaved point release that doesn't fit a themed milestone | `v1.0.3` through `v1.0.10` are this shape |

Strict SemVer would call `v1.0.7` (per-position sizing cap %) a MINOR — it's a new feature. The project's looser convention treats the third digit as "iteration on the current MINOR line" so themed feature milestones own the second digit. A PATCH here can include small additive features, not only bug fixes.

### Why Platform-lane work doesn't trigger SemVer events

SemVer signals to downstream consumers what to expect on upgrade — MAJOR means "things might break, read the migration guide." Quality v1 and Contract v1 are 100% internal: dev tooling, CI configuration, test markers, contract snapshots. **Zero API-surface change, zero schema change, zero deployed behavior change.** Burning major bumps on internal methodology would erode the SemVer signal.

**Platform v2 is the exception.** Language change (Python → TypeScript), runtime change, ORM change, dependency tree change. The API contract stays equivalent thanks to the strangler-fig plan, but the *implementation* is materially different — textbook MAJOR-bump territory.

### Marking Platform-lane milestones without burning a version

When a Platform-lane milestone wraps, tag the wrapping commit with a `<milestone>-shipped` `git log` bookmark — not a SemVer tag. Call it out prominently in the release notes of whatever Feature-lane version ships alongside it. The applied bookmarks today are `quality-v1-shipped` (merge commit `d189885`) and `contract-v1-shipped` (merge commit `d07459f`).

### Post-v2.0.0

Once `v2.0.0` ships, the `v1` line is frozen — no more `v1.X.Y` tags. Pending v1 work migrates **ahead of** the cutover, not after:

- **V1.4 (UX polish)** — if not shipped before `v2.0.0`, the milestone is renamed to **`V2.1 — UX polish`** (or split, if some issues become obsolete in the TS port).
- **Any leftover v1.X.Y point-release backlog** — same pattern. Either ship pre-cutover or migrate to a `v2.X` milestone.
- **The 30-day soak.** Python backend stays available read-only for 30 days post-cutover for rollback safety. No `v1.X.Y` patches during the soak — bug fixes go through Platform v2 (`v2.0.1`, etc.).

---

## Shipped releases

This page is forward-looking only. For the canonical record of every release that has shipped — with dates, summaries, and per-version release notes — see [Changelog](Changelog).

**Bookmark recap:** v1.0.0 → v1.0.10 (point releases on the 1.0 line) · **v1.1.0** (first MINOR — Stock Research page) · v1.1.1 (Stock Research polish) · **v1.2.0** (first MINOR on v1.2 line — per-trade entry-rule compliance + Quality v1 GA) · Platform lane: **Quality v1 CLOSED 2026-05-24** (`quality-v1-shipped` bookmark) · **Contract v1 CLOSED 2026-05-25** (`contract-v1-shipped` bookmark; Wave 2.5 polish under [#35](https://github.com/ssandy33/regress/milestone/35) is rolling polish, not a methodology gate).

---

## How this list is maintained

This page mirrors [GitHub Milestones](https://github.com/ssandy33/regress/milestones) and looks **forward only** — planned work. The **source of truth is the issue tracker**; if a milestone, priority, or issue scope changes there, this page is updated to match.

Delivered work is **not** recorded here — it lives in [Changelog](Changelog), release by release. When a release ships, its detail moves to the Changelog and this page keeps only the bookmark recap above + an updated phase-table row (strike issue numbers, link to the release) or row removal when the milestone closes.

See [Project Overview](Project-Overview) for current state and positioning context.

---

*Last updated: 2026-05-25 — Roadmap reformatted to match the [ado-pulse](https://github.com/ssandy33/ado-pulse/wiki/Roadmap) two-layer structure (Strategic initiatives + Version milestones). Top-of-page shipped-detail dump removed; chronology moved to this footer. Forward-only enforcement is now structural — no `> Currently shipped:` / `> Next up:` / `> Rescoping note:` blockquote pointers at the top to accumulate shipped narrative.*

*Previous update: 2026-05-25 — Contract v1 Wave 3 shipped — `openapi-typescript` codegen + alias pattern + 2 router families migrated (PR [#317](https://github.com/ssandy33/regress/pull/317)). Milestone [#28](https://github.com/ssandy33/regress/milestone/28) CLOSED — Contract v1 architecturally complete. `contract-v1-shipped` bookmark applied to merge commit `d07459f`. Wave 2.5 polish punch-list ([#311](https://github.com/ssandy33/regress/issues/311) – [#316](https://github.com/ssandy33/regress/issues/316)) retargeted to new milestone [#35](https://github.com/ssandy33/regress/milestone/35) (rolling polish; not a methodology gate).*

*Previous update: 2026-05-24 — Contract v1 Wave 2 shipped — Schemathesis contract test suite (PR [#310](https://github.com/ssandy33/regress/pull/310)). 24 passed / 40 skipped / 0 failed.*

*Previous update: 2026-05-24 — Contract v1 Wave 1 shipped — committed `backend/openapi/openapi.json` snapshot + regen script + CI drift check + CLAUDE.md API Contract section (PR [#309](https://github.com/ssandy33/regress/pull/309)).*

*Previous update: 2026-05-24 — v1.2.0 shipped (Per-trade entry-rule compliance + Quality v1 GA). Milestone [#27 — Quality v1](https://github.com/ssandy33/regress/milestone/27) CLOSED. `quality-v1-shipped` bookmark applied to merge commit `d189885`. KR-5 producer side ([#160](https://github.com/ssandy33/regress/issues/160)) shipped early as part of v1.2.0.*

*Previous update: 2026-05-24 — V1.2 rescoped: per-trade entry-rule compliance + Quality v1 GA consumed the V1.2 minor slot. Cache-first fundamentals architecture (Initiative 1 above) moved to V-future.*

*Previous update: 2026-05-23 — v1.1.0 shipped (per-position Stock Research page). First MINOR on the v1 line. V1.1 rescoped: Stock Research page consumed the V1.1 minor slot; OKR Scorecard theme moved to V-future (Initiative 4 above).*

*Previous update: 2026-05-23 — Strategic initiative framing adopted. Reorganized version-shaped sections into six initiatives sequenced in build order: Cache-first fundamentals (V1.2 → V-future), Observability + Architecture Docs (V1.3), Trade Sync & Wheel Analytics (V1.5), OKR Scorecard + Recovery Plan AI narration (V-future), Platform v2, Disciplined opportunity funnel (icebox).*
