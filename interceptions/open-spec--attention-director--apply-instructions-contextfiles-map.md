# Interception: `openspec instructions apply --json` for ContextFiles Map (Pre-Implementation)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: attention-director
- **Target Failure Mode**: Implementation-without-context — when the agent enters apply or verify mode, it could begin acting on tasks/checking implementation without re-reading the artifacts (proposal, specs, design, tasks) that constrain the work, leading to implementations that drift from spec
- **Delivery Mechanism**: prompt-text (per-step CLI invocation with explicit "Read every file path" instruction)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/apply-change.ts`
- **Lines**: 36-58
- **Quote**:
> 3. **Get apply instructions**
>
>    ```bash
>    openspec instructions apply --change "<name>" --json
>    ```
>
>    This returns:
>    - `contextFiles`: artifact ID -> array of concrete file paths (varies by schema - could be proposal/specs/design/tasks or spec/tests/implementation/docs)
>    - Progress (total, complete, remaining)
>    - Task list with status
>    - Dynamic instruction based on current state
>
>    **Handle states:**
>    - If `state: "blocked"` (missing artifacts): show message, suggest using openspec-continue-change
>    - If `state: "all_done"`: congratulate, suggest archive
>    - Otherwise: proceed to implementation
>
> 4. **Read context files**
>
>    Read every file path listed under `contextFiles` from the apply instructions output.
>    The files depend on the schema being used:
>    - **spec-driven**: proposal, specs, design, tasks
>    - Other schemas: follow the contextFiles from CLI output

- **File**: `src/core/templates/workflows/verify-change.ts`
- **Lines**: 37-43
- **Quote**:
> 3. **Get the change directory and load artifacts**
>
>    ```bash
>    openspec instructions apply --change "<name>" --json
>    ```
>
>    This returns the change directory and `contextFiles` (artifact ID -> array of concrete file paths). Read all available artifacts from `contextFiles`.

## The Interception

### Trigger
Activates at the *start* of apply or verify, before any task work or verification logic. The trigger is the workflow's entry into action-mode (post-orientation, pre-execution).

### Redirect
Agent attention is redirected from "I remember the artifacts; I'll just start implementing tasks" to "load all relevant artifact files into my reasoning context before any action." The redirect routes through the `contextFiles` map which is keyed by artifact ID and emits arrays of concrete file paths.

The redirect's distinctive feature: it routes attention through a *schema-agnostic* mapping. The agent doesn't know whether it's reading `proposal.md / specs / design.md / tasks.md` (spec-driven) or `spec / tests / implementation / docs` (a hypothetical alternative schema) — it follows whatever the CLI provides.

### Mechanism
*Procedural step pair*:
1. *Step 3 — Get instructions*: fetch the JSON.
2. *Step 4 — Read context files*: explicit "Read every file path listed under `contextFiles`" — the agent must enumerate and consume all paths.

Two complementary mechanisms:
- The CLI emits a *concrete file-path map* (resolving schema's `generates` patterns to actual paths).
- The skill prompt explicitly directs the agent to read each path before proceeding.

The companion `open-spec--thought--anti-fabrication-use-contextfiles` interception strengthens this: the agent must read paths *from the JSON*, not from convention.

The mechanism's design is a precise compromise: the agent doesn't have to *load all artifacts* (only those the framework deems relevant), and doesn't have to *infer paths* (the CLI provides them). The agent's job is reduced to read-and-apply.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent enters apply mode with task-list assumptions and begins implementing without re-reading specs or design. Common failures:

1. *Implementation drifts from specs*: agent's mental model of "what the requirement says" is approximated; the actual requirement text contains constraints the agent missed.
2. *Design decisions ignored*: design.md says "use Redis for caching" but the agent, working from memory, implements with in-memory cache. Design adherence breaks silently.
3. *Schema-specific files missed*: in non-default schemas, the relevant artifacts may have unexpected names. Without contextFiles, the agent reads the wrong files.
4. *Verify operates on stale data*: verify is supposed to compare implementation against specs; without re-reading specs, verify's comparison is fictional.

The interception forces *re-grounding in artifact content* before action. This is especially valuable in long sessions where artifact content has been edited since the agent last saw it.

### How Common Is This Failure
The framework's choice to make this a separate `instructions apply` CLI command (rather than rolling it into status) indicates the importance. The contextFiles map exists *specifically* for this orientation step.

### Model Specificity
Universal. Stronger in models with strong "act now" RLHF where re-reading is dispreferred. Verify and apply are precisely the modes where the LLM most wants to skip orientation and dive into action.

## Layering

### Layer Depth
First-order attention director, specialized for apply/verify. Layered with `open-spec--attention-director--mandatory-status-json-query` (workflow-start orientation) and `open-spec--attention-director--instructions-json-before-artifact` (per-artifact creation orientation). The three together form an attention-director cascade: orient at workflow start → re-orient before each artifact → re-orient before implementation/verification.

### Related Interceptions
- `open-spec--attention-director--mandatory-status-json-query` — broader workflow-level director
- `open-spec--attention-director--instructions-json-before-artifact` — per-artifact director
- `open-spec--thought--anti-fabrication-use-contextfiles` — the rule that protects the agent from falling back to fabricated paths
- `open-spec--failure-mode-countermeasure--three-dimension-verify` — the verify report structure that depends on having read the artifacts

### Guards Pattern
Guards the *artifact-as-contract* pattern. Implementation/verification must be grounded in the actual artifacts; without re-reading, the contract is approximate.

### Based On Assumption
- Mental representations of artifact content drift across turns
- Re-reading is cheaper than divergent action
- The CLI's contextFiles map is more authoritative than agent inference about which files matter

## Effectiveness

### Evidence of Effectiveness
- The dedicated `instructions apply` CLI command is structurally distinct from `instructions <artifact-id>` — the framework recognized apply needs a different shape of context (a multi-artifact bundle, not single-artifact scaffolding).
- The "Read every file path" phrasing is explicit (not "consider reading" or "if relevant").
- The state-based handling (`blocked` / `all_done` / `proceed`) provides explicit redirects for each case.
- Both apply and verify use the same CLI command, forcing the same orientation discipline in two skills.

### Potential Weaknesses
- The agent could read the JSON and skip some file paths (large bundles tempt selective reading).
- ContextFiles is keyed by artifact ID, so an agent can be misled if a specific artifact's contextFiles array is empty (e.g., no design.md exists) — the agent might assume nothing relevant exists.
- The director gets the agent to *read*; nothing enforces the agent to *use* what was read in subsequent reasoning.

### Comparable Approaches
- **Spec Kit**: `spec-kit--attention-director--checklist-status-check.md` — adjacent (consult derived state before action).
- **BMAD**: `bmad--attention-director--read-complete-sprint-status-file.md` — same shape (read full status before action).
- **Claude Code**: `claude-code--attention-director--parallel-exploration-before-design.md` — closer in spirit (explicit pre-action exploration mandate).
- **GSD**: planner re-reads plan files at multiple checkpoints — matches OpenSpec's repeated-orientation philosophy.
