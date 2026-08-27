# Pattern: Non-Skippable Strategic Gates (Hard-Block at the Spec Boundary)

## Metadata
- **Framework**: PRD-Taskmaster
- **Domain**: economic
- **Pattern Type**: automation-boundary
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: SKILL.md
- **Lines**: 76-85
- **Quote**:
> ### Step 3: Detect Taskmaster
>
> Use preflight JSON field `taskmaster_method`: `mcp`, `cli`, or `none`.
>
> **If `none`**: Block and show installation instructions:
> - Option 1 (recommended): Install MCP Task-Master-AI
> - Option 2: `npm install -g task-master-ai`
> - Wait for user to install and confirm, then re-run: `script.py detect-taskmaster`
>
> **No proceeding without taskmaster detected.**

### Additional Occurrences
- `SKILL.md:34-39` — declared as Core Principle: *"**Taskmaster Required**: Blocks if not detected"*.
- `SKILL.md:217` (Step 10.5 CLAUDE.md gate, but inverted): *"Pre-check: Use Glob to check if `./CLAUDE.md` exists. If it exists, skip."* — the framework hard-skips when artifact already present, *protecting user customization* rather than enforcing rerun.
- `SKILL.md:62-72` (Step 2 existing-PRD branch) — when an existing PRD is found, the framework hard-routes the user to one of four discrete options (execute / update / replace / review). No "ignore the existing PRD and write a new one in place" path.
- `SKILL.md:159-164` (Step 7 NEEDS_WORK gate, soft):
  > *"AI judgment: If warnings exist, offer user three options: 1. Proceed with current PRD / 2. Auto-fix warnings / 3. Review and fix manually*
  > *If grade is NEEDS_WORK, strongly recommend fixing before proceeding."*
- `script.py:cmd_init_taskmaster` — for the MCP path, the script emits parameter dicts the agent must pass to `mcp__task-master-ai__initialize_project`. The agent cannot fabricate these values.
- `_SCRIPT_ROLLBACK` (rollback.sh) — interactive `yes/no` confirmation gate before destructive `git reset --hard`. A hard human-confirmation gate at execution time.

## Pattern Description

PRD-Taskmaster places **hard blocking gates at exactly two points** in its 12-step workflow, plus a **soft strong-recommend gate** at one more point, plus a **human-confirmation gate** in the rollback path. The placement reveals the framework's theory of where automation must yield to human (or external-system) decision:

| Gate | Type | Step | What it gates |
|---|---|---|---|
| **Taskmaster present** | Hard block | Step 3 | Cannot proceed without external task system installed |
| **Existing PRD detected** | Hard branch | Step 2 | Cannot generate new PRD without explicit user choice (execute / update / replace / review) |
| **PRD validation grade** | Soft block | Step 7 | NEEDS_WORK grade → "strongly recommend fixing" but proceed allowed |
| **Rollback confirmation** | Hard block | rollback.sh | Cannot destroy work without yes/no human confirmation |
| **CLAUDE.md exists** | Hard skip | Step 10.5 | Will not overwrite existing user CLAUDE.md |

The economic structure is precise: the framework hard-blocks **only when bypass would create downstream waste** (no Taskmaster → no consumer for generated tasks), **only when bypass would destroy user state** (existing PRD, existing CLAUDE.md, rollback), and **only when bypass would lose work irrevocably** (rollback confirmation). Everywhere else, blocking is soft (strong-recommend, AI-judgment-led offers) or absent.

This is a **principled distinction between gates that must be hard and gates that should be advisory**:

- **Hard gates** are placed where mechanical failure would propagate — generating tasks without a consumer, overwriting work, destroying history.
- **Soft gates** are placed where human override is sometimes legitimate — proceeding with a NEEDS_WORK PRD because the user knows the spec is intentionally minimal.

The CLAUDE.md gate at Step 10.5 is the most economically interesting: the framework defaults to **respecting user customization** (skip rather than overwrite) rather than to **enforcing the framework's preferred state** (overwrite to install the TDD guide). This reveals a humility about user agency that is at odds with the framework's otherwise prescriptive posture.

## Underlying Theory

The framework's implicit theory of when to hard-block:

1. **Block when proceeding wastes work**: generating tasks without a Taskmaster consumer means the tasks have nowhere to live. The Step-3 hard gate prevents this.
2. **Block when proceeding destroys state**: writing a new PRD over an existing one without user consent loses the existing PRD's investment. The Step-2 branch prevents this. Writing CLAUDE.md over an existing one loses user customization. The Step-10.5 skip prevents this.
3. **Block when proceeding is irrevocable**: `git reset --hard` cannot be undone without the rollback-backup branch the script creates. The rollback.sh confirmation gate prevents accidental destructive runs.
4. **Don't block when proceeding is recoverable but suboptimal**: a NEEDS_WORK PRD can be improved iteratively or revisited. A hard block here would be paternalistic. Soft "strongly recommend" suffices.

The framework's choice to make Taskmaster-present a hard block (not a soft warning that lets the user proceed and generate orphan tasks) reflects a strong belief that **the spec-to-task pipeline only works end-to-end**. PRD-Taskmaster does not see itself as standalone — its value depends on Taskmaster being downstream. Without Taskmaster, the framework's entire economic model (PRD investment yields task generation yields autonomous execution) collapses.

The CLAUDE.md skip-not-overwrite default (Step 10.5) reveals a separate belief: **persistent host artifacts have user-edit semantics that cannot be assumed to be the framework's**. The framework author treats CLAUDE.md as user-owned data, not framework-owned configuration. This is a concession to user agency that contrasts with, e.g., a framework that would force-update its config files.

## Mechanism

### Structure

**Hard-block taxonomy:**

| Failure mode the gate prevents | Gate location | Mechanism |
|---|---|---|
| Spec generated with no consumer | Step 3 (Taskmaster detection) | Preflight JSON `taskmaster_method == 'none'` triggers blocking instructions |
| New PRD overwrites existing | Step 2 (existing-PRD detection) | Preflight JSON `prd_path != null and task_count > 0` triggers AskUserQuestion routing |
| New CLAUDE.md overwrites existing | Step 10.5 (Glob check) | `Glob ./CLAUDE.md` exists → skip step entirely |
| Destructive git reset without consent | rollback.sh | Interactive `yes/no` prompt before `git reset --hard` |

**Soft-block taxonomy:**

| Concern the gate raises | Gate location | Mechanism |
|---|---|---|
| Insufficient spec quality | Step 7 (validation grade) | NEEDS_WORK → "strongly recommend fixing" + three-option AskUserQuestion |
| Vague language in spec | Step 7 (vague-word penalty) | −5 points + warnings list + suggestions to replace |

### Enforcement

- **Hard gates use deterministic detection**: preflight JSON, Glob check, file existence — no LLM judgment involved in deciding whether the gate fires.
- **Soft gates use LLM judgment** at the offer-options layer: the agent uses AskUserQuestion to surface choices but does not deny continuation.
- **Hard-block phrasing is unconditional**: "**No proceeding without taskmaster detected.**" The codified `SKILL.md` does not soften this with "consider" or "recommended".
- **Rollback's hard gate is human-interactive**: the script literally waits for a `yes/no` keystroke. There is no `--force` flag.

### Variations

- **NEEDS_WORK is soft, not hard**: the framework explicitly chose to let users proceed with a poor-quality PRD rather than blocking. This is consistent with the soft/hard distinction principle (proceeding is recoverable; the user can re-run validation later).
- **Step 10.5's skip-on-existence is permissive**: the framework skips rather than asking "want to overwrite?". This is more conservative than offering a choice.
- **Existing-PRD branch (Step 2) is permissive but structured**: the framework offers four named options rather than blocking, but constrains the user to those four shapes.

## Cross-References

### Relies On Assumptions
- **Taskmaster MCP/CLI is the canonical consumer** for generated tasks — there is no fallback consumer that would justify softening Step 3.
- **Existing PRDs and CLAUDE.md files represent user investment** that must not be silently overwritten.
- **Rollback users cannot be assumed to know what they're typing** — even users invoking `rollback to task X` should have a confirmation gate.
- **NEEDS_WORK is sometimes legitimate** (intentional minimal PRDs, deliberate edge cases) — hence soft rather than hard.

### Protected By Interceptions
- **Step 1 preflight detection** (`script.py:cmd_preflight`) — provides the structured JSON inputs that the hard gates rely on. Without preflight, the gates have no detection mechanism.
- **`backup-prd` mechanism** (`script.py:cmd_backup_prd`) — when the user chooses "replace existing PRD", a timestamped backup is created before overwrite. This is a hedge against the hard branch's "replace" option being chosen accidentally.
- **Rollback's backup-branch creation** before `git reset --hard` — even within the rollback hard-confirmation gate, the framework creates a recovery path.

### Composes With Patterns
- **Front-loaded spec investment** (`prd-taskmaster--economic--front-loaded-spec-investment.md`) — the hard gates protect the spec investment by preventing its waste (no consumer) or destruction (overwrite).
- **Four-mode autonomy ladder** (`prd-taskmaster--economic--four-mode-autonomy-ladder.md`) — the autonomy modes operate **after** the hard gates have all been cleared. The ladder is downstream of the strategic gates.
- **Bounded auto-fix retry-once-skip** (`prd-taskmaster--economic--bounded-autofix-retry-once-skip.md`) — within autonomous execution, the bounded-retry rule is the framework's way of preventing soft execution gates from accumulating into a hard-block-equivalent.

### Instances Across Frameworks
- **BMAD's halt-as-circuit-breaker** (`bmad--economic--halt-as-circuit-breaker.md`) is similar in spirit but operates at a different layer (intra-task halts on adversarial review failure). PRD-Taskmaster's hard gates are inter-step, not intra-task.
- **Spec Kit's constitutional gate** is structurally similar to PRD-Taskmaster's Step 7 NEEDS_WORK gate but harder — Spec Kit can prevent execution if the constitution is unsatisfied, where PRD-Taskmaster only "strongly recommends".
- **Claude Code's safety floor** (destructive operations always require confirmation, regardless of mode) is analogous to PRD-Taskmaster's rollback confirmation gate.
- **Get-Shit-Done's `/sprint`** does not have hard gates of this type — it's structured around forward momentum.
- **OpenSpec's** filesystem-completion gates are advisory and JSON-readable, not hard-blocking.

### Theory Linkage
This pattern is PRD-Taskmaster's **autonomy-theory** instrument at the strategic-gate layer (vs. the autonomy ladder, which operates at the execution layer). The framework distinguishes "blocking is paternalistic" (NEEDS_WORK soft) from "blocking is necessary to prevent waste/destruction" (Step 3 hard, rollback hard) and acts accordingly. It also reflects an **error-theory** position: errors that destroy state are categorically worse than errors that produce suboptimal output.

## Economic Attributes
- **Cost Tier**: low — gates that cost nothing when not triggered, and modest user-attention cost when triggered (read message, install Taskmaster, choose existing-PRD action, confirm rollback).
- **When to Skip**: Hard gates cannot be skipped without working around the framework. Soft gates can be acknowledged-and-ignored (NEEDS_WORK proceed-anyway). The Step 10.5 CLAUDE.md skip is itself a default-skip; users who want the framework's CLAUDE.md installed despite an existing one would have to delete the existing first.
- **Tradeoff**: Hard gates buy (1) protection against state destruction, (2) protection against orphan-artifact waste, (3) integrity of the end-to-end pipeline. Soft gates buy (1) user agency in legitimate edge cases, (2) avoidance of paternalism. Sacrifices (1) one-shot frictionless flow when the gate would fire (user must install Taskmaster, choose a branch, or confirm rollback), (2) the simplicity of "always ask" or "never ask" — the principled hard/soft distinction adds design surface. Reveals an authorial belief that **gate strength should match the failure-mode severity**: irrevocable destruction warrants hard gates; suboptimal output warrants soft gates.
