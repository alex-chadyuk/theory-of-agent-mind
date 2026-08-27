# Pattern: Step 0-15 Pipeline Decomposition

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1 / orchestrator v0.9.0)
- **Domain**: cognitive
- **Pattern Type**: decomposition
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/commands/execute.md
- **Lines**: 17, 89-1063
- **Quote**:
> Execute backlog task `$ARGUMENTS` end-to-end. The Step 0-15 pipeline below runs inline in the main Claude Code session — worktree creation, developer subagent fan-out, 3 parallel reviewer subagents, attestation signing, PR open.
>
> ## Step 0 — Self-heal orchestrator state + sweep merged worktrees
> ## Step 0.5 — Auto-sync untracked parent task files (AISDLC-217)
> ## Step 1 — Validate the task
> ## Step 1.5 — Dependency pre-flight (AISDLC-117)
> ## Step 1.6 — Frontier consultation (operator hint, AISDLC-117)
> ## Step 2 — Compute branch name
> ## Step 3 — Set up the worktree (fresh base from latest main)
> ## Step 4 — Flip task to In Progress + write active-task sentinel
> ## Step 5 — Invoke the developer subagent
> ## Step 6 — Parse developer return value
> ## Step 7 — Run conditional reviews (classifier-gated subset, incremental delta)
> ## Step 7a — Classify the PR (AISDLC-141)
> ## Step 7a-bis — Incremental review gate (AISDLC-142)
> ## Step 7b — Spawn the selected subset
> ## Step 8 — Aggregate verdicts
> ## Step 9 — Iteration loop (max 2 dev iterations on review failure)
> ## Step 10.5 — Pre-sign rebase + conditional re-review (AISDLC-102)
> ## Step 10 — Mark task Done + write verdicts file + commit (BEFORE push)
> ## Step 11 — Push branch + open as DRAFT PR (AISDLC-218: 1 CI run per PR)
> ## Step 12 — Cross-repo PRs (siblings under permittedExternalPaths)
> ## Step 13 — Flip DRAFT → ready-for-review (AISDLC-218: triggers CI exactly once)
> ## Step 15 — Cleanup sentinel + Report

### Additional Occurrences

**Pipeline-cli mirror** (`pipeline-cli/src/steps/00-sweep.ts` through `13-cleanup.ts`): 14 separate TypeScript files implementing the steps as pure-async-functions-returning-typed-objects (`SweepResult`, `ValidateResult`, etc.), each with a colocated `.test.ts`. Step 5 / Step 7b are the only steps whose body is the spawner boundary.

**RFC anchor** (`spec/rfcs/RFC-0012`): defines the Step 0-13 pipeline as the canonical contract; Tier 1 (slash command) and Tier 2 (`executePipeline()`) MUST produce byte-identical prompts. `steps/05-build-dev-prompt.ts` docstring: "Pure function: TaskSpec + branch context → prompt string. Mirrors the prose template … verbatim".

**Failure-pattern alignment** (`.ai-sdlc/orchestrator-failure-patterns.yaml`): each named failure mode (`RebaseConflict`, `VerificationFailure`, `ReviewerMajorOrCritical`, `AttestationVerifyMismatch`, …) maps to a specific step boundary, so failures are reported at their step rather than as opaque "pipeline error".

## Pattern Description

The framework decomposes "ship one backlog task" into 17 numbered steps (0, 0.5, 1, 1.5, 1.6, 2, 3, 4, 5, 6, 7, 7a, 7a-bis, 7b, 8, 9, 10, 10.5, 11, 11a, 11b, 11c, 12, 13, 15 — fractional sub-steps were inserted as the framework learned new failure modes). Each step has:

- A **name** (`Step 0 — Sweep merged worktrees`)
- A **single responsibility** (one verb at one boundary)
- A **typed I/O contract** in `pipeline-cli/src/steps/<N>-<name>.ts` (`SweepOptions → SweepResult`)
- An **isolated test surface** (colocated `.test.ts`)
- A **failure mode in the playbook catalogue** when relevant

The numbering is open at both ends: new steps land as `N.5` sub-steps so existing references stay stable. The skipped Step 14 is intentional — the original 0-13 plan never needed it. Every higher-level surface (slash command body, `executePipeline()`, the autonomous orchestrator tick) walks the same numbered sequence; "what step are we on" is the universal coordinate.

## Underlying Theory

Three convergent pressures motivate decomposition this fine-grained:

1. **LLM context drift over long horizons.** A single "implement this task" prompt would force the model to hold every constraint in attention simultaneously. Numbered steps externalise the procedure into a recipe the LLM follows one bullet at a time.
2. **Failure localisation for autonomous operation.** The orchestrator catalogue (`SecretScanBlocked`, `RebaseConflict`, `VerificationFailure`, …) names failures by step. A pipeline-shaped failure ontology only works if the pipeline itself is numbered finely enough that each failure has one home.
3. **Tier independence.** Tier-1 (in-session slash command body, subscription billing) and Tier-2 (`executePipeline()`, API key billing) must produce identical outcomes. The numbered-step contract is what makes the two tiers substitutable — each is judged by whether it emits the same `Step N` result the other would.

Without the decomposition, the framework loses: (a) the ability to retry one step without re-running the pipeline, (b) the ability to swap the LLM step body between Tier 1 and Tier 2, (c) the ability to write a failure-pattern playbook whose handlers know which step they're rescuing.

## Mechanism

### Structure

```
Step 0     — sweep merged worktrees
Step 0.5   — sync untracked parent files (safety net)
Step 1     — validate task (status, ACs, not stale-Done)
Step 1.5   — dependency preflight (cli-deps)
Step 1.6   — frontier consultation (operator hint)
Step 2     — compute branch name (deterministic slug)
Step 3     — set up worktree (fresh fetch + create)
Step 4     — flip task to In Progress + write .active-task sentinel
Step 5     — invoke developer subagent (LLM dispatch #1)
Step 6     — parse developer return (JSON validation)
Step 7     — assemble review context (diff + paths)
Step 7a    — classify PR (deterministic reviewer subset)
Step 7a-bis— incremental review gate (content-hash skip)
Step 7b    — spawn selected reviewer subset (LLM dispatch #2-#4 in parallel)
Step 8     — aggregate verdicts
Step 9     — iteration loop (max 2 review rounds)
Step 10.5  — pre-sign rebase + conditional re-review
Step 10    — write verdicts + chore commit (task-Done)
Step 11a   — push branch (loops 2x for attestation auto-sign)
Step 11b   — open draft PR
Step 11c   — update incremental marker
Step 12    — sibling repo PRs (cross-repo writes)
Step 13    — flip draft → ready-for-review
Step 15    — cleanup sentinel + report
```

### Enforcement

- The slash command body is a single 1100-line file with `## Step N — …` H2 headings; the LLM reads top-to-bottom, no skipping
- `pipeline-cli/src/steps/<N>-<name>.ts` files enforce the contract via TypeScript types — `SweepResult`, `ValidateResult`, `BuildDeveloperPromptResult`, etc.
- The playbook catalogue (`orchestrator-failure-patterns.yaml`) names failures by step boundary
- Tests are colocated (`00-sweep.test.ts` etc.) so step coverage is visible per-step
- The `[ai-sdlc-progress] <stage>: <one-line status>` log convention requires each step to emit a progress line, making the step boundary observable in real time

### Variations

- **Tier 1 (slash command)** reads the prose markdown; the LLM executes step-by-step in a single session
- **Tier 2 (`executePipeline()`)** is a TypeScript orchestrator that calls each step function in sequence; the LLM only enters at Step 5 (developer) and Step 7b (reviewers) via the `SubagentSpawner` interface
- **Autonomous orchestrator** (`/ai-sdlc orchestrator-tick`) is a wrapper that runs one task per tick through the same pipeline, then schedules the next wakeup

## Cross-References

### Relies On Assumptions
- LLMs reliably follow numbered procedures top-to-bottom
- Step boundaries are a stable abstraction even as the framework evolves (insert as `N.5` rather than renumber)
- A failure ontology indexed by step is more useful than a failure ontology indexed by error class

### Protected By Interceptions
- `validate-agent-output.ts` rejects malformed Step 5 returns (forces Step 6 retry contract)
- `enforce-blocked-actions.sh` PreToolUse hook intercepts forbidden actions at any step
- `check-attestation-sign.sh` pre-push gate enforces the Step 10 verdicts-file → Step 11a signing handoff

### Composes With Patterns
- `ai-sdlc--organizational--pipeline-tier-substitutability` (Tier 1 / Tier 2 / orchestrator)
- `ai-sdlc--organizational--step-contracts-as-typed-functions`
- `ai-sdlc--organizational--admission-filter-chain` (pre-Step-0 admission)
- `ai-sdlc--cognitive--delegate-mechanical-escalate-semantic` (Step 10.5 rebase)

### Instances Across Frameworks
- **BMAD** `bmad--cognitive--step-file-sequential-reasoning.md` — analogous "one file per step" decomposition
- **Spec Kit** has a 6-stage process (Specify → Plan → Tasks → Implement → Review → Verify); AI-SDLC's pipeline is roughly 3x finer-grained
- **PRD-Taskmaster** `prd-taskmaster--cognitive--sequential-twelve-step-reasoning.md` — similar pattern at PRD-creation granularity
- **OpenSpec** uses 4 lifecycle phases; AI-SDLC composes its 25+ steps into roughly the same phases

### Theory Linkage
Serves **quality-theory** (process-correct end of the spectrum): "good output" is defined as "passed every step's local contract". Also serves **error-theory** (architectural side): the decomposition exists because the framework treats long-horizon LLM execution as inherently lossy and uses externalised step boundaries as the structural defence.
