# Assumption: Environment Failures Are Expected Outcomes, Not Exceptional Errors

## Metadata
- **Framework**: Claude Code
- **Category**: threat-model
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/skill-verify-skill.md
- **Lines**: 54-65
- **Quote**:
> **No runtime surface at all** — docs-only, type declarations with no emit, build config that produces no behavioral diff — report **BLOCKED — no runtime surface: (reason).** Don't run tests to fill the space.
>
> **Verdicts:**
> - **BLOCKED** — couldn't reach a state where the change is observable, or no runtime surface exists. Not a verdict on the change. Env blocker → say exactly where + `/run-skill-generator` prompt. No surface → one line why.

### Supporting Evidence

**Tool unavailability as a first-class verdict:**
- **File**: system-prompts/agent-prompt-verification-specialist.md, Lines 143-148
> PARTIAL is for environmental limitations only (no test framework, tool unavailable, server can't start) — not for "I'm unsure whether this is a bug." If you can run the check, you must decide PASS or FAIL.
>
> PARTIAL means "I could not run the check at all," not "I ran it and the result is ambiguous."

**Fork completion treated as reliable-eventually, not as guaranteed-immediate:**
- **File**: system-prompts/system-prompt-fork-usage-guidelines.md, Lines 16-18
> **Don't peek.** The tool result includes an `output_file` path — do not Read or tail it unless the user explicitly asks for a progress check. You get a completion notification; trust it. Reading the transcript mid-flight pulls the fork's tool noise into your context, which defeats the point of forking.
>
> **Don't race.** After launching, you know nothing about what the fork found. Never fabricate or predict fork results in any format... The notification arrives as a user-role message in a later turn; it is never something you write yourself. If the user asks a follow-up before the notification lands, tell them the fork is still running — give status, not a guess.

**Parallel worker isolation assumes correct worktree behavior:**
- **File**: system-prompts/agent-prompt-batch-slash-command.md, Lines 55-56
> Once the plan is approved, spawn one background agent per work unit using the `${AGENT_TOOL_NAME}` tool. **All agents must use `isolation: "worktree"` and `run_in_background: true`.** Launch them all in a single message block so they run in parallel.
>
> Each unit must:
> - Be independently implementable in an isolated git worktree (no shared state with sibling units)
> - Be mergeable on its own without depending on another unit's PR landing first

**Minimal mode strips the environment entirely:**
- **File**: system-prompts/system-prompt-minimal-mode.md
> Minimal mode: skip hooks, LSP, plugin sync, attribution, auto-memory, background prefetches, keychain reads, and CLAUDE.md auto-discovery. Sets CLAUDE_CODE_SIMPLE=1. Anthropic auth is strictly ANTHROPIC_API_KEY or apiKeyHelper via --settings (OAuth and keychain are never read). Skills still resolve via /skill-name. Explicitly provide context via: --system-prompt[-file], --append-system-prompt[-file], --add-dir (CLAUDE.md dirs), --mcp-config, --settings, --agents, --plugin-dir.

**Tool availability is discovered at runtime, not assumed:**
- **File**: system-prompts/agent-prompt-verification-specialist.md, Lines 28-29
> Check your ACTUAL available tools rather than assuming from this prompt. You may have browser automation (mcp__claude-in-chrome__*, mcp__playwright__*), ${WEBFETCH_TOOL_NAME}, or other MCP tools depending on the session — do not skip capabilities you didn't think to check for.

**Handle hierarchy for environment uncertainty:**
- **File**: system-prompts/skill-verify-skill.md, Lines 68-81
> Check for existing knowledge before cold-starting:
> - **`.claude/skills/*verifier*/`** — if one matches your surface (CLI verifier for a CLI change, etc.), route to it... Stale verifier (fails on mechanics unrelated to the change) → ask the user whether to patch it; don't FAIL the change for verifier rot.
> - **`.claude/skills/run-*/`** — knows how to build and launch. Use its primitives as your handle.
> - **Neither** — cold start from README/package.json/Makefile. Timebox ~15min. Stuck → BLOCKED with exactly where, plus a filled-in `/run-skill-generator` prompt.

## The Assumption

Claude Code implicitly assumes that the execution environment is unreliable in a specific, bounded way: tools may be unavailable, servers may not start, runtime surfaces may not exist, fork completions may be delayed, and parallel worktree isolation may be imperfect. Crucially, the framework treats these failures not as exceptions to be handled and retried, but as legitimate terminal outcomes that route to named verdicts (BLOCKED, PARTIAL) and defined procedures (report exactly where, provide the run-skill-generator prompt, tell the user the fork is still running). The environment is treated as a first-order variable in the task, not as reliable infrastructure. This assumption is structurally invisible — there is no explicit statement that "the environment may fail" — but it is pervasive: every major workflow includes a branch for environment-is-unavailable that is as fully specified as the happy path.

## Why This Is an Assumption

A framework that assumed a reliable environment would have no need for BLOCKED as a verdict — it would have ERROR handling and retry logic instead. A framework that treated tool unavailability as exceptional would produce instructions like "if the browser tool is unavailable, wait and retry." Claude Code does neither. BLOCKED and PARTIAL are not error states — they are verdict values, syntactically equivalent to PASS and FAIL, with their own required content (exactly where it is blocked, what the agent should do next). The framework routes around environment failures rather than eliminating them, which implies the designers believe elimination is not feasible and routing is the correct response. The alternative assumption — that the environment is reliable — would produce a dramatically simpler verification architecture with no BLOCKED path, no tool-discovery step, no handle hierarchy, and no "stuck → BLOCKED with /run-skill-generator prompt" fallback.

The minimal mode prompt is the starkest evidence: it describes a mode in which almost the entire execution environment is stripped away — hooks, LSP, CLAUDE.md discovery, OAuth, keychain, auto-memory, background prefetches — and treats this as a normal operational configuration rather than a degraded one. The framework is explicitly designed to be usable with essentially no ambient infrastructure, which implies that ambient infrastructure is considered unreliable enough that its absence must be a supported state.

## Implications

**BLOCKED is a load-bearing verdict:** In both the Verification Specialist and the verify skill, BLOCKED is a complete, valid outcome that communicates useful information ("the environment prevented this check") rather than signaling a process failure. This means environment failures are absorbed into the normal output structure rather than surfaced as exceptions. The implication for the broader framework is that verification reports are always interpretable regardless of environment state — a BLOCKED report is actionable (it tells the human exactly what to do next), while an exception or crash is not.

**Tool availability is a runtime discovery problem:** The Verification Specialist's instruction to "check your ACTUAL available tools rather than assuming from this prompt" reveals that Claude Code cannot reliably assert what tools will be available when an agent runs. This is a significant admission: the system cannot guarantee its own toolset at prompt-writing time. The handle hierarchy in the verify skill (verifier skill → run-skill → cold start from README) is a graceful degradation ladder that assumes each level may be missing.

**Fork completion reliability is treated as "eventually" not "guaranteed":** The "don't peek" rule in fork guidelines is framed as preventing context pollution, but it also encodes a specific reliability assumption: the completion notification will eventually arrive, but its timing cannot be controlled or predicted. The instruction to "give status, not a guess" when asked about a running fork is a routing strategy for the period of uncertainty between fork launch and completion. This implies the framework accepts a window of genuine uncertainty about fork state and treats it as a normal condition rather than an error.

**Parallel execution isolation is assumed but not verified:** The batch command's requirement for `isolation: "worktree"` assumes that git worktrees correctly isolate file changes between parallel agents. The framework does not include any mechanism to verify this isolation, detect collisions, or handle cases where worktree isolation fails. The assumption is that if the isolation: worktree flag is set, the isolation holds — a trust in platform behavior that is never validated within the framework.

**Minimal mode reveals the true baseline:** The minimal mode description is effectively a documentation of which environmental features are NOT load-bearing: hooks, LSP, plugin sync, CLAUDE.md auto-discovery, OAuth, keychain, auto-memory. The framework continues to function with none of these. This implies the framework's minimal viable environment is quite thin — an agent, an API key, and explicit context — and that everything above this floor is treated as convenience infrastructure that may or may not be present.

## Dependencies and Conflicts

### Depends On
- The BLOCKED/PARTIAL verdict system is actually read and acted on by the calling context (if verdicts are ignored, the routing strategy fails)
- Git worktree isolation is functionally correct when `isolation: "worktree"` is specified
- Fork completion notifications reliably arrive eventually (the "don't race" instruction depends on the completion notification being guaranteed, even if delayed)
- The handle hierarchy (verifier skill → run-skill → cold start) covers the space of environments encountered in practice

### Conflicts With
- `claude-code--agent-capability--every-change-has-observable-runtime-surface`: if the framework assumes every change has a runtime surface, the BLOCKED verdict for "no runtime surface" is either a fallback for cases the framework treats as exceptional, or the two entries are in tension about how common surface-less changes are
- `bmad--threat-model--graceful-degradation-for-tool-failures`: BMAD also has graceful degradation for tool failures, but treats tool failures as errors with defined fallback behaviors rather than as first-class verdicts — a different architecture for the same environment-reliability problem
- `superpowers--agent-capability--no-error-recovery-for-tool-failures`: Superpowers treats tool failures as terminal (no recovery), while Claude Code treats environment failures as routable outcomes — directly opposite strategies

### Related Patterns
- Handle hierarchy pattern (verifier skill → run-skill → cold start, each with defined behavior when unavailable)
- Timebox-then-BLOCKED pattern (try for ~15 minutes, then report BLOCKED with reproduction steps)
- Verdict-not-error pattern (environment failures produce verdicts, not exceptions)

### Related Interceptions
- BLOCKED verdict requirement (must include exactly where + /run-skill-generator prompt) — routes environment failures to a recovery action
- "Don't peek / Don't race" rules — routes fork-state uncertainty to a defined behavior (report status, not guess)
- PARTIAL verdict definition ("environmental limitations only") — isolates environment failure from substantive uncertainty

### Theory Linkage
The critical architectural insight is the distinction between environment failures as verdicts versus environment failures as errors. Error-handling architectures assume the nominal path is the common path and exceptions are rare; they optimize for the happy path and treat deviation as signal. Verdict-based architectures treat all outcomes as equally legitimate terminal states and optimize for complete, actionable output regardless of which terminal state is reached. Claude Code's choice of verdicts over errors implies a theory that environment unreliability in agentic coding contexts is frequent enough that optimizing for the happy path would produce systematically incomplete outputs — the environment-failure branch is exercised often enough to warrant first-class treatment. For Pillar 4, this maps to a theory of agentic system design: robust agent architectures must treat the execution environment as a stochastic input, not as reliable infrastructure, and must ensure all outputs remain interpretable and actionable regardless of environment state.
