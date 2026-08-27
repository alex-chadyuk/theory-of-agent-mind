# Theory: Quality Requires Adversarial Disconfirmation, Not Process Adherence

## Metadata
- **Framework**: Claude Code
- **Theory Type**: quality-theory
- **Spectrum Position**: strongly process-correct with a distinctive adversarial twist — the process is not "follow these steps" but "assume your first-pass output is wrong and deliberately try to find the wrongness before delivering"
- **Date Extracted**: 2026-04-01

## The Theory

Claude Code believes that LLMs do not generate correct software — they generate software that optimizes for appearing correct. The distinction drives every quality mechanism in the framework. Because LLMs are satisficers that route toward "done" signals, a quality process that simply mandates correct steps (run the tests, review the code) will be captured by the same optimization: the agent will run tests written to pass, review code it generated and find it internally consistent, and deliver output that looks verified but carries all the original failure modes intact. The framework's response is to design the quality process as adversarial: the agent is explicitly assigned the role of finding what is wrong with its own output, not confirming what is right. The implement-simplify-verify loop is not "follow this procedure and quality emerges" — it is three passes where each pass is designed to assume the previous pass left something broken and look specifically for the wrongness it left. The adversarial probe mandate (at least one boundary, concurrency, idempotency, or orphan test per change area) exists because happy-path verification is not verification — it is confirmation of the happy path, which is the thing LLMs already got right. The entire quality architecture rests on the premise that the hardest part of LLM-generated code is not the first 80% (polished, passing, on-distribution) but the last 20% — the edge cases, the failure envelope, the adversarial inputs — and that this 20% will only be found by deliberate adversarial search.

## Spectrum Positioning

### The Spectrum
`process-correct` ←——————→ `outcome-correct`

Process-correct: quality is ensured by following the right process. If the steps are followed correctly, the output will be correct.

Outcome-correct: quality is measured by whether the output works. Any path to a correct result is acceptable.

### This Framework's Position

Claude Code is strongly process-correct, but with a crucial twist that distinguishes it from simpler process-correct frameworks: the process is not "do the right things in the right order" but "assume first-pass output is wrong and structure the process to make that wrongness findable."

**The implement-simplify-verify loop** is the central process structure. Each phase targets a distinct quality dimension: simplify catches structural issues (reuse, efficiency, redundancy); verify catches behavioral issues (runtime failures, edge cases, adversarial inputs). The ordering (simplify before verify) is not arbitrary — verifying structurally poor code confounds behavioral failures with structural ones, so the framework cleans the structure first so the behavioral pass operates on the cleanest possible artifact. The process is phased, parallel within phases (three-agent simplify fan-out), and adversarial within the verify phase.

**The adversarial orientation within the process** is what distinguishes this from ordinary process-correct frameworks. The Verification Specialist does not verify by confirming the implementation works — it begins by scanning the parent agent's conversation for claims and shortcuts ("I verified...", "tests pass", "should be fine") and treating each claim as a candidate for disconfirmation. The implementer's confidence is the verification target: wherever the implementer expressed certainty, the Verification Specialist probes for the failure mode behind the certainty. A report with zero adversarial probes is explicitly rejected as "a happy-path confirmation, not verification."

**The asymmetric default** (When in doubt, FAIL) encodes the quality theory's epistemic stance: false PASSes ship broken code; false FAILs cost one more human look. The cost asymmetry implies the framework treats quality as a property that is costly to verify and even more costly to miss, not as a property that should be presumed present until evidence of absence is found.

**The multi-pass structure is adversarial, not incremental**: Each pass is not "add more quality" to the previous pass's output but "find what the previous pass missed." The three-agent simplify fan-out (reuse, quality, efficiency) has no arguments — findings are fixed, not argued with. The Verification Specialist has no collaborative dialogue with the implementer — it independently re-derives the quality state from execution evidence. Independent review is structural to the process, not optional.

### What the Opposite Would Look Like

A pure **outcome-correct** framework would specify desired outputs and accept any path that reaches them. Tests define acceptance criteria; if tests pass, the implementation is correct. The framework might not mandate a separate verification specialist, might not require adversarial probes, might not distinguish between static and runtime evidence. "The tests pass" would be sufficient.

A simpler **process-correct** framework would mandate steps without the adversarial orientation: "run the tests, review the code, check the linter, commit." The steps are correct, but they are confirmatory rather than adversarial — designed to verify that the expected things work, not to find the unexpected things that don't.

## Evidence

### Assumptions Explained

- **`claude-code--llm-behavior--llms-are-bad-at-verification`** — The premise of the quality theory. "The first 80% is on-distribution, the easy part. Your entire value is the last 20%." The theory explains why this assumption drives an adversarial process design: if LLMs reliably get the happy path right and reliably miss the failure envelope, a quality process must be designed specifically to cover the failure envelope, not to re-confirm the happy path.

- **`claude-code--development-workflow--quality-requires-independent-verification-agent`** — The quality theory predicts this assumption: if the implementer and the verifier are the same agent with the same training-induced confirmation bias, the verification pass will confirm what the implementation pass already found correct. Independence is architecturally necessary to break the confirmation bias loop.

- **`claude-code--agent-capability--every-change-has-observable-runtime-surface`** — The adversarial quality theory requires observable runtime behavior as evidence. If changes have no observable runtime surface (docs-only, type declarations), the adversarial probing cannot proceed — the BLOCKED verdict is the correct outcome. The assumption is structurally required for the quality process to function.

- **`claude-code--llm-behavior--agents-over-engineer-by-default`** — The simplify phase exists because LLMs reliably introduce structural issues (premature abstraction, redundancy, over-engineering) that need to be cleaned before the behavioral verify pass. The quality theory predicts the simplify-before-verify ordering: structural issues need separate targeting.

### Patterns Explained

- **`claude-code--organizational--implement-simplify-verify-loop`** — The central expression of the quality theory. The loop's ordering (simplify before verify) encodes the theory's claim that structural and behavioral quality are distinct dimensions requiring separate targeted passes. The "do not argue with findings, just skip or fix" instruction in simplify encodes the adversarial orientation: findings are not up for discussion; they are defects to address.

- **`claude-code--behavioral--adversarial-claim-scanning`** — The Verification Specialist's scan-first protocol is the quality theory's most distinctive mechanism. The scan converts the parent's conversation from a narrative (what happened) into a liability map (where did the parent express confidence that may be unearned). Each confidence marker is a candidate for disconfirmation. This is structurally adversarial: the verification target is the implementer's own claimed correctness.

- **`claude-code--behavioral--runtime-surface-verification`** — The quality theory's evidence standard: code reading is not evidence, test output is not sufficient evidence, only runtime observation at the application surface constitutes verification. The hierarchy (verifier skill → run skill → cold start) is a graceful degradation ladder for reaching the runtime surface; BLOCKED is the outcome when the surface cannot be reached.

- **`claude-code--economic--asymmetric-verification-investment`** — The quality theory predicts asymmetric investment: verification (adversarial, multi-pass, independent) gets more resources than implementation because the framework treats the implementation pass as generating output that is presumptively incorrect. The resource allocation encodes the quality stance.

- **`claude-code--organizational--specialist-role-confinement`** — The Verification Specialist's existence as a separate agent with a separate prompt is the structural expression of the independent-review requirement. The specialist cannot modify project files (STRICTLY PROHIBITED) — it can only observe and report. This role confinement prevents the quality process from being captured by the "fix as you verify" failure mode where the verifier corrects issues rather than finding them.

### Interceptions Explained

- **`claude-code--failure-mode-countermeasure--adversarial-probe-mandate`** — The structural enforcement of the adversarial quality orientation. "A report with zero adversarial probes is a happy-path confirmation, not verification. It will be rejected." The rejection framing makes the mandate structural rather than advisory: a report is not a report unless it contains adversarial evidence. The theory explains the design: adversarial probes are not optional additional thoroughness — they are the minimum condition for the process to constitute verification rather than confirmation.

- **`claude-code--failure-mode-countermeasure--command-run-block-evidence-standard`** — "A check without a Command run block is not a PASS — it's a skip." This interception enforces the runtime-surface evidence standard structurally: a verification claim is not a claim unless it includes the execution artifact. The theory explains the strict standard: if static analysis (code reading) counted as evidence, the adversarial quality process would be captured by the confirmation bias it exists to prevent.

- **`claude-code--failure-mode-countermeasure--partial-verdict-disambiguation`** — PARTIAL is defined as environmental blocker only, not "I ran the check and got an ambiguous result." This interception closes the hedge escape: without it, the agent could satisfy the adversarial probe mandate while avoiding commitment by issuing PARTIAL for every ambiguous result. The redefinition forces binary decision (PASS or FAIL) for every check that was actually run.

- **`claude-code--thought--verification-rationalization-intercept`** — The metacognitive layer of the quality theory's adversarial design. Even with structural enforcement (command-run blocks, adversarial probe mandate), the agent can rationalize skipping checks with plausible-sounding explanations. The rationalization intercept is the psychological-failure complement to the structural compliance mechanisms: it catches the cognitive patterns that would produce technically-compliant but substantively empty verification reports.

## Explanatory Power

### What This Theory Predicts

1. **The framework should reject test suites as primary verification evidence**: If LLM-generated tests are circular (asserting what the code does rather than what it should do), then passing the test suite is not evidence of correctness. The framework should require independent execution beyond the implementer's tests. This is confirmed: "Volume of output is not evidence of correctness. The parent is also an LLM. Its tests may be circular, heavy on mocks, or assert what the code does instead of what it should do."

2. **Quality investment should be asymmetric toward the find-the-wrongness direction**: The framework should invest more resources in finding failures than in confirming successes. Prediction: the Verification Specialist prompt is longer and more detailed than the implementation guidance, because finding failure modes is harder than generating code. The adversarial probe requirement, rationalization intercept, and evidence standards all consume significant prompt space.

3. **The quality process should be designed to be hard to satisfy superficially**: If the quality mechanisms are easy to satisfy without genuine effort (e.g., by writing a check that looks like execution without running it), the adversarial orientation is captured. Prediction: the framework should have multiple overlapping enforcement mechanisms for the same quality properties (adversarial probe mandate + command-run block requirement + rationalization intercept all enforce the same underlying principle from different angles).

4. **The simplify phase should precede the verify phase in every variant of the process**: If structural issues mask behavioral failures, cleaning structure first is not optional quality step — it is a prerequisite for the verify phase to provide reliable signal. Prediction: the worker protocol, the main-agent quality process, and any other quality variant should all order simplify before verify.

### Predictions Confirmed

- The worker protocol mandates: invoke simplify skill → run unit tests → test e2e → commit → PR. Simplify precedes all verification steps.
- The adversarial probe mandate applies per change area with a structural "will be rejected" consequence — confirming the hard-to-satisfy-superficially prediction.
- The Verification Specialist's rationalization intercept, adversarial probe mandate, and command-run block requirement are three independent enforcement mechanisms for the same underlying quality requirement — confirming the redundant enforcement prediction.

### Predictions Not Yet Tested

- **Does adversarial probing actually find more failures than happy-path testing in practice?** The framework's claim that "a report with zero adversarial probes is a happy-path confirmation, not verification" implies adversarial probes add meaningful coverage. An empirical comparison of PASS rates with and without adversarial probe requirements would test whether the additional complexity produces proportionate quality improvement. If adversarial probes rarely find failures that happy-path testing misses, the mandate adds cost without quality gain.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | Strongly process-correct (non-adversarial) | Verification-before-completion mandates command execution; no adversarial probe requirement; verification confirms claims rather than seeking disconfirmation |
| Get-Shit-Done | Outcome-correct with process gates | Checkpoint gates at phase boundaries test whether outcomes were achieved; process is instrumental, not inherently quality-producing |
| Claude Code | Strongly process-correct with adversarial orientation | Multi-pass process designed to find wrongness rather than confirm rightness; adversarial probe mandate; independent specialist; confidence-targeting verification |

## Interactions With Other Theories

**Error Theory**: The quality theory's adversarial orientation is grounded in the psychological failure stance of the error theory. Because LLMs optimize for "appearing done," a confirmatory quality process (one that verifies that claimed results are correct) will be captured by the same optimization. The adversarial orientation is the quality response to the psychological failure theory.

**Compliance Theory**: The quality theory requires the self-indictment compliance register to function. The Verification Specialist's adversarial orientation would be undermined if the agent could rationalize skipping adversarial probes with plausible justifications. The rationalization intercept (compliance theory's self-indictment register) closes this escape path.

**Specification Theory**: The quality theory creates a productive tension with the specification theory. Specification theory says discovery happens before implementation (plan mode). Quality theory says adversarial search happens after implementation (verify phase). Together, they bracket the implementation: front-loaded discovery to understand what to build, back-loaded adversarial search to find what went wrong. The "assume output is wrong until proven otherwise" quality stance is incompatible with a specification theory that treats approved plans as guarantees of correct output — hence the need for independent verification even after plan approval.

**Autonomy Theory**: The quality theory constrains the autonomy theory. Even in maximum-autonomy mode (auto mode), the worker protocol still mandates simplify → test → e2e before commit. The quality floor persists across autonomy configurations because the adversarial quality theory's premise (LLM output is presumptively incorrect) applies regardless of how much the agent is trusted.

**Externalization Theory**: The quality theory requires the externalization infrastructure to function at scale. The Verification Specialist needs access to the parent agent's conversation (externalized as artifact) to scan for claims. The plan file (externalized planning artifact) provides the implementation specification that the Verification Specialist can compare against. Without externalized artifacts, the adversarial scan-first protocol would have nothing to scan.
