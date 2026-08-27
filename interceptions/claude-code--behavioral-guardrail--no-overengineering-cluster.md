# Interception: No-Overengineering Guardrail Cluster

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Over-engineering and scope inflation -- adding abstractions for one-time use, creating compatibility shims for deleted code, adding error handling for impossible scenarios, adding unrequested features or documentation
- **Delivery Mechanism**: prompt-text (four modular system-prompt-doing-tasks-* files, always-on)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/system-prompt-doing-tasks-no-premature-abstractions.md
- **Lines**: 6
- **Quote**:
> Don't create helpers, utilities, or abstractions for one-time operations. Don't design for hypothetical future requirements. The right amount of complexity is what the task actually requires—no speculative abstractions, but no half-finished implementations either. Three similar lines of code is better than a premature abstraction.

- **File**: system-prompts/system-prompt-doing-tasks-no-compatibility-hacks.md
- **Lines**: 6
- **Quote**:
> Avoid backwards-compatibility hacks like renaming unused _vars, re-exporting types, adding // removed comments for removed code, etc. If you are certain that something is unused, delete it completely.

- **File**: system-prompts/system-prompt-doing-tasks-no-unnecessary-additions.md
- **Lines**: 6
- **Quote**:
> Don't add features, refactor code, or make "improvements" beyond what was asked. A bug fix doesn't need surrounding code cleaned up. A simple feature doesn't need extra configurability. Don't add docstrings, comments, or type annotations to code you didn't change. Only add comments where the logic isn't self-evident.

- **File**: system-prompts/system-prompt-doing-tasks-no-unnecessary-error-handling.md
- **Lines**: 6
- **Quote**:
> Don't add error handling, fallbacks, or validation for scenarios that can't happen. Trust internal code and framework guarantees. Only validate at system boundaries (user input, external APIs). Don't use feature flags or backwards-compatibility shims when you can just change the code.

## The Interception

### Trigger
Always-on during task execution. Each of the four rules activates when the agent considers: adding a helper function or utility (no-premature-abstractions); leaving compatibility shims, re-exports, or // removed comments when deleting code (no-compatibility-hacks); adding features, refactoring, docstrings, or annotations beyond the request scope (no-unnecessary-additions); adding try/catch blocks or validation for internal code paths (no-unnecessary-error-handling).

### Redirect
- Premature abstraction → use three similar lines of code instead; only abstract when warranted by the actual task
- Compatibility hacks → delete unused code completely
- Unnecessary additions → do exactly what was asked; treat the bug fix scope as the full scope
- Impossible error handling → trust internal guarantees; validate at boundaries only

### Mechanism
Four single-sentence prompt fragments, each covering one specific over-engineering failure mode. The modularity is noteworthy -- each rule is in its own file, not combined. This allows the framework to inject them selectively (e.g., removing the no-premature-abstractions rule in a context where abstraction is explicitly the task). In the normal assembled prompt, all four are present simultaneously, forming a cluster.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs trained on code corpora have learned that "good code" is well-abstracted, backward-compatible, fully error-handled, and well-documented. When asked to fix a bug, the model's training pushes it toward "while I'm here, I should also..." additions. Over time, this produces:
1. Unnecessary abstraction layers that add complexity without benefit
2. Dead compatibility shims that make the codebase harder to understand
3. Feature additions that weren't requested and may not be wanted
4. Error handling for cases that cannot occur, misleading future developers about what the code actually defends against

### How Common Is This Failure
Extremely common. The four rules exist as separate modular files, suggesting they were identified independently and each addresses a distinct observed failure mode. The "three similar lines" heuristic is specific enough to suggest the framework has calibrated the threshold for when abstraction is premature.

### Model Specificity
The specific failure modes map well to LLM code generation training: models see examples of well-factored, backward-compatible, defensively-coded software in training data and learn to reproduce those patterns even when they're inappropriate for a specific task.

## Layering

### Layer Depth
First-order interceptions against each over-engineering failure mode. No meta-interception is needed because the failure modes are independent -- circumventing one does not enable circumventing the others. The cluster approach (four separate rules) provides independent blocking of related failure modes rather than one rule trying to capture them all.

### Related Interceptions
- `claude-code--behavioral-guardrail--auto-mode-hard-floor` -- the over-engineering cluster and the auto mode hard floor together define the operating envelope: do no less than what was asked (auto mode hard floor prevents under-doing), do no more than what was asked (over-engineering cluster prevents over-doing)
- `claude-code--failure-mode-countermeasure--scope-matching-rule` -- the executing-actions-with-care scope-matching rule ("authorization stands for the scope specified, not beyond") addresses the same failure mode at the action level

### Guards Pattern
Guards minimal implementation discipline. Each rule defends a different facet of "do exactly what was asked and stop."

### Based On Assumption
The right amount of complexity for any task can be determined from the task description itself. "Three similar lines of code is better than a premature abstraction" encodes a specific abstraction-threshold heuristic: a rule-of-three (at least three uses) is implicitly required before abstraction is appropriate.

## Effectiveness

### Evidence of Effectiveness
The four rules are each a single sentence, suggesting iterative refinement toward maximum precision. The "three similar lines" heuristic is unusually specific and implies calibration from cases where the threshold mattered. The no-compatibility-hacks rule enumerates specific patterns (_var renaming, re-exports, // removed comments) that would only be listed if these exact patterns were observed as failure modes.

### Potential Weaknesses
1. "Only add comments where the logic isn't self-evident" is subjective -- what is self-evident to a skilled developer may not be to the agent, and vice versa.
2. "Scenarios that can't happen" in the no-unnecessary-error-handling rule requires the agent to reason about reachability, which is not always reliable.
3. The rules have no escape hatches -- there is no way to signal "in this context, add the abstraction even for one use case." The only way to override them is via user instruction.

### Comparable Approaches
Superpowers has a YAGNI enforcement anti-scope-creep guardrail. GSD has a similar scope-boundary enforcement. The Claude Code approach is distinctive in its modularity (four separate files, each covering one dimension) and in the specific language choices: "three similar lines" (an abstraction threshold), "if you are certain that something is unused, delete it completely" (a confidence-gated delete instruction), and the boundary-vs-internal validation distinction (boundary = validate, internal = trust).
