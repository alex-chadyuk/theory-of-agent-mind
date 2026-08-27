# Interception: "Anything Explicitly Requested" Is Exempt From Simplification

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: priority-override
- **Target Failure Mode**: The constraint overriding the user's explicit ask — the laziness ladder simplifies away something the user specifically requested, treating the user's own instruction as over-engineering to be eliminated
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 78-81
- **Quote**:
> Never simplify away: [...] anything explicitly requested. User insists on the
> full version → build it, no re-arguing.

## The Interception

### Trigger
The laziness ladder is about to eliminate or shrink something the user explicitly asked for. The conflict: the ladder says "skip it / minimize it," the user said "I want it."

### Redirect
The explicit request wins. "Anything explicitly requested" is a top-priority exemption from the entire simplification apparatus — the ladder does not apply to it. This establishes user-instruction as higher precedence than the framework's own minimization rules.

### Mechanism
Prompt text placed in the `## When NOT to be lazy` carve-out, functioning as a precedence declaration: explicit user request > laziness ladder. It is the conflict-resolution rule that makes the framework "advisory at the boundary" (ponytail.md:26) — prescriptive about minimization in general, but yielding to explicit instruction. Distinct from `user-insists-build-it` (the behavioral guardrail against *re-arguing*); this entry is the *precedence* face — the request is exempt from the rules at all.

## Failure Mode Analysis

### What Goes Wrong Without This
The user says "give me a configurable factory so I can swap implementations later" and the agent, applying rung-1 YAGNI, inlines it and says "skipped the factory, YAGNI." The agent has overridden a direct instruction with its own constraint — the worst kind of disobedience, where the tool substitutes its preference for the user's. Without this exemption, a strong minimization persona logically *should* eliminate even requested complexity.

### How Common Is This Failure
The framework treats it as a real risk created by the strength of its own ladder + persistence clause. It is enumerated in the carve-out and reinforced by the lite-mode "User picks" and the ship-and-question template (which offers, never imposes).

### Model Specificity
Claude-class. A strongly persona-following model is *more* at risk of over-applying the constraint against the user — making the exemption more necessary for the framework's target model.

## Layering

### Layer Depth
Meta-interception (precedence variant). It guards the laziness ladder from overriding the higher authority (the user). It defines the precedence ceiling above which the ladder does not operate. Layer chain: ladder (minimize) → carve-out (except safety) → explicit-request exemption (and except what the user asked for).

### Related Interceptions
- `ponytail--behavioral-guardrail--user-insists-build-it-no-rearguing` (the behavioral face of the same precedence)
- `ponytail--behavioral-guardrail--never-simplify-away-safety-carveout` (the parent carve-out block)
- `ponytail--priority-override--explicit-ponytail-command-overrides-default` (parallel: explicit user mode command overrides default)

### Guards Pattern
Guards the laziness ladder against violating user authority; establishes the user-instruction precedence ceiling.

### Based On Assumption
The framework's constraint is a default, not a law; the user's explicit instruction always outranks it. An LLM with a strong persona will otherwise treat its persona as outranking the user, which is a disobedience failure worse than over-building.

## Effectiveness

### Evidence of Effectiveness
The v4 extension phase shows the principle working: ponytail "honored the requested seams (duck-typed registry in C, `@rule` registry in D)" (results/2026-06-12-v4-hardening-vs-caveman.md:54) — it built the requested structure rather than YAGNI-ing it away. Lite-mode design ("Build what's asked, but name the lazier alternative", SKILL.md:67) operationalizes the exemption as a whole intensity level.

### Potential Weaknesses
"Explicitly requested" requires the agent to correctly parse what the user asked for vs what it inferred; an agent can under-recognize an explicit request and simplify it away, or over-recognize and build unrequested complexity. No structural enforcement. The boundary between "explicit" and "implied" is fuzzy.

### Comparable Approaches
This is user-authority precedence. AI-SDLC takes the *opposite* stance in some cases — its hooks deny actions even when the user instructs them (hook-deny-overrides-prompt), prioritizing safety over user instruction. Ponytail prioritizes user instruction over its own constraint, reflecting that its constraint is a preference, not a safety boundary.
