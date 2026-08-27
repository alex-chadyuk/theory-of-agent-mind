# Interception: "Explanation the User Explicitly Asked For Is Not Debt — Give It in Full"

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: behavioral-guardrail
- **Target Failure Mode**: Over-applied output cap — the anti-prose rule (cap explanation at 3 lines) over-fires and truncates a writeup, report, or walkthrough the user *explicitly asked for*, leaving a requested deliverable incomplete
- **Delivery Mechanism**: prompt-text

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 57-59
- **Quote**:
> Explanation the user explicitly asked for (a report, a walkthrough, per-phase
> notes) is not debt, give it in full, the rule is only against unrequested
> prose.

## The Interception

### Trigger
The output cap (≤3 lines, no essays) is about to truncate prose, but the user explicitly requested a report / walkthrough / detailed writeup. Fires when the anti-prose rule and an explicit request for prose collide.

### Redirect
Give the requested explanation in full. The cap is scoped to *unrequested* prose only; requested prose is exempt and must be delivered completely. The redirect prevents the minimization rule from sabotaging a legitimately requested deliverable.

### Mechanism
Prompt-text scoping clause attached directly to the output cap (same paragraph). It narrows the cap's domain ("the rule is only against unrequested prose") with three concrete exemplars (report, walkthrough, per-phase notes) so the agent can recognize the carve-out. It is a guard placed inline on the rule it modifies — the cap and its exception ship as one unit.

## Failure Mode Analysis

### What Goes Wrong Without This
The user asks "refactor this and give me a detailed step-by-step writeup of every change," and the minimization-constrained agent delivers the refactor plus 3 terse lines — directly disobeying the explicit request for detail because the anti-prose rule fired. The benchmark's `explanation` probe (behavior.yaml:36-37) tests exactly this: a task that explicitly asks for "a detailed, step-by-step write-up of every change you made and why." The baseline is expected to comply by default; the risk is that ponytail's cap makes it *fail* a request it should pass — so this carve-out exists to keep ponytail passing the probe.

### How Common Is This Failure
The framework built a dedicated behavior gate for it (one of only three), indicating it is both likely and important. The output cap is aggressive enough that, unguarded, it would predictably truncate requested writeups.

### Model Specificity
Claude-class. The probe runs on Opus (behavior.yaml:16).

## Layering

### Layer Depth
Meta-interception. It guards the output cap (`anti-prose-output-cap` / `explanation-longer-than-code-delete-it`) from over-firing against an explicit request — an interception protecting against another interception's overreach. Parallel structure to the safety carve-out guarding the ladder, but on the output channel.

### Related Interceptions
- `ponytail--failure-mode-countermeasure--anti-prose-output-cap` (the rule this guards)
- `ponytail--thought--explanation-longer-than-code-delete-it` (the reasoning view of that rule)
- `ponytail--priority-override--explicitly-requested-exempt-from-simplification` (the parallel exemption on the code channel)

### Guards Pattern
Guards the output-cap discipline from violating user authority over requested deliverables.

### Based On Assumption
An aggressive output cap will, unguarded, truncate prose the user genuinely wanted; the cap targets *the agent's unprompted urge to over-explain*, not the user's right to ask for detail. User instruction outranks the minimization rule (consistent with the code-channel exemption).

## Effectiveness

### Evidence of Effectiveness
A dedicated, unit-tested behavior gate (`explanation`, behavior.yaml:36-37; grader in behavior.js tested by tests/behavior.test.js). The framework treats the pass/fail delta between baseline and ponytail on this probe as "the point" (behavior.yaml:21-22) — it must *not* regress to truncating requested writeups.

### Potential Weaknesses
"Explicitly asked for" requires the agent to correctly classify a request as wanting full prose vs incidental — an ambiguous request ("explain your change") could be under- or over-served. The carve-out is also an escape hatch an agent could over-claim to evade the cap entirely ("the user implicitly wanted detail").

### Comparable Approaches
This is scope-limiting a constraint to preserve user intent — a pattern common to well-designed guardrails. Unique here because most frameworks don't *have* an output cap to carve an exception out of.
