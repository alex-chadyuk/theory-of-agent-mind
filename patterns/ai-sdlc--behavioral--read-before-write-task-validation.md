# Pattern: Read-Before-Write Task Validation

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: behavioral
- **Pattern Type**: read-before-write
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/commands/execute.md
- **Lines**: 168-184
- **Quote**:
> ## Step 1 — Validate the task
>
> Find the task file and read its frontmatter:
> ```bash
> TASK_ID="$ARGUMENTS"   # e.g. AISDLC-68
> TASK_ID_LOWER="$(echo "$TASK_ID" | tr '[:upper:]' '[:lower:]')"
> TASK_FILE=$(ls "backlog/tasks/${TASK_ID_LOWER} -"* 2>/dev/null | head -1)
> [ -z "$TASK_FILE" ] && { echo "ERROR: no task file for $TASK_ID"; exit 1; }
> ```
>
> Read the task with `mcp__backlog__task_view` to render its full structure. Then verify:
>
> - **Status** is `To Do` or `In Progress` (not `Draft`, not `Done`, not `Needs Clarification`). If `Done`, refuse — already shipped. If `Draft`, refuse — not ready. If `Needs Clarification` …, refuse …
> - **At least one acceptance criterion** exists. If none, refuse — task isn't actionable.
> - **Not all ACs already checked** while status is `In Progress` — that's a stale-Done shape; abort with `outcome: aborted` …
>
> If validation fails, print the reason clearly and stop. Don't create a worktree.

### Additional Occurrences

**Step 1.5 dependency preflight** (`commands/execute.md` lines 186-203): refuses to start until `cli-deps preflight $TASK_ID` reports `ok: true`.

**Step 1.6 frontier consultation** (lines 207-215): hints the operator at the dispatch-ready frontier; not enforced but advisory.

**Developer prompt** (`agents/developer.md` lines 122-125):
> - The task description, acceptance criteria, references, and `permittedExternalPaths` are in your initial prompt.
> - The PreToolUse hook will refuse `Write`/`Edit` on `.ai-sdlc/**`, `.github/workflows/**` and any path outside the worktree that isn't in `permittedExternalPaths`. Don't try to bypass it — it's a hard governance rule.

**SKILL workflow expectation** (`skills/ai-sdlc-governance/SKILL.md` lines 53-64):
> When given a multi-step task, complete ALL steps before stopping:
> 1. Research the task by reading relevant files
> 2. Plan the approach
> 3. Implement the changes
> …

## Pattern Description

Before any code change can begin, the framework mandates a chain of pre-write reads:

1. **Task file frontmatter read** (Step 1): status, ACs, references, `permittedExternalPaths`
2. **Task body read** via `mcp__backlog__task_view`: full task structure
3. **Status validation**: refuse on Done / Draft / Needs Clarification
4. **AC count check**: refuse if zero ACs
5. **Stale-Done shape check**: abort if status=In Progress with all ACs checked (signals previous run completed but didn't flip to Done)
6. **Dependency preflight** (Step 1.5): `cli-deps preflight` refuses to start if any dependency isn't in `backlog/completed/`
7. **Frontier consultation** (Step 1.6): advisory — operator should pick from the dispatch-ready frontier
8. **Reference reads** (Step 5): developer subagent reads referenced files via Read tool before implementing

The pattern is **fail-closed**: if any read fails or returns an unexpected value, the framework prints the reason clearly and stops. No worktree is created, no code is touched.

The pattern composes with the **goal-backward DoD** (the agent must know the task's ACs before it can commit them as `acceptanceCriteriaMet: [...]`) and with the **DoR gate** (which already ensured the task is well-framed).

## Underlying Theory

The framework's belief: **code changes derived from missing or incorrect task context produce wrong work that survives review** (because the reviewer is checking against the diff, not the ACs they don't know about). Three motivations:

1. **Contract-first execution**: the task file is the contract. Reading it fully — frontmatter + body + references — before any code change is the equivalent of a programmer reading the spec before writing.

2. **Fail-closed on unknowns**: ambiguity at the start is the cheapest place to surface. A missing AC list, an outdated status, an unresolved dependency — any of these is a signal that work cannot proceed cleanly. Aborting Step 1 is much cheaper than discovering the gap at Step 8 (reviewers) or Step 11 (push).

3. **Dependency graph discipline**: `cli-deps preflight` enforces that dependencies are completed before the task starts. Without this, the framework's parallel-by-default execution could ship task N before task N-1 (which task N depends on) lands.

The read chain also gives the agent **explicit context** for the goal-backward derivation: knowing the ACs means the agent can list them in the return envelope; knowing the references means the agent can read them via Read tool when implementing.

## Mechanism

### Structure

```
Step 1 — Read task:
  TASK_FILE = backlog/tasks/<task-id-lower> *.md
  if !exists → refuse, exit 1
  task_view(TASK_FILE)
  Check status ∈ {To Do, In Progress}
  Check ACs.length > 0
  Check !(status = In Progress AND all ACs checked)
  If any check fails → print reason, stop (no worktree)

Step 1.5 — Dep preflight:
  cli-deps preflight $TASK_ID
  If exit != 0 → print blockers, stop

Step 1.6 — Frontier consultation:
  cli-deps frontier --format table (advisory log)
  Operator decides whether to proceed

Step 5 — Build dev prompt:
  Read task title, body, ACs, references, permittedExternalPaths
  Inject into developer subagent's prompt

Developer agent:
  Read task description (in prompt)
  Read referenced files via Read tool
  Then plan + implement
```

### Enforcement

- Step 1 is in the prescriptive slash command body
- The PreToolUse hook (`enforce-blocked-actions.sh`) blocks writes outside the worktree even if the agent skipped Step 1's permittedExternalPaths read
- `cli-deps preflight` is fail-closed (the slash command body aborts on non-zero exit)
- Pipeline-cli `01-validate.ts` is the Tier-2 equivalent of Step 1 with the same fail-closed contract
- Tests in `pipeline-cli/src/steps/01-validate.test.ts` lock in the validation rules
- The PreToolUse hook reads `.active-task` to resolve permittedExternalPaths — the agent cannot just declare a path as permitted

### Variations

- **Standard task**: full validation chain
- **Manual cleanup** (`/ai-sdlc cleanup`): bypasses task validation (operator-invoked recovery)
- **Stale-Done detection** (status=In Progress with all ACs checked): special abort path with `outcome: aborted`
- **Auto-pass DoR** (dep bumps, trusted PRs): bypass DoR but still validate task structure

## Cross-References

### Relies On Assumptions
- Task files are the source of truth for task context
- ACs are listed in the task body, not implied
- Dependencies are explicit in the task graph
- Failing fast is cheaper than recovery

### Protected By Interceptions
- `enforce-blocked-actions.sh` PreToolUse hook denies writes outside permitted paths
- `validate-agent-output.ts` rejects developer returns with `acceptanceCriteriaMet` not matching task ACs
- DoR Stage A regex checks catch malformed task structures pre-dispatch

### Composes With Patterns
- `ai-sdlc--cognitive--goal-backward-definition-of-done` (knowing ACs is required for DoD)
- `ai-sdlc--organizational--definition-of-ready-two-stage-gate` (DoR is the pre-dispatch read)
- `ai-sdlc--organizational--admission-filter-chain` (DependencyReadiness filter is the orchestrator-side equivalent)
- `ai-sdlc--cognitive--two-stage-deterministic-then-semantic`

### Instances Across Frameworks
- **BMAD** `bmad--behavioral--read-before-write-context-loading.md` — analogous read-before-write at the planning phase
- **PRD-Taskmaster** `prd-taskmaster--behavioral--preflight-read-before-write.md` — analogous preflight pattern
- **Claude Code** `claude-code--behavioral--read-before-modify.md` — applied at file modify time
- **Spec Kit** has constitution + spec read-before-tasks

### Theory Linkage
Serves **quality-theory** (process-correct via contract-first reads): "good output" is defined by alignment with the read contract, not just by code that compiles. Also serves **error-theory** (architectural): the read chain is the structural defence against acting on missing context.

## Economic Attributes
- **Cost Tier**: low (filesystem reads + structured task_view call; no LLM tokens spent on validation)
- **When to Skip**: never — every dispatch goes through Step 1
- **Tradeoff**: gains fail-fast contract discipline at the cost of operator round-trip on validation failures (must fix task before re-dispatch)
