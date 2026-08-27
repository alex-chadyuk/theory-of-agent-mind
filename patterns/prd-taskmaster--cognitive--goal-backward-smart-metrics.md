# Pattern: Goal-Backward SMART Metrics

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: cognitive
- **Pattern Type**: goal-reasoning
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/script.py`
- **Lines**: 308–322
- **Quote**:
> # Check 4: Goals have SMART metrics
> goals_section = get_section_content(text, "Goals")
> has_smart = bool(re.search(
>     r'(metric|baseline|target|timeframe|measurement)',
>     goals_section, re.IGNORECASE
> ))
> checks.append({
>     "id": 4,
>     "category": "required",
>     "name": "Goals have SMART metrics",
>     "passed": has_smart,
>     "detail": "SMART elements found" if has_smart else "Goals lack measurable metrics",
>     "points": 5,
> })

### Additional Occurrences
- `prd-taskmaster/script.py:323–338` — Check 5 ("User stories have acceptance criteria (min 3)") tests that every story has at least 3 checkbox-style criteria, applying goal-backward reasoning at the story level.
- `prd-taskmaster/script.py:354–366` — Check 7 ("Requirements have priority labels") forces ranked goals (Must/Should/Could or P0/P1/P2), rejecting flat goal lists.
- `prd-taskmaster/script.py:396–409` — Check 10 ("Non-functional requirements have specific targets") regex-checks for `\d+\s*(ms|seconds?|minutes?|%|MB|GB|requests?/s)` — quantification is mandatory.
- `prd-taskmaster/SKILL.md:299` — "Quantify goals: not 'improve UX' but 'increase NPS from 45 to 60'" — the explicit prompt-level encoding.
- `prd-taskmaster/templates/CLAUDE.md.template:181–199` — `blind-validator` agent is described as the goal-backward gate at execution time: it checks "Acceptance criteria satisfied" and "No deviation from spec" without seeing the implementation.
- `prd-taskmaster/reference/validation-checklist.md` (Section 11) — manual-validation checklist enumerates the SMART criteria as human-review gates.

## Pattern Description

The framework forces the agent to specify goals **backward from measurable outcomes** rather than forward from feature ideas. A goal is not "improve user experience"; it is "increase NPS from 45 to 60 within 90 days of launch." A user story is not complete until it has at least 3 checkbox acceptance criteria. A non-functional requirement is not valid until it has a quantified target with a unit.

The pattern is enforced at four levels:
1. **Goals** must contain SMART markers (metric / baseline / target / timeframe / measurement).
2. **User stories** must have ≥3 acceptance criteria (`- [ ]` checkboxes).
3. **Requirements** must carry priority labels (Must/Should/Could or P0/P1/P2).
4. **NFRs** must contain quantified units (ms / seconds / minutes / % / MB / GB / requests/s).

At execution time, the `blind-validator` agent (described in `CLAUDE.md.template`) performs a runtime goal-backward check: it reads the PRD requirements and tests the implementation *against* the criteria, without seeing the implementation code. This isolates the "did the result match the goal?" question from "is the code clean?".

The pattern's signature move is **rejecting goal language that cannot be tested**. The vague-word regex (`fast`, `quick`, `secure`, `scalable`) backs this up: any goal expressed in those terms incurs a penalty.

## Underlying Theory

The framework's belief is that LLMs (and humans) systematically generate goals in narrative form ("make the app better") rather than measurable form ("increase retention from X to Y"), and that narrative goals propagate as un-testable through the entire pipeline — into tasks, into implementations, and into validation, where they ultimately fail silently because nothing can be falsified.

By forcing the upstream goal to be measurable, the framework engineers a downstream property: every implementation has a falsifiable success criterion. The blind-validator can run a goal-backward check because the goal is a number; it cannot do this for "improve UX."

The 3-acceptance-criteria minimum reflects a deeper assumption: a single criterion is rarely enough to pin down a feature's behavior under edge cases. Three forces the agent to consider at minimum {happy path, error case, edge case} or equivalent.

The framework treats the **goal-backward chain** (success metric → acceptance criterion → test → implementation → validator) as the load-bearing thread of the pipeline. Every quality gate (validator scoring, blind-validator) tightens this thread.

## Mechanism

### Structure
1. **Discovery**: Bucket-1 question "What are the key success metrics?" surfaces the measurable goal.
2. **PRD generation**: Goal is written into the Goals section with SMART markers.
3. **Validation (Check 4)**: Regex confirms `metric|baseline|target|timeframe|measurement` appear.
4. **Decomposition**: Goals decompose into user stories (each with ≥3 acceptance criteria) and requirements (each with priority + REQ-NNN id).
5. **NFR quantification (Check 10)**: Performance targets carry numeric units.
6. **Task generation**: Taskmaster receives a PRD where every requirement is testable; tasks inherit testability.
7. **Implementation**: TDD cycle (RED → GREEN → REFACTOR → VALIDATE) writes the goal-backward test first.
8. **Blind validation**: blind-validator reads the PRD, tests the implementation, reports pass/fail per acceptance criterion.

### Enforcement
- **Validator regex** (Check 4, 5, 7, 10): structural enforcement — fail the check, lose points, drop the grade.
- **Vague-language penalty** (`script.py:VAGUE_PATTERN`): up to −5 points for goal language that hides quantification.
- **Grade gate** (`SKILL.md:163`): NEEDS_WORK grade triggers "strongly recommend fixing".
- **Blind-validator runtime gate** (`CLAUDE.md.template:148–159`): "Only mark complete when... Blind-Validator agent confirms compliance with PRD".
- **Prompt-level**: SKILL.md tip ("Quantify goals: not 'improve UX' but 'increase NPS from 45 to 60'").

### Variations
- **Story validation pass-through** (`script.py:335`): `passed: stories_ok or not ac_counts` — if no user stories exist (minimal template), the check passes vacuously. The framework does not insist on stories for small features, only on testable goals.
- **NFR conditional** (`script.py:406`): `passed: has_nfr_targets or not nfr_section` — NFRs are optional for features that don't have performance dimensions, but if present must be quantified.
- **MVP-vs-comprehensive trade**: minimal template requires goal quantification but elides full SMART structure; comprehensive template enforces all four levels.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--user-interaction--user-can-quantify-goals` (expected): the user can answer "What are the key success metrics?" with numbers, baselines, and targets.
- `prd-taskmaster--llm-behavior--prefers-vague-without-pressure` (expected): the LLM defaults to qualitative language unless explicitly forced to quantify.
- `prd-taskmaster--agent-capability--blind-validator-exists` (expected): a blind-validator agent is provided by the host harness (it is *not* shipped with this skill).

### Protected By Interceptions
- Vague-word regex (`script.py:95–105`) — `failure-mode-countermeasure` against qualitative drift in goals.
- "Goals have SMART metrics" check — `attention-director` toward measurability.
- Grade-NEEDS_WORK threshold (75%) — `behavioral-guardrail` against proceeding with un-quantified PRDs.

### Composes With Patterns
- `prd-taskmaster--cognitive--four-bucket-discovery-decomposition` — Bucket 1, Q4 ("key success metrics") is where SMART starts.
- `prd-taskmaster--behavioral--test-first-tdd-cycle` — TDD is the implementation of goal-backward at the code level.
- `prd-taskmaster--behavioral--verify-before-claim-blind-validator` — the runtime validator that closes the goal-backward loop.
- `prd-taskmaster--organizational--review-gate-validate-prd` — the rubric that enforces SMART structure.

### Instances Across Frameworks
- **BMAD**: `bmad--cognitive--goal-backward-acceptance-criteria` is the direct sibling pattern; both frameworks force AC-based goal definition. PRD-Taskmaster adds quantitative targets and a regex enforcer.
- **OpenSpec**: behavior-first specification (`open-spec--cognitive--behavior-first-specification`) is the analog; OpenSpec uses Given/When/Then rather than SMART metrics.
- **Spec Kit**: similar `[NEEDS CLARIFICATION]` markers for under-specified goals; less aggressive enforcement.

### Theory Linkage
Serves a **quality-theory** position toward `outcome-correct`: the framework defines "good" by whether the implementation produces the measured outcome the goal demanded, not by whether the right steps were followed. Goals are reified into testable predicates; success is the predicate evaluating true.

Also implements **specification-theory** toward `formal-translation` — the SMART rubric is a translation grammar that converts narrative product intent into formal predicates.
