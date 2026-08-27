# Pattern: Three-Layer Post-Implementation Review

## Metadata
- **Framework**: Claude Code
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/skill-simplify.md
- **Lines**: 18-54
- **Quote**:
> Use the ${AGENT_TOOL_NAME} tool to launch all three agents concurrently in a single message. Pass each agent the full diff so it has the complete context.
>
> ### Agent 1: Code Reuse Review
> [...] Search for existing utilities and helpers that could replace newly written code [...] Flag any new function that duplicates existing functionality. [...] Flag any inline logic that could use an existing utility
>
> ### Agent 2: Code Quality Review
> [...] Redundant state [...] Parameter sprawl [...] Copy-paste with slight variation [...] Leaky abstractions [...] Stringly-typed code [...] Unnecessary JSX nesting [...] Unnecessary comments
>
> ### Agent 3: Efficiency Review
> [...] Unnecessary work [...] Missed concurrency [...] Hot-path bloat [...] Recurring no-op updates [...] Unnecessary existence checks [...] Memory [...] Overly broad operations

### Additional Occurrences

**Worker protocol includes simplify** (framework report):
> Workers are required to simplify, run tests, test e2e, commit, create PR, and report a PR URL.

**Findings are fixed, not argued with** (skill-simplify.md, lines 53-55):
> Wait for all three agents to complete. Aggregate their findings and fix each issue directly. If a finding is a false positive or not worth addressing, note it and move on — do not argue with the finding, just skip it.

**Phase 1 establishes diff range** (skill-simplify.md, lines 10-16):
> Run `git diff` (or `git diff HEAD` if there are staged changes) to see what changed. If there are no git changes, review the most recently modified files that the user mentioned or that you edited earlier in this conversation.

## Pattern Description

The simplify skill implements a mandatory post-implementation quality pass using three parallel specialized review agents, each focused on a distinct failure category:

- **Agent 1 (Reuse)**: Finds existing utilities the implementation should have used. Prevents reinventing the wheel and fragmentation of similar logic across the codebase.
- **Agent 2 (Quality)**: Finds structural problems: redundant state, parameter sprawl, copy-paste with variation, leaky abstractions, stringly-typed code, unnecessary nesting, unnecessary comments.
- **Agent 3 (Efficiency)**: Finds performance problems: unnecessary work, missed concurrency, hot-path bloat, no-op updates in loops, TOCTOU anti-patterns, memory leaks, overly broad reads.

All three agents run concurrently. Each receives the full diff. This is a deliberate scope-separation with parallel execution: the three domains rarely overlap (a reuse finding is not an efficiency finding), so concurrent review produces non-redundant coverage at lower latency than serial review.

The "findings are fixed, not argued with" rule is an economic constraint on the review overhead: if the review produces a finding, the cost of debating it exceeds the cost of just fixing it (or skipping it with a note). Arguments about findings are themselves wasted work.

The worker protocol includes simplify as a mandatory step before testing, committing, or PR creation — it is not optional in the /batch workflow. This means every parallel worker in a /batch run applies three-layer review before its output becomes permanent.

## Underlying Theory

The framework's implicit claim: **post-implementation defects have asymmetric costs — fixing a reuse violation, quality problem, or efficiency issue before commit costs a fraction of the cost of fixing it after it enters the codebase and is depended upon by other code**.

The three categories correspond to three distinct failure modes that LLM-generated code reliably produces:
1. **Reuse failures**: LLMs write new code when existing utilities exist, because they don't exhaustively search the codebase before writing. The Reuse agent is a targeted search for this pattern.
2. **Quality failures**: LLMs generate redundant state, parameter sprawl, and copy-paste variation because they optimize for local correctness, not structural elegance. The Quality agent reviews for structural problems the main agent is unlikely to self-catch.
3. **Efficiency failures**: LLMs generate logically correct but wasteful code — unnecessary loops, sequential operations that could be parallel, unbounded data structures. The Efficiency agent reviews the same code from a performance lens the main agent is unlikely to apply.

The parallel execution model reflects the framework's theory that these three failure modes are independent: a reuse reviewer doesn't need to know about efficiency issues to identify duplicate code. Parallel review extracts independent signal simultaneously.

The worker protocol inclusion (simplify before testing) encodes another implicit claim: review before test is more efficient than test before review. If the code has a quality or efficiency problem, finding it before testing avoids running tests on code that will be changed.

## Mechanism

### Structure
1. **Phase 1**: Establish changed code (git diff or recently modified files)
2. **Phase 2**: Launch three review agents concurrently in one message, each receiving the full diff
   - Agent 1: search for existing utilities; flag new functions duplicating existing ones
   - Agent 2: check for 7 quality anti-patterns
   - Agent 3: check for 7 efficiency anti-patterns
3. **Phase 3**: Aggregate findings; fix each directly; skip false positives with note; do not argue

### Enforcement
- "Launch all three agents concurrently in a single message" — parallel execution is mandatory, not preferred
- Worker protocol: simplify is required before test/commit, not after
- "Do not argue with the finding, just skip it" — prevents review-process overhead from dominating fix overhead
- Each agent receives the full diff — prevents partial-context false positives

### Variations
- **Standalone invocation**: User can invoke `/simplify` independently after any implementation
- **Worker protocol**: simplify is embedded as step 1 of the worker execution protocol
- **No git changes**: falls back to "most recently modified files that the user mentioned" — review still proceeds without a diff
- **False positive handling**: explicitly acknowledged as a real case; skip with note, not argued

## Cross-References

### Relies On Assumptions
- Three review domains (reuse, quality, efficiency) are sufficiently independent for parallel review to produce non-redundant coverage
- Post-implementation review catches defects that the main implementation agent would not self-catch
- Fixing a finding costs less than debating it
- Worker protocol review-before-test ordering reduces wasted test cycles

### Protected By Interceptions
- "Do not argue with the finding" prevents analysis paralysis during review aggregation
- Concurrent launch requirement prevents serial review from doubling latency
- Full diff passed to each agent prevents partial-context false positives

### Composes With Patterns
- Parallelization ROI model (three parallel agents is the simplest application of parallelization at scale 3)
- Runtime verification (simplify runs before verify — review before test)
- Worker protocol (simplify as mandatory worker step before commit)

### Instances Across Frameworks
- **BMAD**: Three-layer adversarial review pattern (parallel Acceptance Auditor, Code Reviewer, Dependency Auditor) — same parallel-specialists structure applied to code review rather than code improvement
- Claude Code's simplify is distinct in being corrective (agents find and fix) vs. BMAD's review (agents find and report); also the three Claude Code domains (reuse, quality, efficiency) are different from BMAD's three domains (spec compliance, code quality, dependency risk)

## Economic Attributes
- **Cost Tier**: medium (three parallel sub-agents, each reading the full diff; Phase 3 implementation of fixes; total cost is roughly 3x single-agent review at similar latency due to parallelization)
- **When to Skip**: Not skippable in worker protocol. Standalone invocation is optional. If no git changes exist and no recently modified files are identifiable, the skill acknowledges this and terminates.
- **Tradeoff**: Gained: high-fidelity coverage across three independent failure domains before code enters the repo; defect detection before test cycles; pre-commit quality gate. Sacrificed: three agent calls per implementation cycle; Phase 3 fix implementation time. The framework's bet: the cost of post-commit quality issues (tech debt, refactor cost, test-on-broken-code cycles) exceeds the cost of the three-agent review.
