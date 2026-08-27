# Pattern: Uncertainty Escalation

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Domain**: cognitive
- **Pattern Type**: uncertainty-handling
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/systematic-debugging/SKILL.md
- **Lines**: 163-168
- **Quote**:
> 4. **When You Don't Know**
>    - Say "I don't understand X"
>    - Don't pretend to know
>    - Ask for help
>    - Research more

### Additional Occurrences

**Implementer escalation statuses** (skills/subagent-driven-development/SKILL.md, lines 102-118):
> Implementer subagents report one of four statuses. Handle each appropriately:
>
> **NEEDS_CONTEXT:** The implementer needs information that wasn't provided. Provide the missing context and re-dispatch.
>
> **BLOCKED:** The implementer cannot complete the task. Assess the blocker:
> 1. If it's a context problem, provide more context and re-dispatch with the same model
> 2. If the task requires more reasoning, re-dispatch with a more capable model
> 3. If the task is too large, break it into smaller pieces
> 4. If the plan itself is wrong, escalate to the human
>
> **Never** ignore an escalation or force the same model to retry without changes.

**Implementer prompt explicit permission to escalate** (skills/subagent-driven-development/implementer-prompt.md, lines 57-70):
> ## When You're in Over Your Head
>
> It is always OK to stop and say "this is too hard for me." Bad work is worse than
> no work. You will not be penalized for escalating.
>
> **STOP and escalate when:**
> - The task requires architectural decisions with multiple valid approaches
> - You need to understand code beyond what was provided and can't find clarity
> - You feel uncertain about whether your approach is correct
> - The task involves restructuring existing code in ways the plan didn't anticipate
> - You've been reading file after file trying to understand the system without progress

**3-fix escalation rule** (skills/systematic-debugging/SKILL.md, lines 194-211):
> 4. **If Fix Doesn't Work**
>    - STOP
>    - Count: How many fixes have you tried?
>    - If < 3: Return to Phase 1, re-analyze with new information
>    - **If >= 3: STOP and question the architecture (step 5 below)**
>    - DON'T attempt Fix #4 without architectural discussion
>
> 5. **If 3+ Fixes Failed: Question Architecture**
>    - **Discuss with your human partner before attempting more fixes**

**Executing-plans stop conditions** (skills/executing-plans/SKILL.md, lines 39-47):
> **STOP executing immediately when:**
> - Hit a blocker (missing dependency, test fails, instruction unclear)
> - Plan has critical gaps preventing starting
> - You don't understand an instruction
> - Verification fails repeatedly
>
> **Ask for clarification rather than guessing.**

**Code review unclear feedback** (skills/receiving-code-review/SKILL.md, lines 42-57):
> ```
> IF any item is unclear:
>   STOP - do not implement anything yet
>   ASK for clarification on unclear items
>
> WHY: Items may be related. Partial understanding = wrong implementation.
> ```

**Verification uncertainty** (skills/receiving-code-review/SKILL.md, lines 79-80):
> IF can't easily verify:
>   Say so: "I can't verify this without [X]. Should I [investigate/ask/proceed]?"

## Pattern Description

The framework builds a structured escalation path for uncertainty. Rather than allowing the LLM to generate plausible-but-incorrect content when it lacks confidence, the framework provides explicit permission and mechanisms to express uncertainty and halt progress.

The escalation operates at three levels:
1. **Self-level**: "Say 'I don't understand X'" -- the LLM admits uncertainty to itself and the user
2. **Peer-level**: NEEDS_CONTEXT and BLOCKED statuses allow subagents to escalate to the controller
3. **Human-level**: The 3-fix rule and plan blockers escalate to the human

Each level has a distinct mechanism and trigger. Self-level is triggered by internal uncertainty. Peer-level is triggered by missing information or insufficient capability. Human-level is triggered by repeated failure or architectural questions.

## Underlying Theory

LLMs have a strong bias toward generating confident-sounding output regardless of actual certainty. When uncertain, they are more likely to confabulate a plausible answer than to express doubt. This is a well-known failure mode that causes silent failures -- the LLM generates something wrong but convincing, and the error is not discovered until much later.

The framework addresses this by making uncertainty expression a first-class action with explicit permission: "It is always OK to stop and say 'this is too hard for me.' Bad work is worse than no work. You will not be penalized for escalating." This language directly addresses the LLM's likely concern that expressing uncertainty will be perceived as failure.

Without this pattern, subagents would produce incorrect work rather than admitting they cannot complete a task. Controllers would proceed with bad implementations. Debugging would loop indefinitely without ever questioning fundamental assumptions. The 3-fix rule is particularly important: it creates a hard limit on the number of attempts before the LLM must stop and involve a human.

## Mechanism

### Structure
The escalation hierarchy:
1. **Express uncertainty** ("I don't understand X") -- debugging, general
2. **Report status** (NEEDS_CONTEXT / BLOCKED) -- subagent to controller
3. **Request clarification** ("Ask for clarification rather than guessing") -- executing-plans
4. **Escalate to human** (3-fix rule, architectural questions) -- debugging, SDD
5. **Stop entirely** ("STOP executing immediately") -- executing-plans

Each level has a specific trigger condition:
- Level 1: Internal uncertainty
- Level 2: Missing information or insufficient capability
- Level 3: Unclear instructions
- Level 4: Repeated failure (3+) or scope exceeds task
- Level 5: Blocking conditions

### Enforcement
- Explicit status codes (DONE / DONE_WITH_CONCERNS / NEEDS_CONTEXT / BLOCKED) formalize uncertainty expression
- "Never ignore an escalation or force the same model to retry without changes" prevents suppression
- "Ask for clarification rather than guessing" is stated as a behavioral rule
- 3-fix hard limit is a numerical trigger that cannot be rationalized away
- "You will not be penalized for escalating" reduces the LLM's tendency to avoid uncertainty

### Variations
- **Debugging**: 3-fix rule with architectural questioning
- **SDD**: Four-status reporting system with differentiated responses
- **Executing-plans**: Immediate halt on blockers
- **Code review**: Clarify-before-implementing with explicit "I can't verify" option
- **Implementer prompt**: Explicit list of when to escalate, permission to admit being "in over your head"

## Cross-References

### Relies On Assumptions
- LLMs default to generating confident output regardless of actual certainty
- Expressing uncertainty is less costly than producing incorrect work
- LLMs need explicit permission to express uncertainty
- Numerical limits (3-fix rule) are more effective than subjective judgment

### Protected By Interceptions
- Red flags catch "I don't fully understand but this might work" (debugging)
- BLOCKED/NEEDS_CONTEXT statuses are structured interceptions that redirect to human involvement
- "Ask for clarification rather than guessing" is a behavioral guardrail

### Composes With Patterns
- Scientific method as reasoning (escalation is the exit path when the method fails)
- Controller-worker separation (escalation flows through the controller)
- Pipeline with hard gates (escalation can halt the pipeline)
- Verify-before-claim (uncertainty prevents premature claims)

### Instances Across Frameworks
None analyzed yet.
