---
type: use-case
slug: calendar-routines-adapt
headline: "Routine calendar events move when work or plans with friends change"
summary: "Stefan Sarzio named this as a beneficial Grok Bot use case: changing routine calendar events such as gym, shopping and sauna so they adapt to individual external changes, including the work schedule and meetings with friends."
categories: [personal]
format: use-case
source_tweets:
  - url: https://x.com/StefanSarzio/status/2128706462247452882
    author_handle: StefanSarzio
    excerpt: "Changing my routine calendar events (like gym, shopping, sauna) to adopt to individual external changes (work schedule, meetings with friends)."
    posted_at: "2026-12-04T04:22:24Z"
author:
  handle: StefanSarzio
  url: https://x.com/StefanSarzio
  platform: x
prompt_provenance: curator
replicability: "Keep the public write-up to the kinds of events Stefan named. Do not add places, addresses, health details or the names of other people. The prompt below is a reconstruction from that short public description."
added_at: "2026-12-26T08:50:00Z"
updated_at: "2026-12-26T08:50:00Z"
status: proposed
---

## How it's set up

1. Recurring personal calendar events, such as gym, shopping and sauna, are treated as routines rather than fixed blocks.
2. When something outside those routines changes, such as the work schedule or a meeting with friends, the bot adjusts the routine events so they still fit.
3. The adjustment is about the individual change, not a one-time rewrite of the whole calendar.
4. The public post does not describe the internal steps, the calendars involved, or any place names. Those stay out of this entry.

## Prompt

```text
Treat my recurring calendar events, such as gym, shopping and sauna, as routines that can move.

When an external change appears, such as a change in my work schedule or a meeting with friends, adjust those routine events so they still fit the new situation.

Change only the affected routine events. Do not rewrite unrelated appointments.

Do not include addresses, health details, or other people's names in anything you write for others.
```

## Why it's cool

A fixed weekly slot breaks as soon as work or a private meeting moves. Letting the bot shift the routine events around those changes keeps the week usable without Stefan rebuilding the calendar by hand.
