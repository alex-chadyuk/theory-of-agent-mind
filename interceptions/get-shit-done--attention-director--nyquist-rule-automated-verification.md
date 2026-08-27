# Interception: Nyquist Rule for Automated Verification

## Metadata
- **Framework**: get-shit-done
- **Type**: attention-director
- **Target Failure Mode**: Plans with unverifiable tasks that can't be objectively confirmed
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-30

## Source Evidence

- **File**: agents/gsd-planner.md
- **Lines**: 181
- **Quote**:
> Nyquist Rule: Every `<verify>` must include an `<automated>` command. If no test exists yet, set `<automated>MISSING — Wave 0 must create {test_file} first</automated>` and create a Wave 0 task that generates the test scaffold.

### Supporting Evidence
- agents/gsd-planner.md, lines 172-179: Verify section guidance — "Good: Specific automated command that runs in < 60 seconds. Bad: 'It works', 'Looks good', manual-only verification."

## The Interception

### Trigger
Every `<verify>` element in every task. This is an unconditional rule — there are no exceptions to the requirement for an automated verification command.

### Redirect
If an automated verification command exists: include it in `<automated>` tags. If no test exists yet: set `<automated>MISSING</automated>` with a note that Wave 0 must create the test scaffold, and create a Wave 0 task to generate it. This converts a verification gap into an actionable task.

### Mechanism
Prompt text with a named rule ("Nyquist Rule") and a concrete fallback mechanism. The Nyquist name (from signal processing — sample at 2x the frequency to avoid aliasing) implies that automated verification must be at least as granular as the work itself to accurately capture its state. The MISSING fallback is particularly clever — it doesn't block planning but creates a dependency that forces test creation before execution.

## Failure Mode Analysis

### What Goes Wrong Without This
Tasks are created with vague verification ("it works," "looks good") or no automated verification at all. When the executor completes the task, it self-reports success based on subjective assessment — the exact failure mode that produces stubs and incomplete implementations. Without automated verification, the only check is the verifier agent reading code, which can miss runtime failures.

### How Common Is This Failure
Very common. LLMs naturally produce vague success criteria because they're optimized for plausible-sounding text, not testable assertions. The explicit bad examples ("It works", "Looks good") suggest these are frequently observed.

### Model Specificity
Applies to all LLMs. Vague verification is a natural language tendency, not a model-specific behavior.

## Layering

### Layer Depth
First-order attention director. Forces the planner to think about testability at planning time rather than deferring it to execution.

### Related Interceptions
- Four-level anti-stub defense (automated verification is a layer in stub detection)
- Stub detection patterns (verify commands that produce no output suggest stubs)

### Guards Pattern
- Four-level verification depth (automated verification corresponds to Levels 1-3)
- Goal-backward verification (must_haves must be verifiable, Nyquist Rule ensures they are)

### Based On Assumption
- Every transition requires verification (verification must be automated, not subjective)
- Agents default to producing stubs (automated verification catches stubs that subjective verification misses)

## Effectiveness

### Evidence of Effectiveness
The Nyquist naming gives this rule conceptual weight — it's not arbitrary but grounded in an analogy to signal processing theory. The MISSING fallback is elegant: rather than blocking the planning process, it creates a Wave 0 dependency that forces test creation before execution. This shows iterative refinement — the authors probably first tried requiring tests to exist, found this blocked planning, and evolved the MISSING mechanism.

### Potential Weaknesses
1. Some tasks genuinely resist automated verification (visual layout, UX flows)
2. The 60-second limit for verification commands may be too short for integration tests
3. Wave 0 test scaffold tasks may produce superficial tests that pass trivially

### Comparable Approaches
- Superpowers' TDD Iron Law requires tests before code but doesn't formalize verification at the planning level. GSD's Nyquist Rule operates earlier — at plan creation, not execution.
