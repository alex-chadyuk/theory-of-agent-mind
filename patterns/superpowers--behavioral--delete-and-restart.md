# Pattern: Delete-and-Restart

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Domain**: behavioral
- **Pattern Type**: recovery
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/test-driven-development/SKILL.md
- **Lines**: 36-45
- **Quote**:
> Write code before the test? Delete it. Start over.
>
> **No exceptions:**
> - Don't keep it as "reference"
> - Don't "adapt" it while writing tests
> - Don't look at it
> - Delete means delete
>
> Implement fresh from tests. Period.

### Additional Occurrences

**TDD red flags triggering restart** (skills/test-driven-development/SKILL.md, lines 286-288):
> **All of these mean: Delete code. Start over with TDD.**

**Debugging return to Phase 1** (skills/systematic-debugging/SKILL.md, lines 227-228):
> **ALL of these mean: STOP. Return to Phase 1.**

**Writing-skills iron law** (skills/writing-skills/SKILL.md, lines 381-392):
> Write skill before testing? Delete it. Start over.
> Edit skill without testing? Same violation.
>
> **No exceptions:**
> - Not for "simple additions"
> - Not for "just adding a section"
> - Not for "documentation updates"
> - Don't keep untested changes as "reference"
> - Don't "adapt" while running tests
> - Delete means delete

**SDD failed subagent** (skills/subagent-driven-development/SKILL.md, lines 261-263):
> **If subagent fails task:**
> - Dispatch fix subagent with specific instructions
> - Don't try to fix manually (context pollution)

**TDD rationalization rebuttal** (skills/test-driven-development/SKILL.md, lines 228-234):
> **"Deleting X hours of work is wasteful"**
>
> Sunk cost fallacy. The time is already gone. Your choice now:
> - Delete and rewrite with TDD (X more hours, high confidence)
> - Keep it and add tests after (30 min, low confidence, likely bugs)
>
> The "waste" is keeping code you can't trust. Working code without real tests is technical debt.

**TDD exploration allowance** (skills/test-driven-development/SKILL.md, line 268):
> | "Need to explore first" | Fine. Throw away exploration, start with TDD. |

**Verification-before-completion verification checklist** (skills/test-driven-development/SKILL.md, lines 340-341):
> Can't check all boxes? You skipped TDD. Start over.

## Pattern Description

The framework mandates complete deletion and restart when process violations are detected. This is not a recommendation -- it is framed as an absolute requirement with explicitly closed escape hatches. When code is written before its test, the code must be deleted. Not archived, not referenced, not adapted -- deleted. When a skill is written before its test scenario, the same applies. When debugging goes wrong, the agent returns to Phase 1 (the beginning), not to the most recent step.

The pattern closes every conceivable loophole:
- "Keep as reference" -> No
- "Adapt while writing tests" -> No
- "Look at it" -> No
- "Just adding a section" (for skills) -> No
- "Simple additions" -> No
- "Documentation updates" -> No

The framework explicitly addresses the sunk cost fallacy: "The time is already gone. Your choice now: Delete and rewrite with TDD (X more hours, high confidence) / Keep it and add tests after (30 min, low confidence, likely bugs)."

## Underlying Theory

LLMs (and human developers) have a strong completion bias: once work has been done, there is enormous pressure to preserve it rather than discard it. This pressure is the root cause of tests-after-code, post-hoc justifications, and incremental patching of fundamentally flawed approaches.

The framework treats this bias as unfixable through reasoning. Rather than arguing that deletion is better (though it does argue this in the extended rebuttals), it makes deletion the ONLY permitted response. This removes the decision entirely: there is no choice to weigh, no trade-off to evaluate. Process violation = delete.

The deeper insight is that "adapted" code carries invisible contamination. If the agent keeps code written without TDD as "reference," the tests will be shaped to validate the existing code rather than to define correct behavior. The contamination is not in the code itself but in the agent's understanding -- having seen the implementation, it cannot write truly independent tests. "Delete means delete" is about resetting the cognitive state, not just the file state.

In the SDD context, the pattern applies to failed subagents: "Don't try to fix manually (context pollution)." The reasoning is identical: manual intervention in a subagent's workspace would contaminate the controller's context, just as looking at pre-test code contaminates the agent's testing perspective.

## Mechanism

### Structure
1. Detect process violation (code before test, skill before test, 3+ failed fixes)
2. Mandatory action: Delete/discard the violated work product
3. Closed escape hatches: Explicitly enumerate and forbid common preservation strategies
4. Return to process beginning (not to most recent valid step)
5. Restart with correct process from the start

### Enforcement
- Absolute language ("Delete means delete", "No exceptions", "Period")
- Exhaustive loophole closure (6 specific preservation strategies forbidden for code TDD, 6 for skill TDD)
- Sunk cost argument explicitly addressed with economic framing
- Red flags list: multiple items trigger "Delete code. Start over."
- Verification checklist ends with "Can't check all boxes? You skipped TDD. Start over."

### Variations
- **TDD code**: Delete implementation code, restart with failing test
- **TDD skills**: Delete skill document, restart with pressure scenario
- **Debugging**: Return to Phase 1 (investigation), not just re-hypothesize
- **SDD failed agent**: Dispatch new fix subagent, don't fix manually
- **Exploration**: "Throw away exploration, start with TDD" -- exploration is allowed but the output is discarded

The exploration variation is noteworthy: the framework acknowledges that sometimes you need to explore before you know what to test. But it requires the exploration output to be discarded, not preserved. This allows learning while preventing contamination.

## Cross-References

### Relies On Assumptions
- LLMs have strong completion bias (preserve existing work)
- Code written without process carries invisible contamination
- Sunk cost reasoning is predictable and must be preemptively addressed
- Resetting to process beginning is cheaper than recovering from a corrupted process midstream

### Protected By Interceptions
- "Delete means delete" is a behavioral guardrail
- Loophole closure (6 specific escape hatches explicitly forbidden)
- Red flags trigger restart ("All of these mean: Delete code. Start over with TDD.")

### Composes With Patterns
- Test-first iron law (delete-and-restart is TDD's enforcement mechanism)
- Anti-rationalization defense (sunk cost argument is a specific rationalization counter)
- Self-interrogation via red flags (red flags are the detection mechanism)
- Context isolation by design (SDD version prevents context pollution)

### Instances Across Frameworks
None analyzed yet.
