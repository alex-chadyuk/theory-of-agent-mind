# Assumption: The Host Project's Toolchain Is npm-shaped, with pytest/Jest/Vitest Test Runners

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: development-workflow
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/templates/CLAUDE.md.template
- **Lines**: 502-509, 528-538, 553-573
- **Quote**:
> ### Testing Framework
> {{TESTING_FRAMEWORK}}
> ...
> # 4. Write failing test (RED)
> # ... write test ...
> npm test  # or appropriate test command
> ...
> # 5. Implement feature (GREEN)
> # ... implement ...
> npm test
> ...
> # Testing
> {{TEST_COMMAND}}                   # Run tests

### Supporting Evidence
- **File**: prd-taskmaster/script.py:_SCRIPT_SECURITY_AUDIT, Line 898 — "Dependencies checked for vulnerabilities (npm audit / pip audit)" — the framework volunteers `npm audit` and `pip audit` as standard dependency-vulnerability scans.
- **File**: prd-taskmaster/.taskmaster/scripts/security-audit.py, Lines 113-118 — "Run automated scans? 1. npm audit (Node.js dependencies) / 2. pip-audit (Python dependencies) / 3. OWASP ZAP / 4. Snyk".
- **File**: prd-taskmaster/script.py:_SCRIPT_SECURITY_AUDIT, Line 851 — file-extension scope: `*.py *.js *.ts *.tsx *.jsx`. Excludes Go, Rust, Java, Ruby, Swift.
- **File**: prd-taskmaster/SKILL.md, Lines 184-187 — Taskmaster CLI commands: `npm install -g task-master-ai`, `taskmaster init/parse-prd/expand-all`. The framework's own dependency installation is npm-only.
- **File**: prd-taskmaster/templates/CLAUDE.md.template, Line 502 — example test framework values: "Jest", "Vitest", "pytest" (per the SKILL.md placeholder substitution at SKILL.md:223).
- **File**: prd-taskmaster/README.md, Lines 451-456 — "Known Limitations: Primarily tested for web/API projects".

## The Assumption

PRD-Taskmaster assumes the host project's toolchain is web-shaped: Node.js (npm) or Python (pip), with Jest/Vitest/pytest as the test runner. The framework hardcodes `npm test` as the example test command in the TDD workflow guide, names `npm audit` / `pip audit` as the dependency-scan tools, scans only `*.py *.js *.ts *.tsx *.jsx` for security patterns, and depends on `npm install -g task-master-ai` for Taskmaster's CLI install. The README explicitly says "Primarily tested for web/API projects".

## Why This Is an Assumption

The toolchain defaults reflect the authors' working environment. A framework targeting Go would default to `go test`, `govulncheck`, scanning `*.go`. A framework for mobile would target `xcodebuild`, `gradle test`, scanning `*.swift *.kt`. PRD-Taskmaster picks the npm/Python web ecosystem and silently no-ops on other ecosystems. The placeholder `{{TEST_COMMAND}}` in CLAUDE.md.template (line 567) acknowledges customization is needed but the worked examples and security tooling lean web-only.

## Implications

- A user on a non-npm/pip toolchain (Cargo, Go modules, Maven, Bundler) will need to manually edit the generated CLAUDE.md to fix `{{TEST_COMMAND}}` and the security-audit script will produce a partial/empty report.
- The TDD cycle's `npm test` example (CLAUDE.md.template:529, 533, 537) leaks into the host CLAUDE.md as illustrative — the host agent on a Go project will see "npm test" in its CLAUDE.md and could accidentally try to run it.
- The framework's dependency-audit advice (`npm audit / pip audit`) is bounded; users on Cargo or Go modules need different tools.
- Combined with the security-audit script's hard-coded file-extension list, the framework's coverage shrinks dramatically on non-web projects.
- The Taskmaster CLI install (`npm install -g task-master-ai`) is the framework's only documented install path for the CLI fallback — non-Node users either install Node just for this or fall back to MCP.

## Dependencies and Conflicts

### Depends On
- Most users build web/API projects.
- npm and pip are the toolchain defaults the host environment provides.
- Test commands are runnable as one-liners (`npm test` style).
- Security-relevant code lives in JS/TS/Python files.

### Conflicts With
- Polyglot projects.
- Mobile, embedded, ML, blockchain workflows.
- Enterprise Java / .NET ecosystems.
- Bazel, Buck, Pants, or other custom build systems.

### Related Patterns
- Comprehensive PRD template with web-anchored exemplars (PostgreSQL, Redis, Twilio, K8s).
- Pattern-scan-driven security audit limited to web file extensions.

### Related Interceptions
- None — toolchain assumptions are baked in, not interception-enforced.

### Theory Linkage
- **specification-theory** (formal-translation, with embedded ontology): the framework's "form" includes a specific toolchain ontology.
- **quality-theory** (process-correct): quality processes are calibrated to web tooling; non-web projects can't fully participate in the quality model.
- **economic / effort-allocation**: the framework allocates its effort budget toward web/API workflows; other ecosystems get less.
