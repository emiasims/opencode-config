---
description: Install starsim_ai skills and context7 MCP into the current project
model: opencode/kimi-k2.5
---

Set up this project for starsim development. Perform these steps in order:

## 1. Ensure opencode.json exists

If `opencode.json` does not exist in the working directory root, create it with:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-opus-4-6",
  "agent": {
    "general": {
      "model": "anthropic/claude-sonnet-4-6"
    },
    "explore": {
      "model": "anthropic/claude-sonnet-4-6"
    },
  },
  "mcp": {
    "context7": {
      "type": "remote",
      "url": "https://mcp.context7.com/mcp",
    },
  },
}
```

Preserve any existing keys. Only add `mcp.context7` if not already present.

## 2. Ensure starsim_ai repo is available and up to date

If `~/Projects/starsim_ai` does not exist, clone it:

```bash
git clone https://github.com/starsimhub/starsim_ai.git ~/Projects/starsim_ai
```

If it already exists, pull latest:

```bash
git -C ~/Projects/starsim_ai pull
```

## 3. Link skills into the project

Create `.opencode/skills/` if it doesn't exist. Then symlink the two skill directories:

```bash
ln -s ~/Projects/starsim_ai/plugins/starsim/skills/* .opencode/skills/
ln -s ~/Projects/starsim_ai/plugins/disease_modeling/skills/* .opencode/skills/
```

This links all starsim skills (starsim-dev, starsim-style, sciris, stisim) and disease modeling skills (basic_epi_modeling, sir-models, sir-elaborations, parameter-estimation, surveillance, vaccination, vectors).

## After setup

Tell the user what was done and list the linked skills.

$ARGUMENTS
