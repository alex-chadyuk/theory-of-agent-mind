# Pattern: MockSpawner — Hermetic Testing Without Burning Agent Tokens

## Metadata
- **Framework**: AI-SDLC
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `pipeline-cli/docs/spawner.md`
- **Lines**: 299-336
- **Quote**:
> ## `MockSpawner` — for tests
>
> The Mock spawner ships from `@ai-sdlc/pipeline-cli` and accepts either fixed-result fixtures per subagent type, or callbacks per type so iteration N>1 can return different fixtures than iteration 1.
>
> ```ts
> import { MockSpawner, executePipeline } from '@ai-sdlc/pipeline-cli';
>
> const spawner = new MockSpawner({
>   developer: { type: 'developer', output: '{"summary":"ok","commitSha":"abc1234",...}', parsed: {...}, status: 'success', durationMs: 0 },
>   'code-reviewer': (opts, callIndex) => ({
>     type: 'code-reviewer',
>     output: '...',
>     parsed: { agentId: 'code-reviewer', harness: 'mock', approved: callIndex > 0, findings: [] },
>     status: 'success',
>     durationMs: 0,
>   }),
>   ...
> });
>
> const result = await executePipeline({ taskId: 'AISDLC-EXAMPLE', workDir: tmpProject, spawner, skipFinalizeCommit: true });
>
> // Test-only introspection
> expect(spawner.getCallCount('developer')).toBe(2); // initial + iter 2
> ```
>
> Callback fixtures receive `(opts, callIndex)`; use `callIndex` to switch between iteration-1 and iteration-2 responses (e.g. fail review on iter 1, pass on iter 2 to exercise Step 9's loop).

### Additional Occurrences

**`pipeline-cli/docs/spawner.md` lines 1-20** — `SubagentSpawner` interface positioning: "the `SubagentSpawner` interface is the only piece of the pipeline that varies between Tier 1 (slash command body), Tier 2 subscription (`claude --print`), Tier 2 API key (Claude Code SDK), and tests (`MockSpawner`). Everything else in `@ai-sdlc/pipeline-cli` is pure + deterministic."

**`pipeline-cli/src/runtime/spawners/codex-harness.test.ts`** — Codex bridge tests use a mock `spawnAgent` callback; "AC #4 — the unit tests for this adapter mock `spawnAgent` and never touch a real Codex CLI install, so the project's `pnpm test` runs in environments without Codex available (CI, contributor laptops, etc.)."

**Test files** at every spawner location have a matching `.test.ts` / `.test.mjs` companion that uses fixtures rather than real LLM dispatch.

## Pattern Description

AI-SDLC's `SubagentSpawner` interface is the dependency-injection boundary that makes hermetic, no-cost testing of the entire Step 0-13 pipeline possible. The `MockSpawner` implementation accepts either fixed-result fixtures per subagent type or callbacks that receive `(opts, callIndex)` so iteration-N behaviour can differ from iteration-1 behaviour. Tests can drive the full pipeline — including Step 9's review-fix iteration loop — without invoking any real LLM, without consuming subscription session time, and without requiring `ANTHROPIC_API_KEY` to be set in CI.

The pattern is deliberate architectural commitment: the framework treats the LLM-dispatch boundary as the *only* impure piece of the pipeline, and isolates it behind an interface with two methods (`spawn`, `spawnParallel`). Everything else — DoR evaluation, pipeline orchestration, step composition, verdict aggregation, attestation signing — is pure-function or filesystem-deterministic, which means it can be tested without an LLM at all. The `MockSpawner.getCallCount(type)` introspection method makes assertions like "the pipeline called the developer subagent twice" first-class test predicates.

## Underlying Theory

The framework treats LLM tokens as a *finite resource* that should not be consumed by tests. The competing design — "test by running the real pipeline with real LLM dispatch" — produces three failures: (1) tests cost real money on every CI run; (2) tests are non-deterministic (the LLM may return slightly different output on identical input); (3) tests require API keys or subscription auth in CI, which couples CI infrastructure to LLM-vendor accounts.

The cost being spent: implementation cost of the `SubagentSpawner` interface and the MockSpawner; fixture-authoring discipline (tests must construct realistic developer / reviewer envelopes); the abstraction-overhead in non-test code paths.

The cost being saved: every CI run that exercises pipeline logic. Without MockSpawner, the framework's `pnpm test` would consume measurable subscription or API-key spend on every PR. With it, tests run in milliseconds, are deterministic, and don't require LLM auth in CI.

The risk being taken: a fixture that doesn't faithfully represent real LLM output may produce a green test for code that fails against real dispatch. The framework hedges by (a) shipping fixtures that match the production agent envelope shapes documented in the agent definition files, (b) providing the callback-per-call-index mechanism so iteration behaviour can be exercised, (c) keeping integration tests (`pnpm --filter @ai-sdlc/reference test`) for the cases where real-dispatch coverage matters.

## Mechanism

### Structure
1. The `SubagentSpawner` interface is the dependency-injection seam
2. Production code (`executePipeline()`) receives a spawner via parameter
3. Production spawners (`ShellClaudePSpawner`, `ClaudeCodeSDKSpawner`) wrap real LLM dispatch
4. Tests construct a `MockSpawner` with per-type fixtures or callbacks
5. Test calls `executePipeline({ ..., spawner })` and asserts on the result
6. Optional `MockSpawner.getCallCount('developer')` introspection for behavioural assertions

### Enforcement
- The `SubagentSpawner` interface is the canonical contract; non-conforming spawners produce TypeScript errors
- `MockSpawner` ships from `@ai-sdlc/pipeline-cli` as a first-class export, not a test-only utility hidden in a `__tests__` folder
- `skipFinalizeCommit: true` test option prevents tests from accidentally creating real git commits
- "Spawners MUST NOT throw on a subagent failure" — the contract is the same for production and mock, so test failure modes match production failure modes

### Variations
- **Fixed fixtures** — `{ type, output, parsed, status, durationMs }` per agent type for tests that exercise the happy path
- **Callback fixtures** — `(opts, callIndex) => SubagentResult` for tests that need different behaviour across iterations (e.g., fail review on iter 1, pass on iter 2)
- **`getCallCount`** introspection for behavioural assertions
- **`per-tenant custom spawner`** — the docs show a custom HTTP-based spawner pattern; tests can substitute a mock-HTTP variant

## Cross-References

### Relies On Assumptions
- LLM-dispatch is the only impure operation in the pipeline (everything else can be tested deterministically)
- Production agent envelope shapes are stable enough that fixtures don't go stale frequently
- Integration tests separately cover the real-dispatch path

### Protected By Interceptions
- `validateAgentOutput()` schema-validates real dispatch returns, so production failures match the constraints tests assume
- `skipFinalizeCommit: true` test option prevents accidental real git operations
- "Spawners MUST NOT throw" contract is the same for prod + mock

### Composes With Patterns
- `ai-sdlc--economic--subscription-vs-api-key-billing-routing` (the same `SubagentSpawner` interface that enables billing-surface routing also enables test injection)
- `ai-sdlc--economic--rebase-resolver-three-attempt-cap` (testing the cap behaviour requires the callback-per-callIndex mechanism)

### Instances Across Frameworks
- **PRD-Taskmaster**: embedded-script-stub-divergence — different approach (deterministic Python sidecar that needs no mocking) but same instinct (don't burn tokens on test infrastructure).
- **OpenSpec**: similar dependency-injection-of-LLM approach for testability.
- **BMAD, Spec Kit, Claude Code**: less explicit about this — tests typically exercise non-LLM logic; the LLM-driven parts are tested via human review of behaviour.
- AI-SDLC is distinctive in formalising the test-time spawner as a first-class shipping artifact (`MockSpawner` is exported from `@ai-sdlc/pipeline-cli` for adopters to use in their own tests).

### Theory Linkage
This pattern serves the framework's **externalization-theory** by treating the LLM-dispatch step as the one *external* operation that can be substituted by a deterministic mock. The framework's instinct is that pipeline logic should be expressible in pure deterministic code with LLM calls as side-effects that can be stubbed — which is the testable shape.

## Economic Attributes
- **Cost Tier**: low (the MockSpawner is small; the SubagentSpawner abstraction is two-method)
- **When to Skip**: Cannot skip in test code if you want hermetic testing. Production code uses real spawners exclusively.
- **Tradeoff**: Gained — hermetic deterministic tests; zero per-test LLM cost; no CI dependence on LLM-vendor auth; testability of multi-iteration behaviour via callIndex; same interface shipped to adopters for their own test infrastructure. Sacrificed — implementation overhead of the spawner abstraction; fixture-authoring discipline; risk that fixtures don't match real LLM behaviour. Risked — green tests against stale fixtures; the framework counters this with schema validation on real-dispatch returns and integration tests for the real-dispatch path.
