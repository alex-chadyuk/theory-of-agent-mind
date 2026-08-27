# Theory: Cryptographically Auditable Process with Outcome Floor

## Metadata
- **Framework**: AI-SDLC
- **Theory Type**: quality-theory
- **Spectrum Position**: process-correct with a mandatory outcome-floor and a distinctive *cryptographic-auditability* register — quality is defined as a process that executed (verifiable by DSSE signature) AND produced passing tests (verifiable by CI), with the auditable trace being the framework's signature investment

## The Theory

AI-SDLC holds that quality is *neither* process-compliance alone *nor* outcome-correctness alone, but the *attestable conjunction* of the two: the process must have executed (multi-reviewer approval recorded in a DSSE envelope, cross-harness independence enforced, deterministic gates passed) *and* the outcome must be verifiable (tests pass, coverage ≥80%, schema valid, no critical/major findings unresolved). The framework's signature investment — the DSSE attestation envelope binding reviewer identity to `contentHashV4` file-state — makes process-correctness a *cryptographic fact*: an auditor can verify, weeks later and without trust, that a specific reviewer signed a specific file-state under specific harness-independence conditions. Quality is therefore not "the agent followed the rules" or "the code works" but "there exists a signed audit trail that proves the rules executed against this exact code." The outcome-floor (coverage gate, CI pass, schema validity) is *necessary but not sufficient* — passing tests with an unsigned attestation cannot merge, and a valid attestation over failing tests cannot merge. Quality becomes a dual gate where each side is independently structural.

## Spectrum Positioning

### The Spectrum

- `process-correct` ←——————→ `outcome-correct`
  - `process-correct`: quality is achieved by following correct procedures (TDD, code review, definition-of-done checklists). Verification = the process executed.
  - `outcome-correct`: quality is achieved by producing correct results (tests pass, goal achieved, behavior verified). Verification = the outcome matches.

### This Framework's Position

**Process-correct with mandatory outcome-floor.** AI-SDLC's signature move is *cryptographic auditability of the process*. Evidence:

1. **DSSE attestation as cryptographic process-record.** `ai-sdlc--development-workflow--dsse-attestation-binds-review-to-content` and `ai-sdlc--failure-mode-countermeasure--dsse-attestation-content-hash-v4` define quality as a signed envelope: ed25519 keypair-bound reviewer identity + harness ID + per-file `{path, headBlobSha}` map. Process-correctness becomes a verifiable cryptographic fact independent of agent self-report.

2. **Three parallel reviewers with cross-harness independence.** `ai-sdlc--organizational--three-parallel-reviewers-with-independence` + `ai-sdlc--failure-mode-countermeasure--cross-harness-independence-enforcement` ensure that `requiresIndependentHarnessFrom: implement` is enforced server-side. The process must execute with structurally diverse reviewers; the attestation records which harnesses ran.

3. **Verify-attestation as the merge-queue rollup.** `ai-sdlc--behavioral--verify-attestation-as-evidence-gate` makes the merge-queue rollup gate `ai-sdlc/pr-ready` *require* a valid attestation envelope. Process-correctness is the merge prerequisite.

4. **Outcome-floor: coverage 80%, CI pass, schema validity.** `ai-sdlc--behavioral-guardrail--coverage-80-percent-pre-push-gate` + `ai-sdlc--organizational--merge-queue-rollup-single-required-check` provide the outcome-correctness floor. Quality is not satisfied by attestation alone — the tests must pass and coverage must hold.

5. **Goal-backward definition-of-done.** `ai-sdlc--cognitive--goal-backward-definition-of-done` formalizes the outcome side. The framework requires that "done" be describable as a verifiable end-state, not merely a list of executed steps.

6. **Severity honesty with failure scenarios.** `ai-sdlc--llm-behavior--severity-honesty-requires-failure-scenario` requires reviewers to attach concrete failure scenarios to critical/major findings, preventing process-correct-but-substantively-noisy reviewer output. Quality embedded in the process record itself must be substantive.

7. **Evidence-first reviewer epistemology.** `ai-sdlc--cognitive--evidence-first-reviewer-epistemology` and the Scope Discipline principle (`ai-sdlc--thought--scope-discipline-do-not-flag-unchanged-code`) shape *what counts* as a quality finding. The process is calibrated, not arbitrary.

8. **Signal-over-noise as the governing review heuristic.** `ai-sdlc--failure-mode-countermeasure--signal-over-noise-golden-rule` instructs reviewers to suppress findings that lack failure scenarios. Quality is auditable *and* high-signal.

### What the Opposite Would Look Like

A purely process-correct framework (BMAD, Superpowers) would check definition-of-done lists, verify TDD adherence, count step completions — but would not require cryptographic signatures over the process. The process would be self-reported.

A purely outcome-correct framework (Get-Shit-Done) would care only that the tests pass and the goal-backward criteria match. Whether reviewers ran, on what harnesses, with what calibration would be invisible to the merge decision.

AI-SDLC sits at process-correct with a structural outcome-floor *and* a cryptographic process-record. The DSSE attestation is what no peer framework has: process-correctness made tamper-evident.

## Evidence

### Assumptions Explained

- **[ai-sdlc--development-workflow--dsse-attestation-binds-review-to-content](../assumptions/ai-sdlc--development-workflow--dsse-attestation-binds-review-to-content.md)** — Quality is a signed envelope. Process-correctness becomes cryptographic.
- **[ai-sdlc--development-workflow--80-percent-coverage-is-floor](../assumptions/ai-sdlc--development-workflow--80-percent-coverage-is-floor.md)** — The outcome-floor: coverage is a hard threshold, not a goal.
- **[ai-sdlc--development-workflow--single-rollup-gate-covers-everything](../assumptions/ai-sdlc--development-workflow--single-rollup-gate-covers-everything.md)** — One merge gate combines process-attestation + outcome-CI into a single signal.
- **[ai-sdlc--llm-behavior--severity-honesty-requires-failure-scenario](../assumptions/ai-sdlc--llm-behavior--severity-honesty-requires-failure-scenario.md)** — Quality findings must carry substance (failure scenarios) — process-record must be high-signal.
- **[ai-sdlc--llm-behavior--harness-diversity-reduces-correlated-error](../assumptions/ai-sdlc--llm-behavior--harness-diversity-reduces-correlated-error.md)** — Cross-harness independence is part of the quality definition, not a nice-to-have.
- **[ai-sdlc--llm-behavior--reviewer-calibration-via-exemplars](../assumptions/ai-sdlc--llm-behavior--reviewer-calibration-via-exemplars.md)** — Reviewers are calibrated against `review-exemplars.yaml`; quality is process-shaped by exemplar-bank, not by ad-hoc judgment.
- **[ai-sdlc--llm-behavior--reviewers-flag-deterministic-issues-without-correction](../assumptions/ai-sdlc--llm-behavior--reviewers-flag-deterministic-issues-without-correction.md)** — Reviewers must not silently fix issues; quality requires the finding to be recorded, not silently absorbed.

### Patterns Explained

- **[ai-sdlc--organizational--three-parallel-reviewers-with-independence](../patterns/ai-sdlc--organizational--three-parallel-reviewers-with-independence.md)** — The fan-out structure that produces multi-perspective quality.
- **[ai-sdlc--organizational--cross-harness-review-with-independence](../patterns/ai-sdlc--organizational--cross-harness-review-with-independence.md)** — Harness diversity as a quality property.
- **[ai-sdlc--cognitive--evidence-first-reviewer-epistemology](../patterns/ai-sdlc--cognitive--evidence-first-reviewer-epistemology.md)** — Quality findings must trace to evidence; epistemology is part of the quality theory.
- **[ai-sdlc--cognitive--goal-backward-definition-of-done](../patterns/ai-sdlc--cognitive--goal-backward-definition-of-done.md)** — Outcome-floor specification.
- **[ai-sdlc--behavioral--verify-attestation-as-evidence-gate](../patterns/ai-sdlc--behavioral--verify-attestation-as-evidence-gate.md)** — Quality is verifiable at the merge-queue boundary.
- **[ai-sdlc--cognitive--two-stage-deterministic-then-semantic](../patterns/ai-sdlc--cognitive--two-stage-deterministic-then-semantic.md)** — Quality assessment routes deterministic checks first, semantic checks second.
- **[ai-sdlc--cognitive--cli-does-math-llm-presents](../patterns/ai-sdlc--cognitive--cli-does-math-llm-presents.md)** — Quality computation is deterministic; the LLM is a presenter, not a judge.
- **[ai-sdlc--behavioral--incremental-review-content-hash-skip](../patterns/ai-sdlc--behavioral--incremental-review-content-hash-skip.md)** — `contentHashV4` enables incremental re-review on rebase; quality is bound to file-state hash, not PR number.

### Interceptions Explained

- **[ai-sdlc--failure-mode-countermeasure--dsse-attestation-content-hash-v4](../interceptions/ai-sdlc--failure-mode-countermeasure--dsse-attestation-content-hash-v4.md)** — The cryptographic process-record.
- **[ai-sdlc--failure-mode-countermeasure--cross-harness-independence-enforcement](../interceptions/ai-sdlc--failure-mode-countermeasure--cross-harness-independence-enforcement.md)** — Process-correctness enforced server-side.
- **[ai-sdlc--failure-mode-countermeasure--attestation-verify-mismatch-recovery](../interceptions/ai-sdlc--failure-mode-countermeasure--attestation-verify-mismatch-recovery.md)** — When the cryptographic record drifts from CI state, recover by re-signing — preserving the dual-gate invariant.
- **[ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical](../interceptions/ai-sdlc--failure-mode-countermeasure--auto-attestation-sign-mechanical.md)** — Attestation signing is mechanical, never LLM-decided.
- **[ai-sdlc--behavioral-guardrail--coverage-80-percent-pre-push-gate](../interceptions/ai-sdlc--behavioral-guardrail--coverage-80-percent-pre-push-gate.md)** — Outcome-floor enforcement.
- **[ai-sdlc--failure-mode-countermeasure--signal-over-noise-golden-rule](../interceptions/ai-sdlc--failure-mode-countermeasure--signal-over-noise-golden-rule.md)** — Quality of the process-record itself: no noise findings.
- **[ai-sdlc--thought--scope-discipline-do-not-flag-unchanged-code](../interceptions/ai-sdlc--thought--scope-discipline-do-not-flag-unchanged-code.md)** — Quality findings must respect the changeset boundary.
- **[ai-sdlc--thought--evidence-first-no-trace-no-flag](../interceptions/ai-sdlc--thought--evidence-first-no-trace-no-flag.md)** — No-trace-no-flag: process-correctness requires evidentiary findings.
- **[ai-sdlc--security-countermeasure--chore-commit-allowlist](../interceptions/ai-sdlc--security-countermeasure--chore-commit-allowlist.md)** — Meta-quality defense: the attestation itself must be tamper-resistant.

## Explanatory Power

### What This Theory Predicts

1. **Quality investments should grow on both axes simultaneously**: new attestation features should appear alongside new outcome-floor gates. Predict: if the framework adds a "security-scan-pass" gate, it will appear *both* as a new CI check *and* as a new field on the DSSE envelope.
2. **Process-record substance will be enforced more strictly over time.** Reviewer noise reduction (signal-over-noise) and severity honesty will get additional architectural enforcement.
3. **Adopters who skip the attestation should fail conformance even when their CI passes.** The conformance suite should treat process-record absence as a quality failure, not a documentation gap.
4. **Quality questions will route to "does the attestation say so?"** rather than "did the agent claim so?" — visible in incident postmortems.
5. **Test-pass-without-signed-attestation should produce a specific, named failure mode.** The framework predicts this as a recognizable orchestrator failure pattern (in fact: `AttestationVerifyMismatch`).

### Predictions Confirmed

- `contentHashV4` was added (AISDLC-193.1) to defend the attestation against sibling-PR rebase invalidation — the framework extended the cryptographic record rather than weakening the process-correctness requirement.
- `AttestationVerifyMismatch` is one of the 9 named orchestrator failure modes with a dedicated handler.
- The merge-queue rollup `ai-sdlc/pr-ready` combines process-attestation + outcome-CI into a single required check (single-rollup-gate pattern).
- The conformance suite at `conformance/tests/v1alpha1/` tests adopter implementations for attestation-related properties.
- `signal-over-noise-golden-rule` and `severity-honesty-requires-failure-scenario` formalize substance requirements on the process record.

### Predictions Not Yet Tested

- **DSSE attestation should outlive the agent that produced the work.** An adopter should be able to verify, six months after merge, that the attestation is valid against the historical file-state — even if the agent's model weights have been retired. Verifiable by running `verify-attestation.mjs` against a historical SHA.
- **Adopters with only outcome-CI but no DSSE will report more "passed CI but shipped wrong" incidents** than adopters with both. Empirically testable across the adopter population.
- **The framework should resist any redesign that allows merge with valid CI but invalid attestation** (or vice versa). The dual-gate is the theory's signature; collapsing it should be rejected.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| AI-SDLC | process-correct with outcome-floor and cryptographic-auditability register | DSSE attestation + contentHashV4 + cross-harness independence + 80% coverage floor + signal-over-noise reviewer principle |
| BMAD-METHOD | primarily process-correct with outcome verification | DoD checklists + 4-gate validation cascade + "ACTUALLY EXIST and PASS 100%" outcome backstop |
| Claude Code | strongly process-correct with adversarial twist | Verification Specialist with self-indictment; "assume your first-pass is wrong" disconfirmation |
| Get-Shit-Done | strongly outcome-correct | Goal-backward outcome verification; stub detection; SUMMARY.md distrust |
| Spec Kit | process-correct with specification focus | Quality = specification quality; template-shaped correctness |
| OpenSpec | outcome-leaning hybrid | Checkbox tasks + validator-clean archives; critical findings do not hard-stop archive |
| PRD-Taskmaster | process-correct upstream + outcome-correct downstream | PRD validator rubric upstream; TDD + blind-validator + USER-TEST downstream |
| Superpowers | strongly process-correct | Brainstorming/skill-running rituals; persona-bound verification rituals |

AI-SDLC's quality theory is *the only one in the analyzed corpus that makes the process-record cryptographically tamper-evident* — peer frameworks treat process-correctness as a procedural property; AI-SDLC treats it as a signable artifact.

## Interactions With Other Theories

- **Error Theory**: The architectural-tilt of the error theory directly produces the cryptographic-auditability register: if the agent's self-report cannot be trusted (because psychological failures are real), the process-record must be tamper-evident.
- **Compliance Theory**: Six-layer redundant structural enforcement is what *makes the attestation true* — the DSSE envelope records that the architecture (not the agent) executed the rules. Quality and compliance are co-extensive in the structural register.
- **Specification Theory**: The DoR gate ensures that the *input* to the quality process is well-defined; quality cannot be downstream-defined against a vague spec. The collaborative-discovery upstream phase feeds quality-attestable contracts downstream.
- **Autonomy Theory**: Autonomy promotion criteria (≥0.95 reviewer-approval, 1.0 test-pass) are *quality facts* recorded in the attestation history. The autonomy ledger is the quality-theory's longitudinal record.
- **Novelty Theory**: Deterministic-then-semantic routing is a quality-theory adaptation: deterministic gates handle the uniform-quality-detectable cases; semantic LLM judgment handles the novel cases. Quality investment is calibrated to case difficulty.
- **Externalization Theory**: The attestation envelope is the framework's signature externalization artifact — quality state lives in a signed file on disk, not in the agent's context. Quality is durable across context boundaries because it is prosthetic.
