# Assumption: Deterministic Code Beats LLM Judgement Wherever It Can

## Metadata
- **Framework**: AI-SDLC
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc/.husky/pre-push`
- **Lines**: 1-32 (full file)
- **Quote** (header comment):
> # ./scripts/check-attestation-sign.sh (AISDLC-133) — when the worktree has an
> # active task + reviewer verdict file but no attestation at current HEAD, signs
> # a chore commit on top + exits 1 with "re-push required". This removes
> # the sign-attestation step from /ai-sdlc execute's LLM responsibility
> # (per the 2026-05-01 "mechanical → hook, never LLM" design discussion).

### Supporting Evidence
- **File**: `ai-sdlc/VISION.md` §4
> Deterministic execution — given the same well-framed contract, the framework produces the same quality of output. No "AI mood" variability.

- **File**: `pipeline-cli/src/dor/` (Stage A deterministic + Stage B LLM split, framework report §Quality Assurance Model):
> Stage A is fast (<100ms) and free; Stage B is the LLM call. The deterministic-first split keeps cost bounded — well-formed issues pass Stage A and only incur one Stage B call; obviously-broken issues fail at Stage A and skip Stage B entirely.

- **File**: `ai-sdlc/.ai-sdlc/review-principles.md`, Principle 2 — Deterministic-First
> If a linter, type checker, test suite, or CI check can catch it, don't report it. CI is authoritative for: lint, format, types, test failures, coverage, schemas.

## The Assumption

AI-SDLC takes for granted that any task which CAN be expressed as deterministic code SHOULD be — and that LLM judgement is a strictly more expensive, strictly less reliable substitute. This belief is named explicitly in three places: the husky pre-push hook's "mechanical → hook, never LLM" comment, the DoR gate's deterministic-Stage-A / LLM-Stage-B split, and Review Principle 2 "Deterministic-First." The framework's mission is to grow the deterministic surface and shrink the LLM-judgement surface over time.

## Why This Is an Assumption

The alternative belief — "modern LLMs are reliable enough to delegate mechanical work to" — is held by frameworks that lean on agents for everything (e.g., asking the agent to "please run pnpm test and check coverage" instead of running it via a hook). AI-SDLC explicitly rejects this. The 2026-05-01 design discussion that produced the "mechanical → hook, never LLM" maxim is cited as the framework's pivot moment. The bet is that determinism beats reliability in every domain where determinism is achievable, and that the framework's value-add is precisely "AI executes well-specified contracts deterministically" (VISION §2), not "AI does general-purpose work cleverly."

## Implications

- Coverage-check, task-move, and attestation-sign all live in pre-push hooks, not in agent prompts.
- The DoR gate has a two-stage architecture explicitly designed to MINIMISE LLM calls — Stage A is "fast (<100ms) and free" and handles every gate it can; Stage B is the only LLM call, reserved for genuinely semantic decisions.
- Review Principle 2 instructs reviewer agents to *not flag* anything CI could catch — explicitly downscaling the LLM's reviewer scope to "things deterministic checkers cannot do."
- The framework ships 16 cli-*.mjs binaries in `pipeline-cli/bin/` (per framework report) — a substantial investment in deterministic infrastructure relative to the agent prompts.
- The `pipeline_step_<N>_<name>` MCP tools (×14) wrap deterministic Step 0-13 functions as callable tools — pushing determinism into the agent's tool surface so the agent calls deterministic code instead of writing scripts ad-hoc.

## Dependencies and Conflicts

### Depends On
- The framework engineers being able to write deterministic code for the operations they want to displace from LLM judgement.
- The "mechanical → hook" code being correct (otherwise the framework hard-codes a bug everywhere).

### Conflicts With
- Frameworks that lean on agents for verification (Claude Code's default `/review`, BMAD's verification-via-agent patterns).
- `claude-code--agent-capability--every-change-has-observable-runtime-surface` — Claude Code's broader optimism about agent-driven verification.

### Related Patterns
- Two-stage admission filter (deterministic + LLM) in DoR.
- Hook-as-mechanical-layer pattern across the husky chain.
- MCP-as-deterministic-tool-substrate pattern (the `pipeline_step_<N>_<name>` family).

### Related Interceptions
- `check-coverage.sh`, `check-task-moved.sh`, `check-attestation-sign.sh` — pre-push hooks that take responsibility AWAY from the LLM.
- Review Principle 2 ("Deterministic-First") is a thought interception that redirects reviewer reasoning away from CI-catchable findings.

### Theory Linkage
Linked to the **quality theory**: the framework's notion of quality is process-correct (followed the deterministic pipeline) rather than outcome-correct-via-agent-judgement. Linked to the **economic theory** (cost-quality-tradeoff): determinism is the cheap, reliable substrate; LLM judgement is the expensive, variable one — invest the determinism budget first, the LLM budget last.
