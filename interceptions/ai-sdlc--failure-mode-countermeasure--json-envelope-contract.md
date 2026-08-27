# Interception: Developer JSON-Envelope Contract + 1-Retry on Violation

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Subagents returning prose where JSON is required — `JSON.parse` on the developer subagent's last assistant turn fails, the valid commit is stranded in the worktree, the orchestrator cannot proceed. Observed in AISDLC-70.
- **Delivery Mechanism**: prompt-text CRITICAL block + `validate-agent-output.ts` schema enforcement + orchestrator 1-retry policy
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 19-23
- **Quote**:
> ## CRITICAL — your FINAL message MUST be a single JSON object
>
> Your FINAL assistant turn MUST be a single JSON object — no surrounding prose, no markdown fences, no preamble, no commentary, no `Done.` / `Here's the summary:` / `I've completed...` / etc. The orchestrator parses your last assistant turn AS JSON; any non-JSON content in that turn fails the dispatch (witnessed AISDLC-70: dev returned `"Done. AISD..."` in plain text after a valid commit, orchestrator's `JSON.parse` failed, the valid commit was stranded in the worktree).
>
> The required envelope shape is documented under [Return value](#return-value) below. The orchestrator runs ONE retry on contract violation (AISDLC-176) — if your first turn was prose, you'll get a follow-up message asking you to re-emit the JSON envelope from `git rev-parse HEAD`. The retry is a safety net, not a permission slip; getting it right on the first turn is the contract.

## The Interception

### Trigger
The orchestrator parses the developer subagent's last assistant turn as JSON. JSON.parse failure → contract violation.

### Redirect
Three layers:
1. **Prompt-level**: CRITICAL block at the top of developer.md with explicit enumeration of forbidden prefixes ("Done.", "Here's the summary:", "I've completed...").
2. **Structural-level**: orchestrator's 1-retry policy (AISDLC-176) — re-sends the developer a follow-up message asking to re-emit the envelope from `git rev-parse HEAD`.
3. **Validator-level**: `validate-agent-output.ts` checks the parsed envelope's fields (filesChanged, prUrl required for success).

### Mechanism
Prompt-level prohibition + structural retry + post-parse validation. The retry is explicitly framed as "a safety net, not a permission slip" — the contract is to get it right first time.

## Failure Mode Analysis

### What Goes Wrong Without This
AISDLC-70: developer subagent committed work, then ended with the prose "Done. AISD..." instead of JSON. Orchestrator's JSON.parse failed. Commit was stranded. Operator had to manually identify the worktree and recover the commit.

The retry policy adds resilience but doesn't fully prevent: if the second turn is also prose, the run fails.

### How Common Is This Failure
LLMs are trained to wrap technical output in prose. Without explicit prohibition, the prose wrap is the default. AISDLC-70 is the named incident; the framework treats this as the canonical example.

### Model Specificity
General LLM tendency. Some models more prone (chat-tuned models that always add framing).

## Layering

### Layer Depth
First-order failure-mode countermeasure with structural retry. Meta-layered with:
- The exhaustive enumeration of forbidden prefixes (compliance via specificity).
- The required-fields list (`prUrl` REQUIRED, populated `commitSha`, `verifications` shape).
- The blocker-return exemption (`commitSha: null, prUrl: null` allowed for genuine blockers).

### Related Interceptions
- `ai-sdlc--attention-director--definition-of-done-bookending` — pairs with this contract
- `ai-sdlc--thought--my-role-ends-at-commit` — thought-layer counterpart
- `ai-sdlc--behavioral-guardrail--max-files-per-change-limit` — sibling validator rule

### Guards Pattern
Guards the structured-handoff pattern. Reinforces the "agent returns data, not prose" boundary.

### Based On Assumption
LLMs add prose wrapping by default; explicit prohibition + structural retry is the correct defense. The retry is bounded (1 attempt) to prevent infinite loops.

## Effectiveness

### Evidence of Effectiveness
- AISDLC-70 provenance citation.
- AISDLC-176 retry policy provenance.
- Three reinforcing layers (prompt + retry + validator).
- The enumeration of forbidden prefixes is specific enough to pattern-match against.

### Potential Weaknesses
- Even with the retry, persistent prose-wrapping fails. Operator must intervene.
- Some legitimate cases (e.g., a critical error mid-run) may genuinely warrant prose, but the contract forces blocker-shaped JSON instead.
- The validator runs AFTER JSON.parse — a malformed envelope that parses (e.g., wrong field names) gets caught at the validator layer, but with a delay.

### Comparable Approaches
Standard structured-output enforcement. AI-SDLC's distinction is the explicit enumeration of forbidden prefixes paired with a bounded retry.

## Theory Linkage

Anchors **compliance-theory** in the structure-based direction: structured output is enforced architecturally (JSON.parse + validator), not just verbally. Supports **error-theory** at both layers: psychological (the prompt names the forbidden thoughts) AND architectural (the retry + validator backstop).
