# Pattern: Front-Loaded Spec Investment ("Planning is 95% of the work")

## Metadata
- **Framework**: PRD-Taskmaster
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: mandatory
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: SKILL.md
- **Lines**: 32-39
- **Quote**:
> ## Core Principles
>
> - **Quality Over Speed**: Planning is 95% of the work
> - **Taskmaster Required**: Blocks if not detected
> - **Engineer-Focused**: Technical depth, code examples, architecture
> - **Validation-Driven**: 13 automated checks via script
> - **User Testing Checkpoints**: Every 5 tasks

### Additional Occurrences
- `templates/CLAUDE.md.template:14-15` — restates and amplifies the slogan into a recursive form: *"Planning is 95% of the work. Tests are 95% of planning. Write tests first, implement second, validate always."*
- `reference/taskmaster-integration-guide.md:32-36` — *"Why This Matters: 'Planning is 95% of the work with vibe coding'. A vague PRD generates vague tasks → Poor implementation. A detailed PRD generates specific tasks → Successful implementation."*
- `reference/taskmaster-integration-guide.md:42-56` — the "Task Generation Chain" diagram makes the multiplicative cost model explicit: *"PRD Quality → Task Quality → Implementation Quality → Project Success"*.
- The 12-step `SKILL.md` workflow allocates Steps 1–10.5 (10 of 12 steps) to PRD/spec authoring and validation; only Step 11 (mode selection) and Step 12 (summary/start) deal with execution. The spec phase is also where every blocking gate is positioned: Taskmaster-presence gate (Step 3, `SKILL.md:80-85`), NEEDS_WORK validation gate (Step 7, `SKILL.md:164`), and CLAUDE.md context-injection gate (Step 10.5, `SKILL.md:217-225`).
- `script.py:255-498` — `cmd_validate_prd` runs 13 deterministic checks (60-pt rubric) on the PRD artifact alone; no comparable validator exists for code, tests, or any post-implementation artifact in the skill itself.

## Pattern Description

PRD-Taskmaster makes an extreme bet on upstream investment: it concentrates the framework's entire deterministic verification apparatus on the PRD artifact, and treats execution as a thin orchestration layer over Taskmaster. The framing slogan ("Planning is 95% of the work") is not rhetoric — it is a quantitative claim about where defect-prevention value lives, and the framework's effort allocation matches the claim:

- **10 of 12 workflow steps** are spec-side (preflight detection, existing-PRD branch, taskmaster gate, 13-question discovery, init, template selection + generation, 13-check validation, task-count calc, USER-TEST insertion, script materialization, CLAUDE.md context-injection).
- **Only 2 steps** (mode selection + summary/start) cover the execution handoff.
- **All hard blocking gates** sit in the spec phase. Once execution begins, the framework switches to advisory mode (mode-specific rules, autonomous-execution rules in `SKILL.md.pre-codify:1228-1233` are fail-soft: "retry once, then log and skip").

The pattern is recursive at the spec layer itself: the host `CLAUDE.md` template restates the 95% claim about *tests* (`templates/CLAUDE.md.template:15`), pushing the same effort-allocation philosophy one level down. Every layer of the stack is told that its upstream artifact is where the leverage lives.

## Underlying Theory

The framework believes the **multiplicative cost amplification** of spec defects dominates all other cost considerations. Stated in the integration guide:

> "A vague PRD generates vague tasks → Poor implementation"

The implicit cost model:
- A defect in the PRD costs `1` to fix at the PRD stage.
- The same defect in tasks (Taskmaster's parse-prd output) costs `~5` (re-parse, re-expand).
- The same defect in implementation costs `~25` (rewrite code, tests, possibly re-architect).
- The same defect at USER-TEST costs `~125` (full rollback to checkpoint, re-implementation).

If this geometric model is even approximately correct, then any investment in PRD quality up to ~95% of total project effort is rational. The framework codifies this belief as a hard rule, not a heuristic.

A second belief is operating: **LLMs cannot recover from a vague spec by being smart**. The validation engine targets vague language with a hardcoded 15-word ban list and a regex penalty (`script.py:VAGUE_WORDS`, `VAGUE_PATTERN`, lines 95–105) — this only makes sense if the framework believes the model will not silently disambiguate "fast" or "user-friendly" in a useful way during implementation. Hence: invest the effort upstream where ambiguity can still be eliminated cheaply.

## Mechanism

### Structure

Effort distribution across the 12-step workflow (qualitative weighting, by step count and gate density):

| Stage | Steps | Hard gates | Validation depth | Effort share |
|---|---|---|---|---|
| Spec discovery | Steps 1–4 | 1 (taskmaster present) | 13 discovery questions | ~30% |
| Spec generation + validation | Steps 5–7 | 1 (NEEDS_WORK) | 13-check rubric + vague-word penalty | ~40% |
| Spec-to-task handoff | Steps 8–10.5 | 0 (advisory) | task count formula + USER-TEST insertion + script materialization + CLAUDE.md injection | ~25% |
| Execution | Steps 11–12 | 0 | mode selection only | ~5% |

Note that the `CLAUDE.md` injection (Step 10.5) is itself a spec-phase activity — the host workflow guide is treated as part of the spec stack, not as an execution artifact.

### Enforcement

- **Hard blocking gate at taskmaster detection** (`SKILL.md:80-85`): "**No proceeding without taskmaster detected.**" — the framework refuses to generate tasks unless the downstream consumer is present.
- **Hard threshold at NEEDS_WORK** (`SKILL.md:164`): "If grade is NEEDS_WORK, strongly recommend fixing before proceeding." Phrased as recommendation but immediately preceded by deterministic scoring (`script.py:476-483`: 91/83/75 thresholds).
- **Vague-word interception** at validation time (`script.py:VAGUE_WORDS`, lines 95–105): structural enforcement of spec specificity. Up to −5 penalty applied to score.
- **Mandatory discovery breadth** (`SKILL.md:89-115`): 13 questions across 4 buckets, with no skip path for "I just want to start coding".
- **Two-template forced choice** (`script.py:cmd_load_template`): the user must pick *some* template; no freeform PRD generation is allowed.

### Variations

- **Minimal template** (`templates/taskmaster-prd-minimal.md`, ~103 lines) is the framework's only concession that some specs deserve less spec investment — but the PRD itself is still mandatory, and the same 13-check validator runs against it (with check 5 deliberately passing minimal templates that lack user-stories: `script.py:335` — `passed: stories_ok or not ac_counts`).
- **Existing-PRD branch** (`SKILL.md:62-72`) lets the user "Execute tasks from existing PRD" (skip generation), but only after the existing PRD has already paid the spec-investment cost in some prior session.
- **Quick path absence**: there is no "skip the PRD" mode. Compared to BMAD's Quick Flow or get-shit-done's `/sprint`, PRD-Taskmaster has no fast path to execution from a one-line user prompt.

## Cross-References

### Relies On Assumptions
- **Multiplicative defect propagation**: defects compound geometrically through PRD → tasks → code → validation. (See `prd-taskmaster--assumption--*` if catalogued by pattern-recognizer.)
- **LLM cannot disambiguate vague spec language**: the model will not silently fix "fast" or "user-friendly" during implementation.
- **Spec quality is measurable**: a deterministic 60-point rubric can substitute for human spec review at scale.
- **Users will tolerate 13 discovery questions**: the input cost of spec investment is accepted by the framework's intended user.

### Protected By Interceptions
- Vague-word regex penalty (`script.py:451-467`) — direct interception of one specific failure mode (lazy spec language).
- "No proceeding without taskmaster detected" hard gate (`SKILL.md:85`) — prevents spec-without-consumer waste.
- NEEDS_WORK strong-recommend gate (`SKILL.md:164`) — prevents under-invested specs from progressing.

### Composes With Patterns
- **Three-layer verification stack** (`prd-taskmaster--economic--three-layer-verification-stack.md`) — the spec-side investment is the first and heaviest verification layer.
- **Two-tier PRD template investment** (`prd-taskmaster--economic--two-tier-prd-template-investment.md`) — the only configurable lever on spec investment depth.
- **Fixed checkpoint cadence every five tasks** (`prd-taskmaster--economic--fixed-checkpoint-cadence-every-five-tasks.md`) — the spec-side bet is hedged by post-implementation human checkpoints.

### Instances Across Frameworks
- **BMAD**: Asymmetric validation rigor (13-step PRD validation + 6-step readiness check) is structurally similar — both frameworks concentrate validation at the planning-to-implementation boundary. BMAD distributes the investment across multiple agents (PM, Architect, PO); PRD-Taskmaster collapses it into one skill + one validator. BMAD also offers a Quick Flow bypass; PRD-Taskmaster does not.
- **Spec Kit**: Constitution-as-cascade-anchor and the constitutional validation gate occupy the same economic position — a single high-leverage upstream artifact constrains everything downstream. Spec Kit's investment in the constitution is qualitatively similar; quantitatively, PRD-Taskmaster's 13-check rubric is more deterministic.
- **Get-Shit-Done**: Inverts this allocation. GSD's `/sprint` is a fast-path that bypasses extensive specification; the framework explicitly trades spec investment for execution speed.
- **Superpowers**: Distributes validation evenly across pipeline stages; no comparable upstream concentration.

### Theory Linkage
This is the central economic claim of **PRD-Taskmaster's quality-theory**: process-correctness via spec rigor *is* outcome-correctness, because outcome quality is bounded above by spec quality. It also drives the framework's **specification-theory** toward the "formal-translation" pole — human intent must be formalized into a rubric-passing PRD before the agent is allowed to act.

## Economic Attributes
- **Cost Tier**: high — 13 discovery questions + 13 validation checks + comprehensive template (~983 lines) + CLAUDE.md injection (~14 KB). For a small feature, the spec investment can exceed implementation effort.
- **When to Skip**: The framework offers no skip. The closest concessions are (1) the minimal template (`taskmaster-prd-minimal.md`, ~103 lines) for simpler features, and (2) the "Execute tasks from existing PRD" branch for resuming prior work. There is no "skip the PRD entirely" path.
- **Tradeoff**: Buys defect prevention at the cheapest stage (where defects cost ~1× to fix) by paying upfront cost in user attention, agent token usage during discovery, and time-to-first-implementation. Sacrifices the ability to start small and iterate; sacrifices speed on simple/throwaway features. Reveals a strong belief that the ratio of spec-fix cost to implementation-fix cost is so unfavorable that even small features benefit from heavy upfront specification.
