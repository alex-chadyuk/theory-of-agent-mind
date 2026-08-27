# Interception: Mode Recommendation Forces Context-Aware Mapping

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0
- **Type**: attention-director
- **Target Failure Mode**: Agent presenting four execution modes (Sequential / Parallel / Full Autonomous / Manual) as a flat menu, letting the user pick blind without considering project criticality, user experience level, or time pressure
- **Delivery Mechanism**: prompt-text (Step 11 AI-judgment block)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 229-247
- **Quote**:
> ### Step 11: Choose Next Action
>
> Use AskUserQuestion:
>
> **Question**: "PRD and tasks ready. How to proceed?"
> - **Show TaskMaster Commands** (default): Display command reference, then exit skill
> - **Autonomous Execution**: Ask follow-up for execution mode
>
> **If Autonomous Execution selected**, ask execution mode:
> - **Sequential to Checkpoint** (recommended): Tasks one-by-one until next USER-TEST
> - **Parallel to Checkpoint**: Independent tasks in parallel until USER-TEST
> - **Full Autonomous**: All tasks parallel, skip user validation
> - **Manual Control**: User decides each task
>
> **AI judgment**: Recommend mode based on context:
> - First-time/critical: Sequential
> - Experienced/non-critical: Parallel
> - Trusted/time-critical: Full Autonomous
> - Complex/learning: Manual

## The Interception

### Trigger
Triggered at Step 11 when (a) the user has selected "Autonomous Execution" and (b) the four-way mode choice is about to be presented. Always-on within that branch.

### Redirect
The agent is redirected from "list four modes neutrally" to "make a context-specific recommendation". The four context-mode pairs explicitly map situations to modes:
- "First-time/critical" → Sequential
- "Experienced/non-critical" → Parallel
- "Trusted/time-critical" → Full Autonomous
- "Complex/learning" → Manual

The agent must consult the project context (gathered in Step 4 discovery: complexity, timeline, taskmaster experience, criticality signals) and surface a recommendation, not abdicate the choice.

### Mechanism
**AI-judgment block**: this is one of only four explicit "**AI judgment:**" markers in the v3.0 SKILL.md (Step 6, 7, 10.5, 11). The marker signals to the agent that this is a *required* exercise of judgment, not optional.

**Bidirectional menu**: the user still chooses (the framework respects user authority — see `priority-override--needs-work-soft-gate` for the same pattern), but the agent's recommendation is presented first and labelled "(recommended)" for the default Sequential option. The framework biases the choice without forcing it.

**Mapping table**: by enumerating four context-mode pairs, the framework gives the agent a concrete decision rule. This is a small **decision-tree pattern** embedded in the prompt — analogous to the GSD planner's deviation rule judgment.

## Failure Mode Analysis

### What Goes Wrong Without This
Two failure modes:
1. **Neutral abdication**: Agent presents the menu without comment, user picks based on name appeal ("Full Autonomous sounds powerful") rather than fit, and the project ends up in a mode mismatched to its risk profile (e.g. critical project on Full Autonomous → no human checkpoint).
2. **Default-pick bias**: Without a contextual recommendation, the user picks the first option, which may not be appropriate.

A more subtle third mode: the agent makes a recommendation but doesn't explain *why*. The framework's mapping gives the *reason* alongside the suggestion, encouraging informed user choice.

### How Common Is This Failure
Common when LLM agents present multiple-choice menus. The framework is unusually attentive to this — most peer frameworks present mode menus as flat lists.

### Model Specificity
General. Models with stronger sycophancy tendencies (Claude variants particularly) might bias toward "give the user what they seem to want" rather than recommending against it. The mapping table provides cover for the agent to recommend against the user's apparent preference (e.g. recommending Sequential when the user asked for "fastest possible").

## Layering

### Layer Depth
**First-order** at the immediate decision, but it operates as a **meta-rule about how to present mode choices**. It guards against the failure mode of "treating user choice as the only mechanism" — the framework wants user choice *plus* informed recommendation.

### Related Interceptions
- `prd-taskmaster--priority-override--needs-work-soft-gate` — same shape (recommend without forcing)
- `prd-taskmaster--failure-mode-countermeasure--retry-once-then-skip-cascade-circuit-breaker` — Full Autonomous mode's retry rule is the safety net for users who pick the riskiest mode against advice
- `prd-taskmaster--attention-director--preflight-environmental-routing` — the discovery questions this consults are gathered earlier in the workflow

### Guards Pattern
- `automation-boundary` economic pattern — explicitly draws the line between automated and human decision-making
- `cost-quality-tradeoff` economic pattern — modes vary along a quality (validation density) vs speed axis
- `decision-tree` cognitive pattern — the four context-mode pairs are a small decision tree

### Based On Assumption
- `prd-taskmaster--user-interaction--user-needs-context-aware-recommendation`
- `prd-taskmaster--llm-behavior--default-pick-bias-on-flat-menus`
- `prd-taskmaster--agent-capability--reasoning-on-project-criticality` — the agent is assumed capable of mapping signals to recommendations
- `prd-taskmaster--quality-theory--mode-fit-affects-outcome-quality`

## Effectiveness

### Evidence of Effectiveness
- **Explicit "(recommended)" tag** on Sequential — anchors the user toward the safest default.
- **Four context-mode pairs** — a complete enumeration over the relevant axes (criticality, experience, time pressure, complexity).
- **AI-judgment marker** — flagged as one of only four judgment exercises in the workflow, focusing agent attention.
- **Inverse to the no-proceeding-without-taskmaster gate**: this interception *increases* user choice space by making the choice better-informed; the Taskmaster gate *removes* user choice entirely. The framework calibrates intervention to risk.

### Potential Weaknesses
- **Mapping is simplistic**: only one axis per mode (criticality, experience, time, complexity). Real projects combine these — a critical project under time pressure has no clean recommendation.
- **No discovery linkback**: the AI-judgment block does not explicitly reference Question 11 ("estimated complexity") or Question 12 ("timeline expectations") from Step 4. The agent must remember to consult them.
- **Full Autonomous warning is absent here**: the v2.0 pre-codify file warned more explicitly that Full Autonomous "Skips user validation"; the v3.0 codified text reduces this to "All tasks parallel, skip user validation" inline. The cautionary framing is weaker.
- **Manual Control is recommended for "Complex/learning"** — but Manual Control offers no mode-specific scaffolding beyond user commands; if the project is genuinely complex, the user might benefit more from Sequential than from manual decision-by-decision.
- **No re-recommendation**: if the user picks against the recommendation and tasks start failing, the framework does not re-evaluate and suggest mode change.

### Comparable Approaches
- BMAD's quick-dev vs full-dev workflow choice has similar shape — recommend based on context, accept user override.
- Get-Shit-Done has explicit profile-based recommendations driven by user behavioural profiling.
- OpenSpec has no mode taxonomy.
- Claude Code's permission-mode taxonomy (default/auto/plan/minimal/worker) is more elaborate but similar spirit.
- The mapping pattern (four context-mode pairs) is concise relative to peer frameworks and arguably under-specified — a richer multi-axis decision tree would handle ambiguous cases better.

### Note on Persuasion-Based Texture
This interception retains some v2.0 persuasion-based DNA. The "**AI judgment**:" marker, the recommendation language, and the named context-mode pairs are all *advisory* mechanisms — the framework cannot force the user to pick the recommended mode. Compare with the structural Taskmaster gate. The framework's compliance-theory is mixed: structural for substrate, persuasive (with calibrated severity) for content and choice.
