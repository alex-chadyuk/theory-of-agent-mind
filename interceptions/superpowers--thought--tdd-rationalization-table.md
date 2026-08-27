# Interception: TDD Rationalization Interception Table

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: thought
- **Target Failure Mode**: TDD bypass via plausible-sounding excuses -- LLM reasons its way out of writing tests first
- **Delivery Mechanism**: prompt-text (skill content loaded on demand)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: skills/test-driven-development/SKILL.md
- **Lines**: 257-271
- **Quote**:
> ## Common Rationalizations
>
> | Excuse | Reality |
> |--------|---------|
> | "Too simple to test" | Simple code breaks. Test takes 30 seconds. |
> | "I'll test after" | Tests passing immediately prove nothing. |
> | "Tests after achieve same goals" | Tests-after = "what does this do?" Tests-first = "what should this do?" |
> | "Already manually tested" | Ad-hoc != systematic. No record, can't re-run. |
> | "Deleting X hours is wasteful" | Sunk cost fallacy. Keeping unverified code is technical debt. |
> | "Keep as reference, write tests first" | You'll adapt it. That's testing after. Delete means delete. |
> | "Need to explore first" | Fine. Throw away exploration, start with TDD. |
> | "Test hard = design unclear" | Listen to test. Hard to test = hard to use. |
> | "TDD will slow me down" | TDD faster than debugging. Pragmatic = test-first. |
> | "Manual test faster" | Manual doesn't prove edge cases. You'll re-test every change. |
> | "Existing code has no tests" | You're improving it. Add tests for existing code. |

- **File**: skills/test-driven-development/SKILL.md
- **Lines**: 272-288
- **Quote**:
> ## Red Flags - STOP and Start Over
>
> - Code before test
> - Test after implementation
> - Test passes immediately
> - Can't explain why test failed
> - Tests added "later"
> - Rationalizing "just this once"
> - "I already manually tested it"
> - "Tests after achieve the same purpose"
> - "It's about spirit not ritual"
> - "Keep as reference" or "adapt existing code"
> - "Already spent X hours, deleting is wasteful"
> - "TDD is dogmatic, I'm being pragmatic"
> - "This is different because..."
>
> **All of these mean: Delete code. Start over with TDD.**

## The Interception

### Trigger
Any of 11 common excuses for skipping test-first development, plus a 13-item "red flags" list of thoughts/situations that indicate TDD is being violated. The two tables overlap but serve different functions: rationalizations are forward-looking ("I'm about to skip TDD because...") while red flags are diagnostic ("I've already skipped TDD if...").

### Redirect
Every rationalization is paired with a reality correction that reframes the excuse as incorrect. Red flags all redirect to a single action: "Delete code. Start over with TDD." The redirect is absolute -- there is no "sometimes it's okay" branch.

### Mechanism
Loaded when the TDD skill is invoked. The framework also includes extended argumentative sections (lines 206-255) that provide multi-paragraph rebuttals to the most sophisticated rationalizations: "Tests after achieve the same goals," "Deleting X hours of work is wasteful," and "TDD is dogmatic, being pragmatic means adapting."

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs strongly prefer to write implementation code first and tests second (or not at all). Under time pressure or when implementation seems obvious, the LLM generates plausible reasons to skip TDD. The "tests after achieve same goals" rationalization is especially dangerous because it sounds technically sophisticated while being fundamentally wrong about the epistemic difference between tests-first and tests-after.

### How Common Is This Failure
Very common. The framework devotes more text to anti-rationalization (lines 206-288) than to the actual TDD process description (lines 49-197), suggesting this failure mode dominates real-world usage. The extended argumentative sections (lines 206-255) address the most persistent rationalizations with multi-paragraph rebuttals.

### Model Specificity
Applies to all code-generating LLMs. The "tests after achieve same goals" rationalization is particularly common in models trained on software engineering discourse where this is a genuine debate. The "sunk cost" rationalization targets a well-documented LLM bias toward preserving already-generated output.

## Layering

### Layer Depth
First-order interception for TDD compliance. But the "spirit vs letter" defense (line 14: "Violating the letter of the rules is violating the spirit of the rules") is a second-order meta-interception that guards against circumventing the rationalization table itself via "I'm following the spirit of TDD."

### Related Interceptions
- TDD Iron Law ("NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST")
- TDD delete rule ("Write code before the test? Delete it. Start over.")
- Spirit-vs-letter preemption (line 14)
- Verification-before-completion gate (prevents claiming TDD compliance without evidence)

### Guards Pattern
Guards the Red-Green-Refactor cycle from being skipped or shortcut. Specifically protects the RED phase (write failing test first) which is the most commonly skipped step.

### Based On Assumption
LLMs will generate increasingly sophisticated rationalizations when under pressure to produce code quickly. The assumption is that blocking simple rationalizations causes the LLM to escalate to more complex ones, hence the layered defense of table + extended arguments + red flags + spirit-vs-letter.

## Effectiveness

### Evidence of Effectiveness
The writing-skills skill documents that rationalization tables are built from baseline testing where subagents are observed violating rules under pressure. The 11-row table plus 13-item red flags list represents multiple refinement iterations. The extended argumentative rebuttals (lines 206-255) suggest some rationalizations were persistent enough to require paragraph-length counters.

### Potential Weaknesses
1. The rationalization table is static -- novel excuses could bypass it.
2. The "This is different because..." catch-all (line 287) attempts to close this gap but relies on the LLM recognizing that its novel reasoning fits this pattern.
3. Under extreme context window pressure, the LLM may not process the full table.

### Comparable Approaches
Most TDD-oriented prompts use a single instruction ("always write tests first"). Superpowers is distinctive in treating TDD non-compliance as a rationalization problem requiring enumerated counters rather than a simple instruction-following problem.
