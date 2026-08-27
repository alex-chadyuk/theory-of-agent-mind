# Pattern: Non-Blocking Verify Investment (Information, Not Gate)

## Metadata
- **Framework**: OpenSpec
- **Domain**: economic
- **Pattern Type**: cost-quality-tradeoff
- **Rigidity**: emergent
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: docs/workflows.md
- **Lines**: 274-278
- **Quote**:
> | Coherence | Design decisions reflected in code, patterns consistent |
>
> Verify won't block archive, but it surfaces issues you might want to address first.

### Additional Occurrences
- **`OpenSpec/src/core/templates/workflows/verify-change.ts`** (340 lines, 8 enumerated steps producing a 3-dimension Completeness/Correctness/Coherence scorecard with CRITICAL/WARNING/SUGGESTION priorities). The skill itself is the longest verification artifact in the framework but is **not in the `core` profile** (`src/core/profiles.ts:14`).
- **`OpenSpec/src/core/templates/workflows/archive-change.ts:108-115`**: archive guardrails include "Don't block archive on warnings - just inform and confirm." Even when verify is run and produces CRITICAL findings, archive proceeds with confirmation.
- **`OpenSpec/src/core/profiles.ts:14`**: `CORE_WORKFLOWS = ['propose', 'explore', 'apply', 'sync', 'archive']` — verify is **not** in the core set; it's in `ALL_WORKFLOWS` (line 19) only.
- **README.md, lines 96-99**: "If you want the expanded workflow (`/opsx:new`, `/opsx:continue`, `/opsx:ff`, `/opsx:verify`, `/opsx:bulk-archive`, `/opsx:onboard`), select it with `openspec config profile`" — verify is opt-in even within the framework's own profile selector.
- **`verify-change.ts:147-153`**: heuristic constraints include "When uncertain, prefer SUGGESTION over WARNING, WARNING over CRITICAL" — the skill is calibrated to *minimize false positives*, not maximize blockages.

## Pattern Description

OpenSpec invests heavily in producing verify content but invests **zero** in enforcing it. The verify-change skill is the framework's longest workflow template (340 lines), enumerates an 8-step process across three dimensions (Completeness/Correctness/Coherence), and asks the agent to do sophisticated multi-file reasoning (keyword search per requirement, divergence detection, design adherence). Yet:

1. **It's not in the default profile.** A new user running `openspec init` does not get verify installed. They must explicitly switch to the `custom` profile and add it.
2. **Even when run, it cannot block archive.** Archive guardrails are explicit: "Don't block archive on warnings - just inform and confirm" (`archive-change.ts:111`).
3. **It is calibrated toward fewer findings, not more.** "Prefer SUGGESTION over WARNING, WARNING over CRITICAL" — the framework actively dampens the gate's voice.

This creates an asymmetric cost/quality position: the **production cost** of verify is high (long skill + sophisticated reasoning + per-call context injection + 2-3 CLI calls + 50KB context), but the **enforcement cost** is zero — the user can completely ignore the report. Verify is information, not a gate.

## Underlying Theory

OpenSpec's "fluid not rigid" philosophy (`README.md:29-33`) is operationalized at the *enforcement* layer, not the *production* layer. The framework believes:

1. **Hard quality gates produce false-positive paralysis.** A CRITICAL-blocks-archive policy would force the user to remediate findings the framework cannot fully verify (verify uses keyword search and "reasonable inference," not test execution). Calibrated dampening + confirm-to-proceed lets the user differentiate "real issue" from "agent uncertainty."
2. **The reader's judgment beats the verifier's certainty.** Verify produces structured information (scorecard table, ranked findings, file:line references with actionable recommendations) and trusts the human to triage. This mirrors Spec Kit's "soft gates" but goes further — Spec Kit's `/speckit.implement` at least *asks* before proceeding past incomplete checklists; OpenSpec's verify doesn't even sit in the archive flow unless the user runs it.
3. **Verification is an option, not a default.** Putting verify in the expanded profile (not core) signals: "rigorous spec/code/design cross-checking is a power-user feature, not the baseline experience." The default `propose → apply → archive` flow has zero spec-vs-code reconciliation step.

The framework treats verify like a linter the user runs when they want feedback, not like a CI gate.

## Mechanism

### Structure
- **Production**: 8-step skill produces a structured report with three dimensions × three priority levels = 9 finding categories, each with mandatory actionable recommendation
- **Consumption**: human reads report; framework enforces nothing
- **Cost flow**: agent spends tokens producing detailed findings; user spends attention triaging; user decides whether to act on findings before invoking archive

### Enforcement
The pattern is enforced *in absentia*:
- No script wraps `openspec archive` to require a passing verify report
- No marker file is checked
- No git hook integration is shipped
- Archive's own warnings (incomplete artifacts, incomplete tasks) follow the same warn-confirm-proceed pattern (`archive-change.ts:36-50`)

### Variations
- **Bulk-archive**: also produces a status table with conflict detection, but again proceeds on user confirmation. The verification-as-information model is consistent across the framework.
- **Validator** (`src/core/validation/validator.ts`): the **structural** validator IS blocking — invalid markdown grammar fails archive at the CLI layer. This is the only hard gate. Behavioral verification (verify-change) is non-blocking; *format* verification (validator) is blocking.

## Cross-References

### Relies On Assumptions
- That the user will read the verify report rather than rubber-stamping past it
- That the cost of false-positive blocking exceeds the cost of letting flawed code through
- That structural validation (Zod + markdown grammar) catches the failure modes that *can* be deterministically caught, leaving verify to handle only the probabilistic ones

### Protected By Interceptions
- "Prefer SUGGESTION over WARNING, WARNING over CRITICAL" (verify-change.ts:152) — calibration interception that biases the verifier toward humility
- "Every issue must have a specific recommendation with file/line references" (verify-change.ts:153) — actionability interception that ensures findings are useful even when not blocking

### Composes With Patterns
- `open-spec--economic--profile-tunable-workflow-set` (verify is in the expanded profile only — opt-in to opt-in)
- `open-spec--economic--warn-not-block-archive-gates` (archive gates use the same warn-confirm-proceed pattern; verify is non-blocking by aesthetic consistency with the rest of the archive path)

### Instances Across Frameworks
- **Spec Kit** (`spec-kit--economic--soft-checklist-gates`): same family — checklist completeness check stops, asks "proceed anyway?", and lets the user override. OpenSpec goes further: there's no "stop and ask" at all in the verify→archive transition; the user has to *choose* to run verify.
- **BMAD** (`bmad--economic--checkpoint-distribution-asymmetry`): hard HALTs are reserved for planning checkpoints; implementation has only exception-triggered HALTs. BMAD makes verification a planning-phase concern; OpenSpec makes it a post-implementation, human-driven concern.
- **Claude Code**: security-monitor agent is non-bypassable in autonomous contexts — opposite end of the spectrum. OpenSpec has zero non-bypassable verification.
- **Superpowers/GSD**: TDD enforcement and red-green-refactor gating create hard gates around correctness. OpenSpec's verify is the soft-gate analog of TDD — a multi-dimension audit produced as report rather than enforced as test.

### Theory Linkage
Operationalizes the `fluid not rigid` slogan from `quality-theory`. OpenSpec's quality theory is **outcome-suggested, human-decided** rather than process-enforced. The framework provides the information needed for a quality decision but never makes the decision itself.

## Economic Attributes
- **Cost Tier**: high to produce (longest workflow template, multi-file reasoning, codebase grep), zero to enforce (no blocking)
- **When to Skip**: Default — verify is not in the `core` profile and is not invoked by `propose → apply → archive`. Skipping costs nothing structural; it only loses the report. Power-users on the `custom` profile can skip individual verify runs by simply not invoking the skill.
- **Tradeoff**: Gains "fluid" UX (no phase-gate friction; user can ship without remediation), low false-positive cost (calibrated dampening means the report rarely cries wolf), and informed-decision capability (CRITICAL/WARNING/SUGGESTION priority + actionable recommendations). Sacrifices guaranteed quality floor (a user who never runs verify, or who runs it and ignores all CRITICAL findings, gets no quality benefit), and creates an attention-asymmetry where the *agent* spent tokens producing findings and the *user* spent zero attention reading them. The framework explicitly accepts this asymmetry as a property of the philosophy, not a bug.
