# Pattern: DoR Stage A / Stage B — Deterministic-First Cost Staircase

## Metadata
- **Framework**: AI-SDLC
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-11

## Source Evidence

### Primary Source
- **File**: `spec/rfcs/RFC-0011-definition-of-ready-gate.md`
- **Lines**: 196-223
- **Quote**:
> ### 4.4 Deterministic-first evaluation order
>
> Each gate is implemented in **two stages**, run in series:
>
> - **Stage A — Deterministic checks (run first, no LLM):** regex / pattern matching, link and file-path validation (HEAD requests, `gh api`), structural validation (presence of required sections, AC count bounds), reference resolution.
> - **Stage B — LLM checks (run only if Stage A passes):** semantic evaluation of testability, scope, done-state describability. The agent is given a fixed schema and asked one binary yes/no per gate — not free-form judgment.
>
> [per-gate breakdown table]
>
> **Stage A is always run**, never skipped, never gated behind a flag. **Stage B runs only when Stage A passes** — failing Stage A short-circuits the verdict to `needs-clarification` with deterministic findings (no LLM call).
>
> Effect on cost, latency, and consistency:
>
> - **Issues that fail Stage A** (~40-60% of unready issues based on industry rubric data) never reach the LLM. Verdict in <100ms, $0 incremental cost, fully reproducible.
> - **Issues that pass Stage A and Stage B clean** complete in ~30s end-to-end with one cached LLM call (~$0.001-0.005).
> - **Issues that fail at Stage B** complete in ~30s with the LLM-generated clarification questions.
>
> This is the **deterministic-first principle**: cheap, repeatable, unambiguous checks first; LLM only for what genuinely requires semantic understanding.

### Additional Occurrences

**`pipeline-cli/src/dor/composite.ts` lines 1-22** — `evaluateIssueE2E()` runs Stage A first, then Stage B *only if a spawner was provided*. The aggregation rule explicitly preserves Stage A's authority for blocking failures: "Stage A wins for definitive blocks (`fail` + `severity: 'block'` + high confidence) — the LLM doesn't get to override hard structural failures."

**Per-gate table at RFC-0011 §4.4 lines 203-213**:
- Gates 1 (AC testable), 4 (scope bounded), 6 (done-state) — fully Stage B (regex would fail)
- Gates 3 (refs resolve), 5 (surface named), 7 (no invisible deps) — hybrid (Stage A does what it can, Stage B does the rest)
- Gate 2 (no markers) — fully Stage A (regex is the right tool)

**`agents/refinement-reviewer.md` lines 26-31** — "Stage A (the deterministic regex / link / structure checker) ran first and handed you the gates it could not decide alone. Your output composes with Stage A to produce the final `RefinementVerdict`."

## Pattern Description

AI-SDLC's DoR gate is split into two stages with explicit cost asymmetry: Stage A is deterministic and runs always; Stage B is LLM-mediated and runs only if Stage A passes (and only on the gates Stage A could not decide). Stage A's verdict is *authoritative* on the gates it owns — the LLM cannot override a structural Stage A block. This creates a cost staircase:

- **Issue fails Stage A** (markers in body, broken link, missing AC): <100ms, $0, reject.
- **Issue passes Stage A, has no LLM-decidable gates**: <100ms, $0, admit.
- **Issue passes Stage A, has LLM-decidable gates, passes Stage B**: ~30s, ~$0.001-0.005, admit.
- **Issue passes Stage A, has LLM-decidable gates, fails Stage B**: ~30s, ~$0.001-0.005, reject with LLM-generated clarification questions.

The 40-60% of unready issues that fail at Stage A never invoke the LLM at all. The framework's explicit calculation is that regex on `TBD`/`FIXME`/`???`/"not sure" tokens is the cheapest possible defect detector, and the LLM should be spent only on judgment that regex cannot reach.

## Underlying Theory

The framework treats LLM invocation as the *most expensive* unit of admission work, deliberately constrained by structural cheaper checks. The implicit cost ranking from cheapest to most expensive:

1. Regex pattern match (microseconds, $0)
2. File/issue existence check via `gh api` (~hundreds of ms, $0)
3. Structural validation — AC count, section presence (~ms, $0)
4. LLM semantic evaluation against fixed schema (~30s, ~$0.001-0.005)

The framework's claim: "Every gate that *can* be deterministic *is* deterministic. Stage B exists for the gates where regex would either let too much through or false-positive on too much." This is the rejection of a competing design (run the LLM on every gate and let it decide) on cost grounds — the LLM is invited only where its semantic capability is strictly necessary.

The cost being spent: ~30s + $0.001-0.005 per admission that reaches Stage B (most of them). The cost being saved: ~30s + LLM cost on every issue that fails at the regex/structural layer (40-60% of unready issues). The risk being taken: Stage A's regex may flag-as-issue something a human would shrug at — but Stage A's findings are *deterministic and reproducible*, so the failure mode is "well-defined false positive that the operator can address," not "LLM mood."

## Mechanism

### Structure
1. Caller invokes `evaluateIssueE2E(input, opts)`
2. Stage A: `evaluateIssue()` runs Stage A gates (regex, structural, link-resolve)
3. If `opts.stageB` is undefined → return Stage A verdict as-is
4. If Stage A produced any `block` failures with high confidence → those are authoritative; the LLM doesn't get to override
5. Otherwise: `pickStageBGates()` returns the gate set Stage B should evaluate
6. `evaluateStageB()` spawns the refinement-reviewer subagent with the gate set
7. `mergeVerdicts()` composes per-gate verdicts: Stage B wins for STAGE_B_OWNED_GATES; Stage A wins for definitive blocks

### Enforcement
- `composite.ts` makes the merge rule explicit in code: `chooseWinner(aGate, bGate)` defers to A on hard blocks
- `evaluationMode: enforce` in dor-config.yaml refuses dispatch on `needs-clarification`
- The refinement-reviewer agent's system prompt only scores the gates Stage A couldn't decide — it is *not* asked to re-evaluate Stage A's regex findings

### Variations
- **Skip Stage B entirely** (tests, calibration shadow mode) — `composite.ts` returns Stage A verdict directly when no spawner provided
- **Per-gate severity demotion** (RFC §4.3) — operator can demote a specific gate to `warn` based on observed false-positive rate, reducing cost for that gate's reject decisions
- **Hybrid gates 3/5/7** — Stage A does what it can (link-resolves, regex), Stage B fills in the semantic gap ("Are bare references unambiguous in context?")

## Cross-References

### Relies On Assumptions
- Regex on a fixed marker list (TBD/FIXME/???) catches a meaningful fraction of unready issues
- Link/issue existence checks via `gh api` are cheap relative to LLM calls
- The set of gates that fundamentally require semantic judgment is small (3 of 7 are Stage B-only)
- LLMs evaluating against a fixed schema with binary yes/no per gate are reliable (vs. free-form judgment)

### Protected By Interceptions
- Stage A's regex list is itself a structural defense against vague issues
- The "Stage A wins for blocks" rule prevents the LLM from sycophantically green-lighting a regex-detected defect
- Schema-validation of Stage B output prevents prose-instead-of-JSON return paths

### Composes With Patterns
- `ai-sdlc--economic--frontloaded-decisions-as-central-thesis` (the cost staircase is the implementation of that thesis)
- `ai-sdlc--economic--dor-auto-pass-diminishing-returns` (the next staircase step: skip Stage A too when the rule says so)

### Instances Across Frameworks
- **PRD-Taskmaster**: tool-routing-by-determinism is the same shape applied to all operations (deterministic Python script vs. judgment AI). PRD-Taskmaster generalises the staircase across the whole framework; AI-SDLC applies it specifically to the admission gate.
- **OpenSpec**: CLI JSON contract as deterministic substrate — same instinct, different application.
- **BMAD**: less explicit cost-staircase; BMAD's gates are uniformly LLM-mediated.

### Theory Linkage
This pattern is the structural complement to **frontloaded-decisions-as-central-thesis** under AI-SDLC's quality-theory. The framework's quality definition is "deterministic execution of a well-framed contract" (VISION §4) — Stage A is what makes admission itself deterministic where it can be, which gives the operator a reproducible "why was my issue rejected" answer that no LLM-only gate could provide.

## Economic Attributes
- **Cost Tier**: low (Stage A) → medium (Stage A + Stage B) — the staircase is the cost-tier mechanism itself
- **When to Skip**: Stage B can be skipped (no spawner) for tests, calibration shadow mode, or when the caller wants only deterministic checks. Stage A is never skipped — it is the cheap floor.
- **Tradeoff**: Gained — 40-60% of admission rejects cost $0 instead of $0.005; reproducible verdicts; the LLM is reserved for gates that genuinely need it. Sacrificed — issues that *would* pass under more lenient LLM-only judgment but trip the regex (e.g., a legitimate use of "TBD" in a code example inside the issue body) will be flagged. The framework accepts this because Stage A's false-positives are easy for the operator to address (the regex finding is explicit) while LLM-only false-positives are harder (the LLM's reasoning may not be inspectable).
