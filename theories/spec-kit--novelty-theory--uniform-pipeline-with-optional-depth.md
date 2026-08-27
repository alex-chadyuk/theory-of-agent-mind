# Theory: Uniform Pipeline With Optional Depth

## Metadata
- **Framework**: spec-kit
- **Theory Type**: novelty-theory
- **Spectrum Position**: moderate uniform-treatment with optional adaptation (one pipeline, but quality investment is tunable)
- **Date Extracted**: 2026-03-31

## The Theory

Spec Kit applies one pipeline to everything -- constitution -> specify -> plan -> tasks -> implement -- with no mechanism for detecting task novelty, no task complexity classifier, no execution modes, and no reduced pipeline for simple work. However, unlike Superpowers' rigid uniform treatment (same full process for every task, no exceptions), Spec Kit offers optional quality layers (clarify, checklist, analyze) that the user can add or skip based on context. This creates a system where the pipeline structure is uniform but the pipeline depth is variable. An exploratory spike can skip clarify, checklist, and analyze, running the minimum pipeline (specify -> plan -> tasks -> implement). A production feature with security implications can add all optional layers and multiple domain-specific checklists. The framework also allows external adaptation through extensions and presets -- the extension system can inject additional processing at every stage boundary, and presets can override templates for different project types. The result is uniform treatment at the framework level but configurable depth at the user level and adaptable behavior at the ecosystem level.

## Spectrum Positioning

### The Spectrum
The novelty-theory spectrum runs from uniform treatment to adaptive treatment of tasks based on their novelty and complexity.
- `uniform-treatment` (same process for everything) <---------> `adaptive-treatment` (different processes for different novelty levels)

### This Framework's Position
Spec Kit occupies a moderate position leaning toward uniform treatment, with three adaptation mechanisms that pull it toward the adaptive end:

**Uniform elements:**
- **One pipeline**: specify -> plan -> tasks -> implement. No alternative pipeline for different task types. No quick mode, fast mode, or autonomous mode.
- **No novelty detection**: No discovery-level protocol, no complexity classifier, no heuristic for determining task difficulty. The framework does not ask "how complex is this task?"
- **No model tiering**: All commands use whatever model the user's AI agent provides. No routing of complex tasks to more capable models.
- **Same templates for everything**: The same spec-template.md, plan-template.md, tasks-template.md apply regardless of task complexity. No lightweight templates for simple tasks.
- **No different execution modes**: Every task goes through the same command sequence. There is no "just implement this" shortcut.

**Optional depth elements (user-controlled):**
- **Clarify is optional**: "This clarification workflow is expected to run BEFORE invoking /speckit.plan. If the user explicitly states they are skipping clarification (e.g., exploratory spike), you may proceed, but must warn."
- **Checklist is optional**: Entirely user-initiated. Can be invoked zero times or multiple times with different domains (security, UX, API, performance).
- **Analyze is optional**: Suggested but never required. Read-only advisory -- cannot block the pipeline.
- **Checklist gate is soft**: Even when checklists exist, the implement command lets the user override with "yes."

**External adaptation elements (ecosystem-controlled):**
- **Extension hooks**: 8 injection points allow extensions to add processing at every stage boundary. Extensions like Security Scanner, DocGuard, or Cleanup adapt the pipeline to specific project needs.
- **Presets**: Template overrides for different project types (React, Python, API). Presets change the template content without changing the pipeline structure.
- **Community extensions**: Fleet Orchestrator, MAQA, Iterate, and 30+ others fundamentally adapt the pipeline's behavior for different contexts.

### What the Opposite Would Look Like
A strongly adaptive framework (GSD) would have explicit novelty detection (4 discovery levels), multiple execution modes (quick, fast, autonomous), model tier matching (Opus for planning, Sonnet for execution), research depth scaling (fan-out for novel tasks, skip for routine), and selective TDD. Every task would be classified and receive a tailored process. A strongly uniform framework (Superpowers) would mandate the same full pipeline with no optional layers, no quick path, and no extension system -- every task gets every step unconditionally.

## Evidence

### Assumptions Explained
- **linear-pipeline-is-optimal-process** (`assumptions/spec-kit--development-workflow--linear-pipeline-is-optimal-process.md`): The foundational uniformity assumption. One pipeline, one direction, one structure for all work. This prevents adaptive routing because there is only one route.
- **testing-is-optional** (`assumptions/spec-kit--development-workflow--testing-is-optional.md`): An optional element: TDD is supported but not mandated. This is a depth knob within the implement stage -- users can add or skip testing.
- **no-model-tiering-needed** (`assumptions/spec-kit--llm-behavior--no-model-tiering-needed.md`): The framework does not route tasks to different models based on complexity. All tasks use the same model, reinforcing uniform treatment.
- **specification-quality-prevents-implementation-rework** (`assumptions/spec-kit--development-workflow--specification-quality-prevents-implementation-rework.md`): This assumption supports uniform treatment: if specification quality is the primary quality mechanism, then every task needs specification (not just complex ones).
- **user-stories-as-independently-testable-increments** (`assumptions/spec-kit--development-workflow--user-stories-as-independently-testable-increments.md`): User stories are decomposed uniformly regardless of complexity. Each story follows the same template structure.

### Patterns Explained
- **linear-pipeline-with-soft-gates** (`patterns/spec-kit--organizational--linear-pipeline-with-soft-gates.md`): The pipeline is structurally uniform. Soft gates mean the process can be shortened (skip optional steps) but not rerouted (no alternative pipelines).
- **optional-quality-layers** (`patterns/spec-kit--economic--optional-quality-layers.md`): The primary depth adaptation mechanism. Three positions on the quality dial: minimum (specify -> plan -> tasks -> implement), standard (+ clarify), maximum (+ clarify + multiple checklists + analyze). This is the user-controlled adaptation within the uniform structure.
- **configurable-automation-boundary** (`patterns/spec-kit--economic--configurable-automation-boundary.md`): The extension system provides ecosystem-level adaptation. Different project types can have different extension configurations, effectively creating project-specific pipeline behaviors without changing the core pipeline.
- **extension-hook-injection** (`patterns/spec-kit--organizational--extension-hook-injection.md`): Eight injection points create slots for context-specific adaptation. Security-focused projects can add security scans; documentation-focused projects can add doc generation. But these are additive (hooks inject additional processing) not alternative (no route switching).
- **template-resolution-layering** (`patterns/spec-kit--organizational--template-resolution-layering.md`): The template resolution stack (project-local > presets > extensions > core) allows templates to be overridden for different project types. This is structural adaptation at the template level.
- **bounded-questioning-as-cost-control** (`patterns/spec-kit--economic--bounded-questioning-as-cost-control.md`): Fixed caps on questioning (3 markers, 5 questions) apply uniformly to all tasks. There is no "ask more questions for complex tasks" mechanism.

### Interceptions Explained
- **anti-over-questioning** (`interceptions/spec-kit--failure-mode-countermeasure--anti-over-questioning.md`): The fixed caps (3, 5) apply uniformly regardless of task complexity. This is uniform treatment of the questioning process.
- **anti-vague-specification** (`interceptions/spec-kit--failure-mode-countermeasure--anti-vague-specification.md`): Vagueness detection applies equally to all specifications. No relaxation for exploratory spikes or escalation for mission-critical features.
- **extension-hook-condition-deferral** (`interceptions/spec-kit--security-countermeasure--extension-hook-condition-deferral.md`): Hook conditions allow selective extension activation, enabling some adaptation at the extension level. A hook with `condition: "has_security_checklist"` only fires for projects with security checklists.
- **checklist-status-check** (`interceptions/spec-kit--attention-director--checklist-status-check.md`): The checklist gate only fires if checklists exist. If the user never creates checklists (appropriate for simple tasks), the gate is a no-op. This is implicit adaptation through user choice.

## Explanatory Power

### What This Theory Predicts
1. **No task classifier or novelty detector**: If treatment is uniform, there should be no mechanism for determining task complexity. Confirmed -- no discovery levels, no complexity heuristic, no task routing.
2. **Optional commands should exist for depth variation**: If the pipeline is uniform but depth is variable, there should be optional commands that add quality layers without changing the pipeline structure. Confirmed -- clarify, checklist, and analyze are all optional.
3. **Extension ecosystem should provide task-specific adaptation**: If the core framework is uniform but users need adaptation, the ecosystem should fill the gap. Confirmed -- 30+ community extensions including security scanners, documentation generators, and orchestration tools.
4. **No quick mode or fast path**: If the pipeline is structurally uniform, there should be no reduced pipeline for simple tasks. Confirmed -- no quick mode, no fast path, no "just implement this" shortcut.
5. **Presets should offer project-type adaptation, not task-type adaptation**: Adaptation should be per-project (presets change templates) not per-task (no task routing). Confirmed -- presets override templates for project types (React, Python) not for task complexity.

### Predictions Confirmed
- No task classifier, novelty detector, or complexity heuristic (prediction 1).
- Three optional commands (clarify, checklist, analyze) provide depth variation (prediction 2).
- 30+ community extensions provide context-specific adaptation (prediction 3).
- No quick mode, fast path, or reduced pipeline (prediction 4).
- Presets are per-project, not per-task (prediction 5).

### Predictions Not Yet Tested
- **User adaptation behavior**: Users should develop their own heuristics for when to add optional layers. If the theory is correct, experienced Spec Kit users will have informal "discovery levels" (skip clarify for simple tasks, add multiple checklists for complex ones) that mirror the adaptive treatment found in GSD, but implemented through user judgment rather than framework automation.
- **Extension ecosystem will trend toward adding novelty detection**: If uniform treatment creates friction for mixed-complexity workloads, the extension ecosystem should produce tools that classify tasks and adjust pipeline depth automatically. Monitoring extension catalog evolution would test this.
- **Uniform pipeline overhead will be acceptable for medium-complexity tasks and frustrating for trivial or highly complex tasks**: The pipeline is calibrated for medium complexity. Simple tasks will find the spec-plan-tasks sequence excessive; genuinely novel tasks will find the fixed clarification caps insufficient. Usage data by task complexity would test this.
- **Presets will evolve toward more behavioral customization**: If project-level adaptation (presets) is insufficient, presets may begin encoding task-level adaptation (different templates for different task types within a project). Tracking preset evolution would test this.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | Strongly uniform-treatment | Same rigid pipeline for all tasks, no optional layers, no extension system, no quick path, TDD mandate universal |
| Get-Shit-Done | Strongly adaptive-treatment | 4 discovery levels, multiple execution modes, model tier matching, selective TDD, research depth scaling |
| Spec Kit | Moderate uniform-treatment with optional depth | One pipeline for all tasks, no novelty detection, but optional quality layers (clarify/checklist/analyze), extension hooks for ecosystem adaptation, presets for project-type adaptation |

## Interactions With Other Theories

The novelty theory is shaped by the **error theory** -- because the same cognitive biases (vagueness, over-questioning, scope confusion) apply to all tasks regardless of complexity, one set of structural corrections (templates, caps, lists) is sufficient. The same pipeline corrects the same biases whether the task is simple or complex. It reinforces the **quality theory** -- specification-process-correctness is a uniform quality model (every task needs a quality-checked specification), and the optional quality layers allow the quality investment to scale without changing the quality definition. It interacts with the **compliance theory** -- structural correction is applied uniformly; there is no "light compliance" for simple tasks. It shapes the **autonomy theory** -- the two-layer autonomy model (boundary oversight + intra-stage autonomy) works because the pipeline is uniform and boundaries are predictable. If the pipeline were adaptive, the boundary locations would change, complicating the oversight model. It is supported by the **specification theory** -- structured translation is a uniform process (same template-filling regardless of task complexity), so the specification theory naturally produces uniform pipeline treatment. It interacts with the **externalization theory** -- the artifact cascade structure is uniform (same files for every feature), enabling cross-feature consistency analysis.
