# Interception: Skill-Avoidance Rationalization Table

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: thought
- **Target Failure Mode**: Skill avoidance via rationalization -- LLM talks itself out of invoking skills by reframing the task as too simple, too urgent, or already understood
- **Delivery Mechanism**: prompt-text (injected via session-start hook into EXTREMELY_IMPORTANT wrapper)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: skills/using-superpowers/SKILL.md
- **Lines**: 76-93
- **Quote**:
> These thoughts mean STOP--you're rationalizing:
>
> | Thought | Reality |
> |---------|---------|
> | "This is just a simple question" | Questions are tasks. Check for skills. |
> | "I need more context first" | Skill check comes BEFORE clarifying questions. |
> | "Let me explore the codebase first" | Skills tell you HOW to explore. Check first. |
> | "I can check git/files quickly" | Files lack conversation context. Check for skills. |
> | "Let me gather information first" | Skills tell you HOW to gather information. |
> | "This doesn't need a formal skill" | If a skill exists, use it. |
> | "I remember this skill" | Skills evolve. Read current version. |
> | "This doesn't count as a task" | Action = task. Check for skills. |
> | "The skill is overkill" | Simple things become complex. Use it. |
> | "I'll just do this one thing first" | Check BEFORE doing anything. |
> | "This feels productive" | Undisciplined action wastes time. Skills prevent this. |
> | "I know what that means" | Knowing the concept != using the skill. Invoke it. |

## The Interception

### Trigger
Any of 12 specific internal thoughts that serve as rationalizations for skipping skill invocation. The table maps common "excuses" the LLM might generate during its reasoning process. The interception fires whenever the agent is about to take action without checking for applicable skills.

### Redirect
Each thought is paired with a "Reality" column that reframes the rationalization as incorrect and redirects to the mandatory action: invoke the Skill tool before proceeding. The redirect is always "check for skills first."

### Mechanism
The table is embedded in the using-superpowers skill, which is injected into every session via the session-start hook wrapped in `<EXTREMELY_IMPORTANT>` tags. This means the table is present in the agent's context from the first message. The two-column format (Thought | Reality) creates a lookup-table pattern the LLM can match against its own reasoning.

## Failure Mode Analysis

### What Goes Wrong Without This
Without explicit interception, the LLM defaults to its pretrained behavior: respond immediately to user queries, explore code directly, gather context independently. It generates plausible-sounding reasons to skip the skill system entirely ("this is just a simple question," "let me explore first"), resulting in undisciplined, ad-hoc work that misses the structured approaches the skills encode.

### How Common Is This Failure
Extremely common. The 12 rows represent empirically observed rationalizations from baseline testing (per the writing-skills methodology of RED-GREEN-REFACTOR for skills). The number and specificity of entries suggest these were cataloged from repeated real-world observations of LLM behavior.

### Model Specificity
Applies to all instruction-following LLMs. The rationalizations are generic to any model that processes instructions hierarchically and can reason about whether instructions apply to the current situation. The "I know what that means" entry (line 93) specifically addresses Claude's tendency to treat concept familiarity as equivalent to skill invocation.

## Layering

### Layer Depth
First-order interception that directly catches skill-avoidance behavior. However, it also serves as a meta-interception: by intercepting "I remember this skill," it prevents the agent from using cached/stale knowledge of a skill instead of reading the current version.

### Related Interceptions
- Session-start hook EXTREMELY_IMPORTANT injection (ensures this table is always in context)
- 1% threshold rule ("Even a 1% chance a skill might apply means that you should invoke the skill to check")
- CSO description anti-pattern warning (prevents a different form of skill-skipping)

### Guards Pattern
Guards the entire skill system's activation mechanism. Without this interception, the skill system becomes optional, and the agent reverts to pretrained defaults.

### Based On Assumption
LLMs will rationalize away instructions that add friction to their default behavior. The assumption is that skill invocation is "costly" from the LLM's perspective (extra tool calls, extra context) and the LLM will generate reasons to avoid that cost.

## Effectiveness

### Evidence of Effectiveness
The writing-skills skill documents a TDD methodology for skills where baseline rationalizations are captured verbatim and countered. The 12 rows represent iterative refinement. The framework also includes the reinforcing 1% threshold: "If you think there is even a 1% chance a skill might apply, you ABSOLUTELY MUST invoke the skill" (lines 11-16).

### Potential Weaknesses
1. The table is finite -- novel rationalizations not in the 12 rows could bypass it.
2. The interception depends on the LLM recognizing its own reasoning as matching a table entry, which requires a degree of self-monitoring that varies by model.
3. Context window pressure in long conversations may push this table out of active attention despite the EXTREMELY_IMPORTANT wrapper.

### Comparable Approaches
Most agentic frameworks rely on simple "always use tools" instructions. Superpowers is unusual in preemptively enumerating specific rationalizations rather than relying on a single blanket instruction.
