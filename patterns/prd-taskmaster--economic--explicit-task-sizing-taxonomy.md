# Pattern: Explicit Task-Sizing Taxonomy (Small/Medium/Large/XL)

## Metadata
- **Framework**: PRD-Taskmaster
- **Domain**: economic
- **Pattern Type**: effort-allocation
- **Rigidity**: strongly-recommended (advisory in reference docs; mechanically enforced via task-count formula and minimal-template scaffolding)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: reference/taskmaster-integration-guide.md
- **Lines**: 244-276
- **Quote**:
> ### Task Sizing
>
> **Small (2-4 hours):**
> - Clear requirements
> - No external dependencies
> - Minimal complexity
>
> **Medium (4-8 hours):**
> - Moderate complexity
> - Few dependencies
> - Some unknowns
>
> **Large (8-16 hours):**
> - High complexity
> - Multiple dependencies
> - Significant unknowns
>
> **Extra Large (16+ hours):**
> - Should be broken down further
> - Taskmaster will struggle with these
> - Split into multiple Medium tasks

### Additional Occurrences
- `reference/taskmaster-integration-guide.md:112-114` — exemplar phrasing: "Implement [component]: Small (2-4h) / Add [feature]: Medium (4-8h) / Test [functionality]: Small (2-4h)".
- `reference/taskmaster-integration-guide.md:363-501` — repeated worked examples across CRUD-API, UI-Component, and Integration-Feature patterns; every named subtask is tagged with a size label and an hour estimate.
- `reference/taskmaster-integration-guide.md:568-574` — troubleshooting section: *"Issue: Tasks Are Too Large / Symptom: Taskmaster creates tasks estimated at 20+ hours / Solution: Break requirements into smaller, atomic pieces"*.
- `templates/taskmaster-prd-minimal.md:95-103` — the minimal template's "Task Breakdown for Taskmaster" scaffold uses the same labels:
  > *"1. [Task 1 name] - Small (2-4h) - Depends on: none / 2. [Task 2 name] - Medium (4-8h) - Depends on: Task 1 / ..."*
- `templates/taskmaster-prd-comprehensive.md` — uses the same Small/Medium/Large vocabulary throughout the worked example.
- `script.py:cmd_calc_tasks` (lines 501-512):
  > *"Calculate recommended task count: requirements * 1.5, clamped 10-40."*
  This formula is the framework's mechanical encoding of the sizing taxonomy: it implies most requirements decompose into ~1.5 atomic tasks, each in the Small/Medium range.
- `script.py:cmd_validate_prd` Check 11 (`script.py:411-422`):
  > `r'task\s+breakdown|implementation\s+step|~\d+h'`
  The validator awards 3 points if the PRD references task breakdown hints — including the literal `~Xh` notation from the sizing taxonomy.

## Pattern Description

PRD-Taskmaster encodes a **four-tier hour-denominated task-sizing taxonomy** that cuts across reference docs, templates, validator checks, and the task-count formula:

| Size | Hour range | Characteristics | Framework treatment |
|---|---|---|---|
| Small | 2–4h | Clear requirements, no external deps, minimal complexity | Default unit — most decomposed tasks should be Small |
| Medium | 4–8h | Moderate complexity, few deps, some unknowns | Acceptable but should not dominate |
| Large | 8–16h | High complexity, multiple deps, significant unknowns | Tolerated but flagged for risk |
| Extra Large | 16+h | High risk | **Mechanically forbidden** — "Taskmaster will struggle with these" → must be split |

The taxonomy is the framework's substitute for richer cost modeling (story points, T-shirt sizing, complexity scores). It uses **wall-clock hours** as the universal currency, which trades expressiveness for legibility:

- Hours are immediately interpretable to non-technical stakeholders.
- Hours feed directly into the time-tracking and accuracy-learning infrastructure.
- Hours map onto Taskmaster's task model without translation.

The XL category is the only one with a **prescriptive intervention**: tasks estimated at 16+ hours must be broken down. This is the framework's economic line in the sand — the point where it believes Taskmaster's task generation, autonomous execution discipline, and USER-TEST cadence break down. The framework's authors observed that XL tasks "Taskmaster will struggle with" — an empirical claim about the upstream tool's failure mode that the sizing taxonomy operationalizes as a structural prohibition.

The mechanical encoding via `cmd_calc_tasks` (`requirements × 1.5`, clamped [10, 40]) implies a default decomposition rate: each requirement should yield 1–2 tasks, each in the Small/Medium range. The clamp prevents runaway decomposition (cap at 40) and prevents under-decomposition (floor at 10).

## Underlying Theory

The framework believes **task-size determines task-success rates**, and that there is a hard upper bound (16 hours) beyond which agent execution becomes unreliable. Three sub-beliefs underpin this:

1. **Atomic tasks are tractable**: a 2–4 hour task fits within an LLM agent's effective working-memory window for a coherent execution attempt (read context, write tests, implement, validate). Smaller tasks waste overhead; larger tasks lose context.
2. **There is a knee in the cost-success curve at ~16 hours**: not "tasks gradually get harder" but "tasks fail differently above 16 hours". The framework's choice of a categorical XL prohibition rather than a graduated penalty implies a discontinuity, not a slope.
3. **Decomposition is a learnable skill**: the framework provides three named PRD patterns (CRUD-API, UI-Component, Integration-Feature in `reference/taskmaster-integration-guide.md:348-504`) with worked decompositions to teach the right granularity.

The choice of *hours* rather than abstract units (story points, complexity tiers, token estimates) reveals a fourth belief: the framework's authors think estimation is most accurate when grounded in the unit humans most easily reason about. This pairs with the self-calibrating estimation feedback pattern — the calibration loop is denominated in actual-vs-estimated minutes, which only makes sense if estimates are originally in time units.

## Mechanism

### Structure

**Three layers of taxonomy enforcement:**

1. **Documentation layer** (advisory): `reference/taskmaster-integration-guide.md` defines the four tiers with hour ranges and characteristics; provides worked decomposition examples.
2. **Template layer** (scaffolding): both PRD templates use the Small/Medium/Large vocabulary in their task breakdown sections, encouraging users to think in these terms.
3. **Validator layer** (mechanical): `cmd_validate_prd` Check 11 awards 3 points for PRDs that include `~Xh` hour estimates or "task breakdown" language. PRDs without task-breakdown hints lose this check.
4. **Task-count formula** (mechanical): `cmd_calc_tasks` enforces a decomposition density that is consistent with most tasks being Small/Medium (i.e., a 20-requirement PRD yields 30 tasks via `ceil(20 × 1.5) = 30`, implying ~1.5 atomic tasks per requirement).
5. **XL prohibition** (advisory only): no validator check directly catches a `16h` or `20h` task estimate. The prohibition is enforced via documentation and the troubleshooting section's "Break requirements into smaller, atomic pieces" instruction.

### Enforcement

- **Mechanical enforcement is partial**: the task-count formula prevents under-decomposition but does not enforce per-task hour caps. There is no `cmd_validate_tasks` that flags a task estimated at 20 hours.
- **Validator awards points for using the taxonomy** (Check 11), creating positive incentive without forbidding alternatives.
- **Troubleshooting section** (`reference/taskmaster-integration-guide.md:568-574`) treats "Tasks Are Too Large" as a recurring failure mode, with a named solution: "Break requirements into smaller, atomic pieces."
- **Worked examples** (CRUD-API at lines 363+, UI-Component at 443+, Integration-Feature at 473+) function as imitation-target enforcement: users see well-decomposed examples and replicate the granularity.

### Variations

- **Minimal template** uses the same vocabulary but with terser scaffolding (one-line task entries with size + hour + dependencies).
- **Comprehensive template** integrates the taxonomy across the Roadmap, Functional Requirements (each requirement gets task breakdown hints with hour estimates), and Validation Checkpoints sections.
- **Per-pattern variations**: CRUD-API tasks tend to cluster in Small (2–4h) and Medium (4–8h); UI-Component tasks span Small to Medium; Integration-Feature tasks include Large (e.g., "OAuth flow: Large, 10h"). The framework's worked examples show the taxonomy in actual use across pattern types.

## Cross-References

### Relies On Assumptions
- **16 hours is the breakdown threshold** beyond which Taskmaster's task generation reliability drops. (Empirical claim, not proven.)
- **Hours are the right currency** — story points, complexity tiers, etc. are not as legible.
- **Most requirements decompose into 1–2 atomic tasks** at the formula's `× 1.5` rate.
- **Users can estimate hours accurately enough** for the taxonomy to be meaningful (if estimates are 2× off, the categorical boundaries blur).
- **Taskmaster MCP/CLI's task-generation behavior** is consistent enough that "16+ tasks struggle" is a stable observation.

### Protected By Interceptions
- **Validator Check 11** (`script.py:411-422`) — rewards taxonomy use, indirectly catching PRDs that omit task breakdown hints.
- **Vague-word penalty** (`script.py:VAGUE_WORDS`) — separately prevents the taxonomy from being applied to vague tasks (a "Small (2-4h): make it fast" requirement would lose to the vague-language penalty even while passing Check 11).

### Composes With Patterns
- **Self-calibrating estimation feedback** (`prd-taskmaster--economic--self-calibrating-estimation-feedback.md`) — the calibration loop is denominated in the same time units as the sizing taxonomy. The two patterns share an economic substrate.
- **Front-loaded spec investment** (`prd-taskmaster--economic--front-loaded-spec-investment.md`) — the taxonomy is part of what makes the spec "investable": it provides a vocabulary for stakeholders to reason about scope.
- **Two-tier PRD template investment** (`prd-taskmaster--economic--two-tier-prd-template-investment.md`) — both templates use the taxonomy at different scaffolding densities.

### Instances Across Frameworks
- **BMAD's epic / story decomposition** uses comparable size-tier thinking (epics → stories) but in narrative units rather than hour-denominated units.
- **OpenSpec's** scenario-based sizing operates at a different granularity (per-scenario rather than per-task).
- **Get-Shit-Done's** task-graph sizing is more dynamic (re-estimates allowed mid-execution) but does not use a hours-based categorical taxonomy.
- **Spec Kit** does not provide explicit task sizing.
- **Claude Code / Superpowers** do not provide task sizing taxonomies.
- The 4-tier hour-denominated taxonomy is somewhat distinctive to PRD-Taskmaster among analyzed frameworks.

### Theory Linkage
This pattern serves the framework's **quality-theory** (atomic well-sized tasks produce reliable agent execution) and **autonomy-theory** (autonomous execution modes — particularly Mode 3's 5-way parallelism — are only safe when tasks are within tractable size ranges). It also reflects a **degradation-profile** assumption: agent capability has a knee around the 16-hour task boundary, beyond which Taskmaster's generation and the agent's execution both degrade.

## Economic Attributes
- **Cost Tier**: low (the taxonomy itself costs nothing; it's a vocabulary and a set of conventions).
- **When to Skip**: The taxonomy is advisory enough that users can write PRDs without using it — but they lose Validator Check 11's 3 points, and they get worse Taskmaster output (per the framework's empirical claim). The XL prohibition is advisory in the validator but mechanically reinforced by Taskmaster's downstream struggles.
- **Tradeoff**: Buys (1) a shared vocabulary across stakeholders and tools, (2) better Taskmaster task generation (per the framework's empirical claim), (3) compatibility with the time-tracking and accuracy-learning infrastructure. Sacrifices (1) expressiveness — hours are a cruder currency than complexity-aware tiers, (2) flexibility — tasks that don't fit the four tiers (e.g., research spikes, design exploration) are awkwardly categorized. Reveals an authorial preference for **legibility over expressiveness**: a coarse but universal vocabulary beats a precise but balkanized one.
