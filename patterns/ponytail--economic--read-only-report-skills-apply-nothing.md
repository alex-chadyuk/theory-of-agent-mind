# Pattern: Read-Only Report Skills (Review/Audit/Debt Apply Nothing)

## Metadata
- **Framework**: Ponytail
- **Domain**: economic
- **Pattern Type**: automation-boundary / human-attention-allocation
- **Rigidity**: mandatory (the skills are defined as report-only)
- **Date Cataloged**: 2026-06-15

## Source Evidence

### Primary Source
- **File**: knowledge-base/frameworks/ponytail.md (skill definitions) + skills/ponytail-help/SKILL.md
- **Lines**: framework report 111-114; ponytail-help/SKILL.md 11-12
- **Quote** (framework report on ponytail-review):
> Reviews a *diff* for over-engineering only. Tagged findings ... one line each, ends with `net: -<N> lines possible.` Lists, never applies.

### Additional Occurrences
- Framework report 112 (ponytail-audit): "Same as review but whole-repo, ranked biggest-cut-first; ends with `net: -<N> lines, -<M> deps possible.`"
- Framework report 113 (ponytail-debt): builds a ledger; "Optionally persists to `PONYTAIL-DEBT.md`" — writes a report, does not delete code.
- `skills/ponytail-help/SKILL.md:11-12`: ponytail-help is "One-shot, do NOT change mode, write flag files, or persist anything."
- `README.md:159`: "`/ponytail-review` | Review the current diff for over-engineering, hands back a delete-list."
- `README.md:160`: "`/ponytail-audit` | Audit the whole repo for over-engineering, not just the diff."

## Pattern Description

Ponytail's three analytical skills — review, audit, debt — are deliberately **read-only**: they produce findings (a delete-list, a ranked cut-list, a debt ledger) but *apply nothing*. ponytail-review "Lists, never applies" (framework report 111). The actual deletion of code is left to the human, who reads the report and decides. This is a sharp automation boundary: the agent is authorized to *autonomously simplify new code* (the main ponytail mode ships lazy code without approval), but it is *not* authorized to autonomously *delete existing code* — that decision stays with the human.

Each report ends with a quantified economic summary: `net: -<N> lines possible` (review), `net: -<N> lines, -<M> deps possible` (audit). The report tells the human exactly what the cleanup would *save* (the economic upside) so they can decide whether the cut is worth it — but the human pulls the trigger.

This asymmetry is intentional: forward-direction minimization (writing less new code) is low-risk and automated; backward-direction minimization (deleting code that already runs in production) is higher-risk and gated behind human judgment.

## Underlying Theory

The belief: deleting existing code carries a different risk profile than not-writing new code. New code that isn't written never had behavior to break; existing code that gets deleted *might* have load-bearing behavior the agent can't see (a side effect, an external caller, a subtle edge case). The economic asymmetry — autonomous on new code, advisory on existing code — matches the autonomy level to the reversibility and visibility of the risk. The agent proposes the cut and quantifies the saving; the human, who can see the full system context, approves the deletion.

This also keeps human attention spent *where it matters most*. The human doesn't review every line the agent writes (that's automated under the trust gradient), but they *do* review proposed deletions, because that's where the irreversible-damage risk concentrates. The `net: -N` summary makes that review cheap by quantifying the upside up front.

## Mechanism

### Structure
- review: diff → tagged delete-list → `net: -N lines possible`.
- audit: repo → ranked cut-list → `net: -N lines, -M deps possible`.
- debt: repo → ledger of deferred shortcuts → optional `PONYTAIL-DEBT.md`.
- All three: report only, apply nothing. Human applies.

### Enforcement
- Defined as report skills (one-shot, "Lists, never applies").
- ponytail-help explicitly: "do NOT change mode, write flag files, or persist anything" (`ponytail-help/SKILL.md:11-12`).
- The `net:` summary line is a required output format.

### Variations
- debt *may* persist a ledger file (a write) — but it writes a *report artifact*, not a code change.
- These are distinct from the main ponytail mode, which *does* apply (writes lazy code) but only for *new* work.

## Cross-References

### Relies On Assumptions
- Deleting existing code is higher-risk than not-writing new code (the agent can't see all callers/side-effects).
- The human can see system context the agent cannot, so deletion approval belongs to them.
- A quantified `net: -N` summary makes the human's review cheap.

### Protected By Interceptions
- ponytail-review's "never flag the minimal check as bloat" guard (`results/...v4...md:25`) prevents the report from recommending deletion of the verification floor.

### Composes With Patterns
- `ponytail--economic--trust-gradient-automation-boundary.md` (this is the deletion-side boundary)
- `ponytail--economic--ceiling-comment-deferred-debt-ledger.md` (debt harvests the ceiling comments)
- `ponytail--economic--asymmetric-rigor-process-vs-suppression.md` (these are the only "process" elements, and even they are read-only)

### Instances Across Frameworks
- **BMAD** (`bmad--economic--three-layer-adversarial-review.md`) and **AI-SDLC** (`ai-sdlc--economic--three-parallel-reviewers-with-ci-fallback.md`) run review layers that produce findings; many SDLC reviews are advisory. Ponytail's distinctive move is the *direction* asymmetry — autonomous when *adding less* (new code), strictly advisory when *removing* (existing code) — and the quantified `net: -N` upside in every report so the human's deletion decision is cheap to make.

### Theory Linkage
Serves the automation-boundary half of the suppression theory: Ponytail will autonomously suppress *future* output but defers *destruction* of existing output to human judgment. The economic logic is reversibility-matched autonomy — automate the cheap-to-undo direction (don't write), gate the expensive-to-undo direction (delete), and quantify the saving so the gated decision is informed and fast.

## Economic Attributes
- **Cost Tier**: low — the skills produce one-line-per-finding reports; the expensive action (deletion) is human-gated.
- **When to Skip**: Run review/audit/debt on demand when a cleanup is being considered; skip them when no cleanup is in scope. They are pull, not push.
- **Tradeoff**: Trades the speed of autonomous deletion for the safety of human-gated deletion, accepting that the human must spend attention to approve cuts. Gains: irreversible-damage risk stays behind human judgment; the `net: -N` summary keeps that judgment cheap. Sacrifices: the agent cannot auto-clean a bloated repo end-to-end — by design, because the framework treats deleting running code as a higher-risk action than declining to write new code.
