# Assumption: A Single Rollup CI Gate Is Sufficient for Merge Readiness

## Metadata
- **Framework**: AI-SDLC
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/CLAUDE.md`, "CI behavior" section
- **Quote**:
> PR merge gate is the single rollup check `ai-sdlc/pr-ready` produced by `.github/workflows/ai-sdlc-gate.yml` (re-actors/alls-green pattern); see [`docs/operations/quality-gate.md`](docs/operations/quality-gate.md) for archetype gating, cutover, and rollback.

### Supporting Evidence
- **File**: framework report — Quality Assurance Model #6
> PR merge gate: single rollup `ai-sdlc/pr-ready` (`.github/workflows/ai-sdlc-gate.yml`, re-actors/alls-green pattern), aggregating CI + reviews + attestation. Adopter promise: one required check covers everything.

- `.github/workflows/ai-sdlc-gate.yml` — exists per directory layout.

## The Assumption

AI-SDLC assumes a *single* required CI check — `ai-sdlc/pr-ready` — is sufficient to gate merge readiness, even though it aggregates many underlying signals (lint, build, test, coverage, reviews, attestation). The framework treats this consolidation as a feature, not a simplification: "Adopter promise: one required check covers everything." The rollup pattern (`re-actors/alls-green`) is operationally normalised.

## Why This Is an Assumption

The alternative — N required checks, one per concern — is the GitHub default and most teams accept it. AI-SDLC consolidates because (a) per-check protection rules get expensive to maintain across many adopter repos, (b) the framework's CI workflows can evolve (rename jobs, add new ones) without requiring repo-admin to update protection rules every time, and (c) a single check is a simpler operator mental model. This is `hard-requirement` because the framework's release process and adopter onboarding both assume the single-rollup model. It is an assumption because the consolidation only works if every underlying check is reliable — a flaky test in any underlying job poisons the entire rollup and the operator must dig into the rollup's contents to find it.

## Implications

- `.github/workflows/ai-sdlc-gate.yml` aggregates CI + reviews + attestation into one required check.
- Adopters configure ONE protection rule on `main` (require `ai-sdlc/pr-ready`), not N.
- The internal structure of `pr-ready` can evolve without breaking adopters' branch protection.
- The rollup is the framework's commitment to operator simplicity at the cost of debugging complexity (a single failed rollup obscures which underlying check failed).
- `verify-attestation.yml` runs as a SEPARATE required status (per CLAUDE.md "Review attestations" — `ai-sdlc/attestation: success/failure` is "required status on `main` per AISDLC-193") — but the framework still treats it conceptually as part of the rollup.

## Dependencies and Conflicts

### Depends On
- GitHub's `alls-green` pattern working reliably (every underlying check must report success).
- Adopter branch-protection accepting the single-check model.

### Conflicts With
- Compliance environments that require N independent required checks for audit purposes.
- Teams that explicitly want fine-grained protection rules (e.g., "tests-must-pass" is a separate rule from "reviews-must-approve").

### Related Patterns
- Re-actors/alls-green rollup pattern.
- Aggregator-as-merge-gate pattern.
- Adopter-simplicity-via-consolidation pattern.

### Related Interceptions
- The single rollup is itself an attention-director: operators look at ONE check to assess merge readiness.
- The pre-push hook chain serves a related function locally (fail fast before pushing).

### Theory Linkage
Linked to the **quality theory** — quality is process-correct (all rollup constituents pass) rather than outcome-correct via independent validations. Linked to the **specification theory** — the rollup gate IS the merge specification, a single observable signal for the entire pipeline's contract.
