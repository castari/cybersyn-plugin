# Cybersyn-1 for coding agents

Ask for a second opinion before changing a price, funding a project or promising a date. Business Arena runs four read-only tools over [remote MCP](https://api.businessarena.ai/mcp) using Streamable HTTP, protocol 2025-11-25 (`https://businessarena.com/mcp` also works as an alias).

[Get an API key](https://businessarena.com/cybersyn) · [Agent setup](https://businessarena.com/cybersyn/agents.md) · [Docs](https://businessarena.com/cybersyn/docs) · [Agent index](https://businessarena.com/llms.txt) · [Full manual](https://businessarena.com/llms-full.txt) · [OpenAPI 3.1](https://api.businessarena.ai/v1/openapi.json)

## Choose a tool

| Tool | Required input | Optional input |
| --- | --- | --- |
| `consult_cybersyn` | `decision`, `context` | `mode` selects `ambition_10x` (default), `red_team` or `tie_breaker` |
| `critique_plan` | `goal`, `plan` | `timeline`, `focus` (default `all`) |
| `check_economics` | `bet`, `numbers` | `horizon_months` (default 12) |
| `compress_timeline` | `plan`, `current_estimate`, `target_window` | `non_negotiables` |

For example, ask “Use check_economics to compare a $49 and a $79 plan. We spend $17 per customer per month and $120 to acquire a customer. How much churn can each price absorb?”

The API and remote MCP share one prepaid balance. Per million tokens, `cybersyn-1` costs $0.50 for input, $0.05 for cached input and $2.00 for output. The minimum top-up is $20. Paid credits expire 12 months after purchase.

[Request a launch code](https://businessarena.com/launch#builders) for $100 in 30-day API and remote MCP credits, added on top of your first $20 top-up.

`cybersyn-1` is the only public model, with a 262,144-token context. Use the [API](https://api.businessarena.ai/v1) for long tool loops. MCP calls use a variant tuned for concise advice, capped at 6,400 output tokens and billed as `cybersyn-1`.

## Connect one client

Set `CYBERSYN_API_KEY` in the environment of the client. Keep the key out of version control. Merge the server entry into your existing configuration to preserve other servers.

### Claude Code

Use the included [project configuration](.mcp.json) or add the server with the CLI.

```sh
claude mcp add --scope user --transport http cybersyn https://api.businessarena.ai/mcp \
  --header "Authorization: Bearer $CYBERSYN_API_KEY" >/dev/null && echo "cybersyn added to Claude Code"
```

### Codex

Add this block to `~/.codex/config.toml`.

```toml
[mcp_servers.cybersyn]
url = "https://api.businessarena.ai/mcp"
bearer_token_env_var = "CYBERSYN_API_KEY"
```

### Cursor

Copy the [Cursor entry](mcp.json) into `~/.cursor/mcp.json`. It uses `url` and reads `${env:CYBERSYN_API_KEY}` from Cursor’s environment.

### Antigravity

Antigravity uses `serverUrl`. Follow the [Antigravity setup steps](https://businessarena.com/cybersyn/agents.md) to merge the [server entry](mcp_config.json) into your private local config without printing the key.

## Verify the connection

Restart the client and list tools. You should see the four names above. Read `cybersyn://docs/llms.txt`, `cybersyn://docs/models` or `cybersyn://docs/pricing` without generating tokens. A 401 means the client needs a valid bearer key. Check [billing](https://businessarena.com/cybersyn?tab=billing) if a tool reports insufficient credits.

The [skill](skills/cybersyn/SKILL.md) explains how to choose a tool and report its recommendation.

## License

MIT
