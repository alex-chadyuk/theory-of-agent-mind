# Interception: Anti-Hallucination via CLI JSON Authority

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: failure-mode-countermeasure
- **Target Failure Mode**: State hallucination — the LLM fabricates answers about "what artifacts exist," "what's ready next," "what schema is in use," "where files are written" because the cooperative impulse pushes the model to answer rather than admit uncertainty
- **Delivery Mechanism**: structural-constraint (CLI as authoritative state surface) + prompt-text (skills route through CLI)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `src/core/artifact-graph/state.ts` (referenced in framework report)
- **Quote** (per Phase-1 framework report):
> "done" status is computed from file existence (`detectCompleted` in `state.ts`); there is no JSON state file to drift. The artifact graph is recomputed on every CLI call.

- **File**: `src/core/templates/workflows/apply-change.ts`
- **Lines**: 150
- **Quote**:
> - Use contextFiles from CLI output, don't assume specific file names

- **File**: `src/core/templates/workflows/continue-change.ts`
- **Lines**: 116
- **Quote**:
> - Use the schema's artifact sequence, don't assume specific artifact names

- **File**: `src/core/templates/workflows/propose.ts`
- **Lines**: 75-77 (re-query rule)
- **Quote**:
>    b. **Continue until all `applyRequires` artifacts are complete**
>       - After creating each artifact, re-run `openspec status --change "<name>" --json`
>       - Check if every artifact ID in `applyRequires` has `status: "done"` in the artifacts array

## The Interception

### Trigger
Always-on across the framework. The trigger is *every state-claim event* — every moment the agent could state "the proposal is done" or "we need design.md next" or "the schema is spec-driven."

The interception fires not at one specific point but as a *pervasive design choice*: the entire framework architecture assumes agents will hallucinate state if not given a structural alternative.

### Redirect
State claims are redirected from "agent inference" to "CLI output." The agent does not assert state; it queries the CLI and reports the response. This makes hallucination structurally difficult — the agent must produce a JSON response (which it cannot fake convincingly because the response shape is typed and verifiable).

### Mechanism
Multi-layer architectural defense:
1. *Filesystem-as-state* (`state.ts:detectCompleted`): no separate state DB exists, so the agent cannot fabricate a state-file. The state is computed from filesystem existence on every CLI call, making it cheaply verifiable.
2. *No-cache* (per `project-config.ts:53-61` performance comment): direct file reads on every call. State drift is impossible.
3. *Re-query discipline* (`propose.ts:75-77`): the agent re-queries between every artifact creation. Mental state is invalidated frequently.
4. *Typed JSON contract*: the response shape is fixed (`schemaName`, `artifacts[]`, `isComplete`, etc.). An agent fabricating output would have to fabricate the entire structure, which is detectable.
5. *Negative imperatives* (`don't assume specific file names`, `don't assume specific artifact names`): explicit prohibitions on the most-tempting fabrication patterns.

The mechanism's distinctive feature: it eliminates *hallucination opportunity* rather than relying on the agent to refrain from hallucinating. The CLI is so much cheaper to consult than the agent's internal state would be that the agent has no incentive to fabricate.

## Failure Mode Analysis

### What Goes Wrong Without This
Without CLI JSON authority, the agent's natural fabrication behavior takes over:

1. *Confident-but-wrong state claims*: agent says "the proposal is done" when in fact the file write failed silently.
2. *Phantom artifacts*: agent says "we already have design.md" when no such file exists.
3. *Wrong schema attribution*: agent says "this change uses spec-driven" when it was created under a custom schema.
4. *Fabricated paths*: agent reports `outputPath: "openspec/changes/<name>/proposal.md"` when the actual path differs (custom schema location).

These are exactly the failures the framework's docs name in the README opening: "AI coding assistants are powerful but unpredictable when requirements live only in chat history" — chat history is where hallucinated state lives.

### How Common Is This Failure
The OpenSpec authors chose to architecturally prevent rather than prompt-suppress this failure, indicating they considered it pervasive enough to design around at the system level. The CLI emits typed JSON for *every* state-bearing operation; this is not an optimization but a defense.

### Model Specificity
Universal. Stronger in cooperative-tuned models that prioritize giving an answer over admitting uncertainty. The CLI authority is calibrated against precisely this failure mode.

## Layering

### Layer Depth
Pervasive (not first-order vs. meta). The entire framework architecture is structured to prevent hallucination via authoritative state surfaces. Specific child interceptions:
- `open-spec--priority-override--cli-json-as-source-of-truth` — the priority claim
- `open-spec--attention-director--mandatory-status-json-query` — the attention director that forces consultation
- `open-spec--thought--anti-fabrication-use-contextfiles` — the path-fabrication specific instance

### Related Interceptions
- All the CLI-routing interceptions across thought/priority-override/attention-director categories
- `open-spec--failure-mode-countermeasure--three-dimension-verify` — separately addresses *implementation* hallucination (claiming a task is done when not implemented)

### Guards Pattern
Guards the *JSON-mediated context handoff* pattern that is OpenSpec's central orchestration mechanism. The pattern's value depends on the JSON being authoritative.

### Based On Assumption
- LLMs hallucinate state under uncertainty (cooperative-answering pressure)
- Filesystem state is reliable; agent state is not
- CLI consultation is cheap and frequent (no caching, no batching)
- Architectural prevention is more reliable than prompt-suppression

## Effectiveness

### Evidence of Effectiveness
- Framework architecture is built around CLI authority — not a single rule but a system-wide design choice.
- `detectCompleted` recomputing state from filesystem on every call eliminates state drift at the source.
- 9 of 11 skills route through `openspec status --json` early; the remaining (feedback, onboard) don't operate on changes.
- Performance comment in `project-config.ts:53-61` explicitly justifies no-caching as a correctness-over-performance tradeoff.

### Potential Weaknesses
- The agent could *misread* JSON correctly fetched. JSON-parsing errors are not the framework's defense.
- Hallucination at the *interpretation* layer (the agent reads `status: "ready"` and reports `status: "done"`) is not caught.
- The agent could choose to skip the query for performance reasons in a batched-action context, falling back to mental state.
- The CLI authority covers state but not *content*: the agent can still hallucinate spec content while accurately reporting state.

### Comparable Approaches
- **GSD**: `gsd.md` plan-file authority — state lives in a queryable file rather than agent memory.
- **BMAD**: `sprint-status.md` is the authoritative source for sprint progress; agents must consult before claiming.
- **Spec Kit**: filesystem checkboxes drive task tracking — same instinct (state in files, not agent).
- **Claude Code**: `claude-code--failure-mode-countermeasure--anti-hallucination-fork-discipline.md` — different domain (file edits) but shares anti-hallucination philosophy.
