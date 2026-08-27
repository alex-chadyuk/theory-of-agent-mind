# Theory: State, Cascade, and Presumption — Not Rationalization Alone

## Metadata
- **Framework**: OpenSpec (`@fission-ai/openspec` 1.3.1)
- **Theory Type**: error-theory
- **Spectrum Position**: Moderate **architectural** (left-of-center): failures are traced to lost ground truth, dependency/order violations, merge cascades, and presumptive automation—not primarily to motivational “shortcut stories” in the model’s head.
- **Date Extracted**: 2026-05-07

## The Theory

OpenSpec’s implicit error model is that agents go wrong when **the workspace lies to them or they lie to themselves about workspace facts**: requirements live only in chat; they skip dependency order; they auto-pick changes or invent paths; parallel brownfield archives silently drop sibling scenarios; or exploration bleeds into implementation. Countermeasures therefore emphasize **CLI-mediated truth**, filesystem-backed readiness, explicit anti-presumption selection rules, documented structural gaps (parallel merge), and stance-level separation (explore vs implement)—rather than exhaustive tables of psychological excuses. Psychological interception exists (anti-mirror, calibrated severity), but the **dominant fear is epistemic and architectural**: wrong state, wrong order, wrong merge semantics.

## Spectrum Positioning

### The Spectrum
What fundamentally breaks agent work—internal rationalization vs. external/contextual failure modes?
- `psychological` ←——————→ `architectural`

### This Framework's Position
OpenSpec sits **toward architectural**. Evidence includes mandatory status/instruction JSON as authority, DAG readiness blocking, explicit cascade-threat assumptions for parallel archive, operator-owned environment failures, and failure-mode countermeasures aimed at silent format drift and context loss—not a Superpowers-style rationalization corpus. Presumption (auto-select, fabrication of paths) is treated as **behavioral**, but it is consistently framed as fixable by **structural ritual** (always query CLI, never mirror prompts, user selects among changes).

### What the Opposite Would Look Like
A strongly **psychological** framework would treat “I’m done,” “good enough,” and “tests probably pass” as the prime hazards, and would deploy layered rationalization tables, contempt framing, and moral identity without investing in a parallel external state machine or documenting merge-semantics bugs as first-class threats.

## Evidence

### Assumptions Explained
- [assumptions/open-spec--development-workflow--specs-prevent-vibe-coding.md](../assumptions/open-spec--development-workflow--specs-prevent-vibe-coding.md) — Chat-history requirements as failure source; specs as architectural stabilizer.
- [assumptions/open-spec--threat-model--agent-presumption-is-primary-threat.md](../assumptions/open-spec--threat-model--agent-presumption-is-primary-threat.md) — Presumption (guessing selection/paths) as named adversary.
- [assumptions/open-spec--threat-model--cascade-silent-scenario-loss-on-parallel-archive.md](../assumptions/open-spec--threat-model--cascade-silent-scenario-loss-on-parallel-archive.md) — **Architectural** cascade failure; not explained by psychology alone.
- [assumptions/open-spec--llm-behavior--agents-can-fabricate-cli-output-paths.md](../assumptions/open-spec--llm-behavior--agents-can-fabricate-cli-output-paths.md) — Ground-truth fabrication as failure mode.
- [assumptions/open-spec--llm-behavior--agents-default-drift-into-implementation.md](../assumptions/open-spec--llm-behavior--agents-default-drift-into-implementation.md) — Mode bleed; intercepted via explore stance and guardrails.

### Patterns Explained
- [patterns/open-spec--organizational--pipeline-dag-topological-order.md](../patterns/open-spec--organizational--pipeline-dag-topological-order.md) — Order violations as structural failure.
- [patterns/open-spec--organizational--parallel-safety-and-merge-plan-gap.md](../patterns/open-spec--organizational--parallel-safety-and-merge-plan-gap.md) — Parallel safety as architectural risk surface.
- [patterns/open-spec--cognitive--cli-mediated-ground-truth.md](../patterns/open-spec--cognitive--cli-mediated-ground-truth.md) — Epistemic hygiene via CLI contract.

### Interceptions Explained
- [interceptions/open-spec--failure-mode-countermeasure--anti-hallucination-cli-json-authority.md](../interceptions/open-spec--failure-mode-countermeasure--anti-hallucination-cli-json-authority.md) — Forces agent to treat CLI output as ground truth.
- [interceptions/open-spec--failure-mode-countermeasure--parallel-delta-no-conflict-ux-structural-gap.md](../interceptions/open-spec--failure-mode-countermeasure--parallel-delta-no-conflict-ux-structural-gap.md) — Documents structural remediation gap for cascade class failures.
- [interceptions/open-spec--failure-mode-countermeasure--anti-context-loss-continuity-direction.md](../interceptions/open-spec--failure-mode-countermeasure--anti-context-loss-continuity-direction.md) — Multi-session architectural continuity vs chat dependence.

## Explanatory Power

### What This Theory Predicts
If the theory is right, OpenSpec should invest heavily in **machine-checkable artifacts and CLI queries**, openly document **merge/order hazards**, and treat “agent lied about status” as secondary to “agent never queried status.” Surprising findings would include **replacing** CLI authority with long persuasive essays, or **ignoring** filesystem/merge semantics while expanding motivational interception libraries.

### Predictions Confirmed
Parallel-merge documentation and cascade assumptions; pervasive `openspec status --json` ritual; selection anti-presumption patterns; explore-as-stance against implement drift.

### Predictions Not Yet Tested
Whether **empirical agent runs** show larger incident rates from (a) rationalization/early-stop vs (b) parallel-archive/schema misuse in real teams—meta-think does not yet hold telemetry-backed breakdowns for OpenSpec-shaped workflows.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| OpenSpec | Moderate architectural | CLI JSON authority + cascade threat docs + DAG readiness |
| [Superpowers](../frameworks/superpowers.md) | Strongly psychological | Rationalization tables and anti-sycophancy as core failure model |
| [BMAD-METHOD](../frameworks/bmad.md) | Hybrid (psych + structure) | Skip-step adversary plus step-file/HALT **structural** circuit breakers |
| [Spec Kit](../frameworks/spec-kit.md) | Cognitive/structural template emphasis | Caps and templates correct spec cognition; less emphasis on merge cascades in analyzed corpus |

## Interactions With Other Theories

- **Compliance**: Architectural error theory predicts **structure-based compliance** (CLI/schema) rather than moral persuasion alone.
- **Quality**: Non-blocking verify aligns with treating some failures as **information surfacing** rather than halt-worthy moral lapses—consistent with cascade docs being honest warnings.
- **Specification**: Formal deltas reduce ambiguity-driven failures; explore stance catches discovery failures before they corrupt specs.
- **Autonomy**: Graduated autonomy works only if agents **query state**—same architectural epistemics.
- **Novelty**: Profile/adaptive flows change **which** rituals run, not whether JSON-grounded state matters.
- **Externalization**: Prosthetic files/CLI are the **physical substrate** that makes architectural errors visible and recoverable.
