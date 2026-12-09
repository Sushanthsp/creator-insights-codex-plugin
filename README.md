# Creator Insights for OpenAI Codex — v1.3.0

Connects Codex (Desktop App, Work, and Codex CLI) to all **live Creator Insights MCP tools** at `https://api.creatorinsights.in/mcp` via dynamic `tools/list` discovery.

## Option 1: Universal Public Directory (ChatGPT + Codex)

OpenAI uses one universal directory for both ChatGPT and Codex. To publish publicly to Codex users everywhere, upload `../dist/creatorinsights-chatgpt.zip` at [OpenAI Plugins](https://platform.openai.com/plugins).

## Option 2: Git / Local Codex Marketplace (`codex/` package)

1. Install directly from our public GitHub repo (or test locally from `./mcp-plugins/codex`):
   ```bash
   codex plugin marketplace add https://github.com/Sushanthsp/creator-insights-codex-plugin
   ```
   Or copy `.agents/plugins/marketplace.json` and the `creator-insights` folder into `~/.agents/plugins/marketplace.json` / `~/.codex/plugins/` and restart the ChatGPT desktop app.
2. In Codex CLI, run `/plugins` to install and enable `creator-insights`.

## Option 3: Direct Codex CLI MCP Server (`~/.codex/config.toml`)

Add the snippet from `codex-config.example.toml` to `~/.codex/config.toml`, then run:

```bash
codex mcp login creator_insights
codex mcp list
```

Documentation: https://creatorinsights.mintlify.site
