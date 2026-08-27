# Pattern: Context Window Pressure Management

## Metadata
- **Framework**: BMAD-METHOD
- **Domain**: cognitive
- **Pattern Type**: resource-estimation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md
- **Lines**: 27-29
- **Quote**:
> - **900-1600 tokens**: Optimal range for LLM consumption. Below 900 risks ambiguity; above 1600 risks context-rot in implementation agents.

### Additional Occurrences

**Token count check** (src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md, lines 19-23):
> Token count check (see SCOPE STANDARD). If spec exceeds 1600 tokens:
>    - Show user the token count.
>    - HALT and ask human: `[S] Split -- carve off secondary goals` | `[K] Keep full spec -- accept the risks`
>    - On **S**: Propose the split -- name each secondary goal. Append deferred goals to `{deferred_work_file}`. Rewrite the current spec for the narrowed scope.

**Party mode context limits** (src/core-skills/bmad-party-mode/SKILL.md, lines 112-114):
> As the conversation grows, you'll need to summarize prior rounds rather than passing the full transcript to each subagent. Aim to keep the "Discussion Context" section under 400 words -- a tight summary of what's been discussed, what positions agents have taken, and what the user seems to be driving toward. Update this summary every 2-3 rounds or when the topic shifts significantly.

**Step-file JIT loading** (src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md, lines 37-38):
> - **Just-In-Time Loading**: Only load the current step file
> - **Sequential Enforcement**: Complete steps in order, no skipping

**Quick-dev subagent distillation** (src/bmm-skills/4-implementation/bmad-quick-dev/step-02-plan.md, line 15):
> Investigate codebase. _Isolate deep exploration in sub-agents/tasks where available. To prevent context snowballing, instruct subagents to give you distilled summaries only._

**Diff size management** (src/bmm-skills/4-implementation/bmad-code-review/steps/step-01-gather-context.md, lines 53-56):
> Sanity check: if `{diff_output}` exceeds approximately 3000 lines, warn the user and offer to chunk the review by file group.

## Pattern Description

BMAD explicitly manages context window pressure through multiple mechanisms that recognize the finite capacity of LLM context windows and the quality degradation that occurs when they are overloaded:

1. **Token budgets**: Spec files have an optimal range (900-1600 tokens). Below 900 tokens risks ambiguity; above 1600 tokens risks "context-rot" in implementation agents. This is a precise, quantified assertion about the relationship between context size and implementation quality.

2. **Summary compression**: Party mode maintains discussion context under 400 words, compressing full transcripts into summaries every 2-3 rounds.

3. **JIT loading**: Step-file architecture loads only the current step, preventing context accumulation across workflow phases.

4. **Distilled summaries**: Subagents performing deep exploration must return distilled summaries, not raw findings, to prevent "context snowballing."

5. **Chunked review**: Diffs exceeding 3000 lines are offered for chunking to prevent review quality degradation.

## Underlying Theory

LLM performance degrades predictably as context window utilization increases. BMAD identifies a specific mechanism -- "context-rot" -- where implementation quality declines when the spec exceeds a threshold (1600 tokens) because the agent begins to lose track of requirements in the noise. Rather than treating context as unlimited, BMAD treats it as a finite resource that must be budgeted.

The 400-word summary limit for party mode and the 900-1600 token spec range represent empirically derived thresholds that balance information sufficiency against context pressure. These numbers suggest the framework designers tested different context sizes and found these to be the optimal operating points.

## Mechanism

### Structure
- Token counting at spec creation with user-facing split/keep decision
- 400-word summary limits for subagent context
- JIT step-file loading prevents context accumulation
- Subagent distillation prevents context snowballing
- 3000-line diff threshold with chunking option

### Enforcement
- HALT at token count threshold with mandatory human decision
- "Keep under 400 words" explicit limit for summaries
- "NEVER load multiple step files simultaneously" prevents context stacking
- "Instruct subagents to give you distilled summaries only" prevents raw data accumulation

### Variations
- **Spec-level**: Quantified token range (900-1600) with split/keep human decision
- **Party mode**: Word-based summary limit (400 words) with periodic compression
- **Step-file**: Architectural (physical file separation enforces JIT loading)
- **Code review**: Line-based diff threshold (3000 lines) with chunking offer
- **Subagent exploration**: Process-level (distilled summaries from subagents)

## Cross-References

### Relies On Assumptions
- LLM quality degrades as context window fills ("context-rot")
- There is an optimal information density range for specs (900-1600 tokens)
- Summaries preserve decision-relevant information while reducing context pressure
- Physical file separation is more reliable than instruction-based context management

### Protected By Interceptions
- Token count HALT prevents oversize specs from reaching implementation
- "NEVER load multiple step files" prevents context stacking
- Summary compression prevents conversation context from growing unboundedly
- Chunking offer prevents review quality degradation on large diffs

### Composes With Patterns
- Step-file sequential reasoning (JIT loading is the primary context management mechanism)
- HALT condition escalation (token count threshold triggers human decision)
- Anti-bias protocol (information asymmetry for review subagents also manages context)

### Instances Across Frameworks
- **Get-Shit-Done**: context-budget-estimation addresses context management but uses tiered depth levels rather than quantified token budgets
- **Superpowers**: No explicit context window management; relies on skill-level decomposition
- BMAD is unique in quantifying the optimal spec size range and naming "context-rot" as the specific failure mode
