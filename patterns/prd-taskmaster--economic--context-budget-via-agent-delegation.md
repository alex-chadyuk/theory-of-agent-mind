# Pattern: Context Budget via Agent Delegation

## Metadata
- **Framework**: PRD-Taskmaster
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: strongly-recommended (in `CLAUDE.md.template`)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: templates/CLAUDE.md.template
- **Lines**: 411-430
- **Quote**:
> ### Context Optimization
>
> **Strategies:**
>
> 1. **Use agents for exploration** - Keep main context for implementation
> 2. **Read files once** - Cache information, don't re-read
> 3. **Use PROJECT_INDEX.json** - If available, leverage it
> 4. **Minimize context** - Only read what's needed
> 5. **Agent parallelization** - Multiple agents = distributed context
>
> **Example efficient workflow:**
>
> ```bash
> # 1. Use Explore agent to understand codebase (saves main context)
> Task: "Find authentication patterns" (Explore agent)
>
> # 2. Synthesize findings in main context (minimal)
> # 3. Write tests (main context)
> # 4. Implement feature (main context)
> # 5. Use blind-validator to validate (saves main context)
> /blind-validator .taskmaster/docs/prd.md
> ```

### Additional Occurrences
- `templates/CLAUDE.md.template:181-248` — names four agent types as Task-tool delegates: `blind-validator` (lines 181–199), `Explore` (lines 201–219), `general-purpose` (lines 221–234), `research-squadron` (lines 236–248). Each is paired with a "When to use" clause that frames delegation as a context-budget decision.
- `templates/CLAUDE.md.template:250-256` (Agent Best Practices):
  > *"1. Use agents proactively - Don't wait to be blocked / 2. Specify thoroughness - Match effort to task complexity / 3. Trust agent output - agents are specialized, their results are reliable / 4. Parallelize when possible - Launch multiple agents in single message / 5. Review agent reports - Synthesize findings before implementing"*
- `templates/CLAUDE.md.template:298-318` (Parallel Tool Calls):
  > *"Always parallelize when possible - faster execution, better efficiency."*
- `templates/CLAUDE.md.template:217-219` — Explore agent's three thoroughness levels parameterized by *time budget*:
  > *"quick - Basic search (< 30 seconds) / medium - Moderate exploration (1-2 minutes) / very thorough - Comprehensive analysis (3-5 minutes)"*
- `templates/CLAUDE.md.template:386-390` — Direct-tools list (Read, Write, Edit, Grep, Glob, Bash) for "simple file reads, single grep/glob patterns, straightforward implementations" — the "don't delegate" path.
- `templates/CLAUDE.md.template:597` — Never Do: "Use agents for simple tasks" — explicit interception of over-delegation.

## Pattern Description

PRD-Taskmaster's `CLAUDE.md.template` (which becomes the host project's persistent workflow guide at Step 10.5) treats main-context tokens as a **scarce resource** that should be budgeted explicitly. The strategy is to delegate context-heavy work to sub-agents, keeping the main agent's context window focused on implementation and synthesis.

The pattern has four economic levers:

1. **Delegation by context cost**: agents are recommended for "large codebase exploration", "multi-step research", "validation (blind-validator)", "parallel exploration (research-squadron)" — all activities that would consume substantial main-context tokens if done in-thread.
2. **Direct tools for cheap operations**: Read/Write/Edit/Grep/Glob/Bash for "simple file reads, single grep/glob patterns, straightforward implementations" — the operations whose context cost is low enough that delegation overhead would dominate.
3. **Time-budget parameterization for Explore**: thoroughness levels are denominated in *seconds-to-minutes*, not in tokens or quality. This collapses three economic dimensions (token cost, latency, output quality) into a single user-facing time budget.
4. **Parallelization as cost amortization**: multiple sub-agents launched simultaneously distribute context cost across parallel workers. The "Always parallelize when possible" rule treats parallel-tool-call as a default rather than an opt-in optimization.

The pattern's "Never Do" rule — "Use agents for simple tasks" — is the framework's anti-over-delegation interception. Sub-agent invocation has a fixed overhead (spawn, prompt, ingest result); delegating a single grep is negative-EV. The framework intercepts this failure mode explicitly.

The "Trust agent output" rule (best practice #3) is economically significant: it tells the main agent not to re-verify sub-agent results in main context. This is what makes delegation a true context-budget save — the main agent reads a synthesized summary, not raw evidence.

## Underlying Theory

The framework treats **main-context tokens as a finite, depletable budget** rather than as effectively-unlimited working memory. Three sub-beliefs operate:

1. **Context degrades with size**: a main agent that has read 200KB of codebase exploration is worse at implementation than a main agent that received a 2KB synthesis from a sub-agent. This is the framework's implicit `degradation-profile` belief.
2. **Sub-agents have isolated contexts**: a sub-agent's exploration does not pollute the main agent's working memory. Distribution is the mechanism for total-context-budget expansion.
3. **Synthesis quality is high enough**: sub-agents reliably produce summaries that capture the load-bearing information without significant loss. Without this belief, "Trust agent output" would be reckless.

The *time-budget* parameterization for Explore (`quick / medium / very thorough` denominated in seconds) is the framework's substitute for explicit token budgeting. Time correlates with context consumption, and time is more user-comprehensible. The framework collapses the user-facing economic interface to "how patient are you?" rather than "how many tokens?".

The framework's choice to **inject this strategy into the host project's `CLAUDE.md`** (rather than only into the skill body) is itself an economic statement: PRD-Taskmaster believes context-budget discipline should outlive its own execution, applying to all subsequent agent work in the project.

## Mechanism

### Structure

**Decision rule (when to delegate vs. direct tool):**

| Operation type | Recommended path | Reason |
|---|---|---|
| Large codebase exploration | Task → Explore agent | Saves main context |
| Multi-step research | Task → general-purpose agent | Distributes context |
| Validation against PRD | Task → blind-validator agent | Validator works without seeing implementation (clean context) |
| Parallel exploration of multiple areas | `/agents:research-squadron` | Multi-context distribution |
| Single file read | Direct `Read` | Delegation overhead exceeds saving |
| Single grep | Direct `Grep` | Same |
| Implementation | Main context | Cannot be delegated (the agent IS the implementer) |

**Time-budget tier (Explore agent):**
- `quick` — < 30 seconds — basic search.
- `medium` — 1–2 minutes — moderate exploration.
- `very thorough` — 3–5 minutes — comprehensive analysis.

**Parallelization rule:**
- Independent reads / searches / commands → run concurrently.
- Dependent operations → sequential.
- Default disposition: parallelize unless dependency exists.

### Enforcement

- **Injected into host project's `CLAUDE.md`** at Step 10.5, where Claude Code reads it on every session in that project.
- **"Never Do" list** (`templates/CLAUDE.md.template:591-600`) provides explicit guardrails: "Use agents for simple tasks" is item 6.
- **No mechanical enforcement**: the rules are advisory once written into `CLAUDE.md`. The host agent reads them as guidance, not as hooks.
- **Step 10.5 itself is gated** by an Glob check (`SKILL.md:217`): "If [CLAUDE.md] exists, skip." — the framework respects existing user customization, declining to overwrite.

### Variations

- **Codex parity** (`templates/CLAUDE.md.template:27-48`): identical content can be copied to `codex.md` for Codex hosts. Same context-budget strategy across platforms.
- **`PROJECT_INDEX.json` leverage** (line 415) is mentioned as an alternative cheap-information source when available — the framework's acknowledgment that pre-built indices are even cheaper than agent exploration.
- **Main-context exception for implementation**: the framework explicitly preserves main-context for implementation work, even though that work consumes the most tokens. The reasoning: implementation cannot be cleanly delegated without losing the synthesis-judgment loop.

## Cross-References

### Relies On Assumptions
- **Main-context tokens are scarce** in a way that materially degrades performance.
- **Sub-agent synthesis is reliable** enough that "Trust agent output" is safe.
- **Sub-agent invocation has fixed overhead** that justifies the "don't delegate simple tasks" rule.
- **Parallel sub-agents do not interfere** with each other's context — i.e., they are truly isolated.
- **The host environment provides the named agents** (`blind-validator`, `Explore`, `general-purpose`, `research-squadron`). Phase 1 noted these are NOT bundled with the framework — the assumption is platform-provided.

### Protected By Interceptions
- **"Use agents for simple tasks"** in Never Do list (`templates/CLAUDE.md.template:597`) — direct interception of over-delegation.
- **"Trust agent output"** (`templates/CLAUDE.md.template:254`) — interception of redundant re-verification (which would consume main context).
- **"Read files once - Cache information, don't re-read"** (`templates/CLAUDE.md.template:413`) — interception of context-wasteful re-reads.

### Composes With Patterns
- **Codification context-budget trade** (`prd-taskmaster--economic--codification-context-budget-trade.md`) — same principle (token budget as scarce) applied at the skill-body level.
- **Uniform model allocation absence** (`prd-taskmaster--economic--uniform-model-allocation-absence.md`) — agent delegation substitutes for model tiering: instead of cheaper models, use isolated sub-agents.
- **Three-layer verification stack** (`prd-taskmaster--economic--three-layer-verification-stack.md`) — `blind-validator` agent at Layer 3 is delegated specifically for context-isolation reasons (to validate without seeing implementation).

### Instances Across Frameworks
- **Claude Code's plan mode** uses parallel exploration agents for the same context-budget reason; Claude Code formalizes this as a mode rather than a guideline.
- **BMAD's specialized agents** (PM, Architect, PO, Dev, etc.) are an even stronger version — agents are persistent role identities, not just delegation targets.
- **Get-Shit-Done's research-squadron / Explore** agents are explicitly the same delegation pattern; CLAUDE.md.template references suggest PRD-Taskmaster expects these specific agents to be present.
- **Spec Kit** does not formalize context-budget delegation in this way; it relies on artifact-graph traversal as its context-management strategy.
- **Superpowers** has comparable agent-delegation patterns but with different naming; the "use agents for X" pattern recurs across multiple frameworks.

### Theory Linkage
This pattern is PRD-Taskmaster's **externalization-theory** instrument at the execution layer: cognition is distributed across sub-agent contexts (prosthetic cognition) rather than concentrated in main context (cognition-in-context). It pairs with the codification pattern (which externalizes mechanics into Python) — both reflect the framework's preference for distributing cognitive load away from the main agent's prompt.

## Economic Attributes
- **Cost Tier**: medium. Sub-agent invocation has nontrivial fixed cost (spawn + prompt + result-ingest). The pattern pays off only when the delegated work is large enough that main-context savings exceed the overhead.
- **When to Skip**: For operations the framework considers "simple": single file reads, single greps, straightforward implementations. The "Never Do: Use agents for simple tasks" rule formalizes the skip condition.
- **Tradeoff**: Buys main-context preservation (reduced degradation, longer effective working memory) at the price of (1) sub-agent invocation overhead, (2) loss of fine-grained inspection (sub-agent reads what it reads; main agent doesn't see it directly), (3) dependence on host-provided agents that are not bundled. Reveals an authorial belief that **context degradation is a real cost** worth managing explicitly, and that **parallel isolated contexts** are a more scalable strategy than one large context.
