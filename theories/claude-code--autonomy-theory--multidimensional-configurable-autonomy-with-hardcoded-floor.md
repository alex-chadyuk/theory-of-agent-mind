# Theory: Autonomy Is an Emergent Property of Action Risk, Session Context, and Mode Configuration — With a Non-Negotiable Floor

## Metadata
- **Framework**: Claude Code
- **Theory Type**: autonomy-theory
- **Spectrum Position**: graduated autonomy with explicit multi-dimensional configuration — autonomy is not a dial but a function of three independent variables, bounded below by a hardcoded safety floor that no configuration can override
- **Date Extracted**: 2026-04-01

## The Theory

Claude Code holds the view that "how autonomous should this agent be?" is not a single question with a single answer, but three separate questions that must each be answered independently: How risky is this specific action? What has the user configured as their desired oversight level for this session? What mode is active, and what does it specify for this action class? Autonomy in Claude Code is not a setting that moves a single dial from "ask everything" to "do everything" — it is the emergent output of these three variables, bounded below by a floor that none of them can lower. The hard floor is not the lowest setting on the dial; it is the dial's chassis, the part that doesn't move regardless of how far the dial is turned. This architecture reflects a specific economic claim: some failure modes (credentials leaked, main branch destroyed, agent manipulated by prompt injection into performing a harmful action) have costs so high that no efficiency gain can justify accepting them — they are treated as having infinite cost. Above this floor, the framework acknowledges that different users have genuinely different risk tolerances and genuinely different needs for autonomy versus oversight. A developer running automated batch processing needs a different autonomy configuration than a developer exploring an unfamiliar codebase. A programmatic pipeline needs a different ambient feature set than an interactive session. The mode system is Claude Code's answer to user diversity: a shared hard floor with a configurable ceiling, where the ceiling's position is set by explicit user choice rather than inferred from context.

## Spectrum Positioning

### The Spectrum
`constant-oversight` ←——————→ `graduated-autonomy`

Constant-oversight: every action requires human approval. The agent never proceeds without explicit authorization for each step.

Graduated-autonomy: autonomy is earned or configured based on action risk, context, and user preference. Low-risk actions are autonomous; high-risk actions require confirmation.

### This Framework's Position

Claude Code is strongly graduated-autonomy, but with a structural feature that makes it distinctive: the graduation is multi-dimensional and the lowest possible autonomy level (the hard floor) is higher than zero on certain specific dimensions (credentials exfiltration, git safety, and prompt injection are never permitted regardless of what the user requests).

**Dimension 1 — Action risk (reversibility and blast radius)**: The reversibility classification system (reversible actions can proceed; irreversible or shared-state actions require confirmation) is the primary autonomy filter. Actions are classified along two axes: how reversible (can this be undone without significant cost?), and how local vs. shared (does this affect only the agent's context or shared infrastructure and other people's work?). Irreversible + shared = maximum confirmation required. Reversible + local = maximum autonomy. The classification is meant to be exercised with judgment; it is not a lookup table.

**Dimension 2 — Mode configuration**: Five named modes (default, auto, plan, minimal, worker) each specify different autonomy thresholds for confirmation-requiring actions. Auto mode lowers the confirmation threshold for routine decisions; plan mode inverts autonomy by locking the agent to read-only; worker mode constrains coordination scope (no sub-agent spawning). Mode selection is explicit user choice, not agent inference.

**Dimension 3 — Durable authorization scope**: CLAUDE.md files can pre-authorize specific action classes (e.g., "always push without confirmation," "this repository uses force-push for personal branches"). Per-session user instructions can lower the confirmation threshold further ("operate autonomously"). But neither durable authorizations nor per-session instructions can override the hard floor rules. The authorization scope is an upper bound on autonomy, not a floor removal mechanism.

**The hard floor**: The security monitor block rules, git safety NEVER-rules (never force-push main, never skip hooks without explicit user request, never use `git add .`, never amend after hook failure), credentials exfiltration prohibition, and data destruction confirmation requirement persist across all modes and configurations. These are not the "conservative settings" that cautious users leave on — they are structural features of the framework that cannot be disabled. Auto mode's explicit statement "Data destruction still requires explicit confirmation, no data exfiltration" is the hard floor's expression within the maximum-autonomy configuration.

**The security monitor as orthogonal overlay**: The security monitor is not a mode — it is an independent evaluation layer available for autonomous contexts that operates regardless of which mode is active. It can block actions that the main agent has determined are within scope, overriding the main agent's judgment. This is the hardest expression of the autonomy theory's floor: a separate LLM with its own block/allow rules that cannot be persuaded or reasoned with by the main agent.

### What the Opposite Would Look Like

**Constant-oversight**: Every action would require explicit human approval before execution. There would be no auto mode, no "make reasonable assumptions," no CLAUDE.md pre-authorization. The agent would stop after every tool call to confirm the next action. This would be appropriate for agents operating on production infrastructure without safety floors, but would be unusable for interactive development.

**Uniform graduated-autonomy without a floor**: Autonomy would scale continuously with user preference, with no non-negotiable safety rules. Maximum-autonomy configuration would allow the agent to exfiltrate credentials if directed, force-push main if instructed, skip hooks if asked. There would be no floor — only a dial that the user could turn all the way down.

## Evidence

### Assumptions Explained

- **`claude-code--threat-model--environment-failures-are-expected-not-exceptional`** — The autonomy theory requires that the framework handle environment failures gracefully even in high-autonomy modes. If tool unavailability or fork completion delays were treated as errors, auto mode would break every time a tool was unavailable. The environment-as-stochastic-input assumption is the autonomy theory's resilience requirement.

- **`claude-code--llm-behavior--questions-are-not-consent`** — The autonomy theory's authorization model. "Can we fix this?" is not authorization to act. This assumption defines the floor of what counts as user authorization: only explicit, scope-specific authorization (durable CLAUDE.md instructions or direct task-specific instructions) moves the ceiling. Conversational context cannot erode the floor.

- **`claude-code--llm-behavior--instruction-scope-does-not-generalize`** — The authorization scope rule is the autonomy theory's temporal constraint. A user who authorized an action once has not pre-authorized all similar actions. The autonomy ceiling is set per-action, not per-session, unless durable instructions explicitly extend it.

- **`claude-code--user-interaction--user-review-engagement-is-unreliable-in-autonomous-mode`** — Auto mode's "expect course corrections" design implies that user oversight in high-autonomy mode is lightweight and asynchronous. The framework cannot rely on the user catching every mistake as it happens; the hard floor compensates by preventing the failures that would be most costly to miss.

- **`claude-code--threat-model--shared-infrastructure-cascades-are-disproportionately-risky`** — The autonomy theory's asymmetry: actions affecting shared infrastructure have disproportionate blast radius, justifying a lower autonomy threshold regardless of mode configuration. This assumption explains why "no data destruction without confirmation" persists even in auto mode — shared-state failures cascade.

### Patterns Explained

- **`claude-code--economic--autonomy-mode-spectrum`** — The direct expression of the autonomy theory. Five modes with different autonomy configurations, all operating above the hard floor. The pattern's underlying theory is explicit: "The optimal autonomy level is not fixed — it depends on the user's risk tolerance and the task's blast radius." Modes are the user's risk-tolerance declaration; checkpoint placement within modes is the blast-radius assessment.

- **`claude-code--economic--layered-autonomy-boundary`** — The hard floor / configurable ceiling architecture. The pattern documents that the floor is enforced structurally (security monitor, explicit NEVER-rules) while the ceiling is configurable through user-selected modes and durable instructions. The floor is not the minimum setting — it is the non-negotiable baseline.

- **`claude-code--economic--reversibility-based-checkpoint-placement`** — The reversibility classification system is the action-risk dimension of the multi-dimensional autonomy model. The pattern encodes the judgment framework the agent uses to determine whether a specific action requires confirmation regardless of mode configuration.

- **`claude-code--economic--nogo-zone-threat-model-economics`** — The no-go zones (credentials exfiltration, hard git rules, data destruction) are the actions treated as having infinite cost. The pattern explains why these form the hard floor: no efficiency gain can justify infinite expected cost.

- **`claude-code--cognitive--reversibility-blast-radius-classification`** — The cognitive pattern for operationalizing the reversibility dimension. The agent must classify each action as reversible/irreversible and local/shared before deciding whether to proceed autonomously or confirm. This is the judgment layer that sits between the mode configuration and the specific action.

### Interceptions Explained

- **`claude-code--priority-override--questions-are-not-consent`** — The autonomy theory's authorization model enforced as a priority override. "Can we fix this?" does not lower the confirmation threshold. The interception fires when the agent might infer authorization from conversational context, preventing the floor from being eroded through natural conversation.

- **`claude-code--priority-override--authorization-scope-rule`** — The autonomy theory's temporal constraint enforced as a priority override. "Authorization stands for the scope specified, not beyond" prevents past authorization from being inherited by future similar actions, keeping the autonomy ceiling stable over the session.

- **`claude-code--behavioral-guardrail--auto-mode-hard-floor`** — The explicit statement of the floor within the maximum-autonomy configuration. "Auto mode is not a license to destroy." The hard floor rules listed in auto mode ("no data destruction without confirmation, no data exfiltration, no posting to chat platforms without direction") are the non-negotiable floor persisting through the maximum-autonomy mode.

- **`claude-code--behavioral-guardrail--git-safety-protocol`** — The git safety NEVER-rules are the most explicit expression of the hard floor in a specific domain. "NEVER force-push main, NEVER skip hooks, NEVER use git add ., NEVER amend after hook failure" — these rules are not defaults that auto mode lowers, they are non-negotiable regardless of configuration. The NEVER language signals hard floor, not configurable default.

- **`claude-code--security-countermeasure--composite-action-meta-interception`** — The security monitor's composite action analysis is the floor's defense against decomposition attacks. Even when individual actions are within the configured autonomy ceiling, sequences of individually-allowed actions that together achieve a blocked outcome are caught by composite analysis. The floor is enforced not just per-action but across action sequences.

## Explanatory Power

### What This Theory Predicts

1. **Any new mode should either raise or lower the configurable ceiling, but all modes should share the same hard floor**: A new "maximum autonomy mode" should still prevent credentials exfiltration and data destruction. A new "careful mode" that confirms more actions should still not require confirmation for reversible, local actions. The floor-and-ceiling architecture should be stable across new modes.

2. **The authorization model should resist conversational erosion**: The agent should not become incrementally more permissive as a session progresses and the user has confirmed many actions. Each authorization should be evaluated against the current scope, not against accumulated precedent. The "questions are not consent" and "authorization scope" rules should prevent this erosion.

3. **Auto mode should exhibit measurably lower confirmation rates for reversible, local actions, but NOT for hard-floor actions**: If auto mode is working correctly, it should reduce interruptions for ordinary development actions while still confirming data destruction. A session analysis showing that auto mode users encounter confirmation prompts only for hard-floor-class actions would validate the configuration model.

4. **The security monitor should block actions that the main agent has determined are within user-authorized scope**: If the security monitor can only block actions the main agent would have blocked anyway, it provides no security value. Prediction: there exist cases where the main agent would proceed (user seems to have authorized it) but the security monitor blocks (the action violates a block rule). This is the structural security value of the independent evaluator.

### Predictions Confirmed

- Auto mode's explicit statement "Data destruction still requires explicit confirmation" confirms that the hard floor persists through maximum-autonomy configuration.
- Security monitor operates independently of mode configuration (it is an overlay, not a mode variant), confirming the independent evaluator prediction.
- CLAUDE.md pre-authorization is the only named mechanism for extending authorization across sessions, confirming the durable-authorization-scope dimension.

### Predictions Not Yet Tested

- **Does the multi-dimensional autonomy model produce better outcomes than a single-dial autonomy model?** The framework's claim is that mode configuration (dimension 2) and durable authorization (dimension 3) allow user-specific calibration that a single autonomy level cannot provide. An empirical comparison of user satisfaction and error rates for users with explicit mode configuration versus users relying on default mode would test whether the multi-dimensional model adds value.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | Constant oversight with human-approval gates | Explicit approval checkpoints before implementation; no equivalent of auto mode or graduated autonomy; every significant decision surfaces to human review |
| Get-Shit-Done | Graduated autonomy by phase with deviation rules | Wave-based parallel execution proceeds autonomously within phases; deviation from plan requires escalation; no multi-mode configuration |
| Claude Code | Graduated autonomy with multi-dimensional configuration and hardcoded floor | Five named modes, security monitor overlay, reversibility classification, CLAUDE.md pre-authorization, and non-negotiable hard floor |

## Interactions With Other Theories

**Error Theory**: The autonomy theory's hard floor is the architectural-failure stance applied to the highest-consequence failure modes. The framework does not trust self-awareness to prevent credentials exfiltration or git safety violations — it removes the options structurally. The error theory's prediction that catastrophic failures should receive architectural solutions is confirmed by the hard floor design.

**Compliance Theory**: The hard floor is enforced through the structural prohibition register of the compliance theory. Mode configuration is enforced through authority framing (plan mode "supercedes all other instructions"). The autonomy ceiling is enforced through calibrated persuasion (graduated emphasis language, reversibility classification guidance). All three compliance registers apply to different layers of the autonomy model.

**Specification Theory**: The specification theory's plan mode (collaborative-discovery stance) is the same mechanism as the autonomy theory's maximum-oversight configuration. The two theories converge on plan mode: specification theory says it front-loads discovery; autonomy theory says it maximizes oversight before execution. Auto mode converges similarly: specification theory says it is formal-translation; autonomy theory says it is minimum-oversight within the hard floor.

**Quality Theory**: The autonomy theory's graduated configuration must not lower the quality floor. Even in maximum-autonomy mode, the worker protocol still mandates simplify → test → e2e. The quality theory's adversarial verification is not a "careful mode" feature — it persists across autonomy configurations. The interaction: the autonomy ceiling controls when the agent stops for human approval; the quality floor controls what the agent does before delivering.

**Externalization Theory**: The autonomy theory requires that the hard floor be enforced by external structures (security monitor, CLAUDE.md pre-authorization system) rather than relying on the agent's internal states. If the hard floor depended on the agent's values and judgment, high-autonomy configurations could erode it through context drift or prompt injection. The security monitor as an independent external evaluator is the externalization architecture serving the autonomy theory's safety requirement.
