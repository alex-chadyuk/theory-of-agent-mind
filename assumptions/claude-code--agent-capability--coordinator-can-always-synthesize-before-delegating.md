# Assumption: Coordinator Agent Can Always Synthesize Before Delegating

## Metadata
- **Framework**: Claude Code
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-writing-subagent-prompts.md
- **Lines**: 20-21
- **Quote**:
> **Never delegate understanding.** Don't write "based on your findings, fix the bug" or "based on the research, implement it." Those phrases push synthesis onto the agent instead of doing it yourself. Write prompts that prove you understood: include file paths, line numbers, what specifically to change.

### Supporting Evidence
- **File**: system-prompts/system-prompt-writing-subagent-prompts.md, Lines 12-17
> Brief the agent like a smart colleague who just walked into the room — it hasn't seen this conversation, doesn't know what you've tried, doesn't understand why this task matters.
> - Explain what you're trying to accomplish and why.
> - Describe what you've already learned or ruled out.
> - Give enough context about the surrounding problem that the agent can make judgment calls rather than just following a narrow instruction.

- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md, Lines 60-61
> In the agent prompt:
> - Provide comprehensive background context from Phase 1 exploration including filenames and code path traces

## The Assumption

Claude Code assumes that the coordinator agent always has enough understanding of the task to write a "fully-specified" sub-agent prompt — one that includes exact file paths, line numbers, what specifically to change, and enough context for the sub-agent to make judgment calls. The "never delegate understanding" rule creates a bottleneck: the coordinator must have synthesized all necessary understanding before any delegation can occur. This assumes the coordinator's context window, comprehension, and reasoning are sufficient to absorb all findings and produce a correctly scoped directive.

## Why This Is an Assumption

There are tasks where the coordinator itself cannot fully understand what needs to change without sub-agent exploration results — the understanding can only be synthesized after seeing the exploration outputs. The rule "never delegate understanding" either requires sequential execution (explore first, then synthesize, then delegate implementation) or assumes the coordinator can write a correct directive on the basis of incomplete information. The alternative would be an iterative delegation pattern where sub-agents contribute understanding back to the coordinator incrementally. Claude Code allows sequential exploration before delegation but insists the coordinator do the final synthesis.

## Implications

The rule creates a structural bottleneck in multi-agent pipelines: all understanding must flow through the coordinator before being delegated as a directive. This prevents "telephone game" delegation errors but may cause the coordinator to become a single point of failure for complex tasks. If the coordinator misunderstands the codebase even after exploration, that misunderstanding propagates to every sub-agent as authoritative direction.

## Dependencies and Conflicts

### Depends On
- Coordinator's context window is large enough to hold all exploration findings
- Coordinator can accurately interpret sub-agent exploration results
- Sequential phase structure (explore → synthesize → delegate) is practically achievable

### Conflicts With
- The fork/join model, which assumes forks are cheap and coordinators can parallelize freely
- Tasks with inherently non-decomposable understanding (understanding depends on doing)

### Related Patterns
- Phase 1 (exploration) → Phase 2 (design) sequential ordering in plan mode
- "Brief the agent like a smart colleague" sub-agent prompt writing pattern

### Related Interceptions
- "Terse command-style prompts produce shallow, generic work" warning in subagent prompt guidelines

### Theory Linkage
- Embeds a hierarchical rather than emergent theory of multi-agent coordination
- Coordinator as sole locus of synthesis — sub-agents are execution engines, not thinking partners
