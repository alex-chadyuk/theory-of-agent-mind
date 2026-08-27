# Pattern: Rebase Resolver — 3-Attempt Iteration Cap (Knows-When-To-Stop)

## Metadata
- **Framework**: AI-SDLC
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/agents/rebase-resolver.md`
- **Lines**: 68-93
- **Quote**:
> ## Your workflow
>
> For each major stage emit a single progress line so the operator can follow along:
>
> ...
>
> 3. **rebase** — Loop bounded at **3 attempts**. On clean rebase, break. On conflict, attempt mechanical resolution per the rules below; if a rule cannot apply, abort and escalate.
>    Emit: `[ai-sdlc-progress] rebase: attempt <n> — <conflicting-files>`
> 4. **resolve** — Apply mechanical rules to each conflicted file. Run prettier on every resolved file. Continue the rebase. If main moved again mid-rebase, the iteration cap re-engages.
>    Emit: `[ai-sdlc-progress] resolve: <N files resolved, M escalated>`
> 5. **verify** — Run `pnpm build && pnpm test && pnpm lint && pnpm format:check`. On any failure, escalate (do NOT push; the operator owns recovery).

### Additional Occurrences

**`pipeline-cli/src/steps/09-iterate.ts` lines 29-31** — Step 9 review-fix iteration:
```ts
const DEFAULT_MAX_ITERATIONS = 2;
```
The developer subagent gets at most 2 retry rounds on review-fix feedback before the pipeline returns with `needsHumanAttention: true`.

**`ai-sdlc-plugin/agents/rebase-resolver.md` lines 25-32** — Provenance:
> Surfaced 2026-05-01 during the AISDLC-101 + AISDLC-88 + AISDLC-100.1 batch: the orchestrator did 6+ manual rebase + conflict-resolution rounds across PRs #113, #114, #115. AISDLC-88's PR #115 alone needed three rebase rounds (CHANGELOG → modify-vs-delete → prettier-drift CI failure). All mechanical, all delegable. This subagent automates the mechanical work and escalates the rest.

**`CLAUDE.md`** — Git Flow section:
> `/ai-sdlc rebase <pr>` automates mechanical conflicts (CHANGELOG `Unreleased`, test additions to same `describe`, prettier drift) and re-signs the attestation only when `contentHash` changed. Escalates semantic conflicts, modify-vs-delete, verification failures, and 3-attempt iteration cap. Refuses force-push to `main`/`master`.

**`pipeline-cli/src/orchestrator/playbook/`** — failure-pattern handlers each carry an explicit retry budget (RFC-0015 §13 Q9 catalogue: 9 named patterns each with `budget` and `escalateImmediately`).

## Pattern Description

AI-SDLC encodes iteration caps at multiple layers of the pipeline as explicit defenses against unbounded retry loops. The rebase-resolver's main loop is bounded at **3 attempts**: on the first three rebase attempts the agent tries mechanical conflict resolution; on the fourth, regardless of whether progress was being made, it escalates to the operator. Similarly, Step 9's review-fix loop is bounded at **2 iterations**: if reviewers still find critical/major issues after 2 developer fix-rounds, the pipeline opens the PR with `[needs-human-attention]` rather than continuing to iterate. The failure-pattern playbook (`orchestrator-failure-patterns.yaml`) gives each of the 9 named failure modes its own retry budget.

The pattern is documented as a direct response to a real cost event: AISDLC-88's PR #115 needed three rebase rounds (CHANGELOG → modify-vs-delete → prettier-drift CI failure), and across PRs #113, #114, #115 the orchestrator performed 6+ manual rebase rounds before the operator concluded that this work was mechanical-and-delegable. The 3-attempt cap is the framework's empirically-derived ceiling: enough attempts to absorb the typical rebase-conflict cascade (one rebase often triggers another when main moves under the worker), but few enough to prevent runaway iteration when the actual problem is semantic (modify-vs-delete, real merge conflicts requiring human judgment).

## Underlying Theory

The framework treats LLM iteration on a problem as a *bounded* resource: the first few attempts have high expected value (mechanical issues are the most likely cause of failure), but subsequent attempts have diminishing returns (if mechanical fixes haven't worked by attempt 3, the problem is probably semantic and the LLM is not the right tool). Without an explicit cap, the LLM's bias is toward continued attempts (sycophantic "let me try one more thing"), which converts a bounded mechanical problem into an unbounded compute spend.

The cost being spent: a few attempts on each cascade-prone operation (3 rebases, 2 review-fix iterations, per-failure-mode budgets). The cost being saved: unbounded iteration spirals — the rebase-resolver could in principle keep attempting forever as main keeps moving; Step 9 could keep dispatching the developer subagent forever as reviewers keep finding new issues.

The cost being risked: a problem that *would* have been solved on attempt 4 will instead be escalated to the operator. The framework accepts this because the marginal expected value at attempt 4+ is low (if 3 attempts haven't worked, the problem class is probably outside the agent's mechanical scope) and the operator-escalation cost is bounded (one operator decision) where the unbounded-iteration cost is not.

## Mechanism

### Structure
- **Rebase-resolver**: 3 attempts on the rebase loop; on attempt 4 the agent emits an escalation envelope without pushing
- **Review-fix iteration**: 2 developer fix-rounds; on round 3 the pipeline marks `needsHumanAttention: true` and Step 10 skips finalisation
- **Failure-pattern playbook**: each of 9 named patterns has a configured `budget` (count of allowed retries) and `escalateImmediately` flag for the patterns where retry is not appropriate at all (e.g., `SecretScanBlocked`)

### Enforcement
- Caps are hardcoded in the agent body (rebase-resolver) and as TypeScript constants (`DEFAULT_MAX_ITERATIONS = 2`)
- Escalation is explicit — the agent emits an escalation envelope; the pipeline switches to operator-attention mode
- "Do NOT push" rule in the rebase-resolver's verify stage — on verification failure, escalation is mandatory (not an option the agent can override)
- Per-pattern budgets in `orchestrator-failure-patterns.yaml` are schema-validated at orchestrator startup; missing budgets cause refusal-to-start

### Variations
- **Rebase**: hard cap at 3; emits per-attempt progress lines so the operator can see attempt count even before escalation
- **Review-fix**: cap at 2; can be overridden via `opts.maxIterations` (but default ships at 2)
- **Failure patterns**: per-pattern budgets ranging from 0 (escalate immediately) to small integers (3-5 typically)

## Cross-References

### Relies On Assumptions
- The first ~3 attempts capture the majority of solvable cases (empirically observed in AISDLC-88/100.1/101)
- Continued iteration past the cap has low marginal expected value
- Escalation to the operator is a bounded cost (one decision per escalation)
- The cap operates on a *cascade* (each retry can trigger a new failure mode); main moving under the worker is the canonical case

### Protected By Interceptions
- Per-attempt progress emission gives the operator visibility before the cap fires
- Hard rules ("Do NOT push" on verify failure) prevent the agent from converting a cap-violation into a destructive operation
- Failure-pattern catalogue schema-validates at startup so missing budgets are caught early

### Composes With Patterns
- `ai-sdlc--economic--frontloaded-decisions-as-central-thesis` (well-framed contracts reduce the *probability* of needing to iterate; the cap is the floor in case the contract was insufficient)
- `ai-sdlc--economic--mockspawner-test-injection-efficiency` (testing the cap behaviour with `MockSpawner` callback fixtures that return different fixtures per `callIndex`)

### Instances Across Frameworks
- **BMAD**: bmad-quick-dev step-04-review.md "Spec loop iteration cap: If it exceeds 5, HALT and escalate" — same instinct, longer ceiling.
- **PRD-Taskmaster**: bounded-autofix-retry-once-skip — even more conservative (1 retry, then skip).
- **Spec Kit**: bounded-questioning-as-cost-control — same instinct applied to questioning rather than retry.
- AI-SDLC's distinctive feature is *multi-layer caps* — the same instinct is applied at the rebase layer (3), the review-fix layer (2), and the per-failure-pattern layer (variable). Each layer has its own ceiling tuned to its empirical cost curve.

### Theory Linkage
This pattern serves the framework's **error-theory** (architectural — bounded resources, capability degradation) by treating LLM iteration as a finite resource that must be budgeted. It also engages **autonomy-theory** — the cap is the structural mechanism by which the agent's autonomy is bounded: the agent has full autonomy *within* the cap, then escalates *at* the cap.

## Economic Attributes
- **Cost Tier**: low (the cap itself is a small integer constant; its enforcement is a loop condition)
- **When to Skip**: Cannot skip the cap (it is the cost-saving mechanism). Operator can configure higher caps via `opts.maxIterations` for diagnostic runs.
- **Tradeoff**: Gained — bounded compute spend on cascade-prone operations; per-attempt progress visibility; explicit escalation envelope that the pipeline can handle cleanly. Sacrificed — some problems that would have resolved on attempt 4+ will be escalated; the cap value is empirically calibrated and may need adjustment as the framework's failure distribution shifts. Risked — operators may set the cap too low for their environment and over-escalate; the framework hedges by documenting empirical evidence (AISDLC-88 / PR #115 → 3-attempt cap) and keeping caps configurable.
