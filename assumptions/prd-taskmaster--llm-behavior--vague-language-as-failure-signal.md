# Assumption: Vague Language Is the Primary Predictor of LLM-Generated Failure

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/script.py
- **Lines**: 95-105, 451-467
- **Quote**:
> VAGUE_WORDS = [
>     "fast", "quick", "slow", "good", "bad", "poor",
>     "user-friendly", "easy", "simple", "secure", "safe",
>     "scalable", "flexible", "performant", "efficient",
> ]
>
> VAGUE_PATTERN = re.compile(
>     r'\b(?:should\s+be\s+|must\s+be\s+|needs?\s+to\s+be\s+)?'
>     r'(' + '|'.join(VAGUE_WORDS) + r')\b',
>     re.IGNORECASE
> )

### Supporting Evidence
- **File**: prd-taskmaster/script.py, Lines 340-352 — Check 6 ("Functional requirements are testable") fails outright if `VAGUE_PATTERN` matches anywhere in the requirements section.
- **File**: prd-taskmaster/script.py, Lines 451-459 — Penalty: `vague_penalty = min(len(all_vague), 5)`; the score is reduced by up to 5 points just for vague-word presence.
- **File**: prd-taskmaster/reference/validation-checklist.md, Lines 87-120 — A standalone "Vague Language Warnings" section enumerates the same words with corrective suggestions ("Replace with `< 200ms p95`", "Define UX criteria (click count, time to complete, etc.)").
- **File**: prd-taskmaster/reference/taskmaster-integration-guide.md, Lines 47-56 — "Bad PRD: 'API should be fast' → Task: 'Make API faster' → Implementation: Vague, unmeasurable, unclear" — a worked-example claim that the chain breaks at vague language.
- **File**: prd-taskmaster/templates/CLAUDE.md.template — does not enforce vague-language scanning at run-time (the gate is upstream in PRD validation, not at task-execution time).

## The Assumption

PRD-Taskmaster assumes that vague adjectives — `fast`, `good`, `secure`, `scalable`, etc. — are the primary failure mode that propagates from PRD into implementation, that this failure is detectable by a closed-list regex, and that catching them at PRD time is the right place to intervene. The framework has effectively codified its own theory of LLM specification-failure: ambiguity is virally amplified through Taskmaster's prompt → tasks chain, so the upstream document must be ambiguity-free.

## Why This Is an Assumption

This is a strong empirical claim about how LLM-driven implementations fail: that the bottleneck is *spec ambiguity* rather than (a) implementation skill, (b) test discipline, (c) tooling failures, (d) drift over context length. A framework that didn't make this assumption would either treat vague language as one warning among many, or invest its detection budget elsewhere (e.g., test coverage, dependency cycles, code-review patterns). PRD-Taskmaster invests its single hardcoded list of "fail words" specifically here. The list is also closed (15 words) and not extensible without code edit — a strong commitment that THESE are the words that matter.

## Implications

- The PRD validator will mark a 60-page rigorous PRD as `NEEDS_WORK` if the prose contains "user-friendly" five times — vague-word count is decoupled from semantic accuracy.
- Authors are incentivized to use synonyms that aren't on the list (e.g. "intuitive" instead of "user-friendly", "snappy" instead of "fast"); the regex doesn't catch that.
- The same word in numeric context ("response time should be fast (< 200ms)") will still fire the regex because the qualifier `should be` precedes `fast`.
- The vague-word list is the ONLY content-quality scorecard the framework runs — it does not check for missing fields, ambiguous user-roles, or contradictory requirements.
- The framework does not extend the list with domain-specific vague terms (e.g., "robust", "modern", "best-in-class") — its list reflects what the authors found in their own PRDs.

## Dependencies and Conflicts

### Depends On
- Vague language is detectable by closed-list lexical match.
- Authors will accept regex-based feedback as actionable.
- The downstream LLM (writing tasks/code) actually IS confused by these words rather than able to disambiguate from context.

### Conflicts With
- LLM behavior research suggesting modern models can disambiguate "fast" given other quantitative context.
- Frameworks that allow vague language with mandatory quantification elsewhere.
- Frameworks that detect vagueness via semantic/embedding similarity rather than regex.

### Related Patterns
- The validator's grading thresholds (91/83/75%) treat vague-word penalty as one of several deductions.
- Pre-PRD discovery questions ("Quantify goals: not 'improve UX' but 'increase NPS from 45 to 60'", SKILL.md:299) reinforce this anti-vagueness norm.

### Related Interceptions
- VAGUE_PATTERN regex is itself a *thought interception* — it intervenes before the PRD is shipped to Taskmaster.
- The "Replace `<word>` with a specific, measurable target" auto-suggestion in `warnings` (script.py:454-459).

### Theory Linkage
- **error-theory** (architectural): the framework attributes failure to a content-shaped property (specification ambiguity) rather than to LLM psychology (rationalization, sycophancy).
- **specification-theory** (formal-translation): the framework views the PRD as a formal artifact; vagueness is a defect class to be lexically eliminated.
- **quality-theory** (process-correct): vague-word absence is the criterion, not vague-word *meaning* — it is process-shaped quality, not outcome-shaped.
