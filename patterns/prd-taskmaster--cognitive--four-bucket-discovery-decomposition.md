# Pattern: Four-Bucket Discovery Decomposition

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: cognitive
- **Pattern Type**: decomposition
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 89–115
- **Quote**:
> ### Step 4: Discovery Questions
>
> Ask detailed questions to build comprehensive PRD. Use AskUserQuestion for structured input.
>
> **Essential (5):**
> 1. What problem does this solve? (user pain point, business impact)
> 2. Who is the target user/audience?
> 3. What is the proposed solution or feature?
> 4. What are the key success metrics?
> 5. What constraints exist? (technical, timeline, resources)
>
> **Technical (4):**
> 6. Existing codebase or greenfield?
> 7. Tech stack?
> 8. Integration requirements?
> 9. Performance/scale requirements?
>
> **TaskMaster-specific (3):**
> 10. Used taskmaster before?
> 11. Estimated complexity? (simple/typical/complex)
> 12. Timeline expectations?
>
> **Open-ended (1):**
> 13. Anything else? (edge cases, constraints, context)

### Additional Occurrences
- `prd-taskmaster/SKILL.md.pre-codify:227–339` — same 13 questions in prose-heavy form, with worked examples per bucket. The codification preserved the four-bucket schema verbatim while dropping the example dialogue.
- `prd-taskmaster/templates/taskmaster-prd-comprehensive.md` — the 12-section PRD template's section ordering mirrors bucket ordering (Problem/Users → Goals → Functional/NFR → Technical/Architecture → Roadmap/Timeline → Open Questions).
- `prd-taskmaster/script.py:cmd_validate_prd` (lines 265–449) — the 13 validation checks are partitioned into "required (×9)" + "taskmaster-specific (×4)" categories that map back onto the discovery buckets, not onto the PRD section list.

## Pattern Description

Before any artifact is generated, the agent decomposes the user's open-ended PRD request into **four cognitively distinct buckets** of structured questions: (1) **Essential** — problem, user, solution, metrics, constraints; (2) **Technical** — codebase, stack, integration, NFRs; (3) **Taskmaster-specific** — taskmaster familiarity, complexity, timeline; (4) **Open-ended** — anything else. Each bucket addresses a different *kind* of unknown: essentials are product-shape, technicals are implementation-shape, taskmaster-specifics are downstream-tooling-shape, and open-ended is residual-unknowns-shape.

This is not a flat questionnaire. The buckets reflect the framework's belief that PRD failures fall into typed categories (vague problem → bad goals; missing tech context → unbuildable specs; missing taskmaster context → bad task breakdown), and that the agent should interrogate each category independently rather than generating questions ad hoc.

The decomposition feeds three downstream artifacts: the PRD body (essentials + technical), the task-count calculation and validation rubric (taskmaster-specific), and the placeholder substitutions for `CLAUDE.md.template` (technical: `{{TECH_STACK}}`, `{{ARCHITECTURE_OVERVIEW}}`, `{{KEY_DEPENDENCIES}}`, `{{TEST_COMMAND}}`).

## Underlying Theory

The framework's slogan ("Planning is 95% of the work") is operationalized via the belief that *the granularity of upstream questioning determines the testability of downstream specs*. A single "tell me what you want" prompt produces vague PRDs; a partitioned questionnaire forces the user to reify the four kinds of context the framework cannot infer. The buckets are calibrated to the framework's known failure modes: vague-language penalty (Essentials: success metrics), unbuildable specs (Technical: stack), task-count miscalibration (Taskmaster: complexity).

Without this decomposition, the agent would either (a) ask one mega-question and accept handwave answers, or (b) ask questions in narrative order, missing categories the user didn't volunteer. Bucketing forces *category coverage* rather than *narrative coverage*.

## Mechanism

### Structure
1. After Step 3 (taskmaster gate passes), the agent enters discovery.
2. The agent walks the four buckets in fixed order: Essential (5 Q) → Technical (4 Q) → Taskmaster (3 Q) → Open-ended (1 Q).
3. Each question is delivered through `AskUserQuestion` (declared in `SKILL.md` frontmatter `allowed-tools`), giving structured input rather than free chat.
4. If the user gives minimal answers, the agent applies "smart defaults" and **documents the assumption** explicitly in the PRD (`SKILL.md:114`).
5. Bucket answers are then mapped to PRD sections in Step 6.

### Enforcement
- Skill prompt names the buckets, counts, and questions verbatim.
- Validation engine (`script.py:cmd_validate_prd`) checks that bucket-derived content survives PRD generation: e.g. Check 4 ("Goals have SMART metrics") tests that the Essentials bucket's "key success metrics" answer became a measurable goal.
- The pre-codify version (37.5 KB) included worked example answers per bucket; the codified version trusts the agent to generate examples on the fly.

### Variations
- **Comprehensive vs. minimal template** (`script.py:cmd_load_template`): the comprehensive template expects all four buckets to be filled; the minimal template collapses Technical and Taskmaster into "Technical Notes" but still requires Essentials.
- **Existing-PRD branch**: when a PRD is already present (Step 2), the agent skips the four-bucket interview and instead routes via a 4-option fan-out (execute / update / replace / review). Discovery is bypassed entirely.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--user-interaction--user-knows-tech-stack` (expected): assumes the user can answer technical-bucket questions about stack, codebase, integration.
- `prd-taskmaster--llm-behavior--smart-defaults-trustworthy` (expected): the "use best guesses and document assumptions" fallback assumes the LLM's defaults are reasonable when the user under-specifies.
- `prd-taskmaster--agent-capability--ask-user-question-available` (expected): the AskUserQuestion tool is presumed available in the host harness.

### Protected By Interceptions
- Vague-word interception (`script.py:VAGUE_WORDS`, lines 95–105): catches the case where a bucket answer like "make it fast" survives into the PRD. The downstream regex penalty is the structural enforcement that keeps decomposition honest.
- "Strongly recommend fixing if NEEDS_WORK" (SKILL.md:163): forces re-discovery if validation fails the buckets it cares about.

### Composes With Patterns
- `prd-taskmaster--cognitive--goal-backward-smart-metrics` — the Essentials bucket's "key success metrics" question is the entry point for goal-backward reasoning.
- `prd-taskmaster--organizational--artifact-cascade-prd-to-tasks` — bucket answers narrow the PRD; the PRD narrows the task list.
- `prd-taskmaster--organizational--pipeline-twelve-step` — the four-bucket discovery is Step 4 of 12.

### Instances Across Frameworks
- **BMAD**: uses elicitation loops with multiple personas asking questions; not category-partitioned, more conversational.
- **OpenSpec**: uses `propose` workflow that asks for change description but doesn't partition into buckets; relies on the artifact graph to surface missing context.
- **Spec Kit**: `/specify` collects requirements in one phase, `/plan` collects technical in another — the *temporal* equivalent of PRD-Taskmaster's four-bucket spatial partitioning.

### Theory Linkage
Implements a **specification-theory** position toward `formal-translation`: human intent is translated into specs through a fixed taxonomy of question types, not through open-ended dialogue. Differs from BMAD's `collaborative-discovery` interview style by pre-defining what categories of unknown the agent must close before generating an artifact.

## Economic Attributes
- **Cost Tier**: medium — 13 forced AskUserQuestion roundtrips before any artifact exists. The pre-codify version had ~50% more, suggesting active calibration against user friction.
- **When to Skip**: existing-PRD branch skips discovery entirely; the minimal template (chosen by user signal in Q11 "complexity: simple") collapses Technical and Taskmaster buckets.
- **Tradeoff**: 13 questions of upfront friction in exchange for category coverage and validation-rubric compliance. The framework explicitly bets that this friction is recovered downstream by avoided rework.
