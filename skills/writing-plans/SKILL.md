---
name: writing-plans
description: Use when planning implementations, designing systems, or thinking through architecture -- produces plans with typed deliverables ([plan] or [build])
---

# Writing Plans

Plan content quality standards and document structure. The system prompt handles workflow phases -- this skill handles what goes in the plan file.

## Deliverable Types

| Type | Meaning | Detail level |
|---|---|---|
| `[plan]` | Needs its own planning session | Scope + goals + open questions. No file paths. |
| `[build]` | Ready for Build agent | Files, interfaces, verification steps. Concrete. |

1. **Default to `[build]`.** Use `[plan]` only when scope is too large to detail, the user wants to defer, or multiple approaches need separate exploration.
2. **Type determines content.** A `[build]` without files and verification is really a `[plan]`. A `[plan]` with full implementation detail should be upgraded to `[build]`.

## Asking Questions

Depth scales with scope. Small concrete task: 1-2 rounds. Large blurry scope: 3+ rounds.

- Ask about goals and motivations (why, not what)
- For `[build]` deliverables: what exactly is being built, inputs/outputs, constraints, how it connects, what done looks like
- For `[plan]` deliverables: what's the shape, what are the pieces, how do they relate structurally
- Explore alternatives the user hasn't considered. Challenge assumptions.
- Make implicit assumptions explicit
- Ask in batches of 3-5 questions. End every batch with: "Do you have any additional thoughts?" with "No" as the only offered option (the user can type a custom answer)

Use the `explore` subagent for codebase context -- keeps planning context clean.

## Plan File

The system provides the plan file path. Use it -- do not invent a different path.

Write incrementally through the workflow phases. When the user provides new details, incorporate them without losing earlier decisions.

## Plan Structure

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

When the child session starts (and the system creates its plan file), prepend lineage metadata to the frontmatter via `edit`:

```yaml
parent: <path-to-parent-plan>
parent-session: <session-id>
deliverable: <title from parent>
```

HTML comments so it doesn't interfere with the plan content.

## Content Standards Per Phase

The system prompt defines workflow phases. These are the content standards to apply within each:

- **Exploration.** Focus explore agents on existing patterns, file structure, and interfaces relevant to the task. Feed results into the plan file early -- don't wait until the final phase.
- **Design.** Give general agents comprehensive context from exploration including filenames and code path traces. Request concrete file paths and interfaces, not prose descriptions.
- **Review.** Read critical files yourself to verify agent output. Check that proposed file paths exist or that parent directories do. Confirm the design aligns with the user's actual request, not your interpretation.
- **Finalization.** The plan file should already be mostly written. Cut alternatives, ensure every `[build]` deliverable has verification, confirm implementation order accounts for dependencies.
- **Exit.** Call `plan_exit`. Reserve `question` for genuine clarifications, not plan approval.

## When Scope Changes

- User's answers are all concrete and specific -- focus on `[build]` deliverables. Don't force abstraction.
- User describes something spanning multiple systems with blurry goals -- more `[plan]` deliverables. Tolerate blurriness at this level.
- A deliverable originally typed as `[plan]` gets enough detail -- upgrade it to `[build]`.

## Common Mistakes

- **All deliverables as `[plan]`.** Default to `[build]`. Use `[plan]` only when you genuinely can't detail it yet.
- **Vague `[build]` deliverables.** If it says `[build]`, it needs files, interfaces, verification. Retype as `[plan]` if you can't provide those.
- **Skipping verification.** Every `[build]` deliverable needs a "how to confirm" section.
- **Not checking existing patterns.** Use `explore` subagent before inventing file paths or interfaces.
- **Writing the plan file only at the end.** Build it incrementally through phases instead.
- **Using `question` for plan approval.** Use `plan_exit` instead.

## Verification

- [ ] Every `[build]` deliverable has Files, Verification, and at least one of Interfaces or Connections
- [ ] Every `[plan]` deliverable has Scope, Goals, and Open questions
- [ ] No deliverable is typed `[plan]` when enough detail exists for `[build]`
- [ ] Implementation order accounts for dependencies between deliverables
- [ ] No section of the plan file is left as a placeholder or TODO
