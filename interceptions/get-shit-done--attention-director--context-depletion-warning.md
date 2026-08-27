# Interception: Context Depletion Warning Injection

## Metadata
- **Framework**: get-shit-done
- **Type**: attention-director
- **Target Failure Mode**: Context window exhaustion leading to degraded output quality
- **Delivery Mechanism**: hook
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: hooks/gsd-context-monitor.js
- **Lines**: 14-19, 82-142
- **Quote**:
> Thresholds:
>   WARNING  (remaining <= 35%): Agent should wrap up current task
>   CRITICAL (remaining <= 25%): Agent should stop immediately and save state
>
> Debounce: 5 tool uses between warnings to avoid spam
> Severity escalation bypasses debounce (WARNING -> CRITICAL fires immediately)

And the injected messages:

> CONTEXT WARNING: Usage at ${usedPct}%. Remaining: ${remaining}%. Context is getting limited. Avoid starting new complex work. If not between defined plan steps, inform the user so they can prepare to pause.

> CONTEXT CRITICAL: Usage at ${usedPct}%. Remaining: ${remaining}%. Context is nearly exhausted. Do NOT start new complex work or write handoff files -- GSD state is already tracked in STATE.md. Inform the user so they can run /gsd:pause-work at the next natural stopping point.

## The Interception

### Trigger
Fires on every PostToolUse/AfterTool event when the remaining context percentage drops below 35% (WARNING) or 25% (CRITICAL). Reads metrics from a bridge file written by the statusline hook at `/tmp/claude-ctx-{session_id}.json`. Debounced to fire every 5 tool uses, but severity escalation from WARNING to CRITICAL bypasses the debounce.

### Redirect
At WARNING level: agent is told to avoid starting new complex work and to inform the user about limited context. At CRITICAL level: agent is told to stop immediately, not write handoff files (since STATE.md already tracks state), and direct the user to run `/gsd:pause-work`. The framework specifically prevents the agent from autonomously creating handoff artifacts -- it must inform the human and let them decide.

### Mechanism
JavaScript hook registered on the PostToolUse event (AfterTool for Gemini). Reads metrics from a temp file bridge written by the statusline hook, then injects an `additionalContext` message into the agent's conversation via the hook output. The message appears as injected context the agent sees but the user does not (unless the agent relays it). Uses debounce counter persisted to a separate temp file to avoid spamming.

## Failure Mode Analysis

### What Goes Wrong Without This
Without context awareness, the agent continues starting new complex work as context fills up. Quality degrades progressively (the planner agent documents this as a "Quality Degradation Curve": 0-30% PEAK, 30-50% GOOD, 50-70% DEGRADING, 70%+ POOR). The agent may produce rushed, minimal implementations or hallucinate completions. In GSD's multi-step workflows, starting a new plan step near context exhaustion risks incomplete execution with no clean save point.

### How Common Is This Failure
Very common. All current LLMs degrade as their context fills. This is considered a fundamental architectural constraint rather than a rare edge case. The framework's entire multi-agent architecture (fresh 200K context per spawned agent) is designed around this limitation.

### Model Specificity
Applies to all LLMs that use fixed-size context windows. The thresholds (35%/25%) are tuned empirically and may need adjustment per model. The hook detects both Claude Code and Gemini runtimes and adjusts the event name accordingly.

## Layering

### Layer Depth
First-order interception. Directly addresses the failure mode of context exhaustion.

### Related Interceptions
- Quality Degradation Curve (planner's scope estimation rules limit plans to ~50% context)
- Fresh Context Per Agent (architectural principle that spawns new agents with clean context)
- Scope Sanity dimension in plan-checker (prevents plans that would exceed context budget)

### Guards Pattern
Guards the entire execution pipeline by preventing degraded-context work from entering the codebase.

### Based On Assumption
LLMs produce progressively worse output as context fills. The agent itself cannot perceive its own context usage without external instrumentation.

## Effectiveness

### Evidence of Effectiveness
The hook includes several refinements suggesting iterative development: debounce logic to avoid spam, severity escalation bypass, stale metric detection (60s), GSD-specific vs generic messaging, and an explicit note referencing issue #884 about not using imperative commands that override user preferences. The non-GSD variant of the message is more advisory ("ask how they want to proceed") versus the GSD variant which references specific workflow commands.

### Potential Weaknesses
1. Relies on the statusline hook writing bridge metrics -- if the statusline hook is not installed or fails, the context monitor has no data and exits silently.
2. The 35%/25% thresholds are hardcoded -- different models or tasks may need different thresholds.
3. The agent can technically ignore the advisory message since it is not a hard gate.
4. Metrics older than 60 seconds are discarded, which could miss rapid context consumption.

### Comparable Approaches
Most frameworks lack any context awareness mechanism. Aider uses a "map" approach to summarize repository content to stay within context. Cursor uses background context management but doesn't expose warnings to the agent. GSD's approach of explicit threshold warnings is distinctive in making the agent itself aware of its resource constraints.
