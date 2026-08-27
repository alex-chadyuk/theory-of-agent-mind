# Pattern: Artifact Cascade in Planning

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: organizational
- **Pattern Type**: artifact-cascade
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/agent-prompt-batch-slash-command.md
- **Lines**: 44-67
- **Quote**:
> 4. **Write the plan.** In your plan file, include:
>    - A summary of what you found during research
>    - A numbered list of work units — for each: a short title, the list of files/directories it covers, and a one-line description of the change
>    - The e2e test recipe (or "skip e2e because …" if the user chose that)
>    - The exact worker instructions you will give each agent (the shared template)
>
> 5. Call ExitPlanMode to present the plan for approval.
>
> ## Phase 2: Spawn Workers (After Plan Approval)
>
> Once the plan is approved, spawn one background agent per work unit using the Agent tool...
>
> For each agent, the prompt must be fully self-contained. Include:
> - The overall goal (the user's instruction)
> - This unit's specific task (title, file list, change description — copied verbatim from your plan)
> - Any codebase conventions you discovered that the worker needs to follow
> - The e2e test recipe from your plan (or "skip e2e because …")
> - The worker instructions below, copied verbatim

### Additional Occurrences

**Plan file reference** (system-prompts/system-reminder-plan-mode-is-active-5-phase.md, lines 18-20):
> A plan file already exists at [path]. You can read it and make incremental edits using the Edit tool.
> You should build your plan incrementally by writing to or editing this file.

**Worker output artifact** (system-prompts/agent-prompt-batch-slash-command.md, lines 73-80):
> As background-agent completion notifications arrive, parse the PR: <url> line from each agent's result and re-render the table

**Memory files as artifacts** (system-prompts/agent-prompt-dream-memory-consolidation.md):
> Synthesize what you've learned recently into durable, well-organized memories so that future sessions can orient quickly.

**Conversation summary artifact** (knowledge-base/frameworks/claude-code.md):
> 9-section structured summary preserves technical details, file paths, code snippets, user feedback, pending tasks

## Pattern Description

Claude Code implements a multi-stage artifact cascade: each phase of work produces a structured artifact that is consumed by the next phase. The plan file is the central artifact in the planning pipeline: Explore agents produce exploration findings → coordinator writes them into the plan file → Plan agents consume the plan file + produce design → coordinator synthesizes into the final plan file → workers receive their task specs verbatim from the plan file.

The "copied verbatim" instruction is significant: worker prompts must copy the task description directly from the plan, not paraphrase it. This preserves fidelity across the cascade — the task spec the worker receives is exactly what the coordinator planned, not a summarized or reworded version.

At a broader scale, the memory system is also an artifact cascade: session work → session memory files → Dream consolidation → topic memory files → memory file selector → injected into future sessions. The Dream agent reads session transcripts and logs as input artifacts and produces consolidated topic files as output artifacts.

## Underlying Theory

Information fidelity degrades with each transcription. An agent that paraphrases a task specification introduces reinterpretation. Over multiple hops (coordinator plans → coordinator writes prompt → worker reads prompt), cumulative paraphrasing can produce a worker that implements a subtly different task than was planned.

The "copied verbatim" rule eliminates this degradation for the highest-risk transcription: the coordinator-to-worker task specification. The plan file serves as a single source of truth that is not subject to paraphrasing — it is either copied directly or the coordinator edits the plan file before spawning workers.

The memory artifact cascade reflects a similar principle: session knowledge that degrades across sessions due to imprecise summarization becomes unreliable. The Dream protocol's focus on absolute dates, source-verified facts, and pruning of superseded entries maintains artifact fidelity over time.

## Mechanism

### Structure
Batch planning artifact cascade:
1. Phase 1: Explore agents produce exploration findings (in their responses)
2. Coordinator writes findings into plan file (persistent artifact)
3. Phase 2: Plan agents consume plan file + produce design recommendations
4. Phase 3: Coordinator synthesizes → updates plan file (final plan artifact)
5. ExitPlanMode: plan file presented to user for approval
6. Phase 4: Workers receive task specs copied verbatim from plan file
7. Workers produce PRs (output artifacts)
8. Coordinator aggregates PR URLs into status table (final artifact)

Memory artifact cascade:
1. Session work → auto-memory writes to topic files during session
2. Session end → session summary.md updated
3. Dream consolidation: session logs + transcripts → updated topic files
4. Next session: memory file selector → relevant topic files injected into context

### Enforcement
- "Copied verbatim from your plan" — explicit fidelity requirement for worker prompts
- Plan file is the only writable file during planning phases
- ExitPlanMode is the handoff mechanism between planning and execution
- Dream agent phase 1: orient before writing (read existing artifacts before creating new ones)

### Variations
- **Batch planning**: plan file → worker prompts (verbatim copy)
- **Memory cascade**: session logs → Dream → topic files → injected context
- **Conversation compaction**: active context → structured 9-section summary → resumed session

## Cross-References

### Relies On Assumptions
- Task specification fidelity degrades with each transcription/paraphrasing step
- The plan file as a single source of truth eliminates transcription errors in the coordinator-to-worker hop
- Memory artifacts that are properly maintained (no bloat, no contradictions) are reliable across sessions

### Protected By Interceptions
- "Copied verbatim" requirement prevents paraphrasing in the highest-risk transcription
- Plan file is the only writable file during planning (structural protection against ad-hoc modification)
- Dream agent orient phase prevents artifact duplication

### Composes With Patterns
- phase-gated-decomposition (artifacts gate phase transitions)
- fan-out/fan-in (plan file → worker prompts is the fan-out artifact; PR URLs → status table is the fan-in artifact)
- dream-memory-consolidation (memory artifact cascade is a long-running instance of this pattern)

### Instances Across Frameworks
- **BMAD**: artifact-cascade-context-chain uses similar downstream artifact dependency
- **Spec-Kit**: artifact-cascade uses spec artifacts that flow into implementation
- Claude Code's "copied verbatim" fidelity requirement and multi-level cascade (plan → worker, session → memory → context) are more explicit than other frameworks
