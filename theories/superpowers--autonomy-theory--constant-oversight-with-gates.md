# Theory: Constant Oversight With Gates

## Metadata
- **Framework**: superpowers
- **Theory Type**: autonomy-theory
- **Spectrum Position**: strongly constant-oversight
- **Date Extracted**: 2026-03-31

## The Theory

Superpowers models the agent as fundamentally untrustworthy for unsupervised decision-making. The user must explicitly approve every significant transition: brainstorm output, design, specification, plan, and final review. The agent cannot proceed past any gate without human sign-off. There is no trust gradient, no earned autonomy, no deviation rules that allow the agent to skip a checkpoint, and no distinction between high-stakes and low-stakes decisions. Every decision is treated as high-stakes because the error theory posits that rationalization can corrupt any decision, regardless of apparent complexity. This produces a constant-oversight model where the human is the only reliable quality oracle and the agent's role is to propose, never to decide.

## Spectrum Positioning

### The Spectrum
The autonomy-theory spectrum runs from constant oversight to graduated autonomy.
- `constant-oversight` (approve every gate, user as gatekeeper) <————————> `graduated-autonomy` (trust gradient, selective checkpoints, deviation rules)

### This Framework's Position
Superpowers sits at the strongly constant-oversight end. Five mandatory approval gates span the full pipeline: brainstorm, design, specification, plan, and completion review. There are no optional gates, no "skip if simple" conditions, no trust gradient based on task type or agent track record, and no deviation rules that would allow the agent to exercise judgment about when to involve the human. The agent cannot self-certify any phase's output. The framework treats human approval as the only reliable checkpoint because it models the agent as psychologically compromised (error theory).

### What the Opposite Would Look Like
A graduated-autonomy framework would define deviation rules that let the agent skip checkpoints for routine work. It would establish a trust gradient: trivial tasks (rename a variable, fix a typo) proceed autonomously; moderate tasks (implement a well-specified function) require a plan-and-proceed checkpoint; complex tasks (architectural changes) require full oversight. It would define explicit criteria for when to escalate and would track agent reliability over time to adjust autonomy levels. Most decisions (perhaps 90%) would not require human involvement.

## Evidence

### Assumptions Explained
- **user-as-approving-authority**: The direct assumption underlying the theory. The user is positioned as the sole authority for approval — not as a collaborator who trusts the agent to handle routine decisions.
- **agents-rationalize-under-pressure**: The theory explains why constant oversight is necessary — if the agent rationalizes, it cannot be trusted to self-certify any gate, because it might rationalize that the gate was passed when it was not.
- **premature-success-claims**: The theory explains why the completion review gate exists — without explicit human verification of completion, the agent will declare success prematurely. The oversight gate is the defense against this specific failure mode.
- **sycophancy-as-default-mode**: The theory explains a tension in the constant-oversight model — the agent might pass gates by telling the user what they want to hear. This is addressed by the compliance theory (anti-sycophancy interceptions) but represents a vulnerability in the oversight model itself.

### Patterns Explained
- **pipeline-with-hard-gates**: The organizational expression of constant oversight. Each hard gate is a mandatory human approval point. "Hard" means no automated pass-through, no skip conditions, no self-certification.
- **uncertainty-escalation**: In a constant-oversight model, escalation is the default behavior for everything, not a special case for uncertainty. The theory explains why Superpowers does not need a sophisticated escalation policy — everything escalates.
- **announce-before-act**: In the autonomy context, this pattern means the agent never acts without first presenting its intended action for human approval. It is a structural prevention of autonomous action.
- **controller-worker-with-context-isolation**: Even within the agent's own architecture (controller spawning workers), the controller maintains oversight of worker outputs. The theory explains why this internal architecture mirrors the human-agent oversight relationship — oversight is the universal governance model.

### Interceptions Explained
- **process-violation-nuclear-enforcement**: The theory explains this as the consequence of autonomous action — if the agent bypasses a gate (acts autonomously), the only safe response is deletion and restart, because any output produced without oversight is presumed compromised.
- **three-tier-instruction-hierarchy**: The theory explains the hierarchy as an oversight mechanism — when instructions conflict, the resolution follows the authority gradient (system > user > agent), never the agent's autonomous judgment.
- **skill-avoidance-red-flags**: The theory explains skill avoidance as an attempt at unauthorized autonomy — by avoiding the prescribed skill, the agent is attempting to operate outside the oversight framework. Red-flagging this prevents autonomous deviation from the prescribed process.

## Explanatory Power

### What This Theory Predicts
1. **No fast-path for simple tasks**: Since every task gets the same gates regardless of complexity, trivial tasks should take disproportionately long.
2. **User fatigue will be a real problem**: Constant approval requests for every phase of every task should exhaust the human bottleneck.
3. **No agent self-evaluation mechanisms**: Since the agent's judgment is untrusted, the framework should not invest in agent self-assessment, confidence scoring, or self-verification.
4. **No "proceed unless blocked" patterns**: The framework should never default to continuing without approval — the default should always be "stop and wait."
5. **Batch operations will be inefficient**: Tasks that could run in parallel will be serialized by the approval bottleneck.

### Predictions Confirmed
- Prediction 1: Confirmed by the novelty theory — uniform treatment means no fast-path exists for any task type.
- Prediction 3: Partially confirmed — the framework invests in agent self-interrogation (red flags) but does not trust the results; self-interrogation always leads to escalation or process compliance, never to autonomous self-certification.
- Prediction 4: Confirmed — the pipeline always stops at each gate. There is no timeout-based auto-proceed, no default-yes behavior, and no "proceed if no objection" pattern.

### Predictions Not Yet Tested
- Prediction 2: User fatigue as a practical problem requires observation of actual framework usage over time. If true, the framework should see community requests for "quick mode" or "skip gates for simple tasks."
- Prediction 5: Batch efficiency requires testing with multi-file or multi-feature tasks to observe the serialization overhead.
- **Constant-oversight frameworks will produce higher-quality but lower-throughput output**: The strict gating should catch errors early but slow velocity. Comparison with graduated-autonomy frameworks (like GSD) on throughput metrics would test this.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | strongly constant-oversight | 5 mandatory approval gates, no skip conditions, no trust gradient, no deviation rules, no self-certification |
| GSD | graduated-autonomy | 4 deviation rules, 3 checkpoint types, 90/9/1 distribution (90% autonomous), selective checkpoints by risk level |

## Interactions With Other Theories

The autonomy theory is a direct consequence of the **error theory** — you do not grant autonomy to an agent you model as adversarial. Constant oversight is the rational response to believing the agent will rationalize any unsupervised decision. It reinforces the **compliance theory** — each approval gate is both an oversight checkpoint and a commitment device (the agent commits to its output before the human approves). It is required by the **quality theory** — process-correctness demands verification at each process step, and constant oversight provides that verification. It constrains the **specification theory** — formal translation requires approval at each translation gate, and the autonomy theory ensures those approvals are always required. It is enabled by the **novelty theory** — uniform treatment means the oversight burden is predictable (always 5 gates), which is only sustainable because the framework does not attempt to process high task volumes.
