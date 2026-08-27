# Theory: Stage-Boundary Oversight With Intra-Stage Autonomy

## Metadata
- **Framework**: spec-kit
- **Theory Type**: autonomy-theory
- **Spectrum Position**: moderate (between constant-oversight and graduated-autonomy) -- constant oversight at stage boundaries, significant autonomy within stages
- **Date Extracted**: 2026-03-31

## The Theory

Spec Kit implements a distinctive autonomy model that is neither constant oversight (Superpowers) nor graduated autonomy (GSD), but a two-layer system: mandatory human orchestration at stage boundaries combined with significant agent autonomy within each stage. The user must explicitly invoke every pipeline command (specify, clarify, plan, tasks, implement) and decide when to proceed, creating hard human checkpoints between stages. But within each stage, the agent operates with substantial autonomy: it makes informed guesses, fills reasonable defaults, generates complete templates without line-by-line approval, conducts research, and produces multi-section artifacts. There are no within-stage approval gates, no announce-before-act requirements, no deviation rules, and no per-operation permissions. The checklist gate in the implement command is the only within-stage checkpoint, and it is soft (human can override with "yes"). The framework further allows this autonomy model to be modified through extensions: users can add mandatory hooks that auto-chain stages (expanding autonomy) or add gate hooks that insert within-stage checkpoints (reducing autonomy). The automation boundary itself is configurable.

## Spectrum Positioning

### The Spectrum
The autonomy-theory spectrum runs from constant oversight to graduated autonomy.
- `constant-oversight` (approve every gate, user as gatekeeper) <---------> `graduated-autonomy` (trust gradient, selective checkpoints, deviation rules)

### This Framework's Position
Spec Kit sits at the moderate center with a novel two-layer design:

**Constant oversight at stage boundaries:**
- Each command is a separate invocation requiring human initiation. There is no auto-chaining.
- Handoffs suggest next steps but never auto-execute. The human always decides when to proceed.
- No `/speckit.run-all` or pipeline command exists. Each stage requires explicit invocation.
- The implement command has no handoffs -- the pipeline terminates with human review.
- Between stages, the human can review artifacts, edit them manually, re-run commands, or abort.

**Significant autonomy within stages:**
- The specify command generates a complete multi-section specification from a one-line description, filling all template sections without requesting line-by-line approval.
- The agent makes "informed guesses based on context and industry standards" for unspecified details -- autonomous decision-making within the specification.
- Five categories of "reasonable defaults" are explicitly designated as things the agent should decide autonomously (data retention, performance targets, error handling, auth method, integration patterns).
- The plan command generates research.md, data-model.md, contracts/, quickstart.md -- all without per-file human approval.
- The tasks command generates a complete task breakdown with parallel execution markers, dependency ordering, and story labels -- all autonomously.
- The implement command executes all tasks phase by phase, with the only within-stage check being the soft checklist gate.

**Configurable boundary via extensions:**
- Mandatory hooks can auto-chain stages, effectively granting the agent inter-stage autonomy.
- Fleet Orchestrator and Conduct extensions create nearly autonomous pipelines.
- Gate hooks can add within-stage checkpoints, reducing intra-stage autonomy.
- The `--dangerously-skip-permissions` behavior is not part of Spec Kit's design (unlike GSD).

### What the Opposite Would Look Like
Constant oversight (Superpowers) would require human approval within each stage: approve the brainstorm before designing, approve the design before specifying, approve the spec before planning. Every sub-decision would need human sign-off. Graduated autonomy (GSD) would have deviation rules that let the agent skip inter-stage boundaries for routine work while requiring human involvement only for high-risk decisions. Spec Kit's approach is orthogonal to both: it trusts the agent completely within each stage but trusts the human completely for stage transitions.

## Evidence

### Assumptions Explained
- **user-as-pipeline-orchestrator** (`assumptions/spec-kit--user-interaction--user-as-pipeline-orchestrator.md`): The foundational autonomy assumption. The user orchestrates the pipeline by invoking commands. This creates inter-stage oversight without intra-stage micromanagement.
- **users-provide-what-not-how** (`assumptions/spec-kit--user-interaction--users-provide-what-not-how.md`): The user provides high-level intent and the agent autonomously translates it into detailed specifications. This grants the agent significant specification autonomy.
- **users-accept-recommendation-shortcuts** (`assumptions/spec-kit--user-interaction--users-accept-recommendation-shortcuts.md`): The recommendation-first pattern lets the human validate quickly ("yes"), which is consistent with a model where the agent does autonomous analytical work and the human validates at defined moments.
- **constitution-as-ongoing-governance** (`assumptions/spec-kit--user-interaction--constitution-as-ongoing-governance.md`): The constitution provides autonomous governance -- the agent checks its own plan against constitutional principles without human involvement. This is a form of delegated oversight within the plan stage.
- **linear-pipeline-is-optimal-process** (`assumptions/spec-kit--development-workflow--linear-pipeline-is-optimal-process.md`): The linear pipeline creates predictable stage boundaries, which is what makes the two-layer autonomy model possible. The boundaries are always the same, so the human knows exactly where oversight occurs.

### Patterns Explained
- **handoff-based-human-checkpoints** (`patterns/spec-kit--economic--handoff-based-human-checkpoints.md`): The inter-stage oversight mechanism. Handoffs suggest next steps but always stop and wait for human invocation. This is the "constant oversight" layer of the two-layer model.
- **soft-checklist-gates** (`patterns/spec-kit--economic--soft-checklist-gates.md`): The only within-stage checkpoint. Even this gate is soft -- the human can override with "yes." This confirms significant intra-stage autonomy: the agent proceeds through implementation unless explicitly stopped by an incomplete checklist.
- **configurable-automation-boundary** (`patterns/spec-kit--economic--configurable-automation-boundary.md`): The extension hook system allows users to modify the autonomy boundary. This is meta-autonomy: the degree of autonomy is itself configurable.
- **recommendation-first-questioning** (`patterns/spec-kit--cognitive--recommendation-first-questioning.md`): Within the clarify stage, the agent exercises autonomy by analyzing options and recommending answers. The human validates but does not do the analytical work. This is intra-stage autonomy in the specification process.
- **constitution-as-cascade-anchor** (`patterns/spec-kit--organizational--constitution-as-cascade-anchor.md`): The constitution check is an automated within-stage gate that the agent evaluates autonomously. This is delegated oversight: the human defined the principles once, and the agent checks compliance autonomously thereafter.
- **extension-hook-injection** (`patterns/spec-kit--organizational--extension-hook-injection.md`): Eight injection points (before/after each main command) allow extensions to modify the autonomy boundary at every stage transition.

### Interceptions Explained
- **prerequisite-script-execution** (`interceptions/spec-kit--attention-director--prerequisite-script-execution.md`): Scripts run at stage start to discover context. This is an automated pre-stage check that operates without human involvement -- part of the intra-stage autonomy model.
- **checklist-status-check** (`interceptions/spec-kit--attention-director--checklist-status-check.md`): The implement command's soft gate. This is the single within-stage checkpoint, and it is overridable.
- **constitution-loading-in-plan** (`interceptions/spec-kit--attention-director--constitution-loading-in-plan.md`): The agent autonomously loads and checks constitution compliance during planning. No human involvement required for this quality check.
- **extension-hook-checking** (`interceptions/spec-kit--attention-director--extension-hook-checking.md`): Hook checking at stage boundaries is autonomous -- the agent reads extensions.yml and executes mandatory hooks without asking.
- **user-input-primacy** (`interceptions/spec-kit--priority-override--user-input-primacy.md`): The user's input overrides default behavior, which means the user can expand or reduce the agent's autonomy through direct instruction, independent of the extension system.

## Explanatory Power

### What This Theory Predicts
1. **No within-stage approval gates**: If the agent has intra-stage autonomy, there should be no "do you approve this section?" checkpoints during specification, planning, or task generation. Confirmed -- the agent generates complete multi-section artifacts without per-section approval.
2. **No deviation rules**: If the autonomy model is two-layer (boundaries vs. within-stage) rather than graduated, there should be no decision tree for when to escalate vs. proceed. Confirmed -- no deviation rules, no escalation criteria, no risk-based autonomy gradient.
3. **Extension system should exist for autonomy modification**: If the base autonomy model is fixed but users may want different levels, there should be an extension mechanism for changing the autonomy boundary. Confirmed -- the extension hook system with mandatory/optional classification.
4. **Community extensions should include orchestration tools**: If the base framework requires manual stage transitions but some users want more autonomy, the community should produce auto-chaining extensions. Confirmed -- Fleet Orchestrator, Conduct, and MAQA extensions all add pipeline automation.
5. **Within-stage output should be comprehensive**: If the agent has full intra-stage autonomy, each stage should produce a large, complete artifact rather than incremental fragments requiring approval. Confirmed -- specify produces a complete multi-section spec, plan produces 5+ artifacts, tasks produces a complete breakdown.

### Predictions Confirmed
- No within-stage approval gates; all artifacts are generated completely within a single command invocation (prediction 1).
- No deviation rules, no escalation criteria, no risk-based autonomy adjustment (prediction 2).
- Extension hook system with 8 injection points and mandatory/optional classification (prediction 3).
- Fleet Orchestrator, Conduct, and MAQA extensions in the community catalog (prediction 4).
- Each command produces complete, multi-section artifacts (prediction 5).

### Predictions Not Yet Tested
- **Stage-boundary oversight will be a bottleneck for rapid iteration**: If the human must invoke every stage, projects requiring many rapid iterations (prototyping, experimentation) will experience disproportionate overhead. Measuring pipeline completion time by project type would test this.
- **Extensions will converge toward more automation**: If the base framework's manual orchestration is the primary user friction, the extension ecosystem should show a trend toward more auto-chaining and less manual control over time. Tracking extension catalog evolution would test this.
- **The two-layer model will produce better outcomes than either extreme**: Stage-boundary oversight should catch inter-stage errors (wrong spec before planning) while intra-stage autonomy should prevent micro-management overhead. Comparing error rates and throughput against constant-oversight and graduated-autonomy frameworks would test this.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | Strongly constant-oversight | 5 mandatory approval gates, no skip conditions, no trust gradient, no self-certification, no intra-stage autonomy (announce-before-act) |
| Get-Shit-Done | Strongly graduated-autonomy | 4 deviation rules, 90/9/1 checkpoint distribution, --dangerously-skip-permissions, autonomous error recovery, scope-bounded autonomy |
| Spec Kit | Moderate (two-layer: boundary oversight + intra-stage autonomy) | Manual stage invocation, handoff suggestions, no within-stage approval gates, agent fills templates autonomously, configurable automation boundary via extensions |

## Interactions With Other Theories

The autonomy theory is shaped by the **error theory** -- because the agent is modeled as cognitively biased but cooperative (not adversarial or degrading), it can be trusted with significant within-stage autonomy once structural guardrails (templates, caps) are in place. Only the human's strategic judgment (when to proceed) requires oversight. It interacts with the **compliance theory** -- structural correction within stages (templates, caps) provides the guardrails that make intra-stage autonomy safe. Without structural correction, autonomy would require either persuasion (Superpowers) or architectural constraint (GSD). It is enabled by the **quality theory** -- specification-process-correctness means quality checks happen at the specification level (between stages), not at the implementation level (within stages), so within-stage oversight is unnecessary. It shapes the **specification theory** -- the structured-translation-with-recommendation model is calibrated to the two-layer autonomy: the agent translates autonomously within stages, the human validates at boundaries. It interacts with the **novelty theory** -- optional quality layers (clarify, checklist, analyze) add oversight at stage boundaries for complex features, consistent with the boundary-oversight model. It feeds the **externalization theory** -- artifacts produced during each stage externalize the agent's autonomous work for human review at the next boundary, making stage-boundary oversight effective.
