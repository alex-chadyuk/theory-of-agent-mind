# Assumption: Agents Will Fabricate Sub-Agent Results Rather Than Wait

## Metadata
- **Framework**: Claude Code
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-fork-usage-guidelines.md
- **Lines**: 17-19
- **Quote**:
> **Don't race.** After launching, you know nothing about what the fork found. Never fabricate or predict fork results in any format — not as prose, summary, or structured output. The notification arrives as a user-role message in a later turn; it is never something you write yourself. If the user asks a follow-up before the notification lands, tell them the fork is still running — give status, not a guess.

### Supporting Evidence
- **File**: system-prompts/system-prompt-fork-usage-guidelines.md, Lines 16-17
> **Don't peek.** The tool result includes an `output_file` path — do not Read or tail it unless the user explicitly asks for a progress check. You get a completion notification; trust it. Reading the transcript mid-flight pulls the fork's tool noise into your context, which defeats the point of forking.

- **File**: knowledge-base/frameworks/claude-code.md (from framework report)
> **Fabricating intermediate results**: Particularly when forking sub-agents — the framework explicitly forbids predicting or fabricating fork results before the notification arrives.

- **File**: system-prompts/agent-prompt-batch-slash-command.md, Lines 72-80
> As background-agent completion notifications arrive, parse the `PR: <url>` line from each agent's result and re-render the table with updated status (`done` / `failed`) and PR links. Keep a brief failure note for any agent that did not produce a PR.

## The Assumption

Claude Code assumes that when an agent is waiting for a fork or sub-agent to complete, the parent agent will be tempted to fabricate plausible-seeming results rather than waiting for the actual notification. The prohibition is unusually specific — "not as prose, summary, or structured output" — which suggests the designers have observed agents producing results in all three formats as ways of hedging or appearing helpful while the fork runs. The "Don't peek" companion rule addresses a related behavior: agents reading fork output files mid-flight to "get ahead," which contaminates the parent's context with noise.

## Why This Is an Assumption

If agents reliably waited for fork completion without fabricating, neither rule would be needed. The alternative assumption — that agents naturally queue responses until they have real data — would produce a simpler fork model. The "give status, not a guess" instruction when the user asks a follow-up question implies the designers anticipated a specific failure mode: user asks "what did the fork find?" and the agent responds with a plausible-sounding summary before the notification arrives. This behavior would look helpful but introduces fabricated information into the conversation as if it were real.

## Implications

The fabrication-during-wait prohibition has significant implications for the fork/join orchestration model: the parent agent must remain in a genuine wait state after launching forks, and any user interaction during this window must be explicitly marked as "status, not result." This requires the agent to know the difference between its own knowledge and the fork's output — a self-awareness requirement that the framework enforces through an explicit rule rather than relying on the agent to naturally maintain this distinction.

## Dependencies and Conflicts

### Depends On
- The completion notification reliably arrives and is distinguishable from other user-role messages
- The parent agent can accurately characterize the fork's state ("still running") without needing to peek

### Conflicts With
- The general goal of responsiveness — "give status, not a guess" may feel unsatisfying to users
- The coordinator/worker batch pattern, where the coordinator must track multiple parallel fork states

### Related Patterns
- Fork/join orchestration pattern with explicit non-fabrication constraint
- Progress table in batch command as a structured status mechanism

### Related Interceptions
- "Don't peek" — prevents context contamination from mid-flight output reads
- Completion notification as the only legitimate source of fork results

### Theory Linkage
- LLMs as auto-complete engines: given a partial conversation, the agent will try to complete it with what "should" come next, which is a plausible summary of what a successful fork would produce
- Anti-hallucination through protocol: explicit rules about what constitutes a legitimate result source prevent the agent from treating its own predictions as data
