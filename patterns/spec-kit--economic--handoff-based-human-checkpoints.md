# Pattern: Handoff-Based Human Checkpoints (No Auto-Chaining)

## Metadata
- **Framework**: Spec Kit
- **Domain**: economic
- **Pattern Type**: automation-boundary
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/specify.md
- **Lines**: 4-9
- **Quote**:
> handoffs:
>   - label: Build Technical Plan
>     agent: speckit.plan
>     prompt: Create a plan for the spec. I am building with...
>   - label: Clarify Spec Requirements
>     agent: speckit.clarify
>     prompt: Clarify specification requirements

### Additional Occurrences
- **templates/commands/clarify.md, lines 3-5**: `handoffs: - label: Build Technical Plan, agent: speckit.plan` -- clarify suggests plan as next step.
- **templates/commands/plan.md, lines 4-8**: `handoffs: - label: Create Tasks, agent: speckit.tasks... - label: Create Checklist, agent: speckit.checklist` -- plan suggests tasks or checklist.
- **templates/commands/tasks.md, lines 4-9**: `handoffs: - label: Analyze For Consistency, agent: speckit.analyze... - label: Implement Project, agent: speckit.implement` -- tasks suggests either analyze or implement.
- **templates/commands/implement.md**: No handoffs section -- implementation is the terminal command in the pipeline.
- **knowledge-base/frameworks/spec-kit.md, lines 166-169**: "Handoffs (YAML frontmatter) | Trigger | Command completion | Suggest next command in pipeline (e.g., specify -> plan -> tasks)"
- **knowledge-base/frameworks/spec-kit.md, lines 225-229**: "Spec Kit does not use multi-agent orchestration internally. It is designed to work with a single AI agent at a time... The handoffs mechanism in command frontmatter suggests the next command to run, creating a guided pipeline."

## Pattern Description

Every Spec Kit command ends with a handoff that suggests (but does not auto-execute) the next command in the pipeline. The human must explicitly invoke each subsequent command. There is no auto-chaining mechanism, no "run the entire pipeline" command, and no autonomous mode where the agent decides to proceed.

This creates a mandatory human checkpoint at every phase boundary: specify -> [human decides] -> clarify or plan -> [human decides] -> tasks -> [human decides] -> analyze or implement -> [human decides to continue implementation]. Each checkpoint is an opportunity for the human to:
- Review the output of the previous phase
- Decide whether to proceed, iterate, or abort
- Modify the artifacts before the next phase consumes them
- Choose between alternative next steps (e.g., tasks offers both analyze and implement)

The economic implication is significant: every phase boundary carries a latency cost (waiting for human input) but also carries an error-correction benefit (human can catch issues before they propagate). The framework explicitly chooses error correction over execution speed.

## Underlying Theory

Spec Kit believes that the cost of an undetected error increases with each pipeline stage it passes through. A specification error caught between specify and plan costs one revision. The same error caught after implementation requires rework of plan, tasks, and code. By forcing human review at each boundary, the framework creates "firebreak" checkpoints that limit error propagation distance.

This also reflects a trust model: the framework does not trust the agent to make correct proceed/abort decisions autonomously. Unlike GSD (which has deviation rules for autonomous action) or potential auto-chaining pipelines, Spec Kit always defers the proceed decision to the human.

## Mechanism

### Structure
```
Each command:
  1. Execute command logic
  2. Report completion with artifact paths and summary
  3. Display handoff suggestions (from YAML frontmatter)
  4. STOP and wait for human to invoke next command

Human at each boundary:
  - Reviews output artifacts
  - Optionally edits artifacts manually
  - Chooses next command (may differ from suggestion)
  - Provides additional context/arguments for next command
```

### Enforcement
- **Structural**: Commands are separate slash command invocations; they cannot call each other
- **Frontmatter**: Handoffs are metadata suggestions, not execution directives
- **No pipeline command**: There is no `/speckit.run-all` or `/speckit.pipeline` command
- **Implement is terminal**: The implement command has no handoff -- the pipeline ends with human review of the implementation

### Variations
- **Extension override**: Extensions like Fleet Orchestrator and Conduct add multi-phase orchestration that can auto-chain commands, but this is outside the core framework
- **MAQA extension**: Adds coordinator -> feature -> QA agent workflow that automates the proceed decision within a multi-agent context
- **Manual fast-path**: A human can invoke commands rapidly without deep review, effectively creating a de facto auto-chain, but this is a human choice, not a framework mechanism

## Cross-References

### Relies On Assumptions
- That human review at each boundary adds value proportional to its latency cost
- That humans will actually review artifacts rather than rubber-stamping proceed decisions
- That error propagation cost exceeds checkpoint latency cost for most projects

### Protected By Interceptions
- The handoff mechanism prevents the agent from auto-executing the next command
- The implement command's checklist gate is the final boundary before execution
- Constitution checks in plan.md provide an automated supplement to human review

### Composes With Patterns
- spec-kit--economic--optional-quality-layers (each optional layer is an additional human decision point)
- spec-kit--economic--specification-heavy-implementation-light (the human checkpoints are concentrated in the specification phase)
- spec-kit--economic--soft-checklist-gates (implement.md's checklist check is a human-override gate)

### Instances Across Frameworks
- **Superpowers**: Uses a pipeline with hard gates (announce-before-act, verify-before-claim) but these are intra-command checks, not inter-command human checkpoints. The controller-worker pattern allows autonomous execution within a phase.
- **Get-Shit-Done (GSD)**: Has explicit checkpoint-pause protocol with "confirm-before-continuing" behavior, but the orchestrator can make autonomous proceed decisions through deviation rules. GSD balances human checkpoints with agent autonomy; Spec Kit always requires human initiation.

### Theory Linkage
Implements the "inspect and adapt" cycle from agile methodology applied to the agent pipeline. Each checkpoint is a mini-retrospective where the human can adjust course. The economic cost is pipeline latency; the economic benefit is reduced rework from early error detection.

## Economic Attributes
- **Cost Tier**: medium -- each checkpoint adds human wait time and context-switching cost, but prevents expensive downstream rework
- **When to Skip**: Cannot be skipped in the core framework. Extensions (Fleet Orchestrator, Conduct) provide auto-chaining for users who want to trade error correction for speed.
- **Tradeoff**: Maximum human oversight and error correction opportunity at every phase boundary. Sacrifices execution speed and autonomous operation. A full pipeline run requires 4-6 human decision points, each with potential latency.
