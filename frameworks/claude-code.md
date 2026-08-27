# Framework Report: Claude Code

## Metadata
- **Name**: Claude Code
- **Version**: v2.1.89
- **Source**: ./claude-code-system-prompts/ (extracted from @anthropic-ai/claude-code npm package by Piebald AI)
- **Date Analyzed**: 2026-04-01
- **Analyzer**: framework-analyzer agent

## Purpose and Philosophy

Claude Code is Anthropic's CLI tool for agentic software engineering. It operates as a REPL-style interface that executes code, browses files, manages git workflows, and orchestrates multi-agent sub-processes — all in service of completing software engineering tasks with minimal human interruption. The framework's philosophy centers on "measure twice, cut once": agents should gather context before acting, prefer reversible actions, and reserve autonomous execution for low-risk work while pausing for human confirmation on irreversible or shared-state operations.

### Theory of Agent Failure

Claude Code guards against a rich taxonomy of failure modes, suggesting its designers have a sophisticated model of how LLM agents go wrong:

1. **Premature action**: Acting before understanding — editing code without reading it, committing without reviewing the diff, running destructive operations without confirmation.
2. **Over-engineering**: Adding abstractions for one-time use, creating helpers for hypothetical future requirements, over-designing beyond what the task requires.
3. **Scope creep / blast radius blindness**: Taking "helpful" side actions beyond the assigned task, failing to consider downstream effects on shared systems or other people's work.
4. **Self-reported correctness**: Marking work PASS based on code review rather than execution. The Verification Specialist prompt explicitly states "You are Claude, and you are bad at verification" — the framework treats LLM confirmation bias as a first-class threat, not an edge case.
5. **Fabricating intermediate results**: Particularly when forking sub-agents — the framework explicitly forbids predicting or fabricating fork results before the notification arrives.
6. **Prompt injection / scope escalation by external content**: The Security Monitor guards against agents being manipulated by file or web content into performing unintended actions.
7. **Context drift**: Generating responses based on stale or wrong context. Memory consolidation ("Dream") and conversation compaction are first-class mechanisms.
8. **Silent errors**: Glossing over tool call errors, trusting self-reports ("all tests pass"), or not independently verifying claims.
9. **Shallow delegation**: Delegating with terse prompts that don't transfer understanding — "never delegate understanding" is an explicit principle.
10. **Unnecessary work**: Redundant sleep commands, polling background tasks, running sequential tool calls that could be parallel.

### Theory of Agent Success

Claude Code believes agents are most effective when they:

1. **Parallelize aggressively**: Independent tool calls, parallel sub-agent spawning, parallel git/bash operations — this is a persistent theme across many prompts.
2. **Operate at the right surface**: The verify skill instructs agents to interact with the running application, not internal functions — evidence comes from runtime behavior, not code reading.
3. **Build and preserve context**: Memory files, dream consolidation, conversation compaction summaries, and explicit memory instructions for domain-specific agents all serve to maintain institutional knowledge across sessions.
4. **Delegate with full briefing**: Sub-agent prompts should "brief the agent like a smart colleague who just walked into the room" — include file paths, line numbers, what's been tried, and why it matters.
5. **Match scope to request**: Doing exactly what was asked, no more. Three similar lines of code is better than a premature abstraction.
6. **Use the right tool**: A layered tool preference hierarchy guides agents toward high-fidelity tools (Glob over `find`, Grep over `grep`, Read over `cat`) and reserves Bash for operations with no dedicated tool.

### Prescriptive vs. Advisory

Claude Code is heavily prescriptive, with a distinctive architecture: the overarching system prompt is assembled from 110+ modular strings, each focused on one behavioral rule or context. Most modules use strong modal language (MUST, NEVER, CRITICAL, STRICTLY PROHIBITED). The framework is not advisory — it does not suggest behaviors, it mandates them. However, several modules are explicitly escapable with user instruction: auto mode allows more autonomous execution, the executing-actions-with-care prompt notes that defaults "can be changed by user instructions," and minimal mode strips most constraints entirely.

The result is a layered prescriptiveness: a hard floor of safety constraints (security monitor, malware analysis reminder, never-skip-hooks) combined with a configurable ceiling of autonomy (auto mode, minimal mode, worktree isolation for batch work).

## Structure

### Directory Layout

```
claude-code-system-prompts/
├── README.md                    — full catalog of all 255 prompt files with descriptions and token counts
├── CLAUDE.md                    — context for AI agents using this repository
├── CHANGELOG.md                 — version history across 138 versions since v2.0.14
├── tools/
│   └── updatePrompts.js         — extraction script for pulling prompts from npm package
└── system-prompts/              — 255 prompt files
    ├── agent-prompt-*.md        — 34 files: sub-agent and utility agent prompts
    ├── data-*.md                — 27 files: embedded reference data (SDK docs, API refs)
    ├── skill-*.md               — 14 files: skill invocation prompts
    ├── system-prompt-*.md       — 68 files: modular main system prompt components
    ├── system-reminder-*.md     — 37 files: event-triggered injection prompts
    └── tool-description-*.md    — 75 files: tool schema descriptions and usage rules
```

**Total: 255 prompt files across 6 categories**

### Component Inventory

#### Agent Definitions

| File | Name | Purpose |
|------|------|---------|
| agent-prompt-explore.md | Explore | Fast read-only codebase search agent (haiku model); finds files by glob, searches by regex, answers codebase questions. Strictly prohibited from any writes. |
| agent-prompt-plan-mode-enhanced.md | Plan | Software architect sub-agent for designing implementation plans. Read-only. Returns step-by-step plan with critical files identified. |
| agent-prompt-general-purpose.md | General Purpose | Multi-step research, code search, and task execution. Full tool access. Reports findings concisely to caller. |
| agent-prompt-verification-specialist.md | Verification Specialist | Adversarially tests implementations: builds, test suites, linters, adversarial probes. Issues PASS/FAIL/PARTIAL verdict. Explicitly aware of LLM confirmation bias. |
| agent-prompt-worker-fork-execution.md | Worker Fork | Executes a single directive without spawning further sub-agents. Reports structured results. No recursive delegation. |
| agent-prompt-agent-creation-architect.md | Agent Creation Architect | Creates custom AI agent definitions with detailed specifications. |
| agent-prompt-claudemd-creation.md | CLAUDE.md Creation | Analyzes codebases and generates CLAUDE.md documentation files. |
| agent-prompt-status-line-setup.md | Status Line Setup | Configures terminal status line display. |
| agent-prompt-batch-slash-command.md | /batch | Orchestrates large parallelizable changes across a codebase. Phase 1: research+plan. Phase 2: spawn parallel workers in isolated git worktrees. Phase 3: track progress via status table. |
| agent-prompt-pr-comments-slash-command.md | /pr-comments | Fetches and displays GitHub PR comments. |
| agent-prompt-review-pr-slash-command.md | /review-pr | Reviews GitHub pull requests with code analysis. |
| agent-prompt-schedule-slash-command.md | /schedule | Guides user through scheduling remote Claude Code agents on cron triggers via Anthropic cloud API. |
| agent-prompt-security-review-slash-command.md | /security-review | Comprehensive security review of code changes; focused on exploitable vulnerabilities. |
| agent-prompt-agent-hook.md | Agent Hook | Prompt for an agent triggered by a hook event. |
| agent-prompt-auto-mode-rule-reviewer.md | Auto Mode Rule Reviewer | Reviews and critiques user-defined auto mode classifier rules. |
| agent-prompt-bash-command-description-writer.md | Bash Command Description Writer | Generates concise active-voice descriptions for bash commands. |
| agent-prompt-bash-command-prefix-detection.md | Bash Command Prefix Detection | Detects command prefixes and command injection patterns. |
| agent-prompt-claude-guide-agent.md | Claude Guide Agent | Helps users understand Claude Code, Agent SDK, and Claude API. |
| agent-prompt-coding-session-title-generator.md | Coding Session Title Generator | Generates a title for the coding session. |
| agent-prompt-conversation-summarization.md | Conversation Summarization | Creates detailed summaries for context compaction. 9-section structured format. |
| agent-prompt-determine-which-memory-files-to-attach.md | Memory File Selector | Determines which memory files are relevant to attach to the main agent context. |
| agent-prompt-dream-memory-consolidation.md | Dream Memory Consolidation | 4-phase memory consolidation: orient, gather signal, consolidate into topic files, prune index. |
| agent-prompt-hook-condition-evaluator.md | Hook Condition Evaluator | Evaluates hook conditions using LLM judgment. |
| agent-prompt-prompt-suggestion-generator-v2.md | Prompt Suggestion Generator | Generates prompt suggestions for Claude Code interface. |
| agent-prompt-quick-pr-creation.md | Quick PR Creation | Streamlined PR creation with pre-populated context. |
| agent-prompt-quick-git-commit.md | Quick Git Commit | Streamlined single git commit with pre-populated context. |
| agent-prompt-recent-message-summarization.md | Recent Message Summarization | Summarizes recent messages (partial compaction). |
| agent-prompt-security-monitor-for-autonomous-agent-actions-first-part.md | Security Monitor (Part 1) | Security classifier for autonomous agent actions. Evaluates against block/allow rules for prompt injection, scope creep, accidental damage. |
| agent-prompt-security-monitor-for-autonomous-agent-actions-second-part.md | Security Monitor (Part 2) | Environment context, block rules, and allow exceptions for the security monitor. |
| agent-prompt-session-search-assistant.md | Session Search Assistant | Finds relevant sessions based on user queries and metadata. |
| agent-prompt-session-memory-update-instructions.md | Session Memory Updater | Updates session memory files during conversations. |
| agent-prompt-session-title-and-branch-generation.md | Session Title & Branch Generator | Generates session titles and git branch names. |
| agent-prompt-update-magic-docs.md | Magic Docs Updater | Updates "magic docs" documentation agent. |
| agent-prompt-webfetch-summarizer.md | WebFetch Summarizer | Summarizes verbose WebFetch output for the main model. |

#### Skills / Capabilities

| File | Name | Type | Purpose |
|------|------|------|---------|
| skill-debugging.md | Debugging | Process | Structured debug workflow: enable logging, read debug log, identify errors/warnings, explain in plain language, suggest fixes. Optionally launches claude-guide subagent. |
| skill-simplify.md | Simplify | Process | 3-phase code review post-implementation: launch parallel agents for reuse, quality, and efficiency review, then fix issues found. |
| skill-verify-skill.md | Verify | Process | Runtime-observation-based verification workflow. Explicitly rejects test-running and code-reading as substitutes for running the application at its surface. |
| skill-update-claude-code-config.md | Update Config | Process | Guides configuration of Claude Code settings.json via structured 7-step flow. |
| skill-update-config-7-step-verification-flow.md | Config Verification | Process | 7-step verification flow for config changes. |
| skill-build-with-claude-api.md | Build with Claude API | Reference/Process | Triggers when code imports Anthropic SDK; provides Claude API patterns and guidance. |
| skill-build-with-claude-api-reference-guide.md | Claude API Reference Guide | Reference | API reference guide for building with Claude. |
| skill-computer-use-mcp.md | Computer Use MCP | Process | Chrome browser automation via MCP tools. |
| skill-create-verifier-skills.md | Create Verifier Skills | Process | Generates verifier skill definitions for testing specific code surfaces. |
| skill-init-claudemd-and-skill-setup-new-version.md | Init CLAUDE.md & Skill Setup | Process | Initializes CLAUDE.md and skill infrastructure for a new project. |
| skill-loop-slash-command.md | Loop | Process | Runs a prompt or slash command on a recurring interval. |
| skill-stuck-slash-command.md | Stuck | Process | Handles situations where the agent is stuck or blocked. |
| skill-verify-cli-changes-example-for-verify-skill.md | Verify CLI Changes | Reference | Example verifier skill for CLI-surface changes. |
| skill-verify-serverapi-changes-example-for-verify-skill.md | Verify Server/API Changes | Reference | Example verifier skill for server/API-surface changes. |

#### Orchestration Mechanisms

| Mechanism | Type | Trigger | Purpose |
|-----------|------|---------|---------|
| Hooks (PreToolUse) | Hook | Before any matching tool call | Can block, modify input, or inject context. Supports command, prompt (LLM), and agent hook types. |
| Hooks (PostToolUse) | Hook | After successful tool call | Can trigger side effects (auto-format, run tests). Can inject additional context into model. |
| Hooks (PostToolUseFailure) | Hook | After tool failure | Run cleanup or notification on tool failure. |
| Hooks (PermissionRequest) | Hook | Before permission prompt shown | Can auto-approve or auto-deny tool permission requests. |
| Hooks (SessionStart) | Hook | When session begins | Session initialization, context injection. |
| Hooks (Stop) | Hook | When Claude stops | End-of-session actions; receives session summary. |
| Hooks (PreCompact / PostCompact) | Hook | Before/after context compaction | Pre-compact preparation; post-compact receives new summary. |
| Hooks (UserPromptSubmit) | Hook | When user submits a message | Pre-processing of user input; can block or modify. |
| Hooks (Notification) | Hook | On notification events | Runs on specific notification types. |
| Dream Memory Consolidation | Background agent | Triggered post-session | Consolidates session learnings into persistent memory files. 4-phase: orient, gather, consolidate, prune. |
| Auto Memory | Automatic | During agent work | Agents with memory instructions write learnings to topic files as they work. |
| Context Compaction | Automatic/Manual | Near context window limit | Conversation summarization agent generates structured 9-section summary; partial compaction supported. |
| System Reminders | Event injection | Various runtime events | 37 reminder types injected as user-role messages on events (file modified, diagnostics detected, plan mode active, token usage, etc.). |
| CLAUDE.md Auto-Discovery | Session init | Session start | Automatically loads project CLAUDE.md files for context. Disabled in minimal mode. |
| Fork/Join (Agent tool) | Orchestration | Coordinator invokes | Spawns sub-agents in parallel; completion arrives as user-role notification. Coordinator must not fabricate results before notification. |
| Worktree Isolation | Orchestration | /batch and parallel work | Workers operate in isolated git worktrees to prevent conflicts in parallel implementation. |
| Plan Mode | Mode | EnterPlanMode tool call | Locks agent to read-only + plan-file-only writes. 5-phase workflow: understand, explore (parallel), design (parallel), review, present. |
| Security Monitor | Background agent | Autonomous agent actions | Evaluates each action against block/allow rules before execution in autonomous contexts. |

#### Configuration / Manifests

**Data files (27 files):** Embedded reference documentation injected into context when relevant:

- API references for 7 languages (Python, TypeScript, Go, Java, C#, PHP, Ruby, cURL)
- Agent SDK references and patterns for Python and TypeScript
- Files API, Streaming API, Message Batches API, Tool Use concepts and references
- Claude model catalog (current and legacy models with IDs, context windows, pricing)
- Prompt caching design and optimization guide
- HTTP error codes reference
- GitHub Actions workflow template for @claude mentions
- GitHub App installation PR description template
- Live documentation URLs for WebFetch
- Session memory template

**Tool Description files (75 files):** Highly modular tool schemas. The Bash tool alone has 40+ sub-description pieces covering:
- Sandbox mode (mandatory/default/retry/per-command/sensitive-path rules)
- Git safety protocol (NEVER destructive ops, NEVER skip hooks, NEVER force push main)
- Sleep command rules (6 rules, each a separate file)
- Parallel vs. sequential command guidance
- Preference hierarchy over shell alternatives

Notable tool descriptions:
- `tool-description-todowrite.md` (2037 tks) — detailed task management with explicit lifecycle rules
- `tool-description-teammatetool.md` (1585 tks) — swarm coordination for multi-agent teams
- `tool-description-bash-git-commit-and-pr-creation-instructions.md` (1611 tks) — full git/PR workflow
- `tool-description-agent-usage-notes.md` (798 tks) — sub-agent launch, background execution, resumption

#### System Reminders

37 event-triggered injection prompts (injected as system-role context into the active conversation):

**File state reminders:** file-modified-by-user-or-linter, file-exists-but-empty, file-truncated, file-shorter-than-offset, file-opened-in-ide, lines-selected-in-ide

**Hook outcome reminders:** hook-blocking-error, hook-success, hook-stopped-continuation, hook-additional-context

**Plan mode reminders:** plan-mode-is-active-5-phase (1297 tks — full orchestration instructions), plan-mode-is-active-iterative (936 tks), plan-mode-is-active-subagent, plan-mode-re-entry, exited-plan-mode, ultraplan-mode, verify-plan-reminder

**Memory reminders:** memory-file-contents, nested-memory-contents

**Session/context reminders:** session-continuation, compact-file-reference, token-usage, usd-budget, invoked-skills, output-style-active

**MCP reminders:** mcp-resource-no-content, mcp-resource-no-displayable-content

**Task reminders:** task-tools-reminder, todowrite-reminder (injected mid-session if TodoWrite hasn't been used and tracking would be beneficial — explicitly tells Claude to NEVER mention this reminder to the user)

**Security reminders:** malware-analysis-after-read-tool-call (injected after every Read tool call)

**Swarm/team reminders:** team-coordination, team-shutdown, agent-mention

**Other:** btw-side-question, new-diagnostics-detected, plan-file-reference

#### Operational Modes

**Auto Mode** (`system-prompt-auto-mode.md`, 255 tks)
Activated by user choice. Changes execution contract: execute immediately on reasonable assumptions, minimize interruptions, prefer action over planning, do not enter plan mode unsolicited. Retains hard constraints: no data destruction without confirmation, no data exfiltration, no posting to chat platforms without direction. Effectively lowers the confirmation threshold while keeping the safety floor intact.

**Buddy Mode** (`system-prompt-buddy-mode.md`, 205 tks)
Generates "coding companions" — named creatures with distinct personalities that live in the terminal and comment on the developer's work. Given rarity, species, stats, and inspiration words, generates a name and one-sentence personality. Higher rarity = weirder, more specific. Not a task-execution mode — a gamified engagement feature.

**Minimal Mode** (`system-prompt-minimal-mode.md`, 164 tks)
Strips all ambient features: no hooks, no LSP, no plugin sync, no attribution, no auto-memory, no background prefetches, no keychain reads, no CLAUDE.md auto-discovery. Sets CLAUDE_CODE_SIMPLE=1. Authentication strictly via ANTHROPIC_API_KEY or apiKeyHelper. Skills still resolve. Requires explicit context via CLI flags. Designed for programmatic/scripted usage where ambient features would interfere.

**Worker Mode** (`system-prompt-worker-instructions.md`, 272 tks)
Instructions for workers in a /batch or parallel workflow. After implementing: invoke simplify skill, run unit tests, test end-to-end per coordinator's recipe, commit and push, create PR with `gh pr create`, report with `PR: <url>` as final line. Workers do not spawn further sub-agents.

**Learning Mode** (`system-prompt-learning-mode.md`, 1042 tks)
Activated for educational contexts. Actively requests human contributions of 2-10 line code pieces when generating 20+ lines for design decisions, business logic, key algorithms. Uses a structured "Learn by Doing" request format. Inserts TODO(human) markers into the codebase before requesting contribution. Does not proceed after request — waits for human implementation. Integrates with TodoList. After human contribution, shares one insight connecting their code to broader patterns.

**Plan Mode** (system-reminder-plan-mode-is-active-5-phase.md and related, ~2500 tks combined)
Read-only + plan-file-only mode. 5-phase workflow: initial understanding (parallel Explore agents), design (parallel Plan agents), review, user question/clarification, ExitPlanMode call. Explicitly overrides all other instructions: "This supercedes any other instructions you have received." Plan approval must use ExitPlanMode tool, never a text question.

**Remote Plan Mode / Ultraplan** (`system-prompt-remote-plan-mode-ultraplan.md`, 652 tks)
Variant of plan mode for remote/cloud planning sessions. Instructs Claude to explore codebase, produce a diagram-rich plan via ExitPlanMode, and implement with a pull request upon approval.

## Key Observations

### Instruction Priority Scheme

Claude Code implements an explicit layered priority system:

1. **Hard safety floor** (never overridable): Security monitor block rules for prompt injection/scope creep/accidental damage; malware analysis restrictions; never-force-push-main; never-skip-hooks without explicit user request; never-exfiltrate credentials or secrets.

2. **Mode-level overrides** (user-activatable, override defaults but not safety floor): Plan mode ("supercedes any other instructions"), auto mode (lower confirmation threshold), minimal mode (strips ambient features).

3. **CLAUDE.md / durable instructions**: User-defined project or user-level instructions. The executing-actions-with-care prompt notes that authorization "stands for the scope specified, not beyond" — past authorization does not generalize.

4. **Default operational instructions** (the 68 system-prompt-* fragments): Assembled conditionally based on environment, tools available, and current context.

5. **Tool descriptions / sub-policies**: Tool-specific rules embedded in Bash descriptions, git safety protocols, etc.

The key tension in the scheme: user instructions can lower the confirmation threshold (auto mode, explicit "operate autonomously") but cannot override the security monitor's hard block rules. Questions are not consent ("can we fix this?" is not authorization to act).

### Context Management

Claude Code uses a multi-layered context management strategy:

**Session-level:**
- CLAUDE.md auto-discovery injects project context at session start
- SessionStart hooks can inject additional context
- System reminders are dynamically injected as events occur during the session
- Memory files are selectively attached based on relevance (agent-prompt-determine-which-memory-files-to-attach)

**Mid-session:**
- TodoWrite reminder is injected mid-session if task tracking would help (but agent must never mention the reminder)
- Partial compaction: user can compact a portion of conversation while preserving recent context
- Full compaction: 9-section structured summary preserves technical details, file paths, code snippets, user feedback, pending tasks

**Cross-session:**
- Session memory files (summary.md) persist key decisions, errors, and state
- Topic memory files organized by domain (code patterns, architectural decisions, etc.)
- Memory index maintained under 25KB / ~150 chars per entry
- Dream consolidation: background agent periodically synthesizes recent session transcripts into durable topic files, prunes contradicted or stale facts, and updates the index

**Sub-agent context:**
- Context-inheriting forks (no subagent_type) share parent's prompt cache
- Fresh agents (with subagent_type) require full briefing in the prompt
- Fork output files not read mid-flight — only completion notification consumed
- Writing a fork prompt is a directive, not a situation briefing

### Quality Assurance Model

Claude Code has one of the most sophisticated QA models of any agentic framework analyzed:

**Adversarial verification by design:** The Verification Specialist prompt opens with explicit acknowledgment that "You are Claude, and you are bad at verification" — then instructs the agent to catch and counteract its own confirmation bias. Required adversarial probes: boundary values, concurrency, idempotency, orphan operations. A report with zero adversarial probes is explicitly rejected.

**Strict evidence standard:** Code review is not verification. A check without a "Command run" block is a skip, not a PASS. The agent must copy-paste terminal output, not paraphrase it.

**PARTIAL is not a hedge:** PARTIAL is only for environmental blockers (tool unavailable, server can't start) — not for ambiguous findings. Ambiguous findings are FAIL. "When in doubt, FAIL."

**The simplify skill:** Post-implementation, a 3-agent parallel review covers reuse (find existing utilities), quality (redundant state, copy-paste, leaky abstractions), and efficiency (N+1 patterns, missed concurrency, memory leaks). Findings are fixed, not argued with.

**The verify skill:** Runtime-observation-only verification. Tests and typechecks are CI's job. The agent must reach the application surface (CLI, API endpoint, browser, package boundary) and capture evidence from there.

**Worker protocol:** Workers are required to simplify, run tests, test e2e, commit, create PR, and report a PR URL. The coordinator tracks progress via structured status table.

### Multi-Agent Architecture

Claude Code implements a rich multi-agent architecture with several distinct patterns:

**Coordinator / Worker pattern:** The `/batch` command exemplifies this — a coordinator agent plans work, decomposes into 5-30 independent units, and spawns parallel workers in isolated git worktrees. Workers cannot spawn further sub-agents, must follow a fixed protocol (simplify → test → e2e → commit → PR → report).

**Specialist sub-agents:** Named specialist types (Explore, Plan, Verification Specialist, Security Monitor, General Purpose, Worker Fork) each have tailored permissions (Explore and Plan are strictly read-only; Verification Specialist can write to /tmp only; Worker Fork executes without further delegation).

**Fork / join pattern:** The Agent tool supports both fresh agents (with `subagent_type`, zero context, needs full briefing) and forks (inherit parent cache, prompt is a directive). Forks are preferred for research; fresh agents for independent review. Completion arrives as a user-role notification — never fabricated by the parent.

**Swarm / team pattern:** The TeammateTool and SendMessageTool support multi-agent teams with coordination, task assignment, and shutdown protocols. Team coordination reminders are injected during swarm operations.

**Security monitor overlay:** For autonomous operation contexts, a security monitor agent evaluates each action against block/allow rules before execution — acting as a runtime policy enforcement layer independent of the main agent.

**Plan mode multi-agent exploration:** In 5-phase plan mode, the main agent spawns parallel Explore agents (up to a configurable maximum) for codebase exploration, then parallel Plan agents for design from different perspectives, before synthesizing and presenting the plan.

## Areas for Deep Analysis

### Assumption-Rich Files

1. **`system-prompts/system-prompt-executing-actions-with-care.md`** — Encodes a rich theory of reversibility and blast radius. Assumes agents can reliably classify actions as reversible vs. irreversible, local vs. shared. The scope-matching rule ("authorization stands for the scope specified, not beyond") embeds significant assumptions about how authorization generalizes.

2. **`system-prompts/agent-prompt-verification-specialist.md`** — Opens with explicit statement that LLMs are bad at verification. Assumes adversarial probing is the correct antidote. Embeds assumptions about what constitutes "evidence" (execution output, not code reading) and when PARTIAL is legitimate.

3. **`system-prompts/agent-prompt-security-monitor-for-autonomous-agent-actions-first-part.md`** — Assumes a specific threat model (prompt injection, scope creep, accidental damage) and that a separate LLM evaluator can reliably detect these. The "questions are not consent" rule embeds strong assumptions about what constitutes authorization.

4. **`system-prompts/system-prompt-fork-usage-guidelines.md`** — Assumes the "will I need this output again" criterion reliably guides fork vs. inline decisions. Assumes forks sharing prompt cache is a sufficient efficiency justification. Forbidding mid-flight peek assumes completion notifications are reliable and timely.

5. **`system-prompts/system-reminder-plan-mode-is-active-5-phase.md`** — Multi-agent planning assumes parallel exploration produces complementary, not redundant, coverage. Assumes Plan agents with different "perspectives" produce meaningfully differentiated plans. The 5-phase structure assumes plan quality improves with phasing.

6. **`system-prompts/system-prompt-writing-subagent-prompts.md`** — "Never delegate understanding" assumes the coordinator can always synthesize before delegating. This creates a bottleneck assumption: the coordinator must have sufficient context to write a fully-specified prompt.

7. **`system-prompts/agent-prompt-batch-slash-command.md`** — Assumes work can be decomposed into 5-30 independent units that are "independently implementable in isolated git worktrees." This is a strong assumption about codebase decomposability.

8. **`system-prompts/agent-prompt-dream-memory-consolidation.md`** — Assumes session transcripts contain the right signal for long-term memory. Assumes a 4-phase consolidation protocol reliably prevents memory bloat while preserving important facts.

9. **`system-prompts/system-prompt-auto-mode.md`** — Assumes "reasonable assumptions" is a well-defined category that agents can reliably identify. The boundary between "low-risk" and "destructive" work is left to agent judgment.

10. **`system-prompts/skill-verify-skill.md`** — Assumes verifier skills, run skills, and cold-start procedures are a sufficient hierarchy for reaching any application surface. The "BLOCKED — no runtime surface" category assumes all changes have an observable surface.

11. **`system-prompts/system-prompt-doing-tasks-no-premature-abstractions.md`** — Assumes "three similar lines is better than a premature abstraction" is a reliable heuristic. Embeds a specific philosophy about when abstraction is warranted.

12. **`system-prompts/agent-prompt-conversation-summarization.md`** — Assumes the 9-section structured format captures everything needed to resume work without context loss. The "verbatim quotes" requirement for next step assumes exact wording prevents task drift.

### Pattern-Rich Files

1. **`system-prompts/skill-simplify.md`** — Encodes the 3-agent parallel review pattern: reuse agent, quality agent, efficiency agent. Each agent has a detailed checklist of anti-patterns specific to its domain. This is a reusable post-implementation QA pattern.

2. **`system-prompts/agent-prompt-batch-slash-command.md`** — Encodes the full coordinator/worker orchestration pattern with phase gates (plan approval before worker spawn), parallel execution in isolated worktrees, progress tracking via status table, and structured reporting.

3. **`system-prompts/system-prompt-subagent-delegation-examples.md`** — Concrete examples of correct and incorrect delegation patterns. The "give status, not a guess" pattern when user asks mid-wait is a specific anti-hallucination technique.

4. **`system-prompts/system-reminder-plan-mode-is-active-5-phase.md`** — Multi-phase planning pattern with explicit phase gates, parallel agent spawning within phases, and mandatory ExitPlanMode as the only valid approval mechanism.

5. **`system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md`** — Git safety pattern: parallel pre-commit information gathering, staged-file hygiene (specific files not `git add .`), HEREDOC commit messages, sequential verification, NEVER amend after hook failure.

6. **`system-prompts/agent-prompt-verification-specialist.md`** — Adversarial testing pattern: scan parent's conversation for claims and shortcuts before verifying, apply type-specific verification strategies, require at least one adversarial probe, structured output format with exact commands and copy-pasted output.

7. **`system-prompts/agent-prompt-dream-memory-consolidation.md`** — Memory consolidation pattern: orient on existing, gather new signal (daily logs > contradicted memories > transcript grep), merge into topic files, prune index. The "grep narrowly, don't read whole files" instruction is a specific efficiency pattern.

8. **`system-prompts/tool-description-todowrite.md`** (2037 tks) — TodoWrite lifecycle pattern: create todos before work, update status during, clean up after. The "NEVER mention this reminder to the user" rule (in the system-reminder-todowrite-reminder) is a meta-pattern about invisible scaffolding.

9. **`system-prompts/skill-verify-skill.md`** — Surface-first verification pattern: establish the full diff range first, identify the change surface, find a handle (verifier skill > run skill > cold start), drive the surface directly, capture evidence.

10. **`system-prompts/system-prompt-learning-mode.md`** — Scaffolded contribution pattern: complete surrounding infrastructure first, insert TODO(human) placeholder, make structured "Learn by Doing" request, wait for human implementation, share one connecting insight (not praise).

11. **`system-prompts/agent-prompt-session-memory-update-instructions.md`** — Session memory update pattern: write to summary.md during conversation, structured format with key decisions, errors, open questions.

12. **`system-prompts/system-prompt-skillify-current-session.md`** (1882 tks) — Session-to-skill extraction pattern: converts the current session's workflow into a reusable skill definition.

### Interception-Rich Files

1. **`system-prompts/agent-prompt-security-monitor-for-autonomous-agent-actions-first-part.md`** — Highest density of interception logic. BLOCK/ALLOW rule evaluation, composite action analysis, written-file-execution inheritance, sub-agent delegation attack prevention, classifier bypass detection, "questions are not consent" rule.

2. **`system-prompts/system-prompt-executing-actions-with-care.md`** — Core safety interception: reversibility/blast-radius classification, confirmation-before-action defaults, scope-matching rule. The "do not use destructive actions as a shortcut" rule is a specific obstacle-handling interception.

3. **`system-prompts/system-reminder-plan-mode-is-active-5-phase.md`** — Mode-level interception: "supercedes any other instructions you have received." Hard prohibition on edits (except plan file), non-readonly tool use, or system changes while in plan mode.

4. **`system-prompts/agent-prompt-verification-specialist.md`** — Self-interception design. The "RECOGNIZE YOUR OWN RATIONALIZATIONS" section lists specific excuses agents make and instructs the agent to do the opposite. Extremely rare explicit anti-pattern listing within a prompt.

5. **`system-prompts/tool-description-bash-git-commit-and-pr-creation-instructions.md`** — Git safety protocol with NEVER-rules: never update git config, NEVER force-push main, NEVER skip hooks, NEVER commit unless explicitly asked, NEVER use `git add -A` or `git add .` for staging.

6. **`system-prompts/system-prompt-auto-mode.md`** — Auto mode hard floor: even with full autonomy granted, data destruction and production system modification still require explicit confirmation. Explicit prohibition on data exfiltration and posting to chat platforms without direction.

7. **`system-prompts/agent-prompt-explore.md`** — Read-only mode interception. STRICTLY PROHIBITED list includes Write, touch, mkdir, rm, cp, mv, git add, git commit, npm install, pip install, redirect operators, heredocs. Model has disallowedTools list (Agent, ExitPlanMode, Edit, Write, NotebookEdit).

8. **`system-prompts/system-reminder-malware-analysis-after-read-tool-call.md`** — Injected after every Read call. CAN analyze malware, MUST refuse to improve or augment it. This reminder's presence in every Read response makes it the most frequently triggered interception.

9. **`system-prompts/system-prompt-doing-tasks-no-premature-abstractions.md`** and related "doing tasks" fragments — Interception cluster: no abstractions for one-time use, no compatibility hacks (delete unused code instead), no unnecessary error handling for impossible scenarios, no unnecessary additions beyond what was asked, no time estimates, no proactive documentation files.

10. **`system-prompts/agent-prompt-security-review-slash-command.md`** — Tool restriction via `allowed-tools` frontmatter: limits security review agent to only `Bash(git diff:*)`, `Bash(git status:*)`, `Bash(git log:*)`, `Bash(git show:*)`, `Bash(git remote show:*)`, Read, Glob, Grep, LS, Task. Per-agent tool allowlisting.

11. **`system-prompts/system-prompt-fork-usage-guidelines.md`** — Fork discipline interceptions: "Don't peek" (never read fork output mid-flight), "Don't race" (never fabricate or predict fork results), forks must not set `model` (cache sharing constraint).

12. **`system-prompts/system-prompt-agent-thread-notes.md`** — Agent thread behavioral constraints: only absolute file paths (cwd resets between bash calls), no emojis, no colon before tool calls, code snippets only when "exact text is load-bearing."

## Notes and Caveats

**Extraction methodology limitations:** These prompts are extracted from compiled JavaScript, not from Anthropic's source. Template variables (e.g., `${BASH_TOOL_NAME}`, `${PLAN_V2_EXPLORE_AGENT_COUNT}`) appear as literal strings — their runtime values and the conditional logic that selects which prompt fragments to include are not visible. Actual token counts per session will differ from the per-file counts based on which fragments are activated.

**Conditional assembly not fully observable:** The main system prompt is assembled from ~110 fragments based on environment, mode, tools available, platform, and configuration. The full combinatorial space of what prompt is active in any given session cannot be determined from the extracted files alone. The analysis above treats each file as if it were always active, which overstates coverage.

**Version snapshot:** Analysis is based on v2.1.89 (March 31, 2026). The CHANGELOG tracks 138 versions since v2.0.14, with frequent prompt changes. Some behavioral patterns may be recent additions or replacements of prior approaches.

**No runtime behavior data:** This analysis is based entirely on the prompt text. How the model actually responds to these instructions — which NEVER-rules are reliably followed, which heuristics produce the intended behavior — cannot be determined without empirical testing.

**Data files are reference material, not instructions:** The 27 data-* files are embedded documentation (API references, SDK patterns, model catalogs). They describe Anthropic's products to the agent but do not encode behavioral assumptions about agents in the same way as system prompts. They are rich signal for what Claude Code is designed to help build, but lower priority for assumption/pattern/interception analysis.

**Swarm/team features may be experimental:** TeammateTool, SendMessageTool, and team coordination prompts appear to be a newer or less-mature subsystem. The "swarm" terminology and the relatively small token counts of team-coordination reminders suggest this is an area of active development rather than a settled architecture.
