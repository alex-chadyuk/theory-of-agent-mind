# Assumption: Security Concerns Can Be Surfaced via Pattern-Scan-Driven Checklists

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: threat-model
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/script.py
- **Lines**: 836-911 (embedded `_SCRIPT_SECURITY_AUDIT`)
- **Quote**:
> # Detect patterns
> patterns = {
>     "authentication": r"(password|login|auth|session|jwt|token)",
>     "database": r"(sql|query|SELECT|INSERT|UPDATE|DELETE|prisma|sequelize|knex)",
>     "api": r"(api|endpoint|route|controller|express|fastapi|flask)",
>     "encryption": r"(encrypt|decrypt|hash|bcrypt|crypto|aes)",
>     "file_upload": r"(upload|multipart|formdata|file.*input)",
>     "environment": r"(process\.env|os\.environ|dotenv|\.env)",
> }
> ...
> if "authentication" in categories:
>     checklist.extend([
>         "Passwords hashed with bcrypt (cost >= 10)",
>         "Session tokens cryptographically secure",
>         "Rate limiting on auth endpoints",
>     ])

### Supporting Evidence
- **File**: prd-taskmaster/.taskmaster/scripts/security-audit.py, Lines 14-54 — alternative implementation scans different patterns: Authentication, OAuth, Database, Input Validation. Two implementations diverge silently.
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 1086-1129 — full UX walkthrough: "Before USER-TEST-4 (final checkpoint): 🔒 Generating security audit checklist..." — security audit is scheduled before the final user gate.
- **File**: prd-taskmaster/script.py:_SCRIPT_SECURITY_AUDIT, Lines 894-901 — "Always include: Dependencies checked for vulnerabilities (npm audit / pip audit) / Error messages do not leak internal details" — a baseline of always-included items.
- **File**: prd-taskmaster/script.py:_SCRIPT_SECURITY_AUDIT, Lines 851-852 — file-extension scope: `["*.py", "*.js", "*.ts", "*.tsx", "*.jsx"]` — only those file types are scanned.

## The Assumption

PRD-Taskmaster's security model is "scan-the-codebase-for-keywords, then emit a per-category human checklist". The framework assumes (a) regex pattern presence is a sufficient trigger to surface relevant security concerns, (b) the resulting checklist is meant for human review (not for blocking the agent), (c) 6 categories (authentication / database / api / encryption / file_upload / environment) cover the security surface, (d) Python/JS/TS files are where security-relevant code lives.

## Why This Is an Assumption

This is a particular philosophy of automated security: surface concerns, do not block. A framework with stronger security threat-modeling would (a) actually scan for vulnerable patterns rather than CATEGORY presence (e.g., string-concatenation SQL vs parameterized), (b) integrate with real SAST tools (semgrep, snyk), (c) gate the agent's autonomy on security findings, (d) consider non-code sources (CI configs, secret stores). PRD-Taskmaster's approach is intentionally lightweight — it generates a TODO list, not enforcement. The framework is honest about this scope ("Note: this targets *defensive output*", per the framework analyzer's notes).

## Implications

- A project written in Go, Rust, Java, Ruby, Swift, or any non-Python/JS/TS language will produce an empty findings list — the security feature silently no-ops.
- The pattern matching is keyword-shaped, not semantic — a comment containing "password" will trigger the auth checklist; a real cryptographic operation in code that uses different terminology will be missed.
- Real injection patterns (string-concat SQL, eval-from-input) are NOT detected; the keyword "SELECT" merely triggers a generic "use parameterized statements" reminder.
- The output is advisory ("Run automated scans? 1. Yes 2. Manual review only 3. Skip"), so an inattentive user can skip security entirely.
- The security audit is scheduled "before the final USER-TEST" (per pre-codify) — i.e. once, near the end of work — not continuously throughout implementation.
- Two divergent implementations (embedded `_SCRIPT_SECURITY_AUDIT` vs `.taskmaster/scripts/security-audit.py`) means newly-installed projects get the keyword-scanner version, but the dogfood project has the slightly-different per-file-listing version.

## Dependencies and Conflicts

### Depends On
- Python/JS/TS covers the security-relevant surface for most users.
- Pattern keyword presence is a meaningful trigger.
- Human reviewers will execute the resulting checklist.
- Generic security advice (bcrypt cost ≥ 10, parameterized queries, HTTPS) is sufficient when triggered.

### Conflicts With
- Real SAST integrations (semgrep, codeQL, snyk).
- AppSec frameworks that gate autonomy on findings.
- Polyglot projects with non-listed languages.
- Threat models requiring threat-modeling beyond pattern-presence.

### Related Patterns
- "Materialize on demand" — the security-audit script is generated into `.taskmaster/scripts/` at install, not bundled.
- Pre-USER-TEST scheduling as `behavioral/verify-before-claim`.

### Related Interceptions
- The pattern scan IS a `security-countermeasure` — it surfaces categories of risk for human review.
- "Always include" baseline (npm audit / leaked-error-messages) ensures non-empty output even on minimal projects.

### Theory Linkage
- **threat-model / external-adversarial** (lightweight): the framework acknowledges external threats (XSS, SQL injection, password compromise) but defers to humans to actually defend.
- **autonomy-theory** (graduated-autonomy): security review is a checkpoint, not a hard gate — the agent is autonomous over implementation, the human is autonomous over security judgments.
