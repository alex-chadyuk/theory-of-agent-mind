# Assumption: The Deliverable Is Code, Not Process Artifacts

## Metadata
- **Framework**: Ponytail
- **Category**: development-workflow
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: skills/ponytail/SKILL.md
- **Lines**: 53-54
- **Quote**:
> Code first. Then at most three short lines: what was skipped, when to add it. No essays, no feature tours, no design notes.

### Supporting Evidence
- **Structural absence**: There are no phases, gates, planning documents, design-doc templates, ticket formats, or workflow stages anywhere in the framework. The framework report (frameworks/ponytail.md:14-15) states ponytail "is not an SDLC orchestrator: it adds no phases, gates, or workflow stages."
- **File**: skills/ponytail/SKILL.md, Lines 54 — "No essays, no feature tours, no design notes." Process artifacts (design notes) are explicitly named as things *not* to produce.
- **File**: README.md, Lines 38-41 — the deliverable shown is literally `<input type="date">` — code, with a one-line comment.
- **File**: skills/ponytail-review/SKILL.md / ponytail-audit/SKILL.md — even the "process" skills output a *list of code edits*, not a workflow artifact.

## The Assumption

The framework assumes the unit of work is *code* and the deliverable is *working code* — not design documents, plans, tickets, ADRs, or process artifacts. The agent's job is to produce the shortest working diff; everything else (explanation, design notes, feature tours) is overhead to be suppressed. There is no notion of producing a planning document before code, or a report as a primary output, except where the user explicitly asks for one.

## Why This Is an Assumption

Most workflow/SDLC frameworks treat process artifacts (plans, specs, design docs, phase outputs) as first-class deliverables and sequence them deliberately. Ponytail assumes the opposite: code is the only deliverable that matters, and process artifacts are at best ceremony, at worst the "design notes" it forbids. A framework making the opposite assumption would mandate a plan-before-code step or require documented decisions. Ponytail's bet is that for its target work (everyday coding tasks), the shortest path from request to working code is the right path, and inserting artifact-production steps is itself a form of over-building applied to the *process*.

## Implications

- No planning phase, no design-doc step — the agent goes from request to code, surfacing decisions inline rather than in a separate artifact.
- The review/audit/debt skills produce *findings about code*, not workflow stages — they are one-shot reports, not gates.
- The one durable non-code artifact the framework tolerates is the in-code `ponytail:` marker (and the optionally-persisted debt ledger), which lives *in* the code rather than alongside it.
- A team that needs design docs or ADRs gets none from ponytail; it must add that process itself.

## Dependencies and Conflicts

### Depends On
- The user is technical and reads code (process artifacts would be needed for non-code-readers)
- State is externalized into the codebase (markers) rather than into process documents

### Conflicts With
- Every SDLC/orchestration framework that produces plans, specs, and phase artifacts
- Frameworks where a plan or design doc is a required gate

### Related Patterns
- Output-cap pattern (suppresses the prose that would become design notes)
- In-code marker convention (the only sanctioned standing artifact)

### Related Interceptions
- The anti-prose output cap intercepts the agent's tendency to produce design-note-like explanation

### Theory Linkage
- Identifies ponytail as a *constraint, not a process*: it has no theory of software-delivery *stages*, only a theory of what each unit of code-output should look like.
