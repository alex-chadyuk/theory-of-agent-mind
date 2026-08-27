# Pattern: Docs-Only Pipeline Short-Circuit

## Metadata
- **Framework**: AI-SDLC
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `.github/workflows/ai-sdlc-review.yml`
- **Lines**: 13-29
- **Quote**:
> # AISDLC-131: docs-only PRs (RFC drafts, backlog edits, READMEs) skip the
> # 3-reviewer subagent fan-out — those iterations don't need code review and
> # were burning ~3 reviewer-agent invocations per push (verified: 8 review
> # runs in ~1 hour on a single design-session PR = ~24 wasted invocations).
> # `paths-ignore` only skips the workflow when ALL changed files match, so
> # mixed PRs (docs + code) still trigger normally. To force a review on a
> # docs-only PR (e.g. external contributor scrutiny), use:
> #   gh workflow run ai-sdlc-review.yml --ref <branch>
> ...
> paths-ignore:
>   - 'spec/rfcs/**'
>   - 'docs/**'
>   - 'backlog/tasks/**'
>   - 'backlog/completed/**'
>   - '*.md'

### Additional Occurrences

**`.github/workflows/verify-attestation.yml` lines 22-26, 81-92** — Docs-only short-circuit on `merge_group` events (where `paths-ignore` doesn't apply). The workflow detects docs-only inline via `scripts/is-docs-only-changeset.mjs` and posts `ai-sdlc/attestation: success` directly without invoking the verifier.

**`.github/workflows/ai-sdlc-gate.yml` lines 56-89, 109-117** — `detect` job emits `docs_only: true/false`; `build-test`, `coverage`, and `integration` jobs all gate on `if: needs.detect.outputs.docs_only != 'true'`. Cost saving stated explicitly: "Per the AISDLC-140 design, `re-actors/alls-green` treats `skipped` as success — so docs-only PRs naturally pass the aggregator without paying ~5min × 2 node versions of compute."

**`CLAUDE.md` Review attestations section**:
> Docs-only PRs (`spec/rfcs/**`, `docs/**`, `backlog/{tasks,completed}/**`, root `*.md`) bypass the full review+attestation pipeline: `paths-ignore` skips `ai-sdlc-review.yml` and `verify-attestation.yml` on `pull_request` events; on `merge_group` events (where `paths-ignore` does not apply), both workflows detect docs-only changesets inline via `scripts/is-docs-only-changeset.mjs` (AISDLC-206) and short-circuit with `success` statuses directly (AISDLC-214).

**`.husky/pre-push` docs-only auto-approve** — `scripts/check-attestation-sign.sh` AISDLC-215: "when the verdict file is missing AND `scripts/is-docs-only-changeset.mjs` reports the changeset is docs-only, the hook synthesizes a transient auto-approved verdicts file (3 reviewer entries, gitignored) and proceeds to sign — no manual step required."

## Pattern Description

AI-SDLC formally treats docs-only changesets as a lower-rigor track that bypasses the full review-and-attestation pipeline. The short-circuit operates at four distinct layers:

1. **`paths-ignore` on `pull_request`** — the GitHub-native skip mechanism on `ai-sdlc-review.yml` and `verify-attestation.yml` (for the workflows where `paths-ignore` is honored)
2. **Inline detection on `merge_group`** — `scripts/is-docs-only-changeset.mjs` invoked from the workflow body when `paths-ignore` doesn't apply, posting `success` directly without running the underlying check
3. **CI rollup gate** — `ai-sdlc-gate.yml`'s `detect` job emits `docs_only`; the expensive jobs (build-test matrix × 2 node versions, coverage, integration) all skip when true; `re-actors/alls-green` treats skipped jobs as passing
4. **Pre-push attestation auto-approve** — `check-attestation-sign.sh` synthesises a transient `verdicts/<task-id>.json` file with 3 auto-approved reviewer entries when the changeset is docs-only, so the operator never has to manually run reviewers on docs-only work

The boundary is path-based: `spec/rfcs/**`, `docs/**`, `backlog/tasks/**`, `backlog/completed/**`, and root `*.md` are docs; everything else is code. A mixed PR (any one code file + any number of docs files) drops back to the full-rigor track.

The framework states the rationale numerically: "those iterations don't need code review and were burning ~3 reviewer-agent invocations per push (verified: 8 review runs in ~1 hour on a single design-session PR = ~24 wasted invocations)" and "docs-only PRs naturally pass the aggregator without paying ~5min × 2 node versions of compute."

## Underlying Theory

The framework's implicit claim: **the quality risk of unreviewed docs is structurally lower than the quality risk of unreviewed code**. A docs PR cannot introduce a runtime bug, a security vulnerability, or a coverage regression — its failure mode is "the prose is wrong" or "the markdown is malformed," neither of which is what the three-reviewer fan-out is calibrated to catch. Running the full review-and-attestation pipeline on docs would spend reviewer-agent invocations on a class of work where they have near-zero signal.

The cost being spent: implementation complexity (a docs-only detector script, four enforcement layers, mixed-PR fall-through logic, paths-ignore vs. merge_group asymmetry that required a separate fix in AISDLC-214). The cost being saved: per-PR review-agent invocations (~$0.03-0.15 in reviewer model costs at quoted rates × 3 reviewers per push), CI compute (~5min × 2 node versions × N jobs per push), and operator wait time (no waiting for reviewers to complete before merge). The risk being taken: a docs PR could theoretically introduce a real bug (e.g., a code example in a markdown file that's executed by some downstream tooling); the framework hedges by keeping `lint` and `format:check` always-on even for docs PRs.

## Mechanism

### Structure
1. PR opens or push happens
2. GitHub evaluates `paths-ignore` on `pull_request` events → workflow skipped entirely for pure-docs PRs (for the workflows where this is safe)
3. On `merge_group` events (paths-ignore doesn't apply), the workflow body invokes `is-docs-only-changeset.mjs` and short-circuits with `success` if docs-only
4. The CI rollup gate's `detect` job emits a single boolean output; downstream jobs use `if: needs.detect.outputs.docs_only != 'true'` to skip
5. The pre-push hook synthesises an auto-approved verdict for docs-only changesets so the attestation envelope can be signed without a reviewer run

### Enforcement
- The path globs are the same across all four enforcement layers (`spec/rfcs/**`, `docs/**`, `backlog/{tasks,completed}/**`, `*.md`)
- `predicate-quantifier: every` on the `dorny/paths-filter` step ensures `docs_only` is true only when **every** changed file matches at least one docs glob — a mixed PR (one docs + one code file) is correctly classified as code
- The same `is-docs-only-changeset.mjs` script is invoked from multiple layers, so the boundary is single-source-of-truth

### Variations
- **`pull_request` events**: `paths-ignore` (cheap GitHub-native skip)
- **`merge_group` events**: inline script invocation + `success` status post (necessary because `paths-ignore` doesn't apply)
- **Pre-push**: auto-approved verdict synthesis with 3 transient reviewer entries (gitignored, written to `.ai-sdlc/verdicts/<task-id>.json`)
- **Override**: `gh workflow run ai-sdlc-review.yml --ref <branch>` lets the operator force a docs-PR through the full pipeline (e.g., for an external-contributor doc PR that warrants scrutiny)

## Cross-References

### Relies On Assumptions
- Docs cannot introduce runtime correctness defects (the three reviewers have nothing to find)
- Docs cannot regress coverage (the coverage script has no source files to evaluate)
- Mixed PRs are rare enough that falling back to full rigor on them is acceptable
- The path globs reliably distinguish docs from code

### Protected By Interceptions
- `predicate-quantifier: every` prevents mixed PRs from accidentally being classified as docs-only
- Lint and format:check still run on docs-only PRs (catches broken markdown frontmatter, prettier drift in JSON examples)
- The auto-approved verdict is *transient* (gitignored) — it never lands in main as a permanent artifact

### Composes With Patterns
- `ai-sdlc--economic--single-rollup-gate-cognitive-load` (the rollup gate is the surface that consumes the `docs_only` signal)
- `ai-sdlc--economic--contenthashv4-ignore-files-defending-re-sign-loops` (similar asymmetric-rigor instinct applied to attestation hashing)

### Instances Across Frameworks
- **OpenSpec**: similar instinct — different rigor for different artifact types (specs vs. code).
- **Spec Kit**: testing-as-optional-cost — similar but more configurable.
- **Most other frameworks**: uniform rigor for all PRs; AI-SDLC is distinctive in formalising the docs-only track at four enforcement layers.

### Theory Linkage
This pattern serves the framework's **quality-theory** by making the quality target *task-shaped*: code gets process-correct + outcome-correct rigor (three reviewers + DSSE attestation); docs get the lightweight track (lint + format only). The framework's implicit position is that quality is a function of the artifact type, not a uniform standard applied across all changes.

## Economic Attributes
- **Cost Tier**: low (the short-circuit explicitly avoids the high-rigor track for the work that doesn't need it)
- **When to Skip**: Cannot skip — the short-circuit IS the cost-saving mechanism. Operator can force the full pipeline via `gh workflow run` for cases warranting external-contributor scrutiny.
- **Tradeoff**: Gained — ~$0.03-0.15 per docs PR in reviewer costs avoided; ~10+ minutes of CI compute per push avoided; operator latency reduced (no waiting for reviewers); the 24-wasted-invocations-per-design-session number explicitly recovered. Sacrificed — implementation complexity (four enforcement layers, mixed-PR fall-through, merge_group asymmetry handling); a docs-only PR that accidentally includes runnable code in an example block could ship a bug; reviewer agents lose the (small) opportunity to flag prose issues. Risked — the path globs may grow over time and become hard to maintain; mixed-PR classification edge cases.
