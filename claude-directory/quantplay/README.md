# Quantplay for Claude

A trading and investing agent for Indian stock markets. Connect your broker accounts across
10+ Indian brokers, including Zerodha, Upstox, Angel One, Kotak, Finvasia, Flattrade, Alice Blue,
Motilal Oswal, IIFL and Jainam, with one sign-in, then ask Claude in plain English about today's
P&L, open positions, holdings, orders, margins, NIFTY and BANKNIFTY option chains and live prices.

This plugin is read-only: it cannot place, modify or cancel orders, square off positions or
change risk limits. You approve Claude on Quantplay's consent screen and can disconnect it any
time in Quantplay → Settings → AI Integration.

## Install

In Claude, add **Quantplay** from the plugin directory, then sign in to Quantplay when Claude
first uses it. In Claude Code:

```
claude plugin marketplace add quantplay/skills
claude plugin install quantplay@quantplay-skills
```

## Support

- Docs: https://quantplay.tech/blog/quantplay-mcp-server
- Support: https://quantplay.tech/support
- Privacy: https://quantplay.tech/policies/privacy
- Terms: https://quantplay.tech/policies/terms
