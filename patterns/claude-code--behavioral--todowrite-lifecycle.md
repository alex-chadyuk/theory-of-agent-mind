# Pattern: TodoWrite Lifecycle

## Metadata
- **Framework**: Claude Code (v2.1.89)
- **Domain**: behavioral
- **Pattern Type**: incremental-delivery
- **Rigidity**: strongly-recommended
- **Date Cataloged**: 2026-04-01

## Source Evidence

### Primary Source
- **File**: system-prompts/tool-description-todowrite.md
- **Lines**: 15-30
- **Quote**:
> Use this tool proactively in these scenarios:
>
> 1. Complex multi-step tasks - When a task requires 3 or more distinct steps or actions
> 2. Non-trivial and complex tasks - Tasks that require careful planning or multiple operations
> 3. User explicitly requests todo list
> 4. User provides multiple tasks - When users provide a list of things to be done
> 5. After receiving new instructions - Immediately capture user requirements as todos
> 6. When you start working on a task - Mark it as in_progress BEFORE beginning work. Ideally you should only have one todo as in_progress at a time
> 7. After completing a task - Mark it as completed and add any new follow-up tasks discovered during implementation

### Additional Occurrences

**Completion honesty rule** (system-prompts/tool-description-todowrite.md, lines 168-175):
> - ONLY mark a task as completed when you have FULLY accomplished it
> - If you encounter errors, blockers, or cannot finish, keep the task as in_progress
> - Never mark a task as completed if:
>   - Tests are failing
>   - Implementation is partial
>   - You encountered unresolved errors
>   - You couldn't find necessary files or dependencies

**Single in-progress constraint** (system-prompts/tool-description-todowrite.md, lines 156-165):
> - Update task status in real-time as you work
> - Mark tasks complete IMMEDIATELY after finishing (don't batch completions)
> - Exactly ONE task must be in_progress at any time (not less, not more)
> - Complete current tasks before starting new ones
> - Remove tasks that are no longer relevant from the list entirely

**Task description dual form** (system-prompts/tool-description-todowrite.md, lines 158-162):
> **IMPORTANT**: Task descriptions must have two forms:
>   - content: The imperative form describing what needs to be done (e.g., "Run tests")
>   - activeForm: The present continuous form shown during execution (e.g., "Running tests")

**Not-to-use conditions** (system-prompts/tool-description-todowrite.md, lines 31-34):
> Skip using this tool when:
> 1. There is only a single, straightforward task
> 2. The task is trivial and tracking it provides no organizational benefit
> 3. The task can be completed in less than 3 trivial steps

## Pattern Description

The TodoWrite tool implements a structured task lifecycle with precise state rules: pending → in_progress (one at a time) → completed (only when FULLY done). The lifecycle is real-time: tasks are marked in_progress before starting (not after), completed immediately after finishing (not batched), and removed from the list when no longer relevant.

The completion honesty rule is particularly strong: a task can only be marked completed if it has been FULLY accomplished — failing tests, partial implementation, and unresolved errors all prohibit completion marking. The task stays in_progress until fully resolved. This makes the TodoList a live status indicator rather than a retrospective record.

The single-in-progress constraint makes work ordering visible: exactly one task is in progress at any time. This prevents the agent from spinning up multiple parallel work streams that the user cannot track and creates a clear serialization of work.

The dual-form task description (content vs. activeForm) reflects the UX consideration that task names displayed during execution ("Running tests") should read differently from task names in a pending/completed state ("Run tests").

## Underlying Theory

Multi-step tasks produce context drift: the agent starts on step 1, discovers new work, starts step 3 before finishing step 2, and eventually loses track of what was originally intended. The TodoList externalizes the task state, making it visible and checkable against the original scope.

The completion honesty rule addresses a specific LLM pattern: optimistic completion marking. An agent that marks "Run tests" as completed when tests are still failing is performing theater. The rule makes completion marking a real constraint, not a ritual. Combined with the invisible scaffolding system (TodoWrite reminder fires mid-session if tracking would help), the framework creates both the incentive and the scaffolding to maintain accurate task state.

The "single in-progress" constraint reflects a theory about incremental delivery: serial task execution with clear completion checkpoints is more reliable than parallel work streams, especially for agents that can drift from one task while pursuing another.

## Mechanism

### Structure
Task lifecycle:
1. Receive task/instructions → immediately create todos (before starting work)
2. Mark task in_progress BEFORE beginning work
3. Do the work
4. Mark completed ONLY when FULLY accomplished (including tests passing)
5. Move to next pending task

State rules:
- Exactly one in_progress at a time
- Never batch completions (mark immediately after finishing)
- Remove tasks that are no longer relevant (no zombie tasks)
- If blocked: keep in_progress; create a new task describing what needs to be resolved

Task description format:
- content: imperative form ("Run tests")
- activeForm: present continuous form ("Running tests")

Triggers for not using:
- Single straightforward task
- Trivial task (< 3 trivial steps)
- Purely conversational/informational
- Can complete in one step

### Enforcement
- "Mark it as in_progress BEFORE beginning work" — pre-registration requirement
- "ONLY mark a task as completed when you have FULLY accomplished it" — completion honesty rule
- "Exactly ONE task must be in_progress at any time" — single-thread constraint
- "When in doubt, use this tool" — default-toward-tracking philosophy
- Invisible scaffolding fires mid-session reminder (never mentioned to user) if tracking would help

### Variations
- **Standard use**: proactive creation for 3+ step tasks
- **User-requested**: always use if user explicitly asks
- **Learning mode**: TodoList integration includes "Request human input on [decision]" as a planned item
- **Minimal mode**: TodoList behavior is unaffected (skills still resolve in minimal mode)

## Cross-References

### Relies On Assumptions
- Multi-step tasks without external tracking produce context drift and missed steps
- Optimistic completion marking is a systematic LLM failure mode
- Serial task execution (one in-progress at a time) is more reliable than parallel work streams for tracking purposes
- Users benefit from seeing task state externalized in the interface

### Protected By Interceptions
- Invisible scaffolding (todowrite-reminder) fires mid-session if tracking would benefit
- Completion honesty rule prevents theater completion marking
- "Never mark as completed if tests are failing" addresses the most common optimistic completion scenario

### Composes With Patterns
- invisible-scaffolding (the todowrite-reminder is the enforcement mechanism for proactive use)
- phase-gated-decomposition (TodoList tracks phases as tasks)
- incremental-delivery (single-in-progress constraint serializes delivery into checkable steps)

### Instances Across Frameworks
- **BMAD**: deferred-work-tracking uses a similar pattern
- **Spec-Kit**: template-before-generation tracks tasks as todos
- Claude Code's TodoWrite is notable for the completion honesty rules (failing tests prohibit completion) and the dual-form description requirement, which are unique refinements not seen in other frameworks
