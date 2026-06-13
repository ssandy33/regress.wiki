# SDLC

How a change moves from idea to shipped code in Regress. Every feature follows the same phased path; each phase has a clear owner, an input, and an artifact it hands to the next phase.

## Why a defined SDLC

Regress is built largely by AI agents working from written specs. A phased workflow keeps that reliable: each phase produces a concrete artifact — a PRD, a plan, tested code — that the next phase consumes, so no one has to guess intent. The half-step numbers (1.5, 3.5, 5.5) are stages added as the process matured.

## The phases

| Phase | Stage | Owner | Produces |
|---|---|---|---|
| **0** | Product & architecture | feature-writer / CPO; CTO for ADRs | PRD + ADR Discussions |
| **1** | Issue definition | feature-writer | GitHub issues |
| **1.5** | Design | designer | UI design spec |
| **2** | Planning | planner-architect | Implementation plan |
| **3** | Implementation | senior developer | Code on a branch |
| **3.5** | Tests | test-writer | Automated tests |
| **4** | Code review | code-reviewer | Review + fixes |
| **5** | PR + CI | — | Green CI on the PR |
| **5.5** | CodeRabbit triage | — | Triaged review comments |
| **6** | Release / merge | release-manager | Merged (and maybe released) |

### Phase 0 — Product & architecture

A **PRD** defines *what* and *why*. An **ADR** records one architectural decision and *how* it fits the current codebase — written only when a decision is non-trivial: a new service or module, a data-model or public-contract change, a cross-cutting pattern, or a choice that is expensive to reverse. ADRs are authored from a real review of the code as it is today, not an idealized design.

Both live **only as GitHub Discussions** — PRDs in the **PRD** category, ADRs in the **ADR** category — using the `prd.yml` / `adr.yml` form templates in `.github/DISCUSSION_TEMPLATE/`. There are no local copies; the Discussion is the single source of truth.

### Phase 1 — Issue definition

The PRD/ADR is broken into focused GitHub issues. Every issue gets a **priority** (P0–P4) with a comment explaining the rationale, plus labels and a milestone.

**Create issues just-in-time, not speculatively.** Derive an issue from the PRD when it is about to be planned and built — not weeks ahead. Pre-created issues drift: the PRD and ADRs keep moving, and an issue filed early ends up describing a design that no longer exists. A milestone is a **release**, anchored to its PRD(s) — it starts near-empty and fills as issues are derived just-in-time; its definition of done is the linked PRD's acceptance criteria. A milestone and a PRD are linked, not the same thing: a release can also carry release-necessary work that has no PRD (hardening, fixes).

### Phase 1.5 — Design

Any issue that touches rendered UI gets a **design spec** from the designer before code is written. Skipped only for pure-backend work or trivial display-bug hotfixes. Specs live in `frontend/design-specs/`.

### Phase 2 — Planning

The planner-architect produces a step-by-step, file-level implementation plan for the issue. For a larger initiative the ADR sets the architecture; the plan turns it into concrete edits.

### Phase 3 — Implementation

The code is written on a branch, following the plan and the existing codebase patterns. One issue per branch and PR — PRs stay focused.

### Phase 3.5 — Tests

Comprehensive tests — unit, integration, and Playwright e2e as appropriate — covering **every** acceptance criterion. Tests are written as part of the implementation, not deferred. A manual or infrastructure AC is documented as a skipped test explaining why it is not automatable.

### Phase 4 — Code review

The code-reviewer checks the change against project standards — test coverage, security (no raw exception messages in API responses, user input sanitised at boundaries), architecture, no dead code — before the PR is merged.

### Phase 5 — PR + CI

The PR is opened. CI runs backend `pytest` and frontend lint/build on every PR. CI must be green to proceed.

### Phase 5.5 — CodeRabbit triage

Between CI going green and merge, CodeRabbit's automated review comments are fetched and triaged — each one fixed, deferred, or rejected with a reason. Filtered aggressively; not every comment warrants a change.

### Phase 6 — Release / merge

The release-manager owns the merge. For a routine change that is a plain merge to `main`. For a **release-worthy** change the same pass also tags the version, publishes the GitHub release, closes the milestone, and updates the wiki [Roadmap](Roadmap) and [Changelog](Changelog).

**Deploy promotion model** (since [#336](https://github.com/ssandy33/regress/pull/336)) — merging is no longer the same as shipping to production:

| Trigger | Deploys to |
|---|---|
| Merge to `main` | **QA** — `qa.regression.shawnjsandy.com`, tracks `main` HEAD |
| Publish a `-rc.N` pre-release | **QA** — validate the exact tag before promoting |
| Publish a full GitHub Release | **Production** — `regression.shawnjsandy.com`, deploys the released tag |
| `workflow_dispatch` | Either stack — break-glass |

Production only moves when a GitHub Release is **published** — the release *is* the deploy gate, and prod checks out the exact released tag (not `main`). So `main` reflects what's on QA, not prod. RC pre-releases (`vX.Y.Z-rc.N`) deploy to QA so the precise tag can be validated before the full release promotes it to production.

## Cross-cutting rules

- **Tests are mandatory** — every acceptance criterion has automated coverage before merge.
- **Focused PRs** — one issue per PR.
- **No raw exceptions** in API responses; sanitise user input at system boundaries.
- **No dead code** — unused imports, variables, and code are not merged.
- **Worktree cleanup** — agent worktrees are removed after each PR merges.

See [`CLAUDE.md`](https://github.com/ssandy33/regress/blob/main/CLAUDE.md) for the authoritative testing, code-quality, and issue-management policy.

## Artifact map

| Artifact | Lives in |
|---|---|
| PRD | GitHub Discussion — PRD category (`prd.yml`) |
| ADR | GitHub Discussion — ADR category (`adr.yml`) |
| Issue | GitHub Issues — with priority, labels, milestone |
| Design spec | `frontend/design-specs/` |
| Code | Feature branch → PR → `main` |
| Release notes | Wiki [Changelog](Changelog) |
