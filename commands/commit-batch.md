---
description: Organize uncommitted changes into multiple logical commits.
---

Analyze all uncommitted changes, group them into coherent commits, present the plan, execute after confirmation.

## Hard constraints

1. **No commits before approval.** Present the full plan first. No exceptions.
2. **No destructive operations.** Never `git checkout`, `git restore`, or `git clean`. Only `git reset HEAD` (preserves working tree), `git add`, and `git apply --cached`.
3. **Group by purpose, not location.** Ask "what would a reviewer want to see as a unit?" A config change enabling a feature belongs with that feature, not in "config updates."
4. **Match commit message style.** Infer format, casing, and prefix patterns from `git log`. Default to imperative (`Add login flow`) if no clear convention.

## Procedure

1. **Gather state** -- run in parallel:

```bash
git status --short
git diff
git diff --cached
git log --oneline -10
```

2. **Reset staging** -- unstage everything so all changes are analyzed together:

```bash
git reset HEAD --quiet
```

3. **Group changes** into commits by semantic cohesion. Priority order:
   - Same purpose (why it exists, not what file type it is)
   - Cross-file dependencies (if A references B, they go together)
   - Module proximity
   - Change type (refactors, tests, features generally separate)

   The right number of commits = the number of distinct purposes. 17 files, one purpose = one commit. 4 files, 4 purposes = 4 commits.

4. **Present the plan** as a numbered list:

```
Commit 1: <message>
  - path/to/file.ts (whole file)
  - path/to/other.ts (hunks: lines 10-45)

Commit 2: <message>
  - path/to/config.json (whole file)
```

   Ask for confirmation. Accept adjustments.

5. **Execute commits** in order. For whole files: `git add`. For split files: extract hunks into a patch, validate with `git apply --check --cached`, then apply with `git apply --cached`. If a patch fails, fall back to whole-file staging and report.

6. **Verify** after each commit with `git status --short`. If wrong, stop and report.

7. **Wrap up** with `git log --oneline -N` showing the created commits.

## Hunk-level staging

`git add -p` and `git reset -p` are interactive -- not usable. Generate patches instead:

1. `git diff -- <file>` for the full patch
2. Write a new patch with only target hunks, preserving headers
3. `git apply --check --cached <patch>` to validate
4. `git apply --cached <patch>` to stage
5. Clean up temp files

$ARGUMENTS
