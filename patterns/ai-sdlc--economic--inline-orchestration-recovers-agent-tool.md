# Pattern: Inline Orchestration in Slash Command Body — Pay Prompt Length to Recover the Agent Tool

## Metadata
- **Framework**: AI-SDLC
- **Domain**: economic
- **Pattern Type**: automation-boundary
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/commands/execute.md`
- **Lines**: 17-27
- **Quote**:
> Execute backlog task `$ARGUMENTS` end-to-end. The Step 0-15 pipeline below runs inline in the main Claude Code session — worktree creation, developer subagent fan-out, 3 parallel reviewer subagents, attestation signing, PR open.
>
> ## Why this lives in the slash command body (not a subagent)
>
> The Step 0-13 pipeline used to live here, then briefly moved to an `execute-orchestrator` subagent (AISDLC-82) for a cleaner parallel-runs design, then moved back here (AISDLC-98) once it became clear the harness blocks the orchestrator pattern. Rationale:
>
> - **Plugin subagents cannot use the `Agent` tool.** Empirical proof: the parallel-execution test for AISDLC-69.2 returned `"No such tool available: Agent. Agent is not available inside subagents."` regardless of frontmatter declarations. Claude Code filters `Agent` out of every plugin subagent's tool grant one level deep — the allowlist form `Agent(developer, ...)` is silently dropped just the same.
> - **The slash command body runs in the main Claude Code session**, which DOES have the `Agent` tool. So the body can spawn `developer` and the three reviewers (`code-reviewer`, `test-reviewer`, `security-reviewer`) directly without an orchestrator middleman.
> - **Parallelism is per-Claude-Code-session**, not per-orchestrator-subagent. Run `/loop /ai-sdlc execute <task-id>` (or just invoke the slash command repeatedly) to fan out N pipelines — each invocation gets its own session-scoped pipeline run with its own worktree and per-worktree `.active-task` sentinel (AISDLC-81).

### Additional Occurrences

**Framework report notes section**: "Plugin Subagents cannot use the Agent tool is enforced server-side — it's an observed Claude Code platform constraint (AISDLC-69.2 test). The framework worked around it by moving orchestration logic into the `execute.md` slash command body running in the main session."

**`CLAUDE.md`** — Parallel runs section:
> Plugin subagents cannot use the `Agent` tool (Claude Code filters it one level deep — verified via AISDLC-69.2 test). The pipeline therefore lives inline in the slash command body, not in a subagent middleman (AISDLC-82 reverted by AISDLC-98).

**`execute.md` length** — the slash command body is ≥1000 lines (per framework report); each `/ai-sdlc execute` invocation loads that full prompt into the main session's context window.

## Pattern Description

AI-SDLC's `/ai-sdlc execute` slash command runs the entire Step 0-15 pipeline **inline in the main Claude Code session** rather than delegating to an orchestrator subagent. The architectural choice is forced by an empirically-observed Claude Code platform constraint: plugin subagents cannot use the `Agent` tool — the harness silently filters the tool grant one level deep, so even agents that explicitly declare `Agent(developer, code-reviewer, ...)` in their frontmatter find the tool unavailable at runtime.

The history is documented: the pipeline originally lived in the slash command body, was briefly moved to an `execute-orchestrator` subagent in AISDLC-82 (for a cleaner parallel-runs design), then moved back to the slash command body in AISDLC-98 once AISDLC-69.2's empirical test confirmed the platform constraint. The cost being paid is *prompt length*: the slash command body is ≥1000 lines and is loaded into the main session's context window on every invocation. The benefit being gained is *orchestration capability*: the main session can spawn `developer`, `code-reviewer`, `test-reviewer`, and `security-reviewer` agents directly via the `Agent` tool, which is the only execution surface that the platform allows.

## Underlying Theory

The framework's design instinct: orchestration logic *should* live in a clean middleman subagent (with its own tool grant, its own context, its own boundaries). The platform's behaviour: forces orchestration to be inline in the main session. The framework chose to accept the platform's constraint and pay the cost (prompt length) rather than fight it (by, e.g., trying to invoke the `Agent` tool from subagents and detecting the silent failure mode at runtime).

The cost being spent: ≥1000 lines of prompt loaded into the main session on every `/ai-sdlc execute` invocation. This is a real cost — context-window space the main session can't use for other reasoning, plus the prompt-attention cost of having so much text immediately visible to the LLM.

The cost being saved: the orchestration subagent abstraction the framework would have liked to ship. Without inline orchestration, the framework has no execution surface at all — the platform's filter would have killed AISDLC-82 with no workaround.

The risk being taken: prompt length may degrade the main session's reasoning quality on the orchestration steps themselves (long prompts have known "lost-in-the-middle" issues). The framework hedges by structuring the prompt with clear step markers, by isolating the bulk of the work in subagent calls (which run in their own fresh context), and by documenting the architectural choice prominently so operators understand why the slash command is so long.

## Mechanism

### Structure
1. Operator invokes `/ai-sdlc execute <task-id>` in the main Claude Code session
2. The ≥1000-line slash command body loads into the main session's context window
3. The main session has the `Agent` tool available (because it's the main session, not a subagent)
4. Main session executes Steps 0-3 inline (worktree setup, branch compute, status flip)
5. Main session spawns `developer` via `Agent(developer)` — developer runs in *its own* subagent context with its own tool grant; returns a JSON envelope
6. Main session parses the envelope (Step 6), builds review prompts (Step 7), spawns `code-reviewer`, `test-reviewer`, `security-reviewer` *in parallel* via `Agent(...)`
7. Main session aggregates verdicts (Step 8), iterates if needed (Step 9), signs attestation (Step 10), pushes + opens PR (Step 11), cleans up (Step 13)

### Enforcement
- The `allowed-tools` frontmatter declares `Agent(developer, code-reviewer, test-reviewer, security-reviewer)` — this works because the slash command body runs in the main session
- A parallel attempt (`execute-orchestrator` subagent in AISDLC-82) was tried and reverted (AISDLC-98) once the platform constraint was empirically confirmed
- The slash command body is marked `model: inherit` to preserve the main session's model

### Variations
- **`orchestrator-tick.md`** — autonomous-orchestrator counterpart that adds a self-rewake via ScheduleWakeup but uses the same inline-in-slash-command pattern
- **Tier 2 dispatch** (`pnpm dogfood watch`) — uses the `executePipeline()` library via `SubagentSpawner` injection, bypassing the slash command body entirely (and the Agent tool's filtering, since the spawner is its own dispatch mechanism)
- **Parallelism** is per-Claude-Code-session, not per-subagent — `/loop /ai-sdlc execute <task-id>` fans out N pipelines, each in its own session

## Cross-References

### Relies On Assumptions
- Claude Code's plugin-subagent filtering of the `Agent` tool is stable and server-side (the framework verified this empirically and treats it as a fixed constraint)
- The main session's context window is large enough to hold the slash command body without degrading reasoning quality on the orchestration steps
- Subagent calls produce well-scoped output that the main session can reason about without re-reading their full execution context

### Protected By Interceptions
- The slash command body documents the constraint prominently so operators don't try to refactor it back into a subagent
- The AISDLC-69.2 test exists as institutional memory of the platform behaviour
- `validateAgentOutput()` schema-validates the developer subagent's return envelope so the main session has a clean parse boundary

### Composes With Patterns
- `ai-sdlc--economic--subscription-vs-api-key-billing-routing` (the slash command body is the Tier 1 subscription path; the constraint forces this architecture)
- `ai-sdlc--economic--three-parallel-reviewers-paid-rigor` (parallel reviewer dispatch is the load-bearing reason to keep the orchestration in a context that can call `Agent`)

### Instances Across Frameworks
- **Most frameworks** in KB don't face this constraint because they don't have a subagent-vs-main-session distinction at all (they're prompt-only frameworks like Spec Kit, Superpowers).
- **Claude Code (Anthropic's own)**: the platform that imposes the constraint.
- AI-SDLC is the only framework analysed that has documented this specific platform constraint and the architectural choice it forces.

### Theory Linkage
This pattern is a forced position on AI-SDLC's **autonomy-theory** spectrum: the framework would *prefer* a cleaner middleman-subagent orchestrator (which would be a graduated-autonomy delegation), but the platform constraint forces inline-in-main-session (which is more like constant-oversight, since the main session sees every step). The framework's choice to pay prompt-length cost to recover the Agent tool is the closest the platform allows to the original design intent.

## Economic Attributes
- **Cost Tier**: high (≥1000 lines of prompt loaded into the main session per invocation; this is a real context-window cost)
- **When to Skip**: Cannot skip — the architecture is forced by the platform. Tier 2 dispatch (via `executePipeline()`) bypasses this by using the `SubagentSpawner` interface, which doesn't depend on the in-session `Agent` tool.
- **Tradeoff**: Gained — orchestration capability (Agent tool access); per-session parallelism via `/loop`; the developer + 3 reviewer subagents can be spawned cleanly with their own fresh contexts. Sacrificed — main session's context window; the original AISDLC-82 design (orchestrator subagent middleman) was reverted; the slash command body is now ≥1000 lines and hard to refactor. Risked — long-prompt degradation on the orchestration steps themselves; the framework hedges with clear step markers and by pushing the bulk of work into subagent calls.

## Notable

This is an *unusual* economic position relative to peer frameworks: AI-SDLC is paying a known cost (prompt length, harder maintenance, less clean separation of concerns) to recover a specific platform capability (the `Agent` tool) that is otherwise unavailable. The framework's willingness to document the platform constraint, the design history (AISDLC-69.2 → AISDLC-82 → AISDLC-98), and the architectural choice prominently in CLAUDE.md is itself the cost-quality choice: explicit institutional memory prevents future maintainers from re-attempting the cleaner-but-unavailable design.
