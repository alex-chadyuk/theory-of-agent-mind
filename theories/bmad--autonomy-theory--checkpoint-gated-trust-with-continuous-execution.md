# Theory: Checkpoint-Gated Trust with Continuous Execution

## Metadata
- **Framework**: BMAD-METHOD
- **Theory Type**: autonomy-theory
- **Spectrum Position**: center, combining planning-phase oversight with implementation-phase autonomy
- **Date Extracted**: 2026-03-31

## The Theory

BMAD implements a distinctive autonomy model where human oversight is concentrated at planning and specification boundaries, and the agent operates with broad continuous autonomy during implementation. This is neither constant oversight (every step requires approval) nor graduated autonomy (trust increases over time). Instead, it is checkpoint-gated trust: the human validates intent and specifications at designated gates, then the agent executes the validated plan without interruption until completion or an exceptional HALT condition. The framework explicitly prohibits the agent from pausing at "milestones," "significant progress," or "session boundaries" -- these are named as illegitimate stopping reasons. Only three narrow HALT conditions (new dependencies, 3 consecutive failures, missing configuration) can interrupt implementation. This creates a distinctive rhythm: dense human interaction during planning (intent clarification, scope decisions, spec approval, readiness assessment), followed by hands-off autonomous execution during implementation, followed by human review of the completed output. The theory is that well-validated plans make implementation mechanical, so human oversight during implementation adds latency without value.

## Spectrum Positioning

### The Spectrum
- `constant-oversight` (approve every gate) <---------> `graduated-autonomy` (trust gradient, selective checkpoints)

### This Framework's Position
BMAD sits at the center of this spectrum but with a unique topology. Unlike Superpowers (constant oversight) or GSD (graduated autonomy), BMAD implements phase-dependent autonomy: minimal autonomy during planning, maximum autonomy during implementation, moderate autonomy during review. The planning-phase evidence: intent clarification requires human answers; scope decisions (split vs. keep) require human approval; spec content becomes frozen-after-approval; implementation readiness produces a READY/NEEDS WORK/NOT READY gate. The implementation-phase evidence: "Execute continuously without pausing"; "DO NOT stop because of milestones, significant progress, or session boundaries"; "ZERO USER INTERVENTION" for story creation; only 3 narrow exception-based HALT conditions across the entire dev-story workflow. The review-phase evidence: code review requires human decision for "decision-needed" findings; spec loop escalation at 5 iterations requires human judgment; but trivial patches can be batch-applied automatically.

The Quick Flow further reveals the autonomy model: even when the entire 4-phase lifecycle is compressed into a single session, the same pattern holds -- checkpoints at intent clarification and spec approval, continuous execution during implementation, human involvement during review triage.

### What the Opposite Would Look Like
Constant oversight (Superpowers) would require announce-before-act and verify-before-claim at every implementation step, with human review between each task. Graduated autonomy (GSD) would start with tight oversight and progressively increase agent independence based on demonstrated competence. BMAD's model is neither -- it is a binary switch between "human controls planning" and "agent controls execution," gated by specification approval.

## Evidence

### Assumptions Explained
- **[bmad--user-interaction--checkpoint-gated-trust-model](../assumptions/bmad--user-interaction--checkpoint-gated-trust-model.md)**: The foundational assumption. Users approve at designated checkpoints but do not micro-manage execution between them. "ZERO USER INTERVENTION" for story creation; "DO NOT stop" for dev-story.
- **[bmad--user-interaction--users-are-product-peers-not-clients](../assumptions/bmad--user-interaction--users-are-product-peers-not-clients.md)**: Users are capable of making substantive decisions at checkpoint gates because they are product peers with domain expertise, not passive approvers.
- **[bmad--user-interaction--fresh-context-per-skill-recommended](../assumptions/bmad--user-interaction--fresh-context-per-skill-recommended.md)**: Fresh context per skill implies the user actively manages session boundaries, exercising autonomy over the engagement model itself.
- **[bmad--threat-model--three-failure-halt-prevents-cascading-errors](../assumptions/bmad--threat-model--three-failure-halt-prevents-cascading-errors.md)**: The 3-failure HALT defines the agent's competence boundary during autonomous execution -- when the agent hits this boundary, autonomy is revoked and the human takes over.
- **[bmad--threat-model--frozen-content-prevents-spec-drift](../assumptions/bmad--threat-model--frozen-content-prevents-spec-drift.md)**: Frozen-after-approval content operationalizes the autonomy boundary -- the agent has full implementation autonomy but zero specification-modification autonomy.

### Patterns Explained
- **[bmad--behavioral--continuous-execution-anti-pause](../patterns/bmad--behavioral--continuous-execution-anti-pause.md)**: The most direct expression of implementation-phase autonomy. The agent is explicitly prohibited from interrupting its own continuous execution for any reason other than HALT conditions.
- **[bmad--economic--checkpoint-distribution-asymmetry](../patterns/bmad--economic--checkpoint-distribution-asymmetry.md)**: Checkpoints are dense in planning and sparse in implementation, creating the distinctive phase-dependent autonomy pattern.
- **[bmad--economic--continuous-execution-between-checkpoints](../patterns/bmad--economic--continuous-execution-between-checkpoints.md)**: Long autonomous runs during implementation, enabled by well-validated planning artifacts.
- **[bmad--economic--halt-as-circuit-breaker](../patterns/bmad--economic--halt-as-circuit-breaker.md)**: HALT conditions are the safety net that makes continuous autonomy safe -- they fire only when the agent encounters situations outside its competence boundary.
- **[bmad--economic--checkpoint-automation-boundaries](../patterns/bmad--economic--checkpoint-automation-boundaries.md)**: Explicit boundaries between automated execution (no human involvement) and human checkpoints (mandatory approval gates).
- **[bmad--cognitive--halt-condition-escalation](../patterns/bmad--cognitive--halt-condition-escalation.md)**: The taxonomy of legitimate vs. illegitimate stops defines the agent's autonomy boundary with precision: HALT conditions are legitimate; milestones, progress, and session boundaries are not.

### Interceptions Explained
- **[bmad--behavioral-guardrail--do-not-execute-menu-items-automatically](../interceptions/bmad--behavioral-guardrail--do-not-execute-menu-items-automatically.md)**: Planning-phase oversight. The agent must STOP and WAIT for the human to select a workflow, then execute it autonomously.
- **[bmad--priority-override--halt-conditions-override-normal-flow](../interceptions/bmad--priority-override--halt-conditions-override-normal-flow.md)**: HALT conditions are the mechanism by which autonomy is revoked -- they force escalation to the human when the agent cannot proceed safely.
- **[bmad--behavioral-guardrail--never-auto-push](../interceptions/bmad--behavioral-guardrail--never-auto-push.md)**: Even within autonomous execution, irreversible external actions (pushing to remote) require human approval. This defines a scope boundary on implementation autonomy.
- **[bmad--priority-override--frozen-after-approval-content-lock](../interceptions/bmad--priority-override--frozen-after-approval-content-lock.md)**: The structural mechanism that constrains implementation autonomy -- the agent can build freely but cannot modify the approved specification.
- **[bmad--failure-mode-countermeasure--anti-scope-creep-token-budget](../interceptions/bmad--failure-mode-countermeasure--anti-scope-creep-token-budget.md)**: Token budgets (900-1600) constrain the scope within which the agent operates autonomously.

## Explanatory Power

### What This Theory Predicts
1. **No mid-implementation approval gates**: If the theory is correct, there should be no planned human approval points within the implementation workflow (between tasks, between subtasks, etc.).
2. **Dense planning checkpoints**: Planning workflows should have multiple approval points, potentially at every major decision.
3. **Exception-based HALT conditions, not routine checkpoints**: Implementation interruptions should be triggered by problems, not by schedule.
4. **Frozen specifications as the autonomy boundary**: The agent should be free to make implementation decisions but unable to change what it is implementing.
5. **Quick Flow should preserve the asymmetric pattern**: Even in compressed form, planning checkpoints should be present and implementation should run freely.

### Predictions Confirmed
- Prediction 1: Confirmed -- dev-story has zero planned approval gates during task execution. The agent moves from task to task without any "approve before continuing" checkpoint.
- Prediction 2: Confirmed -- quick-dev step-01 has 3+ potential HALTs (clarification, multi-goal, re-ask), step-02 has 2+ (intent gaps, token overrun, spec approval).
- Prediction 3: Confirmed -- the 3 implementation HALT conditions are all exception-triggered (new dependencies, consecutive failures, missing config), not scheduled checkpoints.
- Prediction 4: Confirmed -- frozen-after-approval content is explicitly read-only for the agent; when review finds frozen-content problems (intent_gap), the human must resolve them.
- Prediction 5: Confirmed -- Quick Flow has checkpoints in steps 1-2, free execution in step 3, oversight in step 4.

### Predictions Not Yet Tested
- **Optimal checkpoint density**: Is BMAD's planning-heavy, implementation-sparse checkpoint distribution actually optimal? A framework with one mid-implementation checkpoint (e.g., after 50% of tasks) might catch specification-interpretation errors earlier. Testing requires comparing defect detection rates with different checkpoint distributions.
- **HALT condition completeness**: Are 3 HALT conditions sufficient to catch all implementation problems that genuinely need human intervention? Testing requires analyzing failure cases where the agent continued past a problem that should have triggered a HALT.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | strongly constant-oversight | Announce-before-act, verify-before-claim at every step, no continuous execution mandate |
| Get-Shit-Done | strongly graduated-autonomy | 4 deviation rules with graduated trust, 2-3 tasks per plan, context-budget-limited autonomous runs |
| BMAD-METHOD | center, phase-dependent | Planning-dense checkpoints + implementation-zero checkpoints + exception-only HALTs |

## Interactions With Other Theories

The autonomy theory is the operational consequence of the **quality theory** and **specification theory**: if specifications are thoroughly validated (process-correct planning) and outcomes are verified after completion (outcome backstop via review), then implementation-phase autonomy is safe. It depends on the **error theory**: the three HALT conditions encode the error theory's judgment about what can go wrong during autonomous execution (scope expansion, capability failure, missing prerequisites). It interacts with the **compliance theory**: structural compliance (step-file architecture, frozen content) defines the boundaries of autonomous execution, while psychological compliance (continuous execution mandate, anti-pause language) prevents the agent from voluntarily constraining its own autonomy. It shapes the **novelty theory**: the Quick Flow bypass is an autonomy-expansion mechanism for well-understood work, while the full lifecycle with its dense planning checkpoints is the autonomy-constrained path for novel work. The **externalization theory** enables autonomy: because state is externalized to files (story files, sprint-status.yaml, spec frontmatter), the agent can operate autonomously without needing to maintain state in its volatile context window.
