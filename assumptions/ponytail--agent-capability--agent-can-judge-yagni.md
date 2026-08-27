# Assumption: The Agent Can Reliably Judge Whether Something Needs to Exist (YAGNI)

## Metadata
- **Framework**: Ponytail
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 32
- **Quote**:
> 1. **Does this need to exist at all?** Speculative need = skip it, say so in one line. (YAGNI)

### Supporting Evidence
- **File**: skills/ponytail/SKILL.md, Lines 44 — "No unrequested abstractions: no interface with one implementation, no factory for one product, no config for a value that never changes." The agent must judge that there is only one implementation, one product, and that a value never changes.
- **File**: skills/ponytail-audit/SKILL.md, Lines 26-29 — "Hunt: ... single-implementation interfaces, factories with one product, wrappers that only delegate, files exporting one thing, dead flags and config" — the audit requires judging speculative-ness across a whole repo.
- **File**: examples/caching.md, Lines 58-60 — "First question: **do you actually need a cache?** — **Unsure?** Ship without it. Add it when you measure the problem." The agent must distinguish measured need from speculative need.

## The Assumption

The very first and highest-priority ladder rung asks the agent to make a YAGNI judgment: deciding whether a requested or implied piece of code is *speculative* (skip it) or *actually needed* (build it). The framework assumes the agent can reliably tell the difference between "flexibility someone will need" and "flexibility nobody asked for," between a value that "never changes" and one that will, between a problem that is "measured" and one that is hypothetical.

## Why This Is an Assumption

YAGNI judgments are predictive — they require forecasting future requirements, which is precisely the thing that is hard to know. A framework doubting this capability would defer the build/skip decision to the user every time, or default to building (the conservative choice) and rely on review to cut later. Ponytail instead pushes the decision onto the agent at rung 1 and biases it toward *skipping* ("Speculative need = skip it"). The bet is that the agent's judgment about what is speculative is good enough that the cost of occasionally skipping something needed (recoverable: "add it when you measure the problem") is lower than the cost of over-building. The "say so in one line" clause is a hedge: the agent surfaces its skip-judgment so the user can correct a misjudgment.

## Implications

- The framework leans toward false-negative-on-need (skip too much) rather than false-positive (build too much), trusting the surface-and-let-user-override loop to catch over-aggressive skips.
- The "say so in one line" requirement converts a unilateral judgment into a reviewable one — the agent is trusted to *make* the call but required to *expose* it.
- Audit/review skills extend the assumption to existing code: the agent must retroactively judge that an abstraction was speculative.
- Coupled with ultra mode ("YAGNI extremist," SKILL.md:69), the framework lets the user dial *how aggressively* the agent applies a judgment it already trusts the agent to make.

## Dependencies and Conflicts

### Depends On
- Agent can recognize single-implementation / one-product / never-changing-value situations
- The surface-and-override interaction loop works (user reads and can correct skip-decisions)

### Conflicts With
- A framework that treats requirement-prediction as inherently unreliable and defers to the user
- The reversibility-classification assumption in Claude Code is analogous but about *destructiveness*; here the judgment is about *necessity*

### Related Patterns
- Decomposition/elimination-ladder (rung 1 is the YAGNI gate)
- Ship-and-question (the "say so in one line" surfacing)

### Related Interceptions
- "When NOT to be lazy" carve-outs guard against YAGNI-judging away things that must exist (security, validation)
- "User insists → build it, no re-arguing" is the override that backstops a wrong skip-judgment

### Theory Linkage
- Core to the theory of agent failure (over-building = building speculative things) and success (elimination as reflex begins with a YAGNI judgment).
