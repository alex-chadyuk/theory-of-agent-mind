# Pattern: Phase-Gated Decomposition

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: cognitive
- **Pattern Type**: decomposition
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-reminder-plan-mode-is-active-5-phase.md
- **Lines**: 25-58
- **Quote**:
> ### Phase 1: Initial Understanding
> Goal: Gain a comprehensive understanding of the user's request by reading through code and asking them questions. Critical: In this phase you should only use the Explore subagent type.
>
> ### Phase 2: Design
> Goal: Design an implementation approach.
> Launch Plan agent(s) to design the implementation based on the user's intent and your exploration results from Phase 1.
>
> ### Phase 3: Review
> Goal: Review the plan(s) from Phase 2 and ensure alignment with the user's intentions.

### Additional Occurrences

**Batch command decomposition** (system-prompts/agent-prompt-batch-slash-command.md, lines 29-35):
> Break the work into 5–30 self-contained units. Each unit must:
> - Be independently implementable in an isolated git worktree (no shared state with sibling units)
> - Be mergeable on its own without depending on another unit's PR landing first
> - Be roughly uniform in size (split large units, merge trivial ones)

**Verification Specialist scan-first** (system-prompts/agent-prompt-verification-specialist.md, lines 31-37):
> Before verifying anything:
> 1. Find every Edit/Write/NotebookEdit tool_use block. That's your file list.
> 2. Look for claims ("I verified...", "tests pass", "it works"). These need independent verification.
> 3. Look for shortcuts ("should be fine", "probably", "I think"). These need extra scrutiny.

**Debugging skill phases** (system-prompts/skill-debugging.md, lines 44-49):
> 1. Review the user's issue description
> 2. The last ${LOG_LINE_COUNT} lines show the debug file format. Look for [ERROR] and [WARN] entries, stack traces, and failure patterns across the file
> 3. Consider launching the ${CLAUDE_CODE_GUIDE_SUBAGENT_NAME} subagent to understand the relevant Claude Code features
> 4. Explain what you found in plain language
> 5. Suggest concrete fixes or next steps

## Pattern Description

Claude Code decomposes nearly every multi-step task into an explicit numbered phase sequence before any action is taken. The phases are not advisory — they are structurally enforced via mode locks (plan mode prevents edits while in phases 1-3), tool restrictions (Explore agents cannot write; Plan agents cannot edit), and terminal conditions (ExitPlanMode is the only valid way to complete the planning workflow). Each phase has a stated goal and a restricted tool set, creating a forced sequencing of understanding → design → review → present.

The batch orchestration variant applies the same logic at the codebase level: decompose a large change into 5-30 independent units before spawning any workers. The decomposition itself is a first-class planning output, not a mental model.

## Underlying Theory

LLMs tend to conflate understanding with doing. Without enforced phases, an agent that receives a task begins generating implementation immediately, before establishing what the task actually requires. The phase structure intercepts this by making phases semantically distinct (understand vs. design vs. review) and enforcing different tool permissions in each phase — you cannot edit code in Phase 1 because Explore agents have no write tools.

The theory predicts that premature implementation produces work that does not match the user's intent and requires expensive rework. Decomposition before implementation is a direct counter to "premature action," which Claude Code's framework report identifies as the first of its ten primary failure modes.

## Mechanism

### Structure
Plan mode 5-phase sequence:
1. Phase 1: Understand (Explore agents only, read-only, parallel up to N agents)
2. Phase 2: Design (Plan agents, read-only, 1-N agents, different perspectives)
3. Phase 3: Review (main agent reads critical files, clarifies via AskUserQuestion)
4. Phase 4: Question clarification (optional, user input)
5. Phase 5: ExitPlanMode (only valid completion mechanism)

Batch decomposition:
1. Enter plan mode
2. Research scope with subagents
3. Decompose into 5-30 independent units with uniform sizing
4. Determine e2e test recipe
5. Write plan with verbatim worker instructions
6. ExitPlanMode for approval
7. Only then spawn workers

### Enforcement
- Plan mode system reminder opens: "This supercedes any other instructions you have received."
- Explore agents have `disallowedTools: [Agent, ExitPlanMode, Edit, Write, NotebookEdit]`
- Plan agents have the same disallowed list
- ExitPlanMode is the ONLY mechanism for requesting plan approval; text questions are forbidden
- "Do not stop unless it's for [AskUserQuestion] or [ExitPlanMode]" — turn cannot end mid-phase

### Variations
- **5-phase plan mode**: full planning with parallel exploration and design agents
- **Iterative plan mode**: lighter variant (936 tokens vs 1297) for simpler tasks
- **Batch decomposition**: planning-phase produces a structured unit list + worker instructions
- **Verification scan-first**: Verification Specialist always starts with a conversation scan phase before any verification action
- **Debug skill phases**: 5-step debug workflow (log → scan → explain → suggest) is a simpler variant of the same pattern

## Cross-References

### Relies On Assumptions
- LLMs conflate understanding with doing and begin implementing prematurely without enforced separation
- Phase gate enforcement via tool restrictions is more reliable than instructing the agent to "plan before acting"
- Parallel exploration produces better coverage than sequential

### Protected By Interceptions
- Plan mode "supercedes any other instructions" eliminates overrides
- Explore/Plan agent tool disallowlists make phase violations technically impossible
- ExitPlanMode as the sole approval mechanism prevents approval via text hallucination

### Composes With Patterns
- fan-out/fan-in (parallel Explore and Plan agents within phases)
- review-gates (Phase 3 is a mandatory review before execution)
- sequential-reasoning (each phase builds on the previous phase's outputs)
- artifact-cascade (plan file output from Phase 2 feeds Phase 3 and worker prompts)

### Instances Across Frameworks
- **BMAD**: four-phase-lifecycle-pipeline uses similar phase separation
- **Get-Shit-Done**: plan-check-replan-loop is a simpler variant without parallel agents
- Claude Code's variant is more aggressive in tool-level enforcement of phase restrictions
