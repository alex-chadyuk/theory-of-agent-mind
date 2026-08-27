# Assumption: Agents Possess Multi-Technology Code Comprehension Sufficient for Project Setup

## Metadata
- **Framework**: spec-kit
- **Category**: agent-capability
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: templates/commands/implement.md
- **Lines**: 96-136
- **Quote**:
> **Detection & Creation Logic**:
> - Check if Dockerfile* exists or Docker in plan.md -> create/verify .dockerignore
> - Check if .eslintrc* exists -> create/verify .eslintignore
> [...]
> **Common Patterns by Technology** (from plan.md tech stack):
> - **Node.js/JavaScript/TypeScript**: `node_modules/`, `dist/`, `build/`, `*.log`, `.env*`
> - **Python**: `__pycache__/`, `*.pyc`, `.venv/`, `venv/`, `dist/`, `*.egg-info/`
> [... 12+ technology stacks listed ...]

### Supporting Evidence
- **File**: templates/commands/implement.md, lines 143-148 -- Phase-by-phase execution requires understanding code dependencies, parallel markers, and file-based coordination across any technology stack.
- **File**: templates/commands/implement.md, lines 150-155 -- "Follow TDD approach: Execute test tasks before their corresponding implementation tasks" assumes agents understand testing patterns for any technology.
- **File**: templates/commands/specify.md, lines 116 -- "Create measurable, technology-agnostic outcomes" implies the agent can reason about quality criteria independently of technology choice.

## The Assumption

Spec Kit assumes that AI agents can comprehend and correctly set up projects across 14+ explicitly listed technology stacks (Node.js, Python, Java, C#/.NET, Go, Ruby, PHP, Rust, Kotlin, C++, C, Swift, R, plus Docker/Terraform/Kubernetes). The implement command provides technology-specific ignore file patterns and expects the agent to detect which technologies are in use, create appropriate configurations, and execute implementation tasks using the correct idioms for each stack. No fallback or simplified path exists for technology stacks the agent may not handle well.

## Why This Is an Assumption

LLM code comprehension varies significantly by language and framework. Models typically perform well on Python and JavaScript (high training data representation) but may struggle with less common languages like R, Swift, or Rust (lower representation). The framework treats all 14+ stacks as equally implementable, providing the same level of guidance (ignore file patterns) without acknowledging that agent competence varies by technology. A framework with a different assumption might warn users about known weak spots, provide more detailed guidance for less common stacks, or recommend specific agents for specific technologies.

## Implications

This assumption means the framework provides a uniform but shallow technology setup experience. The ignore file patterns serve as a minimal viability check -- if the agent can at least create the right gitignore for a technology, it likely has basic comprehension. However, the real test comes during implementation task execution, where the agent must generate idiomatic code. Users working in less common technology stacks may experience significantly lower quality output without any framework-level warning or mitigation.

## Dependencies and Conflicts

### Depends On
- The agent's underlying LLM has sufficient training data for the target technology
- Technology-specific patterns in the template are correct and comprehensive
- The agent can detect technology presence from file extensions and configuration files

### Conflicts With
- Reality that LLM code quality varies dramatically by programming language
- The agent-agnostic assumption (different agents have different technology strengths)

### Related Patterns
- Template-before-generation (templates provide technology-specific guidance)
- Phase-gated implementation (each phase assumes technology comprehension)

### Related Interceptions
- None. No interception exists to detect or compensate for technology-specific comprehension failures.

### Theory Linkage
- Extends the agent-agnostic uniform capability assumption: not only are all agents treated equally, but all technology stacks are treated as equally implementable by any agent.
