# Interception: Debugging Shortcut Rationalization Table

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Type**: thought
- **Target Failure Mode**: Fix-before-understanding -- LLM proposes fixes without root cause analysis, guesses solutions, or applies multiple fixes simultaneously
- **Delivery Mechanism**: prompt-text (skill content loaded on demand)
- **Date Cataloged**: 2026-03-28

## Source Evidence

- **File**: skills/systematic-debugging/SKILL.md
- **Lines**: 216-229
- **Quote**:
> ## Red Flags - STOP and Follow Process
>
> If you catch yourself thinking:
> - "Quick fix for now, investigate later"
> - "Just try changing X and see if it works"
> - "Add multiple changes, run tests"
> - "Skip the test, I'll manually verify"
> - "It's probably X, let me fix that"
> - "I don't fully understand but this might work"
> - "Pattern says X but I'll adapt it differently"
> - "Here are the main problems: [lists fixes without investigation]"
> - Proposing solutions before tracing data flow
> - **"One more fix attempt" (when already tried 2+)**
> - **Each fix reveals new problem in different place**
>
> **ALL of these mean: STOP. Return to Phase 1.**

- **File**: skills/systematic-debugging/SKILL.md
- **Lines**: 246-256
- **Quote**:
> ## Common Rationalizations
>
> | Excuse | Reality |
> |--------|---------|
> | "Issue is simple, don't need process" | Simple issues have root causes too. Process is fast for simple bugs. |
> | "Emergency, no time for process" | Systematic debugging is FASTER than guess-and-check thrashing. |
> | "Just try this first, then investigate" | First fix sets the pattern. Do it right from the start. |
> | "I'll write test after confirming fix works" | Untested fixes don't stick. Test first proves it. |
> | "Multiple fixes at once saves time" | Can't isolate what worked. Causes new bugs. |
> | "Reference too long, I'll adapt the pattern" | Partial understanding guarantees bugs. Read it completely. |
> | "I see the problem, let me fix it" | Seeing symptoms != understanding root cause. |
> | "One more fix attempt" (after 2+ failures) | 3+ failures = architectural problem. Question pattern, don't fix again. |

- **File**: skills/systematic-debugging/SKILL.md
- **Lines**: 234-243
- **Quote**:
> ## your human partner's Signals You're Doing It Wrong
>
> **Watch for these redirections:**
> - "Is that not happening?" - You assumed without verifying
> - "Will it show us...?" - You should have added evidence gathering
> - "Stop guessing" - You're proposing fixes without understanding
> - "Ultrathink this" - Question fundamentals, not just symptoms
> - "We're stuck?" (frustrated) - Your approach isn't working
>
> **When you see these:** STOP. Return to Phase 1.

## The Interception

### Trigger
Three distinct trigger categories: (1) 11 internal thoughts/actions from the Red Flags list, (2) 8 common rationalizations from the table, and (3) 5 user signals that indicate the LLM is debugging incorrectly. The user-signal category is unique to this skill -- it intercepts not on the agent's internal thoughts but on patterns in the user's responses.

### Redirect
All triggers redirect to "Return to Phase 1" (Root Cause Investigation). The 3+ fix failure threshold escalates to "Question the architecture" (Phase 4, Step 5), which redirects to discussing with the human partner rather than attempting more fixes.

### Mechanism
The debugging skill uses a 4-phase gate system (Root Cause Investigation -> Pattern Analysis -> Hypothesis and Testing -> Implementation). Each phase must be completed before proceeding to the next. The rationalization table and red flags list are positioned after the phase descriptions, serving as a self-check mechanism. The user-signal section (lines 234-243) adds an external feedback loop that the LLM can recognize.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs are strongly biased toward immediate fix-proposal when presented with bugs. The default behavior is: see error -> propose solution -> implement fix -> if it fails, propose another fix. This "guess-and-check" loop can continue indefinitely without reaching root cause. The framework cites concrete impact data: "Systematic approach: 15-30 minutes to fix. Random fixes approach: 2-3 hours of thrashing" (lines 293-296).

### How Common Is This Failure
Very common. The 11-item red flags list and 8-item rationalization table suggest extensive empirical observation. The "I don't fully understand but this might work" entry (line 222) targets a particularly dangerous pattern where the LLM acknowledges ignorance but proceeds anyway.

### Model Specificity
Applies broadly to all code-generating LLMs. The "I see the problem, let me fix it" rationalization is especially common in models trained on Stack Overflow patterns where answers jump directly to solutions. The 3+ fix escalation threshold suggests this was calibrated from observing real failure cascades.

## Layering

### Layer Depth
First-order interception for the fix-before-understanding failure mode. The user-signal detection (lines 234-243) adds a second layer that catches failures the LLM's self-monitoring misses.

### Related Interceptions
- Debugging Iron Law ("NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST")
- TDD integration (Phase 4, Step 1: "Create Failing Test Case" -- uses superpowers:test-driven-development)
- Verification-before-completion (prevents claiming a fix worked without evidence)
- Spirit-vs-letter preemption (line 16)

### Guards Pattern
Guards the 4-phase debugging process from being collapsed into a single "see error, fix error" step. Specifically protects Phase 1 (Root Cause Investigation) from being skipped.

### Based On Assumption
LLMs default to pattern-matching symptoms to solutions rather than performing systematic investigation. The framework assumes this is both a training-data artifact (Stack Overflow answers skip investigation) and an inherent limitation of the LLM's reasoning process.

## Effectiveness

### Evidence of Effectiveness
The framework includes real-world impact metrics: "First-time fix rate: 95% vs 40%. New bugs introduced: Near zero vs common" (lines 295-296). The user-signal section provides a feedback mechanism that catches cases where the LLM's self-monitoring fails.

### Potential Weaknesses
1. The user-signal detection depends on the LLM recognizing frustration patterns, which may be unreliable.
2. The 3+ fix threshold is a fixed heuristic that may be too generous (could allow 2 bad fixes before escalating).
3. No interception for the case where the LLM performs a superficial root cause analysis and then proceeds with fixes -- the gate checks phase completion, not quality.

### Comparable Approaches
Few agentic frameworks include systematic debugging processes. Most rely on the LLM's pretrained debugging ability. Superpowers' approach of treating debugging as a multi-phase gated process with explicit anti-rationalization is distinctive.
