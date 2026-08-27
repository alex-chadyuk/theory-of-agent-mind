# Pattern: Metacognitive Progress-Line Protocol

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Domain**: cognitive
- **Pattern Type**: metacognition (with sequential-reasoning component)
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: ai-sdlc-plugin/agents/developer.md
- **Lines**: 137-159
- **Quote**:
> ## Your workflow
>
> For each major stage, emit a single progress line so the operator can follow along:
>
> ```bash
> echo "[ai-sdlc-progress] <stage>: <one-line status>"
> ```
>
> Stages and the status line each one should produce:
>
> 1. **plan** — Read the task description and acceptance criteria. Read referenced files. State your approach. Emit: `[ai-sdlc-progress] plan: <one-line approach>`
> 2. **implement** — Make the code changes. … Emit: `[ai-sdlc-progress] implement: <N files modified>`
> 3. **verify** — Run `pnpm build && pnpm test && pnpm lint && pnpm format:check` … Emit: `[ai-sdlc-progress] verify: build/test/lint/format clean`
> 4. **commit** — Stage only the files you intentionally modified … Emit: `[ai-sdlc-progress] commit: <sha-short> <subject>`
>
> > Steps 1-4 are the implementation arc. They are NOT the whole task. The task is not complete until you have ALSO performed the **Definition of Done** (rebase + push + open PR) described above. After step 4, immediately:
> >
> > Emit: `[ai-sdlc-progress] rebase: <status>`, `[ai-sdlc-progress] push: pushed <branch> to origin (--force-with-lease)`, and `[ai-sdlc-progress] pr: opened <url>`. These three lines are mandatory.

### Additional Occurrences

**Rebase-resolver** (`agents/rebase-resolver.md` lines 60-93): same `[ai-sdlc-progress] <stage>: <status>` convention for plan / fetch / rebase / resolve / verify / return stages.

**Execute slash command body** (`commands/execute.md` lines 340, 387, 505): logs progress with `[ai-sdlc-progress] Step <N>: …` prefix for each pipeline step.

**Orchestrator-tick** (`commands/orchestrator-tick.md`): `[orchestrator-tick] tick exited $TICK_EXIT` and similar progress lines.

**Operator visibility note** (`commands/execute.md` line 340):
> Watch for `[ai-sdlc-progress]` lines in the agent's tool output and surface them to the user as they appear.

## Pattern Description

Every subagent and slash command must emit **structured progress lines** at every major stage transition. The format is rigid:

```
[ai-sdlc-progress] <stage>: <one-line status>
```

or, in slash command bodies:

```
[ai-sdlc-progress] Step <N>: <one-line status>
```

The convention enables three concurrent goals:

1. **Operator visibility**: the operator can grep `[ai-sdlc-progress]` to see what the agent is doing right now, without reading the full transcript
2. **Stage commitment**: emitting a progress line commits the agent to having completed the named stage — the agent cannot later claim "I didn't really finish plan" if the plan progress line is in the log
3. **Audit trail**: the progress lines persist in the session log, providing a step-by-step record of what the agent did

The pattern is also a form of **structured self-monitoring**: by enumerating the stages and requiring a progress line per stage, the agent is forced to mentally check off each stage as it goes. The progress line acts as a metacognitive checkpoint — "have I done this stage well enough to emit a status line?"

For the developer agent, the mandatory progress lines are: `plan`, `implement`, `verify`, `commit`, **`rebase`**, **`push`**, **`pr`**. The bolded ones are explicitly named as "mandatory" because they are the Definition-of-Done deliverables that the agent's history shows it skipping (AISDLC-160, 161, 162).

## Underlying Theory

The framework's belief: **LLM agents are more reliable when their reasoning is segmented into named, externally-visible stages with explicit transitions.** Three motivating ideas:

1. **Externalised metacognition**: an agent's internal reasoning is not auditable. A progress line is. The convention transforms an internal monologue into an external trace.

2. **Stage commitment as anti-skip**: if the agent emits `[ai-sdlc-progress] commit: <sha>` but no `[ai-sdlc-progress] push: ...` line follows, both the agent and the operator know the push didn't happen. The visible absence of a progress line is itself a signal.

3. **Operator-in-the-loop tractability**: the operator can be a "supervisor" rather than a "co-author" when progress lines summarise the agent's actions. The operator doesn't need to read the diff; they can read the progress lines.

The convention composes with the **goal-backward DoD** — the mandatory progress lines for rebase / push / pr are the externalised goal-backward chain.

## Mechanism

### Structure

```
For each major workflow stage:
  Do the work
  echo "[ai-sdlc-progress] <stage>: <one-line summary>"

Standard stages (developer):
  plan        → "[ai-sdlc-progress] plan: <one-line approach>"
  implement   → "[ai-sdlc-progress] implement: <N files modified>"
  verify      → "[ai-sdlc-progress] verify: build/test/lint/format clean"
  commit      → "[ai-sdlc-progress] commit: <sha-short> <subject>"
  rebase      → "[ai-sdlc-progress] rebase: <status>"     [MANDATORY]
  push        → "[ai-sdlc-progress] push: pushed <branch> (--force-with-lease)"  [MANDATORY]
  pr          → "[ai-sdlc-progress] pr: opened <url>"      [MANDATORY]

Slash command bodies:
  [ai-sdlc-progress] Step <N>: <one-line status>

Operator surfaces:
  Watch for [ai-sdlc-progress] lines in tool output
  Surface them to the user as they appear
```

### Enforcement

- Each agent prompt enumerates the stages with explicit progress-line templates
- "These three lines are mandatory" for developer's rebase/push/pr is a literal rule
- The `[ai-sdlc-progress]` prefix is grep-able and unique to the framework
- The progress lines are emitted via `echo` (or `console.log` in TypeScript code), so they appear in tool output
- The slash command body explicitly tells the orchestrator to surface them to the operator
- The JSON envelope's return shape is *consistent with* the progress lines (e.g., `commitSha` must appear in both the `commit:` progress line and the return envelope)

### Variations

- **Developer**: 4 implementation stages + 3 DoD stages = 7 progress lines per run
- **Rebase-resolver**: 6 stages (plan / fetch / rebase / resolve / verify / return)
- **Slash command bodies**: `[ai-sdlc-progress] Step <N>: ...` with the step number from the pipeline
- **Orchestrator-tick**: `[orchestrator-tick] ...` prefix for the orchestrator's own progress
- **Pipeline-cli logger**: structured logging interface (`PipelineLogger`) that emits the same progress shapes in Tier 2

## Cross-References

### Relies On Assumptions
- LLM agents reliably emit prescribed echo statements when the prompt requires them
- Operators benefit from a uniform progress format across all agents
- Emitting a progress line acts as a metacognitive checkpoint
- The grep-able prefix is a reliable surface for operator tooling

### Protected By Interceptions
- The JSON envelope cross-validates the progress lines (e.g., `commitSha` in the envelope must match the `commit:` line)
- The pre-push hook verifies that the artifacts the progress lines claim are actually present
- The `validate-agent-output.ts` rejects envelopes whose claimed verifications don't match what the agent actually did

### Composes With Patterns
- `ai-sdlc--cognitive--goal-backward-definition-of-done` (the mandatory rebase/push/pr lines)
- `ai-sdlc--behavioral--json-envelope-contract` (envelope must match progress lines)
- `ai-sdlc--cognitive--step-0-15-pipeline-decomposition` (step numbers map to progress prefixes)
- `ai-sdlc--organizational--events-jsonl-audit-trail` (progress lines as a less formal cousin)

### Instances Across Frameworks
- **PRD-Taskmaster** has structured progress reporting but not the `[prefix]` convention
- **Claude Code** has TodoWrite for progress tracking but not the inline echo convention
- **Spec Kit** has explicit phase indicators but not per-stage progress lines
- **BMAD** has step files but not echo-based progress
- AI-SDLC's grep-able `[ai-sdlc-progress]` convention is a distinctive surface

### Theory Linkage
Serves **externalization-theory** (prosthetic-cognition end): the agent's metacognition is externalised to progress lines that the operator can consume. Also serves **compliance-theory** (persuasion + structure hybrid): the agent is asked to *demonstrate* completion of each stage via a progress line — the line becomes the commitment, which is both persuasive (commitment is a Cialdini lever) and structural (visible in the log).

## Economic Attributes
- **Cost Tier**: low (one echo per stage; negligible tokens)
- **When to Skip**: never — mandatory for every workflow stage
- **Tradeoff**: gains operator visibility + metacognitive checkpoints at the cost of consistent prefix discipline (agents must remember the format)
