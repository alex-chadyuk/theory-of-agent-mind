# Assumption: Context Rot Is the User's Problem, Not the Framework's

## Metadata
- **Framework**: OpenSpec
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: recommendation
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 162
- **Quote**:
> **Context hygiene**: OpenSpec benefits from a clean context window. Clear your context before starting implementation and maintain good context hygiene throughout your session.

### Supporting Evidence
- **File**: WORKSPACE_REIMPLEMENTATION_START_HERE.md, line 67 — "Capture durable findings in the relevant OpenSpec artifact so future sessions do not depend on chat history." Frames artifacts (not chat) as the persistence boundary.
- **File**: openspec/changes/workspace-reimplementation-roadmap/README.md, line 71 — "Keep decisions that affect later slices in this README or in the relevant proposal so future sessions do not depend on chat history."
- **File**: README.md, line 127 — "AI coding assistants are powerful but unpredictable when requirements live only in chat history." This is OpenSpec's core marketing claim — it explicitly names chat-history reliance as a failure mode.
- **File**: src/core/artifact-graph/instruction-loader.ts, lines 322-368 — `formatChangeStatus` recomputes the artifact graph from filesystem state on *every* CLI call, not from in-context cache. This is the structural complement to "clear your context": the framework re-derives state on demand because it doesn't trust in-context state to survive.
- **Phase 1 framework report**: "Skill body length. Each workflow template is ~2-15 KB; collectively the 11 OPSX skills + the schema instructions weigh roughly 100 KB of prompt material. There is no compaction or progressive loading mechanism — each skill invocation is self-contained."

## The Assumption

OpenSpec assumes context windows degrade ("context rot") and that the framework should not invest in defending against it — instead, the user is expected to clear their context manually before implementation and maintain "good context hygiene throughout your session." There are no in-prompt context-budget calculators (compare Superpowers' planner agent), no automatic compaction, no progressive loading. Each skill invocation is self-contained (~2-15 KB) and the agent is supposed to use the CLI to re-derive state rather than holding it in memory.

## Why This Is an Assumption

This is a behavioral claim that high-quality models deteriorate with context length and that off-loading context-management to the user is the most pragmatic mitigation. A framework that disbelieved this would: (a) bake a context-budget tracker into the CLI (similar to GSD's planner pattern), (b) auto-compact prior conversation between skill invocations, (c) explicitly cap the agent's "memory" to a documented budget. OpenSpec instead pushes the responsibility to humans, treating the workflow's externalization-into-files as sufficient defense.

## Implications

This drives several distinctive choices. (1) **No agent-side progressive loading.** Each skill is delivered as one ~2-15 KB block; there is no skill-fragment that loads more material on demand. The framework expects the agent to discard prior turns and consult the CLI. (2) **Artifact files are the durable memory.** "Capture findings in artifacts so future sessions do not depend on chat history" is not just advice — it is the framework's persistence model. (3) **The CLI is the rehydration channel.** Re-running `openspec status --json` is OpenSpec's "memory" — recomputed on demand from disk state. (4) **No detection of degradation.** Unlike Claude Code's autonomy-floor mechanisms or BMAD's HALT conditions, OpenSpec has no in-flight signal that "this session has gone too long, you should clear context now." (5) **The recommended-model tier (Opus 4.5 / GPT 5.2)** does heavy lifting here — high-tier models degrade more slowly, allowing OpenSpec to offload context management without paying the cost. The two recommendations (model tier + user hygiene) are complementary defenses against the same failure mode.

## Dependencies and Conflicts

### Depends On
- The user knows what "clear context" means in their host harness (a UX literacy assumption).
- The user remembers to do it — there is no scheduled reminder.
- Frontier models tolerate ~100 KB of prompt material per skill plus dependencies plus codebase reads without significant degradation.

### Conflicts With
- Superpowers' explicit context-budget engineering (planner agent, multi-step compaction).
- gsd-planner's "Nyquist Rule" and resource-estimation patterns that bake context awareness into the framework.
- Frameworks that target long-running multi-day agent sessions, where user-managed hygiene is impractical.

### Related Patterns
- Filesystem-as-durable-memory (artifacts persist; chat does not)
- CLI-as-rehydration-channel (recompute state per call)
- Self-contained skill invocations (no progressive loading)

### Related Interceptions
- "Capture durable findings in the relevant OpenSpec artifact so future sessions do not depend on chat history" (WORKSPACE_REIMPLEMENTATION_START_HERE.md:67) — anti-chat-reliance interception.
- The CLI's state-recomputation behavior (instruction-loader.ts) is itself a structural anti-context-rot interception.

### Theory Linkage
- Strongly supports an Error Theory positioned toward `architectural`: context-rot is treated as a real failure mode but a *given* of the architecture, not something to interrupt the agent about.
- Reinforces an Externalization Theory toward `prosthetic-cognition`: the framework's response to context-rot is "store cognition in files, not in the model."
- Connects to a Compliance Theory toward `structure-based` (file-based memory) but stays out of the user's compliance loop entirely (the model recommendation and hygiene note are advisory).
