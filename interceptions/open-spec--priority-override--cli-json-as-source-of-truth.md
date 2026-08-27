# Interception: CLI JSON Output as Source of Truth (Override Agent Assumptions)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: priority-override
- **Target Failure Mode**: Assumption-driven divergence — when the agent reasons from training-time priors about what files exist, what artifacts are ready, or what the next step should be, instead of consulting the runtime authority (the CLI), causing actions on stale or fabricated state
- **Delivery Mechanism**: prompt-text (repeated rules across all workflow skills) + structural-constraint (CLI JSON contract)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/templates/workflows/apply-change.ts`
- **Lines**: 150, 307
- **Quote**:
> - Use contextFiles from CLI output, don't assume specific file names

- **File**: `src/core/templates/workflows/continue-change.ts`
- **Lines**: 116
- **Quote**:
> - Use the schema's artifact sequence, don't assume specific artifact names

- **File**: `docs/opsx.md`
- **Lines**: 461–508 (section **Information Flow**)
- **Quote** (diagram + steps showing OPSX queries `openspec status --change … --json` then `openspec instructions … --json` — the section does not repeat the exact `contextFiles` sentence; that wording is primary evidence in `apply-change.ts` above):
> **OPSX** — agent queries for rich context:
>
> ```
>   User: "/opsx:continue"
>            │
>            ▼
>   ┌──────────────────────────────────────────────────────────────────────────┐
>   │  Step 1: Query current state                                             │
>   │  ┌────────────────────────────────────────────────────────────────────┐  │
>   │  │  $ openspec status --change "add-auth" --json                      │  │
> ```

- **File**: `src/core/templates/workflows/propose.ts`
- **Lines**: 44-50, 75-77
- **Quote**:
>    ```bash
>    openspec status --change "<name>" --json
>    ```
>    Parse the JSON to get:
>    - `applyRequires`: array of artifact IDs needed before implementation (e.g., `["tasks"]`)
>    - `artifacts`: list of all artifacts with their status and dependencies
> ...
>    b. **Continue until all `applyRequires` artifacts are complete**
>       - After creating each artifact, re-run `openspec status --change "<name>" --json`
>       - Check if every artifact ID in `applyRequires` has `status: "done"` in the artifacts array

## The Interception

### Trigger
Always-on across every workflow skill. The trigger is *every decision point* where the agent could either (a) infer state from priors / earlier turns / conventional layout, or (b) re-query the CLI. The framework consistently routes (b) and prohibits (a).

### Redirect
Agent reasoning is redirected from "I know what state is" to "the CLI tells me what state is." Each workflow skill begins with `openspec status --change <name> --json` (or `openspec list --json`), and re-queries between every artifact creation. The CLI's JSON output overrides the agent's accumulated context.

### Mechanism
Multi-layer delivery:
1. *Structural*: the CLI JSON contract emits typed fields (`schemaName`, `artifacts`, `applyRequires`, `isComplete`, `contextFiles`, `outputPath`) — agents consume rather than reproduce.
2. *Procedural* (in every skill): step lists explicitly route through the CLI before any decision. E.g., `propose.ts:43-50` (status before artifact creation), `propose.ts:75-77` (re-query between artifacts).
3. *Negative imperatives* (across multiple skills): `don't assume specific file names`, `don't assume specific artifact names`, `Use contextFiles from CLI output`.
4. *Field-level annotations*: each JSON field's description in skill prompts explicitly tells the agent how to use it.

The `re-run \`openspec status --change "<name>" --json\` after creating each artifact` rule (propose.ts:75) is the most aggressive form: even within a single agent turn, the agent must re-query rather than maintain a mental state-cache. State *must* come from the CLI.

The mechanism's design choice: rather than asking the agent to be careful about state, the framework eliminates the need for agent-side state by making CLI consultation cheap and frequent.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent maintains a mental model of "what state is" based on:
- The actions it took this turn ("I created proposal.md, so proposal is done").
- Its training prior ("OpenSpec changes have proposal/spec/design/tasks").
- The user's earlier statements ("we're working on add-auth").

This mental model drifts:
- A user edit between agent actions changes filesystem state without the agent's knowledge.
- A second concurrent OpenSpec session (another window) changes status under the agent.
- The agent's "I created X" claim might be inaccurate (write failed silently).
- Schema-specific artifact names diverge from the agent's prior.

The CLI JSON authority resets the agent's mental model on every query. The agent's reasoning becomes stateless-with-respect-to-state: each decision is made on freshly-queried ground truth.

A specific case: the agent creates `proposal.md`, mentally marks it `done`, and immediately attempts to create `specs/<capability>/spec.md`. Without re-querying, the agent doesn't know whether the proposal write succeeded, whether it parsed correctly, or whether the change's schema actually requires specs at this stage. Re-querying via `openspec status --json` answers all three.

### How Common Is This Failure
Universal in stateful agentic flows. LLMs accumulate context-window state and use it as if it were ground truth. The cost is silent divergence from real state.

### Model Specificity
Universal but stronger in models with longer effective context windows — these models are *better* at maintaining stale state, which makes the failure more pernicious.

## Layering

### Layer Depth
First-order priority-override (CLI > agent assumption). The stateless-querying pattern is structurally enforced by the CLI's `detectCompleted` function (`state.ts`), which computes status from filesystem existence on every call. There is no JSON state file to drift, so the override is always trivially correct.

### Related Interceptions
- `open-spec--thought--anti-fabrication-use-contextfiles` — specific instance for path knowledge
- `open-spec--attention-director--mandatory-status-json-query` — the attention director that *forces* the consultation
- `open-spec--attention-director--instructions-json-before-artifact` — sub-rule for artifact creation
- `open-spec--priority-override--schema-resolution-chain` — adjacent priority override at the schema level

### Guards Pattern
Guards the *JSON-mediated context handoff* pattern that is OpenSpec's core orchestration mechanism. Without it, the JSON contract is purely advisory.

### Based On Assumption
- LLM mental state drifts; filesystem state does not (modulo concurrent edits)
- CLI calls are cheap (~10ms each per the project-config.ts performance note)
- Stateless-querying is more reliable than careful state-tracking
- The CLI is the only authoritative source for state because filesystem-existence is the state-detection rule

## Effectiveness

### Evidence of Effectiveness
- The CLI JSON contract has 9+ typed fields per response, indicating the framework has invested heavily in making the contract complete (so the agent has no excuse to fall back on assumption).
- The `re-run after each artifact` rule (propose.ts:75-77) is unusually aggressive — most frameworks let agents accumulate state across a turn.
- `detectCompleted` computes status from filesystem on every call (no caching) — structural enforcement that the CLI cannot drift either.
- The repetition of `don't assume specific file names` / `don't assume specific artifact names` across skills suggests calibration against observed assumption-drift.

### Potential Weaknesses
- The agent could query the CLI and *misread* the JSON (e.g., treat `status: "ready"` as `done`). Reading errors are not caught.
- Re-querying takes tokens (each JSON output is ~200-500 tokens) — high-frequency queries inflate context. The framework trades context cost for state correctness.
- The rule does not prevent the agent from injecting its assumptions into the *interpretation* of the JSON ("the CLI says only `tasks` is required, but I think we should also create `design.md`").

### Comparable Approaches
- **Spec Kit**: `spec-kit--attention-director--prerequisite-script-execution.md` — closely analogous. Both frameworks force agents through a pre-action CLI call.
- **BMAD**: step-file-based — each step is loaded fresh from disk. Different mechanism (load step file vs. query state) but same underlying instinct (don't trust agent memory).
- **Claude Code**: memory-file pre-flight selection — different domain (memory) but same pattern (always consult authoritative source).
- **GSD**: `gsd-planner` agent forces re-reading of the plan at multiple checkpoints — same anti-mental-state-drift instinct.
