# Interception: The Ladder as a Forced Pre-Code Checklist

## Metadata
- **Framework**: Ponytail (v4.5.0)
- **Type**: attention-director
- **Target Failure Mode**: The "just build it" reflex — the agent jumps straight to writing code for a request without first asking whether it should exist, whether the stdlib/platform already does it, or whether it can be one line; the default code-generation impulse fires before any elimination pass
- **Delivery Mechanism**: prompt-text (structural pre-action gate)

## Source Evidence

- **File**: skills/ponytail/SKILL.md
- **Lines**: 28-37 (and AGENTS.md:5 "Before writing any code, stop at the first rung that holds")
- **Quote**:
> ## The ladder
>
> Stop at the first rung that holds:
> 1. **Does this need to exist at all?** [...] (YAGNI)
> 2. **Stdlib does it?** Use it.
> 3. **Native platform feature covers it?** [...]
> 4. **Already-installed dependency solves it?** [...]
> 5. **Can it be one line?** One line.
> 6. **Only then:** the minimum code that works.

## The Interception

### Trigger
Any moment the agent is about to write code in response to a request. The ladder forces a mandatory consultation *before* the first line is written ("Before writing any code", AGENTS.md:5).

### Redirect
Run the six-rung checklist top-down and stop at the first rung that holds, *before* generating any code. The agent's attention is redirected from "how do I build this" to "do I need to build this, and what is the laziest rung that suffices." Code generation is gated behind the elimination pass.

### Mechanism
Prompt-text functioning as a structural pre-action gate. The numbered, ordered list is a checklist the agent must walk; "Before writing any code" / "stop at the first rung" make it a precondition, not a suggestion. It is the framework's central interception — every other rule orbits it (the carve-out guards it, the reflex clause bounds it, the precedence rules order it). The ladder is injected on every session/turn (SessionStart + per-turn hooks), so the checklist is always present.

## Failure Mode Analysis

### What Goes Wrong Without This
The agent does what coding agents default to: it reads the request and immediately writes a full implementation — a date-picker library import, a custom cache class, a reinvented stdlib function — without ever pausing to ask if the platform already solves it. The framework's entire theory of failure (ponytail.md:19-20) is that this unfiltered build reflex is the dominant LLM coding failure mode.

### How Common Is This Failure
The framework treats it as *the* default behavior — the single most-feared failure, which is why the ladder is the framework's core and is injected continuously. The benchmarks quantify the suppressed over-build: baseline produces a 190-line countdown dashboard where ponytail produces 13 lines (results/2026-06-12-caveman-vs-ponytail.md:14, :69).

### Model Specificity
Claude-class. The llama3.2 result shows the ladder "requires a stronger instruction-follower" — a 3.2B model "partially absorbs the ponytail rules and then adds extra prose" (results/2026-06-15-llama3.2-local.md:41-46), so the checklist's pre-code gating effect is model-gated.

## Layering

### Layer Depth
First-order, and the *base layer* of the framework's entire interception stack. Every meta-interception in ponytail guards this ladder: the carve-out stops it cutting safety, the reflex clause stops it becoming research, the precedence rules order its rungs, the comment convention preserves its output. It is the interception the others protect.

### Related Interceptions
- `ponytail--failure-mode-countermeasure--carveout-guards-the-ladder` (the meta-guard protecting it)
- `ponytail--thought--reflex-not-research-project` (bounds its deliberation)
- `ponytail--priority-override--ladder-first-match-take-higher-rung` (orders its rungs)
- `ponytail--thought--no-new-dependency-for-a-few-lines` (rungs 2-4 specifics)
- `ponytail--attention-director--sessionstart-ruleset-injection` (delivery)

### Guards Pattern
*Is* the decomposition/elimination-ladder pattern — this is its canonical implementation as a forced pre-action checklist.

### Based On Assumption
A coding agent will over-build by default unless an elimination pass is forced before code generation; inserting a mandatory checklist between request and code is the highest-value single intervention. The agent cannot be trusted to self-initiate the elimination pass.

## Effectiveness

### Evidence of Effectiveness
The strongest aggregate evidence in the framework: v4 at 34% of Caveman's LOC and −47% tokens vs control2 (results/2026-06-12-v4-hardening-vs-caveman.md:37, :107), baseline's degenerate over-builds eliminated (results/2026-06-12-caveman-vs-ponytail.md:69). The whole benchmark suite essentially measures this interception's effect.

### Potential Weaknesses
Documented to not transfer to weak models (llama3.2 −5% vs 80-94% on Claude). "Stop at the first rung that holds" depends on the agent correctly judging a rung "holds." The checklist can be walked superficially (the agent claims rung-2 stdlib without verifying it actually solves the case). No structural enforcement that the checklist was genuinely applied — only the injected prompt.

### Comparable Approaches
This is YAGNI/elimination as a forced pre-action gate. The polar opposite of KB workflow frameworks' pre-action gates (Definition-of-Ready, planning phases), which gate to *expand and structure* work; ponytail's gate exists to *suppress* it. Same structural position (a gate before action), opposite intent.
