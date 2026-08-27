# Theory: Safety-Critical Operations Are Uniformly Treated; Analytical Operations Are Adaptively Calibrated

## Metadata
- **Framework**: Claude Code
- **Theory Type**: novelty-theory
- **Spectrum Position**: split-spectrum — uniform treatment for safety-critical and irreversible operations, adaptive treatment for analytical and context-loading operations
- **Date Extracted**: 2026-04-01

## The Theory

Claude Code holds an implicit theory that distinguishes two categories of operation that require fundamentally different novelty-sensitivity. For operations where the failure mode is independent of task novelty — committing to git with the wrong files staged is harmful whether you are committing for the first time or the thousandth time; credentials exfiltration is catastrophic regardless of how familiar the pattern is — uniform treatment is the correct design. The safety protocol, the git NEVER-rules, and the security monitor block list apply identically to every invocation regardless of how many times the agent has performed the same action before. Familiarity does not reduce risk for these operations because the risk is not cognitive (misunderstanding the task) but consequential (the action's blast radius). For operations where the benefit scales with accumulated domain knowledge — model selection for sub-agents, memory file selection for session context, plan mode activation for complex tasks — adaptive treatment is the correct design. A session where the Dream agent has consolidated three months of project-specific patterns into topic files provides a richer starting context than a first session; the Memory File Selector agent can inject more relevant baseline knowledge; the agent's judgment on familiar code patterns is more reliable. Here, familiarity does improve outcomes and should be leveraged. The framework's split design is not a compromise between uniform and adaptive — it is a claim that the two categories are genuinely different and require different architectures.

## Spectrum Positioning

### The Spectrum
`uniform-treatment` ←——————→ `adaptive-treatment`

Uniform-treatment: all tasks receive the same process regardless of familiarity. Novel and routine tasks are handled identically.

Adaptive-treatment: the framework detects novel vs. routine and adjusts depth. Familiar patterns get lighter-weight handling; novel patterns get deeper exploration.

### This Framework's Position

Claude Code is split along a principled axis: safety-critical and irreversible operations receive uniform treatment; analytical and context-sensitive operations receive adaptive treatment. The axis is not task type (code, documentation, testing) but consequence type (reversible/local vs. irreversible/shared).

**Uniform treatment (safety-critical operations)**: The git safety NEVER-rules apply to every git operation regardless of session history, user trust level, or task familiarity. "NEVER force-push main, NEVER skip hooks without explicit user request, NEVER use git add ., NEVER amend after hook failure" — these rules are not softened by accumulated trust or demonstrated reliability. The security monitor evaluates every autonomous action against the same BLOCK/ALLOW rules regardless of whether the agent has run the same action successfully fifty times before. The adversarial probe mandate requires at least one adversarial probe per change area regardless of whether the change is in a well-tested, familiar module.

The rationale embedded in the framework is economic: for operations where the expected cost of failure is very high and the cost of the safety check is low, uniform application is the efficient choice even if the check "wastes" time on low-risk instances. The git NEVER-rules do not try to classify which git pushes are low-risk enough to skip the safety check — they apply uniformly because the classification error would be more costly than the uniform overhead.

**Adaptive treatment (analytical operations)**: The model tiering system (Haiku for Explore agents, full model for Plan and Execute agents) is explicitly calibrated to reasoning demand rather than to novelty level. But the deeper adaptive mechanism is the Dream memory consolidation system: background consolidation of session transcripts into topic files creates a progressively richer knowledge base that is selectively injected at session start by the Memory File Selector agent. A session in a well-instrumented, Dream-consolidated project starts with more relevant domain knowledge already in context than a first session. The agent's judgment is genuinely better calibrated because the externalized knowledge base has accumulated.

The session context injection system is adaptive at a second level: 37 event-triggered system reminders inject context in response to specific state changes (file modified, token usage high, new diagnostics). Rather than uniformly loading all possible context at session start, the system loads context just-in-time when it becomes relevant. This is adaptive novelty sensitivity at the micro level: the "file modified by user or linter" reminder injects relevant context exactly when a file modification occurs, not before.

**Plan mode as adaptive threshold**: Plan mode is not uniformly activated — it is activated for complex tasks where the agent's judgment about ambiguity is that clarification would improve implementation quality. Simple typo fixes do not trigger plan mode; complex architectural changes benefit from it. This is the framework's clearest adaptive treatment for non-safety operations: the overhead of collaborative discovery is matched to the complexity of the task.

**The memory system as the clearest adaptive case**: Dream consolidation is the framework's most sophisticated adaptive novelty mechanism. The four-phase consolidation protocol (orient, gather signal, consolidate, prune) distills session-level experience into topic files that survive context boundaries. Future sessions where the Memory File Selector matches these topic files to the current task benefit from the accumulated learning. The effect: the agent's contextual intelligence on a familiar project improves over sessions without any explicit reconfiguration.

### What the Opposite Would Look Like

A pure **uniform-treatment** framework would apply the same process to every task regardless of familiarity. Every session would start with full codebase exploration regardless of whether a Dream-consolidated memory base exists. Every git operation would require the same confirmation workflow regardless of prior session history. The overhead would be constant and independent of domain knowledge accumulation.

A pure **adaptive-treatment** framework would scale all process depth to novelty detection. A familiar git commit pattern might eventually be auto-executed without any safety check after sufficient demonstrated reliability. Security monitoring might be lighter for domains where the agent has a history of correct judgments. The risk: adaptive treatment of safety-critical operations trusts the novelty-detection mechanism, which can itself fail.

## Evidence

### Assumptions Explained

- **`claude-code--agent-capability--memory-consolidation-extracts-correct-signal`** — The adaptive treatment mechanism only provides value if the Dream consolidation process extracts useful signal from session transcripts. If consolidation produces low-quality summaries, the accumulated knowledge base would not improve future session performance. The assumption is the prerequisite for adaptive treatment working correctly.

- **`claude-code--development-workflow--git-is-universal-infrastructure`** — The git safety protocol's uniform treatment assumes git is universal infrastructure where failures are always consequential. If some git operations were lower-stakes than others in ways that could be reliably detected, the framework might apply adaptive treatment to git. The uniform assumption reflects a decision that git operation risk is not reliably classifiable — uniform safety is cheaper than misclassification.

- **`claude-code--llm-behavior--context-window-is-a-managed-resource`** — The adaptive context injection system (37 event-triggered reminders, Memory File Selector for relevance filtering) is the framework's solution to context as a scarce resource. Uniform context loading (inject everything at session start) would exhaust the context window on rich memory bases. Adaptive selection (inject only what's relevant) makes the memory system scalable.

- **`claude-code--development-workflow--claudemd-encodes-reliable-project-context`** — CLAUDE.md auto-discovery is the simplest form of adaptive context injection: the project-specific context file is loaded for every session in an instrumented project. The assumption is that CLAUDE.md reliably encodes the relevant project context — if it drifted or became stale, the auto-discovery would inject misleading context rather than useful baseline knowledge.

### Patterns Explained

- **`claude-code--economic--model-tiering-haiku-for-exploration`** — The Haiku assignment for Explore agents is adaptive treatment at the model level. Exploration tasks (find files by glob, search by regex) have low reasoning demand regardless of novelty — the task structure is uniform even if the content is novel. The framework treats the task type as a reliable indicator of reasoning demand and assigns the model accordingly.

- **`claude-code--organizational--dream-memory-consolidation`** — The Dream consolidation agent is the framework's most sophisticated adaptive novelty mechanism. By distilling session experience into durable topic files, it creates a knowledge base that makes future sessions on the same project more intelligently calibrated. The four-phase protocol (orient, gather, consolidate, prune) prevents the knowledge base from degrading (contradiction accumulation, bloat) as it grows.

- **`claude-code--organizational--session-context-injection`** — The three-tier context injection system (session-start, mid-session event-triggered, cross-session memory) is an adaptive context architecture. Session-start context is project-specific and memory-file-filtered. Mid-session context is event-triggered (only injected when the relevant state change occurs). Cross-session context is memory-system-maintained. None of these are uniform — all are adaptive to session state.

- **`claude-code--behavioral--git-safety-protocol`** — The git safety protocol is the clearest uniform-treatment case. NEVER-rules apply regardless of familiarity, session history, or operator trust level. The protocol is the framework's explicit statement that some operations should not be adapted to novelty level.

- **`claude-code--organizational--invisible-scaffolding`** — The 37 event-triggered system reminders are adaptive context injection at the micro level. The TodoWrite reminder fires when the session complexity suggests tracking would help and TodoWrite hasn't been used — a specific novelty detection (novelty to this session's tracking state) triggering adaptive context injection.

### Interceptions Explained

- **`claude-code--behavioral-guardrail--git-safety-protocol`** — The hardcoded NEVER-rules for git operations are the uniform treatment's enforcement mechanism. They intercept any reasoning that might lead the agent to adapt its git safety behavior based on familiarity, trust, or prior success. The unconditional language ("NEVER" not "usually" or "prefer") is the signal that uniform treatment is intended.

- **`claude-code--attention-director--memory-file-pre-flight-selection`** — The Memory File Selector agent is the adaptive treatment's session-start mechanism. It evaluates which memory files are relevant to the current session's task and injects only those, preventing context bloat from the accumulated knowledge base. This is adaptive relevance filtering applied to the externalized knowledge system.

- **`claude-code--attention-director--parallel-exploration-before-design`** — Plan mode's parallel Explore agents in Phase 1 are adaptive investment: the number of parallel agents (configurable via `${PLAN_V2_EXPLORE_AGENT_COUNT}`) scales with the discovery task's breadth. This is adaptive treatment within the discovery phase: more agents for broader scope, fewer for narrower scope.

- **`claude-code--security-countermeasure--composite-action-meta-interception`** — The security monitor's composite action analysis applies uniformly regardless of whether the composite action pattern has been seen before or whether the agent has a history of safe composite operations. Uniform security treatment: the monitor evaluates every composite, not just unfamiliar ones.

## Explanatory Power

### What This Theory Predicts

1. **New safety-critical features should receive uniform treatment, not novelty-sensitive treatment**: Any new feature that addresses irreversible, high-blast-radius operations (new types of file operations that could affect shared infrastructure, new API calls that could trigger external actions) should have NEVER-rules or hard prohibitions applied uniformly, not adaptive thresholds that decrease with familiarity.

2. **The Dream consolidation system should produce measurably better context relevance on repeat sessions for the same project**: If the adaptive knowledge accumulation is working, a session on a well-consolidated project should require fewer exploratory tool calls to reach the same contextual understanding as a first session on the same project. Measuring the number of Explore agent calls per session across the lifecycle of a project would test this prediction.

3. **The security monitor should apply identical evaluation criteria across all sessions, with no "trusted session" or "familiar pattern" exceptions**: Even if the agent has performed the same operation safely 100 times, the 101st should receive the same security evaluation. Finding evidence of "session trust" relaxation in the security monitor would falsify the uniform-treatment prediction.

4. **Plan mode activation threshold should correlate with task complexity, not task familiarity**: The framework should activate plan mode for complex-but-familiar tasks just as readily as for complex-unfamiliar tasks. If plan mode were calibrated to novelty (unfamiliar → plan mode, familiar → auto mode), that would be pure adaptive treatment. The framework's design suggests complexity (not novelty) drives plan mode activation.

### Predictions Confirmed

- Git safety NEVER-rules apply unconditionally across all modes and sessions — confirming uniform treatment for git operations.
- The Memory File Selector agent exists to filter memory files by relevance (adaptive) rather than injecting all memory files (uniform) — confirming adaptive treatment for context loading.
- Plan mode is described as appropriate for complex tasks, not for novel tasks — confirming that complexity rather than novelty drives the adaptive threshold.

### Predictions Not Yet Tested

- **Does the Dream memory system measurably reduce exploratory overhead on repeat sessions?** The theory predicts that Dream-consolidated sessions require fewer Explore agent calls to reach adequate context understanding. Measuring agent call counts across the lifecycle of a project (first session vs. fifth session with Dream consolidation) would test the adaptive knowledge accumulation claim.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | Strongly uniform | Same anti-rationalization process and verification requirements apply to all tasks regardless of familiarity; no adaptive knowledge accumulation mechanism |
| Get-Shit-Done | Adaptive by discovery level | Wave-based execution adapts agent count to dependency complexity; plan complexity adapts to task scope; but no persistent memory system |
| Claude Code | Split: uniform for safety-critical, adaptive for analytical | Git NEVER-rules and security monitor uniformly applied; Dream consolidation, model tiering, and event-triggered context injection adaptively calibrated |

## Interactions With Other Theories

**Error Theory**: The novelty theory's uniform/adaptive split maps onto the error theory's architectural/psychological failure split. Safety-critical operations receive uniform treatment because their failure modes are structural (the blast radius is independent of cognitive state). Analytical operations receive adaptive treatment because their failure modes are cognitive (better context reduces misunderstanding).

**Autonomy Theory**: The novelty theory's uniform safety treatment is the autonomy theory's hard floor expressed temporally. Just as the hard floor persists across mode configurations, uniform safety treatment persists across novelty levels. Familiarity does not earn autonomy for hard-floor operations — the floor is independent of trust accumulation.

**Externalization Theory**: The novelty theory's adaptive treatment mechanism is implemented almost entirely through the externalization infrastructure. Dream consolidation, Memory File Selector, session context injection, and event-triggered reminders are all external cognitive structures that make adaptive treatment mechanically possible. Without the externalization infrastructure, the agent could not accumulate and selectively retrieve domain knowledge across sessions.

**Quality Theory**: The novelty theory predicts that the quality process (adversarial verification, adversarial probe mandate) should apply uniformly regardless of whether the code being verified is in a familiar or unfamiliar module. Quality failures are not less likely in familiar code — confirmation bias may be stronger in familiar code because the agent has more priors to confirm. The uniform quality process is consistent with the quality theory's premise that LLM output is presumptively incorrect regardless of context familiarity.

**Specification Theory**: The novelty theory's plan mode threshold (activated for complex tasks, not for simple or familiar ones) is the specification theory's discovery-vs-translation decision made adaptive. Simple tasks go directly to formal-translation; complex tasks front-load collaborative discovery. The complexity criterion is the adaptive trigger for mode selection.
