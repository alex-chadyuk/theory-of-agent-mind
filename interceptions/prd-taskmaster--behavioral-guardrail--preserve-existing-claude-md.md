# Interception: Preserve Existing CLAUDE.md (Skip If Present)

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Agent overwriting user-customised project context (`./CLAUDE.md`) with a generic templated workflow guide, destroying prior work
- **Delivery Mechanism**: prompt-text + structural-constraint (Glob pre-check)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 215-225
- **Quote**:
> ### Step 10.5: Generate CLAUDE.md
>
> **Pre-check**: Use Glob to check if `./CLAUDE.md` exists. If it exists, skip.
>
> If generating:
> 1. Load template: `script.py load-template` won't work here -- use Read tool on `~/.claude/skills/prd-taskmaster/templates/CLAUDE.md.template`
> 2. **AI judgment**: Replace placeholders with project-specific values from discovery:
>    - `{{PROJECT_NAME}}`, `{{TECH_STACK}}`, `{{ARCHITECTURE_OVERVIEW}}`
>    - `{{KEY_DEPENDENCIES}}`, `{{TESTING_FRAMEWORK}}`, `{{DEV_ENVIRONMENT}}`, `{{TEST_COMMAND}}`
> 3. Write to `./CLAUDE.md`
> 4. Ask if user uses Codex -- if yes and no `codex.md`, write identical copy

- **File**: `prd-taskmaster/script.py`
- **Lines**: 147-148, 161
- **Quote**:
> # Check CLAUDE.md
> has_claude_md = Path("CLAUDE.md").is_file()
> ...
> "has_claude_md": has_claude_md,

## The Interception

### Trigger
At Step 10.5, after PRD validation but before handoff. Triggered automatically on every workflow run that reaches this step. The `has_claude_md` field of preflight JSON is also surfaced earlier so the agent has the information ahead of time.

### Redirect
If `./CLAUDE.md` exists, the agent skips the entire writing block (template load, placeholder substitution, file write, Codex follow-up) and proceeds to Step 11. The default behaviour is *non-action*; only the absence of the file triggers writing.

### Mechanism
Two-layer enforcement:
1. **Structural**: `cmd_preflight` returns `has_claude_md` as a boolean derived from `Path("CLAUDE.md").is_file()`, surfaced in the same JSON envelope as the other routing fields.
2. **Prompt**: The Step 10.5 sentence "If it exists, skip." is the most curt version of the guardrail; v2.0 (`SKILL.md.pre-codify` line 698, `"ℹ️ CLAUDE.md already exists - skipped generation"`) framed it as user-facing telemetry rather than as a rule.

## Failure Mode Analysis

### What Goes Wrong Without This
A user who has hand-tuned their `CLAUDE.md` (project-specific tool preferences, custom skill activation rules, team conventions, environment-specific paths) would have it silently replaced with the framework's generic TDD template. Because `CLAUDE.md` is read by Claude Code on every session, the loss propagates: subsequent agent sessions would behave according to the framework's defaults rather than the user's preferences. Recovery requires either git history or memory.

### How Common Is This Failure
Likely common in any framework that auto-generates project context files. The fact that the framework hard-codes a check for it (rather than relying on the agent to "use judgment") suggests authors observed instances of CLAUDE.md being clobbered. The behaviour is consistent with the framework's "Engineer-Focused" stance — engineers customise their `CLAUDE.md`s.

### Model Specificity
All instruction-tuned LLMs. Especially relevant for Claude variants because `CLAUDE.md` is Claude Code's primary persistent context-injection file — destroying it has outsized effect on Claude's behaviour relative to other models.

## Layering

### Layer Depth
First-order, but it functions as a meta-guardrail on the framework's own primary context-injection mechanism (the CLAUDE.md template is the framework's biggest persistent footprint in the host project — see Phase 1 report). It guards the agent against the framework's own zealousness.

### Related Interceptions
- `prd-taskmaster--attention-director--preflight-environmental-routing` — the same preflight pass surfaces `has_claude_md` for early visibility
- The Step 10.5 Codex follow-up has the same shape: "if yes and no `codex.md`, write identical copy" — a parallel idempotency check
- Paired conceptually with the BMAD `behavioral-guardrail--frozen-after-approval-content-lock` family (different framework, similar instinct)

### Guards Pattern
- `context-injection` organizational pattern — specifically guards its idempotent variant
- `effort-allocation` economic pattern — the framework decides not to invest effort overwriting user customisation

### Based On Assumption
- `prd-taskmaster--user-interaction--user-customises-claude-md` (planned)
- `prd-taskmaster--agent-capability--platform-capability-glob` — the agent has Glob; it can be relied on for the precheck
- The framework assumes its own template is the *default*, not the *override* — the user's prior work has authority

## Effectiveness

### Evidence of Effectiveness
- The check is automated (Glob + preflight) rather than dependent on agent recall.
- The fail-soft behaviour ("skip" vs "back up and write") favours conservatism over completeness, which is the right tradeoff for destructive-by-default operations.
- The Codex parallel (`codex.md` only written if user opts in *and* the file does not exist) demonstrates the authors deliberately replicated the pattern across both files.

### Potential Weaknesses
- The check is for file existence, not for *user customisation* — a stale `CLAUDE.md` from an earlier framework version would also be preserved, blocking template upgrades. There is no version reconciliation logic.
- The guardrail does not offer a "merge" path. If the user wants the framework's TDD content layered onto their existing context, they must manually copy from the template.
- A previous `CLAUDE.md.template` written by an earlier framework version becomes immortal because of this interception (no diff/upgrade path).
- An agent in a hurry could pre-emptively `Write` to `./CLAUDE.md` before reaching Step 10.5 — there is no allowed-tools-level restriction.

### Comparable Approaches
- BMAD writes to namespaced files (`.bmad-*`) avoiding the conflict by convention; this framework chose the more disruptive root-level file *and* added a check to compensate.
- Spec Kit's Constitution artifact has explicit version reconciliation; PRD-Taskmaster has none — preserving stale templates indefinitely.
- Claude Code itself ships with merge logic for memory files; PRD-Taskmaster's approach is simpler but loses the upgrade path.
