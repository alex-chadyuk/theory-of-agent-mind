# Pattern: Agent-as-Context-Isolation (Blind-Validator and Sub-Agent Delegation)

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: organizational
- **Pattern Type**: context-injection
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/templates/CLAUDE.md.template`
- **Lines**: 163–177
- **Quote**:
> ## Agent Usage Guidelines
>
> ### When to Use Agents
>
> **Use agents to:**
> - **Reduce main context consumption** - Large codebases, extensive searches
> - **Validate independently** - Blind validation without implementation details
> - **Parallelize research** - Multiple exploration paths simultaneously
> - **Specialized analysis** - Deep dives into specific areas
>
> **Don't use agents for:**
> - Simple file reads (use Read tool directly)
> - Quick searches (use Grep/Glob directly)
> - Single-step tasks (overhead not worth it)

### Additional Occurrences
- `prd-taskmaster/templates/CLAUDE.md.template:181–199` — Blind-Validator Agent: "Validate implementation against PRD without seeing code". The "without seeing code" property is the agent-as-context-isolation primitive.
- `prd-taskmaster/templates/CLAUDE.md.template:202–248` — Explore / General-Purpose / Research-Squadron agent guidelines, all framed as "reduce main context consumption" delegation.
- `prd-taskmaster/templates/CLAUDE.md.template:348–370` — Blind-Validator section: "Validate against requirements WITHOUT seeing implementation details... Prevents implementation bias... Catches requirement gaps".
- `prd-taskmaster/templates/CLAUDE.md.template:411–417` — "Use agents for exploration - Keep main context for implementation"; "Agent parallelization - Multiple agents = distributed context".
- `prd-taskmaster/templates/CLAUDE.md.template:419–430` — example efficient workflow: Explore agent → main context implementation → blind-validator agent.

## Pattern Description

The framework treats **sub-agent invocation as a context-isolation primitive**, not just as a delegation convenience. Sub-agents are used for two distinct goals that share the same mechanism:

1. **Context isolation for unbiased verification** (`blind-validator`): the validator agent is launched without access to the implementation code. This blindness is engineered structurally — the validator's prompt includes only the PRD and the running implementation as a black box. The isolation is the entire value proposition.

2. **Context offloading for budget management** (`Explore` / `general-purpose` / `research-squadron`): codebase exploration and multi-step research are delegated to sub-agents whose context absorbs the file reads, returning only synthesized results to main context. The main agent's context is preserved for implementation work.

The pattern's signature property is that **the sub-agent's context is intentionally distinct from the main agent's context**. This is not the same as "running a different model" or "delegating a task" — it specifically uses the harness-level context-isolation primitive provided by Claude Code's Task tool to engineer two cognitive failure modes out of the system:

- **Implementation-bias in verification** (defended by blind-validator's isolation).
- **Context-pressure degradation** (defended by exploration agents absorbing read-heavy work).

The framework's stance is that these two problems share a structural solution: launch a sub-agent with a controlled context, get back a digest. The decision tree for *when to use agents vs. direct tools* (`CLAUDE.md.template:166–177`) is the routing logic.

A subtler aspect: the framework also names "Trust agent output - agents are specialized, their results are reliable" (`CLAUDE.md.template:254`). This is an *epistemic stance* about sub-agent output: the main agent should not second-guess sub-agent results, because doing so would defeat the context-isolation purpose (the main agent re-reasoning over the sub-agent's input would re-merge the contexts).

## Underlying Theory

The framework's belief is that two distinct LLM failure modes share a structural solution:

1. **An agent that has seen the implementation cannot impartially verify it against spec.** The agent's interpretive frame is contaminated by its memory of writing the code. Even prompting it to "be objective" doesn't reset the frame. The structural defense is to use a *different agent* with no implementation context.

2. **An agent burns context on file reads, exploration, and search results, leaving less room for high-leverage reasoning.** The structural defense is to *offload* read-heavy work to a sub-agent and absorb only its summarized result.

These are different problems (bias vs. capacity), but the same primitive (context isolation) solves both. The framework's pattern recognizes this and uses sub-agents for both purposes.

The "Trust agent output" injunction is theoretically load-bearing: if the main agent re-derives the sub-agent's conclusions, it has effectively re-loaded the context the sub-agent absorbed, defeating the isolation. The pattern requires *epistemic deference* to the sub-agent's report.

The framework also acknowledges that sub-agents have overhead — "Don't use agents for: Simple file reads, Quick searches, Single-step tasks". The decision rule is: delegate when isolation/offloading value exceeds invocation overhead. The framework provides heuristics ("large codebases", "blind validation") rather than a formal cost model.

The pattern is implementation-agnostic at the framework level: PRD-Taskmaster *describes* sub-agent usage but does not *implement* `blind-validator` or `Explore` — both are assumed to exist in the host harness. This is the pattern's primary fragility: the entire context-isolation discipline depends on host-provided agents that PRD-Taskmaster does not control.

## Mechanism

### Structure

**Blind-validator invocation**:
1. Implementation work completes (RED → GREEN → REFACTOR).
2. Agent invokes `/blind-validator .taskmaster/docs/prd.md`.
3. Validator agent launches with: PRD content as input, no code visibility.
4. Validator runs the implementation as a black box (typically through a test harness or running process).
5. Validator reports pass/fail per acceptance criterion.
6. Main agent reads report; trusts result; uses it as the completion gate.

**Exploration delegation**:
1. Main agent encounters context-heavy task ("understand authentication patterns in this codebase").
2. Agent invokes Explore / general-purpose / research-squadron via Task tool.
3. Sub-agent's context absorbs file reads, greps, multi-file analysis.
4. Sub-agent returns digest (synthesized findings).
5. Main agent's context receives only the digest, not the raw input.

### Enforcement
- **Prompt-level**: `CLAUDE.md.template` provides decision rules for when to delegate.
- **"Trust agent output" injunction**: epistemic enforcement against re-deriving sub-agent results.
- **Decision rules** (use for / don't use for): structural heuristics with explicit thresholds.
- **No structural enforcement of context-isolation**: the framework cannot guarantee sub-agent context isolation at runtime; relies on harness behavior.

### Variations
- **Blind-validator** (verification): no code visibility; black-box testing only.
- **Explore agent** (codebase research): file-read and search heavy; returns digest.
- **General-purpose agent** (multi-step research): broader scope; multi-tool access.
- **Research-squadron** (parallel agents): multiple agents launched simultaneously for comprehensive coverage.

The four named agents represent four different *isolation goals*: blind-validator isolates *to* the spec; Explore isolates *to* the codebase; general-purpose isolates *to* the research task; research-squadron isolates *to* parallel workstreams.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--agent-capability--blind-validator-exists` (expected): the host harness provides this agent.
- `prd-taskmaster--agent-capability--task-tool-context-isolation` (expected): sub-agents launched via Task tool have isolated context.
- `prd-taskmaster--agent-capability--task-tool-available` (expected): the host harness provides Task or equivalent.
- `prd-taskmaster--llm-behavior--implementation-bias-in-verification` (expected): an agent that wrote code cannot impartially verify it.
- `prd-taskmaster--llm-behavior--context-pressure-degrades-quality` (expected): main context preservation produces better reasoning.

### Protected By Interceptions
- "Don't use agents for: Simple file reads, Quick searches, Single-step tasks" — `attention-director` against over-delegation that wastes invocation overhead.
- "Trust agent output - agents are specialized, their results are reliable" — `attention-director` against re-deriving (which would defeat isolation).
- Decision rules in `CLAUDE.md.template:166–177` — `behavioral-guardrail` for delegation choices.

### Composes With Patterns
- `prd-taskmaster--behavioral--verify-before-claim-blind-validator` — the verification-isolation instance.
- `prd-taskmaster--behavioral--context-hygiene-json-marshaling` — sub-agent delegation is the read-heavy variant of the same context-economy strategy.
- `prd-taskmaster--behavioral--test-first-tdd-cycle` — VALIDATE phase invokes blind-validator.
- `prd-taskmaster--organizational--parallel-safety-via-branch-isolation` — parallelism via sub-agents (research-squadron) shares the isolation primitive.

### Instances Across Frameworks
- **Claude Code**: Explore agents have no Edit/Write — direct platform-level analog. Claude Code is the platform PRD-Taskmaster builds on.
- **BMAD**: `bmad--organizational--persona-based-role-specialization` is similar in spirit (different personas have different scopes) but persona-based rather than context-isolation-based.
- **OpenSpec**: no equivalent.
- **Spec Kit**: relies on slash-command boundaries for context separation; less explicit isolation primitive.
- **Get-Shit-Done**: planner agent has dedicated context; closest analog at planning stage.

### Theory Linkage
Implements an **externalization-theory** position toward `prosthetic-cognition`: cognition is distributed across multiple isolated agent contexts, with the main agent acting as orchestrator-and-synthesizer.

Implements an **error-theory** position with `architectural` orientation: implementation-bias is treated as a structural problem (same agent context = same interpretive frame) and solved structurally (different agent contexts = different frames).

Implements a **compliance-theory** stance toward `structure-based`: blind verification is engineered via context isolation, not via persuasion ("be objective"). This contrasts with frameworks that use persuasion-based compliance ("review your own code carefully").

## Economic Attributes
- **Cost Tier**: medium — sub-agent invocation has overhead (separate model context, separate prompt processing). Net benefit positive only when isolation/offloading value exceeds invocation cost.
- **When to Skip**: simple file reads, quick searches, single-step tasks — explicitly enumerated.
- **Tradeoff**: per-invocation overhead in exchange for context budget preservation and bias-elimination. The framework's decision rules are heuristics; no formal cost model is provided.
