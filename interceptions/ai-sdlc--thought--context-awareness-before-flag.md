# Interception: Context Awareness — Pattern May Be Intentional

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: thought
- **Target Failure Mode**: Out-of-context flagging — reviewer agent sees a pattern that looks wrong in isolation but is intentional or conventional in the codebase, generating a finding the developer agent then has to defend
- **Delivery Mechanism**: prompt-text (review-principles.md Principle 4 + Principle 7)
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/review-principles.md
- **Lines**: 30-34
- **Quote**:
> ## 4. Context Awareness
>
> Read the surrounding code and project conventions before flagging patterns.
> A pattern that looks wrong in isolation may be intentional in context.
> Check if the same pattern exists elsewhere in the codebase before flagging.

Pairs with:
- **File**: .ai-sdlc/review-principles.md (lines 47-52)
- **Quote**: "## 7. Scope Discipline — Do not flag: Issues deferred to a future phase (check PR description); Test patterns that differ from your expectation but exist (check all test files); Code the current PR did not change"

## The Interception

### Trigger
Reviewer detects an isolated code pattern that resembles a known anti-pattern (e.g., direct concatenation, missing null check, unusual naming). The trigger is the *isolation* of the judgment — making a verdict from one fragment without checking surroundings.

### Redirect
Three actions before flagging: (1) read the surrounding code, (2) read the project conventions (e.g., `CLAUDE.md`, related test files), (3) check whether the same pattern exists elsewhere in the codebase. If the pattern is conventional, suppress the finding.

### Mechanism
Inline principle in `review-principles.md`. Loaded by every reviewer agent on session-start via `get_review_policy` MCP tool and the SubagentStart hook's reference to the policy file.

## Failure Mode Analysis

### What Goes Wrong Without This
Reviewer flags `JSON.parse(input)` because "input is untrusted" without noticing that `input` was already validated three frames up. Or flags a custom error message format because it's "non-standard" without noticing every other error in the codebase uses the same format. Developer agent then either complies (regression) or argues (delay).

### How Common Is This Failure
The framework treats context-blind flagging as common enough to warrant Principle 4 of 7. Particularly common in reviewer agents that fan out to multiple files but can't easily cross-reference.

### Model Specificity
LLMs evaluate one input window at a time; without explicit "check surroundings" framing, they default to in-window judgment. Particularly acute for codex-bridge reviewers running in read-only sandboxes where lookup is cheap but the prompt doesn't direct it.

## Layering

### Layer Depth
First-order thought interception. Layered with:
- `review-policy.md` threat-model table that enumerates trusted vs untrusted sources (so the reviewer knows which patterns are conventional in this codebase)
- `review-exemplars.yaml` (20 labeled cases)
- The reviewer's tool grant (Read, Grep, Glob) explicitly supports cross-file lookup

### Related Interceptions
- `ai-sdlc--thought--evidence-first-no-trace-no-flag` — the trace partner principle
- `ai-sdlc--thought--theoretically-possible-not-critical` — the severity partner
- `ai-sdlc--attention-director--review-policy-trust-boundary-table` — the explicit trusted/untrusted source list

### Guards Pattern
Guards the multi-perspective review pattern from generating context-blind noise. Reinforces read-before-write (and read-before-flag) at the review surface.

### Based On Assumption
Reviewers operate on partial context; without explicit "read surroundings" framing they will judge from the snippet alone. The fix is to redirect attention to the cross-reference step.

## Effectiveness

### Evidence of Effectiveness
- Principle 4 of 7 (mid-list, but bundled with the related principles).
- Reinforced by the explicit Trust Boundaries principle (Principle 3) which names sources that are conventionally trusted (`.ai-sdlc/*.yaml`, `CLAUDE_PROJECT_DIR`).
- The `review-exemplars.yaml` corpus provides borderline cases where the right call required context.

### Potential Weaknesses
- "Read the surrounding code" is unbounded; the reviewer must decide when to stop.
- Codex bridge reviewers operating on a pre-extracted diff may not have easy access to surrounding code.
- A reviewer that does check context and still flags has no automated check that the context was *correctly* interpreted.

### Comparable Approaches
Spec Kit and OpenSpec lack analogous review-surface interceptions because their review surfaces are lighter. Superpowers has "verify before claim" at the developer surface; AI-SDLC extends the same idea to the reviewer surface.

## Theory Linkage

Anchors AI-SDLC's **quality-theory** toward outcome-correct: a finding is correct only if it stands up to the project's conventions, not in isolation. Also supports **error-theory** position that reviewer failures include *context truncation* — judging without cross-reference is architecturally bounded, requiring explicit "look further" framing.
