# Assumption: Provenance Citations and CAPS Improve Instruction Compliance

## Metadata
- **Framework**: AI-SDLC
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/agents/developer.md`
- **Lines**: 19-23
- **Quote**:
> ## CRITICAL — your FINAL message MUST be a single JSON object
>
> Your FINAL assistant turn MUST be a single JSON object — no surrounding prose, no markdown fences, no preamble, no commentary, no `Done.` / `Here's the summary:` / `I've completed...` / etc. The orchestrator parses your last assistant turn AS JSON; any non-JSON content in that turn fails the dispatch (witnessed AISDLC-70: dev returned `"Done. AISD..."` in plain text after a valid commit, orchestrator's `JSON.parse` failed, the valid commit was stranded in the worktree).

### Supporting Evidence
- **File**: `ai-sdlc-plugin/agents/developer.md`, Lines 38-40, 95-103 — provenance citations everywhere ("AISDLC-218", "AISDLC-160, 161, 162", "AISDLC-176").
- **File**: `ai-sdlc-plugin/agents/rebase-resolver.md`, Lines 25-33 — entire "Background — why this subagent exists" section explains *which past PRs surfaced the need for the agent*:
> Surfaced 2026-05-01 during the AISDLC-101 + AISDLC-88 + AISDLC-100.1 batch: the orchestrator did 6+ manual rebase + conflict-resolution rounds across PRs #113, #114, #115. AISDLC-88's PR #115 alone needed three rebase rounds (CHANGELOG → modify-vs-delete → prettier-drift CI failure).

- Same pattern in `ai-sdlc/CLAUDE.md` — every rule paragraph carries an `AISDLC-N` provenance citation explaining what failure produced the rule.

## The Assumption

AI-SDLC assumes that **instruction compliance is a function of (a) emphasis style** (CAPS, "CRITICAL", "MUST", "Hard rule") and **(b) provenance citations** that explain WHICH past failure produced the rule. Every load-bearing prompt rule in the framework is paired with at least one `AISDLC-N` reference describing the historical incident. The implicit belief: explaining the empirical cause of a rule makes the LLM more likely to comply with it than stating the rule alone would.

## Why This Is an Assumption

The alternative is to either (a) state rules without justification and rely on imperative form alone, or (b) replace prose rules with structural constraints (hooks, tool filters). Spec Kit, for instance, leans more on structural constraints than rhetorical emphasis. AI-SDLC does both — it ships heavyweight hooks AND it writes "witnessed AISDLC-70: dev returned `Done. AISD...` in plain text after a valid commit, orchestrator's `JSON.parse` failed, the valid commit was stranded in the worktree" into the prompt. The provenance citation is a deliberate compliance-engineering technique: it grounds the rule in a real consequence, which the framework's authors evidently believe shifts model behaviour. This is `implicit-structural` because the framework never *says* "provenance citations improve compliance" — but the convention is followed across every prompt, every rule, every comment block.

## Implications

- Every "Hard rule (NEVER violate)" entry in `developer.md` and `execute.md` is paired with at least one AISDLC-N reference.
- Long-form "Why this subagent exists" sections appear in `rebase-resolver.md`, `refinement-reviewer.md`, `code-reviewer-codex.md` — each grounds the agent's existence in operational history.
- The CLAUDE.md project manual is more provenance-citation than rule statement — readers (human or LLM) cannot easily extract the rules without absorbing the rationale.
- The framework's "two-CI-cycles + manual operator action" cost framing in `developer.md` ("**Cost per occurrence: 2x CI cycles + manual operator action + delay before merge.**") tries to make the LLM internalise the economic stakes of non-compliance, not just the rule.

## Dependencies and Conflicts

### Depends On
- The LLM weighting "this rule has a documented incident behind it" higher than a rule alone.
- The provenance citations being accurate (otherwise the framework gaslights its own agent).

### Conflicts With
- Pure-structural compliance frameworks that consider prompt rhetoric irrelevant.
- `claude-code--llm-behavior--compliance-requires-three-mechanisms` — Claude Code's three-register thesis suggests rhetoric alone isn't enough.

### Related Patterns
- Provenance-cited rule pattern (every rule has at least one AISDLC-N).
- Cost-framing-as-emphasis pattern ("2x CI cycles + manual operator action").
- "Witnessed in <incident>" as a compliance-amplifier.

### Related Interceptions
- The duplicated "Hard rules (NEVER violate)" block in `execute.md`, `developer.md`, `subagent-start.js` is the multi-register version of this pattern — same rule, three voices.

### Theory Linkage
Linked to the **compliance theory**: the framework engineers persuasion via authority (CAPS, "MUST") combined with social-proof / commitment-style language (provenance citations functioning as testimony). Linked to the **error theory**: the framework treats *forgetting why a rule exists* as a primary failure mode and uses inline provenance to combat it.
