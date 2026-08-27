# Assumption: The Agent Can Run Up To 3-5 Tasks (and N Tool Calls) Concurrently

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 280-288
- **Quote**:
> ### Parallel to Checkpoint
> Same as sequential but launch up to 3 concurrent independent tasks.
> Handle merge conflicts automatically. Stop at USER-TEST.
>
> ### Full Autonomous
> Maximum parallelization (up to 5 concurrent). Auto-complete USER-TEST tasks.

### Supporting Evidence
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 298-318 — "**Always parallelize when possible** - faster execution, better efficiency", with concrete examples ("Read file_a.py / Read file_b.py / Read file_c.py").
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 252-256 — "**Parallelize when possible** - Launch multiple agents in single message".
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Lines 282-296 — "Only ONE task should be `in_progress` at a time unless: Tasks are truly independent / You're using agents for some tasks / Parallel tool calls are being executed" — explicit concurrency rule.
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 1252-1268 — Parallel and Full templates explicitly bound concurrency at 3 and 5 respectively.

## The Assumption

PRD-Taskmaster assumes the host agent can dispatch multiple tool calls in a single response (parallel tool-call capability) AND can drive multiple long-running task workflows in parallel — up to 3 in "Parallel to Checkpoint" mode and up to 5 in "Full Autonomous". The numbers 3 and 5 are presented as defaults, not as the platform's discovered limits, suggesting the authors believe these levels are universally achievable.

## Why This Is an Assumption

Parallel tool-call capability is platform-specific — not all agents support it, and the safe-concurrency ceiling for git-touching work is far lower than the unbounded parallelism the framework advertises. There is no detection of platform capability, no per-task throttle, no merge-conflict-resolution implementation actually verified in the script (the SKILL says "Handle merge conflicts automatically" without specifying how). A framework not making this assumption would either single-thread by default and let the agent opt in, or feature-detect parallel-tool support and degrade.

## Implications

- A user on a sequential-only platform who selects "Full Autonomous" will silently get sequential execution — the mode names overstate what's available.
- 3 concurrent git branches with shared file ownership IS likely to produce merge conflicts; the SKILL claims "Handle merge conflicts automatically" without providing a strategy.
- The 5-concurrent ceiling for "Full Autonomous" applies to ALL tasks regardless of cross-task file overlap — there is no file-ownership analysis like spec-kit's wave grouping.
- USER-TEST tasks in "Full Autonomous" are auto-completed (skipping human validation) — combined with 5x concurrency this is the highest-risk mode and the framework warns about it but still ships it.

## Dependencies and Conflicts

### Depends On
- Host agent supports issuing multiple Bash/Tool calls in a single response.
- Git can handle 3-5 concurrent branches without race conditions in the working tree.
- The agent has implicit conflict-resolution capability that's "good enough".

### Conflicts With
- Sequential-only agent platforms.
- Frameworks with explicit parallel-safety primitives (file ownership, wave grouping, lock-based coordination).
- Projects with branch protection or pre-merge CI that serializes merges.

### Related Patterns
- "Always parallelize when possible" rule.
- TodoWrite-driven concurrent task tracking.
- Mode ladder (Sequential → Parallel → Full Autonomous → Manual) as a parallelism gradient.

### Related Interceptions
- "Only ONE task should be `in_progress` at a time unless: …" — a soft-rule attention-director against unsafe concurrency.

### Theory Linkage
- **autonomy-theory** (graduated-autonomy): the four modes form an explicit autonomy/parallelism ladder.
- **economic / cost-quality-tradeoff**: the framework treats parallelism as a speed-vs-safety dial; faster = less validation.
