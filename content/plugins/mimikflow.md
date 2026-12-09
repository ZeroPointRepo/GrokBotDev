---
type: plugin
name: "MimikFlow"
slug: mimikflow
tagline: "Work your hot B2B leads, replies to approve and booked meetings from the agent"
category: sales
subcategory: prospecting
install_steps:
  - "Create a MimikFlow account at https://mimikflow.com (14-day free trial, no credit card) and connect the channels you prospect on."
  - "In your Grok Bot's connector / MCP settings, add a custom connector at https://mimikflow.com/api/mcp (Streamable HTTP). A browser opens to sign in: MimikFlow uses OAuth 2.1 with dynamic client registration, so there is no API key to paste."
  - "Paste the prompt below into your Grok Bot so the morning lead briefing and reply approvals become a standing capability."
prompt: "You are setting up a MimikFlow integration for me inside Grok Bot. Connect to MimikFlow's hosted MCP server at https://mimikflow.com/api/mcp (Streamable HTTP, OAuth 2.1 - a browser window opens for me to sign in to my MimikFlow account; there is no API key). Read the setup page at https://mimikflow.com/features/mcp and only call tools the server actually exposes - never invent a tool, a field, a lead or a phone number it does not return. Use the read tools freely to answer my questions: list_hot_prospects (today's hot leads and the dated signal behind each one), list_pending_messages (AI-drafted replies waiting for my approval), list_meetings, get_account_overview and get_pipeline_stats. Anything that sends, approves or spends needs my explicit OK first: approve_pending_message, edit_and_approve_pending_message and reply_to_lead send a real message to a real person, so show me the exact recipient and text before you call them; find_prospect_phone costs credits and buy_credits spends money, so tell me the cost and wait for my yes. Confirm the connection by showing me today's hot prospects."
works_with: [HubSpot, WhatsApp]
project_url: https://mimikflow.com
repo_url: https://github.com/mohamedalani/mimikflow-mcp
source_url: https://mimikflow.com/features/mcp
author:
  handle: mimikflow
  url: https://mimikflow.com
  platform: web
pricing_note: "14-day free trial, then from 97 EUR/mo. Phone lookups consume credits."
setup_minutes: 5
added_at: "2026-12-09T17:06:59Z"
updated_at: "2026-12-09T17:06:59Z"
status: proposed
---

## What it does

MimikFlow is an AI SDR for B2B founders, sales teams and agencies. It finds hot leads with dated buying signals (fundraising, hiring, a new role), people engaging with your posts or your competitors' posts, and your profile visitors; it follows them up across LinkedIn, email and WhatsApp in your own voice; it lists the phone numbers it finds so you know who to call first (you make the calls); and its AI setter answers replies and books meetings in your calendar. This plugin connects your bot to your MimikFlow account over MCP (Streamable HTTP, OAuth 2.1), so the bot can read today's hot prospects and their signals, the replies waiting for your approval, your pipeline and your booked meetings, and - only after you confirm - approve or edit a reply, answer a lead, or look up a phone number.

## Use it in Grok Bot

Add the connector, paste the prompt, and ask in plain language: "who are my hottest leads today and why", "who should I call first", "show me the replies waiting for approval", "what meetings got booked this week". The bot answers from the read tools and shows its evidence (the signal and its date for each prospect). Every send, approval or credit spend is shown to you first with the exact recipient, text or cost, and nothing goes out until you say yes. A good standing routine is a morning briefing: hot prospects, the call list, pending replies, then new meetings.
