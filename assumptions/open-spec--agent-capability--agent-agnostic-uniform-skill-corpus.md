# Assumption: One Prompt Corpus Works Across 27 Different Host Agents

## Metadata
- **Framework**: OpenSpec
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: hard-requirement
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/templates/workflows/propose.ts
- **Lines**: 9-15
- **Quote**:
> export function getOpsxProposeSkillTemplate(): SkillTemplate {
>   return {
>     name: 'openspec-propose',
>     description: 'Propose a new change with all artifacts generated in one step. Use when the user wants to quickly describe what they want to build and get a complete proposal with design, specs, and tasks ready for implementation.',
>     instructions: `Propose a new change - create the change and generate all artifacts in one step.

### Supporting Evidence
- **File**: src/core/profiles.ts, lines 14, 19-31 — `CORE_WORKFLOWS` and `ALL_WORKFLOWS` are flat lists of workflow IDs without any per-tool customization or capability flags. Every workflow ships uniformly to every adapter.
- **File**: src/core/templates/workflows/explore.ts, lines 9-294 vs 296-468 — the SkillTemplate body and the CommandTemplate body are nearly identical (~95% the same prose) — *one* prose corpus, two surface forms.
- **File**: src/core/command-generation/adapters/ — 27 per-tool adapter files (claude.ts, cursor.ts, codex.ts, gemini.ts, github-copilot.ts, etc.). Each adapter only re-formats output paths and frontmatter; none modifies skill instructions or command content.
- **File**: src/core/shared/skill-generation.ts (per Phase 1 framework report) — `getSkillTemplates / generateSkillContent` produces the SKILL.md from the same `instructions` string regardless of target tool.
- **File**: README.md, lines 130-132 — "Use your tools — works with 20+ AI assistants via slash commands" — agent-agnosticism is a marketing claim, not just an internal property.

## The Assumption

OpenSpec assumes the same prompt corpus (the 11 workflow templates plus the schema-level `instruction:` fields plus project `<context>`/`<rules>`) will produce equivalent behavior across 27 different agents (Claude Code, Cursor, Codex, Gemini CLI, GitHub Copilot, Amazon Q, Auggie, Cline, Continue, etc.). There is no per-tool prompt branching, no per-model prompt tuning, no capability flag that says "skip TodoWrite mention if host doesn't have TodoWrite". The adapters only re-format output paths and frontmatter; the instructional substance is uniform.

## Why This Is an Assumption

This is a strong claim that LLM compliance is portable across model families and host harnesses. Different host agents expose different tools (Claude Code has `Task`, `TodoWrite`, `AskUserQuestion`; Codex has different surface; some tools have no first-class subagent), different default reasoning modes, different system-prompt scaffolding, different context window budgets. A framework that disbelieved this assumption would either: (a) generate per-tool prompts that name only the tools that host exposes (e.g., omit `Task` for codex), (b) maintain per-model prompt variants, or (c) provide a CLI-side capability negotiation. OpenSpec's bet is that the prompt is generic enough — and the JSON contract structural enough — that all 27 hosts will behave acceptably with one corpus.

## Implications

Several distinctive consequences. (1) **Tool-name leakage.** Workflow prompts mention concrete tool names like `AskUserQuestion`, `TodoWrite`, `Task` (e.g., propose.ts:30, 53, archive-change.ts:67) that are Claude-Code-flavored vocabulary; agents that don't have these tools must improvise. (2) **Lowest-common-denominator complexity.** OpenSpec's most reasoning-heavy paths (bulk-archive conflict resolution, intelligent merge) implicitly depend on Opus-4.5/GPT-5.2 capability — the README compensates for the agent-agnostic claim with a model-tier recommendation. (3) **Skill-only vs skill-plus-command tools.** Three tools (Forge Code, Kimi CLI, Trae) get only skills, not slash commands; the prompts assume both invocation surfaces work equivalently, which they do not. (4) **Update-time uniformity.** When OpenSpec ships a new workflow, every supported tool gets it simultaneously, regardless of whether that tool's typical user base benefits.

## Dependencies and Conflicts

### Depends On
- LLM instruction-following is portable enough that one prose works across model families.
- Host agents will gracefully degrade when prompts mention tools they don't have (e.g., interpret "use AskUserQuestion" as "ask the user").
- The recommended high-reasoning model tier (Opus 4.5 / GPT 5.2) papers over per-host quirks.

### Conflicts With
- BMAD's per-persona / per-skill tuning (each agent has a distinct system prompt).
- Claude Code's first-party model awareness (its system prompts reference Anthropic-specific behaviors).
- The existence of model-specific failure modes documented in academic LLM-behavior literature (e.g., specific instruction-following gaps unique to GPT vs Claude).

### Related Patterns
- One-corpus-many-hosts pattern (analogous to spec-kit's agent-agnostic stance, but with even broader host coverage)
- Per-tool format adapter pattern (`adapters/*.ts` only handles paths and frontmatter)
- Tool-name namedropping in prompts (Task / TodoWrite / AskUserQuestion)

### Related Interceptions
- The README's model recommendation ("OpenSpec works best with high-reasoning models. We recommend Opus 4.5 and GPT 5.2") functions as a soft interception that hides the host-uniformity assumption behind model-tier selection.

### Theory Linkage
- Connects to a Compliance Theory positioned `structure-based`: the framework relies on structural artifacts (CLI JSON, markdown grammar) more than on host-tuned persuasion, so one prompt can travel.
- Tension with an Externalization Theory: per-host capability differences should externalize into per-host prompt variants, but OpenSpec deliberately resists this — accepting host-level variability in exchange for maintenance simplicity.
