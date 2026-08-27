# Framework Report: BMAD-METHOD

## Metadata
- **Name**: BMAD-METHOD (Breakthrough Method of Agile AI-driven Development)
- **Version**: 6.2.2
- **Source**: ./BMAD-METHOD (github.com/bmad-code-org/BMAD-METHOD)
- **Date Analyzed**: 2026-03-31
- **Analyzer**: framework-analyzer agent

## Purpose and Philosophy

BMAD is a comprehensive, AI-driven agile development module that provides structured, agent-assisted workflows across the entire software delivery lifecycle. It uses named persona agents (12+ domain experts) and guided multi-step workflows to take projects from brainstorming through deployment. The framework's core philosophy is "Build More Architect Dreams" — human-AI collaboration through specialized agents and facilitated workflows, explicitly positioning itself as amplifying human thinking rather than replacing it.

### Theory of Agent Failure
BMAD believes agents fail primarily through **undisciplined execution**: skipping steps, loading too much context at once, optimizing away process structure, and proceeding without human approval at critical junctures. Secondary failure modes include: generating content when they should facilitate, breaking character mid-session, inventing capabilities not registered in the manifest, and claiming task completion without evidence. The framework's step-file micro-architecture and HALT conditions are direct countermeasures to these failure modes.

### Theory of Agent Success
BMAD believes agents succeed when they: (1) follow disciplined, sequential step-by-step workflows with just-in-time context loading, (2) maintain consistent persona identity throughout sessions, (3) halt at explicit checkpoints for human input, (4) validate completion against multi-point checklists before proceeding, and (5) operate within well-defined role boundaries. Success comes from structured collaboration, not autonomous execution.

### Prescriptive vs. Advisory
**Strongly prescriptive within workflows, advisory at the lifecycle level.** Once a workflow is invoked, the framework is highly rigid — steps cannot be skipped, reordered, or optimized. However, at the lifecycle level, the framework is advisory: Phase 1 (Analysis) is optional, Party Mode is available anytime, and the bmad-help system recommends rather than mandates. The Quick Dev workflow provides a lightweight path that bypasses Phases 1-3 entirely. This creates a dual-layer design: flexible entry points leading to rigid execution paths.

## Structure

### Directory Layout
```
BMAD-METHOD/
├── src/
│   ├── bmm-skills/                    # BMM Module - 32 lifecycle skills
│   │   ├── 1-analysis/                # Phase 1: 8 skills (analyst, research, brief, PRFAQ)
│   │   ├── 2-plan-workflows/          # Phase 2: 6 skills (PM, UX, PRD, validation)
│   │   ├── 3-solutioning/             # Phase 3: 5 skills (architect, epics, readiness)
│   │   ├── 4-implementation/          # Phase 4: 13 skills (dev, QA, SM, sprint, review)
│   │   ├── module.yaml                # Module configuration
│   │   └── module-help.csv            # Skill catalog (32 entries)
│   └── core-skills/                   # 11 utility skills (help, party-mode, reviews, etc.)
├── tools/
│   ├── installer/                     # CLI installation system (30 JS files)
│   │   ├── bmad-cli.js                # Main CLI entry point
│   │   ├── commands/                  # install, uninstall, status
│   │   ├── core/                      # installer.js, manifest.js, config.js
│   │   ├── modules/                   # official-modules.js, custom-modules.js
│   │   ├── ide/                       # Multi-IDE orchestration and templates
│   │   └── bundlers/                  # Web bundling for non-plugin platforms
│   ├── validate-skills.js             # Skill structure validation (30 rules)
│   ├── validate-file-refs.js          # Reference integrity checker
│   ├── validate-doc-links.js          # Documentation link validator
│   ├── skill-validator.md             # Validation rule definitions
│   └── platform-codes.yaml            # IDE platform configuration
├── docs/                              # 85 documentation files
│   ├── tutorials/                     # Getting started
│   ├── how-to/                        # Installation, customization, troubleshooting
│   ├── reference/                     # Agent reference, commands, workflow map
│   ├── explanation/                   # Conceptual deep-dives (party mode, phases)
│   └── fr/, zh-cn/                    # French and Chinese translations
├── test/                              # 11 test files + fixtures
├── .claude-plugin/                    # Claude Code marketplace adapter
├── .augment/                          # Augment IDE adapter
├── .vscode/                           # VS Code settings
├── .github/                           # CI/CD workflows, issue templates
└── website/                           # Astro-based documentation site
```

### Component Inventory

#### Agent Definitions
| File | Name | Purpose |
|------|------|---------|
| `src/bmm-skills/1-analysis/bmad-agent-analyst/SKILL.md` | Mary (Analyst) | Brainstorming, research, product brief, PRFAQ |
| `src/bmm-skills/1-analysis/bmad-agent-tech-writer/SKILL.md` | Paige (Tech Writer) | Documentation, technical communication |
| `src/bmm-skills/2-plan-workflows/bmad-agent-pm/SKILL.md` | John (Product Manager) | PRD creation/validation, epic decomposition |
| `src/bmm-skills/2-plan-workflows/bmad-agent-ux-designer/SKILL.md` | Sally (UX Designer) | UX design, user journey mapping |
| `src/bmm-skills/3-solutioning/bmad-agent-architect/SKILL.md` | Winston (Architect) | Architecture design, implementation readiness |
| `src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md` | Amelia (Developer) | Story execution, TDD, code implementation |
| `src/bmm-skills/4-implementation/bmad-agent-sm/SKILL.md` | Bob (Scrum Master) | Sprint planning, story creation, retrospectives |
| `src/bmm-skills/4-implementation/bmad-agent-qa/SKILL.md` | Quinn (QA Engineer) | Test generation, E2E automation |
| `src/bmm-skills/4-implementation/bmad-agent-quick-flow-solo-dev/SKILL.md` | Barry (Quick Flow Solo Dev) | Rapid solo development workflow |

#### Skills / Capabilities
| File | Name | Type | Purpose |
|------|------|------|---------|
| `src/bmm-skills/2-plan-workflows/bmad-create-prd/` | Create PRD | Rigid (12 steps) | Guided PRD creation with discovery |
| `src/bmm-skills/2-plan-workflows/bmad-validate-prd/` | Validate PRD | Rigid (13 steps) | 13-point quality validation |
| `src/bmm-skills/2-plan-workflows/bmad-edit-prd/` | Edit PRD | Rigid (5 steps) | PRD modifications |
| `src/bmm-skills/2-plan-workflows/bmad-create-ux-design/` | Create UX Design | Rigid | UX design system creation |
| `src/bmm-skills/3-solutioning/bmad-create-architecture/` | Create Architecture | Rigid (8 steps) | ADR-based architecture documentation |
| `src/bmm-skills/3-solutioning/bmad-create-epics-and-stories/` | Create Epics & Stories | Rigid (4 steps) | PRD → epic/story decomposition |
| `src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/` | Check Readiness | Rigid (6 steps) | Cross-document alignment validation |
| `src/bmm-skills/3-solutioning/bmad-generate-project-context/` | Generate Context | Rigid | Project knowledge base generation |
| `src/bmm-skills/4-implementation/bmad-dev-story/` | Dev Story | Rigid (10 steps) | Story implementation with red-green-refactor |
| `src/bmm-skills/4-implementation/bmad-quick-dev/` | Quick Dev | Rigid (5 steps) | Rapid feature implementation with review |
| `src/bmm-skills/4-implementation/bmad-code-review/` | Code Review | Rigid (4 steps) | Multi-layer parallel review with subagents |
| `src/bmm-skills/4-implementation/bmad-sprint-planning/` | Sprint Planning | Rigid (5 steps) | Sprint tracking YAML generation |
| `src/bmm-skills/4-implementation/bmad-sprint-status/` | Sprint Status | Process | Sprint progress reporting |
| `src/bmm-skills/4-implementation/bmad-create-story/` | Create Story | Rigid | Individual user story preparation |
| `src/bmm-skills/4-implementation/bmad-correct-course/` | Correct Course | Process | Mid-sprint course correction |
| `src/bmm-skills/4-implementation/bmad-retrospective/` | Retrospective | Process | Epic/sprint retrospectives |
| `src/bmm-skills/4-implementation/bmad-qa-generate-e2e-tests/` | Generate E2E Tests | Process | E2E test generation |
| `src/core-skills/bmad-help/` | BMad Help | Flexible | Navigation guide with completion detection |
| `src/core-skills/bmad-party-mode/` | Party Mode | Flexible | Multi-agent collaborative discussion |
| `src/core-skills/bmad-brainstorming/` | Brainstorming | Process | Facilitated ideation (100+ idea target) |
| `src/core-skills/bmad-advanced-elicitation/` | Advanced Elicitation | Rigid | Iterative content refinement via methods CSV |
| `src/core-skills/bmad-distillator/` | Distillator | Rigid | Lossless document compression |
| `src/core-skills/bmad-shard-doc/` | Shard Document | Rigid (6 steps) | Markdown document splitting |
| `src/core-skills/bmad-editorial-review-prose/` | Editorial Review (Prose) | Process | Writing quality review |
| `src/core-skills/bmad-editorial-review-structure/` | Editorial Review (Structure) | Process | Document structure optimization |
| `src/core-skills/bmad-review-adversarial-general/` | Adversarial Review | Process | Cynical quality review (min 10 issues) |
| `src/core-skills/bmad-review-edge-case-hunter/` | Edge Case Hunter | Rigid | Exhaustive path enumeration for unhandled cases |

#### Orchestration Mechanisms
| Mechanism | Type | Trigger | Purpose |
|-----------|------|---------|---------|
| Step-file architecture | Structural | Workflow invocation | Sequential micro-step execution with JIT loading |
| HALT conditions | Structural | Error/ambiguity | Block progression on missing data or failures |
| Checkpoint gates | Structural | Step completion | Require human approval before proceeding |
| Persona persistence | Prompt-text | Agent activation | Maintain character across skill invocations |
| Config variable resolution | Init | Installation/activation | Resolve paths, language, user preferences |
| bmad-help navigation | Advisory | User invocation | Phase-aware guidance with completion detection |
| module-help.csv catalog | Config | Help/navigation | Skill dependency graph (after/before fields) |
| Sprint status YAML | State-tracking | Sprint workflows | Story state machine (backlog→ready→in-progress→review→done) |

#### Configuration / Manifests
| File | Purpose |
|------|---------|
| `src/bmm-skills/module.yaml` | Module definition: variables, directories, dependencies |
| `src/bmm-skills/module-help.csv` | Skill catalog with phases, dependencies, outputs |
| `*/bmad-skill-manifest.yaml` | Per-skill metadata: type, name, capabilities, phase, deps |
| `tools/platform-codes.yaml` | IDE platform detection and configuration |
| `tools/skill-validator.md` | 30 validation rules for skill structure |
| `_bmad/config.yaml` (installed) | Project-level config: user, paths, languages |

#### Platform Adapters
| Platform | Files | Notes |
|----------|-------|-------|
| Claude Code | `.claude-plugin/marketplace.json` | Native plugin with 2 skill groups (11 core + 32 BMM) |
| Augment | `.augment/code_review_guidelines.yaml` | Custom reviewers and workflows |
| VS Code | `.vscode/settings.json` | Editor preferences |
| Cursor | `tools/installer/ide/templates/combined/` | CLI-based installation via bundled templates |
| Windsurf | `tools/installer/ide/templates/combined/windsurf-workflow.md` | Single workflow template |
| Kiro | `tools/installer/ide/templates/combined/kiro-*.md` | Agent and workflow templates |
| OpenCode | `tools/installer/ide/templates/combined/opencode-*.md` | Standardized templates |
| Gemini | `tools/installer/ide/templates/combined/gemini-*.toml` | TOML-based config |
| RovoDev | `tools/installer/ide/templates/combined/rovodev.md` | Custom agent templates |
| Antigravity | `tools/installer/ide/templates/combined/antigravity.md` | Template-based definition |

## Key Observations

### Instruction Priority Scheme
BMAD uses a **structural priority scheme** rather than an explicit hierarchy declaration. Priority flows: (1) HALT conditions override everything — workflow stops regardless of other instructions; (2) workflow step-file instructions are authoritative for execution order; (3) agent persona definitions set behavioral boundaries; (4) config variables (communication_language, user_skill_level) constrain output. There is no declared "user instructions override system prompt" hierarchy — instead, checkpoints create natural human override points. Content locked in `<frozen-after-approval>` tags is explicitly read-only, creating a structural priority mechanism.

### Context Management
BMAD's context management strategy is **micro-file architecture with just-in-time loading**. Each workflow step is a separate markdown file; the agent must load exactly one step at a time and never multiple simultaneously. This is the framework's primary defense against context window exhaustion. The `bmad-distillator` skill provides lossless compression for large documents. The `bmad-shard-doc` skill splits large documents into manageable chunks. Party Mode keeps subagent discussion context under 400 words through rolling summarization. Config variables are resolved at install-time and runtime to avoid repeated path construction.

### Quality Assurance Model
Multi-layered quality assurance: (1) **Validation workflows** — PRD validation (13 checkpoints), implementation readiness (6-step cross-document alignment); (2) **Code review** — 3 parallel subagent layers (blind adversarial, edge case hunter, acceptance auditor); (3) **Task-level gates** — 25-item definition-of-done checklist, test-passing requirements, regression checks; (4) **Structural validation** — 30-rule skill validator, file reference validation, documentation link checking; (5) **Review skills** — adversarial review (minimum 10 issues), edge case hunter (exhaustive path enumeration).

### Multi-Agent Architecture
BMAD uses a **persona-based role specialization model**. Each agent is a named character (Mary, John, Winston, etc.) with specific communication style, principles, and capabilities. Agents operate as single-session actors — one agent active at a time, maintaining persona across skill invocations within that session. **Party Mode** is the exception: it spawns multiple agents as independent subagents for roundtable discussions, explicitly requiring genuine disagreement and independent perspectives. The code review workflow also spawns parallel subagent layers with deliberately different input profiles (blind, contextual, spec-aware). There is no persistent multi-agent orchestrator; the user navigates between agents via the bmad-help system.

## Areas for Deep Analysis

### Assumption-Rich Files
- `src/bmm-skills/4-implementation/bmad-agent-dev/SKILL.md` — Assumes TDD, test-passing verification, continuous execution model, persona persistence
- `src/bmm-skills/4-implementation/bmad-dev-story/workflow.md` — Assumes sequential task execution, story file as authoritative source, 3-failure HALT threshold
- `src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md` — Assumes single-goal scoping, token budgets (900-1600), spec loop limits (max 5), frozen-after-approval semantics
- `src/core-skills/bmad-party-mode/SKILL.md` — Assumes subagent independence produces genuine diversity, 400-word context summaries suffice, model tiering for response depth
- `src/core-skills/bmad-brainstorming/SKILL.md` — Assumes anti-bias protocols counter LLM semantic clustering, 100+ ideas before organization
- `src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/workflow.md` — Assumes cross-document traceability, coverage matrices, readiness gates
- `src/core-skills/bmad-help/SKILL.md` — Assumes CSV-based completion detection, phase-dependent navigation, fresh context per skill

### Pattern-Rich Files
- `src/bmm-skills/4-implementation/bmad-dev-story/workflow.md` — Step-file architecture, red-green-refactor, continuous execution, definition-of-done checklists
- `src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md` — Clarify-route-plan-implement-review pipeline, scope validation, token budgets, frozen specs
- `src/bmm-skills/4-implementation/bmad-code-review/workflow.md` — Parallel subagent review layers, finding classification taxonomy, triage workflow
- `src/core-skills/bmad-party-mode/SKILL.md` — Subagent spawning for diversity, rolling context summarization, model-tier matching
- `src/core-skills/bmad-advanced-elicitation/SKILL.md` — Method registry + iterative refinement loop, CSV-driven technique selection
- All workflow.md files — Micro-file architecture, HALT conditions, checkpoint gates, frontmatter state tracking

### Interception-Rich Files
- `src/bmm-skills/4-implementation/bmad-dev-story/workflow.md` — 9 NEVER/ALWAYS rules, 3-failure HALT, task completion gates, regression blocking
- `src/bmm-skills/4-implementation/bmad-quick-dev/workflow.md` — Multi-goal detection, token budget enforcement, spec loop limits (max 5), frozen-after-approval locks
- `src/bmm-skills/4-implementation/bmad-code-review/workflow.md` — Finding classification taxonomy (5 categories), decision-needed resolution gates, diff size warnings
- `src/bmm-skills/3-solutioning/bmad-check-implementation-readiness/workflow.md` — Red flag detection for technical epics, forward dependency detection, severity classification
- All agent SKILL.md files — "DO NOT execute menu items automatically", "DO NOT invent capabilities on the fly"
- `src/core-skills/bmad-brainstorming/SKILL.md` — Anti-bias protocol, semantic clustering countermeasure

## Notes and Caveats
- This analysis covers BMAD-METHOD v6.2.2 (core BMM module only). Extension modules (BMad Builder, Test Architect, Game Dev Studio, Creative Intelligence Suite) are not included.
- The framework supports 10 IDE platforms; this analysis focuses on the core methodology in `src/` rather than platform-specific adaptations in `tools/installer/ide/templates/`.
- Step files (107 total) contain significant methodology detail; only the most critical were read in full. Deeper extraction phases should sample additional step files for implicit assumptions.
- The framework's website and documentation site content was not deeply analyzed beyond the reference docs.
- BMAD uses a modular extension system; some behaviors may differ when additional modules are installed.
