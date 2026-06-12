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

We're building six things, and the order matters — each one earns its place by unlocking the next. The whole arc in one breath:

> We made the trader's **rules** real (V1.0). Now we're **rebuilding the foundation** so we can move fast without breaking things — first proving the test pyramid (Quality v1), then freezing the API contract (Contract v1), then porting the backend to TypeScript (Platform v2). Running alongside that, we're **closing the learning loop**: turning the journal into cycle-level evidence (V1.5) and a goals scorecard (OKRs), with a **fast fundamentals cache** underneath them both. The one thing we're deliberately *not* building yet is the opportunity scanner.

There are really **two lanes** running in parallel:

- **🛠 The platform spine** — invisible to the trader, but it's what lets everything else ship safely. Strictly sequenced: **Quality v1 → Contract v1 → Platform v2**, each a hard prerequisite for the next.
- **✨ The feature lanes** — what the trader actually sees and uses: cache, observability, cycle analytics, OKR scorecard.

**Where we are right now (June 2026):** The **V1.6 watchlist gate shipped** (initiative 6 below) — the scanner now filters to a trader-approved universe. Contract v1 is closed and we're finishing its small polish punch-list (the *last gate* before the TypeScript rebuild can begin). The next trader-facing release is **Observability (V1.3)** — initiative 2, which queued behind V1.6 and is now next up.

Status key: ✅ shipped · 🔨 in progress · ⏭️ next up · ⏳ later (scheduled, not next) · ❄️ icebox

---

### 1. Fast fundamentals cache · ⏳ later

_Feature lane · V-future ([milestone #4](https://github.com/ssandy33/regress/milestone/4)) · supports the [Trade memory & cycle analytics](Strategy#trade-memory-and-cycle-analytics) pillar · anchor [ADR #290](https://github.com/ssandy33/regress/discussions/290)_

**What it is:** Stock fundamentals (sector, company overview) load instantly and never get rate-limited, because we cache them in a `company_overviews` table behind a service adapter instead of hitting yfinance live. Swaps yfinance for FMP and retires the v1.1.1 rate-limit workarounds (cookie-cache redirect, the `YFinanceRateLimitedError` tile).

**Why it's on the list:** Every later analytics screen reads from this layer. It's the throttle-free foundation cycle analytics sit on.

**Where it stands:** One issue open — [#291](https://github.com/ssandy33/regress/issues/291) (title still says Alpha Vantage; ADR #290 was revised to FMP after a cost + dimension scorecard). _Was originally V1.2; that slot got consumed by the v1.2.0 compliance release, so it's waiting for a future minor._

### 2. Observability & architecture docs · ⏭️ next up (V1.3)

_Feature/platform · [milestone #5](https://github.com/ssandy33/regress/milestone/5) · platform foundation · anchor [Observability Stack epic #64](https://github.com/ssandy33/regress/issues/64) (Phases 1–2 shipped in V0.3)_

**What it is:** The final phase of the observability stack plus written architecture docs. Three pieces:

- **Prometheus + Grafana** ([#67](https://github.com/ssandy33/regress/issues/67), P2) — metrics dashboards alongside the existing Axiom logs, so "is the cockpit healthy right now?" is a glance, not a log-grep.
- **C4 architecture diagrams** ([#31](https://github.com/ssandy33/regress/issues/31), P2) — component-level docs so a future contributor (or future-you) doesn't have to re-derive the system from code.
- **Observability conformance fixture** ([#293](https://github.com/ssandy33/regress/issues/293)) — a pytest check that new logging code follows the [ADR #292](https://github.com/ssandy33/regress/discussions/292) event-name + `extra={}` conventions.

**Why it's on the list:** Makes the running system observable and the codebase legible — both get harder to add later.

**Where it stands:** **Next up** — the V1.6 watchlist gate it was queued behind shipped 2026-06-03. 3 issues open, 2 already closed.

### 3. Trade sync & wheel analytics · ⏳ later (V1.5)

_Feature lane · [milestone #34](https://github.com/ssandy33/regress/milestone/34) · [Trade memory & cycle analytics](Strategy#trade-memory-and-cycle-analytics) pillar (primary)_

**What it is:** Closes the *Reflect / Learn* half of the product loop. Three parts that tell one story:

- **Wheel-cycle rollup** ([#161](https://github.com/ssandy33/regress/issues/161), **P0**) — realized return, premium kept, and days-in-trade for each closed cycle.
- **Background Schwab sync** ([#74](https://github.com/ssandy33/regress/issues/74), P1) — the journal stays current automatically instead of by manual import (the #125 API blocker was resolved in v0.5.7.1).
- **Win/loss tracking** ([#52](https://github.com/ssandy33/regress/issues/52), P1) — win-rate and average premium/days by underlying and strategy.

**Why it's on the list:** Turns the journal from an activity log into evidence for "is my system actually working?"

**Where it stands:** 3 issues open, none started. _Holds the three issues originally scoped to V1.2, relocated when V1.2 narrowed to the single cache-first release; they form a coherent story shipped together._

### 4. OKR scorecard + recovery-plan AI · ⏳ later (partly shipped)

_Feature lane · V-future ([milestone #9](https://github.com/ssandy33/regress/milestone/9)) · [Configurable system](Strategy#configurable-trading-system) + [Decision cockpit](Strategy#portfolio-aware-decision-cockpit) + [Grounded AI](Strategy#grounded-ai-copilot) pillars · anchor [ADR-001](https://github.com/ssandy33/regress/discussions/210)_

**What it is:** A period-scoped goals layer sitting on top of V1.0's rules layer (monthly premium, capital deployment, concentration, loss review, compliance, management discipline). Per ADR-001, OKRs *read* rules, never the reverse. Four phases:

- ✅ **KR-5 producer** — per-trade compliance tagging. **Shipped in v1.2.0** ([#160](https://github.com/ssandy33/regress/issues/160)).
- ⏳ **OKR engine** ([#157](https://github.com/ssandy33/regress/issues/157)) — the `/api/dashboard.okrs` payload that turns compliance data into the 6-KR scorecard inputs; consumes what #160 produces.
- ⏳ **Scorecard surface** ([#159](https://github.com/ssandy33/regress/issues/159), **P0**) — a 6-KR tile row above the dashboard KPI row with on-track / at-risk / off-track pills. Answers "is my system working?" (distinct from V1.0's "what is happening?").
- ⏳ **Recovery-plan AI narration** ([#181](https://github.com/ssandy33/regress/issues/181), P1) — the first Grounded-AI surface; explains the deterministic V0.5.8 recovery engine in the trader's own threshold vocabulary.

**Where it stands:** The producer shipped early with v1.2.0; the remaining three wait for a future minor. _Was the original V1.1 theme; rescoped when the per-position Stock Research page took priority in v1.1.0._

### 5. Platform v2 — TypeScript backend · ⏳ later (ships as v2.0.0)

_Platform spine · [PRD #263](https://github.com/ssandy33/regress/discussions/263) · stack [ADR #264](https://github.com/ssandy33/regress/discussions/264) · [milestone #29](https://github.com/ssandy33/regress/milestone/29)_

**What it is:** Port the FastAPI/SQLAlchemy backend to Node.js LTS 22.x + Fastify + Drizzle + Zod, using a strangler-fig migration — route families move one at a time behind the frozen OpenAPI contract, with bug-for-bug Fernet-compatible token encryption during cutover. Python stays canonical until the final flip; `v2.0.0` is tagged when the last family cuts over, then Python is kept read-only for a 30-day soak before retirement.

**Why it's on the list:** It's the spine the whole platform lane was built toward. The language change is the only Platform-lane event big enough to earn a major version bump.

**Where it stands:** Forward — pre-flight spikes (Drizzle ↔ SQLAlchemy parity, Schwab client port, Vitest E2E proof, contract equivalence) get filed just-in-time. **Both hard prerequisites — Quality v1 and Contract v1 — are now essentially met;** the Contract v1 Wave 2.5 punch-list is the last thing standing between here and starting. _Sequencing discipline: Quality v1 → Contract v1 → Platform v2 — contract tests need the integration-layer test pyramid, and the TS port needs the frozen OpenAPI contract._

### 6. Disciplined opportunity funnel · ✅ gate shipped (V1.6) + ❄️ icebox (the rest)

_Feature lane · [PRD #213 — Watchlist Feature](https://github.com/ssandy33/regress/discussions/213) · [Disciplined opportunity funnel](Strategy#disciplined-opportunity-funnel) pillar_

This is the *find* half of the North Star — and a 2026-06-02 scope review found it's really **two features**, one of which we built first:

**The watchlist gate — ✅ shipped in [v1.6.0](https://github.com/ssandy33/regress/releases/tag/v1.6.0).** A persisted list of approved underlyings the scanner filters against, so it only surfaces names the trader has already decided they'd own. Shipped per [PRD #213](https://github.com/ssandy33/regress/discussions/213) (deliberately minimal: add/remove/list + scanner pre-filter; per-ticker metadata and signals deferred to v2). [Milestone #36](https://github.com/ssandy33/regress/milestone/36) closed. The gate's UI was promoted out of Settings to a top-level `/watchlist` nav item in [v1.6.1](https://github.com/ssandy33/regress/releases/tag/v1.6.1) (UX follow-up). Shipped detail lives in the [Changelog](Changelog).

**The Opportunities section — ❄️ icebox** ([#154](https://github.com/ssandy33/regress/issues/154)). The scored-candidate dashboard (IV rank, earnings, regression signal, scanner score per ticker). *This* is the part that's genuinely blocked — it needs IV-rank computation, persisted scanner output, and per-ticker regression-signal persistence, none of which exist yet. Stays iceboxed; the V1.6 gate's data foundation is the natural place to re-evaluate it from.

_The original icebox rationale ("depends on IV rank, persisted scanner output, per-ticker regression signals") applied to the Opportunities section, not the gate — the gate had been sitting iceboxed under a dependency list that was never its own._

---

## Version milestones

Release-shaped open work that isn't itself a strategic initiative — the fill-in lanes that run between themed releases.

Status key (same as above): ✅ shipped · 🔨 in progress · ⏭️ next up · ⏳ later · ❄️ icebox

### Active now: Contract v1 Wave 2.5 — polish punch-list · 🔨 in progress

_[milestone #35](https://github.com/ssandy33/regress/milestone/35) · rolling polish, not a methodology gate_

**What it is:** The small cleanup list that Contract v1's Schemathesis run surfaced — six issues ([#311](https://github.com/ssandy33/regress/issues/311)–[#316](https://github.com/ssandy33/regress/issues/316)) that tie off the last loose ends in the API contract: backfill `response_model=` on the settings, health, and assets/options endpoints that were still untyped (Groups A–D), declare the 400/502 error responses that adversarial inputs trigger (Group E), and a minor Ruff lint pass.

**Why it matters:** Contract v1 is already architecturally complete — the milestone closed 2026-05-25. These are loose ends, not blockers: Platform v2 isn't gated on them. But the TS port will read the OpenAPI contract as gospel, so starting clean beats starting with a punch-list.

**Where it stands:** 0 of 6 done — freshly opened, the immediate queue.

### V1.4 — UX polish & PR-review follow-ups · ⏳ ongoing fill-in

_[milestone #8](https://github.com/ssandy33/regress/milestone/8) · cross-cutting (spans pillars)_

**What it is:** A running bundle of ~25 small items, each under a day — paying down PR-review debt and rough edges without context-switching off the main themes. A sampling: shared-component consolidation ([#115](https://github.com/ssandy33/regress/issues/115)), Schwab import edge cases ([#121](https://github.com/ssandy33/regress/issues/121)), test-coverage backfill ([#86](https://github.com/ssandy33/regress/issues/86), [#122](https://github.com/ssandy33/regress/issues/122), [#123](https://github.com/ssandy33/regress/issues/123)), dashboard notional reconciliation ([#133](https://github.com/ssandy33/regress/issues/133)), Reconcile preview detail ([#144](https://github.com/ssandy33/regress/issues/144)), PR #140 follow-ups ([#145](https://github.com/ssandy33/regress/issues/145)), plus ~17 more.

**Why it matters:** Keeps the cockpit polished without holding any themed release hostage to small items. Runs in parallel with the main track, picked up opportunistically between releases.

**Where it stands:** Open, ~25 items.

### Beyond V1.5 — unmilestoned bets

Things we believe in but haven't scheduled — each earns a milestone only when it becomes the next clear move (or, for ask-driven ones, when actually asked for):

- **Alternative brokerage data sources** — resilience for when the Schwab API gate is a single point of failure.
- **Push / email alerting** — alerts that reach the trader beyond the dashboard surface.
- **Tax-lot accounting** — only if it becomes ask-driven.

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

**Bookmark recap:** v1.0.0 → v1.0.10 (point releases on the 1.0 line) · **v1.1.0** (first MINOR — Stock Research page) · v1.1.1 (Stock Research polish) · **v1.2.0** (first MINOR on v1.2 line — per-trade entry-rule compliance + Quality v1 GA) · **v1.6.0** (watchlist approved-universe gate — milestone [#36](https://github.com/ssandy33/regress/milestone/36) CLOSED) · v1.6.1 (watchlist promoted to top-level nav item) · v1.6.2 (QA environment — same-VPS second compose stack at `qa.` subdomain) · v1.6.3 (QA live-rollout fixes — cross-env traffic-bleed fix + prod-backup volume guard + Schwab-token scrub) · Platform lane: **Quality v1 CLOSED 2026-05-24** (`quality-v1-shipped` bookmark) · **Contract v1 CLOSED 2026-05-25** (`contract-v1-shipped` bookmark; Wave 2.5 polish under [#35](https://github.com/ssandy33/regress/milestone/35) is rolling polish, not a methodology gate).

---

## How this list is maintained

This page mirrors [GitHub Milestones](https://github.com/ssandy33/regress/milestones) and looks **forward only** — planned work. The **source of truth is the issue tracker**; if a milestone, priority, or issue scope changes there, this page is updated to match.

Delivered work is **not** recorded here — it lives in [Changelog](Changelog), release by release. When a release ships, its detail moves to the Changelog and this page keeps only the bookmark recap above + an updated phase-table row (strike issue numbers, link to the release) or row removal when the milestone closes.

See [Project Overview](Project-Overview) for current state and positioning context.

---

*Last updated: 2026-06-12 — v1.6.3 shipped (QA live-rollout fixes — a fix bundle for the v1.6.2 QA rollout). CRITICAL: prod traffic no longer bleeds into the QA stack (backend/frontend leave the shared `caddy_net`; was mitigated live ~20 min same day). Also: `backup.sh` now refuses to guess the SQLite volume so prod backups can't accidentally target the QA DB, and `qa-refresh-db.sh` scrubs Schwab tokens so qa-backend boots degraded. Deploy/ops tooling only; PATCH on the v1.6 line, no initiative phase change; #332/#334 have no milestone. QA stays offline (502) until the post-release VPS redeploy (orchestrator-handled). Observability (V1.3, initiative 2) remains next up.*

*Previous update: 2026-06-12 — v1.6.2 shipped (QA environment — second Docker Compose stack on the same VPS, served at `qa.regression.shawnjsandy.com` via the existing prod Caddy + shared `caddy_net`). Infra/deploy tooling only; PATCH on the v1.6 line, no initiative phase change; #330 has no milestone. Remaining manual rollout (QA OAuth app + `/root/regress-qa` clone + `qa-deploy.sh` + `qa-refresh-db.sh`) is surfaced in the [v1.6.2 release notes](https://github.com/ssandy33/regress/releases/tag/v1.6.2). Observability (V1.3, initiative 2) remains next up.*

*Previous update: 2026-06-03 — v1.6.1 shipped (watchlist promoted to a top-level `/watchlist` nav item; UX follow-up to the v1.6.0 gate). Frontend-only patch, no initiative phase change; #327 has no milestone. Observability (V1.3, initiative 2) remains next up.*

*Previous update: 2026-06-03 — v1.6.0 shipped (watchlist approved-universe gate). Initiative 6's gate moved to ✅ shipped; milestone [#36](https://github.com/ssandy33/regress/milestone/36) CLOSED. Observability (V1.3, initiative 2) is now next up. The scored Opportunities dashboard ([#154](https://github.com/ssandy33/regress/issues/154)) stays iceboxed.*

*Previous update: 2026-05-25 — Roadmap reformatted to match the [ado-pulse](https://github.com/ssandy33/ado-pulse/wiki/Roadmap) two-layer structure (Strategic initiatives + Version milestones). Top-of-page shipped-detail dump removed; chronology moved to this footer. Forward-only enforcement is now structural — no `> Currently shipped:` / `> Next up:` / `> Rescoping note:` blockquote pointers at the top to accumulate shipped narrative.*

*Previous update: 2026-05-25 — Contract v1 Wave 3 shipped — `openapi-typescript` codegen + alias pattern + 2 router families migrated (PR [#317](https://github.com/ssandy33/regress/pull/317)). Milestone [#28](https://github.com/ssandy33/regress/milestone/28) CLOSED — Contract v1 architecturally complete. `contract-v1-shipped` bookmark applied to merge commit `d07459f`. Wave 2.5 polish punch-list ([#311](https://github.com/ssandy33/regress/issues/311) – [#316](https://github.com/ssandy33/regress/issues/316)) retargeted to new milestone [#35](https://github.com/ssandy33/regress/milestone/35) (rolling polish; not a methodology gate).*

*Previous update: 2026-05-24 — Contract v1 Wave 2 shipped — Schemathesis contract test suite (PR [#310](https://github.com/ssandy33/regress/pull/310)). 24 passed / 40 skipped / 0 failed.*

*Previous update: 2026-05-24 — Contract v1 Wave 1 shipped — committed `backend/openapi/openapi.json` snapshot + regen script + CI drift check + CLAUDE.md API Contract section (PR [#309](https://github.com/ssandy33/regress/pull/309)).*

*Previous update: 2026-05-24 — v1.2.0 shipped (Per-trade entry-rule compliance + Quality v1 GA). Milestone [#27 — Quality v1](https://github.com/ssandy33/regress/milestone/27) CLOSED. `quality-v1-shipped` bookmark applied to merge commit `d189885`. KR-5 producer side ([#160](https://github.com/ssandy33/regress/issues/160)) shipped early as part of v1.2.0.*

*Previous update: 2026-05-24 — V1.2 rescoped: per-trade entry-rule compliance + Quality v1 GA consumed the V1.2 minor slot. Cache-first fundamentals architecture (Initiative 1 above) moved to V-future.*

*Previous update: 2026-05-23 — v1.1.0 shipped (per-position Stock Research page). First MINOR on the v1 line. V1.1 rescoped: Stock Research page consumed the V1.1 minor slot; OKR Scorecard theme moved to V-future (Initiative 4 above).*

*Previous update: 2026-05-23 — Strategic initiative framing adopted. Reorganized version-shaped sections into six initiatives sequenced in build order: Cache-first fundamentals (V1.2 → V-future), Observability + Architecture Docs (V1.3), Trade Sync & Wheel Analytics (V1.5), OKR Scorecard + Recovery Plan AI narration (V-future), Platform v2, Disciplined opportunity funnel (icebox).*
