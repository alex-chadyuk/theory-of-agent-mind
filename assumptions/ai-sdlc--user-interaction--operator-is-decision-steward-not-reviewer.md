# Assumption: The Operator's Highest-Leverage Role Is Decision Stewardship, Not Code Review

## Metadata
- **Framework**: AI-SDLC
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/VISION.md`
- **Lines**: 37-51
- **Quote**:
> ## 3. The operator's role: decision steward
>
> In a Decision Engine framework, the operator's primary role becomes:
>
> - **Decision steward** — frame open questions, resolve them, sign off on resolutions
> - **Pipeline monitor** — watch for unblocked work, surface stalls, intervene on blockers
> - **Quality steward** — set policy (review calibration, gate strictness, compliance posture), not police every commit
>
> The operator is **not**:
>
> - A code reviewer (the framework runs review agents in [RFC-0010 §11](spec/rfcs/RFC-0010-parallel-execution-worktree-pooling.md))
> - An implementer (the framework runs developer subagents)
> - A bug triager (the framework's emergent-issue capture should make most triage automatic — see RFC-0024 once drafted)
>
> This role shift is the framework's gift to the operator: their time goes to the highest-leverage activity (decisions), not the lowest (typing).

### Supporting Evidence
- **File**: `ai-sdlc/VISION.md`, Lines 23-24 — the 95% no-intervention aspiration
> The aspirational target is that **a well-frontloaded issue passes through this pipeline without intervention 95% of the time**.

- **File**: `ai-sdlc/CHARTER.md`, DP-7
> Earned autonomy, not granted — Agents start at minimum autonomy; promotion requires evidence

## The Assumption

AI-SDLC explicitly assumes that the operator's *highest-leverage* contribution is making decisions about open questions — not reviewing code, not implementing, not triaging bugs. The framework actively redirects operators away from code-level participation ("This role shift is the framework's gift to the operator: their time goes to the highest-leverage activity (decisions), not the lowest (typing)"). The 95% no-intervention aspiration is the framework's commitment to making this real.

## Why This Is an Assumption

The alternative — "the operator is a senior engineer who reviews every PR and approves every commit" — was held by older agentic-development frameworks. AI-SDLC explicitly repositions this. The bet is that (a) operator decision quality is high when frontloaded, (b) operator code-review quality at scale is *lower* than the framework's reviewer agents because of attention scarcity, and (c) operator time is much more valuable as a decision-making bottleneck than as a code-reviewing bottleneck. This is a strong empirical claim — it implicitly bets that LLM reviewer agents (in `code-reviewer`, `test-reviewer`, `security-reviewer`) are reliable enough that the operator can step back from PR review and focus on decisions.

## Implications

- The Definition-of-Ready gate forces the operator to resolve open questions BEFORE dispatch — protecting the 95% no-intervention path.
- Reviewer agents (3+) run automatically on every PR; operators are not expected to read every diff.
- The merge step is human-only, but the merge decision is *informed* by reviewer attestations rather than operator-driven review.
- The Operator TUI (RFC-0023) is the canonical operator surface — designed for decision-monitoring, not diff-reading.
- The `auto-enable-auto-merge.yml` workflow sets PRs to auto-merge once the rollup `ai-sdlc/pr-ready` gate passes — the operator's role is reduced to "watch the queue, intervene on blockers" rather than "manually merge each PR."
- Anti-pattern #1 in Vision §7 is "AI decides architecture mid-implementation" — reinforcing that architectural decisions are operator-owned, while implementation is agent-owned.

## Dependencies and Conflicts

### Depends On
- The framework's reviewer agents being trustworthy enough to substitute for operator review (`ai-sdlc--llm-behavior--severity-honesty-requires-failure-scenario` is partly what makes them trustworthy).
- The DoR gate accurately catching under-specified issues so the 95% target is achievable.

### Conflicts With
- `bmad--user-interaction--checkpoint-gated-trust-model` — BMAD has the operator approve every checkpoint, the opposite default.
- `claude-code--user-interaction--humans-merge-only` — Claude Code shares the humans-only-merge rule but doesn't go as far in redefining the operator role.

### Related Patterns
- Decision-steward role pattern.
- 95% no-intervention aspiration as a quantitative success metric.
- Quality-steward-not-cop framing ("set policy … not police every commit").

### Related Interceptions
- The DoR gate is the structural interception against the operator being forced into mid-execution decisions.
- The Operator TUI is an attention-director for operator time (monitoring, not reviewing).

### Theory Linkage
Linked to the **autonomy theory** — AI-SDLC sits far toward graduated-autonomy: the operator's role is restricted to decision points, not gates. Linked to the **specification theory** — the role of the operator is to *produce well-specified contracts*, then step back; this is the formal-translation specification model.
