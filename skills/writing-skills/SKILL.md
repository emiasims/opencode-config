---
name: writing-skills
description: Use when creating or editing OpenCode skill definitions -- the SKILL.md files that provide reusable agent behavior
---

# Writing Skills

**Load the instructions style guide skill first** for voice, emphasis, and formatting rules. This skill covers the OpenCode skill format.

## What Skills Are

A skill is a reusable reference guide loaded on-demand by the `skill` tool. Agents see a list of available skill names + descriptions, then load full content when relevant.

## Directory Structure

```
skills/<name>/
  SKILL.md              # required, main content
  supporting-file.*     # only if needed (heavy reference, scripts)
```

Place skills in:
- Global: `~/.config/opencode/skills/<name>/SKILL.md`
- Project: `.opencode/skills/<name>/SKILL.md`

## Frontmatter

```yaml
---
name: writing-skills
description: Use when [specific triggering conditions and symptoms]
---
```

| Field | Required | Rules |
|---|---|---|
| `name` | yes | 1-64 chars, lowercase alphanumeric + single hyphens, must match directory name. Regex: `^[a-z0-9]+(-[a-z0-9]+)*$` |
| `description` | yes | 1-1024 chars, third person, starts with "Use when..." |
| `license` | no | |
| `compatibility` | no | |
| `metadata` | no | String-to-string map |

## Description Rules

The description determines whether the agent loads your skill. Get it right.

**Triggers only, never workflow.** Describe WHEN to use the skill, not WHAT it does internally. If the description summarizes the workflow, the agent may follow the summary instead of reading the full skill.

```yaml
# don't -- summarizes workflow, agent may shortcut
description: Use when executing plans - dispatches subagent per task with code review between tasks

# do -- triggers only
description: Use when executing implementation plans with independent tasks in the current session
```

**Third person.** Descriptions are injected into the system prompt.

```yaml
# don't
description: I can help you with async tests when they're flaky

# do
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently
```

## Body Structure

```markdown
# Skill Name

## Overview
What is this? Core principle in 1-2 sentences.

## When to Use
Bullet list with symptoms and use cases.
When NOT to use.

## Quick Reference
Table or bullets for scanning.

## [Domain-specific sections]
Core content. Inline code for simple patterns.

## Common Mistakes
What goes wrong + fixes.
```

Omit sections with nothing non-obvious to say.

## Token Budget

- SKILL.md body: **under 500 lines**. Split to separate files if approaching this.
- Frequently-loaded skills: aim for **under 200 words**.
- References one level deep from SKILL.md. Never nest reference -> reference.

## Separate Files

Use separate files for:
- Heavy reference (100+ lines): API docs, syntax guides
- Reusable tools: scripts, utilities

Keep inline:
- Principles and concepts
- Code patterns under 50 lines
- Everything else

Reference with `See [filename](filename)` -- the agent reads it on demand, no context cost until loaded.

## Cross-Referencing Skills

Describe the skill by purpose, not by name. The agent matches from its available skills list.

```markdown
# do
**Load the instructions style guide skill first** for voice and formatting.

# don't
**Load the `writing-instructions` skill first** for voice and formatting.
```

Never force-load with `@` -- it burns context whether or not it's needed.

## Naming

- Verb-first, active voice: `writing-skills` not `skill-writing`
- Gerunds work well: `writing-`, `testing-`, `debugging-`
- Name the action or core insight, not the category
