# Assumption: Prior Instructions Persist and Must Be Explicitly Overridden

## Metadata
- **Framework**: Claude Code
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md
- **Lines**: 17
- **Quote**:
> Plan mode is active. The user indicated that they do not want you to execute yet -- you MUST NOT make any edits (with the exception of the plan file mentioned below), run any non-readonly tools (including changing configs or making commits), or otherwise make any changes to the system. **This supercedes any other instructions you have received.**

### Supporting Evidence
- From framework report on instruction priority:
> The key tension in the scheme: user instructions can lower the confirmation threshold (auto mode, explicit "operate autonomously") but cannot override the security monitor's hard block rules.

- From framework report on auto mode:
> Even with full autonomy granted, data destruction and production system modification still require explicit confirmation.

- **File**: system-prompts/system-prompt-executing-actions-with-care.md, Lines 8
> This default can be changed by user instructions - if explicitly asked to operate more autonomously, then you may proceed without confirmation

- From framework report:
> Hard safety floor (never overridable): Security monitor block rules for prompt injection/scope creep/accidental damage
> Mode-level overrides (user-activatable, override defaults but not safety floor): Plan mode ("supercedes any other instructions")

## The Assumption

Claude Code assumes that LLMs do not naturally treat later instructions as superseding earlier ones — that prior instructions persist and may conflict with or dilute later instructions unless the later instruction explicitly claims precedence. The plan mode "supercedes any other instructions you have received" is the most explicit evidence: this language is unnecessary if the agent naturally treats mode-activation as the highest-priority current instruction. Its presence implies the designers believe that without this language, some earlier instruction might "leak through" and allow edits during plan mode.

## Why This Is an Assumption

If LLMs naturally implemented a clean last-instruction-wins semantics, mode switches would not require explicit override language. The alternative assumption — that modes naturally supersede all prior context — would produce simpler mode-switch instructions: "plan mode is active, only read-only actions." The framework instead adds "supercedes any other instructions" as a hedge against prior instructions persisting in the LLM's attention. Similarly, the layered priority system (safety floor > mode overrides > CLAUDE.md > defaults) is only necessary if the LLM doesn't naturally resolve conflicts in a consistent order.

## Implications

The need for explicit override language has significant implications for how the framework is constructed: high-priority instructions must explicitly assert their priority to be reliable. This explains why the safety floor rules use extreme emphasis language (STRICTLY PROHIBITED, CRITICAL, NEVER) while recommendations use softer language. The priority assertion is not just for human readers of the prompts — it's a functional instruction to the LLM about how to resolve conflicts when they arise. The graduated emphasis language across the 110+ modular prompt fragments is itself a consequence of this assumption.

## Dependencies and Conflicts

### Depends On
- "Supercedes any other instructions" language actually causes the LLM to ignore prior conflicting instructions
- The priority hierarchy is implementable through emphasis language and explicit override statements

### Conflicts With
- The assumption that prompts assembled from 110+ modular fragments can be cleanly ordered — the modular assembly creates ambiguity about which fragments are "prior" and which are "current"
- The general principle that agents follow instructions reliably — if they did, priority language wouldn't be needed

### Related Patterns
- Layered instruction priority system (4 levels from safety floor to tool descriptions)
- Graduated emphasis language (MUST, NEVER, CRITICAL for highest-priority rules)

### Related Interceptions
- "This supercedes any other instructions" in plan mode
- Security Monitor's hard block rules using STRICTLY PROHIBITED language
- Auto mode retaining hard floor despite lowering confirmation threshold

### Theory Linkage
- Attention weight as a proxy for instruction priority: the LLM's attention may not consistently weight the most-important instruction most heavily without explicit framing
- Instruction salience as a design problem: how do you make one instruction reliably outweigh another in a single forward pass?
