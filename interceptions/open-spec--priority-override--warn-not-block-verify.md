# Interception: Warn-Not-Block Verify (Explicit Non-Precedence)

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Type**: priority-override
- **Target Failure Mode**: False precedence claim — the agent (or user) treats verify's CRITICAL findings as authoritative blockers on archive, when in fact the framework explicitly defers to user judgment over verify's severity assessments
- **Delivery Mechanism**: prompt-text + structural-constraint (archive does not call verify; verify only emits reports)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `docs/workflows.md`
- **Quote** (per Phase-1 framework report):
> Verify won't block archive, but it surfaces issues you might want to address first

- **File**: `src/core/templates/workflows/archive-change.ts`
- **Lines**: 36-50, 111
- **Quote**:
>    **If any artifacts are not `done`:**
>    - Display warning listing incomplete artifacts
>    - Use **AskUserQuestion tool** to confirm user wants to proceed
>    - Proceed if user confirms
>
>    **If incomplete tasks found:**
>    - Display warning showing count of incomplete tasks
>    - Use **AskUserQuestion tool** to confirm user wants to proceed
>    - Proceed if user confirms
> ...
> **Guardrails**
> ...
> - Don't block archive on warnings - just inform and confirm

- **File**: `src/core/templates/workflows/verify-change.ts`
- **Lines**: 142-145, 311-314
- **Quote**:
>    **Final Assessment**:
>    - If CRITICAL issues: "X critical issue(s) found. Fix before archiving."
>    - If only warnings: "No critical issues. Y warning(s) to consider. Ready for archive (with noted improvements)."
>    - If all clear: "All checks passed. Ready for archive."

## The Interception

### Trigger
Always-on across the verify ↔ archive interaction. Triggers when:
- Verify completes with CRITICAL findings.
- Archive is invoked on the same change.
- The agent could plausibly refuse archive based on verify's CRITICAL list.

### Redirect
The "verify findings → archive decision" pipeline is *not connected*. The agent does not (and structurally cannot) chain verify-as-blocker to archive. Instead:
1. Verify produces a report with CRITICAL/WARNING/SUGGESTION lists.
2. Archive *separately* checks artifact completeness and task completion (not verify findings).
3. Archive's incomplete-state warnings are *informational* and require only user confirmation, not user-fixes.
4. The user is the authority on whether warnings rise to the level of "must fix."

The redirect inverts a common framework convention (verify gates archive) and instead routes severity authority to the user.

### Mechanism
Two-layer delivery:
1. *Structural*: archive's flow (`archive-change.ts:28-93`) does not call verify and does not consume verify output. The CLI command `openspec archive <name>` is implemented in `src/core/archive.ts` which validates the change directly via `Validator`, not via verify-skill output.
2. *Prompt-text*:
   - `archive-change.ts:111`: explicit Guardrail `Don't block archive on warnings - just inform and confirm`.
   - `verify-change.ts:143`: even verify's "must fix" message is advisory ("Fix before archiving") — verify *recommends*, doesn't *enforce*.

The mechanism's distinctive feature: verify's CRITICAL severity is *naming*, not *enforcement*. The framework deliberately does not couple severity to gating, leaving the user as the final arbiter of "is this critical enough to delay archive?"

This is an *explicit non-precedence* — the framework declares that verify findings *do not override* user choice. Most frameworks treat severity-tagged findings as gating; OpenSpec's choice to decouple is documented and structural.

## Failure Mode Analysis

### What Goes Wrong Without This
Without the explicit non-precedence:

1. *Verify-as-block fallacy*: the agent receives verify output with CRITICAL findings, refuses to archive, and tells the user "I cannot archive until these are resolved." The user, who actually wants to archive an experimental change despite known incompleteness, is blocked. They lose the ability to use archive as a *closure* mechanism for explorations they don't intend to fully complete.

2. *Severity-driven workflow paralysis*: the agent treats CRITICAL as binding, so any false-positive CRITICAL (which the verify calibration heuristic explicitly anticipates) becomes a blocker. The verify skill becomes a friction generator rather than an information surface.

3. *Authority confusion*: the user runs verify, sees 5 CRITICAL findings, runs archive, gets blocked. The user thinks "the framework decided I can't archive." But OpenSpec's design wants the user to decide. The non-precedence rule clarifies this.

### How Common Is This Failure
LLMs trained on linting/CI workflows have strong "CRITICAL = block" priors. The framework's choice to actively counter this is calibration evidence — the natural agent behavior is to gate, and the framework explicitly deactivates gating.

### Model Specificity
Stronger in models trained on CI/CD or static-analysis output, where "if severity ≥ critical, fail the build" is a deeply-trained pattern. The non-precedence rule fights this pattern at the workflow level.

## Layering

### Layer Depth
First-order priority-override (verify findings *do not override* user choice). Meta-layered with `open-spec--thought--calibrated-severity-selection` — the calibration rule maintains verify's signal value precisely because verify is non-blocking and must rely on signal accuracy alone.

### Related Interceptions
- `open-spec--thought--calibrated-severity-selection` — the calibration rule that exists *because* verify cannot block
- `open-spec--priority-override--user-selection-authority` — same authority pattern (user > framework severity)
- `open-spec--failure-mode-countermeasure--three-dimension-verify` — the verify report structure operating within this constraint

### Guards Pattern
Guards the *fluid not rigid* design philosophy. OpenSpec's value proposition includes "actions, not phases" and "no phase gates." Verify-as-block would re-introduce phase gating; the non-precedence rule prevents this.

### Based On Assumption
- Verify findings are *informational*, not *normative*
- The user knows their context better than verify can; severity is a heuristic, not a rule
- Archive must be available even for incomplete or imperfect changes (it is closure, not validation)
- Severity coupling to enforcement creates more friction than value

## Effectiveness

### Evidence of Effectiveness
- The structural decoupling (archive does not call verify) is the strongest enforcement.
- The prompt-text Guardrail in `archive-change.ts` (`Don't block archive on warnings`) is explicit and unambiguous.
- The framework documents this in user-facing docs (`docs/workflows.md`), elevating it from prompt-rule to design principle.
- Verify's `Final Assessment` messages (`Fix before archiving` is advisory phrasing, not a blocker statement) reflect calibration.

### Potential Weaknesses
- An agent that *wants* to gate (because of strong CI training) could ignore the non-precedence rule and refuse anyway. The structural decoupling prevents framework-level enforcement, but the agent could still tell the user "I refuse" — the user has to know to push back.
- The user could choose to treat verify as blocking (informally), making the non-precedence rule moot in their workflow.
- The lack of gating means real CRITICAL findings (genuine data loss risks) can be archived past, accumulating tech debt.

### Comparable Approaches
- **Spec Kit**: `spec-kit--priority-override--constitution-supremacy.md` — opposite pattern. Spec Kit's constitution is enforcing; OpenSpec's verify is non-enforcing. The contrast captures OpenSpec's design philosophy: less rigid, user-as-authority.
- **BMAD**: HALT conditions are blocking; OpenSpec's warn-not-block is the inverse design choice.
- **Claude Code**: `claude-code--behavioral-guardrail--security-vulnerability-self-correction.md` is enforcing for security but not for code quality — a hybrid where some severities block and others don't. OpenSpec's all-non-blocking is purer.
- **GSD**: deviation rules permit overrides under specific conditions; OpenSpec's warn-not-block is a flat permit-always model.
