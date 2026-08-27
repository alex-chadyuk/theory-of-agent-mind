# Pattern: Commit Discipline — Atomic Task Commits with Test-Result Trailers

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: behavioral
- **Pattern Type**: commit-discipline
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/templates/CLAUDE.md.template`
- **Lines**: 436–466
- **Quote**:
> ## Commit & Version Control
>
> ### Commit Standards
>
> **Follow git best practices:**
>
> 1. **Never commit untested code** (from CLAUDE.md rules)
> 2. **Stay on feature branch** until work complete
> 3. **Write descriptive commit messages**
> 4. **Include test results in commit message** (if significant)
>
> ### Commit Message Format
>
> ```
> <type>: <short description>
>
> <detailed description>
>
> Tests: <test results>
>
> 🤖 Generated with [Claude Code](https://claude.com/claude-code)
>
> Co-Authored-By: Claude <noreply@anthropic.com>
> ```
>
> **Types:**
> - `feat` - New feature
> - `fix` - Bug fix
> - `test` - Add/update tests
> - `refactor` - Code refactoring
> - `docs` - Documentation
> - `chore` - Maintenance

### Additional Occurrences
- `prd-taskmaster/SKILL.md.pre-codify:1196–1216` — full per-task / per-subtask git policy: branch + commit + merge + delete + tag, with the literal commit message format.
- `prd-taskmaster/templates/CLAUDE.md.template:546–551` — daily workflow's `git commit -m "feat: implement <feature>\n\nTests: All pass\nValidation: blind-validator passed"` shows the test-result trailer convention in practice.
- `prd-taskmaster/templates/CLAUDE.md.template:587` — Always-Do: "Commit only tested code".
- `prd-taskmaster/templates/CLAUDE.md.template:596` — Never-Do: "Commit untested code".
- `prd-taskmaster/templates/CLAUDE.md.template:600` — Never-Do: "Force push to main/master".
- `prd-taskmaster/script.py:cmd_log_progress` (lines 633–662) — every task completion gets a `progress.md` entry that mirrors the commit structure: title, duration, subtasks, tests, issues, git checkpoint reference.

## Pattern Description

The framework prescribes a **structured commit discipline** with four interlocking rules:

1. **Atomic per-subtask commits** — each subtask gets its own commit on its own sub-branch.
2. **Conventional-commit-style type prefix** — `feat:`, `fix:`, `test:`, `refactor:`, `docs:`, `chore:`.
3. **Test-result trailer** — every commit message includes a `Tests: <result>` line documenting that tests ran and passed.
4. **Co-authored-by Claude attribution** — every commit identifies the AI as a co-author.

The pattern is enforced as a chain:
- **Sub-branch commit** → merge to task branch → delete sub-branch.
- **Task-branch verification** (all subtasks merged, all tests pass, blind-validator passes) → merge to main → annotated checkpoint tag → delete task branch.
- **Progress log append** mirroring the commit structure into `progress.md`.

The "never commit untested code" rule is reinforced redundantly: it appears in commit standards, in Always-Do, and (negated) in Never-Do. The framework treats commit discipline as load-bearing for two downstream patterns: rollback (which depends on tagged completion points being known-good) and bisect-friendly history (which the conventional-commit types support).

The commit message format also doubles as a **handoff artifact**: `Tests: <result>` is human-readable evidence that the agent ran the tests, and `Validation: blind-validator passed` (from the daily workflow example) records the verify-before-claim outcome in version control.

## Underlying Theory

The framework's belief is that commit history is an *artifact of agent honesty*. An LLM agent that writes "feat: implement login" without a `Tests:` trailer is signaling that tests weren't run — or worse, hiding that they failed. The mandatory trailer makes test status visible at the commit level, where reviewers and future bisects can read it.

The conventional-commit type prefix carries a related belief: structured commit messages are required for `git bisect` and changelog automation to be useful, and an LLM left to its own devices will write narrative commit messages that defeat both.

The "Co-Authored-By: Claude" attribution is the framework's nod to provenance — every commit is identifiable as agent-touched, which matters for security audits, code review prioritization, and license compliance.

The pattern's strict scope (commit per subtask, then merge) prevents two failure modes:
- **Mega-commit**: an agent that writes "implement entire feature" as one commit destroys bisect granularity. Sub-branch commits prevent this structurally.
- **Silent fast-forward**: an agent that pushes directly to main without per-task tags loses the rollback parameter space. The branch-per-task discipline (a separate pattern) makes this impossible by structure.

The redundant repetition of "never commit untested code" reflects the framework's awareness that this is a high-temptation rule the agent will rationalize breaking ("I'll add tests in a follow-up commit"). Repeating the rule in three places is a persuasion-based defense that admits structural enforcement is hard at this layer.

## Mechanism

### Structure
For each subtask:
1. Implement code (TDD: RED → GREEN → REFACTOR).
2. Run tests, capture results.
3. Stage files (`git add` selective rather than `git add .`).
4. Commit with structured message:
   ```
   <type>: <short description>

   <detailed description>

   Tests: <result>

   🤖 Generated with [Claude Code]
   Co-Authored-By: Claude <noreply@anthropic.com>
   ```
5. Merge sub-branch to task branch; delete sub-branch.

For each task (after all subtasks):
1. Verify all subtasks merged.
2. Run full test suite + blind-validator.
3. Merge task branch to main.
4. `git tag -a checkpoint-task-{id}` (annotated tag with completion message).
5. `script.py log-progress` with mirroring metadata.

### Enforcement
- **Repetition**: the rule appears in commit standards, Always-Do, Never-Do, and the daily-workflow example — each instance reinforces the pattern.
- **Structural via incremental delivery**: branch-per-task forces commits to land on branches, not directly on main; the merge-to-main is the gating moment.
- **Logging**: `progress.md` entries mirror commit structure; missing test-result trailers in commits are visible against the progress log.
- **No structural blocker on commit content**: the framework cannot prevent the host agent from writing a commit without `Tests:` — relies on host-agent compliance.

### Variations
- **Pre-codify version**: included literal commit message templates with embedded line breaks; codified version trusts the agent to substitute.
- **Type set**: 6 types (feat / fix / test / refactor / docs / chore) — a subset of full Conventional Commits; the framework omits `perf`, `build`, `ci`, `style`, `revert`.
- **Test-result granularity**: "Tests: All pass" vs. "Tests: 14 of 15 pass, 1 unrelated failure" — the framework allows narrative test descriptions, not just pass/fail.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--development-workflow--git-available` (expected): host project uses git.
- `prd-taskmaster--development-workflow--conventional-commits-helpful` (expected): the team or downstream tooling cares about conventional-commit prefixes.
- `prd-taskmaster--llm-behavior--will-honor-commit-format` (expected): the agent honors structured commit message templates.
- `prd-taskmaster--user-interaction--reviews-attribution` (expected): commit attribution to Claude is desired/required.

### Protected By Interceptions
- "Commit untested code" (Never-Do `CLAUDE.md.template:596`) — `behavioral-guardrail`.
- "Force push to main/master" (Never-Do `CLAUDE.md.template:600`) — `behavioral-guardrail` protecting tag history.
- Triple-redundant "never commit untested code" — `attention-director` against rationalization.

### Composes With Patterns
- `prd-taskmaster--behavioral--incremental-delivery-branch-per-task` — commits live on branches; the branch policy is the enclosing structure.
- `prd-taskmaster--behavioral--test-first-tdd-cycle` — TDD ensures tests exist for the `Tests:` trailer to reference.
- `prd-taskmaster--organizational--knowledge-accumulation-progress-and-state` — progress.md mirrors commit metadata.
- `prd-taskmaster--behavioral--recovery-via-rollback-tags` — rollback depends on the checkpoint tags created at commit-merge time.

### Instances Across Frameworks
- **BMAD**: `bmad--behavioral--append-only-incremental-building` — append-only with similar cadence; less structured commit message format.
- **OpenSpec**: tasks-checkbox-discipline tracks completion but no commit-message format.
- **Spec Kit**: no enforced commit format; relies on tooling.
- **Claude Code**: built-in commit message conventions in /commit slash command — closer in spirit but harness-level.

### Theory Linkage
Implements a **compliance-theory** position split between `structure-based` (branch policy enforces commit cadence) and `persuasion-based` (commit message format relies on repeated instructions). The framework's overall pattern of using structure where possible and persuasion where structure is unavailable is visible here.

Also serves **error-theory** with `architectural` orientation: granular bisectable history is engineered structurally so that future-error diagnosis is possible.

## Economic Attributes
- **Cost Tier**: low — commit overhead is cheap; structured messages add seconds.
- **When to Skip**: never; the framework lists no escape hatch even for trivial commits.
- **Tradeoff**: small per-commit overhead in exchange for bisect-friendly history, audit trail, and provenance metadata.
