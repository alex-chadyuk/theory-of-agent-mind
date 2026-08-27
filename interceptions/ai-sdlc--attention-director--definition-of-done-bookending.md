# Interception: "Definition of Done — Read This FIRST and Last"

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: attention-director
- **Target Failure Mode**: Attention decay across long prompts — the developer agent reads the prompt top-to-bottom, by the time it reaches the workflow steps the Definition of Done has been forgotten, so completion criteria are evaluated against the more-recent (and incomplete) workflow section
- **Delivery Mechanism**: Explicit "read FIRST and last" bookending in developer.md
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 25-34
- **Quote**:
> ## Definition of Done — read this FIRST and last
>
> A task is NOT done until you have:
>
> 1. Committed the work
> 2. **Rebased onto `origin/main`** ...
> 3. **Pushed the branch to `origin`** ...
> 4. **Opened a pull request as DRAFT** ...
>
> > **Hard rule: you MUST rebase, push, and open the PR. Returning without rebasing, without pushing, or without opening the PR is INCORRECT.** It is not "the orchestrator's job" — it is YOUR job.

Reinforced at:
- **File**: ai-sdlc-plugin/agents/developer.md (lines 197-203)
- **Quote**:
> ### Required fields
> `prUrl` is **REQUIRED** for any successful run. ...
> > **If you returned without `prUrl`, you have failed the task.** Re-read the Definition of Done section at the top of this prompt and execute the push + `gh pr create` you skipped. ...

## The Interception

### Trigger
The agent's evaluation of "am I done?" Trigger fires whenever the agent considers whether to terminate.

### Redirect
Re-read the Definition of Done section at the top. The placement (FIRST in the prompt) primes the agent at start; the explicit "read this … last" instruction at the bottom of the prompt brings it back to mind at the natural termination point.

### Mechanism
Bookending pattern: the same content is referenced at the start (primacy) and at the end (recency). The bottom reference is structural: when the agent reaches the "Required fields" section and considers returning, the prompt explicitly directs it back to the top.

## Failure Mode Analysis

### What Goes Wrong Without This
Long prompt (200+ lines), agent reads sequentially, completes the workflow section's steps, evaluates "am I done?" against the immediate-prior context (which is verification + commit), returns. Definition of Done is forgotten — even though it was at the top, the recency effect dominates.

### How Common Is This Failure
The framework's own admission ("the exact failure mode this prompt was rewritten to eliminate") suggests this was common pre-rewrite.

### Model Specificity
General LLM context-attention curve favors recency. Models with longer attention spans (Opus, large-context Gemini) less affected, but the bookending still helps.

## Layering

### Layer Depth
First-order attention-director with primacy + recency pattern. Layered with:
- `ai-sdlc--thought--my-role-ends-at-commit` — paired thought interception
- `ai-sdlc--failure-mode-countermeasure--json-envelope-contract` — structural backstop

### Related Interceptions
- `ai-sdlc--thought--my-role-ends-at-commit`
- `ai-sdlc--thought--prurl-set-equals-success`
- The CORRECT/WRONG exemplar pattern in the same file

### Guards Pattern
Guards the goal-reasoning pattern: success is defined by the goal state (PR open), not by step completion (commit landed).

### Based On Assumption
Attention is uneven across a long prompt; placement matters. Bookending the most critical content addresses both primacy and recency.

## Effectiveness

### Evidence of Effectiveness
- The prompt explicitly states the rewrite purpose ("the exact failure mode this prompt was rewritten to eliminate").
- Reinforced at three locations: top of prompt (FIRST), workflow Step 4-bridge (transition), Required fields section (RECENCY at the bottom).
- Paired with exemplar blocks (CORRECT/WRONG) for contrastive priming.

### Potential Weaknesses
- Doesn't structurally enforce — relies on the agent obeying the "read this last" instruction.
- The middle of the prompt (workflow steps) can still dominate if the agent is operating under tight context.

### Comparable Approaches
Standard primacy/recency prompt-engineering. AI-SDLC's distinction is the *explicit* instruction to "read this FIRST and last" rather than relying on placement alone — making the bookending intentional rather than ambient.

## Theory Linkage

Supports **error-theory** in the architectural direction: attention decay is treated as a structural model property, addressed by placement-engineering rather than persuasion. Demonstrates the framework's compliance-theory mix: prompt-layer interception backed by structural backstop (JSON contract).
