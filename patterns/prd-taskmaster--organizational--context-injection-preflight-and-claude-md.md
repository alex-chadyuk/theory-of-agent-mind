# Pattern: Context Injection — Preflight Envelope and CLAUDE.md Materialization

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: organizational
- **Pattern Type**: context-injection
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/script.py`
- **Lines**: 110–164
- **Quote**:
> def cmd_preflight(args: argparse.Namespace) -> None:
>     """Detect environment: .taskmaster, PRD, task count, taskmaster method, CLAUDE.md, crash state."""
>     [...]
>     emit({
>         "ok": True,
>         "has_taskmaster": has_taskmaster,
>         "prd_path": prd_path,
>         "task_count": task_count,
>         "tasks_completed": tasks_completed,
>         "tasks_pending": tasks_pending,
>         "taskmaster_method": tm_method["method"],
>         "has_claude_md": has_claude_md,
>         "has_crash_state": crash_state.get("has_incomplete", False),
>         "crash_state": crash_state if crash_state.get("has_incomplete") else None,
>     })

### Additional Occurrences
- `prd-taskmaster/SKILL.md:215–225` — Step 10.5: Generate CLAUDE.md by reading the template and substituting `{{PROJECT_NAME}}`, `{{TECH_STACK}}`, `{{ARCHITECTURE_OVERVIEW}}`, etc., then writing to `./CLAUDE.md`.
- `prd-taskmaster/templates/CLAUDE.md.template` — ~14 KB of TDD discipline, agent-usage rules, parallel-task discipline, validation gates, commit standards. Once injected, it is read by Claude Code on every subsequent session.
- `prd-taskmaster/SKILL.md:23–25` — "Script location: `~/.claude/skills/prd-taskmaster/script.py`. All script commands output JSON." — the framework's own context-injection at skill activation.
- `prd-taskmaster/install.sh` — installer copies `SKILL.md`, `script.py`, templates, and reference into `~/.claude/skills/prd-taskmaster/`, where Claude Code reads them at skill activation.

## Pattern Description

The framework injects context at **two levels** with different temporal scopes and persistence:

1. **Per-session context injection**: at Step 1, `script.py preflight` reads filesystem state and returns a 9-field JSON envelope describing the project's complete current state. This is the agent's primary context for the rest of the session — every downstream step references envelope fields by name.

2. **Persistent project-level injection**: at Step 10.5, the agent writes `./CLAUDE.md` (~14 KB of TDD discipline, agent-usage rules, parallel-task rules, commit standards) into the host project. Claude Code reads this file on every subsequent session, *outside* the prd-taskmaster skill. The injection is a one-shot write that produces durable per-project context.

The two injections cover different phases:
- **Pre-execution**: preflight injects state for the current session only.
- **Post-PRD, pre-handoff**: CLAUDE.md.template injects discipline for all *future* sessions on this project.

The framework also has a **third, implicit injection** at install time: the skill's own `SKILL.md` is itself injected into Claude Code's skill registry by `install.sh`, becoming the primary context the agent receives when the user mentions PRD / taskmaster / etc. This is a "skill-level" context injection (the framework's prompt is the agent's instruction set).

The CLAUDE.md.template injection is *gated* by a Glob check: if `./CLAUDE.md` already exists, the framework skips, preserving user customization. This makes the injection idempotent and non-destructive.

## Underlying Theory

The framework's belief is that an LLM agent without project-specific context will default to generic patterns that may not fit the project, while an agent with too much context will degrade under context window pressure. The two-level injection is a calibration of the right cost-quality tradeoff:

- **Preflight envelope**: minimal but structurally complete state. The 9 fields capture everything the pipeline cares about; no field is decorative.
- **CLAUDE.md.template**: ~14 KB is large, but it's *durable* — the cost is paid once, the value compounds across all future sessions. The template encodes *discipline*, not *project content*.

The CLAUDE.md injection is what propagates the framework's stance into the host agent's runtime behavior *after the skill exits*. Once handoff happens (Step 12), the framework has no live influence over the agent — but the CLAUDE.md it wrote sits in the project root and gets consulted on every subsequent invocation.

This is the framework's primary way to engineer compliance with patterns like TDD, blind-validator usage, parallel-task discipline, and commit standards in execution work the framework cannot directly observe. The codified `SKILL.md` (v3.0) controls the upstream pipeline; the `CLAUDE.md.template` controls the downstream execution.

The Glob-pre-check (`SKILL.md:217`) reflects an explicit "don't overwrite user customization" stance: durable injection should be additive, not destructive.

## Mechanism

### Structure

**Per-session injection (Step 1)**:
1. Agent enters skill via user trigger.
2. Agent calls `script.py preflight`.
3. Preflight scans:
   - `.taskmaster/` directory existence.
   - PRD path (`.taskmaster/docs/prd.md`, `.taskmaster/docs/prd.txt`, or any `.md` in docs).
   - Task count from `tasks.json`.
   - Taskmaster method (MCP > CLI > none) via config probe + `which`.
   - `CLAUDE.md` existence in cwd.
   - Crash state from `.taskmaster/state/execution-state.json`.
4. Preflight emits JSON envelope.
5. Agent uses envelope fields to drive Steps 2–11.

**Persistent injection (Step 10.5)**:
1. Agent runs `Glob` for `./CLAUDE.md`.
2. If exists: skip.
3. If not: agent reads `~/.claude/skills/prd-taskmaster/templates/CLAUDE.md.template`.
4. Agent substitutes placeholders (`{{PROJECT_NAME}}`, `{{TECH_STACK}}`, etc.) using discovery answers.
5. Agent writes substituted content to `./CLAUDE.md`.
6. Agent asks if user uses Codex; if yes, writes identical `codex.md`.

### Enforcement
- **Preflight is Step 1**: numbered ordering forces execution at session start.
- **CLAUDE.md.template is Step 10.5**: numbered ordering forces injection before handoff.
- **Glob pre-check**: structural defense against overwriting user customization.
- **Template-as-content**: the injected CLAUDE.md uses template substitution rather than agent generation, ensuring TDD/agent-usage rules survive intact.

### Variations
- **Crash-state branch**: preflight envelope's `has_crash_state` field triggers a 4-option resume menu, modifying which fields downstream steps consult.
- **Codex secondary injection**: optional `codex.md` mirror for non-Claude-Code harnesses.
- **Skill-level injection** (install.sh): the framework's own context (SKILL.md + script.py) is injected at install time and reactivated per session by Claude Code's skill loader.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--agent-capability--platform-reads-claude-md` (expected): Claude Code reads `./CLAUDE.md` automatically on session start.
- `prd-taskmaster--agent-capability--script-py-available` (expected): preflight script reachable.
- `prd-taskmaster--user-interaction--user-customization-respected` (expected): existing CLAUDE.md indicates user customization the framework should preserve.

### Protected By Interceptions
- Glob pre-check at Step 10.5 — `behavioral-guardrail` against overwriting customization.
- Preflight's `has_claude_md` field — `attention-director` so the agent considers user-customization state.

### Composes With Patterns
- `prd-taskmaster--behavioral--preflight-read-before-write` — the per-session injection is also a read-before-write event.
- `prd-taskmaster--behavioral--context-hygiene-json-marshaling` — preflight's envelope is the JSON-marshaling instance.
- `prd-taskmaster--organizational--pipeline-twelve-step` — Steps 1 and 10.5 are the injection slots.
- `prd-taskmaster--organizational--knowledge-accumulation-progress-and-state` — long-lived state files are read by preflight on each session.

### Instances Across Frameworks
- **OpenSpec**: `openspec status --json` is the per-session preflight; `AGENTS.md` is the persistent injection.
- **BMAD**: per-step frontmatter is the closest analog to preflight; `bmad-config.yaml` plays the persistent role.
- **Spec Kit**: per-session via prerequisite scripts; per-project via `constitution.md`.
- **Claude Code**: built-in CLAUDE.md and system reminders are first-class platform features.

### Theory Linkage
Implements an **externalization-theory** position toward `prosthetic-cognition`: durable discipline lives in `CLAUDE.md`, not in agent training. The framework treats the host project's filesystem as the agent's persistent memory.

Also implements a **compliance-theory** stance toward `structure-based`: post-handoff discipline (TDD, blind-validator) is enforced via documentary injection rather than via continued framework involvement.

## Economic Attributes
- **Cost Tier**: low (per-session) / medium (one-time per project for CLAUDE.md).
- **When to Skip**: never for preflight; CLAUDE.md injection is gated by existing-file check (skipped if user already has one).
- **Tradeoff**: durable per-project context cost in exchange for compliance-engineering reach beyond the skill's runtime. The framework explicitly invests ~14 KB of project-level context to govern execution work it cannot directly observe.
