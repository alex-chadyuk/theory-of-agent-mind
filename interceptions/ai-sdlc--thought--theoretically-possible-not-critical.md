# Interception: "Theoretically Possible" Is Not Critical

## Metadata
- **Framework**: AI-SDLC (plugin v0.8.1)
- **Type**: thought
- **Target Failure Mode**: Severity inflation — a reviewer agent flags speculative or abstract concerns as critical/major without being able to describe a concrete failure scenario, producing high-noise verdicts that block PRs and erode operator trust
- **Delivery Mechanism**: prompt-text (review-principles.md "Severity Honesty" + code-reviewer.md + review-policy.md severity table)
- **Date Cataloged**: 2026-05-11

## Source Evidence

- **File**: .ai-sdlc/review-principles.md
- **Lines**: 36-40
- **Quote**:
> ## 5. Severity Honesty
> - **critical/major** MUST have a `failureScenario` in the evidence field
> - If you cannot construct a concrete exploit or failure, downgrade to minor/suggestion
> - "Theoretically possible" is not critical — describe the actual attack/failure

Reinforced at:
- **File**: ai-sdlc-plugin/agents/code-reviewer.md (line 36)
- **Quote**: "**If you cannot describe a concrete failure scenario, it is NOT critical or major.**"
- **File**: ai-sdlc-plugin/agents/security-reviewer.md (line 56)
- **Quote**: "**Only flag issues with a plausible attack vector. 'Theoretically possible' is not sufficient — describe the attack.**"

## The Interception

### Trigger
The reviewer agent reasoning "this looks like it could be exploited" or "in some edge case this might fail." The trigger is the *abstract* hypothesising rather than the concrete trace.

### Redirect
Force a downgrade: if no concrete `failureScenario` can be written (who is affected, how the attack runs, what data leaks), the severity must drop to minor or suggestion. The rule is structural: critical/major REQUIRE the field; the absence of the field is itself the demotion criterion.

### Mechanism
Three reinforcing surfaces all carrying the same rule:
1. `review-principles.md` § Severity Honesty — the durable principle.
2. `code-reviewer.md` — the agent prompt repeats the rule with a `MUST` clause and the bold negation.
3. `security-reviewer.md` — same rule applied to security findings ("describe the attack").
4. `review-policy.md` — severity classification table requires `failureScenario` for critical/major.

The redundancy is intentional: the principle, the role prompt, and the policy doc all carry the rule, so the agent encounters it whether it reads one surface or many.

## Failure Mode Analysis

### What Goes Wrong Without This
Reviewer floods PRs with "this might break under X" findings flagged critical or major. Aggregation step (Step 8 in `/ai-sdlc execute`) sees the critical/major flag and forces fix-iterate. Developer agent re-runs with feedback the operator wouldn't have asked for. The autonomous loop spends budget on theoretical findings rather than real defects.

### How Common Is This Failure
Severity inflation is a well-known LLM review failure: language models trained on security examples generalise to "anything that could be a problem" rather than "this is a problem because X." The framework devoted an entire principle to it and replicated it across three agent prompts.

### Model Specificity
General LLM tendency. Particularly acute when reviewer agents have been trained on adversarial datasets (which over-represent "potential" vulnerabilities relative to concrete exploits).

## Layering

### Layer Depth
First-order thought interception. Layered with:
- **Structural**: the JSON envelope's `findings[].severity` field accepts any value but the aggregator's escalation rule fires only on critical/major.
- **Calibration corpus**: `review-exemplars.yaml` provides 20 labeled examples showing the correct disposition for borderline cases.
- **Golden Rule**: `review-policy.md` line 8 — "When in doubt, approve with a suggestion — do not request changes."

### Related Interceptions
- `ai-sdlc--thought--evidence-first-no-trace-no-flag` — paired principle that requires tracing the code path
- `ai-sdlc--attention-director--review-principles-mandatory-read` — directs the reviewer to consult the principles before flagging
- `ai-sdlc--failure-mode-countermeasure--sycophancy-vs-noise-balance` — Signal Over Noise principle (opposite tail: don't under-flag either)

### Guards Pattern
Guards the multi-perspective review pattern from collapsing into noise-generation. Reviewers exist to surface real defects, not to demonstrate vigilance.

### Based On Assumption
LLMs default to over-flagging (precision-bias deficit) when reviewing code; the cost of a false positive (forced fix-iterate + operator trust erosion) is higher than the cost of a missed minor (caught later in CI or by a human). Therefore the framework biases reviewers toward concrete-evidence-required severity, accepting some missed criticals to keep the noise floor down.

## Effectiveness

### Evidence of Effectiveness
- Repeated across four files (principles, code-reviewer, security-reviewer, review-policy) — duplication-for-reliability pattern.
- Paired with the `review-exemplars.yaml` calibration corpus providing 20 labeled examples.
- Explicit `failureScenario` field in the JSON envelope structurally enforces the rule (the field is named so the agent has to consider whether it can fill it).

### Potential Weaknesses
- A determined reviewer can fabricate plausible-sounding failure scenarios. The structural enforcement is the field's *presence*, not its quality.
- "Concrete attack" is interpretive — what one reviewer calls concrete another calls theoretical.
- No automated check that downgrades unjustified critical findings; relies on the reviewer to self-downgrade.

### Comparable Approaches
Similar to Claude Code's "evidence-first" mandates but more aggressive: AI-SDLC structurally bakes the requirement into the JSON envelope shape. OpenSpec and Spec Kit don't have an analogous review-side severity gate because their review surfaces are lighter.

## Theory Linkage

Anchors AI-SDLC's **quality-theory** in the outcome-correct direction with an explicit precision-bias: it is better to under-flag and let CI catch a minor than to over-flag and burn operator trust. Also informs the **error-theory** position that agent failures include *sycophantic vigilance* — over-eagerness to demonstrate thoroughness by flagging speculative concerns. The interception is psychological (a named thought) combined with structural (required field).
