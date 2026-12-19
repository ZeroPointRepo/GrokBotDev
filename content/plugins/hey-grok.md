---
type: plugin
name: "Hey Grok"
slug: hey-grok
tagline: "macOS menu bar helper for Grok Bot voice: wake word, Call key, Mute key."
category: personal
subcategory: home
install_steps:
  - "On a Mac with macOS 13 or later and Grok Bot in Applications, download Hey-Grok-mac.zip from https://github.com/DadinDenialHQ/hey-grok/releases/latest (v1.3.1)."
  - "Unzip, drag Hey Grok.app into Applications, then open it. The app is not notarized, so the first launch is right-click and Open, or allow it in System Settings > Privacy & Security."
  - "Grant Accessibility when macOS asks, or add Hey Grok under System Settings > Privacy & Security > Accessibility. Without it the app cannot press Grok Bot's voice buttons."
  - "If Say 'hey Grok' is on, allow Microphone and Speech Recognition when asked. Speech stays on the Mac."
  - "Optional: in Settings, change the Call key (default F4) and Mute key (default F5), and set Auto-close idle voice chats (default 15 minutes; choices are 1, 5, 10, 15, 30, 45, 60 minutes, or Never)."
works_with: []
project_url: https://github.com/DadinDenialHQ/hey-grok
repo_url: https://github.com/DadinDenialHQ/hey-grok
founder:
  name: "Drey Hicks"
  x_handle: "DadInDenial"
author:
  handle: "DadinDenialHQ"
  url: https://github.com/DadinDenialHQ
  platform: github
source_url: https://x.com/DadInDenial/status/2134161073552941446
pricing_note: "Free. Public source on GitHub. The repository has no LICENSE file."
setup_minutes: 5
added_at: "2026-12-19T16:32:17Z"
updated_at: "2026-12-19T18:37:47Z"
status: proposed
---

## What it does

Hey Grok is a macOS menu bar companion for Grok Bot voice chat. It stays in the menu bar with no Dock icon and works by pressing Grok Bot's own buttons through macOS Accessibility. Saying "hey Grok" starts a voice chat, or unmutes a muted one. The Call key (default F4) starts or ends a voice chat. If you have already typed text in Grok Bot's message bar, the Call key keeps it: it starts voice and puts your text back in the bar. The Mute key (default F5) mutes and unmutes during a call; holding it works as push-to-talk. Both keys can be changed in Settings. Auto-close hangs up an idle voice chat after 15 minutes by default, or after 1, 5, 10, 15, 30, 45, or 60 minutes, or Never. The menu bar icon shows whether a call is live or muted. Current release: v1.3.1. Requires macOS 13 or later and Grok Bot installed. The prebuilt zip is for Apple silicon (M1 or newer).

## Use it in Grok Bot

Grok Bot does not connect to Hey Grok through an API or MCP server, and there is no prompt for the bot to run. Install the Mac app next to Grok Bot, grant Accessibility, then start a voice chat by saying "hey Grok" or pressing the Call key. Use the Mute key, or click the menu bar icon during a call, when you need the mic off. Read the README at https://github.com/DadinDenialHQ/hey-grok before changing shortcuts: by default the Call and Mute keys act only while Grok Bot or Hey Grok is in front, unless Allow in other apps is turned on. Fallback shortcuts F18 (call) and Command+Shift+0 (mute) work from any app while those keys are enabled.
