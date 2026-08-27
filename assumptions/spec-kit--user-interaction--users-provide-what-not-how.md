# Assumption: Users Provide Natural Language Feature Descriptions Without Technical Implementation Details

## Metadata
- **Framework**: spec-kit
- **Category**: user-interaction
- **Explicitness**: explicit
- **Strength**: strong-default
- **Date Extracted**: 2026-03-31

## Source Evidence

### Primary Source
- **File**: README.md
- **Lines**: 122-128
- **Quote**:
> Use the **`/speckit.specify`** command to describe what you want to build. Focus on the **what** and **why**, not the tech stack.
>
> ```bash
> /speckit.specify Build an application that can help me organize my photos in separate photo albums. Albums are grouped by date and can be re-organized by dragging and dropping on the main page.
> ```

### Supporting Evidence
- **File**: templates/commands/specify.md, lines 252-255 — "Focus on **WHAT** users need and **WHY** / Avoid HOW to implement (no tech stack, APIs, code structure) / Written for business stakeholders, not developers."
- **File**: README.md, lines 133-136 — The plan command is where technical choices arrive: "/speckit.plan The application uses Vite with minimal number of libraries. Use vanilla HTML, CSS, and JavaScript as much as possible."
- **File**: templates/commands/specify.md, lines 60-61 — "The text the user typed after `/speckit.specify` in the triggering message **is** the feature description."
- **File**: spec-driven.md, lines 12-13 — "The intent of the development team is expressed in natural language ('**intent-driven development**'), design assets, core principles and other guidelines."

## The Assumption

Spec Kit assumes users will provide feature descriptions in natural language that focus on user needs and business value ("what" and "why"), deferring all technical implementation decisions ("how") to later pipeline stages. The specify command expects inputs like "Build an application that organizes photos in albums" — not "Build a React app with PostgreSQL that stores photos as BLOBs." Technical choices are explicitly separated into the plan command, creating a two-phase input model where users first describe intent, then describe technology.

## Why This Is an Assumption

Not all users think in what/why terms. Many developers — particularly experienced ones — think simultaneously about what they want and how they want to build it. Asking a developer to artificially separate these concerns may feel unnatural or limiting. Some features are inherently technical ("add database read replicas for the user service"), making the what/how distinction forced. A framework making a different assumption might accept mixed intent-and-implementation inputs and intelligently separate them into specification vs. plan concerns.

## Implications

This assumption creates a clean separation of concerns in the pipeline but may frustrate technically-oriented users who already know their implementation constraints. It also means the specify command must handle the case where users include technical details in their description — the template instructions tell the agent to filter these out (focus on WHAT, avoid HOW), but there is no explicit guidance for what to do if the user insists on including technical details in the specification phase.

## Dependencies and Conflicts

### Depends On
- Users can articulate feature requirements in non-technical terms
- The what/how separation is meaningful for the user's domain
- Users accept that technical choices come in a separate step
- The agent can extract meaningful specifications from vague natural language

### Conflicts With
- superpowers' user-provides-what-not-how assumption (similar but less strict — Superpowers allows technical constraints earlier)
- Developer workflows where technical constraints are known upfront and inseparable from requirements
- get-shit-done's "users dream, not specify" model (which expects even vaguer input)

### Related Patterns
- Two-phase input model (specify = what, plan = how)
- Natural language as specification input
- User-intent extraction from conversational descriptions

### Related Interceptions
- Template instructions to the agent: "Focus on WHAT users need and WHY / Avoid HOW to implement"
- Spec quality checklist: "No implementation details (languages, frameworks, APIs)"
