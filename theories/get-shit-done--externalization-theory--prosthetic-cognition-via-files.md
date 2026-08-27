# Theory: Prosthetic Cognition via Files

## Metadata
- **Framework**: get-shit-done
- **Theory Type**: externalization-theory
- **Spectrum Position**: strongly prosthetic-cognition
- **Date Extracted**: 2026-03-31

## The Theory

GSD treats files not as documentation but as prosthetic cognitive functions. The .planning/ directory (STATE.md, REQUIREMENTS.md, ROADMAP.md, PLAN.md, SUMMARY.md, VERIFICATION.md) and agent-history.json constitute an externalized cognitive architecture where each file serves a specific cognitive role: STATE.md is working memory (current project status), REQUIREMENTS.md is goal memory (what the user wants), ROADMAP.md is strategic planning (the vision decomposed into phases), PLAN.md is tactical planning (the next concrete step), SUMMARY.md is episodic memory (what happened), and VERIFICATION.md is evaluation (what worked and what did not). This architecture exists because the framework's primary defense against context rot -- fresh context per agent -- creates a fundamental problem: every new agent starts with no memory. The prosthetic cognitive system solves this by externalizing everything the agent needs to know into files that persist across context resets. The files ARE the agent's mind, distributed across the filesystem.

## Spectrum Positioning

### The Spectrum
Externalization theories range from cognition-in-context to prosthetic cognition:
- `cognition-in-context` <-------------> `prosthetic-cognition`

### This Framework's Position
GSD sits at the strongly prosthetic-cognition end:
- **.planning/ directory as externalized cognitive architecture**: Each file in .planning/ maps to a specific cognitive function:
  - STATE.md = working memory (current status, active phase, recent decisions)
  - REQUIREMENTS.md = goal memory (user requirements, acceptance criteria)
  - ROADMAP.md = strategic planning (phased vision, dependencies, priorities)
  - PLAN.md = tactical planning (next tasks, must-haves, file assignments)
  - SUMMARY.md = episodic memory (what each agent did, what it produced)
  - VERIFICATION.md = evaluation function (what passed, what failed, what gaps remain)
- **agent-history.json as lifecycle tracking**: Structured JSON records of agent spawning, execution, and completion. This is procedural memory -- the history of what was done and by whom.
- **Artifacts constrain each other**: The artifact cascade (ROADMAP -> RESEARCH -> CONTEXT -> PLAN) is not just a pipeline; it is a constraint propagation system where each cognitive artifact narrows the possibility space for the next.
- **Files are read before every action**: Mandatory-initial-read requires agents to load their prosthetic cognitive state before acting. An agent without its files is an agent without a mind.
- **Summaries are distrusted**: SUMMARY.md is the one prosthetic cognitive artifact that is architecturally distrusted. It is episodic memory written by the agent about itself, which GSD considers unreliable (like self-serving autobiographical memory in humans).

### What the Opposite Would Look Like
A cognition-in-context framework would keep cognition inside the prompt. Skills would be loaded on demand into the context window rather than read from files. State would be maintained through TodoWrite or similar in-context state tools rather than through external files. The agent's "memory" would be its conversation history and loaded skills, not a filesystem. There would be no persistent planning directory because each task would be self-contained within the context. The Superpowers framework leans toward this end with skills loaded into the prompt and TodoWrite used for in-context state tracking rather than file-based externalization.

## Evidence

### Assumptions Explained
- **file-based-state-suffices** (`assumptions/get-shit-done--agent-capability--file-based-state-suffices.md`): The foundational assumption. Files are a sufficient medium for cognitive state. This assumes that everything an agent needs to know can be serialized to text, read back, and reconstituted into working knowledge.
- **fresh-context-per-agent** (`assumptions/get-shit-done--agent-capability--fresh-context-per-agent.md`): The architectural driver of externalization. Because every agent starts with fresh context, all accumulated knowledge must be externalized to survive the context reset. Without fresh-context-per-agent, prosthetic cognition would be less necessary.
- **summaries-cannot-be-trusted** (`assumptions/get-shit-done--llm-behavior--summaries-cannot-be-trusted.md`): A nuanced view of prosthetic cognition: not all externalized cognitive artifacts are equally reliable. Summaries (episodic self-reports) are distrusted, while specifications (externalized plans) and verification results (externalized evaluations) are trusted. The prosthetic cognitive system has its own reliability hierarchy.
- **plans-are-sufficient-prompts** (`assumptions/get-shit-done--agent-capability--plans-are-sufficient-prompts.md`): Plans serve double duty as both cognitive artifacts (tactical planning) and agent prompts (execution instructions). The plan IS the externalized cognitive state that bootstraps each new agent.
- **context-rot-degrades-output** (`assumptions/get-shit-done--llm-behavior--context-rot-degrades-output.md`): Context rot makes in-context cognition unreliable over time. Externalizing cognition to files means it does not degrade -- files do not rot. The prosthetic cognitive architecture is a direct response to the context rot problem.

### Patterns Explained
- **mandatory-initial-read** (`patterns/get-shit-done--behavioral--mandatory-initial-read.md`): The "boot sequence" for prosthetic cognition. Each agent must read its cognitive state files before acting. This is the moment where the externalized mind is loaded back into the agent.
- **two-step-context-assembly** (`patterns/get-shit-done--cognitive--two-step-context-assembly.md`): Context is assembled in two steps: first digest the externalized state (summaries, requirements, state), then selectively deep-read relevant files. This is a cognitive loading strategy -- load the high-level prosthetic state first, then fill in details as needed.
- **revision-as-surgery** (`patterns/get-shit-done--cognitive--revision-as-surgery.md`): When externalized state needs updating (a plan changes, requirements evolve), the revision is targeted and surgical. This treats cognitive artifacts as living documents that evolve, not as disposable notes.
- **thin-orchestrator-delegation** (`patterns/get-shit-done--organizational--thin-orchestrator-delegation.md`): The orchestrator itself is thin because the cognitive state is externalized. It does not need to hold everything in its context; it reads and writes to the prosthetic cognitive system and delegates execution to agents who do the same.
- **atomic-commit-per-task** (`patterns/get-shit-done--behavioral--atomic-commit-per-task.md`): Each task produces an atomic commit AND updates to the prosthetic cognitive state (SUMMARY.md, STATE.md, VERIFICATION.md). The commit captures code changes; the file updates capture cognitive state changes.
- **gap-closure-cycle** (`patterns/get-shit-done--organizational--gap-closure-cycle.md`): The gap closure cycle reads VERIFICATION.md (externalized evaluation), identifies gaps, updates PLAN.md (externalized tactical planning), and re-executes. The entire cycle operates through the prosthetic cognitive system.
- **plan-check-replan-loop** (`patterns/get-shit-done--organizational--plan-check-replan-loop.md`): The replan loop reads and rewrites PLAN.md iteratively. Each iteration refines the externalized tactical plan based on feedback from the plan-checker. The loop is cognition happening across files, not within a single context.

### Interceptions Explained
- **context-consumption-awareness** (`interceptions/get-shit-done--attention-director--context-depletion-warning.md`): Context monitoring warns when the in-context portion of cognition is running low, signaling that the agent should externalize more state and/or wrap up. This is a meta-cognitive interception: be aware of your cognitive resource limits.
- **checkpoint-gate-system** (`interceptions/get-shit-done--failure-mode-countermeasure--checkpoint-gate-system.md`): Gates are externalized decision points. The checkpoint state (which gates have been passed, which decisions have been made) is tracked in the prosthetic cognitive system, enabling continuity across agent boundaries.
- **stub-detection-patterns** (`interceptions/get-shit-done--failure-mode-countermeasure--four-level-anti-stub-defense.md`): Stub detection verifies that the cognitive act of "implementation" actually produced substantive code. This catches cases where the externalized plan said "implement X" but the agent's output is a stub -- a gap between the prosthetic plan and the actual result.
- **plan-quality-dimensions** (`interceptions/get-shit-done--attention-director--must-haves-forced-derivation.md`): The plan-checker evaluates the quality of PLAN.md as a cognitive artifact. Poor must-haves derivation means the externalized tactical plan is cognitively insufficient to guide execution.

## Explanatory Power

### What This Theory Predicts
1. **File-per-cognitive-function**: Each cognitive function (planning, evaluation, memory) should have a dedicated file rather than being mixed together. *Confirmed* (STATE.md, REQUIREMENTS.md, ROADMAP.md, PLAN.md, SUMMARY.md, VERIFICATION.md each serve a distinct cognitive role).
2. **Mandatory read-before-act**: Agents must load their prosthetic state before every action. *Confirmed* (mandatory-initial-read pattern).
3. **Selective trust in externalized state**: Not all externalized cognitive artifacts should be equally trusted. Self-reports (summaries) should be less trusted than externally verified state (verification results). *Confirmed* (summaries-cannot-be-trusted vs. verification-at-every-gate).
4. **State update discipline**: Each significant agent action should produce corresponding updates to the cognitive state files. *Confirmed* (SUMMARY.md updated after execution, VERIFICATION.md updated after verification, STATE.md updated after phase transitions).
5. **Artifact lifecycle tracking**: There should be a mechanism for tracking which agent created/modified which cognitive artifact. *Confirmed* (agent-history.json tracks agent lifecycle).
6. **No in-context state tools**: If cognition is externalized to files, the framework should not rely on in-context state tools (like TodoWrite). *Confirmed* (GSD uses file-based state exclusively, no TodoWrite usage).

### Predictions Confirmed
- Dedicated files per cognitive function: 6 files in .planning/ each with a distinct role (prediction 1).
- Mandatory-initial-read enforced for all agents (prediction 2).
- SUMMARY.md explicitly distrusted while VERIFICATION.md is trusted as ground truth (prediction 3).
- SUMMARY.md updated after execution; VERIFICATION.md after verification; STATE.md after phase transitions (prediction 4).
- agent-history.json provides structured lifecycle tracking (prediction 5).
- No TodoWrite or in-context state management; all state is file-based (prediction 6).

### Predictions Not Yet Tested
- **Cognitive state coherence**: As multiple agents read and write to the same cognitive files, state coherence may degrade. If Agent A updates STATE.md while Agent B reads a stale version, the prosthetic cognitive system has a consistency problem. Testing with high parallelism would reveal coherence issues.
- **Cognitive load on read**: Each agent must read multiple files to bootstrap its cognitive state. As projects grow, the total size of .planning/ files may exceed what can be efficiently loaded into a fresh context. Measuring cognitive state file sizes over project lifetime would test this scaling property.
- **State format evolution**: Files are currently markdown (human-readable) plus JSON (machine-readable). As the prosthetic cognitive system matures, there may be pressure toward more structured formats that sacrifice human readability for machine parsability. Tracking format evolution across GSD versions would reveal this trend.
- **Cognitive artifact completeness**: If files are prosthetic cognitive functions, missing or incomplete files should produce measurable degradation in agent performance. Experimentally removing individual .planning/ files and measuring execution quality would test whether each file genuinely contributes to cognitive function.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Get-Shit-Done | Strongly prosthetic-cognition | .planning/ directory with 6 cognitive role files, agent-history.json, file-based state exclusively, mandatory-initial-read, no in-context state tools |
| Superpowers | Cognition-in-context | Skills loaded into prompt on demand, TodoWrite for in-context state, conversation history as primary memory, no persistent planning directory |

## Interactions With Other Theories

- **Error theory**: Prosthetic cognition is the architectural response to context rot. If in-context cognition degrades as context fills, the solution is to externalize cognition to files that do not degrade. The error theory (context rot) creates the problem; the externalization theory (prosthetic cognition) provides the solution.
- **Compliance theory**: The prosthetic cognitive system is also a compliance mechanism. Plans-as-sufficient-prompts mean the externalized tactical plan structurally constrains agent behavior. File ownership and scope boundaries are externalized compliance constraints that persist across agent boundaries.
- **Quality theory**: VERIFICATION.md externalizes the quality evaluation function. Goal-backward verification results are written to files, enabling multi-agent, multi-iteration quality assessment. Without externalization, each verifier would need to redo all previous verification work.
- **Specification theory**: The artifact cascade (ROADMAP -> RESEARCH -> CONTEXT -> PLAN) IS the externalized specification system. The dream-to-spec pipeline produces its artifacts in the prosthetic cognitive architecture. Each specification artifact constrains the next, and all persist across agent boundaries.
- **Autonomy theory**: Graduated autonomy requires externalized scope boundaries and deviation decision context. Without .planning/ files, each fresh-context agent would need to rediscover its scope and autonomy level from scratch.
- **Novelty theory**: Discovery level is externalized as metadata in planning artifacts, enabling downstream agents to know how thoroughly the task was researched. The research results themselves (RESEARCH.md, CONTEXT.md) are externalized cognitive artifacts that carry discovery depth information across agent boundaries.
