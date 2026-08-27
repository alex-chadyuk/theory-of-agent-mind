# Interception: Analysis Paralysis Guard

## Metadata
- **Framework**: get-shit-done
- **Type**: thought
- **Target Failure Mode**: Agent reads indefinitely without taking action
- **Delivery Mechanism**: prompt-text
- **Date Cataloged**: 2026-03-29

## Source Evidence

- **File**: agents/gsd-executor.md
- **Lines**: 184-192
- **Quote**:
> During task execution, if you make 5+ consecutive Read/Grep/Glob calls without any Edit/Write/Bash action:
> STOP. State in one sentence why you haven't written anything yet. Then either:
> 1. Write code (you have enough context), or
> 2. Report "blocked" with the specific missing information.
> Do NOT continue reading. Analysis without action is a stuck signal.

## The Interception

### Trigger
5 or more consecutive Read/Grep/Glob tool calls during task execution without any Edit/Write/Bash action.

### Redirect
Agent must stop reading, articulate (in one sentence) why it hasn't acted, then either write code or report being blocked with the specific missing information. The key redirect is "Do NOT continue reading" — it forces a binary decision: act or escalate.

### Mechanism
Inline prompt text in the executor agent definition. Operates as a self-monitoring heuristic — the agent must track its own tool call pattern and recognize when it has exceeded the threshold. No external enforcement (no hook or structural gate).

## Failure Mode Analysis

### What Goes Wrong Without This
The agent enters an infinite research loop: reading more files to "understand" the task, reading referenced files, reading imports, reading tests — building an ever-expanding context without producing output. This consumes context budget without progress, eventually leading to context exhaustion with nothing committed. The agent feels productive (it's learning) but produces no value.

### How Common Is This Failure
Moderately common. LLMs naturally prefer information-gathering over action when uncertain. The 5-read threshold suggests this happens frequently enough to warrant an explicit counter. The "Analysis without action is a stuck signal" phrasing implies the framework's authors have diagnosed this pattern in practice.

### Model Specificity
Applies to all LLMs, though more capable models may be better at recognizing when they have sufficient context. The 5-read threshold is calibrated empirically — it's loose enough to allow legitimate multi-file context building but tight enough to catch genuine analysis paralysis.

## Layering

### Layer Depth
First-order interception. Directly catches the failure mode of excessive reading without action.

### Related Interceptions
- Context depletion warning (analysis paralysis accelerates context exhaustion)
- Mandatory initial read (legitimate context loading that should NOT trigger this guard — the guard applies during task execution, after initial reads)

### Guards Pattern
- Mandatory initial read (distinguishes legitimate reads from paralysis)
- Atomic commit per task (the goal is to produce commitworthy output)

### Based On Assumption
- Agents can get stuck in information-gathering loops
- 5 consecutive reads without action reliably indicates a stuck state

## Effectiveness

### Evidence of Effectiveness
The 5-read threshold suggests empirical tuning — it's specific enough to imply testing with real agent behavior.

### Potential Weaknesses
1. Self-monitoring: The agent must track its own tool calls, which is unreliable — there's no external counter.
2. Some tasks legitimately require reading many files (refactoring, integration work) before acting.
3. The binary choice (write or report blocked) may not cover "I need to read 2 more specific files" scenarios.

### Comparable Approaches
- Superpowers framework doesn't have an explicit analysis paralysis guard — its approach is more about positive instruction (read-before-write followed by clear action steps) rather than detecting negative patterns.
