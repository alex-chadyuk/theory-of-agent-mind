# Framework Report: Spec Kit

## Metadata
- **Name**: Spec Kit (specify-cli)
- **Version**: 0.4.4.dev0
- **Source**: ./spec-kit (GitHub: github/spec-kit)
- **Date Analyzed**: 2026-03-31
- **Analyzer**: framework-analyzer agent

## Purpose and Philosophy

Spec Kit is GitHub's open-source toolkit for Spec-Driven Development (SDD) — a methodology that inverts the traditional code-first development model by making specifications the primary artifact from which implementations are generated. The framework provides a CLI tool (`specify`) that bootstraps projects with templates, scripts, and slash commands that guide AI coding agents through a structured specification-to-implementation pipeline. It supports 28+ AI agents across CLI-based and IDE-based platforms.

### Theory of Agent Failure
Spec Kit believes agents fail when they:
1. **Skip the specification phase** and jump straight to implementation ("vibe coding")
2. **Conflate what with how** — prematurely introducing implementation details into specifications
3. **Leave ambiguity unresolved** — producing specs with vague terms like "fast" or "robust" that lack measurable criteria
4. **Produce stubs and incomplete work** — claiming completion without full implementation
5. **Drift from constitutional principles** — violating project governance without justification

The framework guards against these through template constraints, checklists, and a multi-phase pipeline with explicit quality gates.

### Theory of Agent Success
Spec Kit believes agents succeed when they:
1. **Follow a structured pipeline** — constitution → specify → clarify → plan → tasks → implement
2. **Maintain separation of concerns** — specs describe WHAT, plans describe HOW
3. **Work from templates** — constraining LLM output into productive structures
4. **Resolve ambiguity explicitly** — using [NEEDS CLARIFICATION] markers with bounded questioning
5. **Enable independent testability** — each user story can be implemented and verified independently

### Prescriptive vs. Advisory
**Moderately prescriptive with advisory extensions.** The core pipeline (specify → plan → tasks → implement) is a fixed sequence with hard gates (constitution checks, prerequisite verification). However, the framework is advisory about:
- Testing approach (TDD is optional, not mandatory)
- Discovery depth (clarify is "recommended before planning" but skippable)
- Quality checklists (separate command, user-initiated)
- Extensions and presets (fully customizable)

This is notably less rigid than Superpowers (which mandates TDD) and less autonomous than Get-Shit-Done (which has deviation rules for independent agent action).

## Structure

### Directory Layout
```
spec-kit/
├── .devcontainer/          # Dev container configuration
├── .github/                # GitHub workflows and release scripts
├── AGENTS.md               # Agent integration guide (for AI agents reading the repo)
├── CHANGELOG.md            # Release history
├── CODE_OF_CONDUCT.md      # Community guidelines
├── CONTRIBUTING.md          # Contribution guidelines
├── LICENSE                 # MIT License
├── README.md               # Primary documentation (~64KB)
├── SECURITY.md             # Security policy
├── SUPPORT.md              # Support resources
├── TESTING.md              # Testing guide for contributors
├── docs/                   # Documentation site (DocFX)
│   ├── index.md
│   ├── installation.md
│   ├── local-development.md
│   ├── quickstart.md
│   └── upgrade.md
├── extensions/             # Extension system
│   ├── EXTENSION-API-REFERENCE.md
│   ├── EXTENSION-DEVELOPMENT-GUIDE.md
│   ├── EXTENSION-PUBLISHING-GUIDE.md
│   ├── EXTENSION-USER-GUIDE.md
│   ├── README.md
│   ├── RFC-EXTENSION-SYSTEM.md
│   ├── catalog.community.json
│   ├── catalog.json
│   ├── selftest/
│   └── template/
├── media/                  # Images and media assets
├── newsletters/            # Project newsletters
├── presets/                # Preset system
│   ├── ARCHITECTURE.md
│   ├── PUBLISHING.md
│   ├── README.md
│   ├── catalog.community.json
│   ├── catalog.json
│   ├── scaffold/
│   └── self-test/
├── pyproject.toml          # Python project manifest
├── scripts/                # Shell scripts for workflow automation
│   ├── bash/
│   │   ├── check-prerequisites.sh
│   │   ├── common.sh
│   │   ├── create-new-feature.sh
│   │   ├── setup-plan.sh
│   │   └── update-agent-context.sh
│   └── powershell/
│       ├── check-prerequisites.ps1
│       ├── common.ps1
│       ├── create-new-feature.ps1
│       ├── setup-plan.ps1
│       └── update-agent-context.ps1
├── spec-driven.md          # SDD methodology deep-dive (~25KB)
├── spec-kit.code-workspace # VS Code workspace file
├── src/                    # CLI source code
│   └── specify_cli/
│       ├── __init__.py     # Main CLI entry point + AGENT_CONFIG
│       ├── agents.py       # Agent metadata
│       ├── extensions.py   # Extension management
│       ├── integrations/   # Platform-specific integrations
│       └── presets.py      # Preset management
├── templates/              # Core SDD templates and commands
│   ├── agent-file-template.md
│   ├── checklist-template.md
│   ├── constitution-template.md
│   ├── plan-template.md
│   ├── spec-template.md
│   ├── tasks-template.md
│   ├── vscode-settings.json
│   └── commands/           # Slash command prompt templates
│       ├── analyze.md
│       ├── checklist.md
│       ├── clarify.md
│       ├── constitution.md
│       ├── implement.md
│       ├── plan.md
│       ├── specify.md
│       ├── tasks.md
│       └── taskstoissues.md
└── tests/                  # Test suite
    ├── hooks/
    ├── integrations/
    ├── test_agent_config_consistency.py
    ├── test_ai_skills.py
    ├── test_branch_numbering.py
    ├── test_check_tool.py
    ├── test_core_pack_scaffold.py
    ├── test_cursor_frontmatter.py
    ├── test_extension_skills.py
    ├── test_extensions.py
    ├── test_merge.py
    ├── test_presets.py
    └── test_timestamp_branches.py
```

### Component Inventory

#### Agent Definitions
| File | Name | Purpose |
|------|------|---------|
| AGENTS.md | Agent Integration Guide | Documents how to add new agent support; serves as AI-readable context for the repo itself |
| templates/agent-file-template.md | Agent Context Template | Template for generating agent-specific context files (CLAUDE.md, GEMINI.md, etc.) |

Note: Spec Kit does not define agent personas or behavioral rules directly. Instead, it generates slash command prompt files that are loaded by external AI agents. The framework is agent-agnostic by design.

#### Skills / Capabilities
| File | Name | Type | Purpose |
|------|------|------|---------|
| templates/commands/constitution.md | /speckit.constitution | Process | Create/update project governing principles |
| templates/commands/specify.md | /speckit.specify | Process | Create feature specification from natural language |
| templates/commands/clarify.md | /speckit.clarify | Process | Structured ambiguity resolution (max 5 questions) |
| templates/commands/plan.md | /speckit.plan | Process | Generate technical implementation plan |
| templates/commands/tasks.md | /speckit.tasks | Process | Break plan into dependency-ordered tasks |
| templates/commands/implement.md | /speckit.implement | Process | Execute all tasks phase by phase |
| templates/commands/analyze.md | Process | Read-only | Cross-artifact consistency analysis |
| templates/commands/checklist.md | /speckit.checklist | Flexible | Generate custom quality checklists ("unit tests for English") |
| templates/commands/taskstoissues.md | /speckit.taskstoissues | Integration | Convert tasks to GitHub issues |

#### Orchestration Mechanisms
| Mechanism | Type | Trigger | Purpose |
|-----------|------|---------|---------|
| Shell scripts (bash/powershell) | Script | Invoked by commands via {SCRIPT} | Branch creation, prerequisite checking, plan setup, agent context updates |
| Extension hooks (before_*/after_*) | Hook | Before/after each SDD phase | Allow extensions to inject pre/post processing at every pipeline stage |
| Handoffs (YAML frontmatter) | Trigger | Command completion | Suggest next command in pipeline (e.g., specify → plan → tasks) |
| Template resolution stack | Init | Runtime template lookup | Layered override: project-local > presets > extensions > core |
| Constitution checks | Gate | During /speckit.plan | Verify plan compliance with project principles |

#### Configuration / Manifests
| File | Purpose |
|------|---------|
| pyproject.toml | Python package manifest, test configuration, bundled asset mapping |
| .specify/init-options.json | Stores initialization options (branch numbering strategy) |
| .specify/extensions.yml | Extension hook registry for before/after hooks |
| .specify/memory/constitution.md | Project-specific governing principles |
| extensions/catalog.json | Organization-curated extension catalog |
| extensions/catalog.community.json | Community extension catalog |
| presets/catalog.json | Organization-curated preset catalog |
| presets/catalog.community.json | Community preset catalog |
| templates/vscode-settings.json | VS Code workspace settings template |

#### Platform Adapters
| Platform | Files | Notes |
|----------|-------|-------|
| 28+ AI agents | src/specify_cli/__init__.py (AGENT_CONFIG) | Each agent has specific directory conventions, command formats (Markdown/TOML), argument patterns ($ARGUMENTS/{{args}}) |
| Bash/zsh | scripts/bash/*.sh | Unix shell scripts for automation |
| PowerShell | scripts/powershell/*.ps1 | Windows/cross-platform automation |
| GitHub Copilot | src/specify_cli/integrations/copilot/ | Copilot-specific context update scripts |
| Codex CLI | N/A | Uses --ai-skills flag; commands become agent skills instead of slash commands |

## Key Observations

### Instruction Priority Scheme
The framework has an implicit priority hierarchy:
1. **Constitution** — "non-negotiable" (analyze.md: "Constitution conflicts are automatically CRITICAL")
2. **Extension hooks** — mandatory hooks execute automatically; optional hooks are suggested
3. **Template structure** — templates constrain output format and required sections
4. **Command instructions** — the prompt text within each slash command
5. **User input** — "You MUST consider the user input before proceeding"

Note: There is no explicit three-tier instruction hierarchy like Superpowers. The constitution's authority is established through the plan command's constitution check gate and the analyze command's severity classification.

### Context Management
- **No session-start injection** — unlike Superpowers or GSD, there are no hooks that inject context at conversation start
- **Progressive loading via scripts** — each command runs a prerequisite script that discovers the current feature context (FEATURE_DIR, SPEC_FILE, etc.)
- **Template-guided output** — templates constrain LLM output rather than loading extensive context
- **Agent context files** — the update-agent-context.sh script maintains agent-specific context files (CLAUDE.md, GEMINI.md, etc.) with project-specific technology information
- **Constitution as persistent memory** — .specify/memory/constitution.md serves as durable project principles

### Quality Assurance Model
1. **Specification quality checklist** — auto-generated during /speckit.specify with validation loop (max 3 iterations)
2. **NEEDS CLARIFICATION markers** — bounded at max 3 per spec; forces explicit ambiguity handling
3. **Structured clarification** — /speckit.clarify performs taxonomy-based coverage scan with max 5 questions
4. **Constitution check gate** — plan must pass constitution compliance before proceeding
5. **Cross-artifact analysis** — /speckit.analyze performs read-only consistency check across spec, plan, and tasks
6. **Custom checklists** — /speckit.checklist generates "unit tests for English" to validate requirements quality
7. **Checklist gate in implement** — /speckit.implement checks all checklists before proceeding; stops if incomplete
8. **Extension hooks** — before/after hooks at every phase boundary enable additional quality gates

### Multi-Agent Architecture
Spec Kit does **not** use multi-agent orchestration internally. It is designed to work with a single AI agent at a time. However:
- The **handoffs** mechanism in command frontmatter suggests the next command to run, creating a guided pipeline
- The **/speckit.plan** command mentions "dispatch research agents" for Phase 0 research, but this relies on the host agent's sub-agent capability (e.g., Claude Code's Agent tool)
- Extensions like MAQA and Fleet Orchestrator add multi-agent capabilities externally
- The framework is architecturally **agent-agnostic** — the same templates work across 28+ agents

## Areas for Deep Analysis

### Assumption-Rich Files
- **templates/commands/specify.md** (lines 96-310): Heavy assumptions about LLM behavior with NEEDS CLARIFICATION limits, "reasonable defaults" guidance, success criteria guidelines. Rich in implicit assumptions about what agents will and won't do without constraints.
- **templates/commands/clarify.md** (lines 36-184): Detailed ambiguity taxonomy assumes LLMs can perform structured coverage scans. The "Impact * Uncertainty" heuristic and recommendation system assume sophisticated reasoning.
- **templates/commands/implement.md** (lines 1-202): Assumes agent can execute multi-phase implementation, handle TDD, manage ignore files across 12+ technology stacks.
- **spec-driven.md** (lines 1-200): Core philosophy document with strong assumptions about the future of software development and the power inversion from code-first to spec-first.
- **templates/commands/checklist.md** (lines 1-299): The "unit tests for English" concept embeds deep assumptions about LLMs' ability to reason about requirements quality vs. implementation testing.

### Pattern-Rich Files
- **templates/commands/tasks.md** (lines 136-204): Task generation rules encode organizational patterns (phase structure, user-story-based decomposition, parallel execution markers).
- **templates/tasks-template.md** (lines 1-252): MVP-first, incremental delivery, parallel team strategy patterns.
- **templates/commands/plan.md** (lines 107-160): Pipeline pattern with phased execution (Phase 0: Research → Phase 1: Design & Contracts).
- **templates/commands/constitution.md** (lines 1-85): Consistency propagation checklist pattern — constitution changes cascade to all dependent templates.
- **templates/spec-template.md** (lines 1-129): User story prioritization with independent testability pattern.
- **scripts/bash/create-new-feature.sh** (lines 1-350): Branch naming conventions, auto-numbering, git workflow patterns.

### Interception-Rich Files
- **templates/commands/specify.md** (lines 100-115, 252-310): NEEDS CLARIFICATION limits (max 3), "reasonable defaults" list, success criteria quality gates (technology-agnostic enforcement), forbidden implementation details in specs.
- **templates/commands/checklist.md** (lines 193-206, 268-299): PROHIBITED patterns list (verify/test/confirm/check), REQUIRED patterns list — direct thought interception for LLM output quality.
- **templates/commands/analyze.md** (lines 99-125): Constitution authority override ("automatically CRITICAL"), severity heuristic.
- **templates/commands/clarify.md** (lines 91-101): Question limit (max 5), Impact * Uncertainty prioritization, "never reveal future queued questions."
- **templates/commands/implement.md** (lines 54-80): Checklist gate — stops execution if checklists incomplete.
- **templates/commands/taskstoissues.md** (lines 28-34): Safety guardrails against creating issues in wrong repositories.

## Notes and Caveats
- Spec Kit is from **GitHub** (Microsoft), making it notable as an official institutional framework for AI-driven development
- The framework is still in active development (version 0.4.4.dev0)
- The extension ecosystem is vibrant (30+ community extensions) and significantly expands the framework's capabilities beyond its core
- The framework deliberately avoids prescribing a specific AI model or vendor — it works with 28+ agents
- Unlike Superpowers and GSD, Spec Kit does not include session-start hooks or attention-directing injection mechanisms. Its influence is primarily through template design and command structure
- The framework's test suite focuses on CLI scaffolding correctness, not on LLM behavioral testing
- Spec Kit is unique among analyzed frameworks in being **agent-agnostic** — the same command templates are transpiled into different formats for different agents
