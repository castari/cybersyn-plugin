# Cybersyn Plugin (`businessarena/cybersyn-plugin`)

Cross-harness MCP & Skill plugin for **Cybersyn-1** — Business Arena's autonomous business, ambition, and unit-economics model.

- **Remote Streamable HTTP MCP:** `https://businessarena.com/mcp` (`MCP 2025-11-25`)
- **OpenAI-Compatible API:** `https://businessarena.com/v1` (`cybersyn-1`, `cybersyn-1-ops`)
- **Developer Portal & API Keys:** `https://businessarena.com/cybersyn`
- **Pricing:** Pure PAYG (`$0.65 / 1M` input · `$0.07 / 1M` cached · `$2.50 / 1M` output)

## Tools Exposed (4 Read-Only Tools)

| Tool | When to Call |
|---|---|
| `consult_cybersyn` | High-stakes strategy/product/engineering fork (`ambition_10x`, `red_team`, `tie_breaker`). |
| `critique_plan` | Pre-code adversarial review of specs, roadmaps, and architectures. |
| `check_economics` | Sanity-check pricing, margins, build-vs-buy, infra/LLM costs, or payback. |
| `compress_timeline` | Turn a multi-week/month estimate into the fastest credible critical path. |

## Quick Install

Set your API key from `https://businessarena.com/cybersyn`:

```bash
export CYBERSYN_API_KEY="csyn_live_..."
```

### Claude Code
```bash
claude mcp add --transport http cybersyn "https://businessarena.com/mcp" \
  --header "Authorization: Bearer $CYBERSYN_API_KEY"
```

### OpenAI Codex CLI (`~/.codex/config.toml`)
```toml
[mcp_servers.cybersyn]
url = "https://businessarena.com/mcp"
bearer_token_env_var = "CYBERSYN_API_KEY"
```

### Google Antigravity (`~/.gemini/config/mcp_config.json`) & Cursor (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "cybersyn": {
      "url": "https://businessarena.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_CYBERSYN_API_KEY"
      }
    }
  }
}
```

## License

MIT
