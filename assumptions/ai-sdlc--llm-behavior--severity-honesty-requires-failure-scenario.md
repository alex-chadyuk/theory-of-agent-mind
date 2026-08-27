# Assumption: Reviewer Agents Inflate Severity Unless Forced to Describe a Failure

## Metadata
- **Framework**: AI-SDLC
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/agents/code-reviewer.md`
- **Lines**: 30-37
- **Quote**:
> ## Severity Classification
>
> - **critical**: Logic error causing data loss, security breach, or crash. You MUST describe the exact failure scenario.
> - **major**: Bug affecting correctness in common paths. Describe the specific scenario.
> - **minor**: Code quality issue that doesn't affect correctness
> - **suggestion**: Nice-to-have improvement
>
> **If you cannot describe a concrete failure scenario, it is NOT critical or major.**

### Supporting Evidence
- **File**: `.ai-sdlc/review-principles.md`, Principle 5 — Severity Honesty
> - **critical/major** MUST have a `failureScenario` in the evidence field
> - If you cannot construct a concrete exploit or failure, downgrade to minor/suggestion
> - "Theoretically possible" is not critical — describe the actual attack/failure

- **File**: `ai-sdlc-plugin/agents/security-reviewer.md`, Line 56
> **Only flag issues with a plausible attack vector. "Theoretically possible" is not sufficient — describe the attack.**

- Identical guidance in the Codex bridge template (`code-reviewer-codex.md` lines 78-84) and `review-policy.md`.

## The Assumption

The framework explicitly models a reviewer-agent failure mode: **severity inflation** — LLM reviewers will rate findings as `critical` or `major` more often than warranted, "theoretically possible" instead of "actually happens." The framework's countermeasure is a hard precondition: critical/major findings MUST carry a `failureScenario`. The implicit belief: a reviewer that has to *describe* the failure path will under-report severity when no path exists, while a reviewer rating severity by feel will over-report.

## Why This Is an Assumption

The alternative belief — "reviewers self-calibrate severity correctly given just a rubric" — was empirically rejected by the framework. The wording is precisely calibrated: "If you cannot describe a concrete failure scenario, it is NOT critical or major" — a contrapositive turned into a procedural rule. The same constraint appears in four places (code-reviewer.md, code-reviewer-codex.md, security-reviewer.md, review-principles.md), suggesting the framework saw this failure repeat across reviewer variants. Review Principle 5 names the failure mode bluntly: "Theoretically possible is not critical." The framework treats this as a *structural* failure of LLM severity judgement, not as a per-agent calibration issue.

## Implications

- Every reviewer agent's prompt explicitly requires a `failureScenario` for critical/major findings.
- The `review-principles.md` document (Principle 5, "Severity Honesty") is part of the autoContext-loaded skill so reviewers see it on session start.
- `review-policy.md` reinforces this with the Golden Rule "**When in doubt, approve with a suggestion — do not request changes**" — turning the severity-inflation default into an explicit reverse-default.
- The `failureScenario` requirement is a structural backstop: if the reviewer cannot articulate the failure path, the finding loses critical/major status by procedural rule, regardless of the reviewer's confidence in the assessment.
- Combined with `review-policy.md`'s "False positive costs more reviewer attention than a skipped real issue" — the framework consciously trades coverage for precision.

## Dependencies and Conflicts

### Depends On
- The reviewer LLM being able to *describe* failure scenarios when they exist (a capability claim).
- The reviewer LLM honouring the rubric's contrapositive ("no scenario → not critical").

### Conflicts With
- Frameworks that lean on reviewer agents to surface "anything suspicious" — those would consider AI-SDLC's threshold too strict.
- `bmad--llm-behavior--single-llm-opinions-converge` — the BMAD assumption pulls toward "diversify reviewers"; AI-SDLC also adds "constrain each reviewer's severity scale."

### Related Patterns
- Failure-scenario-as-evidence pattern (each finding must trace to a concrete failure).
- Reverse-default pattern ("when in doubt, approve" — explicit override of the LLM's reviewer tendency).
- Multi-source-repetition pattern (same rule in 4+ places).

### Related Interceptions
- Principle 5 "Severity Honesty" is a thought interception that redirects "this looks bad" reasoning into "describe the failure or downgrade."
- The Golden Rule "approve with a suggestion" intercepts the default-to-block reflex.

### Theory Linkage
Linked to the **error theory** — the framework explicitly models severity inflation as a psychological failure mode of LLM reviewers, mitigated by procedural constraint. Linked to the **quality theory**: the framework values precision over recall in reviews — a low false-positive rate is treated as more important than catching every theoretical issue.
