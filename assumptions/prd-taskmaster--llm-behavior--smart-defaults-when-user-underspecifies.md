# Assumption: The LLM Can Reliably "Smart Default" Underspecified Inputs

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: llm-behavior
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md
- **Lines**: 114
- **Quote**:
> **Smart defaults**: If user provides minimal answers, use best guesses and document assumptions.

### Supporting Evidence
- **File**: prd-taskmaster/SKILL.md, Lines 140-145 — "**AI judgment**: Fill template with user's answers from Step 4: Replace placeholders with actual content / Expand examples with project-specific details / Add technical depth based on discovery answers" — the LLM is expected to ad-lib substantial technical detail.
- **File**: prd-taskmaster/SKILL.md, Lines 219-224 — Step 10.5 placeholder substitution: "**AI judgment**: Replace placeholders with project-specific values from discovery: `{{PROJECT_NAME}}`, `{{TECH_STACK}}`, ..."  — the LLM fills in tech stack based on what it inferred from user discussion.
- **File**: prd-taskmaster/SKILL.md.pre-codify, Lines 678-687 — "Fill placeholders with discovery answers: If value unknown, use sensible default or '[To be configured]'" — explicit fallback.
- **File**: prd-taskmaster/templates/taskmaster-prd-comprehensive.md, Lines 277-291 — uses concrete defaults as exemplars (bcrypt cost 12, JWT 24h, AES-256, TLS 1.3, Twilio, Kubernetes, Redis) which the LLM is expected to either keep, swap, or adapt based on minimal cues.

## The Assumption

PRD-Taskmaster assumes that when the user provides minimal answers to the 13 discovery questions, the LLM can confidently produce a comprehensive PRD by inferring technical defaults, by reusing the comprehensive template's worked example as a structural template (and editing where needed), and by labeling assumptions when uncertainty is high. The framework explicitly endorses this with the "Smart defaults" instruction, granting the LLM permission to invent rather than ask.

## Why This Is an Assumption

This is a claim about LLM specification capability: that the model can fill the gap between "make it secure" and a fully-fleshed JWT/bcrypt/RBAC technical spec without sliding into hallucination. A framework with the opposite assumption would force the user through every gap (BMAD's "halt at menus" pattern), or refuse to write anything that wasn't user-attested. PRD-Taskmaster permits the LLM to fabricate plausible defaults provided they're labeled — a much higher trust position. The comprehensive PRD template even SEEDS this with default architectures (PostgreSQL, Redis, Kubernetes) used as exemplars, expecting the LLM to retain reasonable ones and adapt others.

## Implications

- A user who answers "build a 2FA system" minimally will get a PRD whose specifics (Twilio, bcrypt cost 12, JWT 24h) the LLM invented from the template — the user must read carefully or accept defaults they didn't request.
- The defaults baked into the comprehensive template (bcrypt cost 12, K8s, Redis) become "industry-standard" anchors the LLM is most likely to retain.
- The PRD validator (`script.py validate-prd`) cannot catch invented defaults that look plausible — its checks are for STRUCTURE, not for accuracy of inferred specifics.
- The "document assumptions" half of the smart-default instruction is unverified — there is no check that smart-defaulted choices are explicitly listed as assumptions.
- The framework trades user-effort (asking exhaustive questions) for LLM-confidence (filling gaps with reasonable guesses).

## Dependencies and Conflicts

### Depends On
- LLM has reliable defaults for common technical domains (web auth, CRUD APIs, basic infra).
- Defaults inferred from the comprehensive template don't propagate as architectural lock-in.
- The user actually reads and corrects invented details rather than rubber-stamping.
- The LLM labels its assumptions when it makes them.

### Conflicts With
- BMAD-style frameworks that halt-at-menus and require user confirmation.
- Frameworks for novice users where invented defaults could mislead.
- Domains where defaults are non-obvious (regulated industries, novel architectures).

### Related Patterns
- "AI judgment:" labels on most generative steps.
- Comprehensive PRD template as a worked-example seed.
- "Document assumptions" as a soft self-disclosure obligation.

### Related Interceptions
- "Document assumptions" is a soft thought-interception requiring the agent to label its inferences (no enforcement, but a stated norm).

### Theory Linkage
- **specification-theory** (collaborative-discovery + formal-translation hybrid): the framework runs a discovery interview, but trusts the LLM to expand minimal answers into a formal artifact. It blends both modes.
- **autonomy-theory** (graduated-autonomy): the LLM is granted significant autonomy in PRD content, gated only by post-hoc validation.
- **compliance-theory** (persuasion-based at this point): "Smart defaults" is a permissive instruction; trust is granted via tone, not structurally enforced.
