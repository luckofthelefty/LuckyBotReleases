# Chat

The Chat page is a full Twitch chat client: read and send chat, run moderation, and manage other channels you moderate, all inside LuckyBot. It works natively from your Twitch login.

![Chat page](images/chat.png)
<!-- shot: chat.png | /chat | made-up chat lines, a follow and a resub card and two moderation lines sent down a stand-in for the chat stream (/api/twitch/chat-ws), with a made-up badge map -->

---

## The chat view

Messages show badges, emotes (including BetterTTV, FrankerFaceZ, and 7TV), animated cheermotes, replies, and pronouns. First-time chatters and first messages of the stream can be highlighted, @-mentions of you can be colored, and non-English messages can show an English translation underneath.

New 7TV, BetterTTV, and FrankerFaceZ emotes show up on their own: every chat window checks for new ones every 5 minutes. When a channel emote and a global emote share a name, the channel's own emote wins.

Names in another script (Chinese, Korean, Japanese, Cyrillic, and so on) show the way Twitch shows them, with the login in parentheses, for example "小明 (xiaoming88)". That applies to chat messages, event cards, gift recipients, and the activity feed.

Power-Up message effects and gigantified emotes render like native Twitch. Deleted and banned messages are struck through or removed, based on your setting.

Hover a message for quick actions: copy, reply, pin, shoutout, and moderation actions. Hover a username for the mod menu: **Delete message**, **Timeout** (with **Purge (1s)** and set lengths), **Warn**, and **Ban**. Ban asks for a second click ("Click again to ban ...") before it goes through. Click a username for the viewer card, which shows their history in your chat and their watch time. In the desktop app, once you have signed in to Twitch inside LuckyBot, a name click opens Twitch's own viewer card instead (see [Twitch's own viewer card](#twitchs-own-viewer-card)).

During a shared chat session, a banner at the top shows the participating channels, and messages from other channels are tagged and shown with the source streamer's picture. With TikTok LIVE connected, TikTok chat appears in the same view tagged TT.

Event cards for subs, gifts, bits, raids, follows, channel points, watch streaks, and mod anniversaries appear inline. A mod anniversary card shows the moderator's message with its emotes when they share one. Repeated TikTok "shared the stream" cards collapse into one card with a count. A single gifted sub shows as one gift sub card with the viewer who got it, not as a gift bomb of one.

### Twitch's own viewer card

Twitch's own viewer card has things LuckyBot's card cannot show, such as mod comments and the viewer's full history in the channel. In the desktop app you can sign in to Twitch inside LuckyBot once. After that, clicking a name in Chat opens Twitch's card in a window of the app, and LuckyBot's own card is skipped.

Until you have signed in, LuckyBot's card opens as before, with a line that explains this and a **Connect to Twitch** link. The link shows Twitch's sign-in page in a window. When you are signed in, the window closes and that viewer's Twitch card opens. **Open on Twitch** on LuckyBot's card opens the same Twitch card.

This is the same Twitch sign-in the Twitch tiles on Home and the Twitch dock use. See [Twitch Panels](twitch-panels.md).

### Moderation lines

When someone is banned or timed out on your channel, your chat window, pop-out, and dock show a line with who did it, to whom, for how long, and the reason if one was given. Other moderation shows the same way: unbans, deleted messages, warnings, cleared chat, chat modes (slow, followers, subs, emote, unique), new or removed mods and VIPs, raids, blocked terms, and unban requests.

Two rows under **Chat settings > Events** switch them on and off and set their colors: **Bans and timeouts** and **Other moderation**. Both start switched on, and both can be set per channel. Channels you moderate file their moderation lines under the same two rows.

![Chat settings, Events tab](images/chat-settings-events.png)
<!-- shot: chat-settings-events.png | /chat | chat settings (the menu button at the top right), Events tab, cropped to the settings window: the rows Bans and timeouts and Other moderation -->

These lines are for you only. They are never drawn on the chat overlay in OBS.

Twitch needs two newer permissions for the full list. If you signed in to LuckyBot before this was added, you get bans and timeouts only, still with the reason. Sign out of LuckyBot and sign in with Twitch again to get the rest.

### Mod chat cards

If you have set up [Mod Chat](mod-chat.md), a message one of your mods writes in your private Discord channel can show as a card in your own chat windows, with its pictures and GIFs. Click the card, type in the box that opens, and press **Send**: your answer goes back to Discord as a reply to that message. The card then shows what you answered.

The **Mod chat** row under **Chat settings > Events** sets the card's color and hides or shows it. Mod chat cards are never drawn on the chat overlay in OBS. Setup is covered in [Mod Chat](mod-chat.md).

### Reminders only you see

Some cards are private notes from LuckyBot to you: a reminder set for a time of day in the chatbot, or a notice that a command could not run. They show in your own chat windows and are never sent to Twitch. The chat overlay in OBS does not draw them.

### 7TV name paints

7TV users can pick custom name colors: gradients, image paints, and shadows. LuckyBot can show them, but it is off until you turn it on, because each chatter costs a lookup with 7TV.

- **Chat, popouts, and the OBS dock**: open chat settings and tick **7TV name paints** under Emote Extensions.
- **OBS chat overlay**: on the Chat Overlay page, tick **Show 7TV name paints**. The overlay in OBS picks it up without a new URL.

Chatters without a paint keep their Twitch color. On the OBS overlay a painted name gets a dark edge so it stays readable over gameplay.

![Chat settings, Display tab: Emote Extensions](images/chat-settings-display.png)
<!-- shot: chat-settings-display.png | /chat | chat settings (the menu button at the top right), Display tab, cropped to the top of the settings window: Emote Extensions with 7TV name paints and Refresh emotes now -->

---

## Toolbar

Above the chat: **Marker** (drop a stream marker), **Clip** (create a clip), **Raid** and **Cancel raid**, **Shoutout**, the next ad countdown with a **Snooze ad** button, **Clear chat**, and the chat settings menu.

A collapsible **Mod** strip toggles Slow, Followers-only, Subs-only, Emote-only, and Unique-chat modes, plus Shield mode.

While a raid is outgoing, a bar shows the target, the live count of viewers ready, and a countdown, with a Cancel button. Live bars for hype trains, polls, predictions, and ads appear the same way.

### The Piñata bar

A Twitch Piñata gets a bar of its own at the top of a chat tab, in your own channel and in channels you moderate. It shows:

- how battered the Piñata is, in Twitch's own word,
- the last hit: who landed it and how big it was,
- the emote chat gets if it breaks,
- the time left,
- when it is over, whether it was broken.

There is no percent and no filling bar. A Piñata has no health bar on Twitch either: any contribution could be the one that breaks it.

Twitch has not published Piñatas for developers yet, so the bar is built from what Twitch sends to its own chat page. It was built from one real Piñata that ran out of time. One that breaks has not been seen yet.

---

## Sending

Type in the compose bar and press Enter. An emote picker, @-mention autocomplete, and :emote: autocomplete are built in. **Announce** sends the message as a Twitch announcement.

Slash commands are supported: `/ban`, `/unban`, `/timeout`, `/untimeout`, `/purge`, `/shoutout` (`/so`), `/clear`, `/raid`, `/unraid`, `/marker`, `/announce` (with color variants), `/slow`, `/followers`, `/subscribers`, `/emoteonly`, `/uniquechat` (each with an off variant), `/me`, `/commercial`, and `/help`. If a slash command fails (for example an ad on cooldown), the reason shows to you in chat instead of being posted to Twitch.

Messages can be sent from your account, or from a bot account via the Sending tab in chat settings.

---

## Moderating other channels

The tab bar holds your own channel plus any channels you moderate. Click **Add a channel to moderate** to pick from channels where you are a moderator.

Each moderated tab is a full chat view with mod actions, pinned messages, channel point redemptions, polls, hype train and ad timers, and event cards (subs, gifts, raids) for that channel. Shared chat is attributed there too. Tabs drag to reorder, and each has a popout button and a remove button.

---

## Popouts and OBS

- Any chat tab can pop out to its own window, and popouts can be set to open at startup per channel.
- Chat and the Activity feed can share one pop-out window. See below.
- **Chat settings > Popouts & Overlays** has an **OBS chat dock URL** you can add in OBS as a Custom Browser Dock, so chat lives inside OBS.
- The same tab links to the **Chat Overlay** page for showing chat on stream. See below.

### Activity and Chat in one pop-out

In the desktop app, the Activity feed and your own chat can sit in one window as two tabs, **Activity** and **Chat**. Both stay loaded, so chat and the feed keep running behind the tab you are not looking at.

There are three ways to get it:

- **Chat settings > Popouts & Overlays**, the **Activity and Chat** button.
- The second pop-out button in the Activity feed's header.
- Drag one of the two pop-outs and let go with the pointer on the title area at the top of the other. They join where the other window stood. Windows that only overlap are left alone.

The tab bar has **Keep on top**, which keeps the window above other windows, and **Split**, which goes back to two windows.

LuckyBot remembers which way you left them. If the two were one window when you last used them, they open as one window again at startup, where it stood, in place of the Activity feed and own chat pop-outs your startup settings name. Split them, or open one by itself, and they go back to opening separately.

---

## Chat overlay for OBS

The Chat Overlay page (Chat settings > Popouts & Overlays > Chat overlay) styles the chat your viewers see on stream. The running OBS source restyles itself within a few seconds of any change, no refresh needed, and your own chat windows are unaffected.

![Chat overlay setup](images/chat-overlay-setup.png)
<!-- shot: chat-overlay-setup.png | /chat-overlay-setup | the page as it opens on a new account (the Default overlay), after made-up chat lines were sent to /chat; the preview shows them with its demo chat -->


- **Text**: size, font (a list of Google Fonts or any custom Google Font name), bold, all caps, message on its own line, hide usernames.
- **Look**: outline and shadow strength, emote size, line spacing, which badges show, profile pictures, shared chat avatars, chat GIFs, 7TV name paints, timestamps, and dimming of shared chat and raid messages.
- **Motion**: the new-message animation (slide, fade, pop), hide after N seconds, newest at the top or bottom, and a transparent, dimmed, or dark background.
- **Filters**: hide known chat bots, hide `!commands`, and hide specific users. Event cards follow the Events tab of your chat settings, except the ones that are for your eyes only: Mod chat cards, moderation lines, and private reminders are never drawn on the overlay, whatever the settings say.

The live preview is the real overlay running a demo chat. Click **Copy OBS browser source URL** and add it in OBS as a Browser Source; 480 x 800 is a good starting size.

### More than one chat overlay

Different scenes can use different fonts and looks. The **Editing overlay** bar at the top of the page lists your chat overlays, starting with **Default**. Click **New overlay**, give it a name (for example "Just Chatting scene"), and it starts as a copy of the overlay you were editing. Every overlay has its own OBS URL: pick it in the bar, style it, then **Copy OBS browser source URL** and paste that into the browser source for that scene. Rename and Delete apply to named overlays; Default always exists, and any overlay URL copied before this feature existed keeps showing the Default style. Event cards and the Events tab filters are shared by all overlays.

---

## Chat settings

The settings menu has five tabs (Popouts & Overlays is in the desktop app only):

- **Display**: emote extensions (BetterTTV, FrankerFaceZ, 7TV, and 7TV name paints), text size, badges, pronouns, timestamps, translation, first-time and mention highlights, trusted links. **Refresh emotes now** reloads 7TV, BetterTTV, and FrankerFaceZ emotes in every open chat window and the OBS chat overlay at once, which is handy right after you add an emote.
- **Events**: which event cards appear in chat and their colors, for all channels or for one channel picked in the **Channel** list. The rows are Subs / Gifts, Bits / Cheers, Raids, Follows, Announcements, Super Chats, Channel Points, TikTok Gifts, TikTok Follows, TikTok Subs, TikTok Shares, Mod chat, Bans and timeouts, Other moderation, and Other. Under them, **Gift bomb recipients** sets what happens to the "gifted a sub to" lines under a gift bomb card: **Hidden**, **Collapsed behind a caret**, or **Expanded**. Clicking a caret in chat overrides the choice for that one bomb.
- **Moderation**: whether deleted messages and the messages of banned or timed out users are struck through or removed entirely.
- **Sending**: send as your account or a bot account. Sending as a bot account goes through Streamer.bot, which has to be connected.
- **Popouts & Overlays**: popout windows, the **Activity and Chat** window, startup auto-open per channel, the OBS dock URL, the Chat Overlay page, and a chat connection reset.
