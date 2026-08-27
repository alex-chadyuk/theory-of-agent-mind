# Theory: Intent Translation Is Separated Into Front-Loaded Discovery and Committed Execution

## Metadata
- **Framework**: Claude Code
- **Theory Type**: specification-theory
- **Spectrum Position**: mode-dependent hybrid — strongly collaborative-discovery in plan mode, strongly formal-translation in auto mode; the framework encodes both theories and provides user-controlled switching between them
- **Date Extracted**: 2026-04-01

## The Theory

Claude Code holds an implicit theory that intent translation is a two-stage problem that requires different cognitive modes for each stage, and that conflating them produces poor outcomes. In the discovery stage, the agent and user need to jointly surface requirements, surface ambiguities, and reach shared understanding of what will be built. This stage benefits from questions, alternatives, and negotiation — it is fundamentally collaborative. In the translation stage, the agent executes against an approved understanding with maximum autonomy, exercising judgment on unspecified details without seeking further clarification. This stage benefits from committed execution without re-opening discovery. The framework's core design choice is to separate these stages into distinct operating modes (plan mode for discovery, auto mode for committed translation) rather than blending them into a single interaction model. The insight: the worst outcome is an agent that intermingles discovery and execution — partly planning, partly implementing, partly asking questions — because this produces partial implementations that preempt the plan, casual approvals that commit the user to approaches they haven't reviewed, and an interaction that is neither a coherent planning conversation nor a coherent execution. The mode lock (plan mode prevents any edits; auto mode skips plan mode entirely unless asked) enforces the separation structurally. Auto mode is not just "faster plan mode" — it is a declaration that discovery is complete and translation can proceed on reasonable assumptions.

## Spectrum Positioning

### The Spectrum
`collaborative-discovery` ←——————→ `formal-translation`

Collaborative-discovery: the agent and user jointly explore the problem space to surface requirements. The agent asks questions, proposes alternatives, negotiates scope. Specification emerges from dialogue.

Formal-translation: the user specifies intent; the agent translates it into execution without requiring clarification. The agent fills gaps through judgment and escalates only when genuinely necessary.

### This Framework's Position

Claude Code occupies both ends of the spectrum simultaneously, with mode configuration as the selector. This is not fence-sitting — it is a structural claim that both modes are appropriate for different contexts, and that the user (not the framework) should choose which applies to a given task.

**Plan mode (collaborative-discovery endpoint)**: The 5-phase workflow (understand, explore with parallel agents, design with parallel perspective agents, review, present) is a fully developed collaborative discovery architecture. Phase 1 explicitly mandates: "Don't make large assumptions about user intent." The AskUserQuestion tool is the canonical mechanism for surfacing ambiguity. The plan file is the externalized artifact that captures the discovered specification. ExitPlanMode is the structured handoff from discovery to translation — the user approves the plan before any execution begins. The hard lock (MUST NOT edit any files during plan mode, "supercedes any other instructions") enforces that the discovery phase cannot bleed into translation.

**Auto mode (formal-translation endpoint)**: "Execute immediately. Make reasonable assumptions and proceed on low-risk work. Minimize interruptions. Prefer action over planning. Do not enter plan mode unless the user explicitly asks." This is a pure formal-translation stance: the user's intent is treated as sufficient specification; the agent fills gaps through judgment; discovery is not front-loaded. The "expect course corrections" instruction is the mechanism for handling misinterpretation — corrections arrive as the work progresses, not as questions before it starts.

**Default mode (moderate hybrid)**: The default mode sits between the endpoints. The user-provides-high-level-intent assumption applies: the agent interprets "change methodName to snake case" as an instruction to find and rename the method in the codebase, not to respond with "method_name." The agent disambiguates through SE-focused interpretation rather than questions, while still pausing for confirmation on irreversible or high-impact actions.

**The critical asymmetry**: Plan mode is opt-in (user must activate it); auto mode is also opt-in (user must activate it); default mode is the baseline. This means the framework's default is neither pure discovery nor pure translation — it is a judgment-based hybrid where the agent decides how much clarification is needed based on task complexity and reversibility.

**The "never delegate understanding" principle as anti-pattern for the discovery-translation boundary**: In the multi-agent planning workflow, the coordinator must synthesize before delegating — it cannot transfer raw context to a sub-agent and let the sub-agent perform the discovery. Understanding must be completed at the coordinator level before the translation task is delegated. This is a structural enforcement of the separation: discovery happens in the coordinator's phase, translation happens in the worker's phase, and the delegation boundary is the plan file.

### What the Opposite Would Look Like

A pure **collaborative-discovery** framework would require explicit specification before any implementation begins. Every task would be preceded by a structured requirements discovery process; no action would be taken until the user had approved the specification. There would be no auto mode, no "make reasonable assumptions," no "when in doubt, start coding." Every gap in user intent would require a question, not a judgment.

A pure **formal-translation** framework would accept user intent as-is and translate it to execution without any discovery mechanism. There would be no plan mode, no AskUserQuestion tool, no "don't make large assumptions." The agent would fill all gaps through judgment, and the user's only feedback mechanism would be post-hoc correction. Specification-following frameworks that require complete formal specs before accepting a task are an alternative — translate the spec, not the intent.

## Evidence

### Assumptions Explained

- **`claude-code--user-interaction--users-provide-high-level-intent-not-complete-specs`** — The baseline assumption: users express goals, not specifications. This assumption is the foundation for why both discovery and translation modes are needed. If users provided complete specs, formal-translation would always be appropriate. Because they don't, the framework needs both collaborative-discovery (for complex tasks where gaps matter) and formal-translation (for tasks where the agent's reasonable assumptions are good enough).

- **`claude-code--development-workflow--plan-phase-improves-implementation-quality`** — The assumption that front-loaded discovery produces better implementations. The theory explains this: plan mode invests in resolving ambiguities before execution, so the translation phase executes against a richer, more validated specification. The implementation quality improvement is the payoff for the discovery investment.

- **`claude-code--llm-behavior--instruction-scope-does-not-generalize`** — The assumption that past authorization does not extend to future similar actions. This assumption constrains the formal-translation mode: even in auto mode, the agent cannot infer that "fix the authentication bug" authorizes refactoring the surrounding code. The scope of the user's intent must be interpreted conservatively in the translation phase.

- **`claude-code--user-interaction--auto-mode-reasonable-assumptions-are-well-defined`** — The formal-translation mode's key assumption: that "reasonable assumptions" is a well-defined category the agent can reliably identify. Without this assumption, auto mode cannot function — the translation phase depends on the agent knowing which gaps can be filled by judgment and which require escalation.

### Patterns Explained

- **`claude-code--cognitive--phase-gated-decomposition`** — The 5-phase plan mode structure is the discovery mode's process architecture. The gate between Phase 4 (clarification) and Phase 5 (ExitPlanMode) is the formal handoff from discovery to translation: the plan must be approved before implementation begins. The phase-gated structure enforces the discovery/translation separation.

- **`claude-code--cognitive--never-delegate-understanding`** — The principle that coordinators must synthesize before delegating encodes the discovery/translation boundary in the multi-agent architecture. The discovery phase happens at the coordinator level; the translation task that workers receive must already have the understanding embedded. Sub-agents receive specifications, not ambiguous intents.

- **`claude-code--organizational--modular-system-prompt-pipeline`** — The modular prompt assembly system allows the framework to deliver different intent-translation models depending on mode. Plan mode loads the 5-phase collaborative discovery workflow; auto mode loads the formal-translation instructions; default mode loads the moderate hybrid. The modularity is what makes mode-switching architecturally clean.

- **`claude-code--organizational--artifact-cascade-in-planning`** — The artifact cascade (Explore findings → plan file → worker prompts, verbatim copy) operationalizes the discovery-to-translation handoff. The plan file is the externalized specification produced by discovery and consumed by translation. The "copied verbatim" requirement ensures fidelity: the translation phase receives the specification exactly as the discovery phase produced it, without interpretive drift across the handoff.

- **`claude-code--cognitive--multi-perspective-plan-agents`** — In the discovery phase, parallel Plan agents design from different perspectives. This is collaborative-discovery extended to the agent level: multiple viewpoints surface alternatives and risks before committing to a translation approach. The synthesis before ExitPlanMode is the discovery phase's completion signal.

### Interceptions Explained

- **`claude-code--behavioral-guardrail--plan-mode-hard-lock`** — The plan mode hard lock enforces the separation of discovery and translation structurally. "MUST NOT make any edits (except the plan file), run any non-readonly tools, or otherwise make any changes to the system." Without the hard lock, the discovery phase would bleed into implementation — "helpful" pre-implementation while planning. The hard lock makes the phases discrete and non-overlapping.

- **`claude-code--priority-override--plan-mode-supersedes-all-instructions`** — The "supercedes any other instructions you have received" claim ensures that prior user instructions authorizing execution (e.g., from auto mode activation) cannot bypass the discovery phase once it has been entered. This is a priority claim at the discovery/translation boundary: discovery must complete before translation begins, regardless of prior authorizations.

- **`claude-code--thought--auto-mode-assumption-preemption`** — Auto mode's instruction to "prefer action over planning — when in doubt, start coding" is an explicit preemption of the discovery mode's default toward clarification-seeking. The interception fires at the point where the agent might enter plan mode unsolicited, redirecting it toward translation instead.

- **`claude-code--failure-mode-countermeasure--scope-matching-rule`** — In the translation phase, the scope-matching rule ("Authorization stands for the scope specified, not beyond") constrains how the agent fills gaps. The agent exercises judgment within the scope of the user's intent, not beyond it. This rule is the translation phase's self-limitation: the agent translates what was specified, exercises judgment within the specified scope, and escalates when genuinely outside the scope.

## Explanatory Power

### What This Theory Predicts

1. **Mode switching must be user-initiated, not agent-initiated**: If the agent could self-select between discovery and translation modes based on its own assessment of ambiguity, it would resolve ambiguity through translation whenever possible (because translation is cheaper). The framework should require explicit user activation of plan mode to prevent this. Confirmed: "Do not enter plan mode unless the user explicitly asks."

2. **The discovery/translation boundary should be a structured handoff, not a gradual transition**: If the handoff is gradual (the agent starts implementing while still planning), the discovery phase is undermined. The framework should enforce a binary transition point. Confirmed: ExitPlanMode is the only valid approval mechanism; text questions like "Is this plan okay?" are prohibited.

3. **The translation phase should fill gaps through judgment, not through questions**: In formal-translation mode, ambiguity resolution through questions is a discovery-mode behavior that contradicts the translation stance. The framework should bias toward "make a reasonable assumption" over "ask for clarification" in auto mode. Confirmed: "Minimize interruptions — Prefer making reasonable assumptions over asking questions for routine decisions."

4. **Delegation in multi-agent workflows should transfer specifications, not ambiguous intents**: If coordinators delegate understanding tasks to workers (send them ambiguous intents to figure out), the discovery phase has not completed before translation began. The framework should require that worker prompts are fully specified. Confirmed: "Never delegate understanding," "brief the agent like a smart colleague who just walked into the room."

### Predictions Confirmed

- Plan mode's ExitPlanMode-only approval mechanism and hard lock on implementation confirm the binary discovery/translation separation.
- Auto mode's explicit rejection of plan mode unless user-requested confirms the user-controlled mode switching.
- "Never delegate understanding" and the verbatim-copy requirement for worker prompts confirm the discovery/translation handoff architecture in multi-agent workflows.

### Predictions Not Yet Tested

- **Does the mode boundary actually prevent discovery from bleeding into translation?** The plan mode hard lock prevents implementation during planning, but the reverse bleed (treating translation as still-incomplete discovery by seeking clarification in auto mode) is harder to enforce structurally. Testing whether auto mode agents exhibit significantly lower clarification-seeking behavior than default-mode agents would validate the mode separation's behavioral effectiveness.

## Cross-Framework Comparison

| Framework | Spectrum Position | Key Evidence |
|-----------|------------------|--------------|
| Superpowers | Strongly collaborative-discovery | Extensive pre-implementation specification; design document required before any implementation; multi-stage gate process from concept to execution |
| Get-Shit-Done | Strongly formal-translation | Dream-to-spec pipeline converts user intent directly to executable plans; minimal ongoing clarification; agent fills gaps through plan generation |
| Claude Code | Mode-controlled hybrid | Explicit modes for each endpoint (plan mode = collaborative-discovery, auto mode = formal-translation); user controls which applies; hard lock enforces mode separation |

## Interactions With Other Theories

**Error Theory**: The specification theory's mode separation prevents the premature-action error (the first of the framework's ten named failure modes). The hard lock in plan mode is the structural solution to the psychological failure of "I know how to solve this so planning feels redundant." The two theories work together: the error theory diagnoses premature action; the specification theory structures the process to prevent it.

**Quality Theory**: The specification theory's discovery phase and the quality theory's adversarial verification phase bracket the implementation. Discovery validates what to build; verification validates what was built. The specification theory's claim that plans improve implementation quality and the quality theory's claim that first-pass output is presumptively incorrect are in tension — if discovery resolves all ambiguities, why assume the output will be wrong? The resolution: discovery improves structural correctness (the right thing is being built), while the quality theory addresses behavioral correctness (the thing was built correctly). Both are needed.

**Compliance Theory**: The plan mode hard lock (a structural compliance mechanism) is what enforces the discovery/translation separation. Without the structural prohibition on editing during plan mode, the "supercedes all other instructions" claim would be just another persuasion mechanism. The specification theory depends on the compliance theory's structural prohibition register.

**Autonomy Theory**: The specification theory's auto mode (formal-translation) is the same mechanism as the autonomy theory's graduated autonomy (auto mode configuration). The two theories converge on auto mode from different angles: specification theory says it's the formal-translation stance; autonomy theory says it's the high-autonomy configuration. The same mode satisfies both theories' requirements.

**Externalization Theory**: The plan file is the externalized artifact that operationalizes the discovery/translation handoff. Without an external plan file, the handoff would depend on the agent's context window carrying the discovered specification from planning to execution — unreliable across context boundaries and invisible to the user. The externalization infrastructure makes the specification theory's mode separation mechanically tractable.
