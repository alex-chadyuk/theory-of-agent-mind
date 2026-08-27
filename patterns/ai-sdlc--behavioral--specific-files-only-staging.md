# Pattern: Specific-Files-Only Staging (Never `git add -A`)

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: behavioral
- **Pattern Type**: commit-discipline
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 150
- **Quote**:
> 4. **commit** — Stage only the files you intentionally modified (`git add -- <files>`, never `git add -A`), then commit with a conventional-commit message ending in the `Co-Authored-By` trailer. Emit: `[ai-sdlc-progress] commit: <sha-short> <subject>`

### Additional Occurrences

**Step 10 commit staging** (`commands/execute.md` line 788):
> ```bash
> cd "$WORKTREE_PATH"
> # AISDLC-133: stage backlog/* only here. The attestation file (formerly
> # included in this `git add` line) is now produced by the pre-push hook
> # on a SEPARATE chore commit after Step 11 — `.ai-sdlc/attestations/`
> # is intentionally NOT in the add list.
> git add backlog/tasks backlog/completed
> ```

**Pre-push attestation hook signing**: the hook explicitly does `git add .ai-sdlc/attestations/<head-sha>.dsse.json` (one specific file), not `git add .ai-sdlc/`.

**Rebase-resolver Rule 4** (`agents/rebase-resolver.md` lines 138-148):
> for FILE in $(git diff --name-only --diff-filter=U); do : ; done
> # After resolving each $FILE manually:
> pnpm exec prettier --write "$FILE"
> git add "$FILE"

— always specific files, even in mechanical conflict resolution loops.

## Pattern Description

Across every commit point in the pipeline — developer's main commit, Step 10 task-Done chore, attestation chore, rebase-resolver resolution — the framework mandates **staging specific files by name** rather than using `git add -A` or `git add .` The pattern has three concrete forms:

1. **Developer's main commit**: `git add -- <files>` where `<files>` are the paths intentionally modified
2. **Step 10 task-Done chore**: `git add backlog/tasks backlog/completed` (two specific directories)
3. **Attestation chore**: `git add .ai-sdlc/attestations/<head-sha>.dsse.json` (one specific file)
4. **Rebase-resolver**: `git add "$FILE"` (one resolved file at a time)

The pattern is `agent-role.yaml` blockedActions does NOT include `git add -A` (because that command is too general to safely block) — instead the framework enforces the rule via:

1. **Explicit prompt rule** in developer.md ("`git add -- <files>`, never `git add -A`")
2. **Worked examples** in every commit step that show the specific-files pattern
3. **PreToolUse hook governance** on the worktree boundary (writes outside the worktree need `permittedExternalPaths` allowlist)
4. **Step 0.5 untracked-file detection** in the parent — files in the parent that shouldn't be there surface as errors that block dispatch

## Underlying Theory

The framework's belief: **`git add -A` is the simplest, most-dangerous staging command and the LLM's natural default.** Without explicit discipline:

- Untracked debris (build artefacts, .env files, accidentally-created notes) gets staged and committed
- Cross-worktree leakage (a file written to the parent by mistake) gets shipped to the wrong PR
- Secrets in untracked .env or credentials.json files get committed and exposed
- The PR's diff contains files the developer never intended to modify, making review unreliable

The framework's mitigation is **explicit specific-files staging**. The pattern is *protective* — every commit point is structured so the agent stages a known set of files, not "whatever is dirty".

The Step 0.5 untracked-file detection in the parent (`commands/execute.md` lines 137-165) is the structural backstop: if anything ends up untracked in the parent, the framework refuses to dispatch until it's cleaned up. This catches the failure mode `git add -A` would create.

## Mechanism

### Structure

```
For every commit:
  Identify the specific files to be committed (the agent must know this)
  git add -- <specific files>   # explicit list
  # NEVER: git add -A or git add .
  git commit -m "<conventional message>"

Worked examples:
  # Developer's main commit:
  git add -- src/foo.ts src/foo.test.ts docs/foo.md

  # Step 10 task-Done:
  git add backlog/tasks backlog/completed

  # Attestation chore:
  git add .ai-sdlc/attestations/<head-sha>.dsse.json

  # Rebase resolution:
  for FILE in $(git diff --name-only --diff-filter=U); do
    # resolve manually
    pnpm exec prettier --write "$FILE"
    git add "$FILE"
  done
```

### Enforcement

- The developer prompt has the rule literally inline: "`git add -- <files>`, never `git add -A`"
- All worked examples in execute.md, rebase.md, and the husky pre-push gates use specific-file staging
- Step 0.5 untracked-file detection catches leaked files in the parent before dispatch
- The PreToolUse hook restricts writes to the worktree + permittedExternalPaths, limiting the blast radius of `git add -A` if it slipped through
- The `.gitignore` includes `.active-task` so even if `git add -A` ran, the sentinel wouldn't be staged

### Variations

- **Single file** (rebase resolution): `git add "$FILE"`
- **Directory subset** (task-Done chore): `git add backlog/tasks backlog/completed`
- **Explicit file list** (developer commit): `git add -- src/foo.ts src/foo.test.ts`
- **Single-file path** (attestation chore): `git add .ai-sdlc/attestations/<sha>.dsse.json`

## Cross-References

### Relies On Assumptions
- The LLM's default staging command is `git add -A`
- Untracked debris is a real risk in the pipeline (Step 0.5 backstop exists because of observed leakage)
- Explicit specific-file staging is a learnable discipline
- The PreToolUse hook + worktree isolation reduces the blast radius if discipline lapses

### Protected By Interceptions
- Step 0.5 untracked-file detection in the parent
- PreToolUse hook restricts writes to the worktree + permittedExternalPaths
- `.gitignore` includes `.active-task`, `.ai-sdlc/verdicts/`
- The pre-push hooks don't stage anything not intentionally added (each gate stages one specific file)

### Composes With Patterns
- `ai-sdlc--behavioral--chore-commit-after-failed-gate` (each chore stages one specific file)
- `ai-sdlc--organizational--pattern-c-worktree-isolation` (worktree boundary contains the blast radius)
- `ai-sdlc--cognitive--anti-rationalization-pre-rebuttal` (the rule is paired with anti-examples)

### Instances Across Frameworks
- **Claude Code** `claude-code--behavioral--git-safety-protocol.md` — "prefer adding specific files by name rather than using 'git add -A' or 'git add .'" — same rule, similar wording
- **PRD-Taskmaster** has no comparable rule
- **BMAD** has no comparable rule
- **OpenSpec** has CLI-based file operations, doesn't expose the staging-discipline concern at this level
- **Spec Kit** has no comparable rule
- The pattern appears in both Claude Code (analyzed previously) and AI-SDLC — a convergent best-practice across frameworks that ship agentic git workflows

### Theory Linkage
Serves **error-theory** (psychological + architectural hybrid): the LLM's "natural" default (`git add -A`) is named as a predictable failure mode (psychological), and the worktree-isolation + Step 0.5 detection provides architectural backstops. Also serves **compliance-theory** (persuasion + structure): the rule is stated imperatively and reinforced by worked examples (persuasion) while the worktree boundary limits damage (structure).

## Economic Attributes
- **Cost Tier**: low (one extra mental step at commit time)
- **When to Skip**: never — even mechanical commit steps follow specific-file staging
- **Tradeoff**: gains protection against secret leakage and untracked debris at the cost of the agent having to maintain awareness of which files it intentionally modified
