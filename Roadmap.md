# Roadmap

We're building two durable bets in parallel, on top of the rules engine that shipped in v1.0:

- **🛠 Platform spine** (invisible to the trader) — rebuilds the foundation so features ship fast without breaking. Quality v1 (the test pyramid) and Contract v1 (a frozen OpenAPI contract) are done; **Platform v2**, the Python → TypeScript backend port, is the spine's payoff and all that remains.
- **✨ Feature lanes** (what the trader sees) — close the learning loop on that foundation: observability, a throttle-free fundamentals cache, cycle-level wheel analytics, and an OKR scorecard.

**Deliberately not building yet:** the scored **Opportunities dashboard** (the "find" half of the funnel). It needs IV-rank computation, persisted scanner output, and per-ticker regression signals that don't exist yet — so only the watchlist *gate* in front of it shipped (v1.6.0).

## At a glance

| Name | Lane | Status | Horizon | Open work | What it unlocks |
|---|---|---|---|---|---|
| [v1.8.0 — Equity Transaction Import](https://github.com/ssandy33/regress/milestone/43) | Feature | ⏭️ | Next themed feature | [7 open](https://github.com/ssandy33/regress/milestone/43) | Completes the wheel's entry leg — equity-transaction import ([#382](https://github.com/ssandy33/regress/issues/382), PRD [#384](https://github.com/ssandy33/regress/discussions/384)) so directly-bought shares are recognized as covered-call collateral |
| [v1.9.0 — Covered Call roll comparison](https://github.com/ssandy33/regress/milestone/49) | Feature | ⏳ | Later | [#347](https://github.com/ssandy33/regress/issues/347) | The roll leg of assign/close/roll — close-and-reopen economics, net-credit-roll-up flagging, new breakeven at a glance |
| [v1.10.0 — Observability & architecture docs](https://github.com/ssandy33/regress/milestone/5) | Feature | ⏳ | Later | [#67](https://github.com/ssandy33/regress/issues/67), [#31](https://github.com/ssandy33/regress/issues/31), [#293](https://github.com/ssandy33/regress/issues/293) | "Is the cockpit healthy right now?" at a glance + a legible architecture |
| [Contract v1 — Wave 2.5 polish](https://github.com/ssandy33/regress/milestone/35) | Platform | 🔨 | In progress | [#311](https://github.com/ssandy33/regress/issues/311)–[#316](https://github.com/ssandy33/regress/issues/316) | A clean OpenAPI contract for the TS port to read as gospel (platform-lane — no SemVer tag) |
| [v1.11.0 — Fast fundamentals cache](https://github.com/ssandy33/regress/milestone/4) | Feature | ⏳ | Later | [#291](https://github.com/ssandy33/regress/issues/291), [#361](https://github.com/ssandy33/regress/issues/361), [#376](https://github.com/ssandy33/regress/issues/376) | A throttle-free data layer every analytics screen reads from + live option pricing + per-scenario probability/expected-move in the BTC decision economics |
| [v1.12.0 — Trade sync & wheel analytics](https://github.com/ssandy33/regress/milestone/34) | Feature | ⏳ | Later | [#161](https://github.com/ssandy33/regress/issues/161), [#74](https://github.com/ssandy33/regress/issues/74), [#52](https://github.com/ssandy33/regress/issues/52) | Turns the journal into cycle-level evidence the system works |
| [v1.13.0 — OKR scorecard + recovery AI](https://github.com/ssandy33/regress/milestone/9) | Feature | ⏳ | Later | [#157](https://github.com/ssandy33/regress/issues/157), [#159](https://github.com/ssandy33/regress/issues/159), [#181](https://github.com/ssandy33/regress/issues/181) | A 6-KR "is my system working?" scorecard + first grounded-AI surface |
| [v2.0.0 — Platform v2: TypeScript backend](https://github.com/ssandy33/regress/milestone/29) | Platform | ⏳ | Later | filed JIT ([#29](https://github.com/ssandy33/regress/milestone/29)) | A fast, type-safe backend — the spine the platform lane was built toward |
| [Opportunities dashboard](https://github.com/ssandy33/regress/milestone/38) | Feature | ❄️ | Icebox | [#154](https://github.com/ssandy33/regress/issues/154) | The scored-candidate "find" surface — deliberately deferred |
| [UX polish & PR-review fill-in](https://github.com/ssandy33/regress/milestone/8) | Cross-cutting | ⏳ | Draining | [18 open](https://github.com/ssandy33/regress/milestone/8) | A draining grab-bag — feeds the themed milestones + patch bucket, then closes |
| [v1.8.x — Patches & Hardening](https://github.com/ssandy33/regress/milestone/48) | Cross-cutting | ⏳ | Ongoing | [#379](https://github.com/ssandy33/regress/issues/379) | Rolling catch-all for stray ops/dependency/patch issues on the v1.8 line (continues the now-drained v1.7.x bucket) — currently the QA stale-Schwab-token crash-loop root-cause fix, already merged to main / live on QA via PR [#383](https://github.com/ssandy33/regress/pull/383), to be cataloged under v1.8.x at the next patch cut |

**Status key:** ✅ shipped · 🔨 in progress · ⏭️ next up · ⏳ later · ❄️ icebox  ·  **Horizon** = how soon it's worked (In progress / Next / Later / Draining / Ongoing / Icebox). Milestones sort by due date in build order; un-dated buckets (fill-in, patches) sink below the committed roadmap.

This page mirrors [GitHub Milestones](https://github.com/ssandy33/regress/milestones) and is **forward-looking only** — shipped work lives in the [Changelog](Changelog). The strategy framing is five [product pillars](Strategy#product-pillars) inside the [Constrain → Watch → Execute → Manage → Reflect → Learn](Strategy#product-loop) loop on [Strategy](Strategy); [Project Overview](Project-Overview) has the current technical context.

---

## Strategic initiatives

Two lanes run in parallel, and order *within* each is set by dependency, not date:

- **Platform spine** (sequential, hard prerequisites): **Quality v1 ✅ → Contract v1 ✅ → Platform v2 ⏳.** Contract tests needed the integration-layer test pyramid, and the TypeScript port needs the frozen OpenAPI contract — each is a hard gate on the next, so the spine can only be built in this order. The first two are done; only Platform v2 remains.
- **Feature lanes** (parallel to the spine, ordered by data dependency): **v1.8.0 — Equity Transaction Import** is the next themed release (so directly-bought shares are recognized as covered-call collateral), then **v1.9.0 — Covered Call roll comparison** (the roll fast-follow finishing the v1.7.0 decision-support theme), then observability, then an analytics chain where the **fundamentals cache** underlies **wheel analytics**, which in turn feeds the **OKR scorecard**. The opportunity funnel's scored surface sits at the end, deferred. _(The v1.7.1 QA test-data-seeding patch shipped 2026-06-18 — detail in the [Changelog](Changelog).)_

### Feature lane

#### Equity Transaction Import · ⏭️ next themed feature · v1.8.0

_Feature lane · [milestone #43](https://github.com/ssandy33/regress/milestone/43) · anchor: [PRD #384](https://github.com/ssandy33/regress/discussions/384)_

**What it is.** The wheel's entry leg — recognizing directly-bought shares so a covered call written against them has real collateral. Today the Schwab CSV importer silently drops directly-purchased stock, so shares only land via assignment and a covered call written against bought shares has no recognized collateral. This arc fixes that (tracked by [#382](https://github.com/ssandy33/regress/issues/382)): the parser recognizes equity buy/sell + dividend rows ([#385](https://github.com/ssandy33/regress/issues/385)), a recomputer derives weighted-average basis + realized P&L on sells ([#386](https://github.com/ssandy33/regress/issues/386)), a dedup key handles same-day equity lots/dividends ([#388](https://github.com/ssandy33/regress/issues/388)), dividend income is attributed to the ticker position ([#387](https://github.com/ssandy33/regress/issues/387)), the import preview counts equity rows + renders options-only columns as N/A ([#389](https://github.com/ssandy33/regress/issues/389), needs-design), and an E2E test proves imported shares are valid CC collateral ([#390](https://github.com/ssandy33/regress/issues/390)).

**Why it's on the list.** Until directly-bought shares are imported, a covered call written against them has no recognized collateral — so the importer dropping equity rows is the gap that blocks the entry leg of the wheel. Pairing it with the v1.9.0 roll comparison closes the covered-call story at both ends.

**Where it stands.** ⏭️ Next up — the next themed feature release, seven issues open (the equity-import arc [#382](https://github.com/ssandy33/regress/issues/382) / [#385](https://github.com/ssandy33/regress/issues/385)–[#390](https://github.com/ssandy33/regress/issues/390)). The v1.7.x line (through v1.7.3) is fully shipped, so v1.8.0 is the first trader-facing release after it.

#### Covered Call roll comparison · ⏳ later · v1.9.0

_Feature lane · [milestone #49](https://github.com/ssandy33/regress/milestone/49) · finishes the v1.7.0 Covered Call decision-support theme (carved out of [#319](https://github.com/ssandy33/regress/issues/319) §4)_

**What it is.** The "roll" leg of assign / close / roll ([#347](https://github.com/ssandy33/regress/issues/347), P2): comparing rolling a covered call against live chain quotes so the trader sees close-and-reopen economics, net-credit-roll-up flagging, and the new breakeven at a glance.

**Why it's on the list.** v1.7.0 shipped assignment-risk depth, the buy-to-close panel, and per-share cost basis — the "assign" and "close" legs of the decision. Roll comparison is the missing third leg, completing the covered-call decision-support theme.

**Where it stands.** Later — sequenced right behind v1.8.0 as a fast-follow. One issue open ([#347](https://github.com/ssandy33/regress/issues/347)).

#### Observability & architecture docs · ⏳ later · v1.10.0

_Feature/platform · [milestone #5](https://github.com/ssandy33/regress/milestone/5) · continues the [Observability Stack epic #64](https://github.com/ssandy33/regress/issues/64) (Phases 1–2 shipped in V0.3)_

**What it is.** The final phase of the observability stack plus written architecture docs: Prometheus + Grafana metrics dashboards alongside the existing Axiom logs ([#67](https://github.com/ssandy33/regress/issues/67), P2), component-level C4 architecture diagrams ([#31](https://github.com/ssandy33/regress/issues/31), P2), and a pytest conformance fixture that holds new logging code to the [ADR #292](https://github.com/ssandy33/regress/discussions/292) event-name + `extra={}` conventions ([#293](https://github.com/ssandy33/regress/issues/293), P3).

**Why it's on the list.** It makes the running system observable and the codebase legible — both get materially harder to retrofit later. A glance at a Grafana board answers "is the cockpit healthy right now?" without grepping logs, and the C4 docs mean a future contributor (or future-you) doesn't have to re-derive the architecture from source.

**Where it stands.** Later — sequenced behind the v1.9.0 Covered Call roll-comparison fast-follow. Three issues open, two already closed.

#### Fast fundamentals cache · ⏳ later · v1.11.0

_Feature lane · [milestone #4](https://github.com/ssandy33/regress/milestone/4) · supports the [Trade memory & cycle analytics](Strategy#trade-memory-and-cycle-analytics) pillar · anchor [ADR #290](https://github.com/ssandy33/regress/discussions/290)_

**What it is.** Stock fundamentals (sector, company overview) load instantly and never get rate-limited, cached in a `company_overviews` table behind a service adapter instead of hitting yfinance live — swapping yfinance for FMP and retiring the v1.1.1 rate-limit workarounds (the cookie-cache redirect and the `YFinanceRateLimitedError` tile). The milestone also now carries connecting **live option pricing into the buy-to-close decision economics** ([#361](https://github.com/ssandy33/regress/issues/361)) — wiring real chain quotes into the cost-to-close and P/L numbers the v1.7.0 BTC panel currently estimates — a natural fit on the same throttle-free data lane. Building on that, [#376](https://github.com/ssandy33/regress/issues/376) adds a **per-scenario probability / expected-move** signal to the BTC scenario table (likelihood-weighting the −10% / Flat / +5% / +10% rows), reading the implied volatility the chain data #361 wires carries.

**Why it's on the list.** It's the throttle-free foundation every later analytics screen reads from; cycle analytics can't be trusted on top of a live, rate-limited source. It earns its place by unblocking the lane above it.

**Where it stands.** Three issues open — [#291](https://github.com/ssandy33/regress/issues/291) (title still reads Alpha Vantage; [ADR #290](https://github.com/ssandy33/regress/discussions/290) was revised to FMP after a cost + dimension scorecard), [#361](https://github.com/ssandy33/regress/issues/361) (live option pricing → BTC economics, added after v1.7.0 left the BTC numbers estimate-only), and [#376](https://github.com/ssandy33/regress/issues/376) (per-scenario probability / expected-move in the BTC table — depends on #361's IV/chain data). _Originally V1.2; that slot was consumed by the v1.2.0 compliance release, so it waits for a future minor._

#### Trade sync & wheel analytics · ⏳ later · v1.12.0

_Feature lane · [milestone #34](https://github.com/ssandy33/regress/milestone/34) · [Trade memory & cycle analytics](Strategy#trade-memory-and-cycle-analytics) pillar (primary)_

**What it is.** Closes the *Reflect / Learn* half of the product loop with three parts that tell one story: a wheel-cycle rollup of realized return, premium kept, and days-in-trade per closed cycle ([#161](https://github.com/ssandy33/regress/issues/161), **P0**); background Schwab sync so the journal stays current without manual import ([#74](https://github.com/ssandy33/regress/issues/74), P1, after the #125 API blocker was resolved in v0.5.7.1); and win/loss tracking by underlying and strategy ([#52](https://github.com/ssandy33/regress/issues/52), P1).

**Why it's on the list.** It turns the journal from an activity log into evidence for "is my system actually working?" — the exact question the OKR scorecard then formalizes, which is why it sequences ahead of the scorecard.

**Where it stands.** Three issues open, none started; reads from the fundamentals cache above. _Holds the three issues originally scoped to V1.2, relocated when V1.2 narrowed to the single cache-first release; they form a coherent story shipped together._

#### OKR scorecard + recovery-plan AI · ⏳ later · v1.13.0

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

### Contract v1 Wave 2.5 — polish punch-list · 🔨 in progress

_[milestone #35](https://github.com/ssandy33/regress/milestone/35) · rolling polish, not a methodology gate_

**What it is.** The small cleanup list Contract v1's Schemathesis run surfaced — six issues ([#311](https://github.com/ssandy33/regress/issues/311)–[#316](https://github.com/ssandy33/regress/issues/316)): backfilling `response_model=` on the settings, health, and assets/options endpoints that were still untyped (Groups A–D), declaring the 400/502 error responses adversarial inputs trigger (Group E), and a minor Ruff lint pass.

**Why it's on the list.** Contract v1 is architecturally complete (milestone closed 2026-05-25), so these are loose ends, not blockers — Platform v2 isn't formally gated on them. But the TS port will read the OpenAPI contract as gospel, so starting clean beats starting with a punch-list. In practice it's the **last thing standing before Platform v2 can begin.**

**Where it stands.** 0 of 6 done — freshly opened, the immediate queue.

### UX polish & PR-review fill-in · ⏳ draining

_[milestone #8](https://github.com/ssandy33/regress/milestone/8) · cross-cutting (spans pillars) · un-versioned, draining_

**What it is.** A running bundle of small items, each under a day — shared-component consolidation ([#115](https://github.com/ssandy33/regress/issues/115)), test-coverage backfill ([#86](https://github.com/ssandy33/regress/issues/86)), dashboard notional reconciliation ([#133](https://github.com/ssandy33/regress/issues/133)), a configurable 8th KPI tile for CSP metrics ([#202](https://github.com/ssandy33/regress/issues/202)), and more — paying down PR-review debt and rough edges.

**Why it's on the list.** It keeps the cockpit polished without holding any themed release hostage to small items; picked up opportunistically between releases, in parallel with the main track.

**Where it stands.** Draining, not growing — 18 items, un-versioned. It feeds the themed milestones and the active `v1.8.x — Patches & Hardening` bucket (succeeding the now-drained `v1.7.x` and `v1.6.x` buckets), then closes empty; it never anchors a release. _Trimmed 2026-06-13 (deploy/ops → v1.6.4, scanner work → its own milestone, three items iceboxed); the scanner work was then iceboxed outright on 2026-06-14._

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

*Last updated: 2026-06-22. This page is forward-only; per-release history lives in the [Changelog](Changelog).*
