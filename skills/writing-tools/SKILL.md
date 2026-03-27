---
name: writing-tools
description: Use when creating or editing OpenCode custom tool definitions -- the TypeScript/JavaScript files in tools/ that define functions the LLM can call
---

# Writing Tools

**Load the instructions style guide skill first** for voice, emphasis, and formatting rules. This skill covers the OpenCode custom tool format.

## What Custom Tools Are

A custom tool is a function the LLM can call during conversations, alongside built-in tools like `read`, `write`, `bash`. Defined as TypeScript/JavaScript, but `execute` can shell out to any language.

## File Location

- Project: `.opencode/tools/<name>.ts`
- Global: `~/.config/opencode/tools/<name>.ts`

Filename becomes the tool name. `database.ts` with a default export creates a `database` tool.

## Structure

```typescript
import { tool } from "@opencode-ai/plugin"

export default tool({
  description: "Query the project database",
  args: {
    query: tool.schema.string().describe("SQL query to execute"),
  },
  async execute(args) {
    return `Executed query: ${args.query}`
  },
})
```

## Key Fields

| Field | Purpose |
|---|---|
| `description` | The LLM reads this to decide when to call the tool. Vague descriptions cause wrong invocations or missed invocations. |
| `args` | Zod schema (`tool.schema` or import `z` from `"zod"`). Every arg needs `.describe()` — without it the LLM guesses what to pass. |
| `execute(args, context)` | The function body. Return a string. |

## Context Object

`execute` receives a second `context` argument:

| Field | Value |
|---|---|
| `context.agent` | Current agent name |
| `context.sessionID` | Session ID |
| `context.messageID` | Message ID |
| `context.directory` | Session working directory (CWD) |
| `context.worktree` | Git worktree root |

**`directory` vs. `worktree`:** Use `context.directory` for paths relative to where the user is working. Use `context.worktree` for paths relative to the repo root (e.g. scripts bundled with the tool).

## Multiple Tools Per File

Named exports create separate tools as `<filename>_<exportname>`:

```typescript
import { tool } from "@opencode-ai/plugin"

export const list = tool({
  description: "List items in the store",
  args: {},
  async execute() { /* ... */ },
})

export const add = tool({
  description: "Add an item to the store",
  args: {
    item: tool.schema.string().describe("Item to add"),
  },
  async execute(args) { /* ... */ },
})
```

`store.ts` with these exports creates `store_list` and `store_add`.

## Calling Other Languages

The definition file must be TypeScript/JavaScript. Shell out from `execute` for other languages:

```typescript
import { tool } from "@opencode-ai/plugin"
import path from "path"

export default tool({
  description: "Run analysis script",
  args: {
    target: tool.schema.string().describe("File to analyze"),
  },
  async execute(args, context) {
    const script = path.join(context.worktree, ".opencode/tools/analyze.py")
    const result = await Bun.$`python3 ${script} ${args.target}`.text()
    return result.trim()
  },
})
```

## Common Mistakes

- **Missing `.describe()` on args.** The LLM has no way to know what a bare `tool.schema.string()` expects. Every arg needs a description.
- **Returning objects instead of strings.** `execute` should return a string the LLM can read. Serialize structured data before returning.
- **Accidental name collision.** A custom tool with the same name as a built-in replaces it silently. Use unique names unless you intend to override. Disable built-ins via [permissions](https://opencode.ai/docs/permissions/) instead.
- **Mixing up `directory` and `worktree`.** `context.directory` is the user's CWD. `context.worktree` is the repo root. Using the wrong one produces wrong paths in monorepos or nested directories.
- **Throwing bare exceptions.** Return a descriptive error string instead. A thrown exception gives the LLM a stack trace, not useful context.

## Verification

- [ ] `description` is specific enough for the LLM to know when to call it
- [ ] Every arg has `.describe()` with a clear explanation
- [ ] `execute` returns a string (not an object)
- [ ] Error cases return descriptive messages, not thrown exceptions
- [ ] Tool name does not collide with a built-in (unless intentional override)
- [ ] `context.directory` vs `context.worktree` used correctly for all paths
