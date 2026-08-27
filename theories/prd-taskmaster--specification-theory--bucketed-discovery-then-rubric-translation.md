# Theory: Bucketed Discovery into Rubric-Validated Translation — Hybrid Specification with Formal Downstream

## Metadata
- **Framework**: PRD-Taskmaster
- **Theory Type**: specification-theory
- **Spectrum Position**: hybrid — collaborative-discovery upstream (13 questions in 4 buckets) → strongly formal-translation downstream (template-driven PRD → 13-check rubric → JSON-marshaled handoff)
- **Date Extracted**: 2026-05-08

## The Theory

PRD-Taskmaster believes user intent must be translated into executable work through a *bucketed* upstream interview followed by a *deterministic* downstream rubric. The interview phase (Step 4: 13 questions in 4 buckets — Essential / Technical / Taskmaster-specific / Open-ended) is collaborative-discovery in spirit: the agent uses `AskUserQuestion` to elicit context the framework cannot infer, and the smart-defaults fallback covers under-specified responses by documenting assumptions. But once the answers exist, the framework abruptly switches modes: bucket answers are mapped to fixed sections of one of two PRD templates (comprehensive 12-section or minimal 6-section), the resulting markdown is graded by a 60-point rubric over heading regex + vague-word penalty, the score routes to one of four grade bands (EXCELLENT / GOOD / ACCEPTABLE / NEEDS_WORK), and the artifact is handed off to Taskmaster as a JSON-validated input. The framework's bet: discovery is the only phase where collaborative dialogue beats formal translation (because the user holds context the framework lacks), but every subsequent transformation can and should be formalized into a deterministic pipeline. The two phases meet at the PRD artifact, which is the fulcrum: discovery's job is to fill it; the rest of the framework's job is to validate, translate, and execute against it.

## Spectrum Positioning

### The Spectrum
- `collaborative-discovery` ←——————→ `formal-translation`
  - **collaborative-discovery**: intent emerges through dialogue; the spec co-evolves with the user's understanding; questions adapt to prior answers.
  - **formal-translation**: intent is mapped through fixed transformations; the spec is the output of a known pipeline; questions are fixed in shape and order.

### This Framework's Position
**Hybrid with a sharp phase boundary.** The framework is strongly collaborative in Step 4 alone and strongly formal everywhere else.

**Discovery is collaborative (Step 4):**
1. 13 questions in 4 buckets — bucket structure is fixed, but each question is answered through dialogue via `AskUserQuestion`.
2. The Essential bucket leans on user expertise about *the problem* (questions the framework cannot answer for the user).
3. The Open-ended question (Q13: "Anything else?") is an explicit acknowledgment that the framework cannot enumerate all relevant context.
4. "Smart defaults" with documented assumptions (`SKILL.md:114`) is a controlled relaxation — when the user under-specifies, the LLM fills in plausible defaults but explicitly records the assumption.

**Translation is formal (Steps 6, 7, 8, 9, 10):**
5. PRD generation maps bucket answers to fixed sections of one of two pre-authored templates. The user does not negotiate which sections appear.
6. Validation is deterministic: 13 checks, each implemented as regex/heading scan. No semantic evaluation.
7. Task count is formula-driven: `ceil(reqs × 1.5)`, clamped [10, 40]. Not negotiable.
8. USER-TEST insertion is formula-driven: every 5 tasks. Not adaptive.
9. Taskmaster handoff is JSON-marshaled. The agent does not re-paraphrase the PRD.

The discovery → formal phase boundary is sharp: the moment the 13 questions are answered, the user is no longer a participant in spec-shaping. The framework treats the boundary as the right place to fix the requirements (so they can be deterministically validated and downstreamed).

### What the Opposite Would Look Like
A purely collaborative-discovery framework (Get-Shit-Done's "dream-to-spec pipeline") would:
- Continue dialogue through the entire spec construction phase, refining sections through multi-turn conversation.
- Have no PRD template — the artifact emerges from the dialogue.
- Have no rubric — quality is judged conversationally.
- Allow the user to revise requirements at any time, re-routing through the pipeline.

A purely formal-translation framework (Spec Kit's `/specify → /plan → /tasks → /implement`) would:
- Have no discovery interview at all — the user submits a spec request and the framework formalizes it.
- Skip the bucket-question elicitation and instead have a fixed input format.
- Treat user intent as already-articulated — translation problem, not discovery problem.

PRD-Taskmaster's bucket interview is its concession to discovery; everything after is its commitment to formalization.

## Evidence

### Assumptions Explained
- `assumptions/prd-taskmaster--user-interaction--structured-input-via-13-questions.md` — Discovery is the elicitation method.
- `assumptions/prd-taskmaster--development-workflow--planning-is-95-percent-of-work.md` — Why discovery + formalization both matter.
- `assumptions/prd-taskmaster--llm-behavior--smart-defaults-when-user-underspecifies.md` — Controlled relaxation at the discovery layer.
- `assumptions/prd-taskmaster--development-workflow--13-checks-define-prd-quality.md` — The formal-validation criterion.
- `assumptions/prd-taskmaster--development-workflow--task-count-is-1.5x-requirements.md` — Formal task derivation.
- `assumptions/prd-taskmaster--development-workflow--standard-modern-stack-as-default.md` — Default-driven formalization for technical-bucket gaps.

### Patterns Explained
- `patterns/prd-taskmaster--cognitive--four-bucket-discovery-decomposition.md` — The cognitive shape of discovery.
- `patterns/prd-taskmaster--cognitive--analogical-prd-templating.md` — The 2FA worked-example as analogical scaffold during translation.
- `patterns/prd-taskmaster--organizational--artifact-cascade-prd-to-tasks.md` — The formal cascade through which intent becomes work.
- `patterns/prd-taskmaster--cognitive--smart-defaults-with-assumption-documentation.md` — Bridge from collaborative to formal.
- `patterns/prd-taskmaster--organizational--review-gate-validate-prd.md` — The formal gate at the end of translation.

### Interceptions Explained
- `interceptions/prd-taskmaster--thought--vague-language-pattern-scan.md` — Formal translation requires vagueness elimination; the regex enforces it.
- `interceptions/prd-taskmaster--attention-director--preflight-environmental-routing.md` — Discovery is preceded by formal state-routing, ensuring the right entry point.
- `interceptions/prd-taskmaster--priority-override--needs-work-soft-gate.md` — The translation rubric's gate.

## Explanatory Power

### What This Theory Predicts
- Discovery questions will be *fixed in count and shape* (not adaptive). **Confirmed**: 13 questions hard-coded in 4 buckets; adding a 14th requires editing SKILL.md.
- The discovery → formal boundary will have a clear, named transition. **Confirmed**: Step 4 (Discovery) → Step 6 (Generate PRD) with no further user-facing dialogue in between (Step 5 is taskmaster init).
- The framework will *not* allow dialogue to re-open the requirements after Step 7. **Confirmed**: NEEDS_WORK leads to a "fix and re-validate" loop, not to re-discovery.
- Formalization will rely on **templates** rather than agent generation, because templates produce rubric-checkable artifacts. **Confirmed**: 2 PRD templates; agent fills sections rather than authoring freeform.
- The framework's dogfood self-application (`.taskmaster/docs/prd.md`) will show the framework using its *own* discovery → formal pipeline on itself. **Confirmed**: 36 KB v4.0 PRD for "Agentic Arena-Based Skill Creation" was authored using this pipeline.

### Predictions Confirmed
All five — the spec architecture is consistent.

### Predictions Not Yet Tested
**Falsifiable prediction**: a future v4 will *not* add an "iterative-refinement" mode where the user can revise the PRD via additional dialogue rounds and the validator re-runs. The authors would view that as collapsing the phase boundary that makes formal translation possible.

**Second prediction**: if the framework introduces a third PRD template (beyond comprehensive/minimal), it will be a *new shape with a new section list*, not an *adaptive variant* of the existing templates. The framework's commitment to template-driven formalization predicts discrete options, not continuous adaptation.

**Third prediction**: the dogfooded `prd.md` (Agentic Arena PRD) will pass the framework's own validator at GOOD or EXCELLENT — if it doesn't, the authors' confidence in their own rubric is misplaced. (This is testable by running `cmd_validate_prd` against the dogfood file; not done in this analysis.)

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| **PRD-Taskmaster** | hybrid: discovery upstream → formal downstream | 13 bucketed questions then template-driven translation through deterministic rubric |
| Get-Shit-Done | strongly collaborative-discovery | "Dream-to-spec pipeline"; conversational throughout |
| Superpowers | strongly formal-translation | Formal design with gates |
| BMAD | center-left, blending discovery + formal artifact | Expert-facilitated collaborative discovery (multi-persona) |
| Spec Kit | moderate formal-translation with collaborative elements | Recommendation-first questioning; reasonable defaults |
| Claude Code | mode-dependent hybrid | Discovery in plan mode; formal in auto mode |
| OpenSpec | mid-spectrum leaning formal | RFC-2119 delta markdown with `explore` as discovery buffer |

PRD-Taskmaster is closest to Spec Kit and OpenSpec on this spectrum, but distinguished by the *sharpness* of the discovery → formal phase boundary. Where OpenSpec's `explore` workflow buffers ambiguity flexibly, PRD-Taskmaster's Step 4 is a fixed-shape gate.

## Interactions With Other Theories

- **Error Theory**: Vague-spec-as-contagion is the *justification* for sharp formalization — once requirements are fixed, vagueness can be lexically detected. Collaborative dialogue throughout would re-introduce vagueness on every iteration.
- **Compliance Theory**: Structural compliance produces formal translation; persuasion-compliance would produce ongoing dialogue. The framework's compliance bifurcation maps cleanly: discovery is the one space where the framework permits dialogue (because it cannot script user intent); afterwards, structural compliance dominates.
- **Quality Theory**: Process-correct upstream quality (the 13-check rubric) is *only* coherent if the spec is a formally-shaped artifact. Collaborative-discovery throughout would defeat the rubric.
- **Autonomy Theory**: Formal translation enables autonomous downstream work — once the spec is locked, the agent can execute without revisiting requirements. Collaborative discovery throughout would prevent autonomy.
- **Novelty Theory**: The 4-bucket discovery is the framework's *only* concession to novelty (the Open-ended Q13). Otherwise, formal translation is uniform across novelty levels.
- **Externalization Theory**: The PRD itself IS the prosthetic-cognition substrate — it externalizes the user's intent into a markdown file the framework, Taskmaster, and the implementing agent can all consult.
