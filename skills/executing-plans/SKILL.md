---
name: executing-plans
description: Use when a written plan exists and needs to be implemented -- has typed deliverables to execute and verify
---

# Executing Plans

Systematically implement a written plan. Load plan, review critically, execute deliverables in order, verify each one.

## Before Starting

1. Read the plan file
2. Review critically -- identify gaps, ambiguities, stale assumptions
3. If concerns exist: raise them before writing any code
4. If no concerns: build the TodoWrite list from the plan's deliverables and implementation order

Use `explore` subagents to validate that the plan's file paths, interfaces, and patterns still match the codebase.

## Executing `[build]` Deliverables

For each `[build]` deliverable, in the plan's implementation order:

1. Mark the todo as `in_progress`
2. Load the appropriate skill for the work (code, tests, TDD)
3. Implement exactly what the plan specifies -- files, interfaces, connections
4. Run the deliverable's **Verification** steps. Every `[build]` deliverable has them; if one doesn't, stop and ask.
5. Dispatch `@review` on the changes before moving to the next deliverable
6. Incorporate review feedback, then mark `completed`

**Parallel work.** When the implementation order groups deliverables as parallel, dispatch `general` subagents to execute them concurrently. Review each independently before proceeding.

## Handling `[plan]` Deliverables

A `[plan]` deliverable can't be built yet -- it needs its own planning session.

When you reach a `[plan]` deliverable:
1. Tell the user it requires a separate Plan session
2. Note any dependencies: which `[build]` deliverables must complete first, which can proceed without this plan being resolved
3. Mark the todo as `completed` (the execution skill's job is routing, not planning)

One plan per session. Don't attempt to plan and then build a `[plan]` deliverable in the same flow -- suggest the user starts a new Plan session.

## When to Stop

**Stop and ask when:**
- Verification fails after a reasonable fix attempt
- Plan references code, files, or interfaces that don't exist
- A deliverable's scope has clearly changed since the plan was written
- Dependencies between deliverables are broken

Don't force through blockers. Surface them.

## Wrap-up

After all deliverables are executed and verified:

1. Summarize what was built: deliverables completed, key files changed, any deviations from plan
2. Note any `[plan]` deliverables that still need sessions
3. Ask the user about next steps (commit, further review, continue with next plan)

## Common Mistakes

- **Skipping the initial review.** Plans go stale. Validate before executing.
- **Implementing beyond the plan.** Stick to what's specified. If the plan is wrong, raise it -- don't silently improve.
- **Skipping verification.** If a deliverable has no verification section, that's a plan defect. Don't proceed without one.
- **Batching review.** Review after each deliverable, not at the end. Catching issues early prevents cascading rework.
- **Planning inside execution.** If a `[plan]` deliverable needs fleshing out, that's a new session. Don't mix planning and building.
