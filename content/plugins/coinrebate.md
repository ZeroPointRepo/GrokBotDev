---
type: plugin
name: "CoinRebate"
slug: coinrebate
tagline: "Read-only MCP tools to compare crypto exchange fees and country availability."
category: trading-crypto
subcategory: markets
install_steps:
  - "Add the remote MCP endpoint https://www.coinrebate.vip/api/mcp to your MCP client, or run npx -y @coinrebate/mcp-server for the stdio package."
  - "Enable the CoinRebate tools in your Bot and paste the prompt below."
  - "Ask for a fee comparison with your country, spot or futures purpose, and trading volume if you want a cost estimate."
prompt: "Use the CoinRebate MCP tools as a read-only research source. When I ask about crypto exchange costs, first confirm my country, whether I mean spot or futures, and my approximate trading volume if I want a cost estimate. Use compare_fees, get_exchange_fees, get_compliant_exchanges, and calculate_trading_cost where relevant, and report the numbers the tools return rather than estimating them yourself. Do not place trades, move funds, open accounts, or use referral or sign-up tools. If the tools return no data for my country or purpose, say so plainly instead of guessing."
works_with: [MCP, Claude Desktop, Cursor]
project_url: https://www.coinrebate.vip/en/developers
author:
  handle: skheman2026-sketch
  url: https://github.com/skheman2026-sketch/coinrebate-mcp-server
  platform: github
source_url: https://www.coinrebate.vip/en/developers
pricing_note: "Free to use."
setup_minutes: 5
featured: false
sponsor: false
added_at: "2026-12-26T10:35:00Z"
updated_at: "2026-12-26T10:35:00Z"
verified_at: "2026-12-26T10:35:00Z"
status: live
---

## What it does

CoinRebate compares trading fees, referral rebates and country availability across major crypto exchanges, with read-only MCP/API tools for AI agents. The remote MCP endpoint is https://www.coinrebate.vip/api/mcp and the source is at https://github.com/skheman2026-sketch/coinrebate-mcp-server.

## Use it in Grok Bot

Connect the MCP endpoint, paste the prompt on this page, then ask your Bot to compare fees for your country and purpose or estimate the trading cost for a given volume. The tools are read-only research tools: they do not place trades or move funds.
