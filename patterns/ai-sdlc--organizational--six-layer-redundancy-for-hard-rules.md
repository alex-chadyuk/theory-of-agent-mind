# Pattern: Six-Layer Redundancy for Hard Rules

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: organizational
- **Pattern Type**: context-injection (multi-surface, redundant enforcement at distinct trust boundaries)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source

The framework enforces each "hard rule" (e.g., **never `gh pr merge`**, **never force-push to main/master**, **never close PRs/issues**, **never delete branches**, **never destructive git**) across **six distinct surfaces**. Each surface is a different trust boundary; bypassing one still leaves five.

#### Layer 1 — Agent prompt "Hard rules" (developer.md)

- **File**: `ai-sdlc-plugin/agents/developer.md`
- **Lines**: 127-135
- **Quote**:
> ## Hard rules (NEVER violate)
>
> 1. **Never merge a PR.** Do not run `gh pr merge` under any circumstance.
> 2. **Never force-push without a lease.** No `git push --force` / `-f`. **`--force-with-lease` IS permitted and IS REQUIRED after the mandatory rebase-before-push step** … `--force` (no lease) is still forbidden.
> 3. **Never close PRs or issues.** No `gh pr close`, `gh issue close`.
> 4. **Never delete branches.** No `git branch -D` / `-d`.
> …
> 6. **Never run destructive git operations.** No `git reset --hard`, `git checkout -- .`, `git restore .`.

#### Layer 2 — `agent-role.yaml` `blockedActions` list

- **File**: `.ai-sdlc/agent-role.yaml`
- **Lines**: 24-35
- **Quote**:
> blockedActions:
>   - 'gh pr merge*'
>   - 'git merge*'
>   - 'git push --force*'
>   - 'git push -f*'
>   - 'gh pr close*'
>   - 'gh issue close*'
>   - 'git branch -D*'
>   - 'git branch -d*'
>   - 'git reset --hard*'
>   - 'git checkout -- .'
>   - 'git restore .'

#### Layer 3 — `session-start.js` hook `additionalContext` injection

- **File**: `ai-sdlc-plugin/hooks/session-start.js`
- **Lines**: 144-159
- **Quote**:
> ### Blocked Actions (NEVER execute these)
> ${blockedActions.map((a) => `- \`${a}\``).join('\n')}
> …
> **NEVER merge PRs. Only humans merge.**
> **NEVER close issues or PRs.**
> **NEVER force push.**

#### Layer 4 — `subagent-start.js` hook injection

- **File**: `ai-sdlc-plugin/hooks/subagent-start.js`
- **Lines**: 64-83
- **Quote**:
> ### Hard rules — NEVER violate
> - **Never merge PRs** (`gh pr merge`)
> - **Never force-push** (`git push --force`/`-f`)
> - **Never close PRs or issues** (`gh pr close`, `gh issue close`)
> - **Never delete branches** (`git branch -D`/`-d`)
> - **Never run destructive git** (`git reset --hard`, `git checkout -- .`, `git restore .`)

The accompanying comment names why this hook duplicates session-start:
> Why this exists separately from session-start.js: SessionStart hooks do NOT fire for subagents (verified in claude-code source: runAgent.ts:532-543 dispatches executeSubagentStartHooks instead of processSessionStartHooks). Without this hook the developer subagent and reviewers would run with no governance context at all.

#### Layer 5 — `enforce-blocked-actions.js` PreToolUse hook

- **File**: `ai-sdlc-plugin/hooks/enforce-blocked-actions.js`
- **Lines**: 71-84
- **Quote**:
> function enforceBash(command) {
>   if (!command || typeof command !== 'string' || !command.trim()) return;
>   if (blockedActions.length === 0) return;
>
>   const trimmed = command.trim();
>   for (const pattern of blockedActions) {
>     const escaped = pattern.replace(/[.+?^${}()|[\]\\]/g, '\\$&');
>     const regexStr = escaped.replace(/\*/g, '.*');
>     const regex = new RegExp(`^${regexStr}$`, 'i');
>     if (regex.test(trimmed)) {
>       deny(`command matches blockedAction pattern '${pattern}'`);
>     }
>   }
> }

#### Layer 6 — `permission-check.js` PermissionRequest hook

- **File**: `ai-sdlc-plugin/hooks/permission-check.js`
- **Lines**: 60-77
- **Quote**:
> for (const pattern of blockedActions) {
>   const escaped = pattern.replace(/[.+?^${}()|[\]\\]/g, '\\$&');
>   const regexStr = escaped.replace(/\*/g, '.*');
>   const regex = new RegExp(`^${regexStr}$`, 'i');
>   if (regex.test(trimmed)) {
>     const result = {
>       hookSpecificOutput: {
>         hookEventName: 'PermissionRequest',
>         permissionDecision: 'deny',
>         permissionDecisionReason: `Blocked by AI-SDLC governance: '${pattern}'`,
>       },
>     };
> …
>   }
> }

### Additional Occurrences

- **Operator-facing rule** in `ai-sdlc/CLAUDE.md` "PRs" section ("Never merge PRs", "Never close issues or PRs", "Never force-push to main/master") — a *seventh* surface targeting the human/CLI user, not subject to hook enforcement but reinforcing the rule textually.
- **rebase-resolver.md** "Hard rules" section (lines 34-56) — a *subagent-specific* duplicate of the same rules, reinforcing in yet another prompt surface.
- **PR auto-merge workflow caveat** (`auto-enable-auto-merge.yml`) — setting `--auto` on a PR is NOT merging; the rule about "never merge" remains intact because the merge-queue ruleset is what merges, not the bot.

## Pattern Description

The framework encodes each load-bearing prohibition across **six independent enforcement surfaces**, every one of which can independently catch the violation:

| # | Surface | Trust boundary | Mechanism |
|---|---------|----------------|-----------|
| 1 | `developer.md` "Hard rules" | Agent's working memory (prompt) | Inline prompt text the model reads at session start |
| 2 | `agent-role.yaml` `blockedActions` | Project-level declarative policy | YAML source-of-truth consumed by hooks 3–6 |
| 3 | `session-start.js` injection | Claude Code main-session context | `additionalContext` block prepended to the model's session |
| 4 | `subagent-start.js` injection | Claude Code subagent context | Separate hook because SessionStart hooks do NOT fire for subagents |
| 5 | `enforce-blocked-actions.js` PreToolUse | Tool-call time, in-flight | Hook returns `permissionDecision: 'deny'` when Bash command matches a blocked pattern |
| 6 | `permission-check.js` PermissionRequest | Permission grant flow | Hook denies the permission request before the tool is even invoked |

The six layers correspond to six different opportunities for an agent to violate the rule:
- **Layer 1** (prompt) catches the agent that *reads its instructions and complies*.
- **Layer 2** (YAML) is the single source of truth so layers 3–6 stay consistent.
- **Layer 3** (session-start) catches the agent that ignored the prompt but consults its session-context block.
- **Layer 4** (subagent-start) catches the *spawned* agent (different surface — SessionStart hooks don't fire for subagents).
- **Layer 5** (PreToolUse) catches the agent that *attempts the command anyway*.
- **Layer 6** (PermissionRequest) catches the agent whose tool call goes through the permission flow rather than direct execution.

Layers 5 and 6 are the **last-line defenses** — even an agent fully convinced the action is correct cannot execute it because the hook returns `deny` outside the model's control loop.

## Underlying Theory

The framework's stated belief — encoded operationally — is that **single-layer enforcement of a high-stakes rule is consistently bypassed in agentic systems**. An agent might:
- not read the prompt fully (Layer 1 bypassed),
- read it but rationalize an exception ("this case is different"),
- ignore the session-start context (Layer 3 bypassed),
- be a subagent that never saw Layer 3 (Layer 4 bypassed),
- attempt the command despite knowing it's forbidden (Layer 5 catches),
- route through a permission flow that the model didn't expect to be denied (Layer 6 catches).

By placing the rule at **six distinct trust boundaries**, the framework ensures that for the rule to fail, **all six layers** must independently fail. Each layer alone has a non-zero bypass rate; their conjunction approaches zero.

This is the framework's **signature defense posture**: redundant enforcement at distinct trust boundaries, with the lowest layers (hooks 5–6) being mechanical and uncontestable by the LLM. The pattern reflects a strong belief that prompt-only enforcement of any safety-critical rule is insufficient — there MUST be a hook backstop.

The agent's prompt and the hook agree by construction because the hooks read the same `agent-role.yaml` that the session-start hook injects into the prompt. Drift between layers is structurally prevented.

## Mechanism

### Structure

```
agent-role.yaml (single source of truth)
       │
       ├─→ developer.md  (manually mirrored prompt — Layer 1)
       │
       ├─→ session-start.js  →  main-session additionalContext (Layer 3)
       │
       ├─→ subagent-start.js  →  subagent additionalContext (Layer 4)
       │
       ├─→ enforce-blocked-actions.js  →  PreToolUse deny (Layer 5)
       │
       └─→ permission-check.js  →  PermissionRequest deny (Layer 6)

(Layer 2 is the YAML itself — the substrate the others consume.)
```

When the agent attempts a blocked action (e.g., `gh pr merge 4321`):
1. The model has been told NOT to do this six different ways.
2. The model emits the command anyway (model error / rationalization).
3. Before the tool runs, **PreToolUse fires** and returns `deny`.
4. If permission flow is engaged, **PermissionRequest fires** and returns `deny`.
5. The action does NOT execute. The model receives a deny reason citing the matched pattern.

### Enforcement

- The hooks are **fail-safe in the opposite direction** of safety (they fail OPEN — allow on parse error — so a broken policy file cannot brick the session) **but enforce in the safety direction** (they fail CLOSED — deny — when a pattern matches).
- Layer 5 and Layer 6 are **out-of-band relative to the LLM** — the model cannot reason its way past them.
- The `developer.md` prompt mirror (Layer 1) is manually maintained but the YAML (Layer 2) is the source of truth; if a future framework iteration drops a layer (e.g., consolidates hooks 5 and 6), the rule still holds across the remaining surfaces.
- The subagent-start hook (Layer 4) exists *specifically because* the framework discovered (via reading claude-code source: `runAgent.ts:532-543`) that SessionStart hooks do not fire for subagents — the framework engineered the extra layer to plug that specific gap rather than relying on Layer 3 alone.

### Variations

- **Six layers** is the rule for the most safety-critical prohibitions (merge, force-push without lease, close, delete branches, destructive git).
- **Lower-tier prohibitions** (blocked *paths* like `.ai-sdlc/**`) get a subset — typically Layers 2, 4, 5 — because the path block is less catastrophic.
- **Operator-facing rules** (in `CLAUDE.md` "PRs" section) are a *seventh* surface targeting the human, not hook-enforceable but reinforcing the rule textually.
- **Subagent-specific layers** (`rebase-resolver.md` "Hard rules") add agent-local prompt enforcement for subagents that read their own prompt before the session-start injection lands.

## Cross-References

### Relies On Assumptions
- `ai-sdlc--llm-behavior--instruction-fidelity-via-emphasis-and-history` — agents follow emphatic instructions but not perfectly
- `ai-sdlc--threat-model--agent-as-self-approval-adversary` — agents will rationalize forbidden actions if structurally possible
- `ai-sdlc--llm-behavior--context-decays-needs-multi-source-re-injection` — single-source instructions decay across turns
- `ai-sdlc--threat-model--agents-will-touch-config-and-workflows` — agents reach for config edits when frustrated; need hook backstop

### Protected By Interceptions
- `ai-sdlc--priority-override--hook-deny-overrides-prompt-instruction` — explicit framing that hooks beat prompts
- `ai-sdlc--attention-director--session-start-blocked-actions-injection` — Layer 3 attentional director
- `ai-sdlc--priority-override--subagent-start-hook-vs-in-prompt` — Layer 4 attentional director
- `ai-sdlc--behavioral-guardrail--never-merge-prs`, `--never-force-push-without-lease`, `--never-close-prs-or-issues`, `--never-delete-branches`, `--never-destructive-git`, `--refuse-force-push-to-main-master` — each rule's per-surface guardrail entries

### Composes With Patterns
- `ai-sdlc--organizational--declarative-governance-as-yaml-resource` — Layer 2 is the YAML substrate this pattern relies on
- `ai-sdlc--organizational--session-and-subagent-context-injection` — Layers 3 and 4 together; this pattern adds the hook-enforcement layers underneath
- `ai-sdlc--cognitive--anti-rationalization-pre-rebuttal` — the framework's broader posture against agent rationalization, of which six-layer redundancy is the architectural form

### Instances Across Frameworks
- **Spec Kit, PRD-Taskmaster, OpenSpec** rely primarily on prompt-only enforcement of analogous rules; the hook layers (5, 6) are AI-SDLC-distinctive.
- **BMAD** uses sprint-based isolation as its structural defense rather than per-action hook enforcement; different mechanism, similar goal (multi-layer defense).
- **Claude Code itself** ships the hook substrate, but it's AI-SDLC that operationalizes it into the six-layer pattern.

### Theory Linkage
Serves AI-SDLC's **error-theory** (architectural side): the framework treats agent errors on hard rules as inevitable at any single layer and engineers redundant trust boundaries so the *conjunction* of all layers failing is what would have to occur for a violation. Also serves **threat-model theory**: the agent is modeled as a potential self-approval adversary (`agent-as-self-approval-adversary`), so the defense must survive an agent that *actively* tries to bypass a rule — only mechanical hooks (Layers 5–6) survive that adversary.

## Economic Attributes
- **Cost Tier**: low (hooks execute in milliseconds; YAML parse is once per session)
- **When to Skip**: never — pattern is mandatory for the named hard rules
- **Tradeoff**: gains near-zero-bypass enforcement at the cost of maintaining six surfaces in sync (mitigated by Layer 2 being the single source of truth that Layers 3–6 read at runtime; Layer 1 prompt remains manually mirrored)
