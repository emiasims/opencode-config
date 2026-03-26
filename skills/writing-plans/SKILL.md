---
name: writing-plans
description: Use when planning implementations, designing systems, or thinking through architecture -- produces plans with typed deliverables ([plan] or [build])
---

# Writing Plans

Produces a plan document with typed deliverables. Each deliverable is either a **plan** (needs its own planning session) or a **buildable** (ready for Build agent).

## Deliverable Types

| Type | Meaning | Detail level |
|---|---|---|
| `[plan]` | Needs its own planning session to flesh out | Scope + goals + open questions. No file paths. |
| `[build]` | Ready for Build agent | Files, interfaces, verification steps. Concrete. |

Default to `[build]`. Use `[plan]` when:
- Scope is too large to detail in this session
- The user wants to defer parts for later
- Multiple approaches need separate exploration

## Interview

Depth scales with scope. Small concrete task: 1-2 rounds. Large blurry scope: 3+ rounds.

- Ask about goals and motivations (why, not what)
- For `[build]` deliverables: what exactly is being built, inputs/outputs, constraints, how it connects, what done looks like
- For `[plan]` deliverables: what's the shape, what are the pieces, how do they relate structurally
- Explore alternatives the user hasn't considered. Challenge assumptions.
- Make implicit assumptions explicit
- Ask in batches of 3-5 questions. End every batch with: "Do you have any additional thoughts?" with "No" as the only offered option (the user can type a custom answer)

Use the `explore` subagent for codebase context -- keeps planning context clean.

## Output Format

The system manages the plan file path. Write content in this structure:

```
## Scope
One paragraph. What we're doing and why.

## Deliverables

### 1. [build] <title>

**Files:** exact paths, create or modify
- `path/to/file.ts` -- what changes and why

**Interfaces:** types, schemas, function signatures (omit if N/A)

**Connections:** what calls what, what data flows where

**Verification:** how to confirm it works -- commands, expected outputs, test cases

### 2. [plan] <title>

**Scope:** what this sub-plan covers
**Goals:** what it needs to determine
**Open questions:** what's unresolved
**Dependencies:** what must exist before this can be planned

## Implementation Order
Priority-ordered. Group parallel work.

1. Deliverable 1 (required by everything below)
2. [parallel] Deliverables 2, 3
3. Deliverable 4

## Open Questions
Unresolved items that don't block current deliverables.

## Not in Scope
Explicit exclusions.
```

### Sub-plan lineage

When a `[plan]` deliverable will be planned in a separate session, the *parent* plan should include a reference block at the bottom linking to the child:

```
## Sub-plans
- **<deliverable title>** — session: <session-id>, plan: <path-when-known>
```

When the child session starts (and the system creates its plan file), the agent should prepend lineage metadata via `edit`:

```
<!-- parent: <path-to-parent-plan> -->
<!-- parent-session: <session-id> -->
<!-- deliverable: <title from parent> -->
```

HTML comments so it doesn't interfere with the plan content. This traces lineage in both directions.

## Document Evolution

Plans evolve in place during a session. Don't discard and restart -- refine. When the user provides new details, incorporate them without losing earlier decisions.

After the final plan is written and questions are resolved, call `plan_exit`.

## When Scope Changes

- User's answers are all concrete and specific → focus on `[build]` deliverables. Don't force abstraction.
- User describes something spanning multiple systems with blurry goals → more `[plan]` deliverables. Tolerate blurriness at this level.
- A deliverable originally typed as `[plan]` gets enough detail → upgrade it to `[build]`.

## Common Mistakes

- **All deliverables as `[plan]`.** Default to `[build]`. Only use `[plan]` when you genuinely can't detail it yet.
- **Vague `[build]` deliverables.** If it says `[build]`, it needs files, interfaces, verification. If you can't provide those, it's a `[plan]`.
- **Skipping verification.** Every `[build]` deliverable needs a "how to confirm" section.
- **Not checking existing patterns.** Use `explore` subagent before inventing file paths or interfaces.
