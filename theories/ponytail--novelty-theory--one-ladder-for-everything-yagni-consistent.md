# Theory: One Ladder for Every Task — Uniform Treatment as a Downstream Consequence of YAGNI

## Metadata
- **Framework**: Ponytail
- **Theory Type**: novelty-theory
- **Spectrum Position**: strongly uniform-treatment — one ladder for every task, no task-type routing, no novelty scaling; the only "adaptation" is per-task judgment *within* a rung (rung-1 "does this need to exist") and domain-adaptive carve-outs; the uniformity is itself an instance of the framework's YAGNI
- **Date Extracted**: 2026-06-15

## The Theory

Ponytail applies one six-rung elimination ladder to every task — a typo fix, a new parser, a money path, a date picker — with no task classifier, no novelty detector, no complexity heuristic, and no per-task-type process. The single visible parameter, the intensity dial, is *user-set, not task-derived*: the user declares lite/full/ultra once, and the same ladder runs at that strength regardless of what the task is. This is the strongly-uniform end of the spectrum, and Ponytail reaches it for a reason unique among the KB's uniform frameworks: building task-routing would *itself* be over-engineering. A novelty classifier is config for a decision that rarely needs making, an abstraction over task types, speculative machinery for a problem the framework hasn't measured — exactly the over-building the framework exists to suppress. So the novelty theory is *downstream of the error theory*: uniform treatment is not a separate design conviction, it is what YAGNI produces when applied to the framework's own architecture. The minor adaptive elements that do exist are themselves minimal: rung-1 ("does this need to exist at all?") is a per-task judgment the agent makes, and the safety carve-outs are domain-adaptive (a money/security path triggers different protection than a UI tweak) — but these are *judgments within the uniform ladder*, not alternative pipelines the framework routes between.

## Spectrum Positioning

### The Spectrum
- `uniform-treatment` (same process for everything) ←——————→ `adaptive-treatment` (different processes for different novelty/complexity levels)

### This Framework's Position

Strongly uniform-treatment. There is exactly one ladder, applied to every task, with no routing.

Evidence:

1. **One ladder, no task-type routing.** `elimination-ladder-first-match-search` is "the framework's organizing metaphor; every host adapter ultimately exists to deliver it." The same six rungs run for every request. There is no "quick mode" for trivial tasks and no "enhanced mode" for novel ones.

2. **No orchestration, no pipeline, no alternative processes to route between.** `absence-of-orchestration-and-pipeline` documents the absence of any phase sequence or task-type branch. "The only sequence is the elimination ladder, which is a cognitive decision procedure run within a single response, not a workflow." With no alternative pipelines, there is nothing for a novelty detector to select among.

3. **No model tiering.** `no-model-tiering-absence` confirms the framework does not route complex tasks to stronger models. "The intensity dial varies *how much* the same model economizes, never *which* model runs." The cost lever is token-quantity (uniform across models), not task-to-tier routing.

4. **The one knob is user-set, not task-derived.** `intensity-dial-single-axis-gain-control` + `user-wants-aggressiveness-control`: the dial is a standing posture the user declares, not a level the framework infers from the task. This is the decisive difference from adaptive frameworks (Get-Shit-Done's 4 discovery levels are *task-derived*; Ponytail's dial is *user-set*).

5. **The minor adaptive elements stay inside the uniform ladder.** Rung-1 ("does this need to exist?") is a per-task judgment — but it is a rung *of the one ladder*, not a routing decision. The carve-outs are domain-adaptive (money/security/data-loss/accessibility get protected) — but they are exceptions *to* the uniform ladder, not separate processes. `higher-rung-tiebreak-with-quality-floor` adds per-task tie-break judgment, again within the single procedure.

### What the Opposite Would Look Like

An adaptive-treatment framework (Get-Shit-Done) would classify tasks by novelty (routine / moderate / novel / unprecedented), run different pipelines for each (fast-path for typos, full research fan-out for novel work), tier models to task complexity (Haiku for exploration, Opus for planning), and scale research depth by novelty. It would include a decision tree or rubric the agent applies *before* selecting a process. Ponytail builds none of this — and explicitly so: a classifier, multiple pipelines, and model routing are all machinery the framework's own ladder would eliminate at rung 1 ("does this need to exist?"). The adaptive framework treats task-diversity as something to model; Ponytail treats modeling task-diversity as over-engineering.

## Evidence

### Assumptions Explained

- **[ponytail--llm-behavior--default-llm-overbuilds](../assumptions/ponytail--llm-behavior--default-llm-overbuilds.md)** — The single failure mode the ladder targets is the same for every task; one corrective suffices because one bias underlies all tasks. (The error theory grounds the uniformity.)
- **[ponytail--agent-capability--agent-can-judge-yagni](../assumptions/ponytail--agent-capability--agent-can-judge-yagni.md)** — Rung-1's per-task judgment ("does this need to exist?") assumes the agent can make the *one* adaptive call the ladder requires, without a classifier doing it for them.
- **[ponytail--agent-capability--no-orchestration-single-agent](../assumptions/ponytail--agent-capability--no-orchestration-single-agent.md)** — A single agent applying one constraint; no routing layer to dispatch task types to specialized agents.

### Patterns Explained

- **[ponytail--cognitive--elimination-ladder-first-match-search](../patterns/ponytail--cognitive--elimination-ladder-first-match-search.md)** — The one ladder applied uniformly; rung-1 carries the only per-task adaptation, *inside* the procedure.
- **[ponytail--organizational--absence-of-orchestration-and-pipeline](../patterns/ponytail--organizational--absence-of-orchestration-and-pipeline.md)** — No alternative pipelines to route between; "the absence of a pipeline is the YAGNI rung applied to the framework's own architecture."
- **[ponytail--economic--no-model-tiering-absence](../patterns/ponytail--economic--no-model-tiering-absence.md)** — No task-to-model routing; the saving is uniform across all models, "a category error for the failure mode Ponytail targets" to route by task.
- **[ponytail--cognitive--reflexive-self-application-dogfooding](../patterns/ponytail--cognitive--reflexive-self-application-dogfooding.md)** — The framework declined to build adaptive machinery because YAGNI applied to itself; uniform treatment is dogfooded YAGNI.

### Interceptions Explained

- **[ponytail--priority-override--ladder-first-match-take-higher-rung](../interceptions/ponytail--priority-override--ladder-first-match-take-higher-rung.md)** — The uniform tie-break rule applied to every task's rung selection, not a task-type-specific routing.
- **[ponytail--attention-director--ladder-as-precode-checklist](../interceptions/ponytail--attention-director--ladder-as-precode-checklist.md)** — The same pre-code checklist forced before *any* code, regardless of task class.
- **[ponytail--behavioral-guardrail--never-simplify-away-safety-carveout](../interceptions/ponytail--behavioral-guardrail--never-simplify-away-safety-carveout.md)** — The one domain-adaptive element: the carve-out fires differently for money/security/data-loss paths — but as an exception to the uniform ladder, not a separate pipeline.

## Explanatory Power

### What This Theory Predicts

1. **No task classifier, novelty detector, or complexity heuristic.** The framework should never ask "how novel/complex is this task?"
2. **No alternative pipelines or execution modes selected by task type.** The single visible knob should be user-set, not task-derived.
3. **No model tiering by task.** The same model runs for every task; the saving is token-quantity, uniform across models.
4. **Whatever adaptation exists should live *inside* the one ladder** (rung-1 judgment, carve-out domains, tie-breaks), not as routing between processes.
5. **The framework should justify the uniformity by its own YAGNI**, not by an independent "all tasks are alike" claim — the absence of routing should be presented as anti-over-engineering.

### Predictions Confirmed

- No classifier/detector/heuristic; the dial is user-set (`intensity-dial-single-axis-gain-control`, `absence-of-orchestration-and-pipeline`).
- No alternative pipelines (`absence-of-orchestration-and-pipeline`).
- No model tiering (`no-model-tiering-absence`).
- Adaptation lives inside the ladder (rung-1, carve-outs, tie-breaks) (`elimination-ladder-first-match-search`, `never-simplify-away-safety-carveout`).
- The framework presents the absence as self-applied YAGNI (`reflexive-self-application-dogfooding`, `absence-of-orchestration-and-pipeline`).

### Predictions Not Yet Tested

- **Uniform treatment predicts a measurable over-cut rate on genuinely novel tasks the ladder under-serves.** Because rung-1 ("does this need to exist?") is a *recall*-based judgment (the agent must know the platform equivalent), on a truly novel task with no familiar cheaper tier, the ladder either over-deliberates (the v1 regression) or over-cuts. Prediction: a benchmark task in an unfamiliar domain (where stdlib/native equivalents are not obvious) will show *worse* relative LOC savings *and* a higher correctness-failure rate than the familiar 5-task suite — because the uniform ladder has no "novel task → research more" branch. Verifiable by adding an out-of-distribution task and comparing its savings/correctness to the in-distribution median.
- **The fallback ruleset reveals the minimum-viable uniform treatment by what it drops.** (Reviewer seed §5.) `getFallbackInstructions` (`ponytail-instructions.js:39-69`) is a hand-maintained second copy that *silently drops* the hardware-calibration carve-out's specificity, the `ponytail:` ceiling-comment example, and the intensity worked examples — while keeping the full ladder and the safety carve-out list. Prediction: this compression reveals the author's true uniform core — the *ladder + safety floor* is the irreducible treatment applied to every task, and the dropped specifics (hardware, ceiling-comment, intensity examples) are treated as enrichments, not load-bearing. Verifiable by diffing the fallback against the canonical SKILL.md and confirming the ladder and carve-out survive while the domain-specific and intensity-example text does not.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Ponytail | strongly uniform-treatment (YAGNI-derived) | One ladder for every task; no classifier; user-set (not task-derived) dial; no model tiering; uniformity is dogfooded YAGNI |
| Superpowers | strongly uniform-treatment | Same rigid pipeline for all tasks; uniformity prevents rationalization-via-task-classification |
| Get-Shit-Done | strongly adaptive-treatment | 4 discovery levels, multiple execution modes, model tiering, research-depth scaling, fast-path |
| BMAD | user-directed adaptive-treatment | Optional analysis phase, user picks ceremony level per task |
| Spec Kit | moderate uniform with optional depth | One pipeline + optional quality layers (clarify/checklist/analyze) |
| Claude Code | uniform safety, adaptive intelligence | Uniform safety floor; reasoning depth adapts to task |
| PRD-Taskmaster | uniform pipeline, decorative complexity tag | One pipeline; complexity is labeled but doesn't reroute |
| OpenSpec | profiles, stance, and expanded workflows | Profiles adapt the workflow surface |
| AI-SDLC | deterministic-then-semantic recursive routing | Deterministic layer first, semantic escalation for novel cases |

Ponytail and Superpowers are the KB's two strongly-uniform novelty theories. The distinction in *motivation*: Superpowers is uniform because *any task-classification is a rationalization vector* (the agent would abuse a fast-path) — a defense against the agent's psychology. Ponytail is uniform because *building task-classification is itself over-engineering* — a consequence of its own YAGNI applied to its architecture. Same spectrum position, opposite justification: Superpowers distrusts the agent's classification; Ponytail distrusts the *value* of building a classifier at all.

## Interactions With Other Theories

- **Error Theory (predicts this theory)**: Uniform treatment is downstream of the YAGNI error theory. Building a task-router / novelty-classifier / model-tiering layer would be over-building — the exact failure mode the framework fights. So the novelty theory is not an independent conviction; it is what the error theory's YAGNI produces when turned on the framework's own architecture. (This is the coherence through-line: the error theory's YAGNI → uniform novelty.)
- **Externalization Theory (co-predicted)**: The same YAGNI predicts minimal externalization. Just as building task-routing would be over-engineering, building a state-directory or memory-consolidation layer would be too — so both the novelty theory (uniform) and the externalization theory (minimal) are the *same* YAGNI consequence pointed at two different sub-systems.
- **Compliance Theory**: One persona, one ruleset, applied uniformly — the persuasion is not adapted per task type. Uniform novelty and uniform compliance reinforce each other; per-task personas would be the same over-engineering.
- **Quality Theory**: Quality is measured uniformly — one benchmark, one correctness gate, one check-floor for every task. No per-task-type quality bar.
- **Autonomy Theory**: The dial is user-set, not task-derived — autonomy does not adapt to task novelty, the same uniformity. There is no "more oversight for novel tasks," because that would require the task classifier the novelty theory refuses to build.
- **Specification Theory**: One discovery procedure (ship-and-question) for every task; the framework does not switch to formal elicitation for "novel" specs. Uniform novelty makes uniform specification.
