# Assumption: 80% Coverage Is the Right Floor for Merge Readiness

## Metadata
- **Framework**: AI-SDLC
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/CLAUDE.md`, "Hooks" section
- **Quote**:
> 1. **`scripts/check-coverage.sh`** — 80% lines coverage threshold per package. Skip: `AI_SDLC_SKIP_COVERAGE_GATE=1`.

### Supporting Evidence
- **File**: framework report — Husky pre-push chain
> `scripts/check-coverage.sh` | 80% lines/functions/statements + 70% branches threshold per package; skip via `AI_SDLC_SKIP_COVERAGE_GATE=1`.

- **File**: `ai-sdlc-plugin/skills/ai-sdlc-governance/SKILL.md`, "Pre-Commit Checklist"
> Coverage thresholds enforced (80% lines/functions/statements, 70% branches)

## The Assumption

AI-SDLC pins 80% lines/functions/statements + 70% branches as the canonical coverage threshold for merge readiness. The threshold is enforced as part of the load-bearing pre-push chain, before attestation signing. The framework treats this specific number as universally appropriate — it does not adjust per-package, per-language, or per-domain.

## Why This Is an Assumption

The 80% threshold is a widely-used industry convention but its empirical grounding is thin — there is no canonical research that says "80% is correct for AI-driven development." AI-SDLC adopts the convention without justification. The threshold is *higher* in some places (`agent-role.yaml` `requireTests: true` adds a hard rule that every change must include test files) and *lower* in branch coverage (70% vs. 80% for lines). The asymmetry (lines/functions/statements at 80% but branches at 70%) is implicit calibration — the framework knows branch coverage is harder to hit, accepts a lower bar there. This is `strong-default` because an env var (`AI_SDLC_SKIP_COVERAGE_GATE=1`) exists to bypass it, but the bypass is operator-only (and `agent-role.yaml` blocks the env var being set by an agent's bash call).

## Implications

- Every workspace package must meet 80% coverage or the push fails — no per-package opt-out.
- `requireTests: true` in `agent-role.yaml` enforces that every change includes test files (separate from coverage threshold).
- `validateAgentOutput()` includes a `require-tests` rule that errors when `filesChanged` doesn't include any `.test.` or `.spec.` paths.
- The skip variable (`AI_SDLC_SKIP_COVERAGE_GATE=1`) exists as an escape hatch but is treated as exceptional.
- The threshold is repeated in operator docs (`SKILL.md`, `CLAUDE.md`) so adopters internalise it.

## Dependencies and Conflicts

### Depends On
- The Vitest coverage provider being correctly configured (`session-start.js` warns when it's missing).
- 80% being a meaningful threshold for the kinds of code AI-SDLC produces — an unverified empirical claim.

### Conflicts With
- Codebases where 80% is unrealistic (heavy IO, sparse pure-function surface, legacy code).
- Frameworks that prefer "mutation testing" or differential coverage over global line thresholds.

### Related Patterns
- Hardcoded-threshold-as-default pattern.
- Asymmetric line-vs-branch coverage thresholds (80% / 70%).
- Pre-push enforcement of coverage as the canonical gate.

### Related Interceptions
- `check-coverage.sh` is the deterministic interception against under-tested code.
- `session-start.js` detects missing coverage provider and warns — defending against silent under-collection.
- `deferred-coverage-check.js` is a Stop hook that runs coverage at session end with `asyncRewake` (exit 2) to wake the model if under-threshold.

### Theory Linkage
Linked to the **quality theory** — quality is process-correct, measurable, and threshold-defined. Linked to the **economic theory** (cost-quality-tradeoff): 80% is the framework's pinned point on the cost / quality curve for coverage — not optimal everywhere, but operationalisable.
