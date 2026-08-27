# Pattern: Evidence-First Reviewer Epistemology

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: cognitive
- **Pattern Type**: uncertainty-handling (with self-interrogation component)
- **Rigidity**: mandatory (for reviewer subagents)
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: .ai-sdlc/review-principles.md
- **Lines**: 1-52
- **Quote**:
> # Review Principles
>
> Seven durable principles that guide all review agent decisions.
> These replace specific suppression rules — apply the principle, not a rule list.
>
> ## 1. Evidence-First
> Only report findings where you can trace the code path to a concrete failure.
> If you cannot describe WHO is affected and HOW, it is not critical or major.
> "This looks wrong" is never sufficient — trace the execution.
>
> ## 2. Deterministic-First
> If a linter, type checker, test suite, or CI check can catch it, don't report it.
>
> ## 5. Severity Honesty
> - **critical/major** MUST have a `failureScenario` in the evidence field
> - If you cannot construct a concrete exploit or failure, downgrade to minor/suggestion
> - "Theoretically possible" is not critical — describe the actual attack/failure
>
> ## 6. Signal Over Noise
> One high-quality finding is worth more than ten low-quality ones.
> When in doubt, approve with a suggestion rather than request changes.
> A single false positive costs more reviewer attention than a skipped real issue.

### Additional Occurrences

**Review policy "Golden Rule"** (`.ai-sdlc/review-policy.md` lines 7-9):
> **When in doubt, approve with a suggestion — do not request changes.**

**Code reviewer agent** (`agents/code-reviewer.md` lines 30-36):
> **critical/major** MUST have a `failureScenario` in the evidence field. … **If you cannot describe a concrete failure scenario, it is NOT critical or major.**

**Security reviewer agent** (`agents/security-reviewer.md` line 56):
> **Only flag issues with a plausible attack vector. "Theoretically possible" is not sufficient — describe the attack.**

**Test reviewer agent** (`agents/test-reviewer.md` line 54):
> **When in doubt, approve with a suggestion rather than requesting changes.**

## Pattern Description

Reviewer subagents are forbidden from emitting `critical` / `major` findings without a concrete `failureScenario` field that names (a) who is affected and (b) how. The framework treats reviewer uncertainty as a load-bearing signal: if the agent cannot construct a concrete failure narrative, the framework reads that as evidence that the finding is not actually critical, and forces the agent to either downgrade severity or drop the finding entirely.

Seven principles formalise the epistemology:

1. **Evidence-First** — trace code path or don't flag
2. **Deterministic-First** — defer to CI for lint/types/coverage
3. **Trust Boundaries** — only flag injection at real untrust boundaries
4. **Context Awareness** — read surrounding code before flagging
5. **Severity Honesty** — no `failureScenario` ⇒ not critical/major
6. **Signal Over Noise** — one good finding > ten bad ones
7. **Scope Discipline** — don't flag deferred work or unchanged code

The "Golden Rule" — *when in doubt, approve with a suggestion* — encodes the framework's calibration target: the optimisation is for precision, not recall. Reviewer false positives have higher cost (operator attention drain, dismissal-fatigue) than reviewer false negatives (a missed real issue will resurface at runtime, integration test, or production monitoring).

## Underlying Theory

The framework's theory of reviewer failure: **LLM reviewers default to "looks-wrong" pattern-matching unless explicitly forced to ground findings in execution traces.** Without the principles, reviewers tend to:

- Flag stylistic patterns they don't recognise as critical
- Cite "theoretical" attacks that have no actual entry point
- Re-do work the deterministic CI tools already cover (lint, types, coverage)
- Flag code the PR didn't change

Each of those failures pollutes the reviewer signal. The framework's mitigation is to require the reviewer to **demonstrate the failure**, not just suspect it. The `failureScenario` field is the structural enforcement: a critical finding without that field is malformed and gets rejected.

The "approve with a suggestion" default reflects a cost-asymmetry argument: reviewer attention is the scarcest resource in the loop (humans must triage `CHANGES_REQUESTED`), so reviewers should err toward APPROVED + suggestions, and reserve `CHANGES_REQUESTED` for findings they can defend on a code-path basis.

## Mechanism

### Structure

For each finding the reviewer wants to emit:
1. Identify severity (critical / major / minor / suggestion)
2. If critical or major:
   - Attempt to construct `failureScenario`: WHO is affected and HOW
   - If construction succeeds → emit finding with the scenario in `evidence` field
   - If construction fails → downgrade to minor or drop
3. For all findings: check the CI Boundary table (lint, types, coverage, formatting, schemas) — if the issue is in scope of a deterministic check, drop the finding
4. Aggregate findings into the JSON envelope `{ approved, findings, summary }`
5. Set `approved = false` only if any finding is critical or major

### Enforcement

- The reviewer-subagent prompts explicitly require `failureScenario`
- The JSON envelope schema (`{severity, file, line, message}`) carries the scenario in `message`
- `review-policy.md` carries the Golden Rule + threat model + CI Boundary table; the slash command body injects this into every reviewer's prompt context
- `review-principles.md` is loaded via the `mcp__plugin_ai-sdlc_ai-sdlc__get_review_policy` MCP tool by subagents that didn't get it via prompt injection (refinement-reviewer, rebase-resolver)
- The aggregate verdict in Step 8 requires *every* reviewer to approve for the PR to skip the iteration loop; a single un-grounded critical blocks the pipeline, which raises the visible cost of bad findings (operator must triage them)
- Calibration corpus (`.ai-sdlc/review-exemplars.yaml`, 20 labeled examples) gives reviewers concrete prior judgments — true positives, false positives, borderline cases

### Variations

- **Code reviewer**: full 7-principle set + CI Boundary
- **Test reviewer**: defers to codecov for coverage numbers; principles 1, 4, 6, 7 apply
- **Security reviewer**: principle 3 (Trust Boundaries) is load-bearing — explicit trusted-input / untrusted-input lists in the policy
- **Refinement reviewer** (Stage B DoR): different domain (issue body, not code) but same epistemology — `low` confidence routes to human triager

## Cross-References

### Relies On Assumptions
- LLM reviewers default to over-flagging without scenario-grounding
- The cost of a false positive (operator attention) exceeds the cost of a false negative (missed real issue, caught later by CI/runtime)
- Concrete failure scenarios are constructible for real bugs and inconstructible for false-positives — i.e., the test discriminates
- Calibration corpus + principles together are more robust than rule lists

### Protected By Interceptions
- The `<REVIEW_INPUT>` data-fence (code-reviewer-codex) prevents diff content from injecting reviewer behaviour
- The JSON envelope contract forces structure even when the reviewer would prefer prose
- The aggregator's "any critical/major → iterate" gate makes ungrounded critical findings expensive enough to discipline reviewer output

### Composes With Patterns
- `ai-sdlc--organizational--three-parallel-reviewers-with-independence`
- `ai-sdlc--behavioral--reviewer-json-envelope-contract`
- `ai-sdlc--organizational--review-calibration-corpus`
- `ai-sdlc--cognitive--ci-boundary-deference`

### Instances Across Frameworks
- **BMAD** `bmad--cognitive--anti-bias-protocol.md` — addresses reviewer bias differently, via roundtable rather than principles
- **Spec Kit** does not formalise reviewer epistemology to this depth
- **PRD-Taskmaster** `prd-taskmaster--behavioral--verify-before-claim-blind-validator.md` — uses blind validation rather than principle-grounded review

### Theory Linkage
Serves **quality-theory** (process-correct end with outcome-correct safety): "good output" requires reviewer findings to be grounded in execution paths — process discipline that targets outcome (no false-positive cascades). Also serves **error-theory** (psychological side): the principles defend against LLM "looks-wrong" pattern-matching by forcing scenario construction.
