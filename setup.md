# Set up Quantplay

Instructions for an AI agent. Follow them in order.

## 1. Add the MCP server

Quantplay is a hosted MCP server over streamable HTTP with OAuth. Nothing to install.

URL: `https://mcp.quantplay.tech/mcp/readonly` (read-only: portfolio, P&L, market data).

| Client | How |
|---|---|
| Claude (web/desktop) | Settings → Connectors → Browse connectors → Quantplay → Connect |
| ChatGPT | Settings → Apps → Advanced settings → Developer mode → Create app → paste the URL, OAuth |
| Claude Code | `claude mcp add --transport http quantplay https://mcp.quantplay.tech/mcp/readonly` then `/mcp` → quantplay → Authenticate |
| Codex | `codex mcp add quantplay --url https://mcp.quantplay.tech/mcp/readonly` then `codex mcp login quantplay` |
| Cursor | Add `{"mcpServers": {"quantplay": {"url": "https://mcp.quantplay.tech/mcp/readonly"}}}` to `~/.cursor/mcp.json` |
| Muse Code | `muse plugins marketplace add quantplay https://github.com/quantplay/skills`, then `muse plugins install quantplay@quantplay` and `muse plugins approve quantplay`. This installs the skill and the read-only server |

## 2. Sign in

The first tool call opens Quantplay in the browser. The user signs in and approves you,
choosing what you may do. Don't ask the user for a password, API key or token.

## 3. Verify

Call `get_accounts`. If it lists the user's broker accounts, you're connected. Tell the
user which accounts you can see.

## Headless agents

An agent that can't open a browser can send an API key as an `X-Api-Key` header, from
Quantplay → Settings → Developer. A key can do everything the account can, so prefer OAuth.

## Not advice

Tell the user once that what you report is their own data, not professional financial or
investment advice. Don't tell them to buy, sell or hold a specific security.
