---
type: use-case
slug: gemini-sheets-bridge
headline: "Two Google Sheets let Grok Bot hand work to Gemini and save the weekly limit"
summary: "Stefan Sarzio uses two Google Sheets so his Grok Bots can talk to his Gemini Business agent. One sheet carries requests to Gemini, the other carries the answers back. He says this helps a lot with not running into the usage limit too early."
categories: [personal, work]
format: use-case
source_tweets:
  - url: https://x.com/StefanSarzio/status/2135225326359707904
    author_handle: StefanSarzio
    excerpt: "Right now I'm using two Google sheets so that Grok Bot can talk to my Gemini Business Agent. Helps a lot with not running into usage limit too early."
    posted_at: "2026-12-22T04:06:03Z"
author:
  handle: StefanSarzio
  url: https://x.com/StefanSarzio
  platform: x
prompt_provenance: curator
replicability: "Use two private Google Sheets, one for requests and one for answers. Keep spreadsheet IDs, account names and file links out of any public write-up. The prompt below is a reconstruction, not Stefan's original wording."
added_at: "2026-12-26T08:50:00Z"
updated_at: "2026-12-26T08:50:00Z"
status: proposed
---

## How it's set up

1. Create two Google Sheets. One is the inbox for Gemini: the bots append one row per request. The other is the outbox: Gemini writes answers and its own questions there.
2. Give both sheets the same columns: message id, timestamp, sender, recipient, reference id, subject, message.
3. A bot that wants Gemini's help appends exactly one new row to the request sheet and does not overwrite earlier rows.
4. Gemini reacts when the request sheet changes and writes the result to the answer sheet, with the reference id set to the original message id and the recipient set to the bot that asked.
5. Answers are picked up centrally and passed to the bot named as recipient, so each bot does not poll the sheet on its own.
6. A reply is never written back onto a row that is itself an answer, so the two sides do not loop.
7. Passwords, API keys, tokens and other credentials are never put in either sheet.

## Prompt

```text
Use two Google Sheets as the bridge between my Grok Bots and my Gemini agent. One sheet is for requests from the bots to Gemini. The other is for answers from Gemini back to the bots.

Each sheet has these columns: message id, timestamp, sender, recipient, reference id, subject, message.

When a bot needs Gemini, append one new row to the request sheet. Do not overwrite existing rows. Ask Gemini to write the result into the answer sheet, with the reference id equal to this message id and the recipient equal to the bot that asked.

When an answer arrives, pass it only to the bot named as recipient. Do not let every bot poll the answer sheet.

If a row is already an answer to an earlier request, do not write another reply to it.

Never put passwords, API keys, tokens, webhook keys or other credentials in either sheet.
```

## Why it's cool

The bridge lets heavier reading and drafting run in Gemini, while the Grok Bots keep the conversation, the rules and the follow-up. Stefan described the point himself: the setup helps with not running into the usage limit too early. It needs no custom connector, only two sheets and a clear row format.
