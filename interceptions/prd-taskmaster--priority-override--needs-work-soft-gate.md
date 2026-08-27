# Interception: NEEDS_WORK as Soft Recommendation, Not Hard Block

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0
- **Type**: priority-override
- **Target Failure Mode**: Two opposite failure modes balanced against each other — (1) shipping a low-quality PRD because the agent ignored quality signals, and (2) deadlocking on quality grading when the user has reasons to proceed
- **Delivery Mechanism**: prompt-text (Step 7 grading + AI-judgment block) + structural-constraint (deterministic score and grade emission)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 149-164
- **Quote**:
> ### Step 7: Validate PRD Quality
>
> ```bash
> python3 ~/.claude/skills/prd-taskmaster/script.py validate-prd --input .taskmaster/docs/prd.md
> ```
>
> Returns JSON: `score`, `max_score`, `grade`, `checks` (13 items), `warnings`.
>
> **Grading**: EXCELLENT (91%+), GOOD (83-90%), ACCEPTABLE (75-82%), NEEDS_WORK (<75%).
>
> **AI judgment**: If warnings exist, offer user three options:
> 1. Proceed with current PRD
> 2. Auto-fix warnings
> 3. Review and fix manually
>
> If grade is NEEDS_WORK, strongly recommend fixing before proceeding.

- **File**: `prd-taskmaster/script.py`
- **Lines**: 475-483
- **Quote**:
> pct = (score / max_score * 100) if max_score > 0 else 0
> if pct >= 91:
>     grade = "EXCELLENT"
> elif pct >= 83:
>     grade = "GOOD"
> elif pct >= 75:
>     grade = "ACCEPTABLE"
> else:
>     grade = "NEEDS_WORK"

## The Interception

### Trigger
Activated at Step 7 after the validator runs. The trigger condition is `grade == "NEEDS_WORK"` (strict less-than 75% of `max_score`). Not all warnings trigger this — vague-language penalty alone may keep the PRD in ACCEPTABLE territory. The grade specifically captures "structural problems with the PRD".

### Redirect
The framework's redirect language is calibrated:
- **NEEDS_WORK**: "strongly recommend fixing before proceeding" — high-pressure recommendation, but the choice is the user's (option 1, "Proceed with current PRD", is still listed first in the AI-judgment menu).
- **ACCEPTABLE / GOOD / EXCELLENT**: warnings still presented; same three options offered.

The redirect is *not* "block until fixed". Compare with the Taskmaster-detection gate (`behavioral-guardrail--no-proceeding-without-taskmaster`), which is a hard block: "No proceeding without taskmaster detected." The NEEDS_WORK rule deliberately uses softer language.

### Mechanism
This is a *priority-override on the agent's enforcement disposition*: it tells the agent that the user's wish to proceed overrides the script's quality verdict, but only after the agent has surfaced the verdict and made a strong recommendation. The mechanism encodes a specific authority hierarchy:

> user choice (after warning) > script grade > agent's quality preference

Contrast with the Taskmaster-detection gate, where the priority is:

> script verdict > user's claim > agent's recollection

The framework distinguishes between **"things the script can verify objectively that must hold"** (Taskmaster present) and **"things the script can grade subjectively where the user has standing to override"** (PRD quality).

## Failure Mode Analysis

### What Goes Wrong Without This
**Without the soft gate**: The framework would either (a) block at NEEDS_WORK, frustrating users who have valid reasons to proceed (research spike, low-stakes feature, time pressure), or (b) silently downgrade the warnings, allowing low-quality PRDs to flow downstream without the user's informed choice.

**Without the strong recommendation**: The framework would treat NEEDS_WORK identically to ACCEPTABLE, which is wrong — the bottom 25% of the score distribution is structurally different (multiple required sections missing) from the 75-82% band (mostly complete with vague language).

### How Common Is This Failure
**False negatives** (agent skips quality check entirely): common — LLMs prefer producing artifacts to running validators.
**False positives** (agent treats quality grade as binding): less common but observed — agents that respect rules will refuse to proceed even when the user wants to. This interception is unusual in *recognising the second failure mode* and softening the rule explicitly.

### Model Specificity
General. More-helpful models (recent Claude variants) need the soft gate to avoid being over-rigid; less-helpful models (smaller / older) need the strong-recommendation language to avoid skipping the check.

## Layering

### Layer Depth
**First-order** at the immediate gate, but it is also **a meta-rule about which interceptions block and which advise**. By contrasting the NEEDS_WORK soft gate with the Taskmaster hard gate in adjacent steps, the framework implicitly teaches the agent to distinguish hard-stop interceptions (`No proceeding without...`) from soft-recommendation interceptions (`strongly recommend...`). The diction itself is the priority signal.

### Related Interceptions
- `prd-taskmaster--behavioral-guardrail--no-proceeding-without-taskmaster` — the contrasting hard-stop gate
- `prd-taskmaster--thought--vague-language-pattern-scan` — a primary contributor to dropping into NEEDS_WORK
- `prd-taskmaster--attention-director--mode-recommendation-context-mapping` — same shape (recommend, don't dictate)
- `prd-taskmaster--priority-override--script-json-as-source-of-truth` — the *foundational* priority rule that this gate operates inside

### Guards Pattern
- `review-gate` organizational pattern — quality checkpoint with user-side authority
- `automation-boundary` economic pattern — the framework draws the line between automated grading (script) and human judgment (proceed/fix)
- `cost-quality-tradeoff` economic pattern — the soft gate accepts cost-quality tradeoffs the user is willing to make

### Based On Assumption
- `prd-taskmaster--user-interaction--user-has-standing-to-override-quality-grades`
- `prd-taskmaster--llm-behavior--strong-recommendation-effective-without-block`
- `prd-taskmaster--quality-theory--75-percent-as-acceptable-threshold` — the 75/83/91 thresholds are uncalibrated and the framework knows this (Phase 1 framework report notes them as "magic numbers")

## Effectiveness

### Evidence of Effectiveness
- **Three-option menu** (proceed / auto-fix / manual fix) gives the user a structured choice rather than a yes/no, increasing information disclosure.
- **Grade hierarchy with named tiers** (EXCELLENT / GOOD / ACCEPTABLE / NEEDS_WORK) creates a discrete signal stronger than a continuous score.
- **"Strongly recommend"** is a deliberate diction choice — not "you must", not "consider". It is a calibrated severity token (a pattern catalogued in BMAD/GSD reviews as "calibrated severity").
- **The threshold (75%) is at the boundary of "passing" intuition** — most engineers reading "75%" feel it is borderline, which is what the framework wants.

### Potential Weaknesses
- **Three thresholds without empirical calibration**: 91%/83%/75% are not derived from data. A future analysis might recalibrate these but the current values are author intuition.
- **Vague-penalty cap of 5** (see `thought--vague-language-pattern-scan`) means a PRD heavy in vague language but otherwise complete cannot drop below ACCEPTABLE on vagueness alone — the soft gate may not fire when it should.
- **`passed: stories_ok or not ac_counts`** (script.py line 335) — the user-stories check passes if no stories are present at all (designed for the minimal template). This means a deliberately under-specified PRD can grade higher than a thoroughly-but-imperfectly-specified one.
- **AI-judgment block lists "Proceed with current PRD" as option 1** — the menu order may anchor the user toward proceeding regardless of the recommendation.
- **No persistence of the user's choice**: if the user proceeds with NEEDS_WORK, downstream operations (task generation, USER-TEST insertion) treat it identically to an EXCELLENT PRD — there is no graduated handling based on grade.

### Comparable Approaches
- BMAD's three-consecutive-failure circuit breaker uses graduated severity but is more aggressive at the failure end.
- OpenSpec's no-prompt-injection-defense is an *absent* interception in its security-countermeasure space; PRD-Taskmaster's NEEDS_WORK is *present but soft* — a different fail-soft posture.
- Get-Shit-Done uses hard blocks with override paths; PRD-Taskmaster uses soft recommendations without separate override mechanism (the menu options are the override).
- The pattern "strongly recommend with three-option menu" is a reasonable middle ground for grading-style verdicts where user authority should ultimately prevail.

### Note on Fail-Soft Design
This interception, paired with the autonomous-execution rules' "retry once, then log and skip" (see `failure-mode-countermeasure--retry-once-then-skip-cascade-circuit-breaker`), shows the framework's deliberate use of *fail-soft* mechanisms for graded/probabilistic failures and *hard-stop* mechanisms only for binary structural prerequisites (Taskmaster present, dependency installed). This is the framework's bimodal stance: hard about the *substrate*, soft about the *content*.
