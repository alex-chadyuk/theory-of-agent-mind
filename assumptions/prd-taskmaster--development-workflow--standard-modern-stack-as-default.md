# Assumption: A Specific Modern Stack (PostgreSQL + Redis + JWT + bcrypt + Kubernetes + Twilio + TLS 1.3) Is the Default Reference Architecture

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: development-workflow
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/templates/taskmaster-prd-comprehensive.md
- **Lines**: 270-310, 380-410, 480-520, 545-563
- **Quote**:
> **Authentication:**
> - JWT tokens with 24-hour expiration
> - Refresh tokens with 30-day expiration
> ...
> **Data Protection:**
> - Passwords hashed with bcrypt (cost factor 12)
> - 2FA secrets encrypted at rest (AES-256)
> - PII encrypted in database
> - TLS 1.3 for all connections
> ...
> **User Load:**
> - Support 100,000 active users initially
> - Scale to 1M users within 6 months
> - Horizontal scaling via containerization (Kubernetes)
> ...
> ┌─────────┐      ┌──────────────┐      ┌──────────┐
> │ Client  │─────>│   API GW     │─────>│  Auth    │
> │         │<─────│              │<─────│  Service │
> └─────────┘      └──────────────┘      └──────────┘
>                         │                    │
>                         v                    v
>                  ┌──────────────┐      ┌──────────┐
>                  │   Database   │      │  Redis   │
>                  │   (Users)    │      │  (Sessions)
>                  └──────────────┘      └──────────┘

### Supporting Evidence
- **File**: prd-taskmaster/templates/taskmaster-prd-comprehensive.md, Lines 480-507 — schema uses PostgreSQL conventions (`UUID PRIMARY KEY DEFAULT gen_random_uuid()`, `TIMESTAMP DEFAULT NOW()`, `ON DELETE CASCADE`).
- **File**: prd-taskmaster/templates/taskmaster-prd-comprehensive.md, Lines 547-562 — Twilio is hardcoded as the SMS exemplar with rate limit 100 msgs/sec.
- **File**: prd-taskmaster/reference/taskmaster-integration-guide.md, Lines 224-236 — schema example uses PostgreSQL syntax (`gen_random_uuid()`, `VARCHAR`, `TIMESTAMP DEFAULT NOW()`).
- **File**: prd-taskmaster/script.py:_SCRIPT_SECURITY_AUDIT, Lines 866-871 — security checklist hardcodes "bcrypt (cost >= 10)" as the password-hashing recommendation.
- **File**: prd-taskmaster/templates/taskmaster-prd-comprehensive.md, Lines 524-541 — tech-stack section uses placeholder brackets but lists exemplars: "Frontend: React, Vue / Backend: Node.js, Python / Database: PostgreSQL, MySQL / Cache: Redis, Memcached / Cloud: AWS, GCP, Azure / Container: Docker, Kubernetes".

## The Assumption

PRD-Taskmaster's worked examples are anchored to a specific modern reference stack: PostgreSQL for the relational store, Redis for sessions, JWT for auth tokens, bcrypt cost 12 for passwords, AES-256 for encryption-at-rest, TLS 1.3 in transit, Kubernetes for orchestration, Twilio for SMS, React/Node/Python at the language layer. These appear ostensibly as "examples" but they propagate into LLM-generated PRDs as defaults whenever the user doesn't specify otherwise. The framework's "smart defaults" instruction (SKILL.md:114) leans on these template-resident exemplars.

## Why This Is an Assumption

The choice of stack is opinionated. A framework targeting Java enterprise users would feature Postgres-or-Oracle, OAuth2/Spring Security, Maven, JBoss; a framework targeting frontend startups would feature Supabase, Cloudflare Workers, Clerk auth. PRD-Taskmaster picks a particular slice of the 2024-ish modern web ecosystem. The bcrypt cost 12 and TLS 1.3 specifics carry implicit security stances. A framework not making this assumption would either present a stack picker, generate stack-agnostic PRDs, or refuse to fill technical defaults.

## Implications

- An LLM with minimal user input will reach for these exemplars first — bcrypt cost 12 will appear in PRDs for projects that use Argon2id, Kubernetes will appear in PRDs for serverless projects, etc.
- The security-audit script (`_SCRIPT_SECURITY_AUDIT`) only triggers checklist items it has hardcoded — it knows about bcrypt and JWT but won't surface Argon2 or PASETO checks.
- Users on non-default stacks (mobile-only, embedded, blockchain) get a comprehensive template that is largely irrelevant to their domain.
- The framework lock-ins are lexical — the LLM "sees" the example and reuses it. There is no architectural detection or stack questionnaire beyond "Tech stack?" (Question 7) which the user might leave blank.
- Inadequate-encoding risk: the comprehensive template was authored against a narrow set of patterns; novel architectures (event-sourced, CQRS, FaaS-only) may be poorly served by the section list.

## Dependencies and Conflicts

### Depends On
- Most users want web/API projects of the kind the template anchors.
- Modern-stack defaults are reasonable in 2026.
- Users will swap defaults when they don't apply.

### Conflicts With
- Mobile-, embedded-, ML-, blockchain-, or game-development workflows.
- Non-Postgres data stores (DynamoDB, MongoDB, Cassandra).
- Non-K8s deployment models (Lambda, Cloud Run, bare metal).
- Non-bcrypt password hashing (Argon2id).

### Related Patterns
- Comprehensive template as `organizational/context-injection` for default architecture.
- Stack-aware security checklist as `cognitive/analogical-reasoning` (apply known security knowledge to detected patterns).

### Related Interceptions
- The security-audit pattern-scan (script.py:842-849) scans for "authentication", "database", "api", "encryption", "file_upload", "environment" — the framework's knowledge of what to check is bounded by what these patterns capture.

### Theory Linkage
- **specification-theory** (formal-translation, with embedded ontology): the PRD template encodes a specific architectural worldview as the "form" being filled.
- **quality-theory** (process-correct): the framework's quality checks are calibrated to the assumed stack — non-standard stacks fail standard checks.
