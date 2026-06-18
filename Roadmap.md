# Roadmap

We're building two durable bets in parallel, on top of the rules engine that shipped in v1.0:

- **🛠 Platform spine** (invisible to the trader) — rebuilds the foundation so features ship fast without breaking. Quality v1 (the test pyramid) and Contract v1 (a frozen OpenAPI contract) are done; **Platform v2**, the Python → TypeScript backend port, is the spine's payoff and all that remains.
- **✨ Feature lanes** (what the trader sees) — close the learning loop on that foundation: observability, a throttle-free fundamentals cache, cycle-level wheel analytics, and an OKR scorecard.

**Deliberately not building yet:** the scored **Opportunities dashboard** (the "find" half of the funnel). It needs IV-rank computation, persisted scanner output, and per-ticker regression signals that don't exist yet — so only the watchlist *gate* in front of it shipped (v1.6.0).

**Where things stand (June 2026):** the watchlist gate shipped; the **v1.6.4 deploy-hardening** pass shipped (honest healthcheck, env-wins credentials, atomic ticker insert, sign-in robustness); **v1.6.5 — Image-pinned deploys (GHCR)** shipped (build-once-in-CI → promote-by-digest → smoke gate; prod cut over green); **v1.7.0 — Covered Call decision support** shipped (depth-aware assignment risk, the buy-to-close decision-math panel, per-share cost basis — roll-comparison #347 carved out as a fast-follow, now the **v1.8.0** theme); **v1.7.1 — QA test-data seeding** shipped (a QA-only seed mechanism + deterministic stub-pricing layer so the position-dependent v1.7.0 features can be validated on QA before promoting to prod — internal test infra, behavior-neutral on prod); Contract v1's small polish punch-list is the last gate before the TypeScript rebuild can start; and the next trader-facing themed release is **Covered Call roll comparison (v1.8.0)**.

## At a glance

| Name | Lane | Status | Horizon | Open work | What it unlocks |
|---|---|---|---|---|---|
| [v1.8.0 — Covered Call roll comparison](https://github.com/ssandy33/regress/milestone/43) | Feature | ⏭️ | Next themed feature | [#347](https://github.com/ssandy33/regress/issues/347) | Close-and-reopen economics, net-credit-roll-up flagging + new breakeven — the "roll" leg of assign/close/roll |
| [v1.9.0 — Observability & architecture docs](https://github.com/ssandy33/regress/milestone/5) | Feature | ⏳ | Later | [#67](https://github.com/ssandy33/regress/issues/67), [#31](https://github.com/ssandy33/regress/issues/31), [#293](https://github.com/ssandy33/regress/issues/293) | "Is the cockpit healthy right now?" at a glance + a legible architecture |
| [Contract v1 — Wave 2.5 polish](https://github.com/ssandy33/regress/milestone/35) | Platform | 🔨 | In progress | [#311](https://github.com/ssandy33/regress/issues/311)–[#316](https://github.com/ssandy33/regress/issues/316) | A clean OpenAPI contract for the TS port to read as gospel (platform-lane — no SemVer tag) |
| [v1.10.0 — Fast fundamentals cache](https://github.com/ssandy33/regress/milestone/4) | Feature | ⏳ | Later | [#291](https://github.com/ssandy33/regress/issues/291), [#361](https://github.com/ssandy33/regress/issues/361) | A throttle-free data layer every analytics screen reads from + live option pricing in the BTC decision economics |
| [v1.11.0 — Trade sync & wheel analytics](https://github.com/ssandy33/regress/milestone/34) | Feature | ⏳ | Later | [#161](https://github.com/ssandy33/regress/issues/161), [#74](https://github.com/ssandy33/regress/issues/74), [#52](https://github.com/ssandy33/regress/issues/52) | Turns the journal into cycle-level evidence the system works |
| [v1.12.0 — OKR scorecard + recovery AI](https://github.com/ssandy33/regress/milestone/9) | Feature | ⏳ | Later | [#157](https://github.com/ssandy33/regress/issues/157), [#159](https://github.com/ssandy33/regress/issues/159), [#181](https://github.com/ssandy33/regress/issues/181) | A 6-KR "is my system working?" scorecard + first grounded-AI surface |
| [v2.0.0 — Platform v2: TypeScript backend](https://github.com/ssandy33/regress/milestone/29) | Platform | ⏳ | Later | filed JIT ([#29](https://github.com/ssandy33/regress/milestone/29)) | A fast, type-safe backend — the spine the platform lane was built toward |
| [Opportunities dashboard](https://github.com/ssandy33/regress/milestone/38) | Feature | ❄️ | Icebox | [#154](https://github.com/ssandy33/regress/issues/154) | The scored-candidate "find" surface — deliberately deferred |
| [UX polish & PR-review fill-in](https://github.com/ssandy33/regress/milestone/8) | Cross-cutting | ⏳ | Draining | [18 open](https://github.com/ssandy33/regress/milestone/8) | A draining grab-bag — feeds the themed milestones + patch bucket, then closes |
| [v1.7.x — Patches & Hardening](https://github.com/ssandy33/regress/milestone/46) | Cross-cutting | ⏳ | Ongoing | [#352](https://github.com/ssandy33/regress/issues/352)–[#358](https://github.com/ssandy33/regress/issues/358) | A home for stray ops/dependency/patch issues on the v1.7 line (succeeds the now-empty v1.6.x bucket) |

**Status key:** ✅ shipped · 🔨 in progress · ⏭️ next up · ⏳ later · ❄️ icebox  ·  **Horizon** = how soon it's worked (In progress / Next / Later / Draining / Ongoing / Icebox). Milestones sort by due date in build order; un-dated buckets (fill-in, patches) sink below the committed roadmap.

This page mirrors [GitHub Milestones](https://github.com/ssandy33/regress/milestones) and is **forward-looking only** — shipped work lives in the [Changelog](Changelog). The strategy framing is five [product pillars](Strategy#product-pillars) inside the [Constrain → Watch → Execute → Manage → Reflect → Learn](Strategy#product-loop) loop on [Strategy](Strategy); [Project Overview](Project-Overview) has the current technical context.

---

## Strategic initiatives

Two lanes run in parallel, and order *within* each is set by dependency, not date:

- **Platform spine** (sequential, hard prerequisites): **Quality v1 ✅ → Contract v1 ✅ → Platform v2 ⏳.** Contract tests needed the integration-layer test pyramid, and the TypeScript port needs the frozen OpenAPI contract — each is a hard gate on the next, so the spine can only be built in this order. The first two are done; only Platform v2 remains.
- **Feature lanes** (parallel to the spine, ordered by data dependency): **Covered Call roll comparison (v1.8.0)** is the next themed release (the fast-follow finishing the v1.7.0 decision-support theme), then observability, then an analytics chain where the **fundamentals cache** underlies **wheel analytics**, which in turn feeds the **OKR scorecard**. The opportunity funnel's scored surface sits at the end, deferred. _(The v1.7.1 QA test-data-seeding patch shipped 2026-06-18 — detail in the [Changelog](Changelog).)_

### Feature lane

#### Covered Call roll comparison · ⏭️ next themed feature · v1.8.0

_Feature lane · [milestone #43](https://github.com/ssandy33/regress/milestone/43) · completes the v1.7.0 Covered Call decision-support theme · carved out of [#319](https://github.com/ssandy33/regress/issues/319)_

**What it is.** The "roll" leg of the assign / close / roll decision: comparing rolling a covered call against live chain quotes so the trader sees close-and-reopen economics, net-credit-roll-up flagging, and the new breakeven at a glance ([#347](https://github.com/ssandy33/regress/issues/347), P2). It was deliberately carved out of the v1.7.0 buy-to-close decision-math work ([#319](https://github.com/ssandy33/regress/issues/319)) as a net-new algorithm and sequenced as a fast-follow.

**Why it's on the list.** v1.7.0 shipped assignment-risk depth, the buy-to-close panel, and per-share cost basis — the "assign" and "close" legs of the decision. Roll comparison is the missing third leg; shipping it completes the Covered Call decision-support story rather than leaving it two-thirds done.

**Where it stands.** ⏭️ Next up — the next themed feature release, one issue open ([#347](https://github.com/ssandy33/regress/issues/347)). The v1.7.1 QA-seeding patch (test infra only) shipped 2026-06-18, so v1.8.0 is the first trader-facing release after v1.7.0.

#### Observability & architecture docs · ⏳ later · v1.9.0

_Feature/platform · [milestone #5](https://github.com/ssandy33/regress/milestone/5) · continues the [Observability Stack epic #64](https://github.com/ssandy33/regress/issues/64) (Phases 1–2 shipped in V0.3)_

**What it is.** The final phase of the observability stack plus written architecture docs: Prometheus + Grafana metrics dashboards alongside the existing Axiom logs ([#67](https://github.com/ssandy33/regress/issues/67), P2), component-level C4 architecture diagrams ([#31](https://github.com/ssandy33/regress/issues/31), P2), and a pytest conformance fixture that holds new logging code to the [ADR #292](https://github.com/ssandy33/regress/discussions/292) event-name + `extra={}` conventions ([#293](https://github.com/ssandy33/regress/issues/293), P3).

**Why it's on the list.** It makes the running system observable and the codebase legible — both get materially harder to retrofit later. A glance at a Grafana board answers "is the cockpit healthy right now?" without grepping logs, and the C4 docs mean a future contributor (or future-you) doesn't have to re-derive the architecture from source.

**Where it stands.** Later — sequenced behind the v1.8.0 Covered Call roll-comparison fast-follow. Three issues open, two already closed.

#### Fast fundamentals cache · ⏳ later · v1.10.0

_Feature lane · [milestone #4](https://github.com/ssandy33/regress/milestone/4) · supports the [Trade memory & cycle analytics](Strategy#trade-memory-and-cycle-analytics) pillar · anchor [ADR #290](https://github.com/ssandy33/regress/discussions/290)_

**What it is.** Stock fundamentals (sector, company overview) load instantly and never get rate-limited, cached in a `company_overviews` table behind a service adapter instead of hitting yfinance live — swapping yfinance for FMP and retiring the v1.1.1 rate-limit workarounds (the cookie-cache redirect and the `YFinanceRateLimitedError` tile). The milestone also now carries connecting **live option pricing into the buy-to-close decision economics** ([#361](https://github.com/ssandy33/regress/issues/361)) — wiring real chain quotes into the cost-to-close and P/L numbers the v1.7.0 BTC panel currently estimates — a natural fit on the same throttle-free data lane.

**Why it's on the list.** It's the throttle-free foundation every later analytics screen reads from; cycle analytics can't be trusted on top of a live, rate-limited source. It earns its place by unblocking the lane above it.

**Where it stands.** Two issues open — [#291](https://github.com/ssandy33/regress/issues/291) (title still reads Alpha Vantage; [ADR #290](https://github.com/ssandy33/regress/discussions/290) was revised to FMP after a cost + dimension scorecard) and [#361](https://github.com/ssandy33/regress/issues/361) (live option pricing → BTC economics, added to this milestone after v1.7.0 left the BTC numbers estimate-only). _Originally V1.2; that slot was consumed by the v1.2.0 compliance release, so it waits for a future minor._

#### Trade sync & wheel analytics · ⏳ later · v1.11.0

_Feature lane · [milestone #34](https://github.com/ssandy33/regress/milestone/34) · [Trade memory & cycle analytics](Strategy#trade-memory-and-cycle-analytics) pillar (primary)_

**What it is.** Closes the *Reflect / Learn* half of the product loop with three parts that tell one story: a wheel-cycle rollup of realized return, premium kept, and days-in-trade per closed cycle ([#161](https://github.com/ssandy33/regress/issues/161), **P0**); background Schwab sync so the journal stays current without manual import ([#74](https://github.com/ssandy33/regress/issues/74), P1, after the #125 API blocker was resolved in v0.5.7.1); and win/loss tracking by underlying and strategy ([#52](https://github.com/ssandy33/regress/issues/52), P1).

**Why it's on the list.** It turns the journal from an activity log into evidence for "is my system actually working?" — the exact question the OKR scorecard then formalizes, which is why it sequences ahead of the scorecard.

**Where it stands.** Three issues open, none started; reads from the fundamentals cache above. _Holds the three issues originally scoped to V1.2, relocated when V1.2 narrowed to the single cache-first release; they form a coherent story shipped together._

#### OKR scorecard + recovery-plan AI · ⏳ later · v1.12.0

_Feature lane · [milestone #9](https://github.com/ssandy33/regress/milestone/9) · [Configurable system](Strategy#configurable-trading-system) + [Decision cockpit](Strategy#portfolio-aware-decision-cockpit) + [Grounded AI](Strategy#grounded-ai-copilot) pillars · anchor [ADR-001](https://github.com/ssandy33/regress/discussions/210)_

**What it is.** A period-scoped goals layer sitting on top of V1.0's rules (monthly premium, capital deployment, concentration, loss review, compliance, management discipline); per [ADR-001](https://github.com/ssandy33/regress/discussions/210), OKRs *read* rules, never the reverse. The KR-5 producer — per-trade compliance tagging — already shipped in v1.2.0 ([#160](https://github.com/ssandy33/regress/issues/160)). Remaining: the OKR computation engine and `/api/dashboard.okrs` payload that consumes it ([#157](https://github.com/ssandy33/regress/issues/157), P0), the 6-KR scorecard tile row with on-track / at-risk / off-track pills ([#159](https://github.com/ssandy33/regress/issues/159), P0), and a plain-English narration of the deterministic V0.5.8 recovery engine — the first grounded-AI surface ([#181](https://github.com/ssandy33/regress/issues/181), P1).

**Why it's on the list.** It answers "is my system working?" (distinct from V1.0's "what is happening?"), and the recovery narration is the beachhead for grounded AI built on real journal / regression data rather than black-box prediction.

**Where it stands.** Producer shipped early with v1.2.0; the remaining three wait for a future minor and depend on the analytics data above. _Was the original V1.1 theme; rescoped when the per-position Stock Research page took priority in v1.1.0._

#### Disciplined opportunity funnel · ❄️ icebox (the scored surface)

_Feature lane · [PRD #213 — Watchlist Feature](https://github.com/ssandy33/regress/discussions/213) · [Disciplined opportunity funnel](Strategy#disciplined-opportunity-funnel) pillar_

**What it is.** The *find* half of the North Star, which a 2026-06-02 scope review split into two features. The **watchlist gate** — a persisted list of approved underlyings the scanner filters against, so it only surfaces names the trader has already decided they'd own — **shipped in [v1.6.0](https://github.com/ssandy33/regress/releases/tag/v1.6.0)** (milestone [#36](https://github.com/ssandy33/regress/milestone/36) closed) and was promoted to a top-level `/watchlist` nav item in v1.6.1. The remaining **Opportunities dashboard** ([#154](https://github.com/ssandy33/regress/issues/154)) — scored candidates ranked by IV rank, earnings, regression signal, and scanner score per ticker — stays iceboxed.

**Why it's on the list (and why it's deferred).** The scored surface is the trader's daily "what should I look at today?" view — but it genuinely depends on IV-rank computation, persisted scanner output, and per-ticker regression-signal persistence, none of which exist yet. The shipped gate's data foundation is the natural place to re-evaluate it from. **This is the one thing we're deliberately not building yet.**

**Where it stands.** Gate shipped (detail in [Changelog](Changelog)); Opportunities dashboard iceboxed. The **Scanner education** layer ([#191](https://github.com/ssandy33/regress/issues/191)–[#195](https://github.com/ssandy33/regress/issues/195), [#201](https://github.com/ssandy33/regress/issues/201)) was also iceboxed 2026-06-14 — believed-in, but lower priority than the scanner's own capability work; revisit when the scanner gets more investment. _The original icebox dependency list applied to the Opportunities section, not the gate — the gate had been sitting iceboxed under a dependency list that was never its own._

### Platform spine

#### Platform v2 — TypeScript backend · ⏳ later · ships as `v2.0.0`

_Platform spine · [PRD #263](https://github.com/ssandy33/regress/discussions/263) · stack [ADR #264](https://github.com/ssandy33/regress/discussions/264) · [milestone #29](https://github.com/ssandy33/regress/milestone/29)_

**What it is.** A port of the FastAPI/SQLAlchemy backend to Node.js LTS 22.x + Fastify + Drizzle + Zod via a strangler-fig migration — route families move one at a time behind the frozen OpenAPI contract, with bug-for-bug Fernet-compatible token encryption during cutover. Python stays canonical until the final flip; `v2.0.0` is tagged when the last family cuts over, then Python is kept read-only for a 30-day soak before retirement.

**Why it's on the list.** It's the spine the entire platform lane was built toward — and the only Platform-lane event large enough to justify a major version bump.

**Where it stands.** Forward; pre-flight spikes (Drizzle ↔ SQLAlchemy parity, Schwab client port, Vitest E2E proof, contract equivalence) are filed just-in-time. **Both hard prerequisites — Quality v1 and Contract v1 — are met**; the only thing between here and starting is the [Contract v1 Wave 2.5 polish](#contract-v1-wave-25--polish-punch-list--in-progress) punch-list below. _Sequencing discipline (Quality v1 → Contract v1 → Platform v2) is stated at the top of this section._

---

## Version milestones

Lighter, release-shaped fill-in work that isn't itself a strategic bet.

### v1.7.2 — QA hardening + v1.7-surface fixes · ⏳ later

_[milestone #45](https://github.com/ssandy33/regress/milestone/45) · cross-cutting (test infra + v1.7 UX/terminology) · PATCH on the v1.7 line · anchors [ADR #359](https://github.com/ssandy33/regress/discussions/359) (QA seed) + [ADR #356](https://github.com/ssandy33/regress/discussions/356) (test traceability)_

**What it is.** A v1.7-line patch bundle that grew past its original single QA-seed issue into three threads: (1) **QA-seed hardening** ([#360](https://github.com/ssandy33/regress/issues/360), per [ADR #359](https://github.com/ssandy33/regress/discussions/359)) — retire the prod-snapshot restore approach for a **full-reset, test-only synthetic seed** as the sole QA data source, make the auto-seed **reliable and visible** in the deploy log, and add a **cache bust** so freshly seeded data renders immediately on QA; (2) a few **v1.7-surface UX / terminology fixes** on the covered-call decision views — unifying the leg "Review" inline panel with the BTC-detail screen ([#362](https://github.com/ssandy33/regress/issues/362)), correcting the BTC analysis labels from "assign / let assign" to **"called away"** ([#363](https://github.com/ssandy33/regress/issues/363)), and removing the buy-to-close action button since regress journals decisions rather than executing trades ([#364](https://github.com/ssandy33/regress/issues/364)); and (3) the **test-traceability rollout** ([#355](https://github.com/ssandy33/regress/issues/355), per [ADR #356](https://github.com/ssandy33/regress/discussions/356)) — AC-IDs + a generated AC→test matrix, productionizing the #349 prototype. Internal test infra plus small UI-copy corrections; no new product capability.

**Why it's on the list.** v1.7.1 made QA acceptance-testable, but the seeding mechanism is still best-effort — the auto-seed isn't reliably visible and seeded data doesn't always render immediately. Hardening it removes a manual confirm step and makes QA a trustworthy validation surface; the v1.7-surface terminology/UX fixes clean up rough edges the v1.7.0 covered-call work shipped with; and the test-traceability matrix makes every AC's coverage auditable. Coherent to ship together as one v1.7-line patch.

**Where it stands.** Later — the v1.7-line follow-up to v1.7.1. Five issues open ([#360](https://github.com/ssandy33/regress/issues/360), [#362](https://github.com/ssandy33/regress/issues/362), [#363](https://github.com/ssandy33/regress/issues/363), [#364](https://github.com/ssandy33/regress/issues/364), [#355](https://github.com/ssandy33/regress/issues/355)).

### Contract v1 Wave 2.5 — polish punch-list · 🔨 in progress

_[milestone #35](https://github.com/ssandy33/regress/milestone/35) · rolling polish, not a methodology gate_

**What it is.** The small cleanup list Contract v1's Schemathesis run surfaced — six issues ([#311](https://github.com/ssandy33/regress/issues/311)–[#316](https://github.com/ssandy33/regress/issues/316)): backfilling `response_model=` on the settings, health, and assets/options endpoints that were still untyped (Groups A–D), declaring the 400/502 error responses adversarial inputs trigger (Group E), and a minor Ruff lint pass.

**Why it's on the list.** Contract v1 is architecturally complete (milestone closed 2026-05-25), so these are loose ends, not blockers — Platform v2 isn't formally gated on them. But the TS port will read the OpenAPI contract as gospel, so starting clean beats starting with a punch-list. In practice it's the **last thing standing before Platform v2 can begin.**

**Where it stands.** 0 of 6 done — freshly opened, the immediate queue.

### UX polish & PR-review fill-in · ⏳ draining

_[milestone #8](https://github.com/ssandy33/regress/milestone/8) · cross-cutting (spans pillars) · un-versioned, draining_

**What it is.** A running bundle of small items, each under a day — shared-component consolidation ([#115](https://github.com/ssandy33/regress/issues/115)), test-coverage backfill ([#86](https://github.com/ssandy33/regress/issues/86)), dashboard notional reconciliation ([#133](https://github.com/ssandy33/regress/issues/133)), a configurable 8th KPI tile for CSP metrics ([#202](https://github.com/ssandy33/regress/issues/202)), and more — paying down PR-review debt and rough edges.

**Why it's on the list.** It keeps the cockpit polished without holding any themed release hostage to small items; picked up opportunistically between releases, in parallel with the main track.

**Where it stands.** Draining, not growing — 18 items, un-versioned. It feeds the themed milestones and the active `v1.7.x — Patches & Hardening` bucket (the now-empty `v1.6.x` bucket it succeeds), then closes empty; it never anchors a release. _Trimmed 2026-06-13 (deploy/ops → v1.6.4, scanner work → its own milestone, three items iceboxed); the scanner work was then iceboxed outright on 2026-06-14._

### Beyond the feature chain — unmilestoned bets

Believed-in but unscheduled; each earns a milestone only when it becomes the next clear move (or, for ask-driven items, when actually asked for): **alternative brokerage data sources** (resilience for when the Schwab API gate is a single point of failure), **push / email alerting** (alerts that reach the trader beyond the dashboard surface), and **tax-lot accounting** (only if it becomes ask-driven).

---

## Versioning rationale

The parallel tracks don't map to SemVer the obvious way, so the rule is worth stating:

| Bump | Format | Triggers on | Examples |
|---|---|---|---|
| **MAJOR** | `vN.0.0` | Breaking runtime / language / contract change | `v2.0.0` reserved for Platform v2 (Python → TS cutover) |
| **MINOR** | `v1.X.0` | A themed feature milestone (`V1.X — Theme`) ships | `v1.1.0` Stock Research page; `v1.2.0` per-trade compliance + Quality v1 GA |
| **PATCH** | `v1.X.Y` | Interleaved point release outside a themed milestone | `v1.0.3`–`v1.0.10`; small additive features allowed; QA/test-infra patches (e.g. `v1.7.1` QA seeding) ride the patch line too |

Two non-obvious conventions. (1) The project's **looser PATCH rule** lets a third-digit release carry small additive features, so themed milestones own the second digit — strict SemVer would call `v1.0.7`'s sizing-cap feature a MINOR. (2) **Platform-lane work ships without SemVer tags:** Quality v1 and Contract v1 were 100% internal (zero API-surface, schema, or deployed-behaviour change), so burning major bumps on internal methodology would erode the SemVer signal; each got a `<milestone>-shipped` git-log bookmark instead (`quality-v1-shipped`, `contract-v1-shipped`). **Platform v2 is the exception** — the language / runtime / ORM change is materially different under an equivalent contract, which is textbook MAJOR. Once `v2.0.0` ships the `v1` line freezes, and any pending v1 work (e.g. V1.4) migrates *ahead of* the cutover, not after.

---

## How this page is maintained

This page mirrors [GitHub Milestones](https://github.com/ssandy33/regress/milestones) and is **forward-only** — it shows planned work, and the **issue tracker is the source of truth**: when a milestone, priority, or scope changes there, this page is updated to match. Delivered work is **not** narrated here — it moves to the [Changelog](Changelog) release by release, and a closed milestone's row is struck or removed. See [Project Overview](Project-Overview) for current state and positioning context.

---

*Last updated: 2026-06-18 — Milestone re-sync (no release). Reconciled the Roadmap against GitHub Milestones after several post-v1.7.1 scope changes. (1) **Patch bucket advanced:** the rolling patch bucket is now **`v1.7.x — Patches & Hardening`** ([#46](https://github.com/ssandy33/regress/milestone/46)) — it holds the open dependabot bumps ([#352](https://github.com/ssandy33/regress/issues/352)/[#353](https://github.com/ssandy33/regress/issues/353)/[#354](https://github.com/ssandy33/regress/issues/354)/[#358](https://github.com/ssandy33/regress/issues/358); [#357](https://github.com/ssandy33/regress/issues/357) merged); the prior `v1.6.x` bucket ([#42](https://github.com/ssandy33/regress/milestone/42)) is now empty and superseded, so the At-a-glance bucket row was repointed to #46. (2) **v1.10.0 scope grew:** [milestone #4](https://github.com/ssandy33/regress/milestone/4) now also carries [#361](https://github.com/ssandy33/regress/issues/361) (connect live option pricing to the BTC decision economics) alongside the fundamentals cache ([#291](https://github.com/ssandy33/regress/issues/291)) — At-a-glance Open-work cell + initiative section updated. (3) **v1.7.2 scope grew:** [milestone #45](https://github.com/ssandy33/regress/milestone/45) expanded beyond the QA-seed hardening ([#360](https://github.com/ssandy33/regress/issues/360)) to also carry the v1.7-surface UX/terminology fixes ([#362](https://github.com/ssandy33/regress/issues/362)/[#363](https://github.com/ssandy33/regress/issues/363)/[#364](https://github.com/ssandy33/regress/issues/364)) and the test-traceability rollout ([#355](https://github.com/ssandy33/regress/issues/355), [ADR #356](https://github.com/ssandy33/regress/discussions/356)) — section retitled "QA hardening + v1.7-surface fixes" and rewritten. No release, deploy, or tag; Changelog shipped history untouched.*

*Previous update: 2026-06-18 — v1.7.1 shipped (QA test-data seeding + deterministic stub pricing — the `seed-qa` CLI with 7 synthetic archetypes [SEEDA–SEEDG], a QA-gated `StubSchwabClient` lighting up `pricing_source="stub"`, and auto-seed on QA deploy, so the position-dependent v1.7.0 features [#318/#319/#320] can be acceptance-tested on QA before prod). Single integration PR [#351](https://github.com/ssandy33/regress/pull/351), squash-merged (merge commit `420cdb9`), closes [#349](https://github.com/ssandy33/regress/issues/349). Milestone [#44](https://github.com/ssandy33/regress/milestone/44) CLOSED. **PATCH** on the v1.7 line — internal test infra, behavior-neutral on prod (`APP_ENV=production` hard-blocks the seed CLI; prod compose never sets `PRICING_MODE`, so the stub layer is unreachable). Prod cutover ran green on Deploy run [`27746388917`](https://github.com/ssandy33/regress/actions/runs/27746388917) (`promote-prod` re-tagged the recorded QA digest, `deploy-prod` pulled it + smoke gate HTTP 200). v1.7.1 row removed from At-a-glance + its Version-milestones section replaced with the **v1.7.2 — QA test-data mechanism hardening** ([#45](https://github.com/ssandy33/regress/milestone/45), [#360](https://github.com/ssandy33/regress/issues/360) / [ADR #359](https://github.com/ssandy33/regress/discussions/359)) follow-up (forward-only; v1.7.1 detail in [Changelog](Changelog)); **v1.8.0 — Covered Call roll comparison is now ⏭️ next up**.*

*Previous update: 2026-06-15 — v1.7.1 patch milestone added — QA test-data seeding, [#349](https://github.com/ssandy33/regress/issues/349). New patch milestone **v1.7.1 — QA test-data seeding** ([#44](https://github.com/ssandy33/regress/milestone/44)) created on the v1.7 line: a QA-only seed mechanism (holding issue [#349](https://github.com/ssandy33/regress/issues/349), P2) so the position-dependent v1.7.0 features (#318/#319/#320) can be validated on QA before promoting to prod. Internal test infra, no product surface — PATCH, the v1.7-line analog of the `v1.6.x — Patches & Hardening` bucket. Added as an At-a-glance row (⏭️ next) and a Version-milestones section; **v1.7.1 is now the immediate near-term item**, ahead of the **v1.8.0 — Covered Call roll comparison** themed release (still the next themed feature). Sequencing narrative + "Where things stand" updated; Versioning-rationale PATCH row notes QA/test-infra patches ride the patch line. No release, deploy, or tag; Changelog shipped history untouched.*

*Previous update: 2026-06-15 — Milestone renumbering (no release). The roll-comparison fast-follow ([#347](https://github.com/ssandy33/regress/issues/347)), carved out of #319 during v1.7.0, was given its own themed milestone — **v1.8.0 — Covered Call roll comparison** ([#43](https://github.com/ssandy33/regress/milestone/43)) — completing the Covered Call decision-support theme. Every existing version-numbered feature milestone shifted up one minor to make room: Observability **v1.8.0 → v1.9.0** ([#5](https://github.com/ssandy33/regress/milestone/5)), Fundamentals cache **v1.9.0 → v1.10.0** ([#4](https://github.com/ssandy33/regress/milestone/4)), Wheel analytics **v1.10.0 → v1.11.0** ([#34](https://github.com/ssandy33/regress/milestone/34)), OKR scorecard **v1.11.0 → v1.12.0** ([#9](https://github.com/ssandy33/regress/milestone/9)); Platform v2 **v2.0.0** unchanged. **v1.8.0 — Covered Call roll comparison is now ⏭️ next up.** New initiative section + At-a-glance row added; all shifted sections/rows renumbered; Strategic-initiatives sequencing note updated to put roll comparison ahead of observability.*

*Previous update: 2026-06-15 — v1.7.0 shipped (Covered Call decision support — depth-aware assignment risk [#318](https://github.com/ssandy33/regress/issues/318), the buy-to-close decision-math panel [#319](https://github.com/ssandy33/regress/issues/319), per-share cost basis in the Positions table [#320](https://github.com/ssandy33/regress/issues/320)). Single integration PR [#348](https://github.com/ssandy33/regress/pull/348), squash-merged (merge commit `e69c7f0`), all three issues closed. Milestone [#37](https://github.com/ssandy33/regress/milestone/37) CLOSED. **MINOR** on the v1 line — first themed feature release after the v1.6.x deploy line. Roll-comparison ([#347](https://github.com/ssandy33/regress/issues/347)) was carved out of #319 as a net-new algorithm and left open as a fast-follow (no milestone). v1.7.0 row removed from At-a-glance + the Covered Call initiative section removed (forward-only; detail in [Changelog](Changelog)); **v1.8.0 — Observability & architecture docs is now ⏭️ next up**. Deploy: push-to-main fired the QA deploy on merge; the `release: published` prod cutover ran on publishing the v1.7.0 release.*

*Previous update: 2026-06-14 — v1.6.5 shipped (Image-pinned promotion — build-once-in-CI → push to GHCR → pull-by-digest, with registry re-tag promotion of the QA-validated digest to prod and a post-deploy smoke gate; deploy-aware weekly GHCR prune). Epic [#324](https://github.com/ssandy33/regress/issues/324) + sub-issues #340–#344 closed; hotfix #346 granted `packages: write` to clear a Deploy `startup_failure`. Milestone [#41](https://github.com/ssandy33/regress/milestone/41) CLOSED. First release under the build-once → digest-promote model: QA validated live on the push-to-main Deploy run (pull-by-digest + smoke gate green) before publishing; the `release: published` prod cutover ran green (`promote-prod` re-tagged the recorded QA digest, `deploy-prod` pulled + passed the smoke gate — no Environment-approval stall). PATCH on the v1.6 line (deploy mechanics only). Image-pinned deploys initiative removed from At-a-glance + Version milestones (forward-only; detail in [Changelog](Changelog)). Known follow-up: 3 deferred CodeRabbit "pin Actions to SHA" findings → future workflow-hardening pass.*

*Previous update: 2026-06-14 — v1.6.4 shipped (Deploy hardening — honest `/auth/signin` healthcheck #232, env-wins Schwab credentials #221, atomic watchlist `add_ticker` #326, sign-in robustness #335). Milestone [#39](https://github.com/ssandy33/regress/milestone/39) CLOSED. First release under the main→QA / release→prod promotion model: the #232 healthcheck change was validated live on the QA stack (qa-frontend `Up (healthy)`, `/auth/signin`→200) before the prod release was published; prod re-verified healthy post-deploy. PATCH on the v1.6 line. **v1.6.5 — Image-pinned deploys is now ⏭️ next up** — its smoke gate's #232 dependency is cleared. v1.6.4 row removed from At-a-glance + Version milestones (forward-only; detail in [Changelog](Changelog)).*

*Previous update: 2026-06-14 — Milestone reorganization (named + ordered to the ado-pulse model). Standardized every milestone to `vX.Y.Z — Theme` and **set due dates** so GitHub finally sorts them in build order. Reconciled the dead `V1.3/V1.5/V1.7/V-future` version-slots to the real next-version line: Covered Call pulled forward → **v1.7.0**, then Observability **v1.8.0**, Fundamentals **v1.9.0**, Wheel analytics **v1.10.0**, OKR **v1.11.0**, Platform v2 **v2.0.0**; Contract v1 Wave 2.5 stays un-versioned (platform-lane policy). Scanner education **iceboxed** (milestone deleted, 6 issues → Icebox). Created a rolling **`v1.6.x — Patches & Hardening`** bucket. **V1.4** renamed to an un-versioned draining fill-in. At-a-glance table reordered to match; per-initiative section labels updated.*

*Previous update: 2026-06-14 — Deploy hardening sequenced into releases. Milestone #39 renamed **v1.6.4 — Deploy hardening** and scoped to the four reliability fixes (#221/#326/#335/#232), now ⏭️ next up and in implementation on `feat/v1.6.4`. Image-pinning (#324) split into a new milestone **Image-pinned deploys (ADR #338)** ([#41](https://github.com/ssandy33/regress/milestone/41)), anchored to the ratified [ADR #338](https://github.com/ssandy33/regress/discussions/338) (Accepted 2026-06-14), shipping next as v1.6.5. All PATCH on the v1.6 line (ops/bugfix, no feature → not MINOR). At-a-glance Deploy hardening row split into two; per-initiative sections added for both.*

*Previous update: 2026-06-13 — At-a-glance table reformatted to match the [ado-pulse](https://github.com/ssandy33/ado-pulse/wiki/Roadmap) conventions it was modeled on (cosmetic only, no scope/status change): **Status** is now icon-only (text moved to the key); the redundant **Target** column was dropped and a plain-bucket **Horizon** column (In progress / Next / Later / Ongoing / Icebox) added in its place; version tags folded into the **Name** where one exists (V1.3, V1.4, V1.5); **Open work** normalized (priority annotations dropped, milestone counts made clickable); and **Name** cells now link straight to the GitHub milestone (ado-pulse behavior) instead of the in-page section. Per-initiative sections below unchanged.*

*Previous update: 2026-06-13 — Milestone-structure sync (no release). Created two milestones — **Deploy hardening** ([#39](https://github.com/ssandy33/regress/milestone/39), 5 issues: #324/#221/#232/#326/#335) and **Scanner Education** ([#40](https://github.com/ssandy33/regress/milestone/40), 6 issues: #191–#195/#201) — both split out of V1.4. Iceboxed #121/#122/#123 (no near-term driver). Assigned #202 to V1.4. **V1.4 dropped from ~30 → 18 open.** #232 noted UNBLOCKED by the QA stack (#330). Wiki synced as part of the cleanup (not a release) per the milestone-structure-sync convention.*

*Previous update: 2026-06-13 — Roadmap rewritten for first-60-seconds readability (no scope or status changes). Added the orientation paragraph + at-a-glance table on top; consolidated the two scattered versioning sections ("Version-cutting strategy" + "Versioning details") into one "Versioning rationale" near the end; removed the in-body "Shipped releases / bookmark recap" block as a forward-only leak (that detail lives in the [Changelog](Changelog) and this footer); and reordered the six initiatives into explicit Feature-lane / Platform-spine groupings in build sequence. Mirrors milestones #4 / #5 / #8 / #9 / #29 / #34 / #35 as of today. Observability (V1.3) remains next up.*

*Previous update: 2026-06-12 — v1.6.3 shipped (QA live-rollout fixes — a fix bundle for the v1.6.2 QA rollout). CRITICAL: prod traffic no longer bleeds into the QA stack (backend/frontend leave the shared `caddy_net`; was mitigated live ~20 min same day). Also: `backup.sh` now refuses to guess the SQLite volume so prod backups can't accidentally target the QA DB, and `qa-refresh-db.sh` scrubs Schwab tokens so qa-backend boots degraded. Deploy/ops tooling only; PATCH on the v1.6 line, no initiative phase change; #332/#334 have no milestone.*

*Previous update: 2026-06-12 — v1.6.2 shipped (QA environment — second Docker Compose stack on the same VPS, served at `qa.regression.shawnjsandy.com` via the existing prod Caddy + shared `caddy_net`). Infra/deploy tooling only; PATCH on the v1.6 line, no initiative phase change; #330 has no milestone.*

*Previous update: 2026-06-03 — v1.6.1 shipped (watchlist promoted to a top-level `/watchlist` nav item; UX follow-up to the v1.6.0 gate). Frontend-only patch, no initiative phase change; #327 has no milestone.*

*Previous update: 2026-06-03 — v1.6.0 shipped (watchlist approved-universe gate). Initiative 6's gate moved to ✅ shipped; milestone [#36](https://github.com/ssandy33/regress/milestone/36) CLOSED. Observability (V1.3) became next up. The scored Opportunities dashboard ([#154](https://github.com/ssandy33/regress/issues/154)) stays iceboxed.*

*Previous update: 2026-05-25 — Roadmap reformatted to match the [ado-pulse](https://github.com/ssandy33/ado-pulse/wiki/Roadmap) two-layer structure (Strategic initiatives + Version milestones). Top-of-page shipped-detail dump removed; chronology moved to this footer.*

*Previous update: 2026-05-25 — Contract v1 Wave 3 shipped — `openapi-typescript` codegen + alias pattern + 2 router families migrated (PR [#317](https://github.com/ssandy33/regress/pull/317)). Milestone [#28](https://github.com/ssandy33/regress/milestone/28) CLOSED — Contract v1 architecturally complete. `contract-v1-shipped` bookmark applied to merge commit `d07459f`. Wave 2.5 polish punch-list ([#311](https://github.com/ssandy33/regress/issues/311)–[#316](https://github.com/ssandy33/regress/issues/316)) retargeted to new milestone [#35](https://github.com/ssandy33/regress/milestone/35).*

*Previous update: 2026-05-24 — Contract v1 Waves 1–2 shipped — committed `openapi.json` snapshot + regen + CI drift check (PR [#309](https://github.com/ssandy33/regress/pull/309)); Schemathesis contract suite, 24 passed / 40 skipped / 0 failed (PR [#310](https://github.com/ssandy33/regress/pull/310)).*

*Previous update: 2026-05-24 — v1.2.0 shipped (per-trade entry-rule compliance + Quality v1 GA). Milestone [#27 — Quality v1](https://github.com/ssandy33/regress/milestone/27) CLOSED; `quality-v1-shipped` bookmark on merge commit `d189885`. KR-5 producer ([#160](https://github.com/ssandy33/regress/issues/160)) shipped early. V1.2 rescoped: compliance + Quality v1 GA consumed the V1.2 slot, moving cache-first fundamentals to V-future.*

*Previous update: 2026-05-23 — v1.1.0 shipped (per-position Stock Research page), first MINOR on the v1 line. V1.1 rescoped: Stock Research consumed the V1.1 slot, moving the OKR Scorecard theme to V-future. Strategic-initiative framing adopted — version-shaped sections reorganized into build-order initiatives.*
