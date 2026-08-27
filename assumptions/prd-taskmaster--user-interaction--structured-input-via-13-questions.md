# Assumption: Structured Discovery Through 13 Numbered Questions Yields Better PRDs

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 89-115
- **Quote**:
> ### Step 4: Discovery Questions
> Ask detailed questions to build comprehensive PRD. Use AskUserQuestion for structured input.
>
> **Essential (5):**
> 1. What problem does this solve? (user pain point, business impact)
> ...
> **Technical (4):**
> 6. Existing codebase or greenfield?
> ...
> **TaskMaster-specific (3):**
> 10. Used taskmaster before?
> ...
> **Open-ended (1):**
> 13. Anything else? (edge cases, constraints, context)
>
> **Smart defaults**: If user provides minimal answers, use best guesses and document assumptions.

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 290-455 — pre-codify expanded the 13 questions with context-prompts and example-good-answers; the codified v3 stripped the verbose framing but kept the 13-question shape.
- **File**: prd-taskmaster/README.md, Lines 31, 175-185 — "Asks 12+ detailed questions to extract everything from your brain" / "Be detailed in your answers! The more context you provide, the better the PRD."
- **File**: prd-taskmaster/SKILL.md, Line 298 — "More detail in discovery = better PRD" (a stated principle).

## The Assumption

PRD-Taskmaster assumes that 13 specific structured questions (5 essential, 4 technical, 3 taskmaster-specific, 1 open-ended) — answered through Claude Code's AskUserQuestion structured-input tool — produce sufficient information to write a comprehensive PRD. The framework also assumes the user will accept this much upfront questioning before any artifact is shown — i.e., that "5-15 minutes" of questions (per README:511) is acceptable cost.

## Why This Is an Assumption

The number 13 is itself an assumption (not 5, not 30). The 4-bucket grouping (Essential / Technical / Taskmaster-specific / Open-ended) is an assumption about what categories of information matter. The interview-then-generate sequence is an assumption against alternatives like (a) iterative co-writing where the user starts with a draft, (b) one-question-at-a-time with adaptive follow-ups, (c) document-import where the user already has a one-pager. PRD-Taskmaster is committed to "comprehensive discovery before any output", a heavyweight specification approach.

## Implications

- A user who tries to provide a one-paragraph idea and ask the skill to expand will be funneled through the 13 questions first.
- The bucket structure is itself a conceptual frame — "Taskmaster-specific (3)" implies the user's answers about Taskmaster experience are equal in weight to their answers about success metrics.
- "Smart defaults" (SKILL.md:114) is the safety valve: minimal answers → LLM infers the rest. This combined with 13-question rigor produces a curious dynamic: the framework BOTH demands comprehensive input AND tolerates almost none.
- The codification stripped the per-question example answers (pre-codify had them); the v3 version is more terse and trusts the user / LLM to know what good answers look like.
- 13 is a hard-coded number — adding a 14th question requires editing the SKILL.

## Dependencies and Conflicts

### Depends On
- User is willing to answer 13 questions before seeing any output.
- AskUserQuestion makes the questioning fast enough to not exhaust the user.
- The 4-bucket grouping reflects the actual information needed.
- "Smart defaults" rescue users who genuinely cannot answer technical questions.

### Conflicts With
- Iterative-draft frameworks (start with a stub, refine through dialogue).
- Adaptive-questioning frameworks (each question depends on the prior answer).
- Lightweight intake (1-3 questions, then expand).

### Related Patterns
- Pre-PRD discovery as upstream-investment pattern ("Planning is 95% of the work").
- 4-bucket question grouping as `organizational/artifact-cascade` setup — the answers feed directly into the comprehensive template's sections.

### Related Interceptions
- AskUserQuestion's structured options force-direct attention through the question sequence.

### Theory Linkage
- **specification-theory** (formal-translation): exhaustive upfront elicitation is the framework's preferred path from intent to artifact. Discovery-as-formality, not discovery-as-conversation.
- **quality-theory** (process-correct): the framework believes a 13-question process correlates with PRD quality, not because the answers are great but because the *process* surfaces dimensions that vibe-coding misses.
