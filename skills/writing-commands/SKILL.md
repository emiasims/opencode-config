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
| `description` | yes | Shown in TUI when typing `/`. Keep it short. |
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

## Structure Pattern

Follow the structure from `init.md` / `learn.md`:

1. **Purpose** -- one-line statement of what this command does
2. **Hard constraints** -- numbered, bolded keyword + rule
3. **Domain section** -- what to analyze, what counts, scope
4. **Procedure** -- numbered steps
5. **After writing** -- verification, what to tell the user
6. **Quality checklist** -- `- [ ]` falsifiable items

Omit sections with nothing non-obvious to say. Simple commands may only need a purpose line and `$ARGUMENTS`.

## Guidelines

- **Self-contained.** The command prompt should have everything the agent needs. Reference skills for heavy process, but don't depend on them for basic execution.
- **$ARGUMENTS last.** Place it at the end so user input provides context, not instructions the agent follows before reading the command.
- **Scope carefully.** Commands that try to do too much become unpredictable. Split into multiple commands or defer to a skill.
