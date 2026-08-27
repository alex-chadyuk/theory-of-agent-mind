# Pattern: JSON Envelope Contract for Subagent Returns

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: behavioral
- **Pattern Type**: verify-before-claim (with context-hygiene component)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 19-23
- **Quote**:
> ## CRITICAL — your FINAL message MUST be a single JSON object
>
> Your FINAL assistant turn MUST be a single JSON object — no surrounding prose, no markdown fences, no preamble, no commentary, no `Done.` / `Here's the summary:` / `I've completed...` / etc. The orchestrator parses your last assistant turn AS JSON; any non-JSON content in that turn fails the dispatch (witnessed AISDLC-70: dev returned `"Done. AISD..."` in plain text after a valid commit, orchestrator's `JSON.parse` failed, the valid commit was stranded in the worktree).
>
> The required envelope shape is documented under [Return value](#return-value) below. The orchestrator runs ONE retry on contract violation (AISDLC-176) — if your first turn was prose, you'll get a follow-up message asking you to re-emit the JSON envelope from `git rev-parse HEAD`. The retry is a safety net, not a permission slip; getting it right on the first turn is the contract.

### Additional Occurrences

**Code-reviewer envelope** (`agents/code-reviewer.md` lines 40-49): `{ approved, findings, summary }`
**Code-reviewer-codex hard rules** (`agents/code-reviewer-codex.md` lines 27-30):
> 1. **Return JSON only** as your final output. The pipeline parses your last assistant turn directly.
> 2. **Return the exact envelope shape.** Deviations from `{ approved, findings, summary }` break Step 8 verdict aggregation.

**Rebase-resolver envelope** (`agents/rebase-resolver.md` lines 266-283): `{outcome, resolvedFiles, escalationReason, verifications, rebaseAttempts, preContentHash, postContentHash, notes}` — different shape but same "JSON only" contract.

**Refinement-reviewer**: per-gate JSON verdicts; prose breaks the parse and silently degrades to skip+low-confidence.

**Parse-dev-return implementation** (`pipeline-cli/src/steps/06-parse-dev-return.ts` lines 1-40):
> AISDLC-176 — when the input cannot be parsed as JSON (or the parsed value is not an object), the result carries `contractViolation: true`. Callers that have access to the SubagentSpawner (Tier 2 / orchestrator) can use `parseDeveloperReturnWithRetry()` to issue ONE follow-up spawn asking the developer to re-emit the JSON envelope before falling through to the `developer-json-contract-violated` outcome.

**Validator boundary** (`orchestrator/src/validate-agent-output.ts`): schema-rejects malformed envelopes server-side.

## Pattern Description

Every subagent in the framework must return a **single JSON object as its final assistant turn** — no surrounding prose, no markdown fence, no `Done.` preamble. The orchestrator parses the last turn directly with `JSON.parse`, and any non-JSON content fails the dispatch.

Each agent has a strict envelope shape:

| Agent | Envelope shape |
|-------|----------------|
| `developer` | `{summary, filesChanged, filesChangedExternal, commitSha, prUrl, verifications, acceptanceCriteriaMet, notes}` |
| `code-reviewer` / `test-reviewer` / `security-reviewer` (+ codex variants) | `{approved, findings, summary}` |
| `rebase-resolver` | `{outcome, resolvedFiles, escalationReason, verifications, rebaseAttempts, preContentHash, postContentHash, notes}` |
| `refinement-reviewer` | per-gate JSON verdicts |

The contract is enforced by:
1. **Prompt-level imperative** — "CRITICAL — your FINAL message MUST be a single JSON object" at the top of every agent file
2. **Provenance attribution** — AISDLC-70 is named so the agent understands the historical cost of a prose return
3. **One retry on contract violation** — orchestrator dispatches a follow-up "re-emit the JSON from `git rev-parse HEAD`" message; this is named as "a safety net, not a permission slip"
4. **Server-side validation** — `validate-agent-output.ts` rejects malformed envelopes at the orchestrator boundary

## Underlying Theory

The framework's belief: **LLMs default to conversational outputs (prose preambles, completion announcements, markdown fences) even when explicitly asked for structured data, and the cost of a prose-leaked envelope is silent dispatch failure.** Without the contract:

- The orchestrator's `JSON.parse` fails on `"Done. AISD..."` and the valid commit is stranded
- Reviewer verdicts in prose can't be aggregated, so the framework can't tell if the PR was approved
- A wrapped-in-markdown JSON object still fails the parse (the agent thinks it's helpful; the orchestrator can't read it)

The pattern's elegance: by demanding the **last turn** be JSON-only, the agent can emit progress lines (`echo "[ai-sdlc-progress] commit: ..."`) freely during the turn — those are not in the assistant's last message; they're in tool output. The constraint is narrow and structurally enforceable.

The retry-on-contract-violation is calibrated: one retry, with explicit instructions to read HEAD via `git rev-parse` rather than rely on memory. The retry is *not* an escape hatch — the agent prompt names it as such to discourage relying on it.

## Mechanism

### Structure

```
Agent executes its workflow, emitting progress via:
  echo "[ai-sdlc-progress] <stage>: <status>"
[The agent's tool output and assistant text DURING the run can be anything]

Agent's FINAL assistant turn:
  { ... envelope ... }    ← single JSON object, no fences, no prose

Orchestrator:
  JSON.parse(lastAssistantTurn)
  ├── Success → continue pipeline
  └── Failure → ONE retry: "re-emit JSON envelope from git rev-parse HEAD"
                ├── Success → continue
                └── Failure → outcome: developer-json-contract-violated
```

### Enforcement

- The `## CRITICAL` heading at the top of every agent file is the recognisable prompt anchor
- Anti-examples are explicit: `Done.` / `Here's the summary:` / `I've completed...` are named as violations
- `validate-agent-output.ts` is the server-side gate: any envelope failing schema validation routes to the retry or the failure outcome
- `parseDeveloperReturnWithRetry()` is the orchestrator's retry logic — it knows to send the dev one follow-up message asking for the envelope
- The contract distinguishes **contract violation** (JSON parse failed) from **schema violation** (envelope valid but `commitSha: null`); the former gets a retry, the latter is a real failure result

### Variations

- **Developer** (`developer.md`): rich envelope with verifications + filesChanged + prUrl
- **Reviewers** (`code-reviewer.md` + 4 variants): `{approved, findings, summary}` — harness-agnostic so Codex and Claude variants are aggregatable
- **Rebase-resolver**: outcome-enum-driven envelope with pre/postContentHash for the orchestrator's re-sign decision
- **Codex bridges**: the bridge agent's envelope is *identical* to the native agent's envelope, so the aggregator doesn't need to know the harness

## Cross-References

### Relies On Assumptions
- LLMs reliably emit valid JSON when the imperative is "FINAL message MUST be a single JSON object"
- Prose preambles are the dominant failure mode
- One retry is sufficient to recover most contract violations
- Schema validation can distinguish parse failures from semantic failures

### Protected By Interceptions
- `validate-agent-output.ts` schema rejection
- The one-retry handler in the orchestrator
- The `contractViolation: true` flag in `ParseDeveloperReturnResult` distinguishes the failure class

### Composes With Patterns
- `ai-sdlc--cognitive--goal-backward-definition-of-done` (prUrl is required field; missing means failure)
- `ai-sdlc--organizational--cross-harness-review-with-independence` (envelope harness-agnosticism)
- `ai-sdlc--behavioral--anti-rationalization-pre-rebuttal` (anti-examples for prose preambles)

### Instances Across Frameworks
- **OpenSpec** uses `openspec status --json` / `instructions --json` for similar CLI-to-LLM contracts; AI-SDLC's contract is LLM-to-orchestrator
- **PRD-Taskmaster** `prd-taskmaster--behavioral--context-hygiene-json-marshaling.md` — similar JSON-marshalling discipline
- **Spec Kit** uses structured JSON for `/plan` outputs
- **Claude Code** does not have a comparable agent-return contract — the agents are interactive, not orchestrator-dispatched

### Theory Linkage
Serves **compliance-theory** (structure-based): the JSON parser is the structural enforcement; no amount of LLM goodwill can substitute for valid JSON. Also serves **error-theory** (psychological): the prompt names the specific failure mode (prose preambles) and pre-rebuts it.

## Economic Attributes
- **Cost Tier**: medium (one retry per violation; AISDLC-70 cost was a stranded commit + manual recovery)
- **When to Skip**: never — the dispatch pipeline relies on this contract structurally
- **Tradeoff**: gains structural dispatch reliability at the cost of constraining the agent's most natural output format (prose)
