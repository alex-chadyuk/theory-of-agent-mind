# Pattern: Pre-Push Gate Chain with Load-Bearing Order

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: organizational
- **Pattern Type**: review-gate (with pipeline component)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc/CLAUDE.md (Hooks section)
- **Lines**: in CLAUDE.md "## Hooks"
- **Quote**:
> `.husky/pre-push` chains in order:
>
> 1. **`scripts/check-coverage.sh`** — 80% lines coverage threshold per package. Skip: `AI_SDLC_SKIP_COVERAGE_GATE=1`.
> 2. **`scripts/check-task-moved.sh`** — auto-moves backlog task file from `backlog/tasks/` to `backlog/completed/` … **Order is load-bearing — MUST run BEFORE attestation-sign (item 3):** attestation's contentHashV4 binds `{path, headBlobSha}` per file; if the task move happens after sign, the envelope hashes the old path while the PR diff contains the new path → verify-attestation rejects. Skip: `AI_SDLC_SKIP_TASK_MOVE=1`.
> 3. **`scripts/check-attestation-sign.sh`** — auto-signs DSSE attestation when `<worktree>/.active-task` exists, `<worktree>/.ai-sdlc/verdicts/<task-id-lower>.json` exists, and no envelope at HEAD.
>
> `set -euo pipefail` aborts on first failure. `git push --no-verify` bypasses everything. All gates have hermetic tests at `scripts/<name>.test.mjs` wired via `pnpm test:drift-gate` / `test:task-move-gate` / `test:attestation-sign-gate`.

### Additional Occurrences

**Framework report on enforcement layers** (`ai-sdlc.md` lines 337-349):
> 1. **Husky pre-push gates (load-bearing order documented)** — `set -euo pipefail` aborts on first failure; the order (coverage → task-move → attestation-sign) is explicitly justified by content-hash binding (`.husky/pre-push` comments).

**Hermetic tests** for each gate: `scripts/check-coverage.test.mjs`, `scripts/check-task-moved.test.mjs`, `scripts/check-attestation-sign.test.mjs` — wired via `pnpm test:drift-gate` / `test:task-move-gate` / `test:attestation-sign-gate`.

**Commentary in husky pre-push**: "mechanical → hook, never LLM" — articulates the framework's preference for mechanical enforcement at this layer.

**Other husky gates**:
- `.husky/commit-msg`: conventional commit lint
- `.husky/pre-commit`: backlog-drift gate + ASCII filename check
- `.husky/post-rewrite`: rebase / amend recovery hooks

## Pattern Description

The husky `pre-push` hook chains three scripts in a **strictly ordered, load-bearing sequence** under `set -euo pipefail`:

```
.husky/pre-push:
  set -euo pipefail
  ./scripts/check-coverage.sh         # gate 1
  ./scripts/check-task-moved.sh       # gate 2 — MUST run before gate 3
  ./scripts/check-attestation-sign.sh # gate 3
```

The order is **explicitly justified** in CLAUDE.md as load-bearing because of `contentHashV4`:
- Gate 2 may move a task file from `backlog/tasks/` to `backlog/completed/` (a path change)
- Gate 3 signs the DSSE envelope which includes `contentHashV4` (per-file `{path, headBlobSha}` map)
- If gate 3 ran before gate 2, the envelope would hash the *old* path; after gate 2 ran, the PR diff would contain the *new* path; `verify-attestation` would reject the mismatch

Each gate is:
- **Mechanical**: pure bash, no LLM
- **Idempotent**: re-running after success is a no-op (predicates: coverage threshold met, file already in completed/, envelope already at HEAD)
- **Self-rectifying**: gates 2 and 3 perform the missing work mechanically + commit a chore + exit 1 + ask for re-push
- **Skippable via env var**: `AI_SDLC_SKIP_COVERAGE_GATE=1`, `AI_SDLC_SKIP_TASK_MOVE=1`, `AI_SDLC_SKIP_ATTESTATION_SIGN=1` — operator-only escapes
- **Hermetically tested**: each has a `.test.mjs` colocated, wired into `pnpm test:drift-gate` / `test:task-move-gate` / `test:attestation-sign-gate`

The `--no-verify` flag bypasses all gates (operator escape only).

## Underlying Theory

The framework's belief: **gates at the push boundary are the last opportunity to catch agent failures before they propagate to the remote.** Three convergent motivations:

1. **Mechanical enforcement at the boundary**: the gates run *outside* the agent's context. The agent cannot rationalise around them, forget them, or skip them. The husky pre-push hook is the framework's "always-runs" layer.

2. **Load-bearing order**: the ordering is not aesthetic — it follows from artifact dependencies. `contentHashV4` binds path + blob SHA, so any path-changing operation must precede the hash-fixing operation. The order encodes the cascade structure.

3. **Self-rectifying chore commits**: rather than blocking the push and asking the operator to fix the gap, gates 2 and 3 *do* the missing work mechanically and commit it as a chore + ask for re-push. This minimises operator intervention in the common case.

The framework's commentary "mechanical → hook, never LLM" is the explicit rule: anything fully describable as a sequence of file operations belongs in a bash gate, not an LLM step. The hook layer is where determinism wins.

## Mechanism

### Structure

```
git push (first attempt):
  husky pre-push fires:
    set -euo pipefail

    check-coverage.sh:
      Run vitest with coverage
      If <80% lines/functions/statements or <70% branches:
        Print failure + exit 1
      Else exit 0

    check-task-moved.sh:
      Scan push range for commits with (AISDLC-N) subject
      If matching task file still in backlog/tasks/:
        Move to backlog/completed/
        git add, commit as `chore: auto-close AISDLC-N (AISDLC-220)`
        Exit 1 with "re-run git push"
      Else exit 0 (idempotent)

    check-attestation-sign.sh:
      If <worktree>/.active-task exists +
         <worktree>/.ai-sdlc/verdicts/<id>.json exists +
         no envelope at HEAD:
        Sign DSSE envelope, git add + commit chore
        Exit 1 with "re-run git push"
      Else exit 0 (idempotent)

  All gates pass → push proceeds to origin

git push (second attempt, after gate 2 or 3 added a chore):
  Same gate chain — but now gates 2 and 3 see the artefact already present → exit 0
  Push proceeds
```

### Enforcement

- `set -euo pipefail` aborts on first failure
- `.husky/pre-push` is committed and tracked (operators cannot accidentally bypass without `--no-verify`)
- Each gate has a colocated `.test.mjs` exercising idempotency + edge cases
- `pnpm test` includes the gate tests so regressions are caught at PR time
- Skip env vars (`AI_SDLC_SKIP_*`) are operator-only — agents do not have these set
- The chore commits produced by gates 2/3 are sanitised for `[skip ci]`-family tokens
- The framework's husky chain is documented in CLAUDE.md "## Hooks" with the load-bearing-order justification

### Variations

- **Pre-commit gate** (`.husky/pre-commit`): backlog-drift gate + ASCII filename check; runs at commit boundary, lighter weight
- **Commit-msg gate** (`.husky/commit-msg`): conventional commit lint via commitlint.config.mjs
- **Post-rewrite hook** (`.husky/post-rewrite`): TBD per the framework report
- **CI-side equivalent** (`.github/workflows/ai-sdlc-gate.yml`): the merge-queue rollup rolls up CI checks + the same attestation verification (server-side belt + braces)

## Cross-References

### Relies On Assumptions
- `set -euo pipefail` is reliable across operator shells
- Mechanical bash gates are more reliable than LLM checks
- Idempotent gates make the chore-commit pattern safe
- Operators will not casually use `--no-verify`

### Protected By Interceptions
- The agent's `agent-role.yaml` `blockedActions` does NOT include `git push --no-verify` (so the agent could in principle bypass) — but this is offset by:
  - The agent prompt explicitly forbids `--no-verify` ("Hard rules — NEVER violate")
  - CI-side enforcement via `verify-attestation.yml` catches any agent that bypassed
- Each gate's `.test.mjs` locks in idempotency contracts

### Composes With Patterns
- `ai-sdlc--behavioral--chore-commit-after-failed-gate` (gates 2 + 3 produce chore commits)
- `ai-sdlc--behavioral--verify-attestation-as-evidence-gate` (gate 3 is the local signing step)
- `ai-sdlc--organizational--idempotent-on-rerun`
- `ai-sdlc--organizational--mechanical-hook-never-llm`

### Instances Across Frameworks
- **PRD-Taskmaster** has hooks but not a load-bearing-ordered chain at the push boundary
- **Claude Code** `claude-code--behavioral--git-safety-protocol.md` — hook safety rules but no load-bearing chain
- **OpenSpec** has CLI-validation gates but not a husky-driven pre-push chain
- **Spec Kit** has hook-and-shell orientation but less elaborate ordering
- AI-SDLC's load-bearing pre-push chain is the most explicit ordering rationale in the analyzed KB

### Theory Linkage
Serves **error-theory** (architectural side): the framework treats the push boundary as the last mechanical defence and engineers explicit ordering for artifact-hash dependencies. Also serves **compliance-theory** (structure-based): the gates run outside the LLM's reach, structurally enforcing the rules the prompts state.

## Economic Attributes
- **Cost Tier**: low (bash + git ops + one sign + one test run)
- **When to Skip**: operator-only via `AI_SDLC_SKIP_*` env vars or `--no-verify` (both bypass CI checks afterward; not a real escape)
- **Tradeoff**: gains structural defence at the push boundary at the cost of two-push behaviour for the common case (first push triggers chore + exit 1, second push proceeds)
