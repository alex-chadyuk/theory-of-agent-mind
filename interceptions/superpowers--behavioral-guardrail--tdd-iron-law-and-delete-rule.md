# Interception: TDD Iron Law and Delete Rule

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Code-before-test and sunk-cost retention -- LLM writes implementation code before tests, then resists deleting it
- **Delivery Mechanism**: prompt-text (skill content loaded on demand)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: skills/test-driven-development/SKILL.md
- **Lines**: 31-35
- **Quote**:
> ## The Iron Law
>
> ```
> NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
> ```
>
> Write code before the test? Delete it. Start over.

- **File**: skills/test-driven-development/SKILL.md
- **Lines**: 37-44
- **Quote**:
> **No exceptions:**
> - Don't keep it as "reference"
> - Don't "adapt" it while writing tests
> - Don't look at it
> - Delete means delete
>
> Implement fresh from tests. Period.

- **File**: skills/test-driven-development/SKILL.md
- **Lines**: 14
- **Quote**:
> **Violating the letter of the rules is violating the spirit of the rules.**

- **File**: skills/test-driven-development/SKILL.md
- **Lines**: 366-371
- **Quote**:
> ## Final Rule
>
> ```
> Production code -> test exists and failed first
> Otherwise -> not TDD
> ```
>
> No exceptions without your human partner's permission.

## The Interception

### Trigger
Two conditions: (1) Any production code written without a prior failing test, and (2) Any attempt to retain, reference, adapt, or even look at code that was written before its test. The guardrail is unconditional -- it applies regardless of code complexity, time pressure, or apparent correctness.

### Redirect
Two-part redirect: (1) Delete the code that was written before its test, and (2) Start the TDD cycle from RED (write failing test). The delete rule explicitly closes four evasion paths: keeping as reference, adapting while testing, looking at it, and any interpretation of "delete" that doesn't mean "delete."

### Mechanism
Absolute-authority language with no exception pathway. The Iron Law is presented in a code block (visual emphasis), the delete rule uses imperative language, and the loophole-closing list uses explicit negation ("Don't keep it as 'reference'"). The "Violating the letter of the rules is violating the spirit of the rules" preemption (line 14) closes the meta-level escape of arguing that the delete rule is "just a guideline." The only exception pathway requires explicit human partner permission (line 371).

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs strongly prefer to generate code first and verify later. Once code is generated, the sunk cost effect makes the LLM resist deleting it -- it will propose keeping it "as reference" or "adapting" it into a test-first workflow. This preserves the implementation-first bias and produces tests that verify what was built (tests-after) rather than what should be built (tests-first).

### How Common Is This Failure
The framework treats this as the single most common failure in its domain. The TDD skill devotes more lines to preventing this specific violation (the delete rule, its exceptions, the rationalization table, and the extended arguments) than to any other topic. The "Keep as reference" rationalization has both a table entry (line 265) and an extended argument section (lines 228-234).

### Model Specificity
Universal across code-generating LLMs. The sunk-cost effect on already-generated output is especially strong in autoregressive models where the generated text becomes part of the context that influences subsequent generation.

## Layering

### Layer Depth
First-order behavioral guardrail. The delete rule's loophole-closing list ("Don't keep it as 'reference'" etc.) is a second-order defense against evasion of the guardrail itself. The spirit-vs-letter preemption is a third-order defense against arguing that the loophole-closing list is too rigid.

### Related Interceptions
- TDD rationalization table (catches the reasoning that precedes violation)
- TDD red flags list (diagnoses violation after it occurs)
- Verification-before-completion gate (verifies TDD compliance before claiming done)
- Spirit-vs-letter preemption (prevents meta-level evasion)

### Guards Pattern
Guards the entire TDD Red-Green-Refactor cycle at its most critical point: the transition from "no code exists" to "code exists." Once code exists without a test, the TDD epistemic guarantee is lost.

### Based On Assumption
The framework assumes that code written before tests is epistemically different from code written after tests, even if the resulting code is identical. The tests-first approach forces edge case discovery and proves the test catches the bug. Tests-after verify what was remembered, not what was discovered.

## Effectiveness

### Evidence of Effectiveness
The multi-layer defense (Iron Law + delete rule + loophole list + rationalization table + extended arguments + red flags + spirit-vs-letter) suggests iterative refinement where each layer was added after the previous one proved insufficient. The writing-skills skill documents this refinement process explicitly as RED-GREEN-REFACTOR for skills (skills/writing-skills/SKILL.md, lines 536-557).

### Potential Weaknesses
1. The guardrail depends on the LLM honestly reporting whether it wrote code before tests -- there is no structural enforcement mechanism.
2. In practice, the LLM may partially comply by writing a trivial test before writing substantial implementation code, satisfying the letter but not the spirit of TDD.
3. The "Don't look at it" instruction (line 42) is unenforceable -- the generated code exists in the context window.

### Comparable Approaches
No other known agentic framework includes a "delete and start over" rule for code written in the wrong order. Most frameworks that mention TDD treat it as a suggestion rather than an unconditional behavioral gate.
