---
type: plugin
name: "Grok Bot Lark Bridge"
slug: grok-bot-lark-bridge
tagline: "Self-hosted bridge connecting Lark/Feishu chats to Grok Bot webhook routines."
category: engineering
subcategory: agents-ops
install_steps:
  - "Create a Lark (or Feishu) custom app with Bot capability, and note its App ID, App Secret and Verification Token from the developer console."
  - "Create a Grok Bot webhook routine that will handle inbound Lark messages, and note its webhook URL and sender secret."
  - "Deploy https://github.com/spira-lab/grok-bot-lark-bridge on Railway (root Dockerfile plus a volume at /data) or on Fly.io (deploy/fly/fly.toml), then set the Lark, Grok Bot and bridge secrets as platform variables."
  - "Enable public networking, set BRIDGE_PUBLIC_URL to the generated HTTPS domain, and confirm GET /healthz returns HTTP 200."
  - "In the Lark app's Events & Callbacks, set the request URL to https://<your-domain>/lark/events and subscribe to im.message.receive_v1, then publish a version."
  - "Add allowed Lark user open ids to LARK_ALLOWED_USERS (and group chat ids to LARK_ALLOWED_CHATS); the allowlist denies everything by default."
prompt: "You are helping me set up grok-bot-lark-bridge, a self-hosted TypeScript bridge that connects Lark/Feishu chats to a Grok Bot webhook routine. Read the real documentation before doing anything: the README at https://github.com/spira-lab/grok-bot-lark-bridge and the design notes in https://github.com/spira-lab/grok-bot-lark-bridge/blob/main/ARCHITECTURE.md. Use only the endpoints, environment variables and deploy steps those documents describe; never invent an endpoint, header, field or variable name. Walk me through deploying it on Railway or Fly.io, configuring the Lark app event subscription, and setting the default-deny allowlists. Ask me to enter secrets (Lark App Secret, verification token, webhook secrets, signing keys) directly into the hosting platform's variables; never ask me to paste them into chat and never write them into files in git. Before any step that changes a deployment, sends a Lark message, or posts a notification, tell me exactly what will happen and wait for my explicit approval. Confirm setup with GET /healthz and report which configured flags are true."
works_with: []
project_url: https://github.com/spira-lab/grok-bot-lark-bridge
repo_url: https://github.com/spira-lab/grok-bot-lark-bridge
author:
  handle: "spira-lab"
  url: https://github.com/spira-lab
  platform: github
pricing_note: "Free and open source (MIT). You pay only for your own Railway or Fly.io hosting."
setup_minutes: 30
added_at: "2026-12-21T18:45:00Z"
updated_at: "2026-12-21T18:45:00Z"
status: proposed
---

## What it does

grok-bot-lark-bridge is a self-hosted, open-source (MIT) service written in TypeScript on Node 22 (Hono, SQLite, pino) and packaged as a single Docker container, with reference deployments for Railway and Fly.io. It connects Lark/Feishu instant-messaging chats to Grok Bot webhook routines. It is a server you run yourself, not a shareable Grok Bot link.

Lark expects a fast acknowledgement, while Grok Bot webhook triggers are asynchronous and return no answer body. The bridge closes that gap: it receives Lark events over HTTP at `POST /lark/events` (or optional WebSocket ingress), verifies the verification token and optional encrypt-key signature, deduplicates events in SQLite, and applies default-deny allowlists for users, chats and admins. It acknowledges Lark immediately and can add an emoji reaction to the user's message. It then sends a signed trigger to the Grok Bot routine with the latest message, compact recent history, a callback URL and a per-run capability token.

The routine replies asynchronously by posting `progress`, `delta`, `final` or `error` events to `POST /v1/runs/:id/events`, and the bridge posts those replies back into the Lark chat. A separate HMAC-signed `POST /v1/notify` endpoint lets a routine send proactive notifications to destination aliases, so raw chat ids stay on the bridge. Grok Bot never receives the Lark App Secret or raw chat ids, and logs redact authorization headers and token fields.

## Use it in Grok Bot

Deploy the bridge from the repository (Railway or Fly.io), set the Lark app, Grok Bot routine and bridge secrets as platform variables, point the Lark app's event subscription at `/lark/events`, and add the Lark users or chats that may talk to the bot to the allowlist. Then create a webhook routine in Grok Bot that receives the bridge's trigger payload and posts its answer to the callback URL included in that payload, following the contract in ARCHITECTURE.md. From then on, an allowlisted person can message the Lark bot in a direct chat or mention it in a group, and the routine's reply appears in the same Lark conversation.

The prompt on this page asks the bot to read the README and ARCHITECTURE.md, use only the documented endpoints and variables, keep secrets in the hosting platform rather than in chat or git, and ask for approval before changing a deployment or sending messages.
