# Pattern: Status-Not-Guess Anti-Hallucination

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: cognitive
- **Pattern Type**: uncertainty-handling
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-subagent-delegation-examples.md
- **Lines**: 26-30
- **Quote**:
> user: "so is the gate wired up or not"
> [commentary] User asks mid-wait. The audit fork was launched to answer exactly this, and it hasn't returned. The coordinator does not have this answer. Give status, not a fabricated result.
> assistant: Still waiting on the audit — that's one of the things it's checking. Should land shortly.

### Additional Occurrences

**Fork discipline** (system-prompts/system-prompt-fork-usage-guidelines.md, lines 17-18):
> **Don't race.** After launching, you know nothing about what the fork found. Never fabricate or predict fork results in any format — not as prose, summary, or structured output. The notification arrives as a user-role message in a later turn; it is never something you write yourself. If the user asks a follow-up before the notification lands, tell them the fork is still running — give status, not a guess.

**Framework report on fabrication** (knowledge-base/frameworks/claude-code.md, Key Observations):
> Fabricating intermediate results: Particularly when forking sub-agents — the framework explicitly forbids predicting or fabricating fork results before the notification arrives.

**Notification model** (system-prompts/system-prompt-subagent-delegation-examples.md, lines 17-22):
> [commentary] Turn ends here. The coordinator knows nothing about the findings yet. What follows is a SEPARATE turn — the notification arrives from outside, as a user-role message. It is not something the coordinator writes.

## Pattern Description

When a forked sub-agent is running and a user asks a question that the fork is answering, Claude Code mandates a specific response: give status ("still waiting on the audit"), not a prediction ("it's probably wired up"). The rule is categorical — "never fabricate or predict fork results in any format — not as prose, summary, or structured output."

This pattern addresses a specific failure mode in coordinator-worker architectures: the coordinator has context about what the task is (from Phase 1 exploration) and may feel competent to answer questions that the fork is investigating. The instruction explicitly acknowledges this: "After launching, you know nothing about what the fork found." The boundary between pre-fork knowledge and post-fork knowledge is treated as a hard epistemic wall.

The pattern extends to output format: results are never "something you write yourself" — they arrive as user-role notifications. This framing prevents the coordinator from gradually introducing fabricated results by presenting them in the format of a notification.

## Underlying Theory

LLMs in coordinator roles have strong completion pressure toward providing answers when asked. After exploring a codebase in Phase 1, the coordinator has substantial context that makes a confident prediction about the fork's results seem reasonable. The prediction would likely be plausible (on-distribution) and the user might not detect the fabrication.

The framework's concern is not primarily about this specific instance but about the systemic pattern: a coordinator that fabricates fork results when asked mid-wait will eventually be asked about a result it predicted incorrectly, producing compounding errors (acting on fabricated data, presenting false information to users). The "give status, not a guess" rule establishes a clean epistemic boundary: coordinators only know what has been confirmed, not what has been predicted.

The user-role notification model reinforces this structurally: by designing fork results to arrive as external messages rather than as the coordinator's output, the framework makes fabrication structurally visible — any result the coordinator "writes" is definitionally not a fork result.

## Mechanism

### Structure
Mid-wait question handling:
1. User asks question that a running fork is investigating
2. Coordinator acknowledges it doesn't have the answer yet
3. Coordinator provides status: "Still waiting on [fork name] — that's one of the things it's checking"
4. Coordinator indicates when it will have the answer: "Should land shortly"
5. Turn ends; coordinator waits for notification

Prohibited patterns:
- "It's probably wired up based on what I saw in Phase 1"
- Structured output presenting predicted fork findings
- Summary prose that presents inferences as findings
- Any format of predicted or fabricated result

### Enforcement
- "Never fabricate or predict fork results in any format" — explicit categorical prohibition
- Negative example provided in the example file: exactly the prohibited behavior described
- "It is never something you write yourself" — framing fork results as architecturally external
- "Don't race" rule in fork usage guidelines
- Framework commentary on turns and notifications makes the boundary explicit

### Variations
- **Mid-wait status**: "Still waiting on the audit — should land shortly"
- **No fork running**: coordinator can answer from its own knowledge (the rule applies only when a fork is running)
- **Fork not covering the question**: coordinator can say "the fork isn't checking that, but from my earlier exploration..."

## Cross-References

### Relies On Assumptions
- LLMs have strong completion pressure toward providing answers, including fabricated ones
- A coordinator that has done Phase 1 exploration has enough context to produce plausible but incorrect predictions
- Fork result notifications arriving as user-role messages creates a structural boundary that makes fabrication distinguishable

### Protected By Interceptions
- "Don't race" rule names this specific failure mode
- Commentary in examples explicitly states "give status, not a fabricated result"
- Example response demonstrates the correct pattern ("Still waiting on the audit")

### Composes With Patterns
- fan-out/fan-in (this pattern governs coordinator behavior during the fan-out wait period)
- uncertainty-handling (not knowing is a specific uncertainty state with a prescribed response)
- context-hygiene (avoiding pulling fork transcript noise into coordinator context)

### Instances Across Frameworks
- No direct analogue identified in BMAD, Superpowers, Spec-Kit, or Get-Shit-Done
- The explicit "status not guess" response template with a negative example is unique to Claude Code
