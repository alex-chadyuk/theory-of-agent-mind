# Assumption: Subagents Will Reliably Return a Parseable JSON Envelope

## Metadata
- **Framework**: AI-SDLC
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/agents/developer.md`
- **Lines**: 19-23
- **Quote**:
> ## CRITICAL — your FINAL message MUST be a single JSON object
>
> Your FINAL assistant turn MUST be a single JSON object — no surrounding prose, no markdown fences, no preamble, no commentary, no `Done.` / `Here's the summary:` / `I've completed...` / etc. The orchestrator parses your last assistant turn AS JSON; any non-JSON content in that turn fails the dispatch (witnessed AISDLC-70: dev returned `"Done. AISD..."` in plain text after a valid commit, orchestrator's `JSON.parse` failed, the valid commit was stranded in the worktree).
>
> The required envelope shape is documented under [Return value](#return-value) below. The orchestrator runs ONE retry on contract violation (AISDLC-176) — if your first turn was prose, you'll get a follow-up message asking you to re-emit the JSON envelope from `git rev-parse HEAD`. The retry is a safety net, not a permission slip; getting it right on the first turn is the contract.

### Supporting Evidence
- The same JSON-only contract is repeated for every reviewer agent (`code-reviewer.md` lines 40-49; `code-reviewer-codex.md` lines 25-28: "Return JSON only as your final output. The pipeline parses your last assistant turn directly"; `refinement-reviewer.md` lines 53-57: "Output JSON only. No prose before or after. The orchestrator parses your output as structured data; conversational wrapping breaks the parse and silently degrades the verdict").
- `orchestrator/src/validate-agent-output.ts` (whole file) is a pure-validation module that turns the JSON envelope's claims (`filesChanged`, etc.) into hard error/warning lists.
- `pipeline-cli/src/steps/06-parse-dev-return.ts` exists solely to parse this envelope and is referenced from the framework report's Step 0-15 walk.

## The Assumption

AI-SDLC assumes that an LLM subagent, given a sufficiently emphatic system-prompt instruction, can reliably emit its final turn as a single JSON object with no surrounding prose, markdown fences, or commentary — and that this contract is robust enough to be the load-bearing data interface between subagents and the deterministic pipeline runtime. The retry-once mechanism is described not as a built-in expectation but as a "safety net, not a permission slip."

## Why This Is an Assumption

An alternative architecture would not depend on the LLM to format its own output. The framework could have used a tool-call return value (already structured), an out-of-band file the subagent writes to (free-form prose in the chat, structured data in the file), or a streaming parser that tolerates prose around JSON. AI-SDLC rejects all of these in favour of a "last assistant turn IS the structured data" convention. This bets that (a) the LLM will reliably follow the JSON-only instruction, (b) the failure rate is low enough that one retry catches most regressions, and (c) any failure beyond one retry signals something deeper than a prose slip-up. The provenance log (AISDLC-70: "dev returned `Done. AISD...` in plain text after a valid commit"; AISDLC-176: orchestrator runs one retry on contract violation) shows the framework already learned that the JSON-only assumption fails empirically and chose to harden it rather than abandon it.

## Implications

- Every subagent prompt opens or closes with a JSON-only insistence — verbatim repetition across `developer`, `code-reviewer`, `test-reviewer`, `security-reviewer`, `refinement-reviewer`, `rebase-resolver`, and the two `-codex` bridges. This is the single most-duplicated instruction in the framework.
- `validateAgentOutput()` runs against the parsed envelope, so the validator is downstream of the JSON-parse contract — it cannot guard against the contract failing in the first place.
- The orchestrator carries a single-retry remediation loop (AISDLC-176) for parse failures, which is the framework's concession that the assumption is empirically violated occasionally.
- Cross-harness bridges (`code-reviewer-codex.md`) inject their own JSON-only instruction inside the Codex prompt template AND re-promise the same envelope shape to the calling pipeline — the assumption is the load-bearing reason `Agent(code-reviewer)` and `Agent(code-reviewer-codex)` can be swapped without changing the Step 8 aggregator.

## Dependencies and Conflicts

### Depends On
- `ai-sdlc--llm-behavior--instruction-fidelity-via-emphasis-and-history` — the framework's broader bet that capitalised "MUST" + provenance log convinces the model to comply.
- `ai-sdlc--agent-capability--subagents-cannot-spawn-agents` — because subagents have no Agent tool, the only return channel is the final assistant turn.

### Conflicts With
- `claude-code--llm-behavior--instruction-scope-does-not-generalize` — Claude Code's general belief that scoped instructions don't survive long contexts would predict a higher prose-slip rate than AI-SDLC's one-retry budget tolerates.
- The structured `tool_result` pattern other frameworks adopt (Spec Kit, OpenSpec CLI JSON contracts) — those frameworks treat the chat-turn-as-data assumption as too fragile.

### Related Patterns
- Provenance-log-as-emphasis pattern (AISDLC-70 cited inline as the reason for the rule).
- Verbatim duplication of "JSON only" across every reviewer prompt.

### Related Interceptions
- The orchestrator's one-retry remediation loop in Step 6 (AISDLC-176).
- `validateAgentOutput()` enforces post-parse semantic invariants but is downstream of the parse itself.

### Theory Linkage
Linked to the **compliance theory**: the framework chooses persuasion (CAPS, "CRITICAL", citing a past failure) plus a single architectural backstop (retry-once) instead of a structural fix (tool-call return). It is a bet on calibrated LLM compliance with format instructions. Also linked to the **error theory** — the framework's primary modelled failure here is a *format slip* (psychological/attention failure), not a *content failure* — which dictates the remediation (re-prompt, not re-implement).
