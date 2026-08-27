# Assumption: Context Stays Bounded by JSON-Marshaled Outputs and On-Demand Loading

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 24-25, 132-145
- **Quote**:
> **Script location**: `~/.claude/skills/prd-taskmaster/script.py`
> **All script commands output JSON.**
> ...
> ### Step 6: Generate PRD
> Load template:
> ```bash
> python3 ~/.claude/skills/prd-taskmaster/script.py load-template --type <comprehensive|minimal>
> ```
> Returns JSON with `content` field containing the template.

### Supporting Evidence
- **File**: prd-taskmaster/script.py, Lines 235-252 — `cmd_load_template` returns the full template as a `content` field; the agent reads it on demand at Step 6, not preloaded into the SKILL.md.
- **File**: prd-taskmaster/SKILL.md, Lines 220 — "Load template: ... use Read tool on `~/.claude/skills/prd-taskmaster/templates/CLAUDE.md.template`" — the heavyweight ~14 KB CLAUDE.md.template is read on demand at Step 10.5, not in advance.
- **File**: prd-taskmaster/script.py, `_SCRIPT_TRACK_TIME` / `_SCRIPT_ROLLBACK` / etc. — 5 runtime utilities are embedded in `script.py` as triple-quoted strings, generated into `.taskmaster/scripts/` on demand at Step 10. They are never sent to the agent's context.
- **File**: prd-taskmaster/SKILL.md, Lines 154-155 — the PRD validator returns score+grade+checks+warnings as a structured JSON, not as the full annotated PRD prose.

## The Assumption

PRD-Taskmaster manages context aggressively via two mechanisms: (1) **deferred loading** — heavyweight artifacts (templates, runtime utilities) live in script.py / templates/ and are read into context only at the step where they're used, and (2) **JSON-marshaled outputs** — every deterministic operation returns structured JSON whose key set is small, rather than verbose prose. The skill's body is ~9.6 KB; the actual artifacts (PRD templates ~26 KB, CLAUDE.md template ~14 KB) are loaded only when needed. The framework assumes the agent (and platform) implements `Read`, `Bash`, etc. with zero context-bloat per call.

## Why This Is an Assumption

This is a context-frugality strategy. A framework that did not make this assumption would (a) inline the templates into the SKILL.md so they're always in context (BMAD-style), or (b) describe operations in prose rather than structured JSON. PRD-Taskmaster's codification (v2 → v3, 37 KB → 9.6 KB) is the most visible artifact of this strategy — the authors actively REMOVED prose to keep the skill body lean. The bet is that small structured operations are easier for the LLM to track than long inlined narratives.

## Implications

- The agent must remember which step needs which template — there's no "always-loaded" reference.
- An agent that re-reads the SKILL.md on every turn (some platforms re-read skills) pays a small fixed cost; an agent that re-reads templates on every turn would pay more — the framework relies on Read being callable on demand.
- Heavyweight outputs (the validation report's 13 checks) are JSON-marshaled, so the agent's context grows by at most a few KB per validation rather than by the full annotated PRD.
- The 5 runtime utilities are NEVER in the agent's context — they're embedded as Python strings, materialized at install time, and called as subprocesses. Their reasoning content is invisible to the agent.
- Combined with the assumption of `python3 + Bash` availability, the framework's context cost is bounded by the SKILL body + structured outputs + on-demand-read artifacts; it does not grow with project size.

## Dependencies and Conflicts

### Depends On
- The agent can call Read / Bash with low per-call overhead.
- The agent reliably re-reads templates when the SKILL says "Load template".
- JSON outputs are stable enough that the agent can reuse them across the next several steps.

### Conflicts With
- Frameworks that inline all reference material into the skill body (BMAD).
- Platforms where Read / Bash carries significant per-call latency.
- Workflows that need the validator's full annotated PRD output (rather than a JSON summary).

### Related Patterns
- "Materialize on demand" — runtime scripts written into project only when needed.
- JSON-marshaled outputs as `behavioral/context-hygiene`.
- Defer-and-marshal as `cognitive/resource-estimation` lite.

### Related Interceptions
- None — context management is structural, not interception-driven.

### Theory Linkage
- **externalization-theory** (prosthetic-cognition): the 5 runtime utilities and the 2 PRD templates are externalized; the SKILL is just a routing layer.
- **economic / cost-quality-tradeoff**: the framework prefers smaller per-step context over inline-everything richness.
