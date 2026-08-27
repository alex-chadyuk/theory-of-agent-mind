# Interception: "Later Can Scaffold For Itself"

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: thought
- **Target Failure Mode**: Speculative scaffolding — the agent reasons "I'll set up the structure/boilerplate now so it's ready for the future feature," producing infrastructure for work that may never happen
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 45
- **Quote**:
> - No boilerplate, no scaffolding "for later", later can scaffold for itself.

## The Interception

### Trigger
The forward-looking reasoning move: "I should add a base class / empty module / plugin slot / settings file now, so adding X later is easy." The thought is recognized by its temporal marker — building for a future turn rather than the present request.

### Redirect
Build only what the present request needs. The rule reframes the future self/agent as fully capable: "later can scaffold for itself." The deferred work is reassigned to a deferred actor who has more information than the present agent.

### Mechanism
Inline prompt text. Its rhetorical device is the personification of "later" as an autonomous agent — this converts an abstract YAGNI principle into a concrete reassignment ("not my job, it's later's job") the model can act on.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent ships empty handler stubs, a `plugins/` directory with a README, a config schema with unused keys, an event bus with one event. None is exercised; all must be read, maintained, and reasoned about by every future reader. The framework's theory-of-failure (ponytail.md:20) names "scaffolds speculative abstractions" and "writes 120-line infrastructure classes for unmeasured problems" as core over-build behaviors.

### How Common Is This Failure
Treated as a default LLM tendency — listed in the core Rules, not as an edge case. "No boilerplate nobody asked for" survives compression into AGENTS.md:18 and the hook fallback (ponytail-instructions.js:54), marking it load-bearing.

### Model Specificity
Calibrated for Claude-class instruction-followers (see llama3.2 non-transfer, results/2026-06-15-llama3.2-local.md).

## Layering

### Layer Depth
First-order. Catches the "prepare for the future" design thought.

### Related Interceptions
- `ponytail--thought--no-abstraction-without-second-implementation` (the abstraction sibling in the same Rules bullet cluster)
- `ponytail--attention-director--ladder-as-precode-checklist` (rung 1 YAGNI)

### Guards Pattern
Guards the ladder's rung-1 YAGNI gate against the temporal variant of over-build (building for future time rather than future variety).

### Based On Assumption
A future agent/turn is at least as capable as the present one and will have *more* context, so deferring scaffolding strictly dominates pre-building it. Also: most "for later" structure is never used, so its expected value is negative.

## Effectiveness

### Evidence of Effectiveness
The v4-hardening file-count results (results/2026-06-12-v4-hardening-vs-caveman.md:33-37) show ponytail shipping 1-file solutions where the control shipped 8-13 files — the file explosion that "scaffolding for later" produces is absent. Extension-phase results (:48-52) show ponytail extended at 41/55 lines changed vs control's 378/737, evidence that *not* pre-scaffolding did not make later work expensive — it made it cheaper.

### Potential Weaknesses
The "When NOT to be lazy" carve-out does not explicitly cover scaffolding, so an agent could argue a particular seam is "requested" or safety-relevant. Like all prompt-suasion interceptions, no structural enforcement exists. An agent that mis-predicts that "later" will be expensive may rationalize pre-scaffolding.

### Comparable Approaches
This is the temporal face of YAGNI. KB workflow frameworks instead create explicit planning/design artifacts that *legitimize* forward structure; ponytail suppresses it.
