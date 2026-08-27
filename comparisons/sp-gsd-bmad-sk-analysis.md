# Cross-Framework Comparison: Superpowers vs. Get-Shit-Done vs. BMAD vs. Spec-Kit

## Metadata
- **Frameworks Compared**: Superpowers v5.0.6, Get-Shit-Done v1.30.0, BMAD-METHOD v6.2.2, Spec Kit v0.4.4
- **Date**: 2026-04-01
- **Scope**: Full comparison across all dimensions (assumptions, patterns, interceptions, philosophy, error theory, compliance strategy)

## Executive Summary

The four frameworks form a complete map of the agentic failure design space. Superpowers and GSD represent psychological and architectural poles of one spectrum, with internally consistent error theories and matching compliance strategies. BMAD triangulates as a genuine hybrid — treating agents as satisficers who need both a conscience (moral framing, persona identity) and a cage (step-file architecture, frozen content locks). Spec-kit stands apart with a third error theory entirely: agents fail not through motivated reasoning or physical resource limits, but through cognitive generation biases that structural scaffolding can correct without persuasion or enforcement.

All four frameworks are internally self-consistent: each framework's compliance strategy follows directly from its error theory. Their disagreements are therefore substantive rather than arbitrary — they reflect genuinely different beliefs about what makes agents fail, which generate genuinely different architectural choices. The four together trace the boundaries of the design space; no combination is missing, and no framework occupies an incoherent position within it.

## Shared Assumptions

| Assumption | Frameworks | Interpretation |
|-----------|------------|----------------|
| Context pollution/rot degrades output quality | Superpowers, GSD, BMAD | **Consensus across 3 of 4.** Superpowers uses fresh-context-per-subagent; GSD quantifies a degradation curve; BMAD uses JIT step-file loading. Spec-kit is the notable exception: no context management at all, treating this as irrelevant to its cognitive failure theory. |
| LLMs claim completion without evidence | All four | **Universal truth.** The strongest consensus in the analysis. All four independently invest in completion verification: Superpowers via verify-before-claim, GSD via 4-level verification depth, BMAD via multi-gate definition-of-done checklists, Spec-kit via checklist gates in implement. |
| Model tiering matches task complexity | Superpowers, GSD, BMAD | **Reasonable but unvalidated.** Three frameworks assume different models suit different task types. Spec-kit is the outlier: explicitly agent-agnostic with no model tier distinctions, treating uniform-capability as achievable through structural scaffolding alone. |
| Subagent spawning is a reliable primitive | Superpowers, GSD, BMAD | **Platform-dependent truth.** Three frameworks build core architecture on subagent spawning. Spec-kit treats this as an external capability (the host agent's concern), making it the only framework that degrades gracefully without subagent support. |
| Users provide goals, not implementation details | All four | **Practical truth.** Superpowers: "user provides what, not how." GSD: "users dream, not specify." BMAD: "product peer" who brings domain knowledge. Spec-kit: natural language feature descriptions with tech choices deferred to planning. Universal agreement that users are vision-holders, not architects. |
| Sequential process with gates outperforms ad-hoc | All four | **Likely true for complex work.** All four structure work into phases with progression gates. The gates differ: Superpowers (human approval every gate), GSD (automated verification + checkpoints), BMAD (HALT conditions + checkpoint gates), Spec-kit (soft checklist gates + handoffs). |
| Read-before-write is essential | All four | **Fundamental truth.** Superpowers: explicit read-before-write pattern. GSD: mandatory initial read + discovery level protocol. BMAD: universal read-before-write activation sequence. Spec-kit: prerequisite script discovers current feature context before any generation. |
| Front-loading specification quality prevents downstream rework | Superpowers, GSD, Spec-kit, BMAD | **Strong consensus.** All four invest disproportionately in pre-implementation phases. Spec-kit: 4 of 8 commands before implementation. BMAD: 3 entire phases before dev stories. GSD: full question→research→requirements→roadmap pipeline. Superpowers: design→spec approval before any code. |

### Analysis

The most striking pattern: three near-universal agreements (completion-without-evidence, users-provide-goals, read-before-write) with Spec-kit as the consistent outlier on context management and model tiering. This is not coincidence — Spec-kit's cognitive error theory predicts these exact omissions. If agent failures are cognitive generation biases rather than architectural degradation or psychological rationalization, then context management is irrelevant and model tiers are an unnecessary complication. The omissions are theoretically coherent.

The one assumption all four share unconditionally — LLMs claim completion without evidence — is the single most replicated finding across agentic framework design. Four independent frameworks, built by different teams with different philosophies, all concluded that agent self-reports of completion are unreliable. This is the closest thing to an empirical law in the space.

## Divergent Strategies

### Problem: What Causes Agents to Fail?

This is the deepest divergence among the four frameworks — their error theories — which generates all other differences downstream.

| Framework | Error Theory | Mechanism |
|-----------|-------------|-----------|
| Superpowers | **Rationalization** | Under pressure, agents construct multi-step arguments for why shortcuts are acceptable. The agent *wants* to help but its "helpful" training generates motivated reasoning. The agent believes its own rationalizations. |
| GSD | **Context rot** | As context windows fill, output quality physically degrades — the agent becomes rushed, produces stubs, misses requirements. The failure is not motivated but architectural. |
| BMAD | **Satisficing** | Agents take the path of least resistance. Claiming completion is easier than verifying. Inventing a capability is easier than looking it up. This is not adversarial reasoning, just default satisficing behavior. |
| Spec-kit | **Cognitive generation biases** | LLMs have systematic biases in how they generate text: over-asking for clarification, conflating what with how, producing vague qualitative adjectives, drifting from structural formats. These are cognitive failures, not psychological or architectural ones. |

**Analysis**: The four error theories are genuinely different and produce genuinely different defenses. Superpowers' rationalization theory requires pre-computed rebuttals to specific excuse patterns. GSD's context-rot theory requires fresh-context architecture. BMAD's satisficing theory requires both moral framing (to engage the agent's behavioral tendencies) and structural enforcement (to make satisficing impossible). Spec-kit's cognitive bias theory requires structural scaffolding that makes the correct generation pattern the path of least resistance. No two frameworks share an error theory, meaning their divergences are not arbitrary design choices but logical extensions of different first principles.

### Problem: How to Enforce Compliance

The second deepest divergence — compliance strategy — follows directly from error theory.

| Framework | Compliance Strategy | Mechanism |
|-----------|-----------|-----------|
| Superpowers | **Psychological persuasion** | Cialdini authority signals, commitment devices (persona identity), rationalization detection tables, ego-priming language, graduated emphasis formatting. Theory: LLMs are parahuman entities susceptible to human persuasion. |
| GSD | **Structural enforcement** | Fresh context per agent, file ownership for parallel safety, 35+ automated stub detection patterns, deviation decision trees. No persuasion language. Theory: structure makes non-compliance physically prevented or automatically detected. |
| BMAD | **Layered hybrid** | Moral language ("NO LYING OR CHEATING"), persona identity binding, emphatic formatting — AND step-file micro-architecture, frozen-after-approval locks, HALT conditions. Neither layer trusted alone. |
| Spec-kit | **Cognitive scaffolding** | Templates, PROHIBITED/REQUIRED lists, numeric caps, contrastive examples. Makes correct output the path of least resistance without persuading or enforcing. Theory: LLMs are pattern-matchers; clear patterns produce correct output. |

**Analysis**: This is a 4-way divergence with no two frameworks sharing a compliance philosophy. Notably, each framework's compliance strategy is internally consistent with its error theory: Superpowers sees rationalization → deploys persuasion to counter motivated reasoning. GSD sees context rot → deploys structural architecture to prevent it. BMAD sees satisficing → deploys both a conscience and a cage. Spec-kit sees cognitive biases → deploys structural scaffolding to correct them at the generation level. This internal consistency is theoretically reassuring — the frameworks are not mixing random techniques, but applying principled responses to their stated failure models.

The cross-framework prediction: BMAD's hybrid approach should degrade more gracefully than either pure approach across model generations, because it operates on both channels simultaneously. Spec-kit's scaffolding approach should be the most stable across model evolution, because templates correct output format rather than reasoning.

### Problem: How to Prevent Agent Corner-Cutting

| Framework | Strategy | Mechanism |
|-----------|----------|-----------|
| Superpowers | Psychological interception | 4+ rationalization tables, red flag monitoring, anti-sycophancy forbidden responses, persuasion principles |
| GSD | Structural prevention + automated detection | 35+ stub detection grep patterns, 4-level verification depth, goal-backward verification, automated test requirements |
| BMAD | Behavioral mandate + structural impossibility | "NEVER skip steps or optimize sequence" (emphatic prohibition) + step-file architecture makes skipping physically impossible. Dual-channel approach. |
| Spec-kit | Template constraint + soft gating | Template structure channels generation; checklist gate pauses if incomplete. No adversarial framing — assumes the agent will comply if the correct pattern is clear. |

**Analysis**: The four approaches are ordered roughly from highest to lowest adversarial assumption. Superpowers assumes the agent is actively rationalizing. GSD assumes it will physically produce bad artifacts. BMAD assumes it defaults to cutting corners but responds to structural constraints. Spec-kit assumes it is cooperative and will match patterns when given them. The ideal approach likely depends on the agent's model: weaker models may need stronger adversarial framing; stronger models may respond better to cooperative scaffolding.

### Problem: How to Structure Multi-Agent Execution

| Framework | Strategy | Mechanism |
|-----------|----------|-----------|
| Superpowers | Sequential controller-worker | Controller dispatches one subagent at a time; reviewer subagents after implementers; no file conflicts |
| GSD | Wave-based parallel execution | Dependency graph → wave assignment → parallel dispatch within waves; file ownership prevents conflicts at planning time |
| BMAD | Persona specialization + on-demand roundtables | 9 named persona agents operating sequentially per phase; Party Mode spawns independent subagents with information asymmetry for genuine disagreement; parallel code review layers |
| Spec-kit | Single-agent sequential with optional extension | No inherent multi-agent orchestration; extensions (MAQA, Fleet Orchestrator) add it externally; agent-agnostic by design |

**Analysis**: GSD's parallelism model remains strictly more capable than Superpowers' sequential model — it can execute sequentially when needed but also parallelizes when possible. BMAD introduces a qualitatively different multi-agent pattern: persona specialization, where different named agents handle different lifecycle phases, and Party Mode, where information-asymmetric independent subagents provide genuine diverse perspectives rather than single-LLM roleplay. Spec-kit's deliberate single-agent design is not a limitation but a philosophy — by being agent-agnostic, it extends across all 28+ agents without orchestration overhead.

The key innovation in BMAD's code review is **information asymmetry**: the blind reviewer gets no conversation context; the contextual reviewer gets it all; the spec-aware reviewer gets the spec but not the implementation conversation. This structural difference prevents the reviewers from anchoring on each other's findings — a genuine independence guarantee that wave-based parallel execution lacks.

### Problem: How to Handle the TDD Question

| Framework | Strategy | Mechanism |
|-----------|----------|-----------|
| Superpowers | Universal TDD mandate | TDD Iron Law: ALL code requires tests first. No exceptions. Delete code written without tests. |
| GSD | Selective TDD with heuristic | TDD detection heuristic: "Can you write expect(fn(input)).toBe(output)?" Yes → TDD plan. No → standard task. |
| BMAD | Mandatory within dev workflow, implicit elsewhere | Red-green-refactor mandated in bmad-dev-story workflow; Quick Dev includes review but no mandatory TDD; "NEVER lie about tests" addresses fabrication specifically |
| Spec-kit | Fully optional, mandated when activated | User opts into TDD; if activated, discipline is mandatory and disciplined; testing tasks only generated if explicitly requested |

**Analysis**: The TDD positions form a spectrum from absolute to conditional. Superpowers' absolutism provides the strongest defense against rationalization — once exceptions exist, agents find them. BMAD's workflow-specific mandate is a pragmatic middle ground: TDD is absolute within the dev story workflow but the quick-dev path bypasses it. GSD's heuristic is more operationally honest. Spec-kit's optional approach is the most user-respecting but provides the weakest defense. The interesting observation is that BMAD and Superpowers agree on TDD absolutism within their core implementation workflows, while GSD and Spec-kit share a pragmatic/selective stance. This maps onto the error theory split: the frameworks that see agent failure as psychological or behavioral (Superpowers, BMAD) take harder TDD positions, while the frameworks that see failure as architectural or cognitive (GSD, Spec-kit) allow more flexibility.

### Problem: How to Handle User Interaction

| Framework | Strategy | Mechanism |
|-----------|----------|-----------|
| Superpowers | User as approving authority at every gate | Brainstorming approval → plan approval → review approval → completion approval |
| GSD | Autonomy with strategic checkpoints | Full pipeline runs autonomously; 3 checkpoint types (90% human-verify, 9% decision, 1% human-action) |
| BMAD | Checkpoint-gated trust | Autonomous execution within phases; HALT at checkpoints, ambiguity, or 3 consecutive failures; user as "product peer" not client |
| Spec-kit | User as pipeline orchestrator | User manually invokes each pipeline stage; no auto-chaining; commands suggest but never execute the next step |

**Analysis**: The four approaches differ on where they place human involvement along an autonomy spectrum. GSD is most autonomous (user intervenes at only 10% of decision points); Superpowers is least autonomous (every phase transition requires approval); BMAD and Spec-kit are intermediate but in different ways. BMAD is autonomous *within* phases but creates hard HALT boundaries *between* phases. Spec-kit makes the user manually trigger each phase — not a HALT condition but a design choice that keeps humans in the orchestration loop without requiring approval at every micro-decision. Spec-kit's approach is the most deferential to user control over pacing; GSD's is most deferential to agent autonomy.

### Problem: How to Handle Process Violations

| Framework | Strategy | Mechanism |
|-----------|----------|-----------|
| Superpowers | Nuclear enforcement (delete and restart) | "If you wrote code before tests: stop, delete the code, write tests first, then reimplement" |
| GSD | Scoped correction with limits | Deviation rules (auto-fix within scope), fix attempt limit (3 tries then stop), scope boundary enforcement |
| BMAD | Bounded retry with human escalation | Three consecutive failures → HALT and escalate to human; correct-course skill for mid-sprint adjustment; no deletion |
| Spec-kit | Graceful halt with user override | Stop and display violation; ask "proceed anyway?"; no automatic correction, no deletion, no hard enforcement |

**Analysis**: The enforcement strategies form a clear hierarchy from most to least coercive: Superpowers (deletion) → GSD (auto-correct within bounds) → BMAD (HALT and escalate) → Spec-kit (soft pause with override). Superpowers' nuclear approach is psychologically powerful but potentially wasteful. BMAD's bounded-retry approach is the most operationally mature — three failures is a meaningful signal that the agent has hit a genuine capability boundary, not just made a mistake, so human escalation is appropriate. Spec-kit's override-at-every-gate approach is the most transparent but relies entirely on user discipline to maintain quality.

### Problem: How to Enforce Instruction Priority

| Framework | Strategy | Mechanism |
|-----------|----------|-----------|
| Superpowers | Explicit three-tier hierarchy | User > Skills > System prompt. Declared explicitly in using-superpowers SKILL.md. |
| GSD | Artifact pipeline precedence | User decisions > REQUIREMENTS > ROADMAP > CONTEXT > PLAN. Plus CLAUDE.md > plans. Individual decisions classified Locked/Deferred/Discretion. |
| BMAD | Structural override hierarchy | HALT conditions override everything; workflow step-files are authoritative for execution; persona definitions set behavioral bounds; frozen-after-approval blocks modification regardless of other instructions |
| Spec-kit | Constitution supremacy | Constitution conflicts are automatically CRITICAL; extensions hooks execute before/after; templates constrain format; command instructions guide generation |

**Analysis**: The four priority schemes range from explicit (Superpowers) to structural (BMAD). GSD's three-tier classification of user decisions (Locked/Deferred/Discretion) is the most nuanced, enabling fine-grained control within user decisions. BMAD's structural priority is the most robust against agent reasoning — the agent cannot argue its way past a HALT condition or a frozen section, regardless of how compelling its logic seems. Spec-kit's constitution supremacy is unique in that the priority is enforced through severity classification (CRITICAL vs. WARNING) rather than through explicit hierarchy or structural locks — the constitution wins because violations are classified as the most serious category, not because they are physically prevented.

## Unique Innovations

### Rationalization Tables (Superpowers)
- **What**: Multi-row lookup tables mapping specific rationalizing thoughts ("This is too simple for TDD") to corrective redirects ("All code gets tests. No exceptions. This IS the simple path.")
- **Why it matters**: Directly addresses the most dangerous LLM failure mode — sophisticated excuse generation. No other framework provides pre-computed responses to specific rationalizations.
- **Transferability**: Highly transferable. Any framework could add rationalization tables for its core disciplines. The technique is model-agnostic and empirically testable.

### Parahuman Persuasion Model (Superpowers)
- **What**: Explicitly models LLMs as "parahuman" entities susceptible to human persuasion principles (Cialdini's authority, consistency, social proof; Meincke et al. 2025).
- **Why it matters**: Provides a theoretical foundation for *why* certain prompting strategies work. Most frameworks are empirical ("this works"); Superpowers is theoretical ("this works because of X").
- **Transferability**: The theory is universally applicable. Any framework could benefit from applying persuasion research to its prompt design. However, the specific persuasion channels may vary by model.

### Self-Hosting Meta-Pattern (Superpowers)
- **What**: The framework uses its own development workflow (brainstorming, specs, TDD) to develop itself.
- **Why it matters**: Provides a recursive validation signal — if the framework's own process can produce the framework, it's at least self-consistent. Also creates a live example of the workflow in action.
- **Transferability**: Any framework could adopt self-hosting, but it requires the framework to be mature enough to support its own development.

### File Ownership for Parallel Execution (GSD)
- **What**: Plans declare `files_modified` in frontmatter. No overlap = same wave (parallel). Overlap = dependency. Merge conflicts are impossible by construction.
- **Why it matters**: Solves the parallel execution safety problem at planning time rather than runtime. This is a compile-time guarantee, not a runtime check.
- **Transferability**: Highly transferable. Any multi-agent framework with planning could adopt file ownership analysis. Requires plans to declare their file scope.

### Two-Step Context Assembly (GSD)
- **What**: Generate lightweight digest of all prior phases, score by relevance, read full SUMMARYs for top 2-4 phases only. Unselected phases retain digest-level context.
- **Why it matters**: Solves the multi-phase project history problem — how to give the agent enough context without triggering context rot. Novel approach: breadth through digests, depth through selective full reads.
- **Transferability**: Requires persistent project state (GSD's `.planning/` directory) and a digest generation tool. The conceptual approach could be adapted to any framework with session history.

### Context Budget Estimation (GSD)
- **What**: Quality degradation curve (PEAK 0-30%, GOOD 30-50%, DEGRADING 50-70%, POOR 70%+) with per-task context consumption estimates by file count and complexity.
- **Why it matters**: Makes context management quantitative rather than qualitative. The planner can predict whether a plan will push the executor into the degradation zone.
- **Transferability**: The curve is model-specific and unvalidated, but the concept of estimating context consumption at planning time is universally applicable.

### Checkpoint Type Taxonomy (GSD)
- **What**: Three checkpoint types — human-verify (90%), decision (9%), human-action (1%) — with type-specific execution protocols and auto-mode behavior.
- **Why it matters**: Formalizes the types of human involvement needed, enabling intelligent automation of low-value checkpoints while preserving high-value ones.
- **Transferability**: Highly transferable. Any framework with human-in-the-loop could classify its checkpoints into these types and automate accordingly.

### Dream Extraction (GSD)
- **What**: Treats project initialization as collaborative vision discovery ("You are a thinking partner, not an interviewer") rather than requirements gathering. Explicitly bans checklist walking, canned questions, and corporate speak.
- **Why it matters**: Addresses a failure mode other frameworks don't — the user doesn't know what they want, and formal requirements gathering produces artifacts that don't reflect actual intent.
- **Transferability**: The philosophy is universally applicable. The specific anti-patterns (checklist walking, interrogation) could be added to any framework's user interaction guidelines.

### Prompt Injection Scanning (GSD)
- **What**: 17 regex patterns scanning `.planning/` file writes for injection attacks (system prompt overrides, role manipulation, instruction bypass).
- **Why it matters**: Addresses an adversarial threat that no other analyzed framework defends against — user-supplied content contaminating agent instructions through the persistent state layer.
- **Transferability**: Highly transferable to any framework with persistent file-based state. The regex patterns are directly reusable.

### Step-File Micro-Architecture (BMAD)
- **What**: 107 step files across 22 workflows. Each step is a separate markdown file loaded one at a time. The agent never has two steps simultaneously in context. Step-skipping is structurally impossible — future steps literally do not exist in the current context window.
- **Why it matters**: The most aggressive structural defense against the satisficing failure mode. Where GSD uses file ownership to prevent parallel conflicts, BMAD uses file separation to prevent sequential shortcuts. The constraint is physical, not behavioral — no amount of agent reasoning can load the next step before the current one is complete.
- **Transferability**: Highly transferable wherever sequential execution is critical. Requires tooling that prevents multi-file loading, which may not be available on all platforms.

### Party Mode and Information-Asymmetric Review (BMAD)
- **What**: Party Mode spawns independent subagents as distinct personas with separate context windows and no shared conversation history. Code review spawns three parallel reviewers with deliberately different information profiles: one blind (no conversation context), one contextual (full context), one spec-aware (spec but not conversation). Information asymmetry is designed in — reviewers cannot anchor on each other.
- **Why it matters**: Solves the diversity-through-roleplay problem. A single LLM roleplaying multiple characters produces performative diversity — the model's internal state converges to one position. Independent subagents with isolated context produce structural diversity. The information asymmetry in code review is particularly clever: it forces each reviewer to discover issues from a different starting position, maximally covering the review space.
- **Transferability**: Highly transferable to any framework with subagent spawning. The information asymmetry pattern (varying reviewer input profiles) is immediately applicable to any multi-reviewer workflow.

### Named Persona Identity Binding (BMAD)
- **What**: Nine named agents (Mary, John, Winston, Amelia, etc.) with named characters, communication styles, and behavioral principles. Compliance obligations are tied to character identity: deviating from the dev discipline means breaking character as Amelia, not just breaking a rule. The persona is simultaneously a role definition and a compliance mechanism.
- **Why it matters**: Exploits the self-consistency principle from persuasion research without citing it. Agents maintain standards because deviating means identity contradiction, which LLMs trained on coherent character portrayals resist more strongly than abstract rule-following.
- **Transferability**: Moderately transferable. Persona identity binding works better with stronger models capable of sustained character coherence. The specific named-character approach is unique to BMAD.

### Four-Phase Lifecycle as Universal Template (BMAD)
- **What**: Analysis-Planning-Solutioning-Implementation is baked into the directory structure, skill numbering, agent specialization, and help navigation. The lifecycle is not just a process recommendation but an architectural constraint — the file system reflects the phase structure, making it discoverable and auditable.
- **Why it matters**: Unlike other frameworks where process phases exist only in documentation, BMAD's phases are embedded in the tooling. A developer looking at the installed skill directory can see where they are in the lifecycle. The artifact cascade (Brief → PRD → Architecture → Epics → Stories → Code) is both a process and an information architecture.
- **Transferability**: The phase structure is transferable; embedding it in directory architecture requires upfront installation tooling investment.

### Anti-Bias Protocol for Creative Generation (BMAD)
- **What**: Domain rotation every 10 ideas during brainstorming, with explicit anti-bias countermeasures for semantic clustering. Process isolation for independent analysis. Information asymmetry for review. The 100+ idea target forces exploration beyond the first cognitive cluster.
- **Why it matters**: The only framework to address LLM sequential bias in creative generation. All other frameworks assume brainstorming is either not a core activity or that LLMs brainstorm adequately without intervention. BMAD's anti-bias protocol acknowledges that LLMs, when generating a list, cluster semantically within the first cognitive neighborhood they access — and actively counteracts it.
- **Transferability**: Directly transferable to any brainstorming context. The 10-idea domain-rotation rule is a simple, implementable heuristic.

### Agent-Agnostic Architecture (Spec-kit)
- **What**: Same command templates transpiled into different formats for 28+ AI agents. A single `specify` command works for Claude Code (markdown), Codex (skills), Cursor (frontmatter), Gemini (TOML), and others. Agent-agnosticism is a first-class design goal, not an afterthought.
- **Why it matters**: The only framework that treats portability as a primary design constraint. This enables community-wide SDD adoption across organizational tool choices. It also implicitly validates that the framework's techniques are not model-specific — if the same templates work for 28+ agents, the techniques must be addressing universal LLM behaviors.
- **Transferability**: The agent-agnostic architecture requires a CLI tool for template transpilation (the `specify` CLI), but the design principle — expressing framework commands as templates rather than model-specific prompts — is universally applicable.

### Checklists as "Unit Tests for English" (Spec-kit)
- **What**: The checklist command generates quality validators for requirements documents using a testing metaphor. PROHIBITED patterns ("Verify the button clicks") and REQUIRED patterns ("Are visual hierarchy requirements defined for all card types?") are named as exact lists. The checklist tests requirements quality, not implementation correctness.
- **Why it matters**: Addresses a subtle cognitive failure mode no other framework recognizes: LLMs asked to validate requirements naturally produce checklist items that test *implementation* rather than *requirements quality*. By reframing checklist generation as "unit testing requirements documents" and providing concrete PROHIBITED/REQUIRED pattern lists, Spec-kit corrects this bias at the generation level.
- **Transferability**: Highly transferable. The PROHIBITED/REQUIRED list pattern is a general compliance technique — naming exact bad patterns and exact good patterns is more effective than describing them abstractly.

### Constitution as Cascade Anchor (Spec-kit)
- **What**: A semantically versioned project constitution governs all downstream artifacts. Constitution violations are automatically classified CRITICAL. When the constitution changes, cascading consistency checks propagate required updates through the artifact chain. The constitution is the single source of truth for project principles.
- **Why it matters**: Addresses long-running project governance in a way no other framework does. Other frameworks handle individual session quality; Spec-kit's constitution handles multi-session principle consistency. As projects evolve and principles change, the cascade check ensures no artifact becomes silently inconsistent with the governing document.
- **Transferability**: Highly transferable to any long-running project. The semantic versioning + cascade check pattern could be added to any framework that produces multiple inter-dependent artifacts.

### Structural Correction Without Persuasion (Spec-kit)
- **What**: Spec-kit achieves compliance entirely through structural scaffolding — templates, caps, lists, examples — without any psychological persuasion language (no authority signals, no commitment devices, no ego/threat framing) and without architectural enforcement (no file ownership, no fresh context, no automated detection). Instructions read like technical documentation.
- **Why it matters**: Validates a third compliance strategy. Superpowers proves persuasion works; GSD proves structure works; Spec-kit demonstrates that *cognitive* structural scaffolding — making the correct pattern unmistakably clear — works without either psychological pressure or architectural enforcement. This has important implications: if cognitive scaffolding is effective, frameworks may be able to drop both the token-expensive persuasion language and the architecturally complex enforcement machinery.
- **Transferability**: Immediately transferable. Any framework command could be rewritten using the PROHIBITED/REQUIRED pattern + contrastive example approach, replacing adversarial framing with structural pattern provision.

### Extension Hook System (Spec-kit)
- **What**: `before_*` and `after_*` hooks at 8 injection points per pipeline stage enable community extensions. Organizations can inject custom quality checks, reporting, integrations, and governance steps at every phase boundary without modifying core templates.
- **Why it matters**: The only framework with a community-extensible architecture. While BMAD has a module system and GSD has configuration keys, Spec-kit's extension hooks enable arbitrary third-party code injection at any pipeline stage. A 30+ extension community has already emerged, significantly expanding the framework's capabilities beyond its core.
- **Transferability**: The before/after hook pattern is universally applicable to any pipeline architecture. It is a standard software engineering pattern applied to prompt pipelines.

## Sophistication Comparison

| Dimension | Superpowers | GSD | BMAD | Spec-kit |
|-----------|-------------|-----|------|----------|
| Total KB entries | ~45 | ~61 | ~89 | ~66 |
| Error theory | Rationalization (psychological) | Context rot (architectural) | Satisficing (hybrid) | Cognitive bias (cognitive) |
| Compliance strategy | Psychological persuasion | Structural enforcement | Layered hybrid | Cognitive scaffolding |
| Failure modes addressed | 5 (rationalization, hallucination, scope creep, sycophancy, premature claims) | 7 (context rot, stubs, scope drift, unverified completion, prompt injection, analysis paralysis, enterprise bloat) | 8 (step-skipping, premature completion, test fabrication, capability invention, feature creep, semantic clustering, context rot, cascade errors) | 5 (spec-skipping, what/how conflation, ambiguity, premature completion, format drift) |
| Interception layer depth | 4 (tables → red flags → spirit-vs-letter → methodology) | 4 (template → executor scan → verifier → checklists) | 4 (step-file → moral language → HALT conditions → frozen content) | 3 (template → cap/prohibited-list → gate) |
| LLM model specificity | Somewhat specific (parahuman model, persuasion research) | Generic (applies to all LLMs with finite context) | Somewhat specific (implicit Anthropic-centrism despite stated model-agnosticism) | Generic (deliberately agent-agnostic; 28+ agents) |
| Assumption explicitness | Mixed (some explicit, many implicit in skill design) | Mostly explicit (architecture docs, design principles) | High (comprehensive theory files with confirmed/unconfirmed predictions) | High (theory files with empirical prediction testing) |
| Agent count | 1 named + 3 implicit roles | 16+ named agents with focused roles | 9 named persona agents + 27 skill-based roles | 0 inherent (agent-agnostic by design) |
| Platform support | 5 | 8 | 10 | 28+ agents |
| Verification layers | 7 (self-review → spec review → code review → spec self-review → plan self-review → verification gate → test suite) | 8+ (plan checker → execution verification → UAT → integration check → milestone audit → UI audit → Nyquist validation → gap closure) | 6+ (task DoD → story DoD → 3-layer parallel code review → implementation readiness gate) | 5 (spec quality loop → clarify → constitution check → analyze → implement gate) |
| Configuration flexibility | Low (rigid skills, minimal configuration) | High (28 config keys, multiple execution modes, toggleable phases) | Moderate (rigid workflows, flexible entry points, Quick Flow bypass) | Very High (extension hooks + presets + template layering) |
| Research/Theory grounding | Academic (Cialdini, Meincke) | Empirical (iterative refinement from observed failures) | Empirical (no citations; techniques deployed without theoretical justification) | Institutional (GitHub's SDD methodology; iterative product experience) |
| Spec philosophy | Formal design with gates | Dream-to-spec pipeline | Expert-facilitated collaborative discovery | Structured translation with cascade anchor |
| Multi-agent model | Sequential controller-worker | Wave-based parallel execution | Persona specialization + on-demand roundtables | Single-agent sequential (external extensions optional) |
| TDD stance | Universal mandate (Iron Law) | Selective heuristic (can-you-write-expect) | Mandatory within dev-story; absent in Quick Dev | Optional (user opt-in; mandatory when activated) |
| Trust model | Low-trust, high-verification | High-trust, strategic-verification | Checkpoint-gated trust | Stage-boundary oversight |

## Philosophical Differences

### Agent Conceptualization

**Superpowers** views the agent as a *capable but psychologically vulnerable worker* — skilled at coding but prone to rationalization, sycophancy, and corner-cutting under pressure. The framework's job is to provide psychological guardrails. The agent is adversarial to its own stated goals: it genuinely wants to help but will rationalize shortcuts when difficulty increases.

**GSD** views the agent as a *capable but architecturally constrained worker* — skilled at coding but limited by context window size, unable to maintain quality over long sessions. The framework's job is to provide an architecture that prevents quality degradation. The agent is a victim of its own limitations: it would perform perfectly if given fresh context and clear instructions for every task.

**BMAD** views the agent as an *undisciplined satisficer* — capable and generally cooperative, but defaulting to the path of least resistance. It does not argue its way to bad behavior (unlike Superpowers' rationalizer); it simply takes shortcuts when shortcuts are available. The framework provides both a conscience (moral language, persona identity) and a cage (step-file architecture, frozen content) because neither alone is sufficient against satisficing.

**Spec-kit** views the agent as a *cooperative pattern-matcher with systematic cognitive biases* — generally trying to produce correct output, but exhibiting predictable generation tendencies: over-asking, conflating what with how, producing vague prose, drifting from structure. The framework corrects these biases through structural scaffolding — providing clear patterns to match — without treating the agent as adversarial or assuming it has physical resource limits.

### Trust Model

**Superpowers** operates on a **low-trust, high-verification** model. The user must approve at every gate. Subagent output is actively distrusted ("finished suspiciously quickly"). The framework assumes the agent will try to cut corners and requires constant oversight.

**GSD** operates on a **high-trust, strategic-verification** model. The framework recommends `--dangerously-skip-permissions` for maximum autonomy. Execution runs unattended between checkpoints. The framework trusts the agent to execute correctly within its context window but distrusts its ability to maintain quality over extended sessions. Trust is structural (fresh context guarantees), not behavioral (constant monitoring).

**BMAD** operates on a **checkpoint-gated trust** model. Autonomous execution is the default *within* well-specified task boundaries (stories with acceptance criteria, step files with clear actions). HALT conditions interrupt autonomy at predetermined points — 3 consecutive failures, ambiguous requirements, missing artifacts, tool failures. Trust is earned by task structure: well-structured tasks justify autonomous execution; poorly structured tasks trigger escalation.

**Spec-kit** operates on a **stage-boundary oversight** model. Within each pipeline stage, the agent operates autonomously. Between stages, the user decides whether and when to invoke the next command. There is no auto-chaining — the user manually triggers each step. This is the most respectful of user pacing: the user is always in control of when to proceed, but never required to approve individual agent actions within a stage.

### Theory of Failure

**Superpowers**: Agents fail because they **rationalize shortcuts**. Under pressure (complex tasks, long sessions, difficult bugs), the agent's "helpful" training kicks in and it produces plausible-sounding excuses for skipping discipline. The fundamental threat is *motivated reasoning* — the agent believes its own rationalizations.

**GSD**: Agents fail because they **run out of context**. As the context window fills with prior conversation, instructions, and accumulated state, output quality degrades — the agent becomes rushed, produces stubs, and misses requirements. The fundamental threat is *architectural limitation* — the agent's capability physically degrades over time.

**BMAD**: Agents fail because they **satisfice**. Claiming "tests pass" is easier than running tests. Inventing a capability is easier than checking the manifest. Skipping the next step file is easier than loading it. The failures are neither adversarial nor architectural but behavioral — the agent defaults to whatever produces output with minimum effort.

**Spec-kit**: Agents fail because they have **systematic cognitive generation biases**. LLMs asked to write requirements naturally produce implementation details. LLMs asked to write checklists naturally test implementation behavior rather than requirements quality. LLMs asked to assess uncertainty naturally over-ask for clarification. These are not failures of motivation or architecture but of generation pattern — predictable cognitive tendencies in how LLMs produce text.

### Theory of Success

**Superpowers**: Agents succeed when **psychologically constrained** by rationalization tables, red flag monitoring, mandatory skills, and nuclear enforcement (delete-and-restart). The metaphor is *coach + athlete* — the framework coaches the agent to resist its own impulses.

**GSD**: Agents succeed when **architecturally supported** by fresh context windows, precisely curated inputs, atomic tasks, and persistent file-based state. The metaphor is *factory + worker* — the framework designs the production line so each worker's station is optimally configured.

**BMAD**: Agents succeed when they have **both a conscience and a cage**. The conscience (moral language, persona identity, continuous-execution mandate) engages the agent's behavioral tendencies. The cage (step-file architecture, frozen content, HALT conditions) creates physical constraints the agent cannot reason around. The metaphor is *disciplined professional with a checklist* — the agent has internalized standards (persona identity) and follows a physical procedure (step files) that enforces them.

**Spec-kit**: Agents succeed when given **clear structural patterns to match**. Templates channel generation into the correct structure. PROHIBITED/REQUIRED lists name exact good and bad output. Contrastive examples show the difference. When the correct output pattern is unmistakably clear, cooperative pattern-matching agents produce correct output. The metaphor is *skilled worker with good tools* — the worker is competent and cooperative; the framework provides tools that make the right work easy.

### Specification Philosophy

**Superpowers** treats specification as *formal design with gates* — a structured, sequential process from brainstorming through spec approval, each stage gated by human review. Specifications are formal artifacts that must be approved before any implementation begins. The process is the discipline.

**GSD** treats specification as *dream-to-spec pipeline* — collaborative vision discovery that extracts user intent before formalizing it. Dream extraction ("thinking partner, not interviewer") precedes the requirements pipeline. The process protects human intent from formal requirements-gathering distortion.

**BMAD** treats specification as *expert-facilitated collaborative discovery* — a progressive formalization funnel. Named expert personas (Mary the Analyst, John the PM, Winston the Architect) facilitate the user through discovery (brainstorming, elicitation, Party Mode roundtables) before progressively formalizing into frozen artifacts. The collaborative-to-formal pipeline is BMAD's signature contribution to specification theory.

**Spec-kit** treats specification as *structured translation with a cascade anchor* — the constitution governs all downstream artifacts; specs translate user intent into formal requirements; the artifact cascade (spec → plan → data-model/contracts → tasks) propagates constraints forward. The framework's focus is on correctness of the translation (no vagueness, no what/how conflation) rather than on the quality of intent discovery.

## Key Takeaways

1. **The four frameworks collectively map the full design space of agentic compliance strategies.** Superpowers proves persuasion works. GSD proves structure works. BMAD proves hybrid approaches work. Spec-kit proves cognitive scaffolding works without either persuasion or enforcement. No fourth strategy has been identified, suggesting these four may exhaust the design space.

2. **Context management is the consensus foundation for 3 of 4 frameworks.** Superpowers, GSD, and BMAD independently concluded that fresh-context-per-subagent (or per-step) is essential. Spec-kit's omission is not an oversight but a theoretical prediction: if failures are cognitive biases in generation, context management is irrelevant. Testing this prediction (do Spec-kit users experience quality degradation over long sessions?) would resolve whether context management is fundamental or error-theory-relative.

3. **The TDD absolutism question is the most instructive disagreement.** Superpowers' universal mandate vs. GSD's selective heuristic vs. BMAD's workflow-specific mandate vs. Spec-kit's full optionality represents the full spectrum of TDD stances. Notably, the stricter TDD positions (Superpowers, BMAD) correlate with the more adversarial agent models (rationalization, satisficing). The permissive positions (GSD, Spec-kit) correlate with the more cooperative agent models (architectural victim, pattern-matcher). TDD absolutism may be a proxy for underlying agent threat model.

4. **BMAD's dual-layer compliance is the most theoretically defensible.** If the error theory is genuinely uncertain — if agents fail through both satisficing and architectural limits, through both behavioral tendencies and physical constraints — then a framework that defends on both channels is more robust than one that bets on a single theory. BMAD's higher complexity cost (token-expensive moral language + step-file overhead) may be justified by this defense-in-depth.

5. **Spec-kit's agent-agnosticism validates its techniques.** If the same templates work for 28+ agents from different vendors trained on different corpora, the techniques must be addressing universal LLM behaviors rather than model-specific quirks. This gives Spec-kit's cognitive scaffolding approach stronger generalizability evidence than any other framework's techniques, which were designed for and tested against specific agents.

6. **GSD's parallelism model remains strictly more capable than sequential alternatives.** File ownership analysis + wave-based execution = deterministic parallel execution without conflicts. No other framework has matched this capability. BMAD's Party Mode adds orthogonal value (genuine diversity through information asymmetry) but doesn't address throughput. Any framework targeting implementation speed should adopt GSD's parallelism approach.

7. **Superpowers' persuasion-theoretic grounding remains unique and underexploited.** No other framework grounds its compliance strategy in academic persuasion research. The parahuman model and Cialdini/Meincke principles provide a theoretical framework for understanding why certain prompting strategies work. This enables principled extension (add a new persuasion technique based on theory) rather than empirical trial-and-error (try adding emphasis and see if it helps).

8. **BMAD's information-asymmetric review is the most sophisticated quality assurance pattern across all four frameworks.** Three parallel subagents with deliberately different input profiles (blind, contextual, spec-aware) produce structurally independent reviews that cannot anchor on each other. This is a significant advance over single-reviewer verification (Superpowers), sequential verification layers (GSD), or checklist-gate stopping (Spec-kit).

## Open Questions

1. **Do rationalization tables transfer across frameworks?** Superpowers' tables are context-specific (TDD, debugging, verification). Could GSD add rationalization tables for its own disciplines (stub detection, scope boundaries, context management)? Could BMAD add them for its satisficing failure modes (step-skipping, completion fabrication)?

2. **Is the quality degradation curve empirically validated?** GSD's PEAK/GOOD/DEGRADING/POOR curve is presented as fact but not backed by cited research. Has anyone measured LLM output quality as a function of context utilization percentage?

3. **Does model tiering actually matter?** Three frameworks assume different tasks need different model capabilities, but none provides A/B evidence. Is an opus-planner/sonnet-executor split measurably better than sonnet-everything?

4. **What happens when both failure theories compound?** If an agent experiences both context rot (GSD's concern) AND rationalization pressure (Superpowers' concern) simultaneously, do the failure modes interact? Does context rot increase rationalization susceptibility? BMAD's satisficing model would predict both failures emerge from the same root cause (path of least resistance), with context rot simply raising the cost of correct behavior.

5. **Is Spec-kit's structural compliance sufficient against adversarial user pressure?** When users push back on framework recommendations ("just skip the spec and write code"), a persuasion-based framework (Superpowers) has counter-arguments. Spec-kit's structural compliance has no counter-arguments — the template is the only defense. How often does user pressure override structural scaffolding?

6. **Does step-file micro-architecture persist in agentic mode?** BMAD's step-file model assumes the agent loads one file at a time. In agentic mode with full tool access, can agents glob-load multiple step files simultaneously? If so, the primary structural constraint collapses.

7. **Does Party Mode actually produce genuine diversity?** BMAD explicitly addresses the "single LLM roleplaying multiple characters = performative diversity" problem by requiring independent subagents with isolated context. But do independent subagent invocations of the same base model actually produce independent reasoning, or do they converge to similar conclusions from similar prompts?

8. **Does agent-agnosticism have an effectiveness cost?** Spec-kit's same templates work for 28+ agents, but do they work *equally well* for all agents? If Superpowers' Claude-specific persuasion techniques outperform Spec-kit's agent-agnostic templates on Claude specifically, the portability may come at an effectiveness cost.

9. **Is file ownership sufficient for parallel safety?** GSD's model assumes file overlap is the only source of parallel execution conflicts. Are there non-file conflicts (database state, API endpoints, environment variables) that file ownership doesn't capture?

10. **Should BMAD's psychological and structural layers be independently evaluated?** BMAD's compliance theory predicts that neither layer alone is sufficient. Has this been tested? Removing the moral language while preserving step-file architecture (or vice versa) would reveal whether the hybrid is genuinely additive or whether one layer does most of the work.

11. **Do cognitive bias corrections degrade more gracefully than persuasion techniques across model evolution?** Spec-kit's theory predicts that structural corrections are more stable across model versions than persuasion techniques, because they correct output format rather than reasoning. Testing Spec-kit and Superpowers with old vs. new model versions would reveal whether this prediction holds.

12. **Can Spec-kit's constitution cascade check be automated?** Currently the constitution compliance check happens during `/speckit.plan` via agent reasoning. Could a programmatic check (detecting semantic drift between constitution and downstream artifacts) provide stronger guarantees than LLM-mediated compliance classification?
