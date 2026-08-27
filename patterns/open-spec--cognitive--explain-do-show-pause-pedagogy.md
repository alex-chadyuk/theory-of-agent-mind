# Pattern: EXPLAIN → DO → SHOW → PAUSE Pedagogical Reasoning

## Metadata
- **Framework**: OpenSpec (v1.3.1)
- **Domain**: cognitive
- **Pattern Type**: sequential-reasoning
- **Rigidity**: mandatory (within onboard skill)
- **Date Cataloged**: 2026-05-07

## Source Evidence

### Primary Source
- **File**: `OpenSpec/src/core/templates/workflows/onboard.ts`
- **Lines**: 555-563
- **Quote**:
> ## Guardrails
>
> - **Follow the EXPLAIN → DO → SHOW → PAUSE pattern** at key transitions (after explore, after proposal draft, after tasks, after archive)
> - **Keep narration light** during implementation—teach without lecturing
> - **Don't skip phases** even if the change is small—the goal is teaching the workflow
> - **Pause for acknowledgment** at marked points, but don't over-pause
> - **Handle exits gracefully**—never pressure the user to continue
> - **Use real codebase tasks**—don't simulate or use fake examples
> - **Adjust scope gently**—guide toward smaller tasks but respect user choice

### Additional Occurrences
- `onboard.ts:173-203` — Phase 4 (Create the Change) explicitly labels its sub-blocks **EXPLAIN:** / **DO:** / **SHOW:**, modeling the pattern.
- `onboard.ts:207-263` — Phase 5 (Proposal): **EXPLAIN** describes the proposal artifact; **DO** drafts content; **PAUSE** waits for approval; only after approval does the agent save.
- `onboard.ts:267-310` — Phase 6 (Specs): same EXPLAIN/DO structure; SHOW is implicit in the artifact preview.
- `onboard.ts:314-355` — Phase 7 (Design): EXPLAIN/DO with explicit modeling of "for small changes, this might be brief".
- `onboard.ts:359-393` — Phase 8 (Tasks): EXPLAIN/DO/PAUSE — pause for user readiness before implementation.
- `onboard.ts:397-427` — Phase 9 (Apply): per-task narration mini-cycle ("Announce: 'Working on task N: [description]' / Implement / Reference specs/design naturally / Mark complete").

## Pattern Description

The onboarding skill — OpenSpec's tutorial-by-doing module — structures every teaching transition as a four-beat reasoning cycle:

- **EXPLAIN** — agent narrates what's about to happen and why ("A 'change' in OpenSpec is a container for all the thinking…").
- **DO** — agent performs the action (run CLI, draft artifact, write file).
- **SHOW** — agent surfaces the result with structure ("The folder structure: …").
- **PAUSE** — agent halts and waits for user acknowledgment before continuing.

The pattern treats teaching as a **layered cognitive operation** distinct from execution. EXPLAIN provides framing; DO produces evidence; SHOW makes the evidence inspectable; PAUSE creates space for user understanding. Skipping any beat collapses the teaching surface — a DO without EXPLAIN is opaque action; a DO without PAUSE is overwhelming flow.

The cycle is layered: each of the 11 onboarding phases (Welcome → Task Selection → Explore Demo → Create Change → Proposal → Specs → Design → Tasks → Apply → Archive → Recap) is an outer EXPLAIN/DO/SHOW/PAUSE; within Apply, each task itself becomes an inner mini-cycle (announce → implement → reference → check off).

## Underlying Theory

OpenSpec believes that agents *can* teach competently but tend to fail in two specific ways when given a "guide the user" prompt:

1. **Lecture mode** — agent over-EXPLAINS, producing walls of conceptual text without producing artifacts. User loses momentum.
2. **Demo mode** — agent over-DOes, producing a flurry of CLI commands and file edits without explaining why. User can't reconstruct the workflow on their own.

The four-beat cycle structurally prevents both failure modes by **making each beat mandatory at every transition**. The agent can't lecture (DO is required) and can't demo (EXPLAIN is required). PAUSE adds a third constraint: the user controls pacing, not the agent.

The pattern also encodes a specific theory of "learning by doing": real artifacts in the user's actual codebase (`onboard.ts:562` — "Use real codebase tasks—don't simulate or use fake examples"). The framework refuses simulated examples because it believes the cognitive transfer from tutorial-to-real-work is much higher when the tutorial IS real work. This raises the stakes of PAUSE — the user must approve before the agent commits real artifacts.

The "Don't skip phases even if the change is small" guardrail is itself pedagogical: the goal is teaching the rhythm, not optimizing the artifact. A small change still gets all 11 phases because the agent is teaching the cycle, not the result.

## Mechanism

### Structure
- **Outer cycle**: 11 phases, each conforming to EXPLAIN → DO → SHOW → PAUSE.
- **Inner cycle**: within Apply phase, each task is a mini "announce → implement → reference → check off" cycle.
- **EXPLAIN** is realized as a fenced markdown block describing what's about to happen.
- **DO** is realized as a CLI command, file write, or codebase edit.
- **SHOW** is realized as a fenced output block displaying result.
- **PAUSE** is realized as the agent ceasing output and waiting for user response (sometimes explicit "PAUSE - Wait for user acknowledgment").

### Enforcement
- **Phase markers** — onboard.ts uses `## Phase 1`, `## Phase 2`, etc., as structural anchors.
- **EXPLAIN/DO/SHOW/PAUSE labels** — sub-section headers (`**EXPLAIN:**`, `**DO:**`, `**SHOW:**`, explicit `**PAUSE**`) inside each phase model the pattern textually.
- **Guardrail** — "Follow the EXPLAIN → DO → SHOW → PAUSE pattern at key transitions".
- **Anti-skip rule** — "Don't skip phases even if the change is small".
- **Anti-overpause rule** — "Pause for acknowledgment at marked points, but don't over-pause" — calibrated to prevent the inverse failure of bothering the user every line.

### Variations
- **Light-narration mode** during Apply — "Keep narration light during implementation—teach without lecturing": within Apply's inner cycle, EXPLAIN compresses to a one-line announce per task rather than a full block.
- **Optional summary** at termination — Phase 11 Recap is more SHOW than EXPLAIN/DO; the cycle naturally tails off as teaching wraps.
- **Graceful exit branches** — `onboard.ts:505-551` defines two exit paths (mid-tutorial pause + command-reference-only) that bypass the cycle when the user opts out.
- **Scope adjustment** — Phase 2 (`onboard.ts:122-138`) is itself a soft guardrail: "If the user picks or describes something too large… For learning the workflow, smaller is better—it lets you see the full cycle without getting stuck in implementation details."

## Cross-References

### Relies On Assumptions
- That LLMs can produce teaching narration that is concise yet informative — neither lecturing nor demoing.
- That users can be reliably distinguished as "needs to learn the workflow" (calls onboard) vs. "knows the workflow" (uses propose/explore directly).
- That real-codebase tasks have low enough scope variance that the same 11-phase structure fits both small fixes and substantial features.

### Protected By Interceptions
- `onboard.ts:558` "Keep narration light during implementation—teach without lecturing" — anti-overexplain.
- `onboard.ts:560` "Pause for acknowledgment at marked points, but don't over-pause" — anti-overpause.
- `onboard.ts:562` "Use real codebase tasks—don't simulate or use fake examples" — anti-fakedemo.
- `onboard.ts:122-138` scope guardrail — anti-overscope.

### Composes With Patterns
- `open-spec--cognitive--cli-mediated-ground-truth` — within DO, the CLI is the source of truth even during tutorial flow.
- `open-spec--behavioral--pause-conditions-enumeration` — onboard's PAUSE points are the analogue of apply's pause-conditions list.
- `open-spec--cognitive--stance-not-workflow-cognition` — Phase 3 (Explore Demo) explicitly demonstrates the explore stance to the user.

### Instances Across Frameworks
- **BMAD**: `bmad--cognitive--step-file-sequential-reasoning` shares the "checkpoint HALT for human approval" structure but isn't pedagogical — it's procedural.
- **Spec Kit**: doesn't ship a tutorial workflow.
- **Claude Code**: `claude-code--cognitive--learning-mode-scaffolded-contribution` is the closest analog — a scaffolded teaching mode — but Claude Code's variant is permissive (the agent decides), while OpenSpec's onboard is rigid (11 phases, named beats).
- This combination of pedagogical structure + real-codebase-work + named four-beat cycle is OpenSpec-distinctive among analyzed frameworks.

### Theory Linkage
Implements **autonomy-theory** at the constant-oversight end (PAUSE at every transition makes the user a co-pilot of the tutorial). Also implements **novelty-theory** by treating "user is new to OpenSpec" as a high-novelty execution mode that warrants a different process from steady-state propose/apply.

## Economic Attributes
- **Cost Tier**: high — 11 phases × 4 beats = ~44 narration/PAUSE points; tutorial sessions are 15-20 minutes (`onboard.ts:60`).
- **When to Skip**: graceful exit paths handle "I just want the commands" (skip to command reference) and "I need to stop now" (graceful pause with resume hints).
- **Tradeoff**: high token cost during onboarding for the long-tail benefit of users who internalize the workflow rhythm and use it correctly afterward.
