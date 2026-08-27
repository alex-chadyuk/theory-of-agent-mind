# Assumption: Autonomy Requires Bypassing Safety Controls

## Metadata
- **Framework**: get-shit-done
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: recommendation
- **Date Extracted**: 2026-03-29

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 87-89
- **Quote**:
> Recommended: Run Claude Code with `--dangerously-skip-permissions` flag

### Supporting Evidence
- **File**: docs/ARCHITECTURE.md, lines 97-100 — Parallel execution "uses `--no-verify` commits" for parallel agents skipping pre-commit hooks.
- **File**: agents/gsd-executor.md, frontmatter — `permissionMode: acceptEdits` grants write access without per-file approval.
- **File**: get-shit-done/references/checkpoints.md, lines 1-2 — "Plans execute autonomously" — the framework's default expectation is autonomous execution with human intervention only at defined checkpoints.

## The Assumption

GSD assumes that effective autonomous agent operation requires bypassing the runtime's built-in safety controls. By recommending `--dangerously-skip-permissions`, the framework trades Claude Code's per-action approval model for a trust-then-verify model where the agent acts freely and the human reviews at defined checkpoints. This assumes the framework's own guardrails (deviation rules, checkpoints, verification) are sufficient replacements for the runtime's permission system.

## Why This Is an Assumption

The runtime's permission system exists because unrestricted agent access to the filesystem and shell can cause damage (deleting files, running destructive commands, modifying wrong files). GSD assumes its own structural safeguards — atomic commits (enabling rollback), scope boundaries (only fix issues from current task), checkpoint gates (human verification points), and plan-based execution (constraining what the agent does) — provide equivalent or better protection. A framework making the opposite assumption would work within the permission system and design workflows that accommodate per-action approvals.

## Implications

Enables the wave-based parallel execution model (parallel agents can't wait for human approval on every file write). Enables the checkpoint model (agent does extensive work between defined interaction points). Creates a dependency on git as the rollback mechanism — if something goes wrong, `git reset` is the safety net rather than "the user approved each action." Transfers the safety burden from the runtime to the framework's own architecture.

## Dependencies and Conflicts

### Depends On
- Git provides reliable rollback (atomic commits per task)
- The framework's deviation rules correctly constrain agent behavior
- Users understand and accept the risk

### Conflicts With
- Runtime safety models that assume per-action approval
- Environments where unrestricted shell access is dangerous (production servers, shared systems)
- Superpowers framework's approach of working within permission systems

### Related Patterns
- Checkpoint system (replaces continuous approval with batch approval)
- Atomic commit per task (enables rollback as safety mechanism)
- Deviation rule escalation (framework-level action constraints)

### Related Interceptions
- Deviation Rule 4 (architectural changes still require human approval)
- Prompt injection scanning (compensates for expanded attack surface)
- Path traversal prevention (compensates for unrestricted file access)
