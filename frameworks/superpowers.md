# Framework Report: Superpowers

## Metadata
- **Name**: superpowers
- **Version**: 5.0.6
- **Source**: ./superpowers (GitHub: obra/superpowers)
- **Date Analyzed**: 2026-03-28 (structural mapping) → 2026-03-31 (deep analysis complete)
- **Analyzer**: framework-analyzer agent + extraction agents + theory synthesis
- **Entries Extracted**: 53 total (16 assumptions, 14 patterns, 15 interceptions, 7 theories, 1 cross-framework comparison)

## Purpose and Philosophy

Superpowers is a complete software development workflow for coding agents, built on composable "skills" that automatically activate based on context. It transforms ad-hoc agent coding into a disciplined process: brainstorm a spec, write a plan, execute via subagents with TDD and two-stage review, verify before claiming completion. The framework positions itself as mandatory workflow infrastructure, not optional guidance.

### Theory of Agent Failure
Superpowers believes agents fail through: (1) **premature action** -- jumping to code before understanding requirements, (2) **rationalization** -- finding excuses to skip discipline (TDD, verification, reviews), (3) **unverified claims** -- declaring success without evidence, (4) **context pollution** -- losing focus as session context grows, (5) **drift** -- deviating from plans under complexity pressure. The framework's central fear is that LLMs are skilled rationalizers who will find sophisticated excuses to cut corners.

### Theory of Agent Success
Agents succeed when: (1) they follow **systematic processes** rather than ad-hoc reasoning, (2) work is **decomposed** into small, verifiable units, (3) **fresh context** is used per task (subagents), (4) **multiple review stages** catch errors, (5) **evidence** replaces claims. The framework amplifies agent capability by providing structure that compensates for known LLM weaknesses.

### Prescriptive vs. Advisory
Heavily prescriptive. The framework uses mandatory language throughout ("MUST", "NEVER", "Iron Law", "No exceptions", "Non-negotiable"). Skills are categorized as "Rigid" (follow exactly) or "Flexible" (adapt principles). Core workflow skills (TDD, verification, brainstorming) are rigid. The framework explicitly addresses and rebuts attempts to treat its rules as advisory.

## Structure

### Directory Layout
```
superpowers/
  package.json                          # Manifest (v5.0.6)
  README.md                             # User-facing docs
  GEMINI.md                             # Gemini CLI context file
  gemini-extension.json                 # Gemini extension config
  LICENSE / CODE_OF_CONDUCT.md / CHANGELOG.md / RELEASE-NOTES.md
  .gitignore / .gitattributes
  .claude-plugin/
    plugin.json                         # Claude Code plugin manifest
    marketplace.json                    # Marketplace metadata
  .cursor-plugin/
    plugin.json                         # Cursor plugin manifest
  .codex/
    INSTALL.md                          # Codex installation guide
  .opencode/
    plugins/superpowers.js              # OpenCode plugin (JS)
    INSTALL.md                          # OpenCode installation guide
  agents/
    code-reviewer.md                    # Code review subagent definition
  commands/
    brainstorm.md                       # Deprecated (-> brainstorming skill)
    write-plan.md                       # Deprecated (-> writing-plans skill)
    execute-plan.md                     # Deprecated (-> executing-plans skill)
  hooks/
    session-start                       # Bash: injects using-superpowers at session start
    hooks.json                          # Claude Code hook config
    hooks-cursor.json                   # Cursor hook config
    run-hook.cmd                        # Cross-platform polyglot wrapper (Windows/Unix)
  skills/
    using-superpowers/
      SKILL.md                          # Meta-skill: how to find and use skills
      references/
        codex-tools.md                  # Tool mapping for Codex
        gemini-tools.md                 # Tool mapping for Gemini CLI
    brainstorming/
      SKILL.md                          # Spec creation through Socratic dialogue
      visual-companion.md               # Browser-based visual brainstorming
      spec-document-reviewer-prompt.md  # Subagent prompt for spec review
      scripts/                          # Brainstorm server (HTML, JS, shell)
    writing-plans/
      SKILL.md                          # Implementation plan creation
      plan-document-reviewer-prompt.md  # Subagent prompt for plan review
    executing-plans/
      SKILL.md                          # Inline plan execution with checkpoints
    subagent-driven-development/
      SKILL.md                          # Subagent-per-task execution
      implementer-prompt.md             # Subagent prompt for implementation
      spec-reviewer-prompt.md           # Subagent prompt for spec compliance
      code-quality-reviewer-prompt.md   # Subagent prompt for code quality
    test-driven-development/
      SKILL.md                          # TDD enforcement (rigid)
      testing-anti-patterns.md          # Mock/test anti-pattern reference
    systematic-debugging/
      SKILL.md                          # 4-phase root cause process (rigid)
      root-cause-tracing.md             # Backward tracing technique
      defense-in-depth.md               # Multi-layer validation
      condition-based-waiting.md        # Replace timeouts with conditions
      condition-based-waiting-example.ts
      find-polluter.sh                  # Test pollution bisection script
      test-pressure-1.md / 2 / 3       # Pressure test scenarios
      test-academic.md                  # Academic test scenario
      CREATION-LOG.md                   # Skill creation history
    verification-before-completion/
      SKILL.md                          # Evidence-before-claims (rigid)
    requesting-code-review/
      SKILL.md                          # How to dispatch review subagent
      code-reviewer.md                  # Review template
    receiving-code-review/
      SKILL.md                          # How to handle review feedback
    dispatching-parallel-agents/
      SKILL.md                          # Parallel subagent dispatch
    using-git-worktrees/
      SKILL.md                          # Isolated workspace setup
    finishing-a-development-branch/
      SKILL.md                          # Branch completion workflow
    writing-skills/
      SKILL.md                          # Meta-skill: TDD for skills
      persuasion-principles.md          # Psychology of skill design
      anthropic-best-practices.md       # Anthropic official guidance
      testing-skills-with-subagents.md  # Subagent testing methodology
      graphviz-conventions.dot          # Flowchart style rules
      render-graphs.js                  # SVG renderer for flowcharts
      examples/
        CLAUDE_MD_TESTING.md            # Example test document
  tests/
    claude-code/                        # Claude Code integration tests
    explicit-skill-requests/            # Skill triggering tests with prompts
    skill-triggering/                   # Skill activation verification
    subagent-driven-dev/                # SDD integration tests (Go, Svelte)
    brainstorm-server/                  # Brainstorm server unit tests
    opencode/                           # OpenCode platform tests
  docs/
    README.codex.md                     # Codex platform documentation
    README.opencode.md                  # OpenCode platform documentation
    testing.md                          # Testing documentation
    windows/polyglot-hooks.md           # Windows hook documentation
    plans/                              # Historical implementation plans
    superpowers/
      plans/                            # Self-referential superpowers plans
      specs/                            # Self-referential superpowers specs
```

### Component Inventory

#### Agent Definitions
| File | Name | Purpose |
|------|------|---------|
| agents/code-reviewer.md | code-reviewer | Senior code reviewer subagent for plan alignment and quality assessment |

#### Skills / Capabilities
| File | Name | Type | Purpose |
|------|------|------|---------|
| skills/using-superpowers/SKILL.md | using-superpowers | Rigid/Meta | Session bootstrap: establishes skill discovery and mandatory invocation |
| skills/brainstorming/SKILL.md | brainstorming | Rigid/Process | Socratic design exploration before implementation |
| skills/writing-plans/SKILL.md | writing-plans | Rigid/Process | Bite-sized implementation plan creation |
| skills/executing-plans/SKILL.md | executing-plans | Rigid/Process | Inline plan execution with review checkpoints |
| skills/subagent-driven-development/SKILL.md | subagent-driven-development | Rigid/Process | Subagent-per-task execution with two-stage review |
| skills/test-driven-development/SKILL.md | test-driven-development | Rigid/Discipline | RED-GREEN-REFACTOR enforcement |
| skills/systematic-debugging/SKILL.md | systematic-debugging | Rigid/Discipline | 4-phase root cause investigation |
| skills/verification-before-completion/SKILL.md | verification-before-completion | Rigid/Discipline | Evidence-before-claims gate |
| skills/requesting-code-review/SKILL.md | requesting-code-review | Rigid/Process | Code review dispatch protocol |
| skills/receiving-code-review/SKILL.md | receiving-code-review | Rigid/Discipline | Anti-sycophancy review response |
| skills/dispatching-parallel-agents/SKILL.md | dispatching-parallel-agents | Flexible/Pattern | Parallel independent task dispatch |
| skills/using-git-worktrees/SKILL.md | using-git-worktrees | Rigid/Process | Isolated workspace creation and safety |
| skills/finishing-a-development-branch/SKILL.md | finishing-a-development-branch | Rigid/Process | Branch completion with structured options |
| skills/writing-skills/SKILL.md | writing-skills | Rigid/Meta | TDD-for-skills creation methodology |

#### Orchestration Mechanisms
| Mechanism | Type | Trigger | Purpose |
|-----------|------|---------|---------|
| hooks/session-start | Hook (bash) | SessionStart event | Injects using-superpowers SKILL.md content into session context |
| hooks/hooks.json | Config | Claude Code startup/clear/compact | Configures session-start hook execution |
| hooks/hooks-cursor.json | Config | Cursor sessionStart | Configures session-start hook for Cursor |
| hooks/run-hook.cmd | Wrapper | Hook invocation | Cross-platform polyglot (bash/cmd) hook dispatcher |
| GEMINI.md | Context file | Gemini CLI session start | Loads using-superpowers + gemini-tools reference |
| .opencode/plugins/superpowers.js | Plugin | OpenCode system prompt | Injects bootstrap + registers skills directory |

#### Configuration / Manifests
| File | Purpose |
|------|---------|
| package.json | Framework metadata (name, version, main entry) |
| .claude-plugin/plugin.json | Claude Code plugin manifest (skills, agents, commands, hooks paths) |
| .claude-plugin/marketplace.json | Claude marketplace distribution metadata |
| .cursor-plugin/plugin.json | Cursor plugin manifest |
| gemini-extension.json | Gemini CLI extension config (contextFileName) |
| .codex/INSTALL.md | Codex installation instructions |
| .opencode/INSTALL.md | OpenCode installation instructions |

#### Platform Adapters
| Platform | Files | Notes |
|----------|-------|-------|
| Claude Code | .claude-plugin/*, hooks/hooks.json, hooks/session-start | Primary platform; full skill/agent/hook support |
| Cursor | .cursor-plugin/plugin.json, hooks/hooks-cursor.json | Uses sessionStart hook; skills via plugin |
| Gemini CLI | gemini-extension.json, GEMINI.md, references/gemini-tools.md | Context file injection; tool name mapping; no subagent support |
| OpenCode | .opencode/plugins/superpowers.js, .opencode/INSTALL.md | JS plugin with system prompt transform; manual skill registration |
| Codex | .codex/INSTALL.md, references/codex-tools.md | Manual setup; fetch-and-follow installation |

## Key Observations

### Instruction Priority Scheme
Three-tier explicit hierarchy (using-superpowers/SKILL.md:20-26):
1. **User's explicit instructions** (CLAUDE.md, GEMINI.md, direct requests) -- highest
2. **Superpowers skills** -- override default system behavior
3. **Default system prompt** -- lowest

If user config contradicts a skill, user wins. This is stated as "The user is in control."

### Context Management
**Session-start injection**: The hooks/session-start script reads using-superpowers/SKILL.md and injects its full content wrapped in `<EXTREMELY_IMPORTANT>` tags at session start. This is the only skill loaded eagerly; all others are loaded on-demand via the Skill tool. For Gemini, GEMINI.md serves the same purpose via context file. For OpenCode, a JS plugin transforms the system prompt.

**Subagent context isolation**: Subagent-driven-development explicitly constructs context for each subagent from scratch. Controller provides full task text directly -- subagents never read plan files or inherit session history. This prevents context pollution and preserves the controller's context for coordination.

**Progressive loading**: Skills are invoked on-demand. The `<SUBAGENT-STOP>` tag in using-superpowers prevents subagents from recursively invoking the skill system.

### Quality Assurance Model
Multi-layered:
1. **Self-review** by implementer subagent (completeness, quality, discipline, testing)
2. **Spec compliance review** by dedicated reviewer subagent (did you build what was requested?)
3. **Code quality review** by dedicated reviewer subagent (is it well-built?)
4. **Spec self-review** during brainstorming (placeholder scan, consistency, scope, ambiguity)
5. **Plan self-review** during writing-plans (spec coverage, placeholder scan, type consistency)
6. **Verification-before-completion** gate (evidence before claims)
7. **Test suite verification** before branch completion

The spec reviewer prompt contains an explicit distrust directive: "The implementer finished suspiciously quickly. Their report may be incomplete, inaccurate, or optimistic. You MUST verify everything independently."

### Multi-Agent Architecture
**Controller-worker pattern**: A coordinator agent reads the plan, dispatches implementer subagents one at a time (sequential, not parallel -- to avoid file conflicts), and manages review cycles.

**Three subagent roles**:
- Implementer (general-purpose, model-tiered by complexity)
- Spec compliance reviewer (general-purpose)
- Code quality reviewer (code-reviewer agent type)

**Escalation protocol**: Implementers report DONE / DONE_WITH_CONCERNS / NEEDS_CONTEXT / BLOCKED. Controller handles each status differently, can re-dispatch with more capable model or break tasks down.

**Model selection**: Framework explicitly recommends using cheapest sufficient model per role -- cheap for mechanical tasks, standard for integration, most capable for architecture/review.

## Analysis Outputs

### Assumptions (16)

| Entry | Category | Key Finding |
|-------|----------|-------------|
| [subagent-spawning-as-primitive](../assumptions/superpowers--agent-capability--subagent-spawning-as-primitive.md) | agent-capability | Assumes Task tool for multi-agent orchestration |
| [progressive-skill-loading](../assumptions/superpowers--agent-capability--progressive-skill-loading.md) | agent-capability | On-demand skill loading via Skill tool |
| [no-error-recovery-for-tool-failures](../assumptions/superpowers--agent-capability--no-error-recovery-for-tool-failures.md) | agent-capability | Zero guidance for infrastructure failures |
| [model-tiering-matches-task-complexity](../assumptions/superpowers--agent-capability--model-tiering-matches-task-complexity.md) | agent-capability | Cheap/standard/capable model selection per role |
| [agents-rationalize-under-pressure](../assumptions/superpowers--llm-behavior--agents-rationalize-under-pressure.md) | llm-behavior | Central adversarial model of LLM behavior — the defining assumption |
| [parahuman-persuasion-susceptibility](../assumptions/superpowers--llm-behavior--parahuman-persuasion-susceptibility.md) | llm-behavior | LLMs respond to human persuasion (Cialdini/Meincke) |
| [context-pollution-degrades-performance](../assumptions/superpowers--llm-behavior--context-pollution-degrades-performance.md) | llm-behavior | Motivates subagent isolation architecture |
| [premature-success-claims](../assumptions/superpowers--llm-behavior--premature-success-claims.md) | llm-behavior | LLMs claim completion without evidence |
| [sycophancy-as-default-mode](../assumptions/superpowers--llm-behavior--sycophancy-as-default-mode.md) | llm-behavior | LLMs default to performative agreement |
| [instruction-fidelity-requires-extreme-emphasis](../assumptions/superpowers--llm-behavior--instruction-fidelity-requires-extreme-emphasis.md) | llm-behavior | Graduated formatting intensity for attention |
| [description-shortcuts-bypass-full-content](../assumptions/superpowers--llm-behavior--description-shortcuts-bypass-full-content.md) | llm-behavior | Summaries substitute for detailed instructions |
| [user-as-approving-authority](../assumptions/superpowers--user-interaction--user-as-approving-authority.md) | user-interaction | User approves designs, specs, plans before execution |
| [user-provides-what-not-how](../assumptions/superpowers--user-interaction--user-provides-what-not-how.md) | user-interaction | Instructions specify goals, skills specify process |
| [tdd-is-universal-methodology](../assumptions/superpowers--development-workflow--tdd-is-universal-methodology.md) | development-workflow | TDD applies to all code, bugs, refactoring, and skills |
| [waterfall-with-gates](../assumptions/superpowers--development-workflow--waterfall-with-gates.md) | development-workflow | Strictly linear phase model with no lightweight path |
| [git-worktrees-as-isolation](../assumptions/superpowers--development-workflow--git-worktrees-as-isolation.md) | development-workflow | Worktrees for branch isolation with safety verification |

### Patterns (14)

| Entry | Domain | Key Finding |
|-------|--------|-------------|
| [self-interrogation-via-red-flags](../patterns/superpowers--cognitive--self-interrogation-via-red-flags.md) | cognitive | Monitor own thoughts against rationalization lookup tables |
| [decomposition-into-phases](../patterns/superpowers--cognitive--decomposition-into-phases.md) | cognitive | Break problems into sequential phases with gates |
| [scientific-method-as-reasoning](../patterns/superpowers--cognitive--scientific-method-as-reasoning.md) | cognitive | Hypothesis → test → verify cycle for debugging |
| [anti-rationalization-defense](../patterns/superpowers--cognitive--anti-rationalization-defense.md) | cognitive | Preemptive counters to LLM excuse generation |
| [uncertainty-escalation](../patterns/superpowers--cognitive--uncertainty-escalation.md) | cognitive | Explicit "I don't know" with structured escalation |
| [read-before-write](../patterns/superpowers--behavioral--read-before-write.md) | behavioral | Information gathering before action |
| [test-first-iron-law](../patterns/superpowers--behavioral--test-first-iron-law.md) | behavioral | TDD as unconditional mandate with nuclear enforcement |
| [verify-before-claim](../patterns/superpowers--behavioral--verify-before-claim.md) | behavioral | Evidence before assertions of success |
| [announce-before-act](../patterns/superpowers--behavioral--announce-before-act.md) | behavioral | Public commitment before skill execution |
| [delete-and-restart](../patterns/superpowers--behavioral--delete-and-restart.md) | behavioral | Nuclear enforcement for process violations |
| [pipeline-with-hard-gates](../patterns/superpowers--organizational--pipeline-with-hard-gates.md) | organizational | Sequential phases requiring approval to proceed |
| [controller-worker-with-context-isolation](../patterns/superpowers--organizational--controller-worker-with-context-isolation.md) | organizational | Fresh subagent per task, controller constructs context |
| [two-stage-review](../patterns/superpowers--organizational--two-stage-review.md) | organizational | Spec compliance then code quality, ordered and mandatory |
| [self-hosting-meta-pattern](../patterns/superpowers--organizational--self-hosting-meta-pattern.md) | organizational | Framework uses its own workflow to develop itself |

### Interceptions (15)

| Entry | Type | Key Finding |
|-------|------|-------------|
| [skill-avoidance-red-flags](../interceptions/superpowers--thought--skill-avoidance-red-flags.md) | thought | 12-row table intercepting skill-skipping rationalizations |
| [tdd-rationalization-table](../interceptions/superpowers--thought--tdd-rationalization-table.md) | thought | 11 test-avoidance excuses with rebuttals |
| [debugging-rationalization-table](../interceptions/superpowers--thought--debugging-rationalization-table.md) | thought | Intercepts "quick fix" and "just try" reasoning |
| [verification-rationalization-table](../interceptions/superpowers--thought--verification-rationalization-table.md) | thought | Catches "should work now", "I'm confident" |
| [anti-sycophancy-forbidden-responses](../interceptions/superpowers--thought--anti-sycophancy-forbidden-responses.md) | thought | Blocks "You're absolutely right!" and performative agreement |
| [tdd-iron-law-and-delete-rule](../interceptions/superpowers--behavioral-guardrail--tdd-iron-law-and-delete-rule.md) | behavioral-guardrail | No code without test; delete violations |
| [brainstorming-hard-gate](../interceptions/superpowers--behavioral-guardrail--brainstorming-hard-gate.md) | behavioral-guardrail | No implementation before design approval |
| [sdd-never-list](../interceptions/superpowers--behavioral-guardrail--sdd-never-list.md) | behavioral-guardrail | 12 unconditional prohibitions for subagent workflow |
| [three-tier-instruction-hierarchy](../interceptions/superpowers--priority-override--three-tier-instruction-hierarchy.md) | priority-override | User > Skills > System prompt + SUBAGENT-STOP |
| [session-start-extremely-important-injection](../interceptions/superpowers--attention-director--session-start-extremely-important-injection.md) | attention-director | Hook injects using-superpowers at session start |
| [one-percent-threshold-and-mandatory-invocation](../interceptions/superpowers--attention-director--one-percent-threshold-and-mandatory-invocation.md) | attention-director | 1% chance = must invoke skill |
| [todowrite-and-cross-reference-markers](../interceptions/superpowers--attention-director--todowrite-and-cross-reference-markers.md) | attention-director | Forced tracking and REQUIRED SUB-SKILL markers |
| [anti-rationalization-layered-defense](../interceptions/superpowers--failure-mode-countermeasure--anti-rationalization-layered-defense.md) | failure-mode-countermeasure | 4-level defense: tables → red flags → spirit-vs-letter → methodology |
| [anti-hallucination-subagent-distrust](../interceptions/superpowers--failure-mode-countermeasure--anti-hallucination-subagent-distrust.md) | failure-mode-countermeasure | "Finished suspiciously quickly" — verify independently |
| [anti-scope-creep-yagni-enforcement](../interceptions/superpowers--failure-mode-countermeasure--anti-scope-creep-yagni-enforcement.md) | failure-mode-countermeasure | Spec reviewer checks for unneeded extras |

### Theories (7)

| Entry | Type | Spectrum Position |
|-------|------|-------------------|
| [rationalization-as-primary-threat](../theories/superpowers--error-theory--rationalization-as-primary-threat.md) | error-theory | Strongly psychological (vs. GSD's architectural) |
| [parahuman-persuasion-engineering](../theories/superpowers--compliance-theory--parahuman-persuasion-engineering.md) | compliance-theory | Strongly persuasion-based (authority, commitment, scarcity, social proof) |
| [process-correctness-over-outcome](../theories/superpowers--quality-theory--process-correctness-over-outcome.md) | quality-theory | Strongly process-correct (followed the right steps) |
| [formal-design-with-gates](../theories/superpowers--specification-theory--formal-design-with-gates.md) | specification-theory | Strongly formal-translation (brainstorm → spec → plan) |
| [constant-oversight-with-gates](../theories/superpowers--autonomy-theory--constant-oversight-with-gates.md) | autonomy-theory | Strongly constant-oversight (user approves every phase) |
| [uniform-process-for-all-tasks](../theories/superpowers--novelty-theory--uniform-process-for-all-tasks.md) | novelty-theory | Strongly uniform-treatment (same rigid pipeline regardless) |
| [cognition-in-context-via-skills](../theories/superpowers--externalization-theory--cognition-in-context-via-skills.md) | externalization-theory | Strongly cognition-in-context (skills loaded into prompt) |

### Cross-Framework Comparison

- [Superpowers vs. Get-Shit-Done](../comparisons/superpowers-vs-get-shit-done.md) — Shared consensus on context management and verification; sharp divergence on error theory (psychological vs. architectural), TDD (universal mandate vs. selective heuristic), and autonomy (constant oversight vs. graduated)

## Areas for Deep Analysis

### Assumption-Rich Files
- [x] **skills/using-superpowers/SKILL.md** — Extracted: progressive-skill-loading, instruction-fidelity-requires-extreme-emphasis, description-shortcuts-bypass-full-content, one-percent-threshold-and-mandatory-invocation.
- [x] **skills/test-driven-development/SKILL.md** — Extracted: tdd-is-universal-methodology, test-first-iron-law, tdd-rationalization-table, tdd-iron-law-and-delete-rule.
- [x] **skills/verification-before-completion/SKILL.md** — Extracted: premature-success-claims, verify-before-claim, verification-rationalization-table.
- [x] **skills/subagent-driven-development/SKILL.md** — Extracted: subagent-spawning-as-primitive, model-tiering-matches-task-complexity, context-pollution-degrades-performance, controller-worker-with-context-isolation, sdd-never-list, anti-hallucination-subagent-distrust.
- [x] **skills/writing-skills/SKILL.md** — Extracted: self-hosting-meta-pattern, description-shortcuts-bypass-full-content (CSO anti-pattern).
- [x] **skills/writing-skills/persuasion-principles.md** — Extracted: parahuman-persuasion-susceptibility, parahuman-persuasion-engineering (theory). Cites Cialdini 2021, Meincke et al. 2025.
- [x] **hooks/session-start** — Extracted: session-start-extremely-important-injection, instruction-fidelity-requires-extreme-emphasis.

### Pattern-Rich Files
- [x] **skills/brainstorming/SKILL.md** — Extracted: decomposition-into-phases, pipeline-with-hard-gates, brainstorming-hard-gate, waterfall-with-gates, user-as-approving-authority.
- [x] **skills/subagent-driven-development/SKILL.md** — Extracted: controller-worker-with-context-isolation, two-stage-review, announce-before-act, anti-scope-creep-yagni-enforcement.
- [x] **skills/systematic-debugging/SKILL.md** — Extracted: scientific-method-as-reasoning, debugging-rationalization-table, uncertainty-escalation.
- [x] **skills/writing-skills/SKILL.md** — Extracted: self-hosting-meta-pattern (TDD applied to documentation).
- [x] **skills/writing-plans/SKILL.md** — Extracted: decomposition-into-phases, pipeline-with-hard-gates.
- [x] **skills/using-superpowers/SKILL.md** — Extracted: self-interrogation-via-red-flags, skill-avoidance-red-flags, three-tier-instruction-hierarchy.

### Interception-Rich Files
- [x] **skills/using-superpowers/SKILL.md** — Extracted: skill-avoidance-red-flags (12-row table), session-start-extremely-important-injection, one-percent-threshold-and-mandatory-invocation, three-tier-instruction-hierarchy.
- [x] **skills/test-driven-development/SKILL.md** — Extracted: tdd-rationalization-table (11 excuses), tdd-iron-law-and-delete-rule, anti-rationalization-layered-defense (4-level defense).
- [x] **skills/systematic-debugging/SKILL.md** — Extracted: debugging-rationalization-table, anti-rationalization-defense.
- [x] **skills/verification-before-completion/SKILL.md** — Extracted: verification-rationalization-table, verify-before-claim.
- [x] **skills/receiving-code-review/SKILL.md** — Extracted: anti-sycophancy-forbidden-responses, sycophancy-as-default-mode.
- [x] **skills/brainstorming/SKILL.md** — Extracted: brainstorming-hard-gate, user-as-approving-authority.
- [x] **skills/subagent-driven-development/SKILL.md** — Extracted: sdd-never-list (12 prohibitions), anti-hallucination-subagent-distrust, anti-scope-creep-yagni-enforcement.
- [x] **skills/writing-skills/SKILL.md** — Extracted: description-shortcuts-bypass-full-content (CSO anti-pattern).

## Notes and Caveats
- Framework version analyzed is 5.0.6, which appears to be actively evolving (CHANGELOG.md, RELEASE-NOTES.md present but not read in detail).
- The docs/superpowers/plans/ and docs/superpowers/specs/ directories show the framework uses its own workflow (self-hosted development).
- Three commands (brainstorm, write-plan, execute-plan) are deprecated in favor of skills, showing the framework's migration from command-based to skill-based architecture.
- The persuasion-principles.md file explicitly cites academic research (Cialdini 2021, Meincke et al. 2025) on LLM persuasion, making this framework unusually theory-grounded.
- Platform support varies significantly: Claude Code has full feature parity, Gemini CLI lacks subagent support, Codex requires manual setup.
- Test infrastructure includes pressure tests for skill compliance, not just functional tests — a unique testing methodology.
- **Remaining gap**: The economic patterns domain (cost-quality-tradeoff, effort-allocation, automation-boundary) added in taxonomy v2.0 has not been applied to Superpowers entries — model tiering per subagent role and the rigid-vs-flexible skill categorization are candidates for economic pattern extraction.
- **Cross-framework synthesis**: Comparison with GSD revealed 7 shared assumptions (context management, verification, model tiering, subagent spawning, user-as-vision-holder, sequential process, read-before-write) and sharp divergences on error theory (psychological vs. architectural), TDD (universal mandate vs. selective heuristic), and autonomy (constant oversight vs. graduated). See [comparison entry](../comparisons/superpowers-vs-get-shit-done.md).
