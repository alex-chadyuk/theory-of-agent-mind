# Interception: `requireTests` Validator Rule (Error-Severity)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: attention-director
- **Target Failure Mode**: Implementation without test coverage — agent ships source-file changes without adding or updating any test file; the work passes the developer's verify (because no test was added that could fail) but lacks regression coverage
- **Delivery Mechanism**: `validate-agent-output.ts` rule `require-tests` checking `filesChanged` for `.test.` or `.spec.` pattern, error-severity
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: orchestrator/src/validate-agent-output.ts
- **Lines**: 110-120
- **Quote**:
> // 4. Require tests
> if (ctx.constraints.requireTests) {
>   const hasTestFile = ctx.filesChanged.some((f) => /\.test\./.test(f) || /\.spec\./.test(f));
>   if (!hasTestFile) {
>     violations.push({
>       rule: 'require-tests',
>       message: 'No test file found in changed files. Add or update tests to cover your changes.',
>       severity: 'error',
>     });
>   }
> }

- **File**: .ai-sdlc/agent-role.yaml (line 20)
- **Quote**: `requireTests: true`

## The Interception

### Trigger
The validator runs after the developer subagent returns. If `requireTests: true` AND no file in `filesChanged` matches `.test.` or `.spec.`, a `require-tests` ERROR-severity violation is added.

### Redirect
Error-severity (vs the warning-severity max-files rule). The orchestrator decides whether to escalate based on severity; error means the run cannot proceed without operator intervention or developer respawn.

### Mechanism
Pure-function validator. Reads `agent-role.yaml`'s `requireTests` boolean. Checks `filesChanged` array. Error severity makes this stricter than the max-files warning.

## Failure Mode Analysis

### What Goes Wrong Without This
Agent implements feature, doesn't add tests. Verify passes (no new test to fail). Push fires the coverage gate, which fails (coverage drops below 80% due to new untested lines). Developer is respawned, adds tests in a second cycle. Wasted budget.

The `require-tests` validator catches the failure earlier — at the developer return boundary, before push.

### How Common Is This Failure
Common LLM "ship-the-feature" tendency. Coverage gate catches it later; this validator catches it earlier.

### Model Specificity
General.

## Layering

### Layer Depth
First-order validator rule with error-severity. Layered with:
- Coverage gate at pre-push (later structural backstop)
- Deferred-coverage-check on Stop (even earlier signal in some flows)
- The reviewer's test-quality finding (parallel signal)

### Related Interceptions
- `ai-sdlc--behavioral-guardrail--coverage-80-percent-pre-push-gate` — structural backstop
- `ai-sdlc--failure-mode-countermeasure--deferred-coverage-asyncrewake` — earlier signal
- `ai-sdlc--behavioral-guardrail--max-files-per-change-limit` — sibling validator rule

### Guards Pattern
Guards the test-first behavioral pattern at the validator boundary. Reinforces the framework's quality-theory process-correct commitment.

### Based On Assumption
Source changes without test changes are almost always under-tested. The naming heuristic (`.test.` / `.spec.`) is sufficient to detect.

## Effectiveness

### Evidence of Effectiveness
- Pure-function implementation (testable).
- Configurable via YAML.
- Error-severity vs warning gives the orchestrator the right escalation signal.

### Potential Weaknesses
- Naming-based heuristic — a test in a non-conventionally-named file would be missed.
- Doesn't check that the tests are *meaningful* — adding a trivial test passes the rule.
- The reviewer's test-quality assessment provides the secondary signal.

### Comparable Approaches
Standard pre-commit test-presence checks. AI-SDLC's distinction is the validator-level enforcement tied to the YAML constraint.

## Theory Linkage

Supports **quality-theory** in the process-correct direction. Reinforces the test-first commit-discipline at the validator boundary.
