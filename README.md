# Quantplay Skills

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-quantplay-skills-26441948/badge.svg)](https://www.tensorblock.co/mcp/servers/github-quantplay-skills-26441948)

Official Quantplay plugin and skills for AI agents: Claude, ChatGPT, Codex, Cursor, GitHub Copilot and any MCP client.

Quantplay connects an agent to your broker accounts across **10+ Indian brokers** through one
sign-in. Ask about positions, holdings, orders, margins, P&L and option chains in plain English.

## The Quantplay MCP server

```
https://mcp.quantplay.tech/mcp/readonly
```

Streamable HTTP, hosted, OAuth 2.1 with PKCE and dynamic client registration. Nothing to install
and no key to paste: the first call opens Quantplay so you can sign in and approve the agent.

Every tool is read-only and annotated (`readOnlyHint`, `destructiveHint`, `openWorldHint`). It
cannot place, modify or cancel orders, square off positions or change risk limits. You can
disconnect any agent in Quantplay → Settings → AI Integration.

**Not financial advice.** Quantplay shows your own account data and market information. It is not professional financial or investment advice, and it does not tell you what to buy, sell or hold. Answers are written by AI from your account data. Check figures in your broker's app before you act on them.

## Install

**Kiro:** one click adds the server. [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=quantplay&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.quantplay.tech%2Fmcp%2Freadonly%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

**Claude Code**

```
claude plugin marketplace add quantplay/skills
claude plugin install quantplay@quantplay-skills
```

Inside a session, the same is `/plugin marketplace add quantplay/skills` then
`/plugin install quantplay@quantplay-skills`. The plugin bundles the skill and the read-only server.

**Any agent that reads skills (skills.sh)**

```
npx skills add quantplay/skills
```

This installs the skill only; add the MCP server above to your agent as well.

**GitHub Copilot**

```
copilot plugin marketplace add quantplay/skills
copilot plugin install quantplay@quantplay-skills
```

This installs the skill and the read-only server from [`plugin.json`](plugin.json) and
[`mcp.json`](mcp.json). In a Copilot session, run `/mcp auth quantplay` to sign in to Quantplay.

**Muse Code**

```
muse plugins marketplace add quantplay https://github.com/quantplay/skills
muse plugins install quantplay@quantplay
muse plugins approve quantplay
```

This installs the skill and the read-only server. Muse holds a third-party plugin's MCP server for
review until you approve it; sign in with your Quantplay account on first connect.

**Grok Build**

Quantplay is waiting for approval in the
[Grok Build marketplace](https://github.com/xai-org/plugin-marketplace/pull/1892). Once it is listed,
type `/marketplace` in Grok Build, find **Quantplay** and press `i`. This installs the whole repo as
one plugin: the skill and the read-only server from [`.mcp.json`](.mcp.json). Sign in with your
Quantplay account on first connect.

**Gemini CLI**

```
gemini extensions install https://github.com/quantplay/skills
```

This installs the skill and the read-only server from
[`gemini-extension.json`](gemini-extension.json). Sign in with your Quantplay account on first connect.

**Hermes Agent**

```
hermes plugins install quantplay
```

This installs the skill and the read-only server from [`plugin.json`](plugin.json) and
[`mcp.json`](mcp.json). Hermes runs the OAuth sign-in on first use.

## Risk limits

Stoploss, target and kill switch are set per broker account in Quantplay, and Quantplay auto-exits
positions when one is breached, whoever opened them. No agent can change the kill switch.

## Privacy

What Quantplay collects, why, how long it keeps it and how to delete it:
[quantplay.tech/policies/privacy](https://quantplay.tech/policies/privacy). In short: an agent sees
only what you approve; Quantplay stores which agents you connected and when they were last used;
it doesn't store your conversations.

## Support

hello@quantplay.tech · [quantplay.tech/policies/support](https://www.quantplay.tech/policies/support)

## License

MIT
