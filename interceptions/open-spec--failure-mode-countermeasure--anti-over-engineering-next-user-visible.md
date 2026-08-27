# Interception: Anti-Over-Engineering ("Build Only the Next User-Visible Step")

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Implementation over-engineering — when the agent is given a multi-step plan and starts with infrastructure abstractions (target metadata, materialization layers, adapter abstractions) rather than the user-visible capability, producing weeks of internal scaffolding before the user can use anything
- **Delivery Mechanism**: prompt-text (explicit "do not start with" enumeration in workspace direction document)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `WORKSPACE_REIMPLEMENTATION_DIRECTION.md`
- **Lines**: 416-444
- **Quote**:
> ## Implementation Discipline
>
> Build only the next user-visible step.
>
> The sequence should stay grounded in these questions:
>
> ```text
> 1. Can I set up the workspace?
> 2. Can I see my linked repos or folders?
> 3. Can my agent explore them?
> 4. Can we capture a proposal?
> 5. Can status tell us if it is ready?
> 6. Can the agent implement one repo slice?
> 7. Can we verify it?
> 8. Can we archive it?
> ```
>
> Avoid starting with internal abstractions unless they are required for the next user-visible capability.
>
> Do not start with:
>
> - Target metadata machinery.
> - Materialization.
> - Adapter abstractions.
> - Branch orchestration.
> - Worktree orchestration.
> - Multi-repo apply.
>
> Those may matter later, but they should not define the first reimplementation path.

## The Interception

### Trigger
Activates whenever an agent is implementing the workspace reimplementation (or, by analogy, any large piece of OpenSpec work). The trigger is the moment the agent begins planning the implementation order and could choose between (a) starting with the user-facing capability or (b) starting with the internal abstraction that "obviously" needs to exist first.

### Redirect
Implementation order is redirected from "start with the foundation" to "start with the next user-visible capability." The redirect explicitly enumerates what *not* to start with (the negative list at lines 435-441), giving the agent a concrete prohibition rather than abstract advice.

The eight numbered questions at lines 422-431 provide a *user-visible-progression frame*: each question represents a moment where the user can verify "yes, I can do this now." Implementation order should follow these questions, not internal data flow.

### Mechanism
*Prompt-text* with three layers:
1. *Imperative* (line 418): `Build only the next user-visible step` — the bare rule.
2. *Eight-question scaffold* (lines 422-431): a positive enumeration of what user-visible capabilities to target, in order.
3. *Negative enumeration* (lines 435-441): six specific abstractions named as forbidden starting points.

The mechanism's distinctive feature: it *names the temptations*. "Target metadata machinery" and "Adapter abstractions" are exactly the kinds of internal layers an LLM would naturally start with — they look "fundamental" and "well-architected." The framework knows these temptations and explicitly forbids them as starting points.

The eight-question scaffold operationalizes the rule: rather than asking the agent to judge "is this user-visible?", the framework provides eight pre-vetted questions that *are* the user-visible capabilities. The agent's job is reduced to "implement the next question's affirmative answer."

The phrase "Those may matter later, but they should not define the first reimplementation path" is calibrated against a specific kind of pushback: the agent's defense that "this abstraction will eventually be needed." The rule does not deny eventual need; it forbids using eventual need as a *starting* justification.

## Failure Mode Analysis

### What Goes Wrong Without This
Without the rule, the agent — given the workspace reimplementation as a task — produces a plan like:

1. Build the target metadata machinery.
2. Build the materialization layer.
3. Build the adapter abstractions.
4. Build the branch orchestration.
5. Build the worktree orchestration.
6. Build multi-repo apply.
7. ...integrate and ship the workspace.

Weeks of work later, the user has no working capability — every layer needs the next layer to demonstrate value. The agent produces excellent abstractions that no user has touched.

The eight-question scaffold inverts this:
1. Can I set up the workspace? → ship setup as soon as it works.
2. Can I see my linked repos? → ship visibility before adapter abstractions.
3. ... and so on.

Each step ships a user-testable capability before the next layer's abstractions exist. The product gets to user-utility faster, the user can give feedback, and over-built abstractions are avoided.

### How Common Is This Failure
The OpenSpec authors wrote this rule into a *specific document for a specific work-stream* (workspace reimplementation), suggesting they observed the failure on that work or anticipated it. The fact that the framework's design philosophy explicitly opposes phase-gating ("Dependencies are enablers, not gates") yet *still* needs this anti-over-engineering rule indicates the failure persists even in fluid frameworks.

### Model Specificity
Stronger in models with strong "good architecture" RLHF — these models know that "build foundations first" is a respected pattern in software engineering and will default to it. The rule explicitly counters this trained instinct.

## Layering

### Layer Depth
First-order failure-mode countermeasure. The eight-question scaffold is a meta-layer — it provides positive guidance (do *these* in order) alongside the negative prohibition (don't do those).

### Related Interceptions
- `open-spec--attention-director--continuity-capture-direction` — adjacent in the workspace work — both rules operate on long-horizon multi-session work
- `open-spec--behavioral-guardrail--stop-after-one-artifact` — same anti-momentum philosophy at a finer granularity

### Guards Pattern
Guards the *incremental delivery* pattern. The pattern depends on each step shipping user-visible value; over-engineering breaks this.

### Based On Assumption
- LLMs default to "build foundations first" when given a large task
- User-visible capability is more valuable per unit work than internal abstraction
- Naming forbidden starting points is more effective than abstract incrementalism advice
- The eight-question scaffold is a contract about *what counts* as user-visible progress

## Effectiveness

### Evidence of Effectiveness
- The eight-question scaffold is concretely enumerated, not abstract.
- The negative list names six specific abstractions, calibrated against agent-natural starting points.
- The clause "Those may matter later" anticipates and pre-empts the agent's defense.
- The rule is in a *direction document*, suggesting it has been treated as project-direction rather than per-task guidance.

### Potential Weaknesses
- The rule is project-specific (workspace reimplementation); it doesn't generalize automatically to other large OpenSpec work.
- An agent could comply with "user-visible step" trivially (e.g., scaffolding a UI that doesn't actually work) while still over-engineering hidden internals.
- "User-visible" is judgment-based; an agent that classifies internal abstractions as user-visible (because users could theoretically test them) evades the rule.
- No structural enforcement — the rule depends on the agent reading the direction document and complying.

### Comparable Approaches
- **GSD**: planner's "build the next deliverable" pattern — same instinct.
- **BMAD**: epic/story decomposition forces user-story granularity, structurally preventing infrastructure-first.
- **Spec Kit**: `/tasks` command produces user-story-shaped tasks; same instinct different mechanism.
- **Claude Code**: `claude-code--behavioral-guardrail--no-overengineering-cluster.md` — closely analogous. Both frameworks have anti-over-engineering rules; OpenSpec's is more concrete (named forbidden starting points).
