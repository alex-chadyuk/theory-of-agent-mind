# Interception: Mode-Filtered Ruleset Injection — Context-Budget Attention-Director

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: attention-director
- **Target Failure Mode**: Context dilution / wrong-mode salience — injecting the full multi-mode ruleset (all of lite/full/ultra tables and examples) wastes context budget and dilutes the agent's attention with rules for modes that aren't active, weakening adherence to the active level
- **Delivery Mechanism**: hook (filter function)

## Source Evidence

- **File**: hooks/ponytail-instructions.js
- **Lines**: 11-37
- **Quote**:
> // Only the intensity table rows and worked examples are mode-specific [...]
> A bullet whose label is not a mode — e.g. "No unrequested abstractions: ..." —
> is a normal rule and must be kept verbatim.
> [...] const tableLabel = line.match(/^\|\s*\*\*(.+?)\*\*\s*\|/);
> if (tableLabel) { const labelMode = normalizeMode(...); if (labelMode) return labelMode === effectiveMode; }

## The Interception

### Trigger
Every ruleset injection (session-start and per-turn). The filter runs on the SKILL.md body before it is injected.

### Redirect
Strip the intensity-table rows and worked examples that belong to *other* modes; keep the active mode's row/example plus all non-mode-keyed rule bullets verbatim. The agent's attention is directed to *only the active level's specifics*, not the full mode matrix. The redirect is of context budget — inject less, focused on what applies now.

### Mechanism
Structural filter. It distinguishes mode-keyed lines (table rows / example bullets labeled lite/full/ultra) from normal rule bullets by regex, keeping a mode-keyed line only if its label matches the effective mode, and keeping everything else verbatim. The careful comment (lines 16-18) shows the author worried about a false positive: a normal rule bullet that happens to start with a colon-prefixed word must *not* be mistaken for a mode-keyed example and dropped.

## Failure Mode Analysis

### What Goes Wrong Without This
The full SKILL.md injects every turn including the lite and ultra examples when full is active — extra tokens (the v3 work specifically targeted injection cost: "Cuts read cost per invocation and injection cost per session", results/2026-06-12-caveman-vs-ponytail.md:44-46) and diluted salience (the agent sees ultra's "no cache until a profiler says so" while in full mode, a mixed signal). For a framework injected on every turn, the per-turn token cost compounds.

### How Common Is This Failure
Every injection on every turn for the per-turn hosts — so the budget cost is continuous. The framework treats context budget as a first-class concern (it is, after all, a minimization framework applying minimization to its own footprint).

### Model Specificity
Model-independent for the filtering; the salience benefit is general.

## Layering

### Layer Depth
First-order, structural. It is a refinement layer *inside* the injection attention-director — it shapes *what* the SessionStart/per-turn injectors deliver. Without it the injection still works but is heavier and noisier.

### Related Interceptions
- `ponytail--attention-director--sessionstart-ruleset-injection` (the injector this filters for)
- `ponytail--attention-director--per-turn-system-prompt-injection` (also filtered)
- `ponytail--failure-mode-countermeasure--fallback-ruleset-degraded-mode` (the fallback also pre-filters by dropping the table/examples)

### Guards Pattern
Guards the context-injection pattern's efficiency; protects the framework's own context-budget footprint (dogfooding minimization).

### Based On Assumption
Injecting rules for inactive modes wastes budget and dilutes attention; only the active level's specifics should be present. The framework that tells the agent to minimize must minimize its own injected footprint — the v3 compression (115→95 lines) is the same principle applied to the file itself.

## Effectiveness

### Evidence of Effectiveness
v3 explicitly targeted injection/read cost (results/2026-06-12-caveman-vs-ponytail.md:42-46, "the minimalism skill should not be 2× caveman's length"), reducing the floor tax. The filter is the per-mode realization of that goal. The defensive comment and `normalizeMode` gating show careful attention to not over-stripping.

### Potential Weaknesses
The filter relies on regex distinguishing mode-keyed lines from normal bullets — a future SKILL.md edit that adds a non-mode bullet starting with `lite:`/`full:`/`ultra:` could be wrongly stripped (the author guarded the known case but the heuristic is fragile to format changes). Savings are modest relative to the full conversation.

### Comparable Approaches
Context-budget-aware injection. AI-SDLC's session-start injection is fixed-size; ponytail's mode-filtering is a more tailored, per-level slice — distinctive among KB frameworks, and consistent with ponytail dogfooding its own minimization ethos.
