# Pattern: Scientific Method as Reasoning

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Domain**: cognitive
- **Pattern Type**: sequential-reasoning
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/systematic-debugging/SKILL.md
- **Lines**: 147-168
- **Quote**:
> **Scientific method:**
>
> 1. **Form Single Hypothesis**
>    - State clearly: "I think X is the root cause because Y"
>    - Write it down
>    - Be specific, not vague
>
> 2. **Test Minimally**
>    - Make the SMALLEST possible change to test hypothesis
>    - One variable at a time
>    - Don't fix multiple things at once
>
> 3. **Verify Before Continuing**
>    - Did it work? Yes -> Phase 4
>    - Didn't work? Form NEW hypothesis
>    - DON'T add more fixes on top

### Additional Occurrences

**Four-Phase Structure** (skills/systematic-debugging/SKILL.md, lines 46-48):
> You MUST complete each phase before proceeding to the next.

This enforces sequential reasoning where each phase (Root Cause Investigation, Pattern Analysis, Hypothesis and Testing, Implementation) must be completed before proceeding. The phases mirror the scientific method: observe, compare against known patterns, hypothesize, test.

**Iron Law** (skills/systematic-debugging/SKILL.md, lines 17-20):
> ```
> NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
> ```
> If you haven't completed Phase 1, you cannot propose fixes.

**Single-variable testing** (skills/systematic-debugging/SKILL.md, lines 156-157):
> - Make the SMALLEST possible change to test hypothesis
> - One variable at a time

**TDD Red-Green-Refactor cycle** (skills/test-driven-development/SKILL.md, lines 50-68):
The TDD cycle mirrors scientific method: hypothesis (test) -> experiment (implementation) -> verify (run tests). Each cycle changes one variable (one test, one behavior).

**3-Fix Escalation** (skills/systematic-debugging/SKILL.md, lines 194-210):
> - If < 3: Return to Phase 1, re-analyze with new information
> - **If >= 3: STOP and question the architecture**
> - DON'T attempt Fix #4 without architectural discussion

This is a meta-scientific rule: when repeated hypothesis-test cycles fail, the framework forces a paradigm shift (question the architecture) rather than continued iteration within the same paradigm.

## Pattern Description

The framework imposes scientific method as the mandatory reasoning structure for debugging. Rather than allowing the LLM to generate fixes based on pattern recognition (its natural mode), the framework forces it through a structured cycle: observe -> compare -> hypothesize -> test one variable -> verify -> iterate or escalate.

The key mechanism is enforced sequentiality. The LLM cannot jump from observation to solution. It must form an explicit hypothesis, state it clearly, test it with the smallest possible change, and verify the result before taking any further action. If the hypothesis fails, it must form a NEW hypothesis rather than layering additional fixes.

## Underlying Theory

LLMs naturally generate solutions through pattern completion rather than causal reasoning. When presented with a bug description, the model's strongest signal is often "what fix typically follows this error message" rather than "what is the actual cause in this specific codebase." This leads to symptom-fixing rather than root-cause fixing.

The framework's designers quantify the impact: "Systematic approach: 15-30 minutes to fix. Random fixes approach: 2-3 hours of thrashing. First-time fix rate: 95% vs 40%." (lines 293-296). Without the enforced scientific method, LLMs will propose multiple simultaneous fixes, making it impossible to isolate what worked, and creating new bugs.

The 3-fix escalation rule encodes a deeper insight: when the scientific method repeatedly fails within a framework, the problem is not the hypothesis but the paradigm. This is analogous to Kuhn's concept of paradigm shift applied to debugging.

## Mechanism

### Structure
1. **Phase 1 - Root Cause Investigation**: Read errors, reproduce, check changes, gather evidence, trace data flow
2. **Phase 2 - Pattern Analysis**: Find working examples, compare, identify differences
3. **Phase 3 - Hypothesis and Testing**: Form single hypothesis, test minimally (one variable), verify
4. **Phase 4 - Implementation**: Create failing test, implement single fix, verify
5. **Escalation**: If 3+ fixes fail, question architecture

Each phase has explicit entry/exit criteria. No phase can be skipped.

### Enforcement
- Iron Law stated at top: "NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST"
- Phase completion is mandatory before proceeding
- Red flags catch thoughts like "It's probably X, let me fix that" (skipping investigation)
- Common rationalizations table addresses "Emergency, no time for process" and similar shortcuts
- 3-fix hard limit prevents infinite iteration without reflection

### Variations
- **Debugging**: Full four-phase scientific method
- **TDD**: Simplified scientific method (hypothesis=test, experiment=implementation, verify=run test)
- **Verification**: Single-step verification (evidence before claim)

The debugging skill is the most elaborate version. TDD and verification are specialized applications of the same principle.

## Cross-References

### Relies On Assumptions
- LLMs default to pattern-completion rather than causal reasoning
- Single-variable testing is more reliable than multi-variable approaches
- Root cause analysis is always faster than symptom-fixing in aggregate

### Protected By Interceptions
- Red flags table catches "Just try changing X and see if it works"
- Iron Law prevents jumping to fixes
- 3-fix escalation prevents endless iteration

### Composes With Patterns
- Self-interrogation via red flags (red flags protect the scientific method from shortcuts)
- Verify-before-claim (Phase 4 verification is an instance of this)
- Test-first iron law (Phase 4 step 1 requires a failing test)
- Uncertainty escalation (3-fix limit triggers escalation)

### Instances Across Frameworks
None analyzed yet.
