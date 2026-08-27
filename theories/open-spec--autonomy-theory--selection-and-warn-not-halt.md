# Theory: Selection Authority and Warn-Not-Halt Autonomy

## Metadata
- **Framework**: OpenSpec (`@fission-ai/openspec` 1.3.1)
- **Theory Type**: autonomy-theory
- **Spectrum Position**: **Graduated autonomy**: agents loop within CLI-informed readiness and checkbox tasks with enumerated pause conditions, but **humans retain selection authority** across ambiguous changes; serious issues surface as warnings or confirmations—not continuous HALT microsteps—yielding wider autonomous bands between checkpoints than BMAD-style halts while narrower than unconstrained agent improvisation.
- **Date Extracted**: 2026-05-07

## The Theory

OpenSpec distributes autonomy by **outsourcing phase truth to files + CLI** while reserving **ambiguous choices for users**. Agents may iterate propose/ff loops, apply tasks, sync merges, and attempt archives when warnings accepted—reflecting trust in structured artifacts—but repeated prompts forbid guessing among multiple active changes (singular-default carve-outs acknowledged elsewhere). Verify’s non-blocking design explicitly refuses to act as a circuit breaker on closure. Pause enumerations on apply/explore emphasize judgment pivots (unclear tasks, design mismatch, blockers) rather than persona-driven moral halts. Net: autonomy rises when state is unambiguous; **human checkpoints concentrate on selection and consent-to-risk**, not omnipresent methodology enforcement.

## Spectrum Positioning

### The Spectrum
Who decides when the agent may proceed?
- `constant-oversight` ←——————→ `graduated-autonomy`

### This Framework's Position
OpenSpec sits **clearly toward graduated autonomy** vs frameworks with dense mandatory halt grids. Oversight spikes at change selection, archive confirmation around incompleteness, and feedback submission approval—not at every micro artifact transition.

### What the Opposite Would Look Like
Constant oversight would encode HALT taxonomy interrupting execution routinely, freeze tags blocking edits after approvals, or mandatory independent review agents before any merge—autonomy gaps would be narrow and frequent.

## Evidence

### Assumptions Explained
- [assumptions/open-spec--user-interaction--user-as-final-selector.md](../assumptions/open-spec--user-interaction--user-as-final-selector.md) — Human selector model for ambiguous choices.
- [assumptions/open-spec--user-interaction--user-reviews-and-approves-feedback-drafts.md](../assumptions/open-spec--user-interaction--user-reviews-and-approves-feedback-drafts.md) — Explicit human gate on outbound feedback.
- [assumptions/open-spec--development-workflow--actions-not-phase-gates.md](../assumptions/open-spec--development-workflow--actions-not-phase-gates.md) — Anti-waterfall autonomy philosophy.

### Patterns Explained
- [patterns/open-spec--behavioral--always-ask-selection.md](../patterns/open-spec--behavioral--always-ask-selection.md) — Selection ritual when ambiguity exists.
- [patterns/open-spec--behavioral--pause-conditions-enumeration.md](../patterns/open-spec--behavioral--pause-conditions-enumeration.md) — Enumerated autonomy breakpoints tied to substance, not phase cosmetics.
- [patterns/open-spec--behavioral--warn-not-block-archive.md](../patterns/open-spec--behavioral--warn-not-block-archive.md) — Permissive closure with friction.

### Interceptions Explained
- [interceptions/open-spec--priority-override--user-selection-authority.md](../interceptions/open-spec--priority-override--user-selection-authority.md) — Overrides agent guessing among changes.
- [interceptions/open-spec--priority-override--warn-not-block-verify.md](../interceptions/open-spec--priority-override--warn-not-block-verify.md) — Autonomy to archive despite audit severity.
- [interceptions/open-spec--thought--auto-select-avoidance.md](../interceptions/open-spec--thought--auto-select-avoidance.md) — Thought-level guard against presumptive autonomy expansion.

## Explanatory Power

### What This Theory Predicts
Features should add **clarifying prompts or CLI disambiguation** before adding new halt classes. Surprising moves would include mandatory human approval per artifact creation while keeping verify non-blocking—internally inconsistent autonomy priors.

### Predictions Confirmed
Selection skills cluster; warn-not-block verify/archive pair; apply pause list without global HALT engineering.

### Predictions Not Yet Tested
Empirical measurement of **how often** users override incomplete-archive warnings vs abort—would test whether graduated autonomy stays safe in practice.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| OpenSpec | Graduated autonomy | User selection + pause enumerations + warn-not-block verify/archive |
| [BMAD-METHOD](../frameworks/bmad.md) | Checkpoint-gated with HALT exceptions | Dense planning checkpoints + HALT circuit breaker framing |
| [Spec Kit](../frameworks/spec-kit.md) | Stage-boundary oversight | Manual command chaining + checklist/implement stops |
| [Superpowers](../frameworks/superpowers.md) | Constant oversight via gates | Phase approvals and design gate enforcement |

## Interactions With Other Theories

- **Error**: Selection authority targets presumption failures; graduated autonomy assumes **CLI clarity** reduces wrong autonomous strides.
- **Compliance**: Structural contracts enable autonomy **within** rails—freedom rises when JSON says ready.
- **Quality**: Non-blocking audits shift responsibility for **final outcome quality** back to human judgment post-warning.
- **Specification**: Formal deltas constrain autonomous implementation scope; explore restricts autonomy differently (read-only).
- **Novelty**: Profile choice expands autonomy surface (more loops/skills) for veterans without changing selector ethics.
- **Externalization**: Visible tasks/checkboxes let humans audit autonomy **after the fact**.
