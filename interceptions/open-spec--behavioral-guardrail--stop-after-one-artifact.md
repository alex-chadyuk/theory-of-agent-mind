# Interception: STOP After Creating ONE Artifact (Single-Step Rate Limit)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Run-ahead drift — when the LLM, having created one artifact, continues into the next one without giving the user a beat to review, accumulating multiple artifact-writes in a single agent turn that the user cannot inspect incrementally
- **Delivery Mechanism**: prompt-text (uppercase STOP markers + numbered guardrails)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/continue-change.ts`
- **Lines**: 73, 110-119
- **Quote**:
> - Show what was created and what's now unlocked
> - STOP after creating ONE artifact

> **Guardrails**
> - Create ONE artifact per invocation
> - Always read dependency artifacts before creating a new one
> - Never skip artifacts or create out of order
> - If context is unclear, ask the user before creating
> - Verify the artifact file exists after writing before marking progress
> - Use the schema's artifact sequence, don't assume specific artifact names
> - **IMPORTANT**: `context` and `rules` are constraints for YOU, not content for the file
>   - Do NOT copy `<context>`, `<rules>`, `<project_context>` blocks into the artifact
>   - These guide what you write, but should never appear in the output

- **File**: `src/core/templates/workflows/continue-change.ts`
- **Lines**: 192, 229-238
- **Quote** (command body — same content):
> - Show what was created and what's now unlocked
> - STOP after creating ONE artifact

## The Interception

### Trigger
Always-on within `continue-change` skill invocations. Pattern-matched against the trajectory: agent finishes writing artifact N → status output shows artifact N+1 is now `ready` → agent's natural next action is to start artifact N+1 because momentum and dependency-graph progress reward "completing the chain."

### Redirect
The momentum-impulse is redirected to a *user-handoff*. After exactly one artifact:
1. Agent shows what was created.
2. Agent shows what is now unlocked (next ready artifact).
3. Agent stops and waits.
4. The user must invoke `continue-change` again (or another skill) to proceed.

This produces a per-artifact review beat: the user sees the proposal, can edit it, can change direction, can pause — without having to compete with the agent's run-ahead.

### Mechanism
Multi-layer guardrail:
1. *Step-level STOP marker* (line 73): the uppercase `STOP after creating ONE artifact` inside the procedural step list.
2. *Guardrail-section restatement* (line 111): `Create ONE artifact per invocation` as a separately listed rule.
3. *Companion sequencing rule* (line 113): `Never skip artifacts or create out of order` — prevents an evasion where the agent creates artifact N+2 instead of N+1.
4. *Verification requirement* (line 115): `Verify the artifact file exists after writing before marking progress` — slows the loop down by adding a post-write check.

Compare with `propose.ts` and `ff-change.ts`, which deliberately *do not* have a single-step STOP and instead loop until `applyRequires` is satisfied. The architectural choice — having two skills with similar bodies but opposite stopping rules — reveals that OpenSpec has *two distinct user-facing modes*: a slow careful mode (`continue`) and a fast forward-momentum mode (`ff`/`propose`). The STOP rule is what makes them distinct.

## Failure Mode Analysis

### What Goes Wrong Without This
Without the per-invocation STOP, `continue-change` collapses into `ff-change`. The agent:
1. Creates `proposal.md`.
2. Sees `specs` is now ready.
3. Creates `specs/<capability>/spec.md`.
4. Sees `design` is now ready.
5. Creates `design.md`.
6. Sees `tasks` is now ready.
7. Creates `tasks.md`.
8. Reports completion.

The user gets four artifacts in one agent turn, all built on the agent's interpretation of the proposal. If the proposal misread the user's intent, the misreading propagates downstream silently. The user's review burden is now four-document-review-at-once, which is psychologically harder than four-times-one-document-review.

The framework treats this as a failure mode worth dedicated skill design: `continue-change` exists *specifically* to provide the slow-careful path. Without the STOP, the slow path doesn't exist.

### How Common Is This Failure
Run-ahead is the natural failure mode for agentic LLMs in chained-task contexts. The reward signal "complete the goal" outweighs "wait for user review" unless the latter is explicit. The fact that OpenSpec ships two near-identical skills (`continue` vs `ff`) where the only consistent difference is the STOP rule indicates this failure was important enough to motivate skill bifurcation.

### Model Specificity
Stronger in models with strong planning/multi-step reasoning (Claude, GPT). These models pre-form the chain of needed artifacts and execute the chain when one element completes, which is exactly what the rule defeats.

## Layering

### Layer Depth
First-order interception against run-ahead drift. The companion `Never skip artifacts or create out of order` rule (line 113) is a near-meta layer: it catches an evasion where the agent honors STOP but fabricates the order to skip user-review-worthy steps.

### Related Interceptions
- `open-spec--behavioral-guardrail--stop-after-step-5-new-change` — same pattern in `new-change.ts` (STOP after showing first artifact's instructions)
- `open-spec--thought--auto-select-avoidance` — same handoff-to-user posture applied to selection
- `open-spec--priority-override--user-selection-authority` — broader user-authority pattern this rule operates within

### Guards Pattern
Guards the *incremental delivery* pattern (one beat per artifact). Without it, OpenSpec collapses to bulk-generation, losing the per-artifact review value.

### Based On Assumption
- Per-artifact review is qualitatively better than batched review
- LLMs cannot reliably self-pace; the pacing must be in the prompt
- The user wants control over each artifact's content, not just the final artifact set

## Effectiveness

### Evidence of Effectiveness
- The structural choice to ship `continue` and `ff` as separate skills with the same bodies and opposite stopping rules is calibration evidence: the framework felt strongly enough about the slow path to maintain near-duplication.
- The uppercase STOP in the step list and the guardrail restatement are two-layer redundancy.
- The `Never skip artifacts or create out of order` companion rule indicates the authors anticipated agents trying to cheat the STOP by selecting a different artifact to create instead.

### Potential Weaknesses
- The agent could "create one artifact" and then offer to create the next one in the same turn, technically complying while still pressuring forward momentum.
- A user who invokes `continue-change` and immediately re-invokes it via a follow-up message effectively bypasses the rule's pacing benefit; the rule depends on the user actually pausing.
- No structural enforcement: an agent could ignore STOP and create multiple artifacts; the rule is purely prompt-text.

### Comparable Approaches
- **BMAD**: `bmad--behavioral-guardrail--never-load-multiple-step-files.md` — same shape (load one, do one, stop). BMAD's version is more about context-window management; OpenSpec's is more about user-review pacing.
- **Spec Kit**: no comparable single-step rule; Spec Kit's flow is `/specify → /plan → /tasks → implement` and assumes user invocations between each.
- **Claude Code**: `claude-code--behavioral-guardrail--plan-mode-hard-lock.md` constrains the action set but not the iteration count; OpenSpec's STOP is iteration-counting in addition to action-shaping.
