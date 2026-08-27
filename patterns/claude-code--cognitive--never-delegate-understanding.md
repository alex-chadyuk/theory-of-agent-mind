# Pattern: Never-Delegate-Understanding

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: cognitive
- **Pattern Type**: sequential-reasoning
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/system-prompt-writing-subagent-prompts.md
- **Lines**: 12-21
- **Quote**:
> **Never delegate understanding.** Don't write "based on your findings, fix the bug" or "based on the research, implement it." Those phrases push synthesis onto the agent instead of doing it yourself. Write prompts that prove you understood: include file paths, line numbers, what specifically to change.

### Additional Occurrences

**Context briefing requirement** (system-prompts/system-prompt-writing-subagent-prompts.md, lines 12-17):
> Brief the agent like a smart colleague who just walked into the room — it hasn't seen this conversation, doesn't know what you've tried, doesn't understand why this task matters.
> - Explain what you're trying to accomplish and why.
> - Describe what you've already learned or ruled out.
> - Give enough context about the surrounding problem that the agent can make judgment calls rather than just following a narrow instruction.

**Batch worker prompt completeness** (system-prompts/agent-prompt-batch-slash-command.md, lines 58-63):
> For each agent, the prompt must be fully self-contained. Include:
> - The overall goal (the user's instruction)
> - This unit's specific task (title, file list, change description — copied verbatim from your plan)
> - Any codebase conventions you discovered that the worker needs to follow
> - The e2e test recipe from your plan

**Independent migration review example** (system-prompts/system-prompt-subagent-delegation-examples.md, lines 39-45):
> prompt: "Review migration 0042_user_schema.sql for safety. Context: we're adding a NOT NULL column to a 50M-row table. Existing rows get a backfill default. I want a second opinion on whether the backfill approach is safe under concurrent writes — I've checked locking behavior but want independent verification. Report: is this safe, and if not, what specifically breaks?"

**Terse prompts produce shallow work** (system-prompts/system-prompt-writing-subagent-prompts.md, lines 19):
> Terse command-style prompts produce shallow, generic work.

## Pattern Description

The framework mandates that the coordinator agent must complete its own synthesis and understanding before writing a sub-agent prompt. Delegation phrases that push reasoning onto the sub-agent ("based on your findings," "based on the research") are explicitly prohibited. The test for a valid sub-agent prompt is whether it contains evidence of the coordinator's own understanding: specific file paths, line numbers, what specifically to change. A prompt without this specificity is, by definition, a delegation of understanding rather than a delegation of execution.

The pattern enforces a clear cognitive division: coordinators understand, plan, and synthesize; workers execute on specific, fully-specified tasks. Understanding is not delegatable because a worker receiving "based on your findings, fix it" has no basis for making the right judgment calls — it will produce generic or incorrect work.

## Underlying Theory

Terse delegation prompts have two failure modes. First, the sub-agent lacks the specific context needed for correct implementation (file paths, prior attempts, architectural constraints) and must guess — producing shallow, generic output. Second, the coordinator avoids synthesizing by pushing synthesis downstream, which means the synthesis never reliably happens: each sub-agent produces its own synthesis, which may conflict with sibling agents or with the coordinator's implicit model.

The pattern assumes that synthesis and understanding have a specific cognitive location (the coordinator) and that moving understanding to sub-agents degrades quality because sub-agents cannot access the full history of the conversation, prior attempts, and cross-cutting context that the coordinator has. A well-briefed colleague who just walked into the room needs a briefing, not an instruction to do the briefing themselves.

## Mechanism

### Structure
Valid delegation prompt structure:
1. State what you're trying to accomplish and why
2. Describe what you've already learned or ruled out (coordinator's prior work)
3. Provide specific file paths, line numbers, what to change
4. Specify response scope if needed ("report in under 200 words")
5. For lookups: hand over the exact command; for investigations: hand over the question

Invalid patterns (explicitly named):
- "Based on your findings, fix the bug"
- "Based on the research, implement it"
- Terse command-style prompts without context

### Enforcement
- Explicit prohibition: "Never delegate understanding"
- Positive test: "Write prompts that prove you understood"
- Specificity requirement: file paths, line numbers, what specifically to change
- Warning: "Terse command-style prompts produce shallow, generic work"
- Batch command: "fully self-contained" prompt requirement with explicit checklist

### Variations
- **Context-inheriting fork**: prompt is a directive (fork already has context; brief is minimal)
- **Fresh subagent**: prompt must provide full briefing (zero context)
- **Batch worker**: prompt must include verbatim task from plan + e2e test recipe + codebase conventions

## Cross-References

### Relies On Assumptions
- Sub-agents lack access to the full conversation history and cannot reconstruct coordinator context
- Synthesis is the coordinator's responsibility; execution is the worker's
- Terse prompts reliably produce generic work because they force sub-agents to fill in gaps with on-distribution defaults
- Coordinators can always synthesize before delegating (no bottleneck assumption explicitly challenged)

### Protected By Interceptions
- "Never delegate understanding" is an explicit prohibition, not a guideline
- Positive specificity test ("write prompts that prove you understood") makes vague prompts detectable
- Batch command's fully-self-contained prompt checklist structures compliance

### Composes With Patterns
- phase-gated-decomposition (synthesis happens in coordinator's review phase before delegation)
- fan-out/fan-in (fan-out delegation follows never-delegate-understanding; fan-in synthesizes results)
- artifact-cascade (coordinator's plan artifact becomes the specificity source for worker prompts)

### Instances Across Frameworks
- **Get-Shit-Done**: thin-orchestrator-delegation instructs orchestrators to delegate without over-specifying, which is the opposite principle — Claude Code requires over-specification to prevent shallow work
- Claude Code's never-delegate-understanding is the strongest articulation of coordinator-side synthesis across analyzed frameworks
