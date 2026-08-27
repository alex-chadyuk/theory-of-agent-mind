# Pattern: Two-Tier PRD Template Investment (Minimal vs. Comprehensive)

## Metadata
- **Framework**: PRD-Taskmaster
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: user-selected at Step 6
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: SKILL.md
- **Lines**: 131-138
- **Quote**:
> ### Step 6: Generate PRD
>
> Load template:
> ```bash
> python3 ~/.claude/skills/prd-taskmaster/script.py load-template --type <comprehensive|minimal>
> ```
>
> Returns JSON with `content` field containing the template.

### Additional Occurrences
- `script.py:cmd_load_template` (~lines 220–252) — the only two valid `--type` values are `comprehensive` and `minimal`. No third option.
- `templates/taskmaster-prd-comprehensive.md` — **983 lines**, 12 sections (Executive Summary → Problem → Goals → User Stories → Functional Reqs → NFRs → Technical Considerations → Roadmap → Out of Scope → Open Questions → Validation Checkpoints → Task Breakdown Hints), with a fully worked 2FA example throughout.
- `templates/taskmaster-prd-minimal.md` — **103 lines**, 6 sections (Problem & Solution / Requirements / Technical Notes / Implementation / Out of Scope / Open Questions). Approximately **9.5× smaller** than the comprehensive template.
- `script.py:cmd_validate_prd` Check 5 (`script.py:330-338`):
  > `passed: stories_ok or not ac_counts,  # pass if no stories section (minimal template)`
  > `detail: f"Stories: {len(ac_counts)}, AC counts: {ac_counts}" if ac_counts else "No user stories found (may be minimal PRD)"`
- `script.py:cmd_validate_prd` Check 10 (`script.py:402-409`):
  > `passed: has_nfr_targets or not nfr_section`
  Same accommodation: passes if the NFR section is absent (minimal templates may lack it).

## Pattern Description

PRD-Taskmaster offers exactly two PRD templates, with no in-between option, representing a binary choice on spec investment depth:

- **Comprehensive (~983 lines)**: 12 mandatory sections including stakeholder identification, SMART goals, user stories with acceptance criteria, REQ-NNN-numbered functional requirements with priority labels, NFRs with measurable targets, technical/architecture details, validation checkpoints, and task breakdown hints. Includes a fully worked example (2FA flow) used as scaffolding.
- **Minimal (~103 lines)**: 6 sections with most fields collapsed (Problem & Solution combined; Requirements as a flat list with Must/Should bands; no User Stories; no Validation Checkpoints section).

The 9.5× size differential is not just template length — it propagates through the entire downstream pipeline:

- **Discovery effort scales with template choice**: a comprehensive template demands answers to all 13 discovery questions; a minimal template can be filled with terser answers.
- **Validation accommodates both**: `cmd_validate_prd` deliberately fails-soft on user-stories (Check 5) and NFR (Check 10) when the corresponding sections are absent — explicitly to accommodate minimal templates without grading them down.
- **Task generation scales mechanically**: `cmd_calc_tasks` formula is `ceil(requirements × 1.5)`, clamped [10, 40]. A minimal PRD with 5 requirements yields 10 tasks (clamp floor); a comprehensive PRD with 25 requirements yields 38 tasks. The framework caps the upper bound (40) to prevent runaway task counts.

The pattern's economic significance: the framework concedes that **not every PRD deserves 983 lines of investment**, but it does not allow zero spec investment. The minimal template is the framework's "skip rate is zero, but quick start is possible" position.

## Underlying Theory

The framework's implicit position is that **spec investment depth should be calibrated to feature complexity, but only at two coarse levels** (binary: simple vs. typical/complex). The discovery question 11 (`SKILL.md:108`) — "Estimated complexity? (simple/typical/complex)" — is the input that should drive this choice, but the framework does not surface a third "intermediate" template. Three observations follow:

1. **Two tiers are sufficient for most cases** — adding a "moderate" template would add user-decision burden without proportional value. The framework's authors evidently believe the bimodal distribution covers most real PRDs.
2. **Spec investment has a high floor** — even the minimal template is structured (6 sections, REQ-NNN numbering, Out of Scope, Open Questions). The framework refuses to support "freeform 3-paragraph PRDs", consistent with its **front-loaded spec investment** stance.
3. **Validation must support both tiers without grading-down minimal PRDs** — hence the explicit fail-soft accommodations in checks 5 and 10. This means the framework does NOT believe minimal PRDs are inherently lower quality; they are appropriate for a different cost/benefit zone.

This is a **cost-quality scaling** mechanism, but with very coarse granularity. Compare to BMAD's Quick Flow / Full Lifecycle / One-Shot (3-tier) and Claude Code's autonomy modes (4 named modes). PRD-Taskmaster's binary choice is consistent with its "simple = strong defaults" design philosophy.

## Mechanism

### Structure

**At Step 6**, the agent loads one template:

```
Discovery (Step 4) gives complexity hint
  ↓
Step 6: load-template --type <comprehensive | minimal>
  ↓
AI fills template with discovery answers
  ↓
Step 7 validation runs on whichever template was used
```

**Differential treatment downstream:**

| Stage | Comprehensive | Minimal |
|---|---|---|
| Step 6 generation | 12 sections to fill, 2FA example as guide | 6 sections, terser scaffolding |
| Step 7 check 5 (user stories) | Pass requires ≥3 AC per story | Auto-passes if no stories section |
| Step 7 check 10 (NFR targets) | Pass requires ms/seconds/MB/% targets | Auto-passes if no NFR section |
| Step 7 vague penalty | Same regex over full body | Same regex over full body |
| Step 7 grade thresholds | 91/83/75 | 91/83/75 (same) |
| Step 8 task count | Formula: `ceil(requirements × 1.5)`, clamped [10, 40] | Same formula |
| Step 9 USER-TEST insertion | Every 5 tasks | Every 5 tasks (same) |

The validator does NOT change its thresholds based on template choice — only its individual check pass conditions accommodate missing sections. This means a minimal PRD can score EXCELLENT despite having fewer sections, as long as the sections it has are well-formed.

### Enforcement

- **Binary choice enforced** by `cmd_load_template` raising an error if `--type` is not exactly `comprehensive` or `minimal`.
- **No template merge / hybrid mode**: the agent cannot select "comprehensive minus User Stories"; it must pick one wholesale and edit afterward.
- **Validation accommodation hardcoded**: the `or not ac_counts` and `or not nfr_section` clauses in `cmd_validate_prd` are not configurable.

### Variations

- **No third intermediate template** — the framework does not offer (e.g.) a "standard" or "typical" tier.
- **Freeform PRDs are not supported** — there is no `--type freeform` option. Some structure is mandatory.
- **Update/refine branch** (Step 2, "Update existing PRD") preserves whatever template the existing PRD used; it does not re-prompt for template choice.

## Cross-References

### Relies On Assumptions
- **Most PRDs cluster bimodally** at "simple-feature" or "typical/complex-feature" depth — i.e., the intermediate zone is small.
- **Discovery question 11** ("simple/typical/complex") is sufficient input for the agent to recommend a template — even though the framework does not formally bind question-11 to template selection.
- **The minimal template is sufficient for "simple"-tier features** — i.e., 6 sections capture all the spec leverage needed at that complexity level.
- **Vague-word regex applies equally** to both templates — terseness is not a defense against vague language.

### Protected By Interceptions
- **Vague-word penalty** (`script.py:451-467`) — applies to both templates, ensuring the minimal template doesn't become a loophole for vague language.
- **NEEDS_WORK strong-recommend** at Step 7 — applies to both templates, so a poorly-filled minimal PRD is still flagged.

### Composes With Patterns
- **Front-loaded spec investment** (`prd-taskmaster--economic--front-loaded-spec-investment.md`) — the two-tier choice is the framework's only configurable lever on the 95%-of-work spec investment.
- **Three-layer verification stack** (`prd-taskmaster--economic--three-layer-verification-stack.md`) — Layer 2 (post-PRD validation) accommodates both templates with hardcoded fail-soft logic.

### Instances Across Frameworks
- **BMAD** has Quick Flow / Full Lifecycle / One-Shot — three tiers, similar in spirit, but BMAD's tiers adjust *which workflows run* not *which template fills*. PRD-Taskmaster's tiers adjust template depth only.
- **Spec Kit** has only one constitution shape and one specification format; no analogous tier system.
- **OpenSpec** uses one specification format with optional sections; closer to a "single template with skips" than a tier system.
- **Get-Shit-Done** has `/sprint` (fast path) vs. full discovery — analogous to a binary tier, but GSD's fast path skips most upstream work entirely, where PRD-Taskmaster's minimal still requires a structured PRD.

### Theory Linkage
This pattern is PRD-Taskmaster's **novelty-theory** instrument — it adapts treatment based on a coarse complexity signal (simple vs. not-simple), placing the framework moderately on the `adaptive-treatment` end of the uniform-vs-adaptive spectrum. Two tiers is the minimum useful level of adaptiveness; the framework chose this minimum rather than a richer multi-tier system, suggesting it values *user-decision simplicity* over fine-grained adaptivity.

## Economic Attributes
- **Cost Tier**: variable. Comprehensive: high (~983 lines to fill out, more discovery-answer detail required). Minimal: low (~103 lines, terser inputs accepted).
- **When to Skip**: The two-tier mechanism is itself the user-facing economy lever — the minimal template *is* the "skip" path for spec investment depth. There is no path to skip the spec entirely.
- **Tradeoff**: The minimal template buys speed and reduced user-attention cost at the price of weaker validation coverage (User Stories and NFR checks effectively waived). Comprehensive buys deeper validation coverage at the price of significant user time and agent token expenditure for filling 12 sections. The framework's choice to make these the only two options reflects a belief that intermediate granularity (e.g., "minimal + add user stories") would create more user-confusion than the value it would provide. Reveals an authorial preference for *coarse-but-clear* tiering over *fine-but-ambiguous* tiering.
