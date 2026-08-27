# Theory: The Context Window Is Unreliable Infrastructure, So Cognition Must Be Distributed Across External Artifacts

## Metadata
- **Framework**: Claude Code
- **Theory Type**: externalization-theory
- **Spectrum Position**: strongly prosthetic-cognition — five distinct external cognitive structures (Dream topic files, session memory, plan files, TodoWrite lists, compaction summaries) each designed to substitute for a specific type of context-window limitation
- **Date Extracted**: 2026-04-01

## The Theory

Claude Code treats the LLM context window not as the agent's cognitive home but as unreliable infrastructure that degrades, gets compacted, doesn't persist across sessions, and fills with noise from intermediate tool calls. Because the context window is unreliable, every cognitive function that depends on stable, persistent, or large-scale information must be externalized into structures that are more reliable than the context window itself. The framework has built five distinct external cognitive structures, each targeting a specific context-window limitation: session memory files (summary.md) compensate for the fact that context doesn't persist across sessions; Dream-consolidated topic files compensate for the fact that sessions accumulate knowledge that would be lost without post-session processing; plan files compensate for the fact that implementation planning cannot survive an active context boundary; TodoWrite lifecycle tracking compensates for the fact that multi-step task state drifts when held only in context; compaction summaries compensate for the fact that context windows fill up and must be truncated. The external structures are not supplemental tools — they are the primary cognitive substrate for functions that the context window cannot reliably provide. The agent reads and writes these structures as extensions of its working memory, not as outputs or inputs. The insight that makes this architecture distinctive: Claude Code's prosthetic cognition design exists precisely because the framework treats the context window as less reliable than files on disk.

## Spectrum Positioning

### The Spectrum
`cognition-in-context` ←——————→ `prosthetic-cognition`

Cognition-in-context: the agent's reasoning happens entirely within the active context window. Tool results, file reads, and conversation history provide all the cognitive input needed.

Prosthetic-cognition: the framework builds external cognitive structures that the agent reads and writes as an extension of working memory. The agent's cognition is distributed across external artifacts, not centralized in the context window.

### This Framework's Position

Claude Code is strongly prosthetic-cognition — perhaps the clearest example of this architecture among analyzed frameworks. The prosthetic infrastructure is extensive (five distinct external cognitive structures), each serving a different cognitive function, and each explicitly designed to compensate for a specific limitation of the context window.

**Structure 1 — Session memory files (summary.md)**: Updated during the session by the Session Memory Updater agent. Contains key decisions, errors, and open questions. This compensates for the cross-session persistence failure of the context window: when a session ends, the context window is destroyed, and the next session begins without access to the prior session's cognitive state. The session memory file is the externalized state that bridges this gap.

**Structure 2 — Dream-consolidated topic files**: Produced post-session by the Dream Memory Consolidation agent from session logs and transcripts. Organized by domain (architectural patterns, code conventions, open questions). This compensates for two context-window limitations simultaneously: the cross-session loss problem (topic files survive session boundaries) and the context-space problem (the knowledge base can grow unboundedly in topic files without filling the active context window — only relevant files are injected at session start via the Memory File Selector).

**Structure 3 — Plan files**: The single writable artifact during plan mode. Updated incrementally by the coordinator throughout the 5-phase planning workflow. This compensates for the planning-context reliability failure: a plan held only in context is vulnerable to context drift, compaction, or sub-agent delegation that doesn't transfer the plan fidelity. The plan file is the externalized representation of the planning state that is robust to context-window operations.

**Structure 4 — TodoWrite lifecycle lists**: Pre-registered task lists created before work begins, with states (pending, in_progress, completed) updated in real-time. The completion honesty rule (only mark completed when FULLY done, tests passing, no unresolved errors) makes the TodoList a live status indicator rather than a retrospective record. This compensates for context drift in multi-step tasks: without external tracking, an agent pursuing step 3 may not return to complete step 2, or may mark tasks complete optimistically without fully validating them.

**Structure 5 — Compaction summaries**: Generated by the 9-section structured Conversation Summarization agent when the context window approaches its limit. Preserves technical details, file paths, code snippets, user feedback, and pending tasks. This compensates for the context window's fundamental size constraint: when the window fills, the structured summary allows work to continue from a reconstructed cognitive state rather than starting fresh.

**The Memory File Selector as prosthetic router**: The Memory File Selector agent (which determines which memory files to inject at session start) is a meta-level prosthetic: it is an agent whose function is to manage the interface between the external cognitive structures and the active context window. It prevents context bloat from over-injection while ensuring relevant structures are available. The prosthetic infrastructure is complex enough to require its own management agent.

**Invisible scaffolding as low-bandwidth prosthetic**: The 37 event-triggered system reminders are a lightweight prosthetic layer: small, targeted cognitive injections fired in response to specific state changes rather than loaded wholesale at session start. The "never mention this reminder to the user" instruction makes the prosthetic invisible — the user experiences smarter agent behavior without seeing the scaffolding that produces it.

### What the Opposite Would Look Like

A pure **cognition-in-context** framework would treat the context window as the only cognitive substrate and design the agent to work within its constraints. Task state would be held in the conversation. Planning would happen within a single session with no external plan file. There would be no Dream agent, no session memory, no compaction summaries — or if there were compaction, it would be unstructured (just "summarize what happened") rather than the 9-section format designed to preserve specific types of information. Cross-session continuity would rely on the user re-providing context.

## Evidence

### Assumptions Explained

- **`claude-code--llm-behavior--context-window-is-a-managed-resource`** — This is the founding premise of the externalization theory. The context window is "a scarce, performance-critical resource that degrades quality when full and requires active management." The externalization architecture is Claude Code's response to this premise: if the context window is unreliable, build structures that don't depend on it for persistence, accuracy, or capacity.

- **`claude-code--agent-capability--memory-consolidation-extracts-correct-signal`** — The Dream consolidation mechanism only provides value if it extracts useful signal. If topic files accumulated noise rather than knowledge, the prosthetic-cognition architecture would introduce false beliefs into future sessions. The assumption is the quality prerequisite for the external cognitive structures to function as reliable prosthetic extensions rather than unreliable supplements.

- **`claude-code--development-workflow--claudemd-encodes-reliable-project-context`** — CLAUDE.md is the project-level prosthetic: externalized project conventions, architecture notes, and instructions that are injected at session start. If CLAUDE.md were unreliable (stale, inaccurate), session-start context injection would introduce bad priors. The assumption is required for the lowest-level prosthetic to function correctly.

- **`claude-code--user-interaction--todowrite-reminder-must-be-invisible-to-user`** — The TodoWrite scaffolding is invisible infrastructure: the agent is reminded to use it, uses it, and the user experiences better task tracking — without ever seeing the management layer. This assumption is specific to the invisible scaffolding design: the prosthetic value of task tracking is delivered transparently, not as an explicit system the user must interface with.

### Patterns Explained

- **`claude-code--organizational--dream-memory-consolidation`** — The most sophisticated prosthetic-cognition mechanism in the framework. The 4-phase protocol (orient, gather signal, consolidate, prune) is explicitly designed to prevent the three failure modes of persistent memory systems: bloat (index size limits), contradiction (delete contradicted facts), and duplication (orient before creating). The Dream naming ("a reflective pass over your memory files") acknowledges the analogy to sleep consolidation: the external knowledge base is maintained by a process that runs outside active task execution, analogous to how the human brain consolidates memories during sleep.

- **`claude-code--organizational--artifact-cascade-in-planning`** — The plan file artifact cascade (Explore findings → plan file → worker prompts, verbatim copy) is a prosthetic fidelity mechanism. The "copied verbatim" requirement prevents information degradation across the cascade: each hop in the artifact chain copies rather than paraphrases, preserving cognitive content with zero loss. The plan file is not just an output — it is the shared cognitive state that enables the coordinator-to-worker knowledge transfer across context boundaries.

- **`claude-code--organizational--session-context-injection`** — The three-tier context injection system is the prosthetic-cognition architecture's access layer. External cognitive structures (CLAUDE.md, memory topic files, system reminders) are injected into the active context at the right moments (session-start, mid-session events, cross-session memory). The Memory File Selector is the intelligent router that prevents injection from overwhelming the context window.

- **`claude-code--behavioral--todowrite-lifecycle`** — The TodoWrite pattern with its real-time state updates (mark in_progress before starting, mark completed only when FULLY done) is a prosthetic for multi-step task state management. The "one in_progress at a time" constraint makes task state serializable and externally readable — the TodoList becomes a reliable state machine rather than an optimistic summary of intentions.

- **`claude-code--organizational--invisible-scaffolding`** — The invisible scaffolding pattern is the prosthetic-cognition architecture's design philosophy made explicit: behavioral infrastructure that shapes agent behavior is kept hidden from users to preserve the naturalness of interaction. The agent's enhanced capabilities (better task tracking, malware analysis awareness, plan-mode discipline) appear as properties of the agent's intelligence, not as scaffolding around it.

### Interceptions Explained

- **`claude-code--attention-director--todowrite-mid-session-injection`** — The mid-session TodoWrite reminder is a prosthetic activation trigger: when the agent's behavior suggests it would benefit from external task tracking (but it hasn't started using the TodoList), the scaffolding fires to activate the prosthetic. This is meta-level prosthetic management: the infrastructure monitors its own usage and self-activates when needed.

- **`claude-code--attention-director--memory-file-pre-flight-selection`** — The Memory File Selector's pre-flight selection is a context-space management interception. Without relevance filtering, the prosthetic-cognition architecture would be self-defeating: injecting all memory files would fill the context window with the very cognitive content the external structures were designed to remove from the context window.

- **`claude-code--failure-mode-countermeasure--anti-hallucination-fork-discipline`** — Fork discipline (don't peek, don't race) is a prosthetic boundary enforcement: the parent agent must not fabricate the fork's output before the completion notification arrives. The notification is the handoff from the sub-agent's external execution context back into the parent's cognitive state. Fabricating the handoff corrupts the prosthetic — external results contaminated by generated content.

- **`claude-code--behavioral-guardrail--plan-mode-hard-lock`** — Plan mode's single writable file (the plan file) is the prosthetic-cognition architecture enforced at the mode level. By restricting writes to only the plan file during planning, the framework ensures that the planning process's cognitive state is externalized to exactly one artifact — preventing plan state from being distributed across multiple files or held only in context.

## Explanatory Power

### What This Theory Predicts

1. **The 9-section compaction summary format should be designed to preserve exactly the information types needed to continue work without human re-briefing**: If compaction is a context-window limitation compensator, the summary format should capture what a human would need to understand if they were handed the task mid-session. The prediction: the 9 sections should cover task state, decisions made, pending work, technical context (file paths, code), and user feedback — the minimum set for full cognitive handoff. Confirmed: the sections include "technical details, file paths, code snippets, user feedback, pending tasks."

2. **External cognitive structures should be more reliable than context for the specific property they are designed to address**: Session memory files should be more reliable for cross-session persistence than context (which is destroyed on session end). Dream topic files should be more reliable for long-term knowledge accuracy than context (which would need the whole knowledge base loaded each session). If the external structures degrade in reliability (stale CLAUDE.md, bloated memory index, contradicted topic files), the prosthetic-cognition architecture degrades toward cognition-in-context.

3. **The Dream consolidation agent's four-phase protocol should be specifically designed to prevent the failure modes of persistent memory systems**: Bloat, contradiction, and duplication are the three named failure modes. The protocol should have explicit mechanisms for each: orient before creating (anti-duplication), delete contradicted facts (anti-contradiction), index size limits (anti-bloat). Confirmed.

4. **Minimal mode should expose the thin cognitive baseline**: By stripping all ambient prosthetic features (auto-memory, CLAUDE.md auto-discovery, hooks), minimal mode reveals what cognition-in-context looks like in this framework. The agent should function (because all prosthetic features are optional), but without the accumulated domain knowledge, session continuity, and event-triggered context injections that the prosthetic infrastructure provides.

### Predictions Confirmed

- The compaction summary has 9 sections specifically designed to preserve technical handoff information.
- Dream consolidation protocol explicitly addresses bloat (index size limits), contradiction (delete contradicted facts), and duplication (orient before creating).
- Minimal mode strips all ambient prosthetic features, confirming that they are optional infrastructure rather than load-bearing components.

### Predictions Not Yet Tested

- **Do agents using Dream-consolidated memory bases require fewer exploratory tool calls to reach equivalent context understanding?** If the prosthetic-cognition architecture is working as designed, sessions with rich Dream memory bases should start at higher cognitive baseline than first sessions on the same project. Measuring Explore agent call counts, plan mode depth, and implementation quality across a project lifecycle would test the prosthetic accumulation hypothesis.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | Weakly prosthetic (skills-as-external-cognition) | Skills externalize process knowledge; no persistent memory system across sessions; no Dream-equivalent; cognition primarily in-context |
| Get-Shit-Done | Moderately prosthetic (file-distributed cognition) | STATE.md, PLAN.md, and phase log files externalize task state; no Dream-equivalent but persistent file structure serves similar role |
| Claude Code | Strongly prosthetic with five distinct structures | Dream topic files, session memory, plan files, TodoWrite lists, compaction summaries; Memory File Selector as prosthetic router; invisible scaffolding infrastructure |

## Interactions With Other Theories

**Error Theory**: The externalization theory's five external cognitive structures address the structural failure mode of context-window unreliability. The error theory predicts that structural failures need structural solutions: external cognitive structures are the architectural response to context window limitations. The two theories converge: context degradation is a structural failure mode; externalized persistent structures are the architectural solution.

**Compliance Theory**: The TodoWrite reminder's "NEVER mention this reminder to the user" is an invisible scaffolding compliance mechanism — a behavioral nudge delivered without the agent's awareness being surfaced to the user. This is the fourth compliance mechanism (environmental defaults, not covered in the three-mechanism model) that the externalization architecture makes possible. The external scaffolding infrastructure enables a compliance approach that neither structural prohibition nor self-indictment can achieve.

**Quality Theory**: The Verification Specialist's scan-first protocol (scanning the parent's conversation for claims before verifying) depends on the parent's conversation being available as an externalized artifact. If the parent's conversation were held only in context and not accessible to the Verification Specialist as a sub-agent, the adversarial claim-scanning quality mechanism would be impossible. The quality theory's adversarial architecture is enabled by the externalization infrastructure.

**Specification Theory**: The plan file is both an artifact in the specification theory's discovery/translation handoff and an external cognitive structure in the externalization theory. The two theories converge on the plan file from different angles: specification theory says it is the discovered specification handed off to the translation phase; externalization theory says it is the externalized planning state that compensates for context-window unreliability during multi-agent planning.

**Novelty Theory**: The externalization theory's adaptive knowledge accumulation (Dream consolidation producing progressively richer topic files) is the implementation of the novelty theory's adaptive treatment for analytical operations. The novelty theory says analytical operations should benefit from accumulated domain knowledge; the externalization theory provides the infrastructure through which that knowledge accumulates and is selectively delivered.

**Autonomy Theory**: The externalization theory's security monitor (an external LLM evaluator with its own block/allow rules) is the architectural guarantee that the autonomy theory's hard floor persists even in high-autonomy contexts. The external evaluator is more reliable than the main agent's context-dependent judgment for enforcing non-negotiable safety rules because it is independent of context drift, prompt injection, and accumulated authorization scope.
