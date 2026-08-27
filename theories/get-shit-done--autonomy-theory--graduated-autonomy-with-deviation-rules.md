# Theory: Graduated Autonomy with Deviation Rules

## Metadata
- **Framework**: get-shit-done
- **Theory Type**: autonomy-theory
- **Spectrum Position**: strongly graduated-autonomy
- **Date Extracted**: 2026-03-31

## The Theory

GSD holds that agent autonomy should be graduated -- proportional to the risk and reversibility of each decision. Rather than requiring human approval at every gate (constant oversight) or granting blanket autonomy for all actions, GSD encodes a precise decision tree that classifies deviations by type and assigns each a response level. The 4 deviation rules create a trust gradient: agents may auto-fix bugs (Rule 1, lowest risk), auto-add missing critical functionality (Rule 2), auto-fix blocking issues (Rule 3), but must ask about architectural changes (Rule 4, highest risk). This gradient is complemented by 3 checkpoint types with a heavy-tailed distribution: human-verify (90%), decision (9%), human-action (1%). The 90% figure appears high but these are lightweight verification checkpoints, not decision gates. The framework further recommends `--dangerously-skip-permissions` for full autonomy, signaling that the ideal operating mode removes even platform-level approval gates. The implicit theory is that well-structured agents in fresh context with clear specifications are trustworthy for most decisions, and human involvement should be reserved for genuinely consequential choices.

## Spectrum Positioning

### The Spectrum
Autonomy theories range from constant oversight to graduated autonomy:
- `constant-oversight` <-------------> `graduated-autonomy`

### This Framework's Position
GSD sits at the strongly graduated-autonomy end:
- **4 deviation rules with explicit priority**: A deterministic decision tree that classifies every deviation by type and risk level. Rules 1-3 (auto-fix bugs, auto-add critical, auto-fix blocking) cover the vast majority of deviations without human involvement. Only Rule 4 (architectural changes) requires human consultation.
- **Checkpoint type distribution (90%/9%/1%)**: Human-verify checkpoints (90%) are lightweight outcome checks, not blocking approval gates. Decision checkpoints (9%) require human choice between alternatives. Human-action checkpoints (1%) require the human to actually do something. This distribution concentrates human effort on the 10% of checkpoints that actually need human judgment.
- **`--dangerously-skip-permissions` recommendation**: The framework recommends disabling Claude Code's built-in permission system for tool execution. This is the strongest possible signal of trust in agent autonomy -- removing the platform's safety net.
- **Agent-initiated scope decisions**: Agents within waves can make scope decisions using deviation rules without escalating to the orchestrator. This is delegation of judgment, not just delegation of execution.
- **Error recovery autonomy**: When agents encounter errors, the deviation rules allow them to self-correct (Rules 1, 3) rather than stopping and waiting for human guidance.

### What the Opposite Would Look Like
A constant-oversight framework would require human approval at every gate, every decision point, and every scope change. It would not trust agents to self-correct bugs, add missing functionality, or fix blocking issues. Every deviation from the plan would trigger a human review. Tool execution would require per-operation approval. The human would be a gatekeeper, not a vision-holder. The Superpowers framework leans toward this end with approval required at every gate and the user serving as the primary quality gatekeeper throughout the process.

## Evidence

### Assumptions Explained
- **agents-auto-fix-safely-within-scope** (`assumptions/get-shit-done--llm-behavior--agents-auto-fix-safely-within-scope.md`): The foundational assumption enabling graduated autonomy. GSD assumes agents can safely fix bugs and add missing functionality without human oversight, provided the fix is within the task's scope boundary.
- **trust-via-skip-permissions** (`assumptions/get-shit-done--user-interaction--trust-via-skip-permissions.md`): The framework recommends maximum platform-level autonomy (skip permissions). This assumes the structural safeguards (fresh context, file ownership, verification) are sufficient to make tool-level permissions unnecessary.
- **fresh-context-per-agent** (`assumptions/get-shit-done--agent-capability--fresh-context-per-agent.md`): Fresh context enables autonomy. An agent operating in the PEAK-to-GOOD range of its context window is more trustworthy than a context-rotted agent, justifying greater autonomy.
- **wave-parallelism-task-independence** (`assumptions/get-shit-done--agent-capability--wave-parallelism-task-independence.md`): Independent tasks in parallel waves can be executed autonomously because their scope boundaries are non-overlapping. File ownership guarantees that autonomous agents cannot conflict.
- **verification-at-every-gate** (`assumptions/get-shit-done--development-workflow--verification-at-every-gate.md`): Verification at gates provides the safety net that enables autonomous execution between gates. The agent acts autonomously, then the outcome is verified. If the outcome is wrong, the gap closure cycle corrects it.
- **atomic-commits-enable-safety** (`assumptions/get-shit-done--development-workflow--atomic-commits-enable-safety.md`): Atomic commits make autonomous agent actions reversible. If an agent's autonomous deviation produces bad results, the commit can be reverted.

### Patterns Explained
- **deviation-rule-judgment** (`patterns/get-shit-done--cognitive--deviation-rule-judgment.md`): The core autonomy mechanism. 4 rules with explicit priority ordering convert open-ended deviation decisions into deterministic lookups. This is the operational definition of graduated autonomy.
- **checkpoint-pause-protocol** (`patterns/get-shit-done--behavioral--checkpoint-pause-protocol.md`): The 3 checkpoint types (90% verify, 9% decision, 1% human-action) define where human involvement occurs. The 90/9/1 distribution ensures humans are involved at strategically important moments rather than at every step.
- **automation-before-verification** (`patterns/get-shit-done--behavioral--automation-before-verification.md`): Agents automate first, then verify. This is an autonomy pattern: the agent acts on its own judgment, then the verification system catches mistakes. Contrast with verify-before-act, which requires approval before every action.
- **thin-orchestrator-delegation** (`patterns/get-shit-done--organizational--thin-orchestrator-delegation.md`): The orchestrator delegates real work to execution agents and trusts them to operate within deviation rules. The orchestrator does not micromanage; it delegates and verifies.
- **atomic-commit-per-task** (`patterns/get-shit-done--behavioral--atomic-commit-per-task.md`): Each autonomous agent produces exactly one atomic commit. This makes the unit of autonomous work clearly bounded and independently reversible.
- **gap-closure-cycle** (`patterns/get-shit-done--organizational--gap-closure-cycle.md`): When autonomous execution produces imperfect results, the gap closure cycle fixes the gaps iteratively. This is the recovery mechanism that makes autonomy safe -- the cost of autonomous mistakes is iteration, not catastrophe.

### Interceptions Explained
- **scope-boundary-enforcement** (`interceptions/get-shit-done--behavioral-guardrail--scope-boundary-enforcement.md`): Autonomy is bounded by scope. Agents may act freely within scope but must escalate when they reach the boundary. This is the structural constraint that makes graduated autonomy safe.
- **checkpoint-gate-system** (`interceptions/get-shit-done--failure-mode-countermeasure--checkpoint-gate-system.md`): Gates are the structural moments where autonomy pauses for verification. The gate system defines the rhythm of autonomous execution: act, verify, proceed or correct.
- **analysis-paralysis-guard** (`interceptions/get-shit-done--thought--analysis-paralysis-guard.md`): Prevents agents from being overly cautious (the opposite of autonomy failure). If the agent reads 5+ files without acting, the guard pushes it toward autonomous action. This interception actively promotes autonomy.
- **anti-bloat-guard** (`interceptions/get-shit-done--thought--anti-enterprise-pattern-detection.md`): Prevents agents from using their autonomy to over-engineer. Anti-bloat detection constrains what agents build autonomously, ensuring autonomy produces focused output rather than architectural astronautics.

## Explanatory Power

### What This Theory Predicts
1. **Deviation rules should be exhaustive**: If autonomy is graduated by decision type, the framework should classify all possible deviations into categories with assigned autonomy levels. *Confirmed* (4 rules cover the space: bugs, missing critical, blocking, architectural).
2. **Checkpoint density should be strategic, not uniform**: Checkpoints should occur at consequential moments (phase transitions, architectural decisions) rather than at every step. *Confirmed* (90% verify / 9% decision / 1% human-action distribution).
3. **Error recovery should be autonomous**: When agents encounter errors within scope, they should self-correct without human intervention. *Confirmed* (Rules 1 and 3 allow auto-fix of bugs and blocking issues).
4. **Platform permission bypass**: The framework should push toward removing platform-level permission gates that interrupt autonomous execution. *Confirmed* (`--dangerously-skip-permissions` recommendation).
5. **Reversibility mechanisms**: The framework should invest in making autonomous actions reversible rather than requiring pre-approval. *Confirmed* (atomic commits enable per-task revert).

### Predictions Confirmed
- 4 deviation rules exhaustively classify deviations by type and assign autonomy levels (prediction 1).
- Checkpoints are strategically concentrated: 90% lightweight verify, 9% decisions, 1% human action (prediction 2).
- Rules 1 and 3 allow autonomous error recovery without escalation (prediction 3).
- `--dangerously-skip-permissions` explicitly recommended for full autonomy (prediction 4).
- Atomic commits per task make every autonomous action independently reversible (prediction 5).

### Predictions Not Yet Tested
- **Deviation rule completeness**: The 4 rules may not cover all real-world deviations. Edge cases where no rule clearly applies would reveal gaps in the autonomy gradient. Testing with unusual deviation scenarios would probe this.
- **Skip-permissions risk profile**: The recommendation to skip permissions trades platform safety for execution speed. Measuring the actual failure rate (autonomous actions that cause harm) with and without permissions would quantify this risk.
- **Autonomy calibration accuracy**: The graduated autonomy model assumes agents are trustworthy for Rules 1-3 decisions. If agents frequently make poor auto-fix decisions (introducing bugs while fixing bugs), the autonomy gradient would need recalibration. Tracking autonomous decision outcomes would test this.
- **Checkpoint overhead**: The 90% human-verify rate may create substantial human overhead in practice, despite being "lightweight." Measuring actual human time spent on verify checkpoints would test whether the distribution truly minimizes human bottleneck.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Get-Shit-Done | Strongly graduated-autonomy | 4 deviation rules, 90/9/1 checkpoint distribution, `--dangerously-skip-permissions`, autonomous error recovery, atomic commit reversibility |
| Superpowers | Constant-oversight | Approval at every gate, user as primary quality gatekeeper, no deviation rules, no autonomous error correction, sequential execution for control |

## Interactions With Other Theories

- **Error theory**: The architectural error theory enables graduated autonomy. Fresh context (the primary defense against context rot) keeps agents in the PEAK-to-GOOD range, where they are trustworthy enough to make deviation decisions. If context rot were not architecturally mitigated, constant oversight would be necessary.
- **Compliance theory**: The deviation rule decision tree is the intersection of compliance and autonomy theories. The rules structurally define what the agent may do autonomously (compliance by construction) while grading the autonomy level by decision type.
- **Quality theory**: Outcome-correct verification provides the safety net that makes graduated autonomy viable. Agents act autonomously, then outcomes are verified. The quality theory provides the error-correction mechanism that the autonomy theory depends on.
- **Specification theory**: Better specifications (well-derived must-haves, clear scope boundaries) enable more autonomy. When the plan precisely defines what the agent should build, the agent needs less human guidance during execution. The specification theory front-loads human involvement so the autonomy theory can minimize it during execution.
- **Externalization theory**: The .planning/ directory externalizes scope boundaries, deviation decisions, and checkpoint state. This enables graduated autonomy across fresh-context boundaries -- each new agent can read the externalized autonomy context and continue operating at the appropriate trust level.
- **Novelty theory**: Discovery levels interact with autonomy: familiar tasks (Skip/Quick) can be executed with maximum autonomy, while novel tasks (Standard/Deep) may require more human checkpoints during the discovery phase. The autonomy gradient is modulated by task novelty.
