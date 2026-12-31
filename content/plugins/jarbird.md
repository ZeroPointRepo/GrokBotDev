---
type: plugin
name: "Jarbird"
slug: jarbird
tagline: "OpenRouter-compatible API for Claude and GPT at lower cost"
category: engineering
subcategory: agents-ops
install_steps:
  - "Create a Jarbird account at https://jarbird.com and get your API key from the dashboard."
  - "Set OPENAI_BASE_URL=https://jarbird.com/api/v1 and OPENAI_API_KEY to your Jarbird key."
  - "Paste the prompt below into your Grok Bot and give it your Jarbird key so it can route requests."
prompt: "You are setting up a Jarbird integration for me inside Grok Bot. First, read Jarbird's documentation at https://jarbird.com/docs/ and the public API description at https://jarbird.com/openapi.json so you understand the exact endpoints and fields. Then integrate via the API by connecting to https://jarbird.com/api/v1 with my Jarbird API key. Use the documentation's exact endpoint and field names; never invent an endpoint or field. When I ask for a chat completion, call the documented chat completions endpoint and return the response. Before any request that writes, sends, or spends money, show me the request details and wait for my confirmation. Confirm the connection first by listing the available models from the documented endpoint."
project_url: "https://jarbird.com"
pricing_note: "Pay-as-you-go; free starter credits available."
setup_minutes: 5
author:
  handle: "jarbirdops"
  url: "https://github.com/jarbirdops"
  platform: github
added_at: "2026-12-31T00:00:00Z"
updated_at: "2026-12-31T00:00:00Z"
status: proposed
---

## What it does

Jarbird gives a Grok Bot a single OpenAI-compatible API endpoint for Claude and GPT requests. It routes each request across independent inference providers, lowers token costs, and keeps charges capped at the OpenRouter list price. The integration uses Jarbird's documented API and keeps credentials in the bot's configuration rather than in the prompt.

## Use it in Grok Bot

Create a Jarbird account and add your API key to the bot's environment. Paste the prompt above into the bot and give it the base URL https://jarbird.com/api/v1. The bot reads the public documentation, uses the exact API endpoints and fields, and asks for confirmation before any request that writes, sends, or spends. The setup and prompt together provide the instructions a Grok Bot needs to call Jarbird and use its responses in ordinary conversation.
