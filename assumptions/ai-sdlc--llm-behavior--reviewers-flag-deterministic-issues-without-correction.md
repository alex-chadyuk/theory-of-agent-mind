# Assumption: Reviewers Flag Lint/Type/Format Issues Unless Explicitly Told Not To

## Metadata
- **Framework**: AI-SDLC
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `.ai-sdlc/review-principles.md`
- **Lines**: 12-16
- **Quote**:
> ## 2. Deterministic-First
>
> If a linter, type checker, test suite, or CI check can catch it, don't report it.
> CI is authoritative for: lint, format, types, test failures, coverage, schemas.
> See the CI Boundary table for the complete list.

### Supporting Evidence
- **File**: `.ai-sdlc/review-policy.md`, "CI Boundary" table
> | CI Check | What It Covers | Your Scope? |
> | ESLint (`pnpm lint`) | Lint violations, unused imports, naming | No |
> | Prettier (`pnpm format:check`) | Formatting, whitespace, semicolons | No |
> | TypeScript (`pnpm build`) | Type errors, missing types, generics | No |
> | Vitest (`pnpm test`) | Test failures, broken assertions | No |
> | Codecov (`codecov/patch`) | Line coverage on changed code (80% patch) | No |
> | Schema validation | YAML/JSON schema conformance | No |

- **File**: `ai-sdlc-plugin/agents/test-reviewer.md`, Line 28
> **Defer to codecov** for coverage percentages — do NOT guess or claim coverage numbers

## The Assumption

The framework explicitly assumes reviewer LLMs will, by default, surface issues that deterministic tooling (lint, types, formatter, coverage) catches better — re-noting "this variable is unused" or "this is missing a semicolon" — unless told not to. The countermeasure is the "Deterministic-First" principle plus a CI Boundary table that enumerates the categories of finding that reviewers must NOT report.

## Why This Is an Assumption

The framework explicitly identifies a tendency (reviewer agents duplicate CI's work) and gives it a structural fix. The alternative belief — "reviewers naturally defer to CI" — was empirically rejected. The table format (per-check rows) is a calibration: rather than a vague "use your judgement," the framework names every check the reviewer must defer to. The `test-reviewer`'s "Defer to codecov for coverage percentages — do NOT guess or claim coverage numbers" is even more explicit: it predicts the LLM will *hallucinate* coverage numbers if not told to defer.

## Implications

- Reviewer scope is *strictly* what CI cannot catch — logic errors, semantic test gaps, OWASP-class security flaws, design-coherence issues.
- The reviewer's value-add is repositioned from "thoroughness" to "complementarity with CI."
- The `.ai-sdlc/review-policy.md` document is `autoContext: true` (loaded on session start) for review agents, so the CI Boundary table is in scope without explicit Read.
- `test-reviewer.md` literally instructs the agent not to guess coverage numbers — a specific hallucination prediction.

## Dependencies and Conflicts

### Depends On
- CI being authoritative and reliable for the listed checks.
- The reviewer LLM honouring the "do not report" rule across the full CI Boundary table.

### Conflicts With
- Frameworks that consider any reviewer-surfaced finding additive (more findings = better review).
- The general "trust the reviewer's discretion" pattern in older agentic frameworks.

### Related Patterns
- Scope-as-complementarity pattern (reviewer scope = what CI cannot do, not what CI does).
- Anti-hallucination-by-name pattern ("do NOT guess or claim coverage numbers").

### Related Interceptions
- Principle 2 "Deterministic-First" is a thought-interception that redirects reviewer reasoning away from CI-overlapping concerns.
- The CI Boundary table is an attention-director — it focuses reviewer cognition on what's left after deterministic checks.

### Theory Linkage
Linked to the **error theory** — the framework's modelled failure is *cognitive duplication*: reviewer LLMs re-do work the deterministic layer already did, wasting attention and producing noise. Linked to the **quality theory**: quality is multi-layered (deterministic + LLM judgement) with strict role separation — overlapping reviewer scope dilutes both layers.
