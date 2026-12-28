# LuckyBot

A desktop app for Twitch streamers. From a single window it runs alert overlays, a talking avatar, a full multi-channel chat client, a native chatbot, subathons, moderation tools, channel points, polls and predictions, OBS and Home Assistant control, closed captions with transcripts, and a clip manager. It runs entirely on your machine with a local server and embedded database, and installs in under 100 MB.

LuckyBot connects to Twitch directly with your login. No Streamer.bot required, though connecting one adds more sources. A free [LuckyBot Cloud](https://cloud.luckybot.app) account installs overlays shared with a link and gives you chat and your activity feed in any browser. A subscription adds Ko-fi, Streamlabs, StreamElements, Fourthwall, and custom WebSocket events, the remote Deck, remote OBS control, and sharing your own overlays.

![LuckyBot home](docs/images/home.png)
<!-- shot: home.png | /home | same image as getting-started: Home with the connection status strip and Running now -->

---

## How it works

1. Launch the app. The local server and database start automatically.
2. Log in with Twitch. Events, chat, and channel actions work natively from there.
3. Create an overlay using the drag-and-drop editor, the HTML/CSS/JS code sandbox, a widget, a reactive character, a talking avatar, or a ready-made starter.
4. Click **Add to OBS** and pick a scene.
5. When an event comes in, the matching alert plays.

Optional: connect Streamer.bot over a local WebSocket, or add a LuckyBot Cloud token in Settings. When multiple sources deliver the same event, LuckyBot fires exactly one alert, preferring Twitch's own feed first, then Streamer.bot, then Cloud.

---

## Features

Overlays
- Setup windows that ask a few questions and make the overlay for you: alerts, goals and counters, screens and logos, a character that reacts, a talking avatar
- Add to OBS: puts an overlay into the scene you pick, at the right size, in OBS or Streamlabs Desktop
- Vertical overlays: start one from any template, or make a vertical copy of an overlay you have
- Drag-and-drop visual editor with layers, shapes, groups, motion paths, attachments, animations, keyframe timelines, and a properties panel
- Reactive overlays: a character with a looping idle animation and a reaction per event
- Avatar overlays (PNGTuber): a character whose mouth follows your voice, from a microphone or an OBS audio source, with a hop when you start talking and a blink of its own
- A Visualizer layer that draws your sound as spectrum bars, an LED meter, or a wave
- Full HTML/CSS/JS code sandbox with live preview, configurable fields, a console, and one-click template updates
- Ready-made templates: stream alerts, goal widgets, Spotify now playing, Twitch polls and predictions, subathon timer and goals, weather, sound alerts, and more
- Widget overlays that stay on screen and update live: sub, bits, and follower goals, chatbot counters, and every Stats page variable
- Import your StreamElements overlays and AlertBox, media included
- Export overlays as .beacon files, with an option to bundle media; import by drag and drop
- Share any overlay with a link, images, sounds, and video included (sharing needs a LuckyBot Cloud subscription; installing needs a free cloud account)
- Guided tours for your first overlay, the alert editor, and the chatbot Blueprint
- Groups on the Overlays page, with a switch for a whole group
- A charity kit for Twitch's own Charity tool (alerts, a bar, a goal), a Twitch Goal widget for the goals you set on Twitch, and end-of-stream credits
- A Content Security Policy on every overlay page, with an in-app security notice if a page ever runs script it should not

Alerts
- A play button on every alert and variant that tests it on the page and in OBS
- Multiple alerts per overlay, each bound to one or more event types
- Weighted chance, variants with conditional logic, priority or random selection
- Per-alert duration, queue behavior, chaining, and optional text-to-speech
- Variants that match what a viewer typed, the reward that was redeemed, a counter, or a viewer's currency balance
- An alert that stays on screen until the next one, for a picture that changes with each redemption
- A picture, GIF, video, or sound layer can hold several files and play a different one each time, each with its own volume and trim
- Show and hide animations per layer, plus a keyframe animator for full timelines
- Blocking and non-blocking queues with pause, skip, clear, and mute controls, and a floating Deck to fire alerts by hand

Chat
- Full chat client for your channel: badges, emotes, cheermotes, replies, deleted-message handling, translation, and first-time-chatter highlights
- Moderate other channels in tabs, with mod actions, pins, polls, hype train and ad timers per channel
- Shared chat sessions show a participant banner and attribute messages to their source channel
- TikTok LIVE chat and gifts alongside Twitch
- Pop out any chat to its own window, dock it in OBS, or add styled chat overlays to OBS that restyle live
- 7TV name paints, off until you turn them on, in chat windows and the OBS chat overlay
- Moderation shows as lines in your chat: who was banned or timed out, by whom, and why. Never on the chat overlay
- Mod chat: your mods' private Discord channel shown to you in LuckyBot, with answers and tags

Chatbot
- Custom commands with variables, cooldowns, permission levels, costs, and counters (deaths, wins, anything)
- Blueprint: commands, timers, and walk ons open as a graph where every step is a node, with Branch and Split steps and values you drag from one step onto another
- Advanced actions: more than thirty steps including conditions, fetches, variables, delays, OBS control, Lumia Stream lights, Home Assistant devices, Spotify, key presses, currency, custom scripts, and sound alerts, from a single command
- Event triggers: commands that fire on subs, raids, cheers, follows, and thon grants
- Counters can be dropped onto an overlay in one click and update live as commands run
- Timed messages with cycling groups and spacing, walk ons, viewer queues, and quotes
- A currency with a shop, watch time tracking, casino games, and a builder for your own session minigames (ghost guessing, raffles, closest number)
- Spotify song requests from chat, with mod controls and a fallback playlist
- Import commands, timers, quotes, counters, and balances from Firebot, StreamElements, Nightbot, Streamlabs Cloudbot, Streamlabs Chatbot, and Mix It Up
- Spam filters and banned words
- Messages at a set time of day, commands on a hotkey, commands that only run in chosen OBS scenes, and a step that does things on Twitch (clip, title, poll, refund a redemption, and more)
- Runs from your own account or a separate bot account, server-side, even with the dashboard closed

Thons
- Subathons and point-a-thons run on the server, so OBS reloads and crashes never lose the clock
- Rules per event and tier, happy-hour multipliers, milestone goals, an undo log, and a setup wizard
- Subathon Timer and Thon Goals overlays

Activity feed
- Live feed of events from every connected source, with per-service tabs and filters
- Chips under each event show what it set off: the alert that played, the command that ran, the subathon time it added
- Expand any event to see the full payload; replay past events and see which overlays the replay reached; run it as an OBS dock
- Customize badge labels, display templates, and colors per event type

Stream tools
- Home is a board of tiles you arrange, and a strip above every page shows each connection
- Polls, predictions, and channel point reward management with a redemption queue
- Giveaways and raffles run from chat or the app, with an overlay, sounds, and raffle tickets bought with your currency
- Ad Manager: LuckyBot runs your ad breaks on a schedule, waits for hype trains, raids, polls, and predictions, and can tell chat first
- Stream Summary: every stream's events, chat activity, and viewers on a timeline, and the same timeline in the clip editor
- Twitch's own panels inside the app: stream info, quick actions, the full reward queue, and mod actions
- Moderation page: unban requests and blocked terms
- Video Manager: create clips from VODs with your stream markers, browse and bulk-download clips
- OBS control: Studio mode with Preview and Program, transitions, scenes, sources, audio mixer, and streaming status over obs-websocket, plus automatic recovery of LuckyBot browser sources
- Home Assistant: a page for your lights, scenes, and devices, and a command step with a guard on what viewers may control
- Stats page with editable counts, goals, labels, leaderboards, and a choice of how subs are counted
- Closed captions from an on-device speech engine with punctuation, caption filters, a captions overlay set up in one click, guests who caption their own microphone, and a searchable transcript per stream

Media library
- Manage images, video, audio, and GIFs locally, with bulk select and delete
- Tracks which alerts use a file before you delete it

Other
- Text-to-speech with free built-in voices made on your PC, or via ElevenLabs, Amazon Polly, or TTS.Monster
- Spotify now-playing overlay and playback controls
- Connections for Streamer.bot, OBS, Lumia Stream, Home Assistant, Spotify, LuckyBot Cloud, StreamElements, Streamlabs, TikTok LIVE, TreatStream, Stream Bingo, and the Elgato Stream Deck
- Six color themes that every page of the dashboard follows, and accessibility options: text size, high contrast colors, easier fonts, less movement
- A full backup in one file, locked with a password, for moving to another PC
- Embedded database with scheduled backups, self-healing recovery, and a backup before every update
- In-app feedback that goes straight to the developer

---

## Requirements

- Windows 10 or later (64-bit)
- OBS Studio or any software that supports browser sources
- A Twitch account

Optional:
- [Streamer.bot](https://streamer.bot) for YouTube and Kick events and anything else your Streamer.bot instance connects to
- A [LuckyBot Cloud](https://cloud.luckybot.app) account: free for installing shared overlays and for chat and the activity feed in a browser, a subscription for cloud-relayed events, the remote Deck and OBS control, and sharing overlays
- [Home Assistant](https://www.home-assistant.io) if you want your stream to run your lights and devices

---

## Install

Download the latest installer from the [Releases](https://github.com/luckofthelefty/LuckyBotReleases/releases) page and run it. The app updates itself automatically when new versions come out, taking a database backup first.

---

## Documentation

- [Getting Started](docs/getting-started.md)
- [Overlays](docs/overlays.md)
- [Alerts and Variants](docs/alerts-and-variants.md)
- [Visual Editor](docs/visual-editor.md)
- [Reactive Overlays](docs/reactive-overlays.md)
- [Avatar Overlays](docs/avatar-overlays.md)
- [Advanced Editor](docs/advanced-editor.md)
- [Widgets](docs/widgets.md)
- [Goals and Charity](docs/goals-and-charity.md)
- [Stream Credits](docs/stream-credits.md)
- [Chat](docs/chat.md)
- [Chatbot](docs/chat-bot.md)
- [Commands](docs/commands.md)
- [Stream Tools](docs/stream-tools.md)
- [Giveaways and Raffles](docs/giveaways-and-raffles.md)
- [Ad Manager](docs/ad-manager.md)
- [Mod Chat](docs/mod-chat.md)
- [Stream Summary](docs/stream-summary.md)
- [Twitch Panels](docs/twitch-panels.md)
- [Home Assistant](docs/home-assistant.md)
- [Thons](docs/thons.md)
- [Activity Feed](docs/activity-feed.md)
- [Alert Queues](docs/queues.md)
- [Media Library](docs/media-library.md)
- [Stream Deck](docs/stream-deck.md)
- [Stream Bingo](docs/stream-bingo.md)
- [Settings](docs/settings.md)

---

## What's New

Recent highlights from the 0.6.4xx releases:

- Vertical overlays, and a vertical copy of any wide overlay.
- A play button on every alert and variant, to test it from the overlay's page.
- Streamlabs Desktop works in place of OBS for adding overlays and for commands.
- Setup windows for alerts and every other kind of overlay, and Add to OBS.
- New overlay cards with a picture, and a simpler Stream Alerts starter.
- Tips from Streamlabs straight into the app.
- A full backup for moving to another PC.
- Accessibility options: text size, high contrast, and fonts that are easier to read.
- A Stream Deck plugin, and Stream Bingo.
- Giveaways and Raffles: a page with a tab for each, an overlay, and raffle tickets bought with a currency.
- Moderation shows in your chat as it happens, with the reason for a ban or timeout.
- Ad Manager: LuckyBot runs your ad breaks, with profiles per category and a calendar of the stream.
- Mod chat: your mods' private Discord channel inside LuckyBot.
- Stream Summary, and an event timeline in the clip editor.
- Twitch's own panels on Home and in a dock: stream info, quick actions, the reward queue, mod actions.
- Built-in text to speech voices, free, made on your PC.
- Variants chosen by what a viewer typed, a reward, a counter, or a currency balance, and alerts that stay on screen.
- Several files in one layer, each with its own volume and trim, and a trim slider that shows its times.
- Commands on a hotkey, messages at a set time, commands by OBS scene, a Twitch action step, and a step that switches overlays, alerts, commands, timers, and rewards on or off.
- Twitch creator goals as a widget, variables, and events, and a charity kit.
- Home as a board of tiles and a folding sidebar.

The full changelog lives on the [Releases](https://github.com/luckofthelefty/LuckyBotReleases/releases) page.

---

## License

LuckyBot is free to use. Copyright 2026 LuckoftheLefty, all rights reserved. See the [license](https://github.com/luckofthelefty/LuckyBotReleases/blob/main/LICENSE).

Using LuckyBot is covered by the [Terms of Service](https://luckybot.app/terms.html) and the [Privacy Policy](https://luckybot.app/privacy.html).
