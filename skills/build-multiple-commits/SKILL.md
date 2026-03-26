---
name: build-multiple-commits
description: Use when the user wants to organize uncommitted changes into logical commits -- grouping diffs, proposing a commit plan, and executing it after confirmation
---

# Building Multiple Commits

Analyze uncommitted diffs, group them into coherent commits, present the plan, execute after confirmation.

## When to Use

- User has a messy working tree and wants clean, logical commits
- User asks to "commit my changes", "organize my commits", "split my changes"
- Multiple unrelated changes exist in the working tree

## Procedure

### Gather state

```bash
git status --short
git diff
git diff --cached
git log --oneline -10
```

Run all four in parallel. The log is for inferring commit message style.

### Reset staging

Unstage everything so all changes are analyzed together:

```bash
git reset HEAD --quiet
```

This ensures no prior staging decisions interfere with grouping.

### Scope

The user may specify which changes to include (e.g. "only the test files", "everything except config"). Apply their filter before analyzing. Unmentioned changes stay uncommitted -- do not silently include them or ask redundant questions about them.

### Analyze and group

Read all in-scope diffs and group changes into logical commits. Grouping criteria, in priority order:

1. **Semantic cohesion** -- changes that serve the same purpose belong together. A "purpose" is something a reviewer would recognize: "added auth middleware", "refactored date utils", "new CLI commands". Group by _why_ the change exists, not what file type it is.
2. **Cross-file dependencies** -- if file A references file B (e.g. config referencing a new module, AGENTS.md referencing new skills), they belong in the same commit. Follow the dependency, not the directory.
3. **File proximity** -- changes in the same module or package are likely related
4. **Change type** -- pure refactors, test additions, config changes, and feature code should generally be separate commits

Each group becomes a proposed commit. For each, determine:
- Which **files** belong entirely to this commit
- Which files have **hunks split across commits** (needs patch-level staging)
- A **commit message** matching the style inferred from `git log`

**Avoid degenerate groupings.** Dumping everything into one or two commits defeats the purpose -- the user loaded this skill because they want thoughtful organization. Equally, one commit per file is noise. The right number of commits is the number of _distinct purposes_ in the changeset. If 17 files all serve one purpose, that's one commit. If 4 files serve 4 purposes, that's 4 commits.

**Never group by file type or location.** "All skills in one commit, all commands in another, all config in another" is lazy and meaningless. A reviewing skill and a planning skill serve different purposes -- they belong in different commits even though they're both under `skills/`. Conversely, a config change that enables a new feature belongs with that feature, not in a "config updates" commit.

### Present the plan

**Hard gate.** No commits happen until the user approves the plan. No exceptions -- not even "just this one obvious commit first." The entire plan must be presented and confirmed before any `git commit` runs.

Show the user a numbered list:

```
Commit 1: <message>
  - path/to/file.ts (whole file)
  - path/to/other.ts (hunks: lines 10-45)

Commit 2: <message>
  - path/to/config.json (whole file)
```

Ask for confirmation. Accept adjustments (reorder, merge groups, split further, edit messages).

### Execute commits

For each commit in order:

**Whole-file staging:**
```bash
git add path/to/file.ts path/to/other.ts
```

**Hunk-level staging** (when a file is split across commits):

Extract the specific hunks into a patch and apply to the index:
```bash
git diff -- path/to/file.ts > /tmp/full.patch
```
Then edit the patch to include only the relevant hunks, and:
```bash
git apply --cached /tmp/relevant.patch
```

`git reset -p` and `git add -p` are not options since they're interactive. Generate patches instead.

**Practical hunk-level approach:**
1. `git diff -- <file>` to get the full patch
2. Parse the patch to identify hunk boundaries (`@@ ... @@` lines)
3. Write a new patch file containing only the target hunks, preserving headers
4. `git apply --check --cached <patch-file>` to validate before applying
5. `git apply --cached <patch-file>` to stage just those hunks
6. Clean up the temp patch file

If a patch fails to apply, fall back to whole-file staging and tell the user the file couldn't be split.

After staging, commit:
```bash
git commit -m "<message>"
```

Run `git status --short` after each commit to verify the remaining state looks correct. If something is wrong, stop and report.

### Wrap-up

After all commits, run:
```bash
git log --oneline -<N>
```
where N is the number of commits created. Show the user the result.

## Commit Message Style

Infer style from the last 10 commits in `git log`. Match:
- **Format**: conventional commits, imperative, past tense, etc.
- **Casing**: lowercase, sentence case, etc.
- **Scope/prefix patterns**: `feat(x):`, `fix:`, or plain text

If the log has fewer than 3 commits or no consistent style, default to imperative short form (`Add login flow`, `Fix null handling`).

## Common Mistakes

- **Grouping by location.** "All skills in one commit, all config in another" is not meaningful organization -- it groups by file type, not purpose. Instead: planning skills together, review skills together, a config change with the feature it enables. Ask "what would a reviewer want to see as a unit?"
- **Ignoring cross-file dependencies.** If AGENTS.md references new skills, it belongs with those skills -- not in a separate "docs" or "config" commit. Follow the dependency graph when grouping.
- **One giant commit.** If changes span unrelated concerns, split them. The user invoked this skill because they want thoughtful organization.
- **Too many tiny commits.** A one-line config change and the code that requires it belong together. Group by intent, not by file.
- **Silently including out-of-scope files.** If the user said "only X", commit only X. Do not helpfully add Y.
- **Committing before confirmation.** The plan is a hard gate. Never execute a single commit before the full plan is approved -- not even "just this one obvious commit first."
- **Losing changes.** Never `git checkout`, `git restore`, or `git clean` during this process. Only `git reset HEAD` (which preserves working tree) and `git add`/`git apply --cached` (which only touch the index).
- **Broken hunk patches.** Validate patches with `--check` before applying for real.
