# Pattern: Smart Defaults with Assumption Documentation

## Metadata
- **Framework**: PRD-Taskmaster (v3.0.0)
- **Domain**: cognitive
- **Pattern Type**: uncertainty-handling
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `prd-taskmaster/SKILL.md`
- **Lines**: 114
- **Quote**:
> **Smart defaults**: If user provides minimal answers, use best guesses and document assumptions.

### Additional Occurrences
- `prd-taskmaster/SKILL.md.pre-codify:340–365` — pre-codify version expanded this into a multi-paragraph rule with example default mappings ("If they say 'web app' assume X; if they don't specify timeline, assume 'standard 4–8 week sprint'"). The codified version compressed it to one sentence.
- `prd-taskmaster/SKILL.md:159–162` — Step 7 validation offers three uncertainty-handling responses ("Proceed with current PRD / Auto-fix warnings / Review and fix manually"), each a different uncertainty-resolution strategy.
- `prd-taskmaster/SKILL.md:243–247` — Step 11's "AI judgment: Recommend mode based on context" embeds another uncertainty-handling rule: under uncertainty about user intent, the agent surfaces a recommendation rather than asking blind.
- `prd-taskmaster/templates/taskmaster-prd-comprehensive.md` (Open Questions section) — assumptions are surfaced as a dedicated PRD section, not buried in prose.

## Pattern Description

When the user under-specifies during the four-bucket discovery, the agent does **not** push back with more questions or refuse to proceed. Instead, it:

1. **Generates a best-guess answer** ("smart default") for the unspecified field.
2. **Documents the assumption explicitly** in the PRD — typically in the "Open Questions" or "Technical Considerations" section.
3. **Continues the pipeline** without blocking on the uncertainty.

The pattern is contrasted by what the framework rejects: blocking forever on a missing answer, or proceeding silently with an unstated guess. The mandatory move is to *make the guess visible* so downstream review can catch a wrong default.

The same uncertainty-handling shape appears at three other points:
- **Validation warnings**: instead of failing the PRD, the validator flags warnings and offers three resolution paths (proceed / auto-fix / manual fix).
- **Mode selection**: when the user hasn't picked an execution mode, the agent surfaces a *recommendation* with reasoning rather than asking an open-ended "what do you want?".
- **Crash resume**: the resume menu surfaces 4 typed options ("continue subtask / restart task / last checkpoint / start fresh"), turning open-ended uncertainty into a closed choice.

## Underlying Theory

The framework's belief is that excessive question-asking under uncertainty is itself a failure mode — the agent that re-prompts users repeatedly for missing detail loses trust faster than the agent that guesses sensibly and announces its guess. Combined with the four-bucket discovery (13 questions already asked), the agent has a *budget* for user interrogation; smart defaults are how the budget is enforced.

The "document the assumption" half of the pattern is the truth-preservation move: it converts hidden defaults (which can drift, be forgotten, or silently shape downstream artifacts) into surfaced defaults (which appear in the PRD's Open Questions or Assumptions section, where reviewers and downstream agents can challenge them).

The framework treats *opaque uncertainty* as the failure mode and *transparent uncertainty* as the cure. The validator's vague-language regex protects against another form of opaque uncertainty: words like "fast" hide what should be a number.

## Mechanism

### Structure
1. Discovery answer is missing or thin.
2. The agent generates a default by best-guessing from context (tech stack signals, feature shape, prior turns).
3. The default appears in the PRD with a marker such as "Assumption:" or "Open Question:" so it is locatable.
4. Validation runs against the PRD with assumptions in place; the validator does not penalize documented assumptions, only vague language.
5. Pipeline continues to Step 7 grading.

### Enforcement
- Prompt-level: a single sentence in `SKILL.md:114` ("use best guesses and document assumptions").
- Template-level: the comprehensive PRD template includes a dedicated "Open Questions" section, providing the surface area where assumptions can be parked.
- Validator-level: there is no check that explicitly enforces assumption documentation, so this pattern relies on agent compliance, not structural enforcement.

### Variations
- **Validation warnings** (`script.py:cmd_validate_prd`): warnings array is the structured form of "documented assumption" — the validator surfaces what it noticed but cannot fix.
- **Mode recommendation** (Step 11): under uncertainty, the agent expresses confidence-weighted preference rather than asking the user to pick blind.
- **Crash resume**: under "what state is the system in?" uncertainty, the agent reads `execution-state.json` to ground the guess, then offers 4 typed options.

## Cross-References

### Relies On Assumptions
- `prd-taskmaster--llm-behavior--default-generation-trustworthy` (expected): the LLM's best guesses are reasonable enough to be defensible if surfaced.
- `prd-taskmaster--user-interaction--reviews-open-questions` (expected): the user reads the Open Questions section of the PRD before committing to it.
- `prd-taskmaster--development-workflow--documented-assumptions-survive-handoff` (expected): downstream agents (Taskmaster, blind-validator) inspect Open Questions when generating tasks or validating.

### Protected By Interceptions
- Vague-language interception — protects against the failure mode where the LLM hides uncertainty in vague language ("the system should be fast") rather than naming it as an open question.
- Validation `NEEDS_WORK` grade — if too many assumptions accumulate, the rubric drops below 75% and triggers a "strongly recommend fixing" message.

### Composes With Patterns
- `prd-taskmaster--cognitive--four-bucket-discovery-decomposition` — discovery sets the budget for question-asking; smart defaults pick up the slack.
- `prd-taskmaster--behavioral--escalate-via-user-test-checkpoints` — the deferred-uncertainty resolution: assumptions made now get user-tested at the next USER-TEST checkpoint.
- `prd-taskmaster--organizational--review-gate-validate-prd` — the validation grade is the audit point where smart-default damage gets noticed.

### Instances Across Frameworks
- **BMAD**: explicitly resists smart defaults; the elicitation persona keeps asking questions until the answer is grounded.
- **OpenSpec**: documented assumptions go into the spec's `WHY` block; closer to PRD-Taskmaster's pattern but enforced by template, not prompt.
- **Spec Kit**: clarification phase explicitly handles uncertainty as `[NEEDS CLARIFICATION]` markers; PRD-Taskmaster uses unstructured "Open Questions" prose.

### Theory Linkage
Serves an **autonomy-theory** position toward `graduated-autonomy`: the agent is allowed to act under uncertainty (proceed with defaults) but only on condition that uncertainty is surfaced (document assumptions). The user's role becomes selective review of surfaced defaults rather than constant gatekeeping.

## Economic Attributes
- **Cost Tier**: low — smart defaults bypass user roundtrips at the cost of a small amount of "Open Questions" text.
- **When to Skip**: when the user's answer is decisive enough that no default is needed; or when the field is structurally critical (e.g. taskmaster-method detection — the framework refuses to default this and blocks instead).
- **Tradeoff**: faster pipeline progression versus risk of wrong defaults silently shaping the PRD. Mitigated by the assumption-documentation requirement and the downstream USER-TEST checkpoints.
