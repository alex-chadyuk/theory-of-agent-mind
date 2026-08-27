# Pattern: Decomposition Into Phases

## Metadata
- **Framework**: superpowers (v5.0.6)
- **Domain**: cognitive
- **Pattern Type**: decomposition
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-03-28

## Source Evidence

### Primary Source
- **File**: skills/systematic-debugging/SKILL.md
- **Lines**: 46-48
- **Quote**:
> ## The Four Phases
>
> You MUST complete each phase before proceeding to the next.

The four phases are: Root Cause Investigation, Pattern Analysis, Hypothesis and Testing, Implementation. Each is a distinct cognitive mode.

### Additional Occurrences

**Brainstorming checklist** (skills/brainstorming/SKILL.md, lines 22-31):
> You MUST create a task for each of these items and complete them in order:
>
> 1. **Explore project context** -- check files, docs, recent commits
> 2. **Offer visual companion** (if topic will involve visual questions)
> 3. **Ask clarifying questions** -- one at a time
> 4. **Propose 2-3 approaches** -- with trade-offs and your recommendation
> 5. **Present design** -- in sections scaled to their complexity
> 6. **Write design doc** -- save to docs/superpowers/specs/
> 7. **Spec self-review** -- quick inline check
> 8. **User reviews written spec**
> 9. **Transition to implementation** -- invoke writing-plans skill

**Writing-plans task granularity** (skills/writing-plans/SKILL.md, lines 38-44):
> **Each step is one action (2-5 minutes):**
> - "Write the failing test" - step
> - "Run it to make sure it fails" - step
> - "Implement the minimal code to make the test pass" - step
> - "Run the tests and make sure they pass" - step
> - "Commit" - step

**TDD Red-Green-Refactor** (skills/test-driven-development/SKILL.md, lines 50-68):
The TDD cycle decomposes implementation into discrete phases: RED (write failing test) -> verify RED -> GREEN (minimal code) -> verify GREEN -> REFACTOR -> verify still GREEN -> repeat.

**SDD per-task cycle** (skills/subagent-driven-development/SKILL.md, lines 42-84):
Each task decomposes into: dispatch implementer -> handle questions -> implementation -> spec review -> fix -> code quality review -> fix -> mark complete.

**Writing-skills TDD mapping** (skills/writing-skills/SKILL.md, lines 32-43):
> | TDD Concept | Skill Creation |
> |-------------|----------------|
> | **Test case** | Pressure scenario with subagent |
> | **Production code** | Skill document (SKILL.md) |
> | **Test fails (RED)** | Agent violates rule without skill (baseline) |
> | **Test passes (GREEN)** | Agent complies with skill present |
> | **Refactor** | Close loopholes while maintaining compliance |

**Scope decomposition for large projects** (skills/brainstorming/SKILL.md, lines 73-74):
> If the project is too large for a single spec, help the user decompose into sub-projects: what are the independent pieces, how do they relate, what order should they be built?

## Pattern Description

Every complex process in the framework is decomposed into a sequence of discrete, named phases. Each phase has a single cognitive mode (investigate, compare, hypothesize, implement, review) and explicit entry/exit criteria. The LLM must complete one phase before entering the next, and each phase has its own verification step.

The decomposition operates at multiple scales:
- **Macro**: The full development lifecycle is decomposed into brainstorm -> spec -> plan -> execute -> review -> finish
- **Meso**: Each skill decomposes its process into 4-9 ordered steps
- **Micro**: Implementation plans decompose tasks into 2-5 minute actions (write test, run test, write code, run code, commit)

The granularity principle is explicit: "Each step is one action (2-5 minutes)." This is the framework's answer to the question "how small should a phase be?" -- small enough that the LLM can hold the entire phase in its working context without losing track of the goal.

## Underlying Theory

LLMs lose coherence over extended multi-step reasoning. By decomposing complex tasks into discrete phases with explicit boundaries, the framework reduces each decision to a scope the LLM can handle reliably. The "2-5 minute" granularity for implementation steps suggests empirical tuning: this is the approximate scope at which LLM edits remain reliable.

The framework also uses decomposition to prevent premature convergence. By enforcing separate "investigate" and "hypothesize" phases in debugging, it prevents the LLM from jumping to solutions. By enforcing separate "explore context" and "ask questions" phases in brainstorming, it prevents the LLM from designing before understanding.

Without this pattern, LLMs tend to telescoping: collapsing multiple cognitive modes into a single step. They investigate and fix simultaneously, or design and implement simultaneously. Decomposition forces sequential cognitive modes.

## Mechanism

### Structure
Each decomposed process follows this meta-structure:
1. Named phases, numbered or ordered
2. "MUST complete each phase before proceeding" directive
3. Each phase has a single dominant cognitive mode
4. Each phase has verification at its boundary
5. Larger scopes decompose recursively (lifecycle -> skills -> tasks -> steps)

### Enforcement
- Mandatory ordering statements ("You MUST create a task for each of these items and complete them in order")
- TodoWrite integration: each phase becomes a tracked todo item
- Process flow graphs (Graphviz dot notation) visualize the decomposition and make skipping visible
- Hard gates between phases (brainstorming -> writing-plans transition requires user approval)

### Variations
- **Debugging**: 4 phases, linear with optional escalation branch
- **Brainstorming**: 9 steps, linear with approval gates
- **TDD**: 6-step cycle (RED-verify-GREEN-verify-REFACTOR-verify), repeating
- **SDD**: Per-task cycle with review loops, sequential across tasks
- **Writing-plans**: Micro-decomposition (2-5 minute steps)
- **Project scope**: Recursive decomposition of large projects into sub-projects

The TDD cycle is the only one that loops within a phase. All others are linear with optional revision loops at specific gates.

## Cross-References

### Relies On Assumptions
- LLMs lose coherence over extended multi-step reasoning
- Each cognitive mode (investigate, hypothesize, implement) should be isolated
- Smaller scope = more reliable LLM output
- The framework must define granularity because LLMs cannot self-calibrate scope

### Protected By Interceptions
- "MUST complete each phase" directives (behavioral guardrail)
- TodoWrite tracking makes phase completion visible
- Red flags catch attempts to skip phases

### Composes With Patterns
- Pipeline with hard gates (decomposition defines the pipeline structure)
- Scientific method as reasoning (debugging phases mirror the scientific method)
- Incremental validation (each phase boundary is a validation point)
- Self-interrogation via red flags (red flags protect phase boundaries)

### Instances Across Frameworks
None analyzed yet.
