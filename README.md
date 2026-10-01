# Gumlet

Claude Code marketplace for the Gumlet MCP plugin (`gumlet-plugin`).

The plugin talks to `https://mcp.gumlet.com/mcp/v1` with OAuth (`gumlet.mcp`). Config lives in `plugins/gumlet-plugin/.mcp.json`.

## Install

```text
/plugin marketplace add gumlet/claude-gumlet-marketplace
/plugin install gumlet-plugin@gumlet-marketplace
```

From a local checkout of this repo:

```text
/plugin marketplace add .
/plugin install gumlet-plugin@gumlet-marketplace
```

The plugin installs disabled. Enable it, then run `/mcp`.

OAuth callback for this plugin: `http://localhost:21342/callback`. The client secret is not stored in this repo.
