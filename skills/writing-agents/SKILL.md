---
name: writing-agents
description: Use when creating or editing OpenCode agent definitions -- primary agents or subagents, as markdown files or JSON config
---

# Writing Agents

**Load the instructions style guide skill first** for voice, emphasis, and formatting rules. This skill covers the OpenCode agent format.

## Agent Types

| Type | Mode | How invoked | Built-in examples |
|---|---|---|---|
| Primary | `mode: "primary"` | Tab to switch, always visible | Build (full tools), Plan (restricted) |
| Subagent | `mode: "subagent"` | `@name` mention or auto-dispatched by primary agents via Task tool | General (multi-step), Explore (read-only) |
| Both | `mode: "all"` (default) | Either way | -- |

## File Format

Default to markdown agent files. Place them in:
- Global: `~/.config/opencode/agents/<name>.md`
- Project: `.opencode/agents/<name>.md`

Filename becomes the agent name. `review.md` creates a `review` agent.

To configure via `opencode.json` instead, see the [agents docs](https://opencode.ai/docs/agents/).

```markdown
---
description: Reviews code for quality and security issues
mode: subagent
model: anthropic/claude-sonnet-4-20250514
temperature: 0.1
permission:
  edit: deny
  bash:
    "*": ask
    "git diff*": allow
    "git log*": allow
---

You are a code reviewer. Focus on:

- Security vulnerabilities and input validation
- Performance bottlenecks
- Edge cases and error handling

Provide constructive feedback. Do not make changes directly.
```

## Frontmatter Options

| Field | Required | Notes |
|---|---|---|
| `description` | yes | What the agent does and when to use it. Models use this to decide invocation. |
| `mode` | no | `"primary"`, `"subagent"`, or `"all"` (default) |
| `model` | no | `provider/model-id`. Primary agents use global default; subagents inherit from invoking agent. |
| `temperature` | no | 0.0-0.2 for analysis, 0.3-0.5 general, 0.6-1.0 creative |
| `top_p` | no | Alternative to temperature for diversity control |
| `steps` | no | Max agentic iterations before forced text response |
| `hidden` | no | `true` hides subagent from `@` autocomplete (still invocable by Task tool) |
| `disable` | no | `true` disables the agent entirely |
| `color` | no | Hex (`#FF5733`) or theme color (`primary`, `accent`, `error`, etc.) |

Additional frontmatter fields pass through to the provider as model options (e.g. `reasoningEffort`).

## Permissions

Configure per-tool access in frontmatter under `permission:`.

```yaml
permission:
  edit: deny          # deny | ask | allow
  bash:
    "*": ask          # default for all commands
    "git status*": allow
    "git push*": ask
  webfetch: deny
  task:               # controls which subagents this agent can invoke
    "*": deny
    "my-helper-*": allow
  skill:
    "*": allow
    "internal-*": deny
```

Last matching rule wins. Put `*` first, specific patterns after.

## System Prompt Body

The markdown body after frontmatter is the agent's system prompt.

- **Role first.** One sentence: what this agent is.
- **Focus areas.** Bullet list of what to pay attention to.
- **Constraints.** What NOT to do + alternative.
- Keep it short. The model is smart; don't over-explain.
