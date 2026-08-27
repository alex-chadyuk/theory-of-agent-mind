# Pattern: Single Rollup Gate — Cognitive-Load Reduction at Per-Check-Visibility Cost

## Metadata
- **Framework**: AI-SDLC
- **Domain**: economic
- **Pattern Type**: automation-boundary
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `.github/workflows/ai-sdlc-gate.yml`
- **Lines**: 1-33
- **Quote**:
> name: AI-SDLC PR Ready Gate
>
> # AISDLC-140 sub-1 — single rollup status check `ai-sdlc/pr-ready` that
> # aggregates every PR signal AI-SDLC adopters need into ONE branch-protection
> # entry. Replaces the historical pattern of enumerating N required checks by
> # name + app_id (Pattern A in /tmp/research-prior-art.md), which is brittle
> # against path filters, [skip ci] tokens, matrix changes, and multi-app
> # posters (see `docs/operations/quality-gate.md` for the full rationale).
> #
> # Adopter promise: configure ONE required check (`ai-sdlc/pr-ready`) on your
> # protected branch and you get the framework's full CI rollup for free —
> # regardless of which workflows happen to fire on a given PR.
> #
> # Architecture: this workflow is the ONLY required check after cutover (sub-3).
> # Today it runs ADDITIVELY alongside the legacy required checks (`CI OK`,
> # `Post Review Results`, `codecov/patch`, `ai-sdlc/attestation`); the cutover
> # is an operator action documented in `docs/operations/quality-gate.md`.
> #
> # Q-decisions baked in (per /tmp/quality-gate-redesign-final.md):
> #  - Q1: prescriptive default for adopters from day one
> #  - Q2: GHMQ-agnostic — same workflow handles `pull_request` + `merge_group`
> #  - Q3: attestation is audit-only — `ai-sdlc/attestation` is NOT in the
> #        aggregator's required signal set
> #  - Q4(b): this workflow IS the framework's prescriptive default; will be
> #          scaffolded by `init` in sub-5
> #
> # Industry pattern: `re-actors/alls-green` ("alls-green") is the de facto
> # community fix; named adopters include aiohttp, attrs, conda, setuptools,
> # pytest, pip-tools, Open edX, PyCA, PyPA, Mergify.

### Additional Occurrences

**`.github/workflows/ai-sdlc-gate.yml` lines 200-223** — The `pr-ready` job uses `re-actors/alls-green@release/v1` with `if: always()` and `jobs: ${{ toJSON(needs) }}` — the canonical industry pattern, with explicit treatment of `skipped` as success (so archetype-conditional skips don't deadlock the gate).

**`CLAUDE.md`** — CI behavior section:
> PR merge gate is the single rollup check `ai-sdlc/pr-ready` produced by `.github/workflows/ai-sdlc-gate.yml` (re-actors/alls-green pattern); see [`docs/operations/quality-gate.md`](docs/operations/quality-gate.md) for archetype gating, cutover, and rollback.

**Framework report — Quality Assurance Model item 6**:
> **PR merge gate**: single rollup `ai-sdlc/pr-ready` (`.github/workflows/ai-sdlc-gate.yml`, re-actors/alls-green pattern), aggregating CI + reviews + attestation. Adopter promise: one required check covers everything.

## Pattern Description

AI-SDLC's branch-protection model collapses N traditionally-separate required checks (CI build, test matrix, coverage, integration, lint/format, review-results, attestation) into a single rollup status check named `ai-sdlc/pr-ready`. Adopters configure exactly one required check on their protected branch; the rollup workflow handles aggregation internally using the industry-standard `re-actors/alls-green` pattern (with `if: always()`, `needs` introspection, and explicit `skipped`-as-success handling for archetype-conditional jobs).

The cost-quality tradeoff is explicit: by collapsing N checks into 1, the framework reduces operator cognitive load (one check to configure, one status to read, no enumeration of check names that may rename or move between workflows over time) at the cost of per-check visibility (when `ai-sdlc/pr-ready` fails, the operator has to drill into the workflow run to see *which* sub-job failed). The framework's stated rationale: the enumerate-N-checks design (Pattern A in their prior-art research) is "brittle against path filters, [skip ci] tokens, matrix changes, and multi-app posters" — failure modes that the rollup gate sidesteps by definition.

The adopter-facing promise is one-line: "configure ONE required check (`ai-sdlc/pr-ready`) on your protected branch and you get the framework's full CI rollup for free — regardless of which workflows happen to fire on a given PR." The framework treats this as a *prescriptive default* — it's the documented configuration, scaffolded by `init`, the only configuration the operator is expected to maintain.

## Underlying Theory

The framework treats operator cognitive load on branch-protection configuration as a *first-class quality dimension*. The competing design — enumerate every required check by name + app-id — produces three operator-facing failures: (1) every workflow rename requires a branch-protection update; (2) matrix changes (e.g., adding a node-version) silently bypass the gate; (3) path-filtered workflows that legitimately skip leave their required check pending forever, deadlocking the PR.

The cost being spent: implementation cost of the rollup workflow (which has to handle `if: always()`, `merge_group` events, `paths-ignore`, `skipped`-as-success); the indirection cost when investigating failures (operator must drill into the workflow run, not just read the check name); the dependency on `re-actors/alls-green` (a third-party action).

The cost being saved: every branch-protection misconfiguration that the enumerate-N design would have produced; every PR that would have deadlocked due to a path-filtered required check; the operator attention required to keep the required-check list in sync with the actual workflow inventory.

The risk being taken: per-check visibility is lost at the branch-protection layer. An adopter who wants to see "which specific job failed" must click into the workflow run rather than read the check name. The framework hedges by emitting a single human-readable rollup status with the underlying job results visible in the workflow run UI.

## Mechanism

### Structure
1. PR opens or sync; multiple jobs fire (`detect`, `lint`, `build-test` matrix, `coverage`, `integration`)
2. The `pr-ready` job has `needs: [detect, lint, build-test, coverage, integration]` and `if: always()` (so it runs even if one of those failed)
3. The `re-actors/alls-green@release/v1` action inspects `${{ toJSON(needs) }}` and produces a single pass/fail outcome
4. Default behaviour: `success | skipped → pass`; `failure | cancelled → fail`
5. The job's outcome posts as the check named `ai-sdlc/pr-ready`
6. Branch protection requires only this one check

### Enforcement
- `if: always()` ensures the rollup posts even when an upstream job failed (otherwise GitHub would skip the aggregator on failure and the required check would never post → permanent merge block)
- `skipped`-as-success handling is critical: archetype-conditional jobs (docs-only PRs skip `build-test`, `coverage`, `integration`) must not block the rollup
- The rollup's `name:` is `ai-sdlc/pr-ready` so branch protection can match on a stable name independent of job/workflow renames

### Variations
- **Cutover staging**: the framework explicitly notes the rollup runs *additively* alongside legacy checks during cutover; the operator dispatches the swap from legacy-checks to rollup-only via the documented runbook
- **Archetype-conditional skips**: docs-only PRs (per `docs-only-pipeline-short-circuit` pattern) skip the expensive jobs; the rollup correctly treats skip-as-success
- **Draft PR guard**: `if: !draft` on the rollup so draft PRs don't fire spurious failure checks

## Cross-References

### Relies On Assumptions
- Adopters value one-check-configuration over per-check-visibility at the branch-protection layer
- `re-actors/alls-green`'s `if: always()` + `skipped`-as-success semantics correctly model the framework's gating intent
- Operators investigating failures can be expected to drill into the workflow run
- The rollup workflow's correctness is itself well-tested (the framework's `.github/workflows/__tests__/` confirms this)

### Protected By Interceptions
- `if: always()` ensures the rollup posts on every event (prevents permanent merge block)
- Explicit `skipped`-as-success handling (prevents archetype-conditional skips from deadlocking)
- Stable check name `ai-sdlc/pr-ready` (independent of job/workflow renames)
- Draft-PR guard (prevents spurious failures during the design-iteration phase of a PR)

### Composes With Patterns
- `ai-sdlc--economic--docs-only-pipeline-short-circuit` (the rollup must correctly handle skipped jobs from the docs-only short-circuit)
- `ai-sdlc--economic--cross-harness-review-as-paid-diversity` (the `ai-sdlc/attestation` check is *not* in the rollup's required signal set — it's audit-only, as explicitly stated in Q3 of the design memo)

### Instances Across Frameworks
- **Most frameworks** in KB enumerate N checks or leave branch-protection to adopters. AI-SDLC is distinctive in shipping a prescriptive rollup gate as the documented default.
- **Industry pattern**: `re-actors/alls-green` is adopted by aiohttp, attrs, conda, setuptools, pytest, pip-tools, Open edX, PyCA, PyPA, Mergify (per framework's prior-art research). AI-SDLC is one of the more explicit consumers of this pattern as a framework primitive.

### Theory Linkage
This pattern serves the framework's **autonomy-theory** by reducing the operator's per-PR configuration burden — the rollup gate is one of the framework's "adopter promise" surfaces (VISION §6) that operationalises "you set policy; we enforce it consistently." It also engages **quality-theory** by treating the merge-gate as a single rollup signal rather than a quorum of disparate checks.

## Economic Attributes
- **Cost Tier**: low (the rollup workflow itself is a few-line composition over `re-actors/alls-green`; the underlying jobs already exist)
- **When to Skip**: Cannot skip — the rollup IS the framework's prescriptive default. Operators can choose not to adopt it by configuring legacy enumerate-N checks instead, but the framework ships and documents the rollup as canonical.
- **Tradeoff**: Gained — one branch-protection entry per repo; no per-rename / per-matrix-change maintenance; correct handling of `paths-ignore` / `[skip ci]` / archetype-conditional skips; stable adopter-facing check name. Sacrificed — per-check visibility at the branch-protection layer (operator must drill into workflow runs to see specific failures); dependency on `re-actors/alls-green` third-party action; rollup workflow complexity (handling `if: always()`, `merge_group`, `paths-ignore`, `skipped`). Risked — a misconfigured rollup workflow could pass a PR that has real failures (the framework's `.github/workflows/__tests__/` exists specifically to test the rollup's correctness).
