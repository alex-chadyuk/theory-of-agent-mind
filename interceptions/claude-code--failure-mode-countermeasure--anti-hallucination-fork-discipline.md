# Interception: Anti-Hallucination Fork Discipline

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Result fabrication in multi-agent orchestration -- coordinator agent predicting, summarizing, or inventing fork results before the notification arrives, presenting hallucinated outputs as if they were real fork findings
- **Delivery Mechanism**: prompt-text (system-prompt-fork-usage-guidelines.md)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: system-prompts/system-prompt-fork-usage-guidelines.md
- **Lines**: 16-18
- **Quote**:
> **Don't peek.** The tool result includes an `output_file` path — do not Read or tail it unless the user explicitly asks for a progress check. You get a completion notification; trust it. Reading the transcript mid-flight pulls the fork's tool noise into your context, which defeats the point of forking.
>
> **Don't race.** After launching, you know nothing about what the fork found. Never fabricate or predict fork results in any format — not as prose, summary, or structured output. The notification arrives as a user-role message in a later turn; it is never something you write yourself. If the user asks a follow-up before the notification lands, tell them the fork is still running — give status, not a guess.

## The Interception

### Trigger
Two related triggers: (1) The agent has launched forks and the user asks a follow-up question about the fork's work before the notification arrives -- "peeking" at the output file or generating a predicted answer. (2) The agent considers generating a summary, estimate, or anticipatory description of what the fork will likely find.

### Redirect
- Don't peek: trust the completion notification; do not Read the output_file mid-flight
- Don't race: give the user status ("the fork is still running"), not a guess about what it found
- The notification content is the only valid source of fork results; the coordinator never authors fork results itself

### Mechanism
Inline behavioral rules in the fork usage guidelines. Two named anti-patterns ("Don't peek" and "Don't race") are given specific names, making them memorable handles. The "give status, not a guess" formulation provides a specific redirect for the "user asks during fork" scenario.

## Failure Mode Analysis

### What Goes Wrong Without This
In a coordinator/worker architecture, the coordinator has context about what the fork was asked to do. When a user asks "what did the explore fork find?", the coordinator has enough information to generate a plausible answer -- one that draws on training knowledge about the codebase rather than the fork's actual findings. This hallucinated answer:
1. May be wrong about what the fork actually found (the fork may have discovered something surprising)
2. May be presented as if it were actual fork output, confusing the user about the source of the information
3. Creates a false sense of having the fork's findings when the fork hasn't reported yet

The "Don't peek" variant is subtler: reading the output file mid-flight doesn't produce hallucinations but defeats the efficiency purpose of forking (the tool noise floods the coordinator's context).

### How Common Is This Failure
Result fabrication in anticipation of actual results is a documented multi-agent failure mode. The named patterns ("Don't peek," "Don't race") suggest these were common enough to deserve names. The specific redirect ("give status, not a guess") implies the failure mode was observed in the form of agents guessing rather than waiting.

### Model Specificity
This failure exploits Claude's fluency -- the coordinator can generate plausible-sounding fork results because it has the same training and context as the fork. The fabrication is not random noise but a coherent-sounding response that may closely resemble the actual fork's findings, making it hard to detect.

## Layering

### Layer Depth
First-order countermeasure against result fabrication. The "give status, not a guess" redirect is specifically designed for the social pressure scenario (user is waiting and asks for an update). Without this specific redirect, the agent under social pressure to be helpful would generate a guess rather than admit it doesn't know yet.

### Related Interceptions
- `claude-code--thought--verification-rationalization-intercept` -- both intercept the agent's tendency to substitute confident-sounding answers for actual evidence
- The "output_file" path mention in the fork tool result creates a temptation to peek; explicitly naming this temptation and blocking it preempts the failure

### Guards Pattern
Guards the integrity of the fork/join pattern. Without this countermeasure, the fork/join pattern can produce false confidence: the coordinator presents fabricated fork findings to the user, who then makes decisions based on hallucinated research.

### Based On Assumption
Fork completion notifications are reliable and timely enough that the coordinator can reasonably wait for them rather than predicting results. This assumes the fork infrastructure reliably delivers notifications and that the wait time is acceptable to the user.

## Effectiveness

### Evidence of Effectiveness
The "give status, not a guess" formulation is unusually precise -- it names both the right action (status) and the wrong action (guess) in a single memorable phrase. The naming of anti-patterns ("Don't peek," "Don't race") indicates these are considered established failure modes, not hypothetical ones.

### Potential Weaknesses
1. The rule prohibits fabrication in "any format -- not as prose, summary, or structured output" -- but an agent might provide context ("based on what I asked the fork to do, I expect it will find...") that technically complies with the no-fabrication rule while still biasing the user's expectations.
2. "Give status, not a guess" assumes the agent knows the fork is still running. If the notification mechanism is unreliable, the coordinator may be uncertain whether the fork has completed or is still running.
3. The Don't Peek rule relies on the agent not calling Read on the output_file path. There is no structural prevention (the Read tool is available); the only enforcement is the prompt rule.

### Comparable Approaches
No other analyzed framework has a specific anti-fabrication rule for sub-agent results. Most frameworks either don't use sub-agents or don't have explicit rules about how coordinators should behave while waiting for sub-agent results. The "give status, not a guess" formulation is distinctive and has no equivalent in analyzed frameworks.
