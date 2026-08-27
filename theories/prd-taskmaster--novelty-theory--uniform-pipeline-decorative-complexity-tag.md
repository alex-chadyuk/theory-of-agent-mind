# Theory: One Pipeline for All Work — Novelty as a Decorative Label, Not a Routing Signal

## Metadata
- **Framework**: PRD-Taskmaster
- **Theory Type**: novelty-theory
- **Spectrum Position**: strongly uniform-treatment — among the most uniform of analyzed frameworks
- **Date Extracted**: 2026-05-08

## The Theory

PRD-Taskmaster believes work novelty is not a signal worth routing on. The same 12-step pipeline runs for every PRD: routine CRUD APIs, novel ML systems, internal tooling, research prototypes — all flow through the same Discovery → Generate → Validate → Parse → Execute sequence. The framework explicitly *asks* the user to self-classify complexity (Question 11: "Estimated complexity? simple/typical/complex") but uses the answer only as PRD content — the answer does not branch the workflow, modify the validation rubric, change the task-count formula (`ceil(reqs × 1.5)`, clamped [10, 40]), or alter the USER-TEST cadence. The framework's only adaptive lever is the choice between two PRD templates (comprehensive 12-section vs minimal 6-section), and that choice is offered upstream of discovery, not derived from it. The framework also has no *model tiering* — no Opus-for-discovery, Haiku-for-mechanics — substituting deterministic Python mechanics for the cheaper-model layer that BMAD, Claude Code, and Get-Shit-Done use. The combination produces a strong claim: *structural process is more important than novelty-adaptive treatment*. The framework's authors believe the same rubric, the same task formula, and the same cadence work across the full novelty spectrum because the pipeline's job is to enforce specification rigor, not to model the work.

## Spectrum Positioning

### The Spectrum
- `uniform-treatment` ←——————→ `adaptive-treatment`
  - **uniform-treatment**: one process for all work; same checks, same cadence, same effort allocation regardless of novelty.
  - **adaptive-treatment**: distinct execution modes scaled by task novelty/complexity; deeper research for unfamiliar work; lighter process for routine work.

### This Framework's Position
**Strongly uniform-treatment.** Among the analyzed frameworks, PRD-Taskmaster sits closest to the uniform extreme:

1. The 12-step pipeline runs for every PRD with no novelty-routing branches (`SKILL.md:42-256`). There is no "if novel architecture, do extra step", no "research-depth dialing", no spike-first option.
2. The 13 discovery questions are fixed — a 14th question is impossible without editing SKILL.md. The four buckets are fixed.
3. The 13 validation checks are uniform — they grade structural conformance to the comprehensive template's heading set. A novel artifact that *needs* different sections is penalized.
4. The task-count formula is uniform: 10 requirements always produce 15 tasks, regardless of whether the work is boilerplate CRUD or genuinely novel.
5. The USER-TEST cadence is uniform: every 5 tasks, regardless of complexity.
6. The two-tier PRD template (comprehensive/minimal) is the *only* novelty-aware lever, and even it is offered as a binary user choice rather than derived from work properties.
7. There is **no model tiering** — the entire SKILL.md and CLAUDE.md.template are silent on Opus/Sonnet/Haiku. The framework substitutes deterministic Python mechanics (regex, formula, JSON routing) for the cheaper-model layer that adaptive frameworks use. This is a *positive* claim: structural process > model choice.
8. The "Estimated complexity?" question (`SKILL.md:108`) is *decorative* — its answer flows into PRD prose but does not modify any downstream behavior. The framework asks but does not act on the answer.

The framework's commitment to uniformity is not absent-mindedness; it is a stance. Per `assumptions/...no-novelty-detection-uniform-process`, the absence of novelty-routing is itself a position.

### What the Opposite Would Look Like
A strongly adaptive-treatment framework (Get-Shit-Done, BMAD) would:
- Have multiple discovery depths (BMAD's persona-routing; GSD's discovery-level adaptation).
- Have multiple execution modes scaled by complexity (BMAD's Quick Flow vs Full Lifecycle).
- Have model-tier routing (cheap models for mechanical edits, expensive for planning).
- Have different validation rigor for novel vs routine work.

PRD-Taskmaster declines all four: uniform discovery, uniform pipeline, uniform model, uniform validation.

## Evidence

### Assumptions Explained
- `assumptions/prd-taskmaster--llm-behavior--no-novelty-detection-uniform-process.md` — The framework's central uniform-treatment assumption.
- `assumptions/prd-taskmaster--agent-capability--no-model-tiering-uniform-cost.md` — No model selection logic anywhere. **(Phase-3-review M3 explicitly flagged this as a positive theoretical position — "structural process > model choice" — that this entry must capture.)**
- `assumptions/prd-taskmaster--llm-behavior--model-agnostic-no-named-models.md` — No reference to Opus/Sonnet/Haiku.
- `assumptions/prd-taskmaster--development-workflow--task-count-is-1.5x-requirements.md` — Uniform formula across complexity levels.
- `assumptions/prd-taskmaster--development-workflow--standard-modern-stack-as-default.md` — The framework's biases assume standard-stack web/API work, leaking into novel-domain outputs.
- `assumptions/prd-taskmaster--development-workflow--13-checks-define-prd-quality.md` — The same 13 checks regardless of work type.

### Patterns Explained
- `patterns/prd-taskmaster--organizational--pipeline-twelve-step.md` — One pipeline for all.
- `patterns/prd-taskmaster--economic--two-tier-prd-template-investment.md` — The framework's only adaptive lever.
- `patterns/prd-taskmaster--cognitive--analogical-prd-templating.md` — Analogical reasoning *from* the 2FA worked example, applied uniformly to all PRDs.
- `patterns/prd-taskmaster--economic--uniform-model-allocation-absence.md` — The absence-as-presence: no model tiering.
- `patterns/prd-taskmaster--cognitive--resource-estimation-task-count-formula.md` — Uniform formula.

### Interceptions Explained
- The absence of novelty-aware interceptions is itself the evidence. No interception in the catalog branches on complexity, work type, or novelty signal. The 15 catalogued interceptions all run uniformly across all PRDs and execution runs.

## Explanatory Power

### What This Theory Predicts
- The framework should have **no Opus/Sonnet/Haiku references** in any artifact. **Confirmed**: 0 occurrences in SKILL.md, CLAUDE.md.template, validation-checklist, or taskmaster-integration-guide. The single mention is a placeholder string `claude-sonnet-4` in a legacy fallback config the v3 flow does not use.
- The framework should have **no research-depth dialing**. **Confirmed**: no "deep-research" skill, no "Explore" agent (referenced but not bundled).
- The framework should have **no novelty-detection mechanism**. **Confirmed**: complexity is asked but not acted upon.
- The validation rubric should be **identical** for every project. **Confirmed**: `cmd_validate_prd` runs the same 13 checks for every PRD.
- The framework should have **at most one or two adaptive levers** that are user-selected, not auto-detected. **Confirmed**: comprehensive/minimal template, autonomy-mode selection. Both are user choices, not framework inferences.

### Predictions Confirmed
All five.

### Predictions Not Yet Tested
**Falsifiable prediction (the most novel claim from this analysis)**: a future v4 will substitute *more deterministic Python mechanics* for any novelty-routing capability. If the authors face complaints that "the comprehensive template doesn't fit ML projects," they will add a *third template* (a fixed shape, not adaptive) rather than introducing novelty-detection. The framework will solve adaptivity demands by adding more discrete options, not by introducing inference. A counterexample (e.g., adding a "deep-research" subcommand that scales effort with complexity) would falsify the theory.

**Second prediction**: the framework will *never* introduce model tiering. If the authors face cost complaints, they will *reduce* token consumption (more JSON marshalling, more deferred loading) rather than route work to cheaper models. The substitution principle ("structural process > model choice") is the framework's signature.

**Third prediction**: the dogfooded `prd.md` (Agentic Arena) — a non-trivial novel project — should pass the framework's own rubric without modification. If it does, the framework's claim that uniform treatment works for novel work is supported.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| **PRD-Taskmaster** | strongly uniform-treatment (extreme end) | Same 12-step pipeline, same 13 checks, same task formula, same cadence; complexity question is decorative; no model tiering |
| Superpowers | strongly uniform-treatment | Same process for all tasks |
| Spec Kit | moderate uniform with optional depth | One pipeline; quality investment is tunable |
| Claude Code | split-spectrum: uniform safety, adaptive intelligence | Hardcoded safety floor + adaptive analytical operations |
| BMAD | adaptive-treatment, user-directed | Persona-routing; multiple lifecycle modes |
| Get-Shit-Done | strongly adaptive-treatment | Adaptive treatment by discovery level |
| OpenSpec | adaptive-treatment via profiles + expanded workflows | Core vs expanded; explore as distinct stance |

PRD-Taskmaster is at or near the extreme uniform end of the spectrum, alongside Superpowers. The combination of uniform pipeline + no model tiering + decorative-only complexity tag makes PRD-Taskmaster among the *most* uniform of all analyzed frameworks. The contrast with BMAD and Get-Shit-Done is sharp: those frameworks treat adaptive treatment as a first-class architectural commitment; PRD-Taskmaster declines.

## Interactions With Other Theories

- **Error Theory**: Architectural error theory is consistent with uniform treatment — if failures are content-shaped, the same content checks work across novelty levels. A psychological error theory would more naturally branch by novelty (more reflection on novel work).
- **Compliance Theory**: Structural compliance enables uniform treatment — JSON-routed gates work the same regardless of work type. Persuasion-compliance would more naturally adapt language to context.
- **Quality Theory**: Process-correct upstream quality is uniform-friendly (the rubric is the same). Outcome-correct downstream quality is *naturally* novelty-aware (different code passes different tests), but the framework imposes uniform USER-TEST cadence even there.
- **Specification Theory**: Formal translation through fixed templates is uniform-treatment in practice. Adaptive specification would require novelty-routing the framework declines.
- **Autonomy Theory**: Uniform treatment + graduated autonomy = the user gets to pick the rung but the framework offers the same ladder regardless of work novelty.
- **Externalization Theory**: Uniform process means the same prosthetic-cognition surfaces (JSON state, progress.md, CLAUDE.md, .taskmaster/) work for all projects — no project-type-specific state shapes. This composes well with substituting deterministic mechanics for adaptive intelligence.
