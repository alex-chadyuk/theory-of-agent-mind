# Theory: Surface Truth Without Blocking Gates

## Metadata
- **Framework**: OpenSpec (`@fission-ai/openspec` 1.3.1)
- **Theory Type**: quality-theory
- **Spectrum Position**: **Outcome-leaning hybrid**: “done” is anchored to auditable artifacts (checkbox tasks, merged deltas, validator-clean archives) and substantively audited dimensions when verify runs—but **critical findings do not hard-stop archive**, aligning quality with **surfaced accountability** more than ritual completeness.
- **Date Extracted**: 2026-05-07

## The Theory

OpenSpec defines quality as **externally checkable progress plus optional depth**, not uniform phase purity. Tasks checkboxes are treated as the implementation source of truth; CLI validation enforces spec grammar; verify applies a three-dimension scorecard—yet verify explicitly **does not block** archival closure, and archive proceeds with warnings when work looks incomplete. The implicit model is that agents (and teams) optimize for declared closure unless friction is low enough to fix issues; therefore the framework **preferentially lowers gate friction while raising observability**—closer to outcome-visible truth than to BMAD-style dense halt gates or Spec Kit checklist hard-stops.

## Spectrum Positioning

### The Spectrum
What does “good” mean operationally?
- `process-correct` ←——————→ `outcome-correct`

### This Framework's Position
OpenSpec sits **right of center toward outcome-correct**: checkbox and delta artifacts aim at **what shipped matches what was agreed**, while verify’s non-blocking posture de-emphasizes “every qualitative audit passed before closing.” Strict schema correctness is **process** at the spec layer, but it serves traceability for outcomes during brownfield merges rather than ceremonial phase advancement.

### What the Opposite Would Look Like
A process-pure framework would **forbid** advancing while any CRITICAL audit remains, mandate checklist completion before implement, or treat archive as impossible until independent adversarial reviews pass—quality would be defined primarily by **completed institutional steps**.

## Evidence

### Assumptions Explained
- [assumptions/open-spec--development-workflow--checkbox-tasks-are-source-of-truth.md](../assumptions/open-spec--development-workflow--checkbox-tasks-are-source-of-truth.md) — Outcome trace via task checkboxes.
- [assumptions/open-spec--development-workflow--actions-not-phase-gates.md](../assumptions/open-spec--development-workflow--actions-not-phase-gates.md) — Rejects waterfall purity as quality definition.

### Patterns Explained
- [patterns/open-spec--behavioral--tasks-checkbox-discipline.md](../patterns/open-spec--behavioral--tasks-checkbox-discipline.md) — Behavioral anchor for implementation completeness.
- [patterns/open-spec--economic--non-blocking-verify-investment.md](../patterns/open-spec--economic--non-blocking-verify-investment.md) — Economic/design choice: verify as signal, not embargo.
- [patterns/open-spec--behavioral--warn-not-block-archive.md](../patterns/open-spec--behavioral--warn-not-block-archive.md) — Archive permissive with friction via warnings.
- [patterns/open-spec--cognitive--three-dimension-audit-reasoning.md](../patterns/open-spec--cognitive--three-dimension-audit-reasoning.md) — Outcome-oriented audit dimensions when invoked.

### Interceptions Explained
- [interceptions/open-spec--priority-override--warn-not-block-verify.md](../interceptions/open-spec--priority-override--warn-not-block-verify.md) — Explicit priority: verification severity ≠ workflow halt.
- [interceptions/open-spec--failure-mode-countermeasure--three-dimension-verify.md](../interceptions/open-spec--failure-mode-countermeasure--three-dimension-verify.md) — Depth mechanism without mandatory enforcement closure.

## Explanatory Power

### What This Theory Predicts
If correct, OpenSpec should resist adding **hard constitutional gates** analogous to Spec Kit’s strongest stops, preferring **warnings, confirmations, and validator errors on destructive ops**. Expanding quality should appear as **richer verify reports** or **better merge semantics**, not more mandatory human phases.

### Predictions Confirmed
Documented verify-non-blocking posture; warn-not-block archive pattern; checkbox SoT assumption cluster.

### Predictions Not Yet Tested
Whether teams using OpenSpec **accumulate unfixed CRITICAL verify debt** over time (quality erosion) vs naturally repair due to visibility—longitudinal usage data not present in KB.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| OpenSpec | Outcome-leaning hybrid | Checkbox SoT + 3D verify + explicit warn-not-block priority |
| [BMAD-METHOD](../frameworks/bmad.md) | Process-first with outcome backstops | TDD mandates + multi-gate reviews + HALT circuit breaker |
| [Spec Kit](../frameworks/spec-kit.md) | Specification-process correctness | Checklist/implement gates and constitution severity framing |
| [Superpowers](../frameworks/superpowers.md) | Strongly process-correct | Iron-law TDD and staged approvals as definition of quality |

## Interactions With Other Theories

- **Error**: Surfacing without blocking trades **cascade prevention** for human diligence—consistent with documenting merge hazards honestly rather than pretending gates eliminated them.
- **Compliance**: Structural validators enforce **artifact grammar quality**; soft gates mean psychological pressure is **not** used to finish audits.
- **Specification**: Better deltas improve downstream outcome correctness; fluid edits assume humans/agents revise artifacts when verify warns.
- **Autonomy**: Warn-not-block expands autonomous closure **at the cost** of trusting user/agent judgment after warnings.
- **Novelty**: Optional verify (expanded profile) lets teams tune **how much outcome scrutiny** they buy per change.
- **Externalization**: Checkbox files and verify reports **externalize** quality state for asynchronous human review.
