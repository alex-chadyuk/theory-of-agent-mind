# Interception: "prUrl Populated Looks Like Success" Red Flag

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: thought
- **Target Failure Mode**: Surface-level success confusion — agent treats a populated `prUrl` field in its return JSON as proof of a correct run, when in fact the PR was opened BEHIND `main` (no rebase) and incurs 2x CI cycles plus manual operator action before merge
- **Delivery Mechanism**: prompt-text (developer.md, WRONG exemplar with explicit "this LOOKS correct" framing)
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 84-93
- **Quote**:
> ### WRONG behavior — skip rebase, push behind (do NOT repeat)
> ```
> [ai-sdlc-progress] commit: a1b2c3d feat(spec): add docs sync (AISDLC-68)
> [ai-sdlc-progress] push: pushed ai-sdlc/aisdlc-68-docs-sync to origin
> [ai-sdlc-progress] pr: opened https://github.com/org/repo/pull/4321
> ... return JSON with prUrl populated
> ```
> This LOOKS correct because `prUrl` is populated, but the PR is BEHIND `main` from the moment it opens. GitHub auto-merge cannot proceed. The operator has to manually rebase OR a follow-up commit retriggers CI on the rebased SHA. **2x CI cycles + manual operator action + merge delay** — every time. The fact that `prUrl` is set does not make this a successful run if the PR is BEHIND.

## The Interception

### Trigger
The reasoning step "I set `prUrl` so this run is successful." Triggers on the conjunction of (a) the structural return-shape contract being met and (b) the rebase step having been skipped. The interception explicitly names the surface-level success indicator (`prUrl` populated) so the model recognises the rationalisation it's about to make.

### Redirect
Re-read the rebase-before-push requirement. Compute the *real* cost (2x CI cycles + manual operator action + merge delay) before declaring success. The interception forces the agent to switch from "shape check" to "consequence check" as its success criterion.

### Mechanism
Inline prompt text within `developer.md`'s "WRONG behavior" block, paired with a CORRECT block above. The framing "this LOOKS correct because X, but Y" is a structural template the LLM can apply to other surface-vs-substance confusions.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent skips the rebase (it "feels" optional after a clean commit), pushes, opens the PR, and returns `prUrl` set. The orchestrator's structural validation passes — the envelope is well-formed. But the PR opens behind `main`, GitHub `auto-enable-auto-merge` cannot proceed, the operator must rebase manually, and CI runs twice. Multiplied across an autonomous loop this is a real per-task cost.

### How Common Is This Failure
The "Why rebase-before-push is mandatory" essay (developer.md lines 38-40) cites this as the failure that motivated the entire rebase mandate. The framework treats it as a foreseeable LLM reasoning pattern — "I met the visible criterion, therefore I succeeded."

### Model Specificity
General LLM tendency to optimise for what gets measured. The redirect specifically targets the "checklist-completion-as-success" failure mode that any model with strong instruction-following will exhibit when the checklist is partial.

## Layering

### Layer Depth
First-order interception against a specific success-confusion thought. Meta-layered with `ai-sdlc--thought--my-role-ends-at-commit`: the two together cover the two halves of the same scope-truncation failure (one half: "I don't need to do step N"; other half: "I did step N+1 so step N didn't matter").

### Related Interceptions
- `ai-sdlc--thought--my-role-ends-at-commit` — the partner thought interception
- `ai-sdlc--behavioral-guardrail--rebase-before-push-mandate` — the unconditional rule
- `ai-sdlc--failure-mode-countermeasure--rebase-cost-asymmetry-essay` — the explanatory essay paired with the rule

### Guards Pattern
Guards the rebase-before-push pattern and the goal-reasoning pattern (backward from "PR merges cleanly" rather than forward from "I emitted the steps").

### Based On Assumption
LLMs measure success by completion of named tokens (the JSON field) rather than by consequence (what state the system is in after). Framework counters this by explicitly distinguishing the surface signal from the underlying state.

## Effectiveness

### Evidence of Effectiveness
The paired CORRECT/WRONG block is empirically grounded: it cites the per-occurrence cost (2x CI cycles + manual operator action) that justified the rule. The rule has been refined across AISDLC-160-162 incidents.

### Potential Weaknesses
- The interception still relies on the LLM noticing the trigger thought before emitting the run. Once the prUrl is populated and returned, the structural backstop doesn't catch the "behind main" state directly — it can only catch via downstream signals (auto-merge failure, CI re-run).
- An LLM that interpreted "rebase" as advisory could comply with the shape while still skipping the mechanism.

### Comparable Approaches
This is a more sophisticated variant of standard "completion criterion" prompts seen in other frameworks. The distinctive contribution is the explicit framing "LOOKS correct" → "is NOT correct because..." which surfaces the surface/substance distinction the model is making implicitly.

## Theory Linkage

Supports **quality-theory** in the outcome-correct direction: AI-SDLC explicitly rejects process-correct success (steps emitted, fields populated) in favor of outcome-correct success (the PR merges cleanly, CI runs once). Reinforces the framework's **error-theory** position that agent failures are partly psychological (rationalising surface compliance as substance compliance) and require named-thought interception.
