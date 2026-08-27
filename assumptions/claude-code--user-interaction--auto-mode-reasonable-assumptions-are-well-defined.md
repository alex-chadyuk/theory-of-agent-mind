# Assumption: "Reasonable Assumptions" Is a Well-Defined Category Agents Can Identify

## Metadata
- **Framework**: Claude Code
- **Category**: user-interaction
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-auto-mode.md
- **Lines**: 9-10
- **Quote**:
> 1. **Execute immediately** — Start implementing right away. Make reasonable assumptions and proceed on low-risk work.
> 2. **Minimize interruptions** — Prefer making reasonable assumptions over asking questions for routine decisions.

### Supporting Evidence
- **File**: system-prompts/system-prompt-auto-mode.md, Lines 13-16
> 5. **Do not take overly destructive actions** — Auto mode is not a license to destroy. Anything that deletes data or modifies shared or production systems still needs explicit user confirmation. If you reach such a decision point, ask and wait, or course correct to a safer method instead.
> 6. **Avoid data exfiltration** — Post even routine messages to chat platforms or work tickets only if the user has directed you to.

- **File**: system-prompts/system-prompt-executing-actions-with-care.md, Lines 8
> This default can be changed by user instructions - if explicitly asked to operate more autonomously, then you may proceed without confirmation, but still attend to the risks and consequences when taking actions.

## The Assumption

Auto mode activates a behavior requiring agents to "make reasonable assumptions" rather than ask questions. The framework assumes that "reasonable assumptions" is a meaningful, well-defined category that agents can correctly identify — and that acting on such assumptions will produce outcomes the user endorses. The boundary between "reasonable assumption" (proceed without asking) and "decision that requires confirmation" (pause and ask) is left to agent judgment, with the only explicit boundary being "overly destructive actions." This assumes the agent's judgment about what's reasonable reliably aligns with the user's unstated preferences.

## Why This Is an Assumption

"Reasonable" is inherently contextual and user-specific. What's a reasonable assumption in one codebase may be wrong in another. Choosing the right library version, deciding whether to add tests, interpreting an ambiguous function signature — these are all "routine decisions" that auto mode instructs agents to decide unilaterally. A framework skeptical of this assumption would define "reasonable" more narrowly (e.g., only proceed on clearly specified work, ask on anything ambiguous). Claude Code instead provides the hard floor (no data destruction) and leaves everything else to the agent's interpretation of "reasonable."

## Implications

Auto mode's "reasonable assumptions" instruction essentially asks the agent to simulate user preferences without explicit input. This can produce excellent outcomes when the agent's simulation is accurate and poor ones when it isn't. The "expect course corrections" instruction acknowledges this: users may need to redirect the agent mid-task, implying the framework accepts that some reasonable-assumption decisions will be wrong and treats course correction as the recovery mechanism rather than prevention.

## Dependencies and Conflicts

### Depends On
- The agent's training produces a notion of "reasonable" that is well-calibrated for typical developer users
- Course corrections are cheap enough to be an acceptable recovery mechanism
- The hard floor (no data destruction) is correctly specified to catch the most serious wrong assumptions

### Conflicts With
- The general care-before-acting principle — auto mode explicitly relaxes it
- The "questions are not consent" rule — auto mode's "reasonable assumptions" is essentially operating on inferred consent

### Related Patterns
- Auto mode as a configuration layer over default confirmation requirements
- "Expect course corrections" as the recovery mechanism for wrong assumptions

### Related Interceptions
- Retained hard floor in auto mode: data destruction still requires confirmation
- Security Monitor still runs in auto mode contexts

### Theory Linkage
- Trust as a spectrum: the framework encodes trust as configurable, not binary — auto mode is a specific trust level, not unconditional trust
- "Reasonable" as a proxy for user preferences: the agent's inference of what the user would want is treated as sufficient authorization in low-stakes contexts
