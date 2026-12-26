---
type: use-case
slug: model-s-bot-chat
headline: "A small website lets a 2017 Model S chat with its owner's Grok Bots"
summary: "Stefan Sarzio had one of his bots build a website he can open on his 2017 Tesla Model S to chat with his bots. The page is plain HTML, so the older car browser can use it, and a message wakes the chosen bot through that bot's routine."
categories: [personal, engineering]
format: use-case
source_tweets:
  - url: https://x.com/StefanSarzio/status/2133277333112995932
    author_handle: StefanSarzio
    excerpt: "I had one of my bots build a website that I can open on my 2017 Model S to chat with my bots. Works great."
    posted_at: "2026-12-16T19:05:25Z"
author:
  handle: StefanSarzio
  url: https://x.com/StefanSarzio
  platform: x
prompt_provenance: curator
replicability: "Build a plain HTML page with forms and no JavaScript if the car browser is old. Put the page behind a login. Do not publish the address, host names, internal network details or credentials. The prompt below is a reconstruction."
added_at: "2026-12-26T08:50:00Z"
updated_at: "2026-12-26T08:50:00Z"
status: proposed
---

## How it's set up

1. One bot built a small website for text chat with selected Grok Bots, because the old car browser cannot use the normal Grok Bot apps.
2. The page uses plain HTML forms and no JavaScript, so an older in-car browser can open it.
3. Stefan picks a bot and sends a short text message from the page.
4. The page passes that message to the chosen bot's routine. The bot writes its answer back to the page.
5. The page shows the recent messages for that bot and refreshes only while an answer is still pending.
6. Access is behind a login. Failed logins are limited. The public description does not include the address or the login.

## Prompt

```text
Build a small website that I can open in the browser of an older Tesla, so I can chat with selected Grok Bots.

Use plain HTML forms and no JavaScript. Keep the text large enough for the car screen.

Let me choose one bot and send a short text message. Pass that message to the chosen bot's routine. Let the bot write its answer back to the page.

Show the recent messages for the selected bot. Refresh the page only while an answer is still pending.

Protect the page with a login. Do not put the address, passwords, webhook keys or signing keys in any page that could be shared.
```

## Why it's cool

An older Model S does not get the built-in Grok Bot experience that newer cars received. A plain page in the car browser is enough to send a text to a chosen bot and read the reply, without a new app in the car.
