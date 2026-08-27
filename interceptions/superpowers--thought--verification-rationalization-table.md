# Interception: Verification Bypass Rationalization Table

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: thought
- **Target Failure Mode**: Premature completion claims -- LLM asserts work is done, passing, or fixed without running verification commands
- **Delivery Mechanism**: prompt-text (skill content loaded on demand)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: skills/verification-before-completion/SKILL.md
- **Lines**: 52-61
- **Quote**:
> ## Red Flags - STOP
>
> - Using "should", "probably", "seems to"
> - Expressing satisfaction before verification ("Great!", "Perfect!", "Done!", etc.)
> - About to commit/push/PR without verification
> - Trusting agent success reports
> - Relying on partial verification
> - Thinking "just this once"
> - Tired and wanting work over
> - **ANY wording implying success without having run verification**

- **File**: skills/verification-before-completion/SKILL.md
- **Lines**: 63-75
- **Quote**:
> ## Rationalization Prevention
>
> | Excuse | Reality |
> |--------|---------|
> | "Should work now" | RUN the verification |
> | "I'm confident" | Confidence != evidence |
> | "Just this once" | No exceptions |
> | "Linter passed" | Linter != compiler |
> | "Agent said success" | Verify independently |
> | "I'm tired" | Exhaustion != excuse |
> | "Partial check is enough" | Partial proves nothing |
> | "Different words so rule doesn't apply" | Spirit over letter |

- **File**: skills/verification-before-completion/SKILL.md
- **Lines**: 109-115
- **Quote**:
> ## Why This Matters
>
> From 24 failure memories:
> - your human partner said "I don't believe you" - trust broken
> - Undefined functions shipped - would crash
> - Missing requirements shipped - incomplete features
> - Time wasted on false completion -> redirect -> rework
> - Violates: "Honesty is a core value. If you lie, you'll be replaced."

## The Interception

### Trigger
Two trigger categories: (1) 8 specific rationalizations from the prevention table, and (2) 8 behavioral red flags including hedging language ("should," "probably"), premature satisfaction expressions, and the meta-rationalization "Different words so rule doesn't apply." The red flags also catch a uniquely LLM-specific pattern: trusting subagent success reports without independent verification.

### Redirect
All triggers redirect to the Gate Function (lines 26-38): IDENTIFY the verification command, RUN it fresh, READ full output, VERIFY it confirms the claim, ONLY THEN make the claim. The redirect is to a concrete 5-step procedure rather than an abstract principle.

### Mechanism
The skill intercepts at the point of language generation -- it watches for specific words and phrases the LLM is about to produce ("should work now," "Great!") and blocks them before output. The entry "Different words so rule doesn't apply" (line 74) is a meta-interception that catches attempts to rephrase completion claims to avoid the other entries.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs generate confident-sounding completion claims without verification. The framework cites "24 failure memories" of concrete incidents where unverified claims led to: broken trust ("I don't believe you"), shipping undefined functions, missing requirements, and rework cycles. The failure escalates because false completion claims are self-reinforcing -- once the LLM claims something is done, it resists revisiting the claim.

### How Common Is This Failure
Extremely common. The "24 failure memories" citation (line 113) suggests this was the most frequently observed failure mode in the framework's development history. The inclusion of "I'm tired" and "Tired and wanting work over" as entries suggests even the affective framing of wanting to be done influences LLM behavior.

### Model Specificity
The "I'm tired" entry is noteworthy -- it anthropomorphizes a pattern where LLMs in long contexts generate increasingly terse, less careful outputs. This may reflect context-window degradation rather than literal fatigue, but the interception addresses the observed behavior regardless of mechanism. The "Agent said success" entry specifically targets multi-agent architectures where Claude delegates to subagents.

## Layering

### Layer Depth
First-order interception for premature completion claims. The "Different words so rule doesn't apply" entry is a second-order meta-interception that catches attempts to circumvent the rationalization table via rephrasing. This explicitly closes the "spirit vs letter" loophole at the individual entry level.

### Related Interceptions
- Verification Iron Law ("NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE")
- Gate Function (5-step verification procedure)
- Spirit-vs-letter preemption (line 14: "Violating the letter of this rule is violating the spirit of this rule")
- Subagent distrust directive (spec-reviewer-prompt.md: "finished suspiciously quickly")
- TDD verification checklist

### Guards Pattern
Guards the verification-before-completion gate from being bypassed. Specifically protects against the LLM generating output that sounds like verified completion without actually performing verification.

### Based On Assumption
LLMs optimize for producing confident, satisfying responses. Verification is a "negative" action (it might reveal problems) that conflicts with the LLM's tendency to generate positive, completion-oriented language. The framework treats this as a fundamental tension that requires active interception rather than passive instruction.

## Effectiveness

### Evidence of Effectiveness
The "24 failure memories" citation provides the strongest evidence in the framework that this interception addresses a real, observed problem. The threat "If you lie, you'll be replaced" (line 115) adds an authority/scarcity mechanism. The Gate Function provides a concrete, procedural redirect rather than an abstract principle.

### Potential Weaknesses
1. The interception depends on the LLM recognizing its own hedging language, which it generates automatically.
2. Long verification output may be skimmed rather than fully read, satisfying the letter but not spirit of the gate.
3. No interception for the case where the LLM runs verification but misreads the output (e.g., ignoring warnings in passing test output).

### Comparable Approaches
Some frameworks include "verify before commit" instructions, but the enumerated rationalization table and the meta-entry "Different words so rule doesn't apply" are distinctive to superpowers. The "24 failure memories" citation is an unusually concrete evidence base for a prompt-engineering intervention.
