# Theory: File-Distributed Prosthetic Cognition

## Metadata
- **Framework**: BMAD-METHOD
- **Theory Type**: externalization-theory
- **Spectrum Position**: strongly prosthetic-cognition, with JIT loading as the retrieval mechanism
- **Date Extracted**: 2026-03-31

## The Theory

BMAD distributes cognition across a network of persistent files, using the file system as both a state machine and a knowledge store. Every cognitive function that would normally reside in the LLM's context window is externalized to files: workflow sequence is externalized to step files (107 total), agent identity is externalized to SKILL.md persona definitions, project conventions are externalized to project-context.md, workflow navigation is externalized to CSV catalogs, sprint progress is externalized to sprint-status.yaml, specification content is externalized to frozen-after-approval spec files, and configuration is externalized to config.yaml. The LLM's role is reduced to loading the right file at the right time, executing its instructions, writing results to files, and loading the next file. This is the most aggressive prosthetic cognition model observed across all analyzed frameworks -- more aggressive than GSD's file-based state because BMAD also externalizes workflow control flow (step files), agent identity (persona files), and analytical techniques (method registry CSV). The JIT loading mechanism ensures that only the currently relevant cognitive prosthetic is loaded into the LLM's limited context window, creating a "virtual context" that is much larger than any single context window but accessed sequentially through file loading.

## Spectrum Positioning

### The Spectrum
- `cognition-in-context` (everything in the prompt, skills loaded on demand) <---------> `prosthetic-cognition` (cognition distributed across files, tools, persistent state)

### This Framework's Position
BMAD sits at the strongly prosthetic-cognition end, arguably the most extreme position observed across all analyzed frameworks. The evidence is comprehensive:

**Workflow control flow externalized**: 107 step files decompose workflows into sequential micro-instructions. The LLM never holds the complete workflow in context -- it loads step-01, executes it, then loads step-02. Control flow is in the file system, not in the context window.

**Agent identity externalized**: 12+ SKILL.md files define agent personas (name, communication style, principles, capabilities). The LLM loads a persona file to "become" that agent, rather than having all personas pre-loaded.

**Project knowledge externalized**: project-context.md serves as a "constitution" for the project, containing coding standards, patterns, and conventions that agents load at activation. This is externalized team knowledge.

**Workflow navigation externalized**: module-help.csv and agent-manifest.csv encode the complete skill catalog with phases, dependencies, and completion detection patterns. The LLM reads these files to navigate rather than remembering the workflow graph.

**Sprint state externalized**: sprint-status.yaml tracks story progress through a formal state machine (backlog -> ready-for-dev -> in-progress -> review -> done). State persists across sessions, agents, and context windows.

**Configuration externalized**: config.yaml contains user preferences, output paths, language settings, and project variables that bind agent behavior to specific project contexts.

**Analytical techniques externalized**: The advanced elicitation skill's methods.csv externalizes analytical techniques (Socratic, first principles, pre-mortem, etc.) as a registry the LLM reads and applies, rather than embedding techniques in the prompt.

**Specification content externalized**: Frozen-after-approval spec files externalize approved specifications that cannot be modified by the agent, creating a persistent read-only knowledge store.

### What the Opposite Would Look Like
A cognition-in-context framework (like Superpowers) would load all workflow instructions, agent identity, and project context into a single system prompt. Skills would be loaded on demand but would augment rather than replace the in-context instructions. State would be tracked via in-context checklists rather than external files. The framework would not use step-file architecture, CSV catalogs, or config files -- everything would live in the prompt.

## Evidence

### Assumptions Explained
- **[bmad--agent-capability--file-system-as-state-machine](../assumptions/bmad--agent-capability--file-system-as-state-machine.md)**: The foundational externalization assumption. "The file system IS the state machine" -- all state transitions are file operations (updating checkboxes, changing YAML status, writing frontmatter).
- **[bmad--agent-capability--jit-context-loading-prevents-pollution](../assumptions/bmad--agent-capability--jit-context-loading-prevents-pollution.md)**: JIT loading is the retrieval mechanism for prosthetic cognition. Only the currently relevant prosthetic is loaded, preventing context pollution from irrelevant externalized knowledge.
- **[bmad--agent-capability--agents-can-parse-structured-markup](../assumptions/bmad--agent-capability--agents-can-parse-structured-markup.md)**: The prosthetic cognition model requires agents to reliably parse the structured formats used for externalization (XML-like workflow markup, YAML for state, CSV for catalogs, markdown for specifications).
- **[bmad--user-interaction--fresh-context-per-skill-recommended](../assumptions/bmad--user-interaction--fresh-context-per-skill-recommended.md)**: Fresh context per skill is the practical consequence of prosthetic cognition -- if state lives in files, fresh context loses nothing, because the agent can reconstruct its situation from file-based state.
- **[bmad--agent-capability--persona-persistence-across-skill-invocation](../assumptions/bmad--agent-capability--persona-persistence-across-skill-invocation.md)**: Persona files are the identity prosthetic -- the agent "becomes" a character by loading its persona file, and the framework expects this identity to persist across skill invocations within a session.
- **[bmad--agent-capability--agents-can-do-accurate-token-counting](../assumptions/bmad--agent-capability--agents-can-do-accurate-token-counting.md)**: Token counting is required to manage the boundary between externalized cognition and in-context processing -- specs must stay within 900-1600 tokens to avoid overloading the in-context working memory.

### Patterns Explained
- **[bmad--cognitive--step-file-sequential-reasoning](../patterns/bmad--cognitive--step-file-sequential-reasoning.md)**: The most distinctive externalization pattern. Workflow control flow is distributed across files rather than encoded in a single prompt, creating "context-as-control-flow."
- **[bmad--organizational--artifact-cascade-context-chain](../patterns/bmad--organizational--artifact-cascade-context-chain.md)**: The artifact cascade (Brief -> PRD -> Architecture -> Stories -> Code) is a chain of externalized cognitive artifacts where each one constrains the next.
- **[bmad--organizational--config-driven-context-injection](../patterns/bmad--organizational--config-driven-context-injection.md)**: Config-driven injection binds agent behavior to project-specific settings loaded from external files, replacing in-context configuration.
- **[bmad--behavioral--sprint-status-state-machine](../patterns/bmad--behavioral--sprint-status-state-machine.md)**: Sprint-status.yaml as a persistent state machine that survives across sessions, agents, and context windows.
- **[bmad--behavioral--append-only-incremental-building](../patterns/bmad--behavioral--append-only-incremental-building.md)**: Append-only building treats files as growing knowledge stores -- each step appends its output, creating incremental externalized cognition.
- **[bmad--behavioral--read-before-write-context-loading](../patterns/bmad--behavioral--read-before-write-context-loading.md)**: Mandatory context loading at activation is the boot sequence for the prosthetic cognition system -- the agent loads its cognitive prosthetics before it can operate.
- **[bmad--cognitive--context-window-pressure-management](../patterns/bmad--cognitive--context-window-pressure-management.md)**: Token budgets and JIT loading manage the boundary between externalized cognition (files) and active cognition (context window).
- **[bmad--organizational--parallel-safety-via-isolation](../patterns/bmad--organizational--parallel-safety-via-isolation.md)**: Subagent isolation prevents race conditions in the shared file-based state system.
- **[bmad--organizational--deferred-work-tracking](../patterns/bmad--organizational--deferred-work-tracking.md)**: Deferred work files externalize the "not now" cognitive decision, creating persistent records of deferred decisions.

### Interceptions Explained
- **[bmad--attention-director--jit-step-file-loading](../interceptions/bmad--attention-director--jit-step-file-loading.md)**: JIT loading is both an attention director and an externalization mechanism -- it directs the agent's attention by controlling which prosthetic is loaded.
- **[bmad--attention-director--mandatory-config-and-context-loading](../interceptions/bmad--attention-director--mandatory-config-and-context-loading.md)**: Mandatory config loading is the initialization sequence for the prosthetic cognition system.
- **[bmad--attention-director--csv-catalog-for-workflow-navigation](../interceptions/bmad--attention-director--csv-catalog-for-workflow-navigation.md)**: CSV catalogs externalize workflow navigation knowledge that no LLM could hold in context for a 43-skill framework.
- **[bmad--attention-director--read-complete-sprint-status-file](../interceptions/bmad--attention-director--read-complete-sprint-status-file.md)**: The instruction to read the COMPLETE sprint-status file ensures the agent loads the full externalized state, not a partial sample.
- **[bmad--behavioral-guardrail--never-create-mental-todo-lists](../interceptions/bmad--behavioral-guardrail--never-create-mental-todo-lists.md)**: Prohibiting mental todo lists forces the agent to rely on the externalized step-file sequence rather than creating internal representations of future work.
- **[bmad--behavioral-guardrail--never-load-multiple-step-files](../interceptions/bmad--behavioral-guardrail--never-load-multiple-step-files.md)**: Loading one step file at a time ensures the prosthetic cognition system is accessed sequentially, preventing context pollution from simultaneous loading.

## Explanatory Power

### What This Theory Predicts
1. **Large file count**: The framework should have an unusually large number of files relative to its logical complexity, because every cognitive function is externalized to its own file.
2. **State survives across sessions**: Project state should persist perfectly across context window resets, because state is in files, not in context.
3. **Any agent can resume any other agent's work**: If cognition is fully externalized, any agent loading the same files should be able to continue work started by a different agent.
4. **File corruption is catastrophic**: Since files ARE the cognitive system, corrupted files should cause disproportionate harm compared to a framework that keeps cognition in context.
5. **No in-context memory dependence**: The framework should not rely on the agent remembering information from earlier in the conversation -- everything needed should be loadable from files.

### Predictions Confirmed
- Prediction 1: Confirmed -- 107 step files, 12+ persona files, multiple CSV catalogs, config files, and state-tracking files. The file count is dramatically higher than comparable frameworks.
- Prediction 2: Confirmed -- sprint-status.yaml, story file checkboxes, spec frontmatter, and config.yaml all persist across sessions. Fresh context per skill is recommended precisely because state survives in files.
- Prediction 3: Confirmed -- the dev-story workflow can be invoked by any agent that loads the story file and sprint status. Review continuation (Step 3) explicitly detects and resumes work started in a previous session.
- Prediction 4: Partially confirmed -- the "MUST read COMPLETE sprint-status.yaml" instruction and the "preserve ALL comments and structure" rule reveal anxiety about file corruption. The dual-tracking pattern (story file + sprint-status.yaml) provides redundancy against state loss.
- Prediction 5: Confirmed -- every workflow begins with mandatory context loading from files. The "NEVER create mental todo lists from future steps" rule prevents in-context memory dependence.

### Predictions Not Yet Tested
- **Externalization overhead**: Does the file I/O overhead (loading step files, reading config, parsing CSV catalogs, writing state to frontmatter) measurably slow BMAD workflows compared to in-context frameworks? Testing requires timing comparable workflows across frameworks.
- **Cognitive fidelity of externalization**: Does information lose fidelity as it passes through the externalization boundary (context -> file -> new context)? Specifically, do story files faithfully represent the intent captured during PRD creation, or does the externalization-and-reload process introduce drift? Testing requires tracing intent fidelity across the artifact cascade.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | strongly cognition-in-context | Everything in the prompt, skills loaded on demand, no file-based state, no step-file architecture |
| Get-Shit-Done | strongly prosthetic-cognition | .planning/ directory as externalized state, plans-as-files, SUMMARY.md, but no step-file control flow |
| BMAD-METHOD | most strongly prosthetic-cognition | 107 step files + persona files + CSV catalogs + config files + state YAML + frozen specs + method registries |

## Interactions With Other Theories

The externalization theory is the architectural foundation for all other theories. The **error theory** relies on externalization: step-file architecture prevents step-skipping by externalizing control flow to files the agent cannot see ahead of time. The **compliance theory** uses externalization for structural compliance: frozen content, step files, and HALT conditions are all file-based structural constraints. The **quality theory** externalizes quality criteria: DoD checklists, acceptance criteria, and validation rules live in files rather than in instructions. The **specification theory**'s artifact cascade is the progressive externalization of human intent into increasingly formal files. The **autonomy theory** depends on externalization: the agent can operate autonomously because its boundaries are externalized in frozen specs and its state is externalized in sprint-status.yaml -- the agent does not need to remember its constraints or its progress. The **novelty theory** uses externalization for adaptive navigation: the CSV catalog and help system externalize the workflow graph, enabling the user to navigate adaptive treatment options without the agent holding the full lifecycle in context.
