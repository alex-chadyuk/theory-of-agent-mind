# Interception: Review-Style Redirect — Verbose Hedge to Terse Tagged Finding

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: thought
- **Target Failure Mode**: Hedged, padded review output — when reviewing for over-engineering, the agent writes polite, qualified, question-shaped findings ("have you considered whether…?") that bury the actionable cut in deference and uncertainty
- **Delivery Mechanism**: prompt-text (template-design via negative example)

## Source Evidence

- **File**: skills/ponytail-review/SKILL.md
- **Lines**: 31-42
- **Quote**:
> ❌ "This EmailValidator class might be more complex than necessary, have you
> considered whether all these validation rules are needed at this stage?"
>
> ✅ `L12-38: stdlib: 27-line validator class. "@" in email, 1 line, real validation is the confirmation mail.`

## The Interception

### Trigger
The `ponytail-review` / `ponytail-audit` skill is invoked and the agent begins composing a finding. The interception fires against the agent's default reviewer register: tentative, hedged, question-framed, conversationally padded.

### Redirect
Replace the hedge with a fixed terse schema: `L<line>: <tag> <what>. <replacement>.` where `<tag>` ∈ {delete, stdlib, native, yagni, shrink}. One line per finding; name the exact replacement; end with `net: -<N> lines possible.` The redirect is taught by a paired ❌/✅ contrast rather than by description.

### Mechanism
Template-design through negative example. The ❌ line is a *teaching artifact* — the framework displays the exact failure register it wants suppressed, then shows the ✅ transformation. This is interception-by-contrast: the model pattern-matches its own draft against the ❌ exemplar and rewrites toward ✅. Reinforced by the tag taxonomy (review SKILL.md:23-27), which forces every finding into a decided category (no "might be").

## Failure Mode Analysis

### What Goes Wrong Without This
The reviewer produces a wall of softened suggestions: "you might want to consider", "it could be argued that", "depending on your needs". The user cannot act, the actual line count to cut is never stated, and the review reads as a discussion rather than a cut-list. The hedge also re-imports the prose-bloat the main skill suppresses, now in the review channel.

### How Common Is This Failure
Treated as the default reviewer behavior — strong enough that the framework spends its scarce skill-file space showing the exact ❌ to avoid. The hedge is the LLM-reviewer baseline (politeness, calibration, deference to the author).

### Model Specificity
Claude-class. Strong instruction-followers can adopt the terse register on command; the negative example is a Claude-tuned correction.

## Layering

### Layer Depth
First-order on the review output channel. Parallels the main skill's anti-prose output cap (SKILL.md:53-59) — both intercept verbosity, one in the build channel, one in the review channel.

### Related Interceptions
- `ponytail--thought--explanation-longer-than-code-delete-it` (the build-channel sibling)
- `ponytail--behavioral-guardrail--review-never-flag-minimal-check-as-bloat` (the carve-out guarding the review from over-firing)
- `ponytail--attention-director--ponytail-debt-grep-forces-consultation` (the audit variant)

### Guards Pattern
Guards the tagged-finding report pattern (review/audit produce a cut-list, not a conversation).

### Based On Assumption
LLM reviewers default to hedged deference, which destroys actionability; showing the failure register explicitly is more effective than describing the desired one. A decided tag forces the model out of "might be" into "is."

## Effectiveness

### Evidence of Effectiveness
The v4-hardening "Reviewability" axis (results/2026-06-12-v4-hardening-vs-caveman.md:90-92) shows ponytail simplifications are surfaced as marked, legible findings. The format's `net: -<N> lines possible` (review SKILL.md:46) is the single metric the report must produce — a concreteness forcing-function. No isolated before/after metric exists for the review register itself.

### Potential Weaknesses
An agent can produce a terse-looking finding that is still wrong or speculative — terseness is enforced, correctness of the cut is not. The ❌ exemplar teaches register, not judgment; a confident-but-mistaken `stdlib:` claim passes the format check. The carve-out (never flag the minimal check) is the only guard against terse-but-harmful findings.

### Comparable Approaches
AI-SDLC's reviewer uses structured JSON verdicts and a `signal-over-noise` golden rule for similar terseness goals, but via schema enforcement rather than a displayed bad-example. Ponytail's negative-example teaching is distinctive.
