# Assumption: Imperative Voice and Numbered Steps Increase Instruction Fidelity

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 42-303
- **Quote**:
> ## Workflow (12 Steps)
> ### Step 1: Preflight & Resume Detection
> ...
> **Then proceed to Step 2.**
> ### Step 2: Detect Existing PRD
> ...
> **If no PRD found**: Proceed to Step 3.
> ### Step 3: Detect Taskmaster
> ...
> **No proceeding without taskmaster detected.**

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 73, 113, 237, 286 — pre-codify uses "FIRST ACTION", "SECOND ACTION", "CRITICAL", "MANDATORY", "NO PROCEEDING" — heavy capitalized emphasis. The codified v3 dropped most of these but preserved "**No proceeding without taskmaster detected.**" (the most-load-bearing one).
- **File**: prd-taskmaster/SKILL.md, Lines 217 — "**Pre-check**: Use Glob to check if `./CLAUDE.md` exists. If it exists, skip." — imperative, no "consider" or "you may".
- **File**: prd-taskmaster/SKILL.md, Lines 159-164 — "**AI judgment**: If warnings exist, offer user three options ... If grade is NEEDS_WORK, strongly recommend fixing before proceeding." — even the "judgment" steps are framed as imperatives.
- **File**: prd-taskmaster/SKILL.md, Lines 28-30 — "Activate when user says: PRD, product requirements, taskmaster, task-driven development. **Do NOT activate for**: API docs, test specs, project timelines, PDF creation."

## The Assumption

PRD-Taskmaster assumes the LLM follows a numbered, imperative workflow more reliably than a prose narrative or conversational guidance. The codified SKILL.md is structured as 12 numbered steps with `Then proceed to Step N` transitions, mandatory gates ("**No proceeding without taskmaster detected.**"), and bolded "AI judgment:" labels that mark exactly where discretion is allowed. This is a deliberate design choice: the pre-codify v2.0 (37 KB of prose) was compressed to ~9.6 KB of structure precisely because the authors believed structure compels adherence better than prose.

## Why This Is an Assumption

This is a claim about LLM compliance psychology: that "Step 1 / Step 2 / Step 3" with imperatives outperforms "first you should consider X, then think about Y". Some frameworks (OpenSpec, BMAD's brainstorming skills) deliberately use prose because they believe prose is better understood. The codification artifact in this repo (SKILL.md.pre-codify retained as evidence) shows the authors made this choice consciously — they had v2.0 in prose and chose to compress it to structure. The retention of "**No proceeding without taskmaster detected.**" (the only remaining heavy-emphasis line) suggests they believe this specific structural form drives fidelity at gating points.

## Implications

- All branching is encoded as conditionals on JSON state ("If `has_crash_state` is true: ..."), not as conversational discretion.
- The "AI judgment" label is used as an explicit marker — the absence of it implies a deterministic step. This becomes a meta-instruction: "treat unlabeled steps as non-discretionary".
- Codification stripped all dialog templates and emoji emphasis; the remaining structure is pure mechanism + transition labels. The authors trade expressivity for compliance.
- A failure mode is silently introduced: if the LLM misreads a transition ("proceed to Step 11" vs "proceed to Step 5"), it skips meaningful work. There is no validation that the agent reached the right step.
- The 12-step shape inherits all the strengths and weaknesses of pipeline-prompted workflows — it scales linearly with the agent's instruction-following strength.

## Dependencies and Conflicts

### Depends On
- The LLM parses numbered structure as priority-ordered.
- "Then proceed to Step N" is followed transitively without skipping.
- Imperative voice ("Use Glob to check") is honored in Claude-class models.

### Conflicts With
- Frameworks that prefer Socratic / conversational prompting (BMAD's brainstorming).
- Models that don't reliably follow N-step pipelines.
- Workflows that need adaptive ordering based on context.

### Related Patterns
- 12-step pipeline as `organizational/pipeline` pattern.
- "AI judgment:" labels as explicit-discretion-markers.
- Compression from prose (v2.0) to structure (v3.0) as a codification event.

### Related Interceptions
- "**No proceeding without taskmaster detected.**" — priority-override.
- "Then proceed to Step N" gates between numbered steps — sequential-fidelity attention-directors.

### Theory Linkage
- **compliance-theory** (structure-based): the framework explicitly believes structural compression yields better LLM compliance than persuasive prose. The codification artifact is the evidence.
- **specification-theory** (formal-translation): the meta-skill (the SKILL.md itself) is treated as a formal specification of the agent's process — a numbered procedure, not advice.
