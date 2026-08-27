# Assumption: Tool-Sequence Telemetry Yields Useful Automation Proposals

## Metadata
- **Framework**: AI-SDLC
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: recommendation
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: framework report — Theory of Agent Success, fourth bullet
- **Quote**:
> **Telemetry → pattern detection → proposed automation.** PostToolUse `collect-tool-sequence.js` writes `~/.claude/usage-data/tool-sequences.jsonl`; `/detect-patterns` runs the orchestrator's n-gram engine to propose new slash commands or hooks.

### Supporting Evidence
- **File**: `ai-sdlc-plugin/commands/detect-patterns.md` and `mcp-server/src/tools/list-detected-patterns.ts` (per framework report).
- Hook config in `plugin.json` for `PostToolUse → collect-tool-sequence.{js,sh}` runs "every tool call" and "Never fails" (framework report Hook table).
- Framework report Context Management section:
> `tool-sequences.jsonl` is *not* re-injected into context; it's offline telemetry for `/detect-patterns`.

## The Assumption

AI-SDLC assumes that **observable tool-call sequences** — every Read, Edit, Write, Bash, Grep, Glob, Agent invocation across all sessions — are a sufficient signal to discover repetitive workflow patterns and propose new slash-commands or hooks that automate them. The PostToolUse hook collects this data on every tool call without exception; the n-gram engine offline-analyses it; the `/detect-patterns` command surfaces proposals to the operator.

## Why This Is an Assumption

The alternative is to never collect, to collect but never analyse, or to require the operator to *describe* repetitive work in prose for the framework to act on. AI-SDLC chose observational telemetry — betting that (a) the n-gram engine can extract meaningful patterns from raw tool sequences without the agent annotating its intent, (b) the patterns will be specific enough to map to deterministic automations (a new hook, a new slash-command), and (c) operators will trust and adopt the proposals. The framework already invests in the engineering (`orchestrator/src/runners/`, `cli-pattern-test`, the orchestrator's pattern-mining bins) — but the assumption that mined patterns are actionable is still load-bearing on real-world usage data this analysis cannot inspect.

## Implications

- A PostToolUse hook runs on every tool call and writes JSONL telemetry to `~/.claude/usage-data/` — a non-trivial I/O cost taken on faith that the analysis is worth it.
- The framework ships *both* the collector (`collect-tool-sequence.js`) AND the detection engine (`/detect-patterns` + `list_detected_patterns` MCP tool) — a vertical commitment, not just data hoarding.
- The "framework self-improvement loop" framing in `VISION.md §4` ("Self-improvement loop — every framework failure mode that costs operator time should produce a framework bug task that closes that loop") draws on this telemetry as its substrate.
- Telemetry is explicitly *offline* — not re-injected into context. The framework rejects the alternative of "feed the recent tool sequence back into the LLM as context for the next action" (an in-context behavioural feedback loop).

## Dependencies and Conflicts

### Depends On
- The collector's "Never fails" property holding (otherwise it'd block sessions on collection errors).
- The n-gram engine actually extracting actionable patterns at scale (an empirical question).
- Operators reviewing `/detect-patterns` proposals frequently enough to close the loop.

### Conflicts With
- Frameworks that treat agent runs as ephemeral (no per-session telemetry retained).
- The strict privacy posture that would forbid logging every tool call.

### Related Patterns
- Detect-then-propose-automation pattern (telemetry → pattern → proposal).
- Async-fire-and-forget hook pattern (PostToolUse runs async, never blocks).

### Related Interceptions
- The `Never fails` property of `collect-tool-sequence.js` is itself an interception against a class of failures (telemetry collection blocking productive work).

### Theory Linkage
Linked to the **externalization theory**: the framework treats its own behavioural memory as a JSONL artifact on disk rather than in-context state. Linked to the **novelty theory**: the n-gram engine implicitly assumes routine work has detectable repetition (treats novelty as the absence of repetition).
