# Assumption: Conventional Commits + Task-ID References Are the Right Commit-Message Schema

## Metadata
- **Framework**: AI-SDLC
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/agents/developer.md`
- **Lines**: 161-171
- **Quote**:
> ## Commit message format
>
> ```
> <type>(<scope>): <imperative subject under 70 chars>
>
> <optional 1-2 sentence body explaining why>
>
> Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>
> ```
>
> `<type>` is one of: `feat`, `fix`, `test`, `docs`, `chore`, `style`, `refactor`. Reference the task ID at the end of the subject in parens: `feat: add docs sync (AISDLC-68)`.

### Supporting Evidence
- **File**: `ai-sdlc/CLAUDE.md`, "Branches & Commits" section
> - Conventional commits (`feat:`, `fix:`, `test:`, `docs:`, `chore:`, `style:`).
> - Include `Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>`.

- `.husky/commit-msg` runs commitlint via `commitlint.config.mjs`.

- `scripts/check-task-moved.sh` detects `(AISDLC-N)` in commit subjects to drive the task-state machine.

## The Assumption

The framework holds that **conventional-commit format + parenthesised task-ID references** are sufficient to express commit semantics for the entire pipeline: type → CI behaviour routing, task-ID reference → backlog state machine, Co-Authored-By trailer → attribution. The commit message is a load-bearing data structure: scripts parse it, hooks fire based on it, the backlog state machine pivots on it.

## Why This Is an Assumption

Commits could be unstructured prose; conventional commits could be implicit conventions without enforcement; task references could be in commit body footnotes rather than parenthesised in the subject. AI-SDLC instead commits to all three constraints simultaneously and enforces them at the commit-msg hook (commitlint), pre-push hook (`check-task-moved.sh` parses `(AISDLC-N)`), and the developer subagent's prompt. The bet: a strict, machine-parseable commit message is worth the operator overhead because it enables atomic task lifecycle ("commit + auto-move backlog file + auto-sign attestation in one push").

## Implications

- `commitlint.config.mjs` enforces conventional-commit format at commit-msg time.
- `scripts/check-task-moved.sh` parses commit subjects for `(AISDLC-N)` references and auto-moves the task file pre-push.
- `scripts/check-attestation-sign.sh` reads the active task ID (from `.active-task` sentinel) and signs the envelope under the same task ID's identity.
- Co-Authored-By trailer is hardcoded to "Claude Opus 4.6 (1M context)" — model identity baked into the commit history as audit data.
- A non-conventional commit message blocks the push, which blocks the PR, which blocks all downstream gates — the commit message is a load-bearing schema.

## Dependencies and Conflicts

### Depends On
- Adopters being able to follow conventional-commits (a developer-experience claim).
- The task-ID format being stable (e.g., `AISDLC-N`, `task-N`, or `INGEST-N` patterns).
- Commitlint being correctly configured (otherwise the gate fails open).

### Conflicts With
- Teams that prefer free-form commit messages.
- Frameworks that don't parse commit semantics.

### Related Patterns
- Conventional-commits-as-API pattern (the commit message is a contract).
- Parenthesised-task-ID-in-subject pattern.
- Auto-state-machine-on-commit-reference pattern (task move triggered by commit subject).

### Related Interceptions
- `.husky/commit-msg` runs commitlint — interception against malformed commits.
- `check-task-moved.sh` interception against "task referenced in commit but file still in `tasks/`."
- `Co-Authored-By` trailer requirement is a soft attribution interception.

### Theory Linkage
Linked to the **specification theory**: the commit message IS a structured specification of the change (type, scope, task, attribution). Linked to the **externalization theory**: state about which task a commit closes is externalised into the commit message itself, parseable by hooks without needing to consult external storage.
