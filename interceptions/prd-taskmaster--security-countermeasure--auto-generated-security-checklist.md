# Interception: Auto-Generated Security Checklist via Pattern Scan

## Metadata
- **Framework**: PRD-Taskmaster v3.0.0
- **Type**: security-countermeasure
- **Target Failure Mode**: Implementation phase shipping security gaps because no human checklist was generated for the categories actually present in the code (auth, OAuth, SQL, input handling). Defends primarily against **omission** — the agent and human together missing categories of security review that should apply.
- **Delivery Mechanism**: structural-constraint (pattern scan) + prompt-text (checklist appended to USER-TEST review)
- **Date Cataloged**: 2026-05-07

## Source Evidence

- **File**: `prd-taskmaster/.taskmaster/scripts/security-audit.py`
- **Lines**: 9-65
- **Quote**:
> def detect_security_concerns(codebase_path="."):
>     """Scan code for security-relevant features."""
>     concerns = []
>
>     # Scan for authentication-related code
>     for file_path in Path(codebase_path).rglob("*.{js,ts,py,go,java}"):
>         try:
>             content = file_path.read_text()
>
>             # Check for password handling
>             if re.search(r'password|passwd|pwd', content, re.I):
>                 concerns.append({
>                     "category": "Authentication",
>                     "item": "Password hashing",
>                     "check": "Passwords hashed with bcrypt/argon2 (cost ≥ 10)",
>                     "file": str(file_path)
>                 })
>             ...
>             # Check for database queries
>             if re.search(r'SELECT.*FROM|INSERT INTO|UPDATE.*SET', content, re.I):
>                 concerns.append({
>                     "category": "Database",
>                     "item": "SQL injection prevention",
>                     "check": "All queries use parameterized statements (no string concatenation)",
>                 })
>             ...
>             # Check for user input handling
>             if re.search(r'req\.body|request\.form|input\(', content):
>                 concerns.append({
>                     "category": "Input Validation",
>                     "item": "XSS prevention",
>                     "check": "All user input sanitized before rendering",
>                 })

- **File**: `prd-taskmaster/.taskmaster/scripts/security-audit.py`
- **Lines**: 92-126 (standard checks block)
- **Quote**:
> ### General Security
> - [ ] HTTPS enforced in production
> - [ ] CSRF protection enabled
> - [ ] Rate limiting on sensitive endpoints
> - [ ] Security headers set (CSP, X-Frame-Options, etc.)
> - [ ] Dependencies audited (npm audit / pip-audit)
> - [ ] Secrets not committed to git (.env in .gitignore)
> - [ ] Error messages don't leak sensitive info
> - [ ] Logging doesn't include passwords/tokens
>
> ### Compliance (if applicable)
> - [ ] GDPR: User data deletion implemented
> - [ ] SOC2: Audit logs for all auth events
> - [ ] PCI-DSS: No credit card data stored

## The Interception

### Trigger
Per Phase 1 framework report, this script runs *before the final USER-TEST*. The trigger is a checkpoint event in the autonomous-execution flow, not the per-task cycle. The pattern scan walks `*.{js,ts,py,go,java}` files and emits a category-grouped checklist.

### Redirect
Instead of treating security as the agent's afterthought ("did we cover security?"), the framework redirects to a **structured checklist scoped to features actually present in the code**. The agent does not have to *think* about which security concerns apply — the regex detects them and appends the corresponding checklist items.

The redirect's effect on the human reviewer (the primary audience): "here are the specific security concerns relevant to your code, plus standard universals; check them off".

### Mechanism
**Pattern-driven category emission**:
- Regex finds → emit category + check item (per-file).
- Deduplication on `(category, item)` tuple — the same finding doesn't bloat the checklist.
- Standard universal checks appended unconditionally (HTTPS, CSRF, secrets-in-git, etc.) — these don't depend on detection.

**Output form**: Markdown checklist. Note: the script `print()`s the checklist to stdout rather than writing it to a file. The agent or human must capture and act on the output. This is mechanically lightweight but means the artifact is ephemeral unless saved.

**Important nuance**: this interception is *defensive output*, not *defensive blocking*. It does not block the agent from proceeding; it generates documentation for human review. This is why the meta-think taxonomy treats it as borderline — closer to security-countermeasure than to behavioral-guardrail because the *target* (categories of external adversarial input: SQLi, XSS, weak auth, OAuth misuse, secret leakage, missing CSRF, missing rate limits, GDPR/PCI compliance gaps) is firmly in the security-countermeasure domain.

## Failure Mode Analysis

### What Goes Wrong Without This
**Without the pattern scan**: agent and human have to remember to check security categories ad-hoc. LLMs in particular tend to *not* surface security review unprompted unless the prompt explicitly asks. Code containing SQL queries ships without a SQLi review; password-handling code ships without a hashing-strength review.

**Without the standard universal checks**: even the pattern-detected categories are insufficient — universals like "secrets not in git" are not pattern-detectable but always relevant. The standard checklist block fills this gap.

**Without per-file annotation**: a checklist item without a file pointer is harder to act on. The script emits `"file": str(file_path)` for each detection, giving the human reviewer a starting point.

### How Common Is This Failure
Security gaps are routinely shipped by LLM-assisted code generation. The framework's authors explicitly call this out: Phase 1 framework report Theory of Agent Failure §8: *"Security is left to vibes — `security-audit.py` greps the codebase for auth/db/api/crypto patterns and auto-emits a per-category checklist."*

### Model Specificity
General. Models differ in how proactively they surface security concerns; the pattern scan compensates by removing the dependency on agent proactivity.

## Layering

### Layer Depth
**First-order on omission failures** (covers categories the agent might forget). It is *not* a meta-interception — it does not prevent the agent from circumventing other interceptions. It is best understood as an **automated reminder layer** sitting between the agent's implementation phase and the human's review phase.

### Related Interceptions
- `prd-taskmaster--attention-director--validation-checklist-vague-language-suggestions` (planned) — same pattern of "deterministic scan emits human-readable checklist"
- `prd-taskmaster--thought--vague-language-pattern-scan` — sibling regex-based scan for PRD-side; this is its implementation-side counterpart
- `prd-taskmaster--failure-mode-countermeasure--retry-once-then-skip-cascade-circuit-breaker` — the security audit fires before USER-TEST, the same checkpoint that triages skipped tasks

### Guards Pattern
- `review-gate` organizational pattern — security audit is a gate before final USER-TEST
- `effort-allocation` economic pattern — the framework invests effort in categorising findings rather than running deep static analysis
- `outcome-correct` quality theory — security-as-functional-requirement, verified at human checkpoint

### Based On Assumption
- `prd-taskmaster--llm-behavior--security-omission-default` — the framework assumes the agent will not surface security concerns without prompting
- `prd-taskmaster--threat-model--external-adversarial-categories` — the script's category list (auth, OAuth, SQL, input, secrets, CSRF, rate limit) reflects the framework's threat model
- `prd-taskmaster--user-interaction--human-as-final-security-reviewer`
- `prd-taskmaster--agent-capability--platform-capability-grep-on-codebase`

## Effectiveness

### Evidence of Effectiveness
- **Pattern → category mapping** is precise enough to be useful (4 categories from regex matches: Authentication, OAuth, Database, Input Validation) and supplemented by 8 universal checks plus 3 compliance checks.
- **Per-file annotation** gives human reviewer concrete starting points.
- **Deduplication** prevents checklist bloat in large codebases.
- **Standard checks as floor** — even if no patterns match, the universal checklist still emits.
- **Triggered before final USER-TEST** — not at every task, so it doesn't generate fatigue; not at end-of-project, so there's still time to fix.

### Potential Weaknesses
- **Buggy glob pattern**: `Path(codebase_path).rglob("*.{js,ts,py,go,java}")` is not a valid glob pattern in Python's `pathlib` — `pathlib` does not expand `{a,b,c}` brace alternatives. This expression matches files literally named `something.{js,ts,py,go,java}` (with the braces in the name). This means the script in its current form **finds nothing** and emits only the standard checklist block. This is a critical bug in the embedded script — the pattern scan is non-functional.
- **Closed regex patterns**: even if the glob worked, the patterns are simplistic. SQL detection misses prepared statements, ORM calls, NoSQL. Auth detection misses MFA, tokens, sessions. OAuth detection misses OIDC, JWT validation. Input detection misses GraphQL, file uploads, deserialisation.
- **Catch-all `except`**: `except: pass` (line 53) silently drops any read error — no observability.
- **Emits to stdout, not to a file**: ephemeral output; the agent must capture it.
- **Python-only interpretation**: the script lives at `.taskmaster/scripts/security-audit.py` — only callable from Python, not portable to environments without Python.
- **Two divergent implementations** (per Phase 1 framework report): the embedded `_SCRIPT_SECURITY_AUDIT` in `script.py` has different categories (authentication, database, api, encryption, file_upload, environment) — the dogfood version reviewed here is older. Project may run either.
- **Compliance section blanket-applies**: GDPR/SOC2/PCI checklist items appear regardless of project type — a bare-bones tool gets compliance items it shouldn't. The "if applicable" framing is too soft.
- **No rate limiting on the scan itself**: large codebases could take noticeable time; no `--paths` filter.
- **No severity ranking**: every finding is a checklist item with equal weight. SQLi and "logging doesn't include tokens" appear at the same level.

### Comparable Approaches
- Get-Shit-Done has prompt-injection scanning (a true security-countermeasure). PRD-Taskmaster's `security-audit.py` is a different shape — it's not blocking adversarial input to the agent, it's helping the human catch adversarial input vulnerabilities in the agent's output.
- Spec Kit and OpenSpec have no analogous security-side affordance.
- Claude Code's malware-analysis-after-every-read interception is a closer security-countermeasure but operates at read time, not at codebase level.
- This interception's category-checklist shape is unique among analysed frameworks — most peers either ignore security or rely on host-side static analysis.

## Classification Note (Borderline Case)

The Phase 1 framework report flagged this as a borderline case for security-countermeasure. The reasoning to keep it in security-countermeasure rather than failure-mode-countermeasure:

- **Target**: external-adversarial inputs (SQLi, XSS, weak crypto attacks, missing auth) — firmly in the security domain.
- **Mechanism**: pattern-scan + checklist emission.
- **Outcome**: defensive output for human review.

The mechanism is borderline (it is "advisory output" rather than "blocking gate"), but the **target failure mode** (categories of external adversarial input) makes security-countermeasure the right primary type. A peer-framework analysis adding a similar pattern would suggest creating a sub-type "security-output" if needed; for now, this fits.
