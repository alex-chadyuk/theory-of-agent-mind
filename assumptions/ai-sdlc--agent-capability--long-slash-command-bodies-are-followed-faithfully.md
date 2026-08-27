# Assumption: Agents Can Faithfully Execute 1000+ Line Step Procedures

## Metadata
- **Framework**: AI-SDLC
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `ai-sdlc-plugin/commands/execute.md`
- **Lines**: 1-200 (full file is 1107 lines per `wc -l`)
- **Quote** (frontmatter and intro):
> Execute backlog task `$ARGUMENTS` end-to-end. The Step 0-15 pipeline below runs inline in the main Claude Code session — worktree creation, developer subagent fan-out, 3 parallel reviewer subagents, attestation signing, PR open.

### Supporting Evidence
- File contains 16 named steps (Step 0 through Step 13, plus Step 0.5 and Step 1.5), each with embedded bash, conditional logic, error-handling guidance, and provenance references.
- The framework report describes execute.md as "the single largest prescriptive artifact in the framework" with content including hard rules, path-resolution conventions (CLAUDE_PLUGIN_DIR vs dogfood), AISDLC-218 1-CI-per-PR fix rationale, and AISDLC-69.2 / AISDLC-82 / AISDLC-98 history.
- The CLAUDE.md "Why this lives in the slash command body" section refers to this body running "inline in the main Claude Code session."

## The Assumption

AI-SDLC assumes the main Claude Code session, when handed a ≥1000-line slash-command body, will execute its Step 0-15 procedure faithfully — including conditional logic, embedded bash snippets, path-resolution conventions, and provenance reasoning ("AISDLC-218 — 1 CI run per PR") — without losing track of which step it is on, skipping load-bearing details, or improvising under pressure. The framework's primary orchestration surface IS this command body, so the assumption is load-bearing.

## Why This Is an Assumption

Alternative architectures: (a) compile the slash-command body into a deterministic TypeScript pipeline that the LLM doesn't drive (this is what `pipeline-cli/src/steps/00-sweep.ts` … `13-cleanup.ts` does as a Tier-2 path); (b) decompose the body into smaller slash-commands; (c) accept that the LLM will drop steps and add validation after each one. AI-SDLC instead chose to keep the orchestration logic in human-readable Markdown that the LLM follows step-by-step. This is the framework's bet that long-form, step-numbered, provenance-annotated procedural prose is reliably executable by Claude Code in its main session — a bet not all frameworks make. PRD-Taskmaster's `embedded-script-stub-divergence` (intentional capability gap between framework-as-shipped and framework-as-self-applied) implicitly takes the opposite view.

## Implications

- The execute.md file is the single most-load-bearing artifact in the framework: a regression here cascades to every dispatched task.
- The framework pays for this assumption with extensive *provenance comments* (every conditional has its AISDLC-N rationale inline) — an attempt to anchor the agent's compliance via causal explanation rather than emphasis alone.
- A Tier-2 path (`executePipeline()` in `pipeline-cli`) exists as a hedge — the same Step 0-13 logic lives in TypeScript for API-key callers who want determinism. Tier-1 (the slash command) accepts the long-prose risk in exchange for keeping execution in the main session.
- The `Hard rules (NEVER violate)` block is duplicated at the top of execute.md (~7 rules), and also at the top of `developer.md`, also injected by `subagent-start.js` — three independent sources of truth for the same rules. This pattern signals the framework expects long-context drift and uses re-injection to combat it.

## Dependencies and Conflicts

### Depends On
- The main Claude Code session having enough context budget to load the full 1100-line body and continue using tools downstream.
- `ai-sdlc--llm-behavior--provenance-comments-improve-compliance` — the assumption that "AISDLC-N: …" annotations measurably improve adherence.

### Conflicts With
- `claude-code--llm-behavior--context-window-is-a-managed-resource` — a 1100-line prompt + reviewer outputs + tool results pushes against the context budget.
- `bmad--llm-behavior--context-rot-degrades-implementation` — the explicit BMAD assumption that long contexts degrade implementation quality.

### Related Patterns
- Step-numbered procedural prose (Step 0, Step 0.5, Step 1, …) as the canonical orchestration form.
- Provenance-annotated conditionals ("AISDLC-218 — 1 CI run per PR. Prior to this change…").

### Related Interceptions
- Verbatim "Hard rules (NEVER violate)" block at the head of the body (duplicated across multiple surfaces).
- The PreToolUse hook is the structural backstop for when the LLM does drift past a rule.

### Theory Linkage
Linked to the **externalization theory**: the framework externalises its orchestration logic into a human-readable file that the LLM follows step-by-step, rather than holding it in the LLM's procedural memory or training. Linked to the **compliance theory**: the framework chooses persuasion (provenance log, CAPS) over structural constraint (compiled pipeline) for the Tier-1 path, betting that a careful long prompt is enough.
