# Assumption: A Solo Developer (or Small Team Acting as Solo) Owns the Workflow

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: development-workflow
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/.gitignore (per Phase 1 report: ignores `.taskmaster/state.json`, `.taskmaster/tasks/*.json`)
- **Lines**: --
- **Quote**:
> (`.taskmaster/state/*.json` and `.taskmaster/tasks/*.json` are ignored — non-committed local state — implying a single-user / single-machine ownership of the workflow state.)

### Supporting Evidence
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 282-296 — TodoWrite-driven concurrency rule "Only ONE task should be `in_progress` at a time unless: ..." — singular-actor framing.
- **File**: prd-taskmaster/.taskmaster/scripts/execution-state.py, Lines 11-29 — single state file (`execution-state.json`); no per-user / per-actor scoping.
- **File**: prd-taskmaster/script.py, Lines 717, 800, 919 — all state files (time-tracking, accuracy, execution-state) are project-level, not user-level. Two devs working concurrently would race.
- **File**: prd-taskmaster/templates/taskmaster-prd-comprehensive.md, Lines 644, 671, 681, 695, 703, 715, 722, 727 — task ownership is assigned ("Owner: Backend team / Frontend team / Full-stack team / QA team / Security team / All teams") but the framework provides no role-routing in `script.py` or `SKILL.md`. The owners exist as documentation, not as workflow primitives.
- **File**: prd-taskmaster/reference/validation-checklist.md, Lines 252-265 — manual validation checklist names stakeholders (Engineering / Product / Design / QA / Support) but doesn't gate progress on their sign-offs.

## The Assumption

PRD-Taskmaster's runtime workflow is built for a single agent acting on behalf of a single user, with no notion of multi-actor coordination. State files live at project scope without per-actor scoping. The framework presents stakeholder roles in the PRD template (Engineering / Product / Design / QA / Support) but treats them as labels, not as workflow gates. The "Always parallelize when possible" + "branch per task" pattern still presumes a single coordinator (the agent + its user) directing the parallelism.

## Why This Is an Assumption

This is the natural fit for hobbyist / solo-engineer / vibe-coder workflows but does not match team realities. A team-oriented framework would (a) maintain per-actor state, (b) gate task transitions on multi-actor sign-offs, (c) support handoff between actors mid-task, (d) prevent two actors from running the skill simultaneously. PRD-Taskmaster does none of these. The README's positioning ("Maybe Not For You If: You work in a strict corporate environment", README:307) acknowledges the narrowness.

## Implications

- Two engineers running the skill in the same repo simultaneously will race on `.taskmaster/state/execution-state.json` — last-writer wins, no warning.
- The PRD template's "Owner: Backend team" labels are advisory; the agent does not check if the actor running task 1.1 is "Backend team" before executing.
- Stakeholder review (validation-checklist.md:252-265) is suggested but not enforced — the PRD can pass automated validation without any of the named stakeholders having reviewed it.
- The "USER-TEST every 5 tasks" gate is single-user — the framework does not coordinate among multiple users at this checkpoint.
- The workflow scales to a team-of-one + AI-agent model better than to a team-of-N + AI-agent model.

## Dependencies and Conflicts

### Depends On
- One user runs the skill in a given project.
- State writes are not concurrent.
- Stakeholder reviews happen out-of-band (e.g., in code review tools), not within the skill.
- Role assignments in the PRD are documentary, not enforced.

### Conflicts With
- Multi-developer / multi-agent collaboration frameworks.
- Frameworks with per-actor authentication and audit trails.
- Strict corporate / regulated environments where role separation of duty matters.

### Related Patterns
- Filesystem-as-state-machine assumes single-writer.
- TodoWrite-driven progress tracking (CLAUDE.md.template:282-296) is single-user-shaped.

### Related Interceptions
- None — there are no interceptions guarding against multi-actor races.

### Theory Linkage
- **autonomy-theory** (graduated-autonomy): the autonomy model is single-user — the agent is autonomous on behalf of one human.
- **quality-theory** (process-correct): "good process" is defined for a solo workflow; multi-actor sign-offs are stakeholder-checklists, not process gates.
- **threat-model**: by absence — coordinated multi-actor adversarial scenarios (e.g., one user tampering with another's state file) are not modeled.
