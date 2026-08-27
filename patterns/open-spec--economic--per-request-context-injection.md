# Pattern: Per-Request Context Injection (50KB Cap, Zero Amortization)

## Metadata
- **Framework**: OpenSpec
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: src/core/project-config.ts
- **Lines**: 26-31, 45, 96-114
- **Quote**:
> // Optional: project context (injected into all artifact instructions)
> // Max size: 50KB (enforced during parsing)
> context: z
>   .string()
>   .optional()
>   .describe('Project context injected into all artifact instructions'),
> ...
> const MAX_CONTEXT_SIZE = 50 * 1024; // 50KB hard limit
> ...
> if (contextSize > MAX_CONTEXT_SIZE) {
>   console.warn(
>     `Context too large (${(contextSize / 1024).toFixed(1)}KB, limit: ${MAX_CONTEXT_SIZE / 1024}KB)`
>   );
>   console.warn(`Ignoring context field`);
> }

### Additional Occurrences
- **`OpenSpec/src/core/artifact-graph/instruction-loader.ts:202-208`**: documents the injection order — "1. `<context>` - Project context from config (if present); 2. `<rules>` - Artifact-specific rules from config (if present); 3. `<template>` - Schema's template content".
- **`OpenSpec/src/core/artifact-graph/instruction-loader.ts:233-264`**: implementation — `readProjectConfig` is called *every time* `generateInstructions` runs (i.e., every artifact creation request). No memoization across requests.
- **`OpenSpec/src/core/project-config.ts:53-61`** (Performance note): "Config is read 1-2 times per command (schema resolution + instruction loading), adding ~1-3ms total overhead. Caching would add complexity (mtime checks, invalidation logic) for negligible benefit."
- **`OpenSpec/openspec/config.yaml`**: real-world example — context is ~700 bytes (well under cap) and rules add another ~700 bytes per artifact. The 50KB cap leaves substantial room (≈70× the dogfood project's actual usage).
- **`OpenSpec/docs/migration-guide.md`**: contrasts with the legacy `openspec/project.md`: "The new config.yaml context is **actively injected into every OpenSpec planning request**" — a deliberate move from passive context-files-the-agent-might-read to active per-request injection.

## Pattern Description

OpenSpec's primary context delivery mechanism injects the project's `openspec/config.yaml` `context:` field (capped at 50KB) into **every** artifact creation request, wrapped in `<context>...</context>` XML tags. There is **no caching, no compaction, no progressive loading, no session-start prefetch**. Every call to `generateInstructions` re-reads the config from disk and re-emits the full context block to the agent.

For each artifact creation step in a workflow (e.g., `propose` creates ≥3 artifacts; `ff-change` creates as many as `applyRequires` defines), the agent receives the full ~50KB context budget on top of the schema instruction (~1-3KB), the per-artifact `<rules>` block (~500B-2KB), and the template (~500B-2KB). At the cap, that's roughly 50-60KB per artifact instruction, repeated for every artifact in the change.

The CLI doesn't pay this cost (the JSON response is small), but the **agent's input tokens** scale with `context_size × number_of_artifacts × number_of_changes_per_session`. With a 5-artifact change, full-cap context is **~250KB of repeated text** per propose run — borne entirely by the agent's input bandwidth.

## Underlying Theory

OpenSpec's choice to make context injection per-request (not session-start, not amortized, not summarized) reflects three beliefs:

1. **Filesystem state is the only reliable session state.** OpenSpec has no session hooks, no persistent agent memory, no cached prompt fragments — the agent might be a fresh chat, a resumed session, a different host platform tomorrow. Injecting context at the *artifact request* level guarantees it's present regardless of what came before. The cost of repetition is the price of statelessness.

2. **Context drift is more expensive than context tokens.** The migration guide explicitly contrasts the legacy passive-file approach with active injection: passive context "the agent might read" leaves a real failure surface (agent forgets to read it, drifts mid-session, or loses it on context compaction). Active per-request injection makes context drift architecturally impossible at the artifact-creation step.

3. **The host agent is responsible for cost optimization.** OpenSpec's economic stance assumes the host (Claude Code, Cursor, etc.) handles its own caching, prompt-prefix sharing, and context-window management. The framework treats the agent as a black box that accepts text input and produces text output; whatever the host does to amortize repeated content is opaque (and credited) to the host.

The 50KB cap is the framework's only acknowledgment of the cost: it caps the per-call upper bound but does not amortize it.

## Mechanism

### Structure
```
For each artifact creation request:
  1. CLI: openspec instructions <artifact-id> --change "<name>" --json
  2. CLI internally: readProjectConfig(projectRoot)        # ~1.6ms at 50KB
  3. CLI internally: validate context size <= 50KB
  4. CLI internally: package as { context, rules, template, instruction, ... }
  5. CLI emits JSON response
  6. Agent (in skill): parse JSON, treat as <context>/<rules>/<template> for the LLM
  7. LLM input includes the full 50KB context AGAIN (no client-side caching guaranteed)

Repeat 1-7 for each ready artifact in the change.
```

### Enforcement
- The cap (`MAX_CONTEXT_SIZE = 50 * 1024`) is enforced at parse time, not at use time. Oversized context is silently dropped with a stderr warning, not truncated.
- The "do NOT copy `<context>`/`<rules>`/`<project_context>` blocks into the artifact" interception (`propose.ts:102-104`, `continue-change.ts`, `apply-change.ts`) is the framework's anti-mirror guardrail — it knows agents tend to reflect injected context into outputs and explicitly forbids it.

### Variations
- The injection order is fixed: context → rules → template (`instruction-loader.ts:204-208`).
- The injection is **per-artifact**, not per-skill — a skill that creates 3 artifacts pays the context tax 3 times.
- `apply-change.ts` (the implementation skill) does NOT inject the artifact-creation context; it instead reads the `contextFiles` map (which is short — a list of file paths, not the file contents). Implementation work doesn't pay the per-request injection cost; only artifact *creation* does.

## Cross-References

### Relies On Assumptions
- That the host platform (Claude Code, Cursor, etc.) provides good prompt-prefix caching, so repeated context is amortized at the inference layer the framework doesn't control
- That a 50KB upper bound is "enough rope, not too much" — large enough for tech-stack + product-language + cross-platform rules, small enough to not blow the context window
- That filesystem-state-of-the-config is the right ground truth — config edits take effect immediately, no cache to invalidate

### Protected By Interceptions
- "context and rules are constraints for YOU, not content for the file. Do NOT copy `<context>`, `<rules>`, `<project_context>` blocks into the artifact" (`propose.ts:102-104`, repeated across `continue-change.ts`, `apply-change.ts`) — anti-mirror interception that prevents the LLM from echoing injected context into the output, which would compound the cost via output tokens too.

### Composes With Patterns
- `open-spec--economic--cli-json-orchestration-overhead` (each per-request injection requires its own CLI call; the two costs compound)
- `open-spec--economic--uniform-high-tier-model-recommendation` (top-tier models have larger context windows that absorb the per-request cost more comfortably)
- `open-spec--cognitive--cli-mediated-ground-truth` (per-request injection is the implementation of "CLI is the source of truth, re-fetch every time")

### Instances Across Frameworks
- **Spec Kit**: ships templates that the *user* fills in once and reuses; constitution.md is a static file the agent reads on-demand. Per-request injection is **not** Spec Kit's pattern — it's session-loaded.
- **Claude Code** (CLAUDE.md auto-discovery): ambient context is loaded once at session start. Claude Code's "invisible scaffolding" injects ≈37 system reminders mid-session but those are narrow, not full project context. Closer to amortized model.
- **BMAD** (`<frozen-after-approval>` blocks): once approved, the spec is frozen and re-loaded on demand by the agent — frozen-then-fetched rather than injected-every-call.
- **Get-Shit-Done**: uses front-loaded planning context; planner agent receives heavy upfront load, executor agents get lean context.

OpenSpec is **the only analyzed framework** that injects the full project context block on every artifact-creation request. This is the most extreme position on the per-call-cost-vs-amortization spectrum.

### Theory Linkage
Operationalizes the `externalization-theory` extreme: cognition-in-CLI-output rather than cognition-in-session-state. The CLI is the *only* persistent computational substrate; everything else (agent memory, session state, cached prompts) is treated as unreliable and re-derived from disk on every call.

## Economic Attributes
- **Cost Tier**: high (per-call) — at full 50KB cap with a 5-artifact change, this is ~250KB of repeated input text per propose run, plus ~1.6ms of CLI overhead per read. Low (per-call) when context is small (the dogfood OpenSpec/openspec/config.yaml is ≈700 bytes).
- **When to Skip**: Cannot be skipped at the workflow level — the `<context>` injection is automatic for every artifact creation request that touches a config-bearing project. Users skip it by leaving `context:` empty in `openspec/config.yaml`. Implementation work (`apply-change`) bypasses this cost naturally — only artifact-creation skills pay it.
- **Tradeoff**: Gains zero session-state burden (no cache invalidation, no stale-context bugs, no session-start hook required), guaranteed context presence at every artifact creation step (the agent literally cannot forget the project's tech stack mid-flow), and immediate config-edit reflection (no rebuild required when rules change). Sacrifices per-request token efficiency — scales as `O(context_size × artifacts_per_change × changes_per_session)` rather than `O(context_size)` — and outsources amortization entirely to the host platform's prompt-cache layer (which the framework cannot inspect or rely on).
