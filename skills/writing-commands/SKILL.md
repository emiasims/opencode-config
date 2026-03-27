---
name: writing-commands
description: Use when creating or editing OpenCode custom command files -- the markdown files in commands/ that define slash commands
---

# Writing Commands

**Load the instructions style guide skill first** for voice, emphasis, and formatting rules. This skill covers the OpenCode command format.

## What Commands Are

A command defines a reusable prompt triggered by `/name` in the TUI. The markdown body is sent to the LLM with placeholders expanded.

## File Format

Place markdown files in:
- Global: `~/.config/opencode/commands/<name>.md`
- Project: `.opencode/commands/<name>.md`

Filename becomes the command name. `test.md` creates `/test`.

```markdown
---
description: Run tests and fix failures
---

Run the test suite and fix any failures.
Focus on the root cause, not just making the test pass.

$ARGUMENTS
```

## Frontmatter Options

| Field | Required | Notes |
|---|---|---|
| `description` | yes | Shown in TUI when typing `/`. Keep it short — this is the only thing the user sees before invoking. |
| `agent` | no | Which agent executes. Defaults to current. If a subagent, triggers subtask by default. |
| `subtask` | no | `true` forces subagent invocation (runs in separate context). |
| `model` | no | Override model for this command. |

## Placeholders

| Syntax | Expands to |
|---|---|
| `$ARGUMENTS` | Everything after `/command ` |
| `$1`, `$2`, `$3`... | Positional arguments (space-separated, quotes for grouping) |
| `` !`command` `` | Shell output injected into prompt |
| `@path/to/file` | File contents included in prompt |

```markdown
---
description: Review recent changes
---

Review these changes and suggest improvements.

Recent commits:
!`git log --oneline -10`

Diff:
!`git diff HEAD~3`

$ARGUMENTS
```

## Structure

Commands are instructional documents — follow the standard skeleton from the instructions style guide:

1. **Purpose** -- one-line statement of what this command does
2. **Hard constraints** -- numbered, bolded keyword + rule
3. **Domain section** -- what to analyze, what counts, scope
4. **Procedure** -- numbered steps
5. **After writing** -- verification, what to tell the user
6. **Quality checklist** -- `- [ ]` falsifiable items

Omit sections with nothing non-obvious to say. Simple commands may only need a purpose line and `$ARGUMENTS`.

## Commands vs. Skills

Commands and skills solve different problems. Pick the right one:

- **Command** when the prompt is self-contained and the user triggers it explicitly. The command body is the entire instruction.
- **Skill** when the behavior is reusable across multiple contexts and the agent decides when to load it. Skills are loaded programmatically, not by the user.
- **Command that loads a skill** when the user triggers the action but the heavy process lives in a skill. The command body is short and references the skill for the workflow.

## Common Mistakes

- **`$ARGUMENTS` not at end.** User input after the command name becomes context. If `$ARGUMENTS` appears mid-prompt, the agent reads user input as instructions before finishing the command body.
- **Overly broad scope.** A command that tries to "analyze, refactor, test, and deploy" is unpredictable. Split into focused commands or defer to a skill for the workflow.
- **Shell placeholders that fail silently.** `` !`git log --oneline -10` `` returns empty if not in a git repo. The command should still make sense if a shell placeholder returns nothing.
- **Missing description.** Without it, the TUI shows the command name with no context. The user can't tell what it does.

## Verification

- [ ] `description` present and short enough to scan in the TUI
- [ ] `$ARGUMENTS` is the last element in the body (if used)
- [ ] Every shell placeholder (`` !`...` ``) is resilient to failure
- [ ] Command body is self-contained — works without requiring a skill to be loaded
- [ ] Scope is narrow enough that the outcome is predictable
- [ ] Follows the standard instructional skeleton (or is simple enough to omit sections)
