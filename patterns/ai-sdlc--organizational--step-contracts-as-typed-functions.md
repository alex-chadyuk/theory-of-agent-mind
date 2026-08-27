# Pattern: Step Contracts as Typed Functions (Pure-Async, Runner-Injectable)

## Metadata
- **Framework**: AI-SDLC (RFC-0012)
- **Domain**: organizational
- **Pattern Type**: pipeline (with parallel-safety component)
- **Rigidity**: mandatory (Tier-2 substrate)
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: pipeline-cli/src/steps/index.ts
- **Lines**: 1-20
- **Quote**:
> /**
>  * Steps barrel — re-exports every step function so consumers can import
>  * one symbol per step. The CLI router (`src/cli/index.ts`) and the
>  * composite `executePipeline` (`src/execute-pipeline.ts`) both consume
>  * this barrel.
>  */
> export * from './00-sweep.js';
> export * from './00-5-sync-parent.js';
> export * from './01-validate.js';
> ...
> export * from './13-cleanup.js';

### Additional Occurrences

**Step 0 sweep docstring** (`pipeline-cli/src/steps/00-sweep.ts` lines 1-30):
> Step 0 — Sweep merged worktrees.
>
> Mirrors `ai-sdlc-plugin/commands/execute.md` Step 0. … Pure with respect to its inputs — accepts a `Runner` so tests can stub `git` / `gh` invocations without any side effects.
>
> Idempotent and parallel-safe: `git worktree remove --force` on an already-swept entry is a no-op.

**Step 5 docstring** (`pipeline-cli/src/steps/05-build-dev-prompt.ts` lines 1-15):
> Pure function: TaskSpec + branch context → prompt string. Mirrors the prose template in `execute-orchestrator.md` Step 5 verbatim so swapping Tier 1 / Tier 2 invocation produces byte-identical prompts.

**Step 6 docstring** (`pipeline-cli/src/steps/06-parse-dev-return.ts`): the SubagentSpawner injection makes the same function reusable for Tier 1 (CLI receives `--return <json>` flag) and Tier 2 (TypeScript service hands in parsed result).

**Step 9 iteration loop** (`pipeline-cli/src/steps/09-iterate.ts`): `Pure-ish: the only side-effect is the LLM spawn calls, which go through the injected spawner. Without a spawner the loop returns immediately.`

**Step 0 options shape**:
```typescript
export interface SweepOptions {
  workDir: string;
  runner?: Runner;
}
```

## Pattern Description

Every pipeline step is implemented as a **typed async TypeScript function** with these contracts:

1. **Typed input + output**: each step has explicit `<StepName>Options` and `<StepName>Result` interfaces
2. **Pure with respect to inputs**: no global state; side-effect dependencies (git, gh, filesystem) are injected via an optional `Runner` parameter
3. **Runner injection for testability**: `runner?: Runner` lets tests stub `git`, `gh`, `pnpm` calls so step tests run hermetically
4. **Idempotent and parallel-safe**: rerunning the same step is a no-op when its work is already done; multiple workers can run concurrent step invocations without races
5. **Spawner injection for LLM steps**: Steps 5, 7b, 9 take a `SubagentSpawner` so the LLM boundary is substitutable (subscription / API key / mock)
6. **Byte-identical with Tier 1**: each step's behaviour matches the corresponding markdown section in `commands/execute.md`, so swapping Tier 1 (slash command) for Tier 2 (executePipeline) produces identical outcomes
7. **Colocated test**: `<N>-<name>.test.ts` lives alongside each step

The barrel export (`steps/index.ts`) gives consumers one symbol per step. The CLI router and the composite `executePipeline()` both consume the barrel.

## Underlying Theory

The framework's belief: **a pipeline is most maintainable when each step is a pure-typed function with explicit boundaries.** Four motivating ideas:

1. **Tier substitutability**: Tier 1 (slash command body, subscription) and Tier 2 (`executePipeline()`, API key) must produce identical outcomes. Pure-typed step functions are the mechanism — the markdown prose and the TypeScript implementation are kept in lockstep by virtue of both being "Step 5: build dev prompt with this template".

2. **Testability**: side-effect injection (Runner + Spawner) is the framework's solution to the "how do we test git/gh/LLM-dependent code?" problem. Tests inject `defaultRunner` stubs and `MockSpawner` for hermetic execution.

3. **Failure localisation**: when a pipeline run fails, the failure is attributable to a specific step. The step contracts ensure that "Step 5 returned an invalid prompt" is detectable, distinguishable from "Step 6 mis-parsed a valid developer return".

4. **Multi-worker safety**: idempotent + parallel-safe step contracts mean the autonomous orchestrator can dispatch multiple workers concurrently without per-step locks. The framework's parallel-by-default execution rests on this.

The pattern composes with the **declarative governance** (each step's behaviour is canonicalised in markdown + TypeScript + test) and with the **failure-pattern playbook** (each handler's `remediate()` calls step functions directly).

## Mechanism

### Structure

```
pipeline-cli/src/steps/
├── 00-sweep.ts                    + 00-sweep.test.ts
├── 00-5-sync-parent.ts            + 00-5-sync-parent.test.ts
├── 01-validate.ts                 + 01-validate.test.ts
├── 02-compute-branch.ts           + 02-compute-branch.test.ts
├── 03-setup-worktree.ts           + 03-setup-worktree.test.ts
├── 04-flip-status.ts              + 04-flip-status.test.ts
├── 05-build-dev-prompt.ts         + 05-build-dev-prompt.test.ts
├── 06-parse-dev-return.ts         + 06-parse-dev-return.test.ts
├── 07-build-review-prompts.ts     + 07-build-review-prompts.test.ts
├── 08-aggregate-verdicts.ts       + 08-aggregate-verdicts.test.ts
├── 09-iterate.ts                  + 09-iterate.test.ts
├── 10-finalize.ts                 + 10-finalize.test.ts
├── 11-late-rebase.ts              + 11-late-rebase.test.ts
├── 11-push-and-pr.ts              + 11-push-and-pr.test.ts
├── 12-sibling-prs.ts              + 12-sibling-prs.test.ts
├── 13-cleanup.ts                  + 13-cleanup.test.ts
└── index.ts                       (barrel)

Each step's contract:
  export interface <StepName>Options {
    <step-specific inputs>
    runner?: Runner             # side-effect injection
    spawner?: SubagentSpawner    # LLM injection (Steps 5, 7b, 9)
  }
  export interface <StepName>Result {
    <step-specific outputs>
  }
  export async function <stepName>(opts: <StepName>Options): Promise<<StepName>Result>

Runner interface (runtime/exec.ts):
  exec(cmd, args, opts): Promise<{stdout, stderr, code}>
  defaultRunner — calls execSync against the actual shell

SubagentSpawner interface (types.ts):
  spawn({type, prompt, cwd, ...}): Promise<SubagentResult>
  Implementations: defaultSpawner, claude-code-sdk, shell-claude-p,
                   claude-cli-inline, codex-harness, MockSpawner
```

### Enforcement

- TypeScript strict mode enforces the contracts at compile time
- Each step's `.test.ts` exercises the contract with stub Runner + MockSpawner
- The barrel export forces step discoverability — a step that isn't exported isn't part of the pipeline
- `executePipeline()` (the composite) calls steps in sequence; deviation would surface immediately
- The framework's own implementation (Tier 2) is dogfooded — every PR through the framework exercises every step
- `pipeline-cli/docs/steps.md` documents the step contracts

### Variations

- **Pure read steps** (00-sweep, 01-validate): no LLM, run via Runner injection
- **LLM-dispatching steps** (05, 07b, 09): take SubagentSpawner injection
- **State-mutating steps** (04-flip-status, 10-finalize, 12-sibling-prs): take Runner and may write files
- **Recovery steps** (11-late-rebase): take Runner + may invoke nested LLM (re-spawn reviewers on contentHash change)
- **Spawner variations**: defaultSpawner (subscription), ClaudeCodeSDKSpawner (API key), ShellClaudePSpawner, ClaudeCliInlineSpawner (AISDLC-225), CodexHarnessSpawner, MockSpawner (tests)

## Cross-References

### Relies On Assumptions
- TypeScript strict mode is a sufficient contract enforcer
- Runner + Spawner injection covers all side-effect surfaces
- Idempotency of each step is achievable (and tested)
- Pipeline-cli step behaviour can be kept in lockstep with the slash command markdown

### Protected By Interceptions
- TypeScript compile-time type checking
- Test coverage on each step
- The composite `executePipeline()` is the integration test for step composition
- `runFilterChain` for admission filters uses the same pattern

### Composes With Patterns
- `ai-sdlc--cognitive--step-0-15-pipeline-decomposition` (the cognitive view)
- `ai-sdlc--organizational--pipeline-tier-substitutability`
- `ai-sdlc--organizational--orchestrator-reconciliation-loop`
- `ai-sdlc--organizational--admission-filter-chain` (filters follow the same pure-function pattern)

### Instances Across Frameworks
- **OpenSpec** uses pure CLI commands but not typed-function composition
- **Spec Kit** uses shell scripts for pipeline composition
- **PRD-Taskmaster** uses script-based deterministic stubs
- **BMAD** uses step files but in markdown, not TypeScript
- AI-SDLC's TypeScript-typed step contracts with Runner + Spawner injection are the most formalised pipeline substrate in the analyzed KB

### Theory Linkage
Serves **externalization-theory** (prosthetic-cognition end): pipeline cognition is fully externalised to TypeScript functions with explicit types; the LLM consumes the pipeline rather than being the pipeline. Also serves **quality-theory** (process-correct via testable contracts): each step's behaviour is verifiable independently.

## Economic Attributes
- **Cost Tier**: low at runtime (step functions are cheap); high at engineering time (typed contracts + tests for each step)
- **When to Skip**: tier-1 invocation reads markdown prose instead of TypeScript functions — but the markdown is canonicalised against the TypeScript so behaviour is identical
- **Tradeoff**: gains testable, substitutable, multi-worker-safe pipeline at the cost of maintaining 14+ step files + tests + matching markdown
