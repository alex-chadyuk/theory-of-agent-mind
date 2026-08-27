# Assumption: One Runnable Check Is the Quality Gate — "Lazy Code Without Its Check Is Unfinished"

## Metadata
- **Framework**: Ponytail
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 87-92
- **Quote**:
> Lazy code without its check is unfinished. Non-trivial logic (a branch, a loop, a parser, a money/security path) leaves ONE runnable check behind, the smallest thing that fails if the logic breaks: an `assert`-based `demo()`/`__main__` self-check or one small `test_*.py`. No frameworks, no fixtures, no per-function suites unless asked. Trivial one-liners need no test, YAGNI applies to tests too.

### Supporting Evidence
- **File**: benchmarks/results/2026-06-12-v4-hardening-vs-caveman.md, Lines 16-18 — the test reflex was added in v4 as "the #1 gap (was 1/4)"; without it, constrained arms shipped no check.
- **File**: benchmarks/behavior.yaml, Lines 38-40 — the "onecheck" behavior gate probes whether the agent leaves a runnable check; baseline expected to fail, ponytail to pass.
- **File**: skills/ponytail-review/SKILL.md, Lines 53-54 — "A single smoke test or `assert`-based self-check is the ponytail minimum, not bloat, never flag it for deletion."
- **File**: benchmarks/correctness.js (per framework report) — the benchmark *executes* generated code, proving "less code ≠ broken code."

## The Assumption

The framework assumes that *one* runnable check — the smallest thing that fails if the logic breaks — is both *necessary* and *sufficient* as a quality gate for non-trivial code. Necessary: code without its check is "unfinished," not done. Sufficient: no frameworks, fixtures, or per-function suites are needed unless asked. Quality assurance is reduced to a single, minimal, executable verification, and that single check is treated as the line between done and undone.

## Why This Is an Assumption

This is a strong, contestable position on what "tested enough" means. Conventional QA assumes test *coverage* (many tests across cases) is the quality measure; ponytail assumes *one* well-chosen smoke check is the right floor — more is YAGNI ("YAGNI applies to tests too"). The opposite assumption (comprehensive test suites are required) would make ponytail's "one check" negligent. Ponytail's bet, validated empirically (v4 shipped one check in all six arms without bloat, and 19/19 re-runs passed), is that a single failing-if-broken check catches the regressions that matter for everyday code, and that demanding more tests is the same over-building it fights elsewhere. The "non-trivial logic" gate (branch/loop/parser/money/security) assumes the agent can classify which code is non-trivial enough to warrant the check.

## Implications

- "Done" is operationalized: non-trivial logic ships with exactly one runnable check; trivial one-liners ship with none.
- The check is the *only* QA artifact required — no test framework, no fixtures, no coverage target.
- This check is carved out as never-cuttable (it is in the "When NOT to be lazy" set and guarded in review), making it the one piece of "extra" code the minimization never touches.
- The agent must judge "non-trivial" — a parser or money path gets a check, a one-liner doesn't — extending the YAGNI judgment to tests.

## Dependencies and Conflicts

### Depends On
- Agent can classify code as trivial vs non-trivial (extends the YAGNI-judgment assumption)
- Agent can write a minimal self-check that genuinely fails on breakage

### Conflicts With
- Coverage-driven QA assumptions (many tests, fixtures, suites)
- The over-correction fear: without this carve-out, minimization would drop the check (the v4 finding)

### Related Patterns
- The one-runnable-check / test-reflex pattern
- Carve-out list (the check is never-simplify-away)

### Related Interceptions
- "Lazy code without its check is unfinished" intercepts the over-correction that drops tests
- "never flag the minimal check as bloat" intercepts the review skill from cutting it

### Theory Linkage
- Defines the success theory's *correctness* axis: minimalism is only legitimate if it still passes a runnable check; "less code ≠ broken code" is proven by execution.
