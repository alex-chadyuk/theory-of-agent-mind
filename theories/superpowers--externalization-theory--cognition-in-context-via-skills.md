# Theory: Cognition-in-Context via Skills

## Metadata
- **Framework**: superpowers
- **Theory Type**: externalization-theory
- **Spectrum Position**: strongly cognition-in-context
- **Date Extracted**: 2026-03-31

## The Theory

Superpowers externalizes cognition primarily into the prompt context rather than into persistent files or external artifacts. Skills — loaded on demand into the conversation — serve as the agent's procedural memory: they encode "how to behave" in each situation. TodoWrite provides ephemeral state tracking within a conversation but not across conversations. There is no persistent file-based state (no `.planning/` directory, no decision logs, no accumulated memory files). The framework's implicit belief is that cognition should happen inside the model's context window, refreshed by skill injection, rather than distributed across external artifacts. This creates a system where the agent's "memory" is behavioral (skills tell it how to act) rather than documentary (files record what happened), and where each session starts from a clean cognitive state enhanced only by the skills loaded into it.

## Spectrum Positioning

### The Spectrum
The externalization-theory spectrum runs from cognition-in-context to prosthetic cognition as the primary location of agent reasoning and memory.
- `cognition-in-context` (everything in the prompt, skills loaded on demand) <————————> `prosthetic-cognition` (cognition distributed across files, tools, persistent state)

### This Framework's Position
Superpowers sits at the strongly cognition-in-context end. Its primary externalization mechanism is skill loading — procedural instructions injected into the prompt when relevant. TodoWrite provides within-session task tracking but does not persist across sessions. There are no planning files, no decision logs, no accumulated knowledge files, no `.planning/` directory, and no mechanism for the agent to write state that it will read in a future session. The agent's "knowledge" of how to behave comes entirely from skills in the current context, not from artifacts created in previous sessions.

### What the Opposite Would Look Like
A prosthetic-cognition framework would distribute cognition across external artifacts: a `.planning/` directory as working memory, decision logs as episodic memory, accumulated context files as declarative memory, and persistent state files that carry knowledge across sessions. Skills would be secondary to files — the agent would primarily "think" by writing to and reading from external artifacts. Planning would happen on disk, not in context. The agent would maintain a persistent knowledge base that grows over time, making each session smarter than the last.

## Evidence

### Assumptions Explained
- **progressive-skill-loading**: The direct implementation of the cognition-in-context model. Skills are loaded progressively into context on demand, making the context window the primary cognitive workspace. The theory explains why skills are loaded (to inject procedural memory) rather than executed (to produce artifacts).
- **context-pollution-degrades-performance**: The theory explains why this assumption is significant — in a cognition-in-context framework, context pollution directly degrades cognition because context IS the cognitive workspace. Polluted context means polluted thinking.
- **subagent-spawning-as-primitive**: The theory explains subagent spawning as a cognitive architecture decision — spawning a subagent creates a fresh context (clean cognitive workspace) for a subtask, preventing context pollution between tasks.
- **model-tiering-matches-task-complexity**: The theory explains model tiering as resource allocation within the cognition-in-context model — different models provide different "cognitive capacities" (context sizes, reasoning depths) for different task complexities, all still operating within the context-as-cognition paradigm.

### Patterns Explained
- **controller-worker-with-context-isolation**: The theory explains context isolation as cognitive isolation — each worker operates in its own cognitive workspace (context), preventing cross-contamination of reasoning between tasks. This is architecturally meaningful only if cognition happens in context.
- **self-interrogation-via-red-flags**: In a cognition-in-context framework, self-interrogation must happen in-context — the agent examines its own reasoning within the prompt rather than by reviewing external artifacts. The red-flag patterns are injected as skills that shape in-context reasoning.
- **scientific-method-as-reasoning**: The theory explains this as an in-context reasoning pattern — the agent conducts hypothesis-test-evidence cycles entirely within the conversation, not by writing hypotheses to files and reading results from artifacts.
- **read-before-write**: The theory explains this pattern's importance — in a cognition-in-context framework, the agent must load relevant existing content into context (its cognitive workspace) before modifying it, because context is the only place reasoning happens.

### Interceptions Explained
- **session-start-skill-priming**: The theory explains session-start priming as "booting" the cognitive workspace — at the start of each session, essential skills are loaded into context to establish the agent's baseline procedural memory. Without priming, the agent starts with an empty cognitive workspace.
- **skill-avoidance-red-flags**: The theory explains skill avoidance as cognitive avoidance — by not loading a skill, the agent avoids having that procedural knowledge in its cognitive workspace, effectively "choosing not to know" how to behave correctly.
- **one-percent-skill-threshold**: The theory explains the aggressive loading threshold as cognitive preparedness — better to have too much procedural knowledge in context than too little, because in-context knowledge is the only knowledge the agent has.

## Explanatory Power

### What This Theory Predicts
1. **No persistent state across sessions**: Each session should start clean with no carryover of task-specific state from previous sessions.
2. **Skills will be the primary investment in the framework**: Since skills are the cognitive architecture, they should be the most numerous and most carefully crafted artifacts.
3. **Context window management will be implicit, not explicit**: The framework should lack explicit context budgeting because it treats context as unlimited cognitive workspace rather than as a scarce resource to manage.
4. **No learning across sessions**: The agent should not accumulate knowledge over time; each session is cognitively independent.
5. **TodoWrite will be used for within-session state only**: Any state tracking tool should be ephemeral, not persistent.

### Predictions Confirmed
- Prediction 1: Confirmed — no persistent state files, no `.planning/` directory, no cross-session state mechanism.
- Prediction 2: Confirmed — the framework has 8 skills as the primary behavioral architecture, plus 6 specialized agents.
- Prediction 5: Confirmed — TodoWrite is used for within-session task tracking with no persistence mechanism.
- Prediction 3: Partially confirmed — no explicit context budget estimation or context window management found. The framework relies on skill loading to manage what enters context but does not budget context space.

### Predictions Not Yet Tested
- Prediction 4: Requires observing whether the framework accumulates any knowledge across sessions in practice. If TodoWrite state or any other mechanism persists, this prediction would be falsified.
- **Cognition-in-context frameworks will struggle with tasks that require accumulated knowledge**: Tasks like "refactor across 50 files based on patterns observed over 10 sessions" should be difficult because there is no cross-session memory. Testing requires observing framework behavior on knowledge-intensive tasks.
- **Prosthetic-cognition frameworks will outperform on long-running projects**: Frameworks with persistent state should perform better on multi-session projects. Cross-framework comparison on project duration would test this.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | strongly cognition-in-context | Skills as procedural memory, no persistent state, TodoWrite ephemeral, session-start priming, context isolation via subagents |
| GSD | strongly prosthetic-cognition | `.planning/` directory as working memory, decision logs, artifact cascade, persistent state across sessions |

## Interactions With Other Theories

The externalization theory supports the **compliance theory** — skills loaded fresh into context carry their persuasion language at full strength, avoiding the compliance decay that would occur if instructions degraded over a long session. This is more effective than file-based rules that must be read and interpreted. It interacts with the **error theory** — cognition-in-context means rationalization also happens in context, which is why the anti-rationalization interceptions are injected as skill content rather than written to files. It supports the **quality theory** — process instructions injected via skills are authoritative because they are in-context, not mediated through an external artifact that the agent might misread or ignore. It enables the **novelty theory** — uniform treatment is simpler to implement when the cognitive architecture is skill-based (load the same skills every time) than when it is file-based (would need to manage different file sets for different processes). It is consistent with the **autonomy theory** — in-context cognition means the user can observe everything the agent "thinks" by reading the conversation, supporting the constant-oversight model.
