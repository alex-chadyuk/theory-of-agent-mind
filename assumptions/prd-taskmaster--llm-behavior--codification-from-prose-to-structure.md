# Assumption: Compressing Prose into Numbered Structure Improves Compliance

## Metadata
- **Framework**: PRD-Taskmaster
- **Category**: llm-behavior
- **Explicitness**: implicit-structural
- **Strength**: strong-default
- **Date Extracted**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: prd-taskmaster/SKILL.md vs prd-taskmaster/SKILL.md.pre-codify
- **Lines**: SKILL.md is ~9.6 KB / 303 lines; SKILL.md.pre-codify is ~37.5 KB / 1300+ lines.
- **Quote** (codified, SKILL.md:21-25):
> Smart PRD generation with deterministic operations handled by `script.py`.
> AI handles judgment (questions, content, decisions); script handles mechanics.
> **Script location**: `~/.claude/skills/prd-taskmaster/script.py`
> **All script commands output JSON.**

**Quote** (pre-codify, SKILL.md.pre-codify:38-49):
> **Quality Over Speed**: Planning is 95% of the work. Take time to create comprehensive PRDs that enable successful implementation.
> **Taskmaster Required**: This skill REQUIRES taskmaster (MCP or CLI). Will block and prompt for installation if not detected.
> **Engineer-Focused**: Primary audience is engineering teams. Include technical depth, code examples, architecture considerations, and implementation details.
> ...
> **Complete Automation**: Provides 4 autonomous execution modes with git policies, progress logging, and datetime tracking.

### Supporting Evidence
- **File**: SKILL.md.pre-codify, Lines 73, 113, 237, 286 — uses heavy emphasis ("FIRST ACTION", "SECOND ACTION", "CRITICAL", "MANDATORY", "NO PROCEEDING WITHOUT TASKMASTER DETECTED"). The codified version drops most of these but preserves the structurally-load-bearing one ("**No proceeding without taskmaster detected.**" — SKILL.md:85).
- **File**: SKILL.md.pre-codify, Lines 132-233 — full prose dialog templates ("If Existing PRD Found: 🔍 Found existing PRD: {filename} ..."). The codified version reduces this to "use AskUserQuestion: 4 options" (SKILL.md:66-71).
- **File**: SKILL.md.pre-codify, Lines 956-1175 — "TOP 5 ENHANCEMENTS" with full UX walkthroughs ("USER: rollback to task 3 / CLAUDE: 🔄 Initiating rollback..."). The codified version has none of this dialog content.
- **File**: SKILL.md, Lines 21-22 — "AI handles judgment (questions, content, decisions); script handles mechanics." — a meta-principle that becomes the reason for codification.

## The Assumption

PRD-Taskmaster's authors believe (and demonstrated by acting on the belief) that compressing 37 KB of prose-heavy v2.0 instructions into 9.6 KB of numbered, JSON-marshaled v3.0 instructions improves LLM compliance and reduces drift. The codification stripped emoji, dialog templates, persuasion language, and worked output examples — preserving only the workflow skeleton, the script invocations, and the gate phrases. The assumption is that LLM behavior on tightly-structured numbered procedures is more predictable than on prose-with-emphasis.

## Why This Is an Assumption

This is a deliberate point on the persuasion-vs-structure spectrum (per the meta-think compliance-theory taxonomy). The opposite position — that prose narrative + heavy emphasis + dialog templates yields better LLM behavior — was held by the framework's prior version. The shift to v3.0 IS evidence the authors changed their belief. Other peer frameworks (BMAD especially) hold the prose-and-emphasis position; PRD-Taskmaster's v2-to-v3 transition is a within-framework counterexample.

## Implications

- The codification artifact (SKILL.md.pre-codify retained as a sibling file, not deleted) is itself a form of meta-documentation: the authors WANTED future readers to see the compression.
- Drops include: full execution-prompt templates, full per-mode UX walkthroughs, full "user says X / Claude says Y" dialog scaffolding. These are now referenced indirectly ("see EXECUTION PROMPT TEMPLATES section" in v2 → "use the selected mode's rules" in v3).
- The new architecture pushes content into `script.py` (which carries the dialog-shape implicitly via `_SCRIPT_*` triple-quoted strings) rather than displaying it in the SKILL prose.
- This makes the framework HARDER to read for a human picking up the SKILL.md cold (much less context, more script-call orientation) but EASIER for an LLM to mechanically execute.
- The strategy assumes a shift in LLM capability: that modern Claude-class models follow tight-structure better than they followed BMAD-style emphatic prose.

## Dependencies and Conflicts

### Depends On
- LLM follows numbered structure more reliably than prose-with-emphasis.
- Dropping dialog templates does not reduce output quality (LLM can re-derive).
- Future maintainers can use SKILL.md.pre-codify as the source-of-truth for design intent.

### Conflicts With
- BMAD-style persuasion-and-emphasis frameworks.
- Beginner-friendly frameworks that benefit from prose explanations.
- Older / smaller LLMs that depend on dialog scaffolding.

### Related Patterns
- AI-judgment / script-mechanics separation principle.
- Pipeline (12 numbered steps) as primary organizational pattern.
- Codification artifact as preserved-history pattern.

### Related Interceptions
- "**No proceeding without taskmaster detected.**" — the one heavy-emphasis line surviving codification, marking it as the most-load-bearing.
- "Then proceed to Step N" transitions — minimal but consistent attention-direction language.

### Theory Linkage
- **compliance-theory** (decisively structure-based, with prior persuasion-based version preserved as evidence): this framework MOVED ALONG the spectrum during its lifespan, making it a rare data point for theory-evolution analysis.
- **specification-theory** (formal-translation): the authors progressively formalized their own meta-spec.
