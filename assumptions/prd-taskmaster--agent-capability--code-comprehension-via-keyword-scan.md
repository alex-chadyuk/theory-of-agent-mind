# Assumption: Code Comprehension for Security Reduces to Keyword Pattern Scanning

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: agent-capability
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/script.py
- **Lines**: 836-911 (`_SCRIPT_SECURITY_AUDIT`)
- **Quote**:
> patterns = {
>     "authentication": r"(password|login|auth|session|jwt|token)",
>     "database": r"(sql|query|SELECT|INSERT|UPDATE|DELETE|prisma|sequelize|knex)",
>     "api": r"(api|endpoint|route|controller|express|fastapi|flask)",
>     ...
> }
> for ext in ["*.py", "*.js", "*.ts", "*.tsx", "*.jsx"]:
>     for f in cwd.rglob(ext):
>         ...
>         for category, pattern in patterns.items():
>             if re.search(pattern, content, re.IGNORECASE):
>                 findings.append({"file": str(f), "category": category})

### Supporting Evidence
- **File**: prd-taskmaster/.taskmaster/scripts/security-audit.py, Lines 14-54 — alternative implementation also uses `re.search` for category presence; deeper structural understanding (AST, data-flow) is absent.
- **File**: prd-taskmaster/script.py:_SCRIPT_SECURITY_AUDIT, Line 853 — exclusion list: `if ".git" in str(f) or "node_modules" in str(f) or ".taskmaster" in str(f): continue`. There is no allow-list or deeper repo-aware logic.
- **File**: prd-taskmaster/.taskmaster/scripts/security-audit.py, Line 14 — `Path(codebase_path).rglob("*.{js,ts,py,go,java}")` — this glob pattern is BROKEN (rglob doesn't expand brace expressions). The dogfood script was never tested.

## The Assumption

PRD-Taskmaster's code-comprehension capability — for the security-audit feature — is grep-shaped: rglob over a fixed file-extension list, regex match for category keywords, emit a category list, attach generic checklist items to each detected category. The framework does not parse code, does not follow data-flow, does not build a call graph, does not understand semantics. Code understanding REDUCES to "did this file mention 'password' anywhere?".

## Why This Is an Assumption

This is the lightest possible code-comprehension layer. A framework with stronger code-understanding would integrate AST tools (tree-sitter, libcst), real linters, real SAST scanners, or use the LLM itself to read code (the agent can do that, but the framework chooses NOT to). The choice is explicit: keep it deterministic, fast, and bounded — the deeper analysis is left to the human reviewer who reads the resulting checklist. This is consistent with the AI-judgment / script-mechanics separation principle: the script does keyword detection because it's deterministic; deeper understanding requires AI judgment that the script declines to invoke.

## Implications

- A project written in Go, Rust, Java, Ruby, Swift, C++, C# scores zero security findings — the file-extension list excludes them. (The dogfood script attempts go/java but its glob is broken.)
- A file with the comment `// TODO: maybe add password feature later` triggers the auth checklist; the script can't tell comments from code.
- A class named `Authentication` with no actual auth code triggers; a real auth implementation using the term `Credential` (no `password` etc.) is missed.
- The framework cannot detect security issues — it can only enumerate categories of concern. Real bugs are invisible.
- The keyword set is closed and not extensible without code edit.
- Two divergent implementations exist; the dogfood version's broken glob means it has been silently no-op'ing on multi-language projects. (Suggests the security feature has not been heavily exercised in practice.)

## Dependencies and Conflicts

### Depends On
- Most users' projects are Python/JavaScript/TypeScript.
- Keyword presence is a useful trigger for human review.
- Human reviewers understand the checklist items even when triggered for irrelevant reasons.
- Real security analysis is out of scope for the framework.

### Conflicts With
- SAST-integrated frameworks (semgrep, codeQL, snyk).
- Polyglot projects (Go, Rust, Java, mobile).
- Frameworks that use the LLM itself for code-aware security review.

### Related Patterns
- Pattern-scan-driven security as `cognitive/analogical-reasoning` lite — apply known security knowledge to detected category.
- Static checklist generation as `behavioral/verify-before-claim`.

### Related Interceptions
- The category-detection IS the interception (security-countermeasure type), but its precision is low.

### Theory Linkage
- **externalization-theory** (prosthetic-cognition): code understanding is delegated to a regex-based script rather than the LLM, even though the LLM could do it better.
- **error-theory** (architectural): security failures are anticipated as a category-completeness issue (did we forget to add CSRF?), not as a code-quality issue (is there an actual SQL injection here?).
