# Theory: Filesystem and CLI as Prosthetic Cognition

## Metadata
- **Framework**: OpenSpec (`@fission-ai/openspec` 1.3.1)
- **Theory Type**: externalization-theory
- **Spectrum Position**: Strong **prosthetic-cognition**: reasoning state, readiness, constraints, and auditing artifacts live in `openspec/` trees, per-change folders, checkbox tasks, and CLI-emitted JSON—not principally in the rolling chat transcript; instruction loader injects capped context/rules per request while README pushes broader context hygiene onto the host agent/user.
- **Date Extracted**: 2026-05-07

## The Theory

OpenSpec assumes durable work requires **external cognitive scaffolding**. Long-lived specs accumulate canonical intent; short-lived changes encapsulate deltas; `.openspec.yaml` pins schema lineage; filesystem existence acts as the completion bitfield for DAG readiness; `openspec status` / `openspec instructions` / `instructions apply` maps tell agents which files constitute ground truth for the next move. Project `<context>` and `<rules>` externalize conventions into repeatable injections rather than hoping the model recalls prior turns. This architecture shifts cognition **from volatile dialogue to inspectable files + contracts**, aligning multi-session work with artifact edits instead of chat replay—explicitly echoed in continuity-direction materials about not depending on chat history for durable decisions.

## Spectrum Positioning

### The Spectrum
Where does thinking live?
- `cognition-in-context` ←——————→ `prosthetic-cognition`

### This Framework's Position
OpenSpec sits **right of center—strong prosthetic**. Chat remains the interaction surface, but authoritative progress and intent are **file- and CLI-backed**. Contrast: frameworks that primarily load procedural skills into prompt context without a comparable JSON+DAG filesystem contract lean more cognition-in-context.

### What the Opposite Would Look Like
Cognition-in-context dominance would track plans, specs, and approvals primarily inside prompts/hooks without reusable directory conventions—recovery after compaction would depend on model summaries, not structured deltas on disk.

## Evidence

### Assumptions Explained
- [assumptions/open-spec--agent-capability--filesystem-existence-as-state-machine.md](../assumptions/open-spec--agent-capability--filesystem-existence-as-state-machine.md) — Filesystem encodes workflow memory.
- [assumptions/open-spec--user-interaction--user-runs-cli-to-refresh-instructions.md](../assumptions/open-spec--user-interaction--user-runs-cli-to-refresh-instructions.md) — CLI as refresh prosthesis for prompts.
- [assumptions/open-spec--llm-behavior--user-must-defend-against-context-rot.md](../assumptions/open-spec--llm-behavior--user-must-defend-against-context-rot.md) — Acknowledges chat-window limits; artifact strategy compensates.

### Patterns Explained
- [patterns/open-spec--cognitive--cli-mediated-ground-truth.md](../patterns/open-spec--cognitive--cli-mediated-ground-truth.md) — Epistemic offload to CLI outputs.
- [patterns/open-spec--economic--per-request-context-injection.md](../patterns/open-spec--economic--per-request-context-injection.md) — Bounded externalized convention replay.
- [patterns/open-spec--organizational--artifact-cascade-spec-driven-narrowing.md](../patterns/open-spec--organizational--artifact-cascade-spec-driven-narrowing.md) — Persistent artifact narrowing chain externalizes decision scope.

### Interceptions Explained
- [interceptions/open-spec--attention-director--mandatory-status-json-query.md](../interceptions/open-spec--attention-director--mandatory-status-json-query.md) — Forces consultation with externalized state snapshot.
- [interceptions/open-spec--attention-director--instructions-json-before-artifact.md](../interceptions/open-spec--attention-director--instructions-json-before-artifact.md) — Schedules cognition via emitted instruction payloads.
- [interceptions/open-spec--attention-director--apply-instructions-contextfiles-map.md](../interceptions/open-spec--attention-director--apply-instructions-contextfiles-map.md) — Maps artifact IDs to filesystem reads—prosthetic indexing.
- [interceptions/open-spec--failure-mode-countermeasure--anti-context-loss-continuity-direction.md](../interceptions/open-spec--failure-mode-countermeasure--anti-context-loss-continuity-direction.md) — Explicit anti-chat-history dependence framing.

## Explanatory Power

### What This Theory Predicts
Investments should favor **better merge/state semantics**, richer `openspec view`/dashboard affordances, and workspace linking—because cognition already anchored offline. Surprising pivots would deprecate CLI JSON in favor of purely conversational orchestration without replacing file truth.

### Predictions Confirmed
Filesystem detection for readiness; instruction loader injection; continuity docs emphasizing artifact capture over chat.

### Predictions Not Yet Tested
Quantifying **how often** teams rely on CLI/dashboard vs mental chat tracking during interruptions—field usage metrics absent—would test prosthesis adoption depth.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| OpenSpec | Strong prosthetic-cognition | `openspec/` artifacts + CLI JSON maps + filesystem state machine |
| [Get-Shit-Done](../frameworks/get-shit-done.md) | Strong prosthetic | `.planning/` files as external working memory |
| [BMAD-METHOD](../frameworks/bmad.md) | Strong prosthetic | Step files + sprint/status artifacts distribute cognition |
| [Superpowers](../frameworks/superpowers.md) | More cognition-in-context | Skills + TodoWrite emphasize prompt-local scaffolding |

## Interactions With Other Theories

- **Error**: Prosthesis exposes presumption/fab failures when agents skip CLI queries—architectural visibility.
- **Compliance**: External contracts easier to validate than chat discipline alone—feeds structure-based compliance.
- **Quality**: Checkbox/tasks externalize implementation truth for audits aligned with outcome-leaning quality stance.
- **Specification**: Deltas + specs are **persistent translation layers** feeding prosthetic memory across sessions.
- **Autonomy**: File-backed readiness enables autonomy **without** constant human narration—until ambiguous selection arises.
- **Novelty**: Profiles alter **which prosthetic prompts** install, tuning cognitive offload surface area per team.
