# Interception: Anti-Context-Loss via Continuity Direction

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: Cross-session context loss — discoveries made in one chat session (about codebase structure, decision rationale, blockers) live only in chat history and are lost when the next session begins; the agent re-discovers (or re-conjures) the same findings from scratch, often with subtle differences
- **Delivery Mechanism**: prompt-text directive (in workspace direction document) + structural-constraint (artifact files persist on disk)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `WORKSPACE_REIMPLEMENTATION_START_HERE.md`
- **Quote**:
> Capture durable findings in the relevant OpenSpec artifact so future sessions do not depend on chat history.

This single sentence is the framework's continuity-injection rule. It directs the agent to *route discovery into persistence*: when something is learned, it goes into proposal/design/specs/tasks rather than living in conversational memory.

## The Interception

### Trigger
Always-on whenever the agent learns something durable in the course of working on a change. The trigger is implicit: any discovery that could matter to future sessions should fire the rule.

The agent must self-detect "this is a durable finding" (vs. an ephemeral observation), which is a soft trigger compared to a hard rule like "always document X."

### Redirect
The natural agentic flow — "I learned X, I'll explain it to the user, the conversation will move on" — is redirected to "I learned X, I will write it into [appropriate artifact] so the next session inherits it."

The redirect names the destination ("relevant OpenSpec artifact"), and the artifact graph defines the relevant locations:
- *Decision rationale* → `design.md`
- *Acceptance criteria* → `requirements.md` scenarios
- *Implementation steps* → `tasks.md`
- *Background and intent* → `proposal.md`

By having canonical artifacts for each kind of finding, the redirect is operationalizable: the agent doesn't have to invent where to put discoveries.

### Mechanism
*Prompt-text directive* + *structural-constraint* (artifact persistence):

The prompt-text layer:
- The directive lives in `WORKSPACE_REIMPLEMENTATION_START_HERE.md`, which is itself an entry-point document for new sessions.
- Its presence in a "start here" document means it's read precisely when continuity matters most (session starts).
- The directive uses the framing "do not depend on chat history" — explicitly naming the failure mode being countered.

The structural-constraint layer:
- OpenSpec artifacts are durable files on disk, version-controlled, queryable via the CLI.
- The artifact graph means findings written into one artifact are accessible from any future session via `openspec instructions <artifact> --json`.
- The persistence is not optional; once written, it's part of the project's permanent record.

The mechanism is a meta-interception: rather than directing the agent's reasoning about a specific decision, it directs the agent's reasoning about *where reasoning lives*. It addresses the substrate question — "how do we ensure thinking from session N is available in session N+1?" — and answers it via artifact-routing.

## Failure Mode Analysis

### What Goes Wrong Without This
Session 1: agent and user explore the codebase, discover that module X has an undocumented constraint Y. The user thanks the agent and ends the session. The discovery lives only in the chat transcript.

Session 2 (next day, possibly different agent instance): the same user asks "should we change module X?" The agent has no memory of constraint Y. Either:
- The agent re-discovers Y (cost: time, possibly different conclusion).
- The agent doesn't notice Y and proposes a change that violates it.
- The user remembers Y and re-explains, but the explanation is informal and may not match session 1's nuance.

The cost compounds across sessions: each rediscovery is a slightly different version of the original finding.

This is especially severe in OpenSpec because the framework is designed for *long-horizon* work (proposals can span days/weeks) and is *agent-agnostic* (different sessions may use different host agents with different memories).

### How Common Is This Failure
Universal in any multi-session AI-assisted development. The OpenSpec authors elevated it to the START_HERE document, which means it's the *first* thing they want a new session to internalize.

### Model Specificity
Affects all LLMs equally — none have persistent memory across sessions by default. Some host agents (Cursor, Claude Code) have memory features that partially mitigate this, but those memories are conversational and host-specific, not artifact-grounded and project-portable.

## Layering

### Layer Depth
**Meta-interception**. This rule does not redirect the agent's reasoning *about a decision* — it redirects the agent's reasoning *about where reasoning lives*. It guards the substrate that other interceptions operate on.

Without this rule, the prompt-text interceptions in workflow files (which target *current-session* reasoning) lose force across sessions: if findings aren't persisted, the next session's interceptions fire against a context-empty agent that has to start over.

### Related Interceptions
- `open-spec--attention-director--continuity-capture-direction` — the same rule cataloged from the attention-director angle (this entry emphasizes the failure-mode-countermeasure angle)
- `open-spec--priority-override--cli-json-as-source-of-truth` — adjacent: the artifact graph is the source of truth precisely because findings are routed into it
- `open-spec--attention-director--mandatory-status-json-query` — the next-session retrieval mechanism for the persisted findings

### Guards Pattern
Guards the *long-horizon-coherence* pattern. OpenSpec changes can take many sessions; coherence depends on the substrate persisting.

### Based On Assumption
- Chat history is ephemeral and unreliable across sessions
- Artifact files are durable and queryable
- The agent can self-classify "durable finding" vs "ephemeral observation"
- Routing-to-artifact has near-zero cost relative to value
- Future sessions will consult artifacts (this is true because workflow skills mandate `openspec instructions --json`)

## Effectiveness

### Evidence of Effectiveness
- Placement in START_HERE document signals high priority.
- The directive is short, memorable, and concrete.
- The artifact graph provides natural destinations for findings.
- Workflow skills consult artifacts at session start, so persisted findings are actually retrieved.

### Potential Weaknesses
- The trigger is soft (agent self-classifies durability); some findings may be misclassified as ephemeral and lost.
- The directive lives in a *workspace-specific* document; it may not generalize to all OpenSpec contexts.
- No structural enforcement — an agent that ignores the directive faces no automated consequence.
- The directive doesn't specify *granularity* — small findings may be over-captured; large findings may be under-captured.
- Capturing findings at high-frequency could bloat artifacts, slowing future sessions.

### Comparable Approaches
- **Claude Code**: memory file (`CLAUDE.md`) serves a similar purpose; less structured than OpenSpec's artifact graph but more lightweight.
- **Cursor**: `cursor-rules` and persistent memories serve cross-session continuity at host level rather than project level.
- **BMAD**: agent-specific memory; epic/story documents serve as continuity substrate.
- **Spec Kit**: spec/plan/tasks artifacts serve as continuity substrate, but no explicit "capture findings to artifact" directive.
- **GSD**: planner artifacts serve as continuity substrate.

OpenSpec's distinctive feature is the **explicit directive coupled with a multi-artifact graph**: the framework names the failure mode, names the destination, and provides the structural mechanism. Most other frameworks have either the directive *or* the substrate but not both as deliberately coupled.
