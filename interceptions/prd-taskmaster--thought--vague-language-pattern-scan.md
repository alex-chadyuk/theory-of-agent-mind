# Interception: Vague-Language Pattern Scan (15-Word Regex Penalty)

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0
- **Type**: thought
- **Target Failure Mode**: LLM emitting plausible-sounding but unmeasurable adjectives ("fast", "secure", "scalable", "user-friendly") in place of quantified, testable acceptance criteria
- **Delivery Mechanism**: structural-constraint (regex scan in `script.py`) + prompt-text (validation-checklist documentation)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/script.py`
- **Lines**: 95-105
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

- **File**: `prd-taskmaster/script.py`
- **Lines**: 451-459, 472
- **Quote**:
> # ─── Vague language warnings ─────────────────────────────────────────
> all_vague = VAGUE_PATTERN.findall(text)
> vague_penalty = min(len(all_vague), 5)
> for match in set(all_vague):
>     warnings.append({
>         "type": "vague_language",
>         "term": match,
>         "suggestion": f"Replace '{match}' with a specific, measurable target",
>     })
> ...
> score -= vague_penalty  # deduct for vague language

- **File**: `prd-taskmaster/reference/validation-checklist.md`
- **Lines**: 87-120
- **Quote**:
> ### Vague Language Warnings
> **Pattern:** Detect vague adjectives/adverbs
> - ⚠️ **"should be fast"**
>   - Suggestion: Replace with specific metric (e.g., "< 200ms p95")
> - ⚠️ **"should be secure"**
>   - Suggestion: Specify security controls (authentication method, encryption, etc.)
> ...
> Without accompanying numbers or specific criteria

## The Interception

### Trigger
Pattern-matched. The `cmd_validate_prd` subcommand runs over the PRD text at Step 7. Any token in the 15-word list triggers a warning and a 1-point penalty (capped at 5 total). The optional `should be |must be |needs to be ` prefix in the regex catches the canonical PRD-vague construction without requiring it.

### Redirect
- Each match emits a warning entry: `{"type": "vague_language", "term": <word>, "suggestion": "Replace '<word>' with a specific, measurable target"}`.
- Cumulative penalty reduces the PRD's numeric score, potentially dropping it below the NEEDS_WORK threshold (75%).
- The validation-checklist reference provides concrete substitutions (e.g. "fast" → "< 200ms p95"; "user-friendly" → "click count, time to complete").
- Step 7's AI-judgment block instructs the agent to offer the user three options: proceed / auto-fix / manual fix.

### Mechanism
A two-layer interception:
1. **Structural (deterministic)**: `re.findall` over the PRD text — the agent cannot evade this by clever phrasing. The regex specifically matches the *bare word* (with or without the modal prefix), so paraphrases like "should be highly performant" are still caught. Word boundaries (`\b`) prevent false positives on substrings.
2. **Documentary (advisory)**: `reference/validation-checklist.md` lines 87-120 list the same 15 words with specific suggested replacements, giving the agent concrete remediation patterns when prompted to fix.

The 5-point cap is notable: a long PRD with many vague terms is penalised the same as a short one with five — the framework treats the *presence* of vague language as the failure, not its volume.

## Failure Mode Analysis

### What Goes Wrong Without This
LLMs default to qualitative adjectives when quantitative targets are unspecified. A PRD reading "the system should be fast and scalable" is technically responsive but defines no test the implementation can pass or fail. Downstream, this propagates into Taskmaster-generated tasks ("Make API fast"), then into implementations that are "done" by inspection, then into validation rounds where neither the agent nor the human has a falsifiable claim to check. The framework's **outcome-correct quality theory** depends on *testable* acceptance criteria; vague language defeats it before any code is written.

### How Common Is This Failure
Pervasive in LLM-generated requirements. The Phase 1 framework report identifies vague-spec generation as the framework's top-ranked failure mode (Theory of Agent Failure §1). The hardcoded list reflects the most common offenders: "secure" and "scalable" especially are textbook LLM-PRD filler.

### Model Specificity
All instruction-tuned models. Particularly common in models that have been RLHF'd to produce "complete-looking" outputs — they fill perceived gaps with the safest plausible phrasing. The 15 words are essentially the most-rewarded vague-but-positive descriptors in RLHF corpora.

## Layering

### Layer Depth
First-order on the output (catches the vague text in PRD), but acts as a **meta-interception against premature closure** — the agent cannot declare the PRD "done" while the score is below 75% without explicit user override. The vague-language penalty is one of the easier ways to drop into NEEDS_WORK territory, so it functions as a forcing function for re-revision.

### Related Interceptions
- `prd-taskmaster--priority-override--needs-work-soft-gate` — the NEEDS_WORK threshold is the consequential gate this interception feeds into
- The SKILL.md "Tips" section line *"Quantify goals: not 'improve UX' but 'increase NPS from 45 to 60'"* is the positive-framing twin of this regex penalty (encouragement rather than detection); not catalogued as a separate interception because it is advisory, not enforced
- The advisory counterpart in `reference/validation-checklist.md` lines 87-120 lists the same 15 words with replacement suggestions; not catalogued as a separate interception because it shares trigger and target with this entry

### Guards Pattern
- `outcome-correct` quality theory — every interception that pushes specifications toward measurability
- `goal-reasoning` cognitive pattern — vague goals cannot be backward-chained; quantified goals can
- `artifact-cascade` organizational pattern — a vague PRD corrupts every downstream artifact (tasks, tests, validation)

### Based On Assumption
- `prd-taskmaster--llm-behavior--vague-language-as-failure-signal` — the closed 15-word list is essentially the framework's enumeration of the most-RLHF-rewarded vague-positive descriptors that LLMs are most likely to emit as filler
- `prd-taskmaster--user-interaction--user-is-technical-engineer-author` — the engineer audience expects numbers, not adjectives, so quantification is appropriate
- This interception assumes (without a dedicated assumption entry) that **measurability is a prerequisite of correctness for engineer-targeted specs** — vague specs cannot be backward-chained into testable acceptance criteria

## Effectiveness

### Evidence of Effectiveness
- **Hardcoded list with 16 entries** (rather than an open-ended heuristic) — high specificity, no false-positive ambiguity. Each entry survived authorial selection.
- **Cap at 5** prevents runaway penalty; consistent with grading scheme that has 60-point max — vague penalty can move grade by ~8%, enough to drop EXCELLENT (91%+) to GOOD (83%+) or push GOOD into NEEDS_WORK territory.
- **Suggested replacements** exist in the reference checklist with specific examples — gives the agent something concrete to substitute.
- **Word boundaries and modal-prefix tolerance** in the regex — engineered to catch paraphrases that would slip past a literal substring search.
- **Self-evident output**: warnings are structured (`type`, `term`, `suggestion`) so the agent can mechanically remediate.

### Potential Weaknesses
- **Word list is closed** — words not in the list pass freely. Common offenders not listed: "robust", "intuitive", "modern", "powerful", "reliable", "seamless". An LLM that has learned the framework's list would substitute these synonyms.
- **No semantic check** — the regex flags "secure" even in legitimate contexts ("the secure connection between A and B"). False positives may train the agent to *avoid the words* rather than *quantify the claims*.
- **Cap at 5 weakens enforcement on long PRDs** — a 50-page document with 50 vague terms has the same penalty as one with 5. Vague-density is not measured.
- **Penalty alone, no block** — even a NEEDS_WORK PRD can be carried forward if the user picks "Proceed with current PRD" at Step 7 (this is by design; see `priority-override--needs-work-soft-gate`).
- **No threshold per-section** — a single section could be entirely vague, but if the rest of the PRD is concrete, the document still passes.

### Comparable Approaches
- BMAD's `thought--anti-bias-semantic-clustering-countermeasure` operates on a similar premise but uses semantic clustering rather than a closed word list.
- Get-Shit-Done has a "specificity self-test" that requires quantification on every claim.
- Spec Kit relies on Constitution-driven verification rather than text-pattern scanning.
- The closest peer is Cursor Rules' lint-on-prompt approach — both are deterministic regex-style interceptors.
- The 15-word list approach is more *brittle* but more *legible* than semantic alternatives — a human can read the list and predict exactly what will be flagged.
