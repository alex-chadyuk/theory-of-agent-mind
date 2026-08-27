# Interception: Memory File Pre-Flight Selection

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Type**: attention-director
- **Target Failure Mode**: Context blindness -- agent proceeding without consulting available persistent context (CLAUDE.md files, session memory, topic memory files) that contains relevant domain knowledge, project conventions, or prior decisions
- **Delivery Mechanism**: structural-constraint (CLAUDE.md auto-discovery at session start) + prompt-text (agent-prompt-determine-which-memory-files-to-attach.md)
- **Date Cataloged**: 2026-04-01

## Source Evidence

- **File**: knowledge-base/frameworks/claude-code.md (framework report)
- **Lines**: 143-146
- **Quote** (from framework report describing the mechanism):
> CLAUDE.md Auto-Discovery | Session init | Session start | Automatically loads project CLAUDE.md files for context. Disabled in minimal mode.

- **File**: knowledge-base/frameworks/claude-code.md (component inventory)
- **Lines**: 94-95
- **Quote** (agent description):
> agent-prompt-determine-which-memory-files-to-attach.md | Memory File Selector | Determines which memory files are relevant to attach to the main agent context.

- **File**: knowledge-base/frameworks/claude-code.md (session reminders section)
- **Lines**: 195-196
- **Quote** (describing the todowrite reminder's invisible-scaffolding pattern):
> TodoWrite reminder is injected mid-session if task tracking would help (but agent must never mention the reminder)

## The Interception

### Trigger
Two trigger points: (1) Session start -- CLAUDE.md files are auto-discovered and loaded without requiring the agent to request them; (2) Before tasks requiring domain context -- a Memory File Selector agent is run to determine which memory files are relevant to attach, preventing the agent from proceeding with stale or absent context.

### Redirect
Forces consultation of available persistent context before proceeding. The CLAUDE.md auto-discovery ensures project conventions, architectural decisions, and user-defined behavioral instructions are always present. The Memory File Selector ensures that topic-specific memory (code patterns, architectural decisions, known errors, open questions) is attached when relevant.

### Mechanism
Two distinct mechanisms: (1) Auto-discovery is structural -- CLAUDE.md loading happens automatically at session start, requiring no agent initiative. This is a framework-level injection, not a prompt instruction. (2) The Memory File Selector is a sub-agent that evaluates which of the available memory files are relevant to the current task before attaching them. This prevents both over-loading (attaching everything) and under-loading (attaching nothing).

## Failure Mode Analysis

### What Goes Wrong Without This
In a project with established conventions, architectural decisions, and known patterns documented in CLAUDE.md and memory files, an agent that starts work without consulting these files will:
1. Violate established conventions (wrong naming, wrong patterns, wrong tooling choices)
2. Re-solve problems that have already been solved and documented
3. Make architectural decisions that conflict with prior decisions recorded in session memory
4. Repeat known errors that are documented in the errors section of session memory

Without auto-discovery, the agent would need to explicitly request CLAUDE.md -- a step it might skip when the task appears straightforward.

### How Common Is This Failure
Context blindness is a fundamental challenge for LLM agents. The framework has invested significantly in context management (37 system reminders, CLAUDE.md auto-discovery, dream consolidation, session memory) precisely because the default behavior (proceed with training + current conversation only) is insufficient for multi-session work on established codebases.

### Model Specificity
The Memory File Selector sub-agent (which uses LLM judgment to select relevant files) implies the selection problem is complex enough that it cannot be solved with a simple rule (e.g., "always attach all files") -- relevance varies by task. This is a meta-cognitive step where the framework uses an LLM to direct another LLM's context loading.

## Layering

### Layer Depth
First-order attention director for context consultation. The two-mechanism design (auto-discovery for CLAUDE.md + selector for memory files) addresses two different failure modes: (1) always-relevant context that should always be present (CLAUDE.md) and (2) selectively relevant context that should only be loaded when applicable (memory files). The CLAUDE.md auto-discovery is more reliable than a selector because it fires unconditionally.

### Related Interceptions
- Dream consolidation (background agent) -- ensures the memory files that the selector evaluates are current and non-redundant
- Context compaction (9-section structured summary) -- preserves session state in a recoverable form across context window limits
- `claude-code--attention-director--todowrite-mid-session-injection` -- same category of scaffolding injection, different content

### Guards Pattern
Guards the agent's access to institutional knowledge. Without this attention director, Claude Code would be a context-amnesiac agent -- capable but unaware of the project's accumulated knowledge.

### Based On Assumption
Persistent memory files, when loaded, reliably improve agent behavior for that task. This assumes: (a) the memory files contain accurate and current information (maintained by dream consolidation), (b) the Memory File Selector correctly identifies relevant files, and (c) the agent uses the loaded context effectively rather than ignoring it.

## Effectiveness

### Evidence of Effectiveness
The auto-discovery mechanism (not requiring agent initiative) is more reliable than a prompt instruction to "check CLAUDE.md." The minimal mode explicitly disables CLAUDE.md auto-discovery as a feature (implying auto-discovery is the normal case), confirming it is structural rather than optional.

### Potential Weaknesses
1. The Memory File Selector's relevance judgment is itself fallible -- it might miss a relevant memory file or include an irrelevant one. The selector adds a judgment step rather than removing the need for judgment.
2. CLAUDE.md auto-discovery is disabled in minimal mode, which means the always-relevant project context is not loaded in programmatic/scripted usage. This is intentional for minimal mode's design goals but creates a context gap.
3. Memory files become stale if the dream consolidation process is infrequent or misses relevant sessions. An agent relying on memory files from a prior session might act on outdated information.

### Comparable Approaches
BMAD has mandatory config and context loading as a pre-flight step. Spec-kit has constitution loading in plan mode. The Claude Code approach is distinctive in its two-layer design: structural auto-discovery (no agent initiative needed) plus selective loading (LLM judgment for relevance). No other analyzed framework uses a separate sub-agent specifically for memory file selection.
