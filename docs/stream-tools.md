# Stream Tools

Beyond overlays and chat, LuckyBot manages the rest of the stream from dedicated pages in the sidebar.

Some stream tools have a page of their own in these docs: [Ad Manager](ad-manager.md), [Giveaways and Raffles](giveaways-and-raffles.md), [Mod chat](mod-chat.md), [Stream Summary](stream-summary.md), [Twitch panels](twitch-panels.md), and [Thons](thons.md).

---

## Home

Home shows what is running and what just happened. It is a board of tiles that you arrange yourself. [Getting Started](getting-started.md) walks through it in full; this is the short version.

<!-- shot: home.png | /home | top of Home: Edit Home, Stream info and Running now (crop above Recent activity so no viewer names show) -->

Press **Edit Home** to change the board. Drag a tile by its bar to move it, or use the buttons on the bar to move it, make it wider or narrower, or remove it. **Add a tile** lists the tiles that are not on the board yet, **Start over** goes back to the starting board, and **Done** leaves edit mode. Changes are kept as you make them, on this PC. A tile can be on the board once.

A new Home starts with the first four tiles in this list. The rest are under **Add a tile**.

- **Running now**: what is on right now: overlays, timers, and a thon. Each row opens the page that controls it.
- **Stream info**: edit your title, category, and up to ten tags. Picking a category saves to Twitch immediately; title and tags save with the Save button. It re-reads Twitch every minute and whenever you come back to the window, so a title or category changed somewhere else (the Twitch dashboard, Streamer.bot, a mod) shows up here. A field you are in the middle of editing is left alone.
- **Recent activity**: your latest follows, subs, bits, and raids. In edit mode you choose whether it shows 5, 10, or 15.
- **Your overlays**: your overlays, each with its on and off switch, its address for OBS, and whether it is open in OBS.
- **Thon**: the time left on a running or paused thon. See [Thons](thons.md).
- **Chat bot**: whether the bot is on, and how many commands and timers it has.
- **Shortcuts**: buttons to the pages you open most. You choose which.
- **Ad Manager**: the time to your next ad break, the calendar of breaks for the stream, and a button to run an ad now. See [Ad Manager](ad-manager.md).
- **Notes**: a place to type reminders for the stream. Kept on this PC.
- **Stream info (Twitch)**, **Quick actions (Twitch)**, **Reward queue (Twitch)**, and **Mod actions (Twitch)**: Twitch's own panels inside LuckyBot. Stream info has the go live notification, Quick actions runs an ad, clips, raids, or starts a poll or a prediction, Reward queue lists the channel point requests waiting for you for every reward, and Mod actions is the log of what you and your mods did. You sign in to Twitch inside LuckyBot once and all four use that sign-in. They work in the app only. See [Twitch panels](twitch-panels.md).

A tile added in a later version of LuckyBot is not put on your board for you. Look for it under **Add a tile**.

Above the tiles, the **Getting started** card lists four steps to your first alert on stream. A security banner appears here if an overlay page ever runs script outside LuckyBot's policy (see [Overlays](overlays.md#security-notice)).

A **connection strip** sits above every page, not only Home: one light each for Twitch, OBS, Cloud, and Streamer.bot (plus Home Assistant once it is set up), saying whether each is connected. Streamlabs Desktop takes the place of OBS there while you use it.

---

## Stats

Live counts for followers, subscribers, gifted subs, bits, raids, raiders, and tips, across six tabs. Resubs are folded into subscribers.

![Stats page](images/stats-session.png)
<!-- shot: stats-session.png | /stats | Session tab; the page's stats request answered with made-up counts -->

- **Session**: counts for the current stream. Resets automatically when you go live, or manually with Reset Session. Every value is editable.
- **Totals**: all-time totals. Followers, subscribers, and bits come live from Twitch and are not editable; gifted subs, raids, raiders, and tips can be edited to seed a starting number.
- **Aggregates**: this week and this month (or a rolling 30 days), plus top cheerer, tipper, and gifter leaderboards and an editable all-time gifter board. An **All subs** card adds subscribers and gifted subs together. **Hold weekly/monthly resets until the stream ends** is here too, for streams that cross a boundary: when it is on, a stream running into a new week or month keeps the old totals until you go offline.
- **Labels**: the latest and recent contributor per type (latest follower, latest sub, latest cheerer, tipper, raider). Edit to override what overlays show.
- **Goals**: a target and progress bar for followers, subs, bits, and tips, with a Reset Goals action.
- **Settings**: reset buttons (each one asks "Reset the ... to zero?" before it clears anything); **Aggregation timing** (calendar week and month, or a rolling 30 days); and **Sub counting**.

![Stats settings](images/stats-settings.png)
<!-- shot: stats-settings.png | /stats | Settings tab: Resets, Aggregation timing, Sub counting -->

**Count only subs announced in chat** changes what a "sub" is. Off (default): a renewal counts even when the viewer never shares it, such as a Prime re-sub, a lapsed sub returning, or an offline renewal, which matches how Twitch's own analytics count. On: new subs, shared resubs, and gifted subs count, silent renewals do not, so your counters match what your chat saw. It applies from the moment you turn it on.

The all-time subscriber total follows Twitch's own number. While you are live, a new sub or a gifted sub shows on it the moment it happens, and a resub does not add to it, because a resub does not change how many subscribers you have. When no sub has come in for five minutes it takes Twitch's number again, which picks up the changes no event shows, such as a sub running out. The session, weekly, and monthly counts still count resubs.

Click any count to edit it, for example to match another tracker. Everything here is available to widgets as live variables. See [Widgets](widgets.md).

---

## Polls and Predictions

Twitch polls and predictions on one page, under Engage in the sidebar. This page was called Engagement in earlier versions. Thons used to be its third tab and now have a page of their own: see [Thons](thons.md).

![Polls and Predictions page](images/engagement-polls.png)
<!-- shot: engagement-polls.png | /engagement | Polls tab; Twitch's poll list answered with a running poll ("What game next?") and four past ones -->

- **Polls**: **+ New Poll** takes a question, two to five choices, and a duration from 1 to 10 minutes. While it runs a live results card shows the votes, with **End Poll**. Under it is a sortable poll history, and **Re-Run** on a row starts a new poll with the same question and choices.
- **Predictions**: **+ New Prediction** takes a question, two to ten outcomes, and a window from 1 to 10 minutes. Then **Lock** it, **Pay out** the winning outcome, or **Cancel & refund**. The history has **Re-Run** too, and its rows open a full result breakdown.

![A prediction's result](images/engagement-prediction-result.png)
<!-- shot: engagement-prediction-result.png | /engagement | Predictions tab, a resolved prediction in the history clicked open; Twitch's prediction list answered with made-up ones -->

A poll or prediction started somewhere else (Twitch, a mod, Streamer.bot) shows up here as well.

Live poll and prediction bars also appear on the Activity and Chat pages, and in their pop-outs and docks, while one is running. A poll and a prediction can run at the same time: each has its own bar, the prediction above the poll.

If Twitch needs a new sign-in before a poll or prediction can be made, the page says so in plain words, with a button that takes you to Settings. Sign out and back in there.

A command can start and end polls and predictions with the Twitch action step (see [Commands](commands.md)), and the [Ad Manager](ad-manager.md) can hold an ad break while one is open.

---

## Channel Points

Manage channel point rewards on the left, in two tabs, and answer the redemption queue on the right.

![Channel Points](images/channel-points-editable.png)
<!-- shot: channel-points-editable.png | /channel-points | Editable tab; Twitch's rewards and waiting redemptions answered with made-up ones (five editable, two read-only, three waiting), plus a real command !sr set to run on the Song request reward for the Runs chip -->

- **Editable**: rewards created through LuckyBot. Each reward has **Pause** (or **Resume**), **Disable** (or **Enable**), a **Cooldown** checkbox, **Edit**, and **Delete**. Delete asks first in a pop-up that names the reward.
- **Read-Only**: rewards created on Twitch or by another app. Twitch only lets an app manage rewards it created, so use **Copy to LuckyBot** to make an editable duplicate, then disable the original on Twitch.

### Making or editing a reward

**+ New reward** and **Edit** open the same form:

- **Title**, **Cost**, **Color**, and an optional **Prompt** shown to the viewer.
- **Require the viewer to enter text**.
- **Auto-fulfill (skip the approval queue)**. Leave it off for a reward you want to approve or refund yourself.
- **Cooldown between redemptions**, with the length in seconds under it.
- **Max per stream** and **Max per viewer per stream**. 0 means no limit.

What is set shows as tags on the reward, for example "Queued", "60s cooldown", "5 per stream", or "2 per viewer per stream".

The **Cooldown** checkbox on a reward switches its cooldown on and off without opening the form. Twitch keeps the length while the cooldown is off, so you can turn it back on without typing it again. A reward that has no length yet needs one set in **Edit** first.

A reward that sets off a chatbot command shows a **Runs** chip with that command's name. A command set to run on any redemption shows on every reward with "(any reward)".

### Redemption queue

The **Redemption queue** lists the redemptions waiting for a yes or no, grouped by reward. Each one shows the viewer, what they typed, and how long ago, with a button to approve it and one to reject it. Rejecting gives the viewer their points back. **Approve all** and **Reject all** settle everything waiting for one reward.

Only rewards made in LuckyBot that are not set to Auto-fulfill show here. Twitch lets an app read and settle redemptions only for rewards that same app made, so a Read-Only reward's queue cannot be shown. To see the waiting requests for every reward, add the **Reward queue (Twitch)** tile to Home (see [Twitch panels](twitch-panels.md)), or copy the reward to LuckyBot.

**Also on the Activity feed**, at the top of the queue, adds a **Reward queue** tab at the bottom of the [Activity](activity-feed.md) feed, in the app and its pop-out. The tab shows only while a reward waits for approval, and it slides the same queue up so you can answer it without leaving the feed. The setting is kept per PC and starts off.

### Rewards and commands

A command can do what this page does:

- The Twitch action step can change a reward, and **Refund or approve a viewer's redemption**. On a command that runs on a reward, that settles the redemption that ran it, so a song request can give the points back when the song is turned down. Twitch only gives points back for a redemption that is still waiting, so the reward must not be Auto-fulfill, and it has to be a reward made in LuckyBot.
- The LuckyBot controls step can switch a reward made in LuckyBot on or off.

See [Commands](commands.md).

---

## Moderation

![Moderation page](images/moderation.png)
<!-- shot: moderation.png | /moderation | Twitch's unban requests and blocked terms answered with two made-up requests and six harmless terms -->

- **Unban Requests**: review, approve, or deny pending unban requests. Updates live. Each request shows the viewer's message and has an optional reply box; what you type there is sent with your decision.
- **Blocked Terms**: manage the channel's AutoMod blocked term list. An asterisk works as a wildcard. Removing a term asks first, and an **Undo** bar brings back the last one you removed.

Day-to-day moderation (timeouts, bans, chat modes, Shield mode) lives on the [Chat](chat.md) page.

What you and your mods do also shows as lines in your own chat window, its pop-out, and its dock: a ban or timeout with who did it, to whom, for how long, and the reason if one was given, plus unbans, deleted messages, warnings, cleared chat, chat modes, new or removed mods and VIPs, blocked terms, and unban requests. These lines are never drawn on the chat overlay in OBS. You may need to sign in to Twitch again to get the full list; until then you get bans and timeouts. See [Chat](chat.md).

Two more places to look:

- The **Mod actions (Twitch)** tile on Home is Twitch's own log of what you and your mods did. See [Twitch panels](twitch-panels.md).
- **Mod chat**, the next page in the sidebar, shows a private channel of your own Discord server so your mods can reach you while you are live. See [Mod chat](mod-chat.md).

---

## Video Manager

Browse your VODs and clips.

![Video Manager, VODs](images/video-manager-vods.png)
<!-- shot: video-manager-vods.png | /clips | VODs tab; Twitch's video list answered with six made-up VODs, thumbnails are generated gradients -->

![Video Manager](images/video-manager-clips.png)
<!-- shot: video-manager-clips.png | /clips | Clips tab, Last stream; Twitch's clip list answered with eight made-up clips, thumbnails are generated gradients -->

- **VODs**: browse past broadcasts by date range. **Create Clip** on a VOD opens the clip editor.
- **Clips**: filter by range (last stream, 24 hours, 7 or 30 days, all time, custom) and creator, sort by date or views, open a clip with synced chat replay, copy its link, or download it. **Select** enables multi-select for downloading many clips to a folder at once. Deleting and retitling clips happens on Twitch; the page links straight to the Twitch clips manager.

### The clip editor

The clip editor shows the VOD's player, the VOD timeline with your stream markers, and a draggable 5 to 60 second window for the clip.

- Scroll over the timeline to zoom, drag the bar under it to pan, and press **Fit** to see the whole VOD again.
- Drag the window, or click the timeline, to place the clip. The **-1s** and **+1s** buttons beside **Start** and **End** trim it a second at a time, and **Preview** plays it.
- Give the clip a title and create it. It processes on Twitch for a few seconds; then you can open it, copy its link, or edit it on Twitch.

### The event timeline

LuckyBot keeps a record of each stream it is open for, and the clip editor draws that record against the VOD so you can find the good parts without scrubbing.

![The clip editor with the event timeline](images/clip-editor-timeline.png)
<!-- shot: clip-editor-timeline.png | /clips | Create Clip on the first VOD, then the raid clicked in the list; the stream record (/api/stream-log/range) and the VOD's markers answered with made-up data; Twitch's player is stood in for by an empty one, so the player box is black -->

- A graph sits under the VOD track and scrolls and zooms with it: chat activity as a filled area, your viewer count as a line, a dot for each event, and a numbered badge for each chat spike.
- A list of the stream's moments sits beside the player, each with its time: chat spikes, gift subs, subs, bits, raids, tips, follows, channel point rewards, and title and category changes. A chip for each kind shows or hides it. Follows and rewards start hidden.
- Click a dot, a badge, or a row and the VOD jumps there, with the clip placed from 20 seconds before the moment to 10 seconds after, ready to trim.

Good to know:

- The record starts with version 0.6.421. A VOD of a stream from before that, or of a stream LuckyBot was closed for, has no events, and the editor says so. Clipping still works the same.
- It needs LuckyBot open while you are live. It does not need captions or the chat bot. Everything stays on your PC.
- The same record is behind the Stream Summary page, where clicking a moment opens that stream's VOD here with the clip already placed. See [Stream Summary](stream-summary.md).

---

## OBS

Connect OBS under **Settings > Connections > OBS Studio**. It has three boxes, named the way OBS names them: **Server IP**, **Server Port**, and **Server Password**. In OBS, open Tools, WebSocket Server Settings, tick Enable WebSocket server, and click Show Connect Info. Copy the port and the password from there, and leave Server IP as localhost when OBS runs on the same PC. See [Settings](settings.md#obs-studio).

The OBS page then gives you:

![OBS page](images/obs.png)
<!-- shot: obs.png | /obs | Studio mode off; OBS itself is stood in for by a made-up obs-websocket server on localhost:4455 (five scenes, Gameplay live), with luckybot:obs:enabled set in the browser's storage -->

- **Go Live / Stop Stream** and **Record / Stop Rec** buttons with a status pill, each with a confirmation, plus **Refresh** to reload scenes, sources, and audio.
- A **transition bar**: pick the **Transition** and its **Duration** in milliseconds (transitions with a fixed length, such as Cut, have no duration).
- A **scene switcher** with the live scene tagged LIVE. Click a scene to switch to it live with the chosen transition.
- A **Sources** panel for the current scene. Each source shows an eye and says **Shown** or **Hidden**; click it to switch.
- An **Audio mixer** with a volume slider per input and a speaker button to mute and unmute, split into Visible and Hidden tabs.

LuckyBot reloads the scene list by itself when OBS finishes loading a scene collection.

If OBS cannot be reached, the page says so and links to Settings. The message in Settings names the address that was tried, and tells you when OBS refused the password.

### Studio mode

Turn on the **Studio mode** switch and the page shows **Preview** and **Program** side by side, the same as OBS does. The switch turns studio mode on in OBS itself.

![OBS page in studio mode](images/obs-studio-mode.png)
<!-- shot: obs-studio-mode.png | /obs | same stand-in for OBS; Studio mode switched on, Just Chatting clicked into Preview; the two scene pictures are generated placeholders the stand-in sends as OBS's screenshots -->

- Click a scene to put it in Preview (tagged PREVIEW), then press **Transition** to send it live. Double-click a scene to send it live straight away.
- **Quick transitions** under the Transition button send Preview live with a different transition once, such as Cut or a short or long Fade, then go back to your usual one.
- While studio mode is on, the Sources panel edits the Preview scene, the same as OBS.
- **Picture updates** sets how often the two pictures refresh: 1, 5, or 10 times a second.

### OBS and the rest of LuckyBot

The same connection is used by other parts of the app:

- Chatbot steps can switch scenes, toggle sources and filters, and mute inputs.
- A command can be limited to the OBS scenes you pick, and OBS values can be used in its messages and conditions. See [Commands](commands.md).
- The Ad Manager can start a break when OBS switches to a scene you name, and hold breaks while OBS is on a scene you name. See [Ad Manager](ad-manager.md).
- LuckyBot can refresh one of its own browser sources automatically if the page stops responding, and reloads the ones that stayed blank because OBS was opened first.

With Streamlabs Desktop in place of OBS, the chatbot steps, the scene limit on commands, and **Add to OBS** work. This page does not, and neither do filters. See [Overlays](overlays.md#streamlabs-desktop).

---

## Closed Captions

Live on-screen captions of your microphone, in English. The speech engine runs on your PC, so your voice is never sent online. The page is marked Experimental.

The page has five tabs: **Live captions**, **Overlay**, **Filters**, **Guests**, and **Transcripts**.

To get started:

1. On **Live captions**, pick your microphone and press **Start captions**.
2. On **Overlay**, press **Make the captions overlay**, choose how it looks, and press **Add to OBS**.
3. Talk. Your captions show in OBS, and a transcript of the stream is saved.

### Live captions

![Captions page](images/captions.png)
<!-- shot: captions.png | /captions | Live captions tab before Start (the speech engine is not started), with "How to set it up" opened -->

- **Audio input**: your microphone, or a virtual audio cable such as VB-Cable or VoiceMeeter. **Refresh inputs** looks again if one is missing.
- **Start captions** / **Stop**. While it gets ready the status says what it is doing, such as downloading the speech model. While it runs, a bar shows your microphone level.
- **Speech engine**:
  - **Accurate, with punctuation (Phonon-2)** is the default. It writes punctuation and capitals. The model is about 165 MB and downloads once, the first time you start captions; after that it works offline. On the first start it also times your graphics card, so give it a minute. The page then says what it is running on, for example "Running on your graphics card (..., 69x realtime)".
  - **Basic, for a slower PC** is the earlier engine, with a 40 MB model and no punctuation. If your PC runs the accurate engine too slowly to keep up with speech, the page says so and suggests switching to Basic.
- **Background noise** (accurate engine only): what happens to the sounds between your words. See below.
- **Start captions automatically when LuckyBot opens**.
- **Pause while muted in OBS**: stops captions listening while your microphone is muted. See below.
- A preview box shows each line as it is heard.

Captions keep running when you switch pages, minimize LuckyBot, or put other windows in front of it.

#### Background noise

A speech engine writes the likeliest words for whatever it hears, so a breath after a sentence, key presses, a fan, or a hand on the microphone used to come out as "Yeah" or "Okay". Your microphone now passes through a speech gate that only lets a voice through, so noise is no longer written as words. **Background noise** sets how strict it is:

- **Ignore it (recommended)**: only a voice is captioned. Room noise, breathing, key presses, and clicks are left out. This is the default.
- **Ignore more**: for a loud keyboard or a noisy room. Very quiet speech may be missed.
- **Ignore quiet noise only**: for whispering. Anything loud enough is captioned, a breath included.
- **Caption everything**: every sound goes to the speech engine, which may write words for noise.

The choice is remembered per PC. A desk or microphone stand that rings at the pitch of a voice can still get through now and then.

Sentences also no longer start with a stray "Yeah" or "Okay". The first guess at a sentence waits a moment until the next words back it up, so the first words of a sentence show about half a second later than they used to.

Feed it just your voice, without game audio mixed in, for the most accurate captions. To caption a game or another person's audio, pick a virtual audio cable as the input.

#### Pausing while your microphone is muted

Captions listen to the microphone itself, so muting it in OBS or on a mixer does not stop them by itself. There are two ways to have captions stop when you mute.

**Muted in OBS.** Under **Pause while muted in OBS**, choose your microphone as OBS names it. While that source is muted in OBS, captions stop listening and the status reads "Paused, the microphone is muted in OBS". They start again when you unmute. This needs LuckyBot connected to OBS on the OBS page; while OBS is not connected, captions are not paused. The choice is remembered per PC, and **Off** switches it off.

**Muted on a mixer or on the microphone.** A mute button on a mixer such as a GoXLR, or on the microphone, is one OBS never sees. For that, make a command with a hotkey:

1. On the Chatbot page, make a command and set **When** to **Hotkey**, with a key combination of your choice.
2. Add a **LuckyBot controls** step, set to **Captions** and **Flip** (or one command for **Switch off** and another for **Switch on**).
3. Press the hotkey when you mute, and again when you unmute.

See [Hotkeys](commands.md#hotkeys) and the [LuckyBot controls step](commands.md#luckybot-controls-step). The LuckyBot window has to be open, since captions run in it.

**Stop** always stops captions, paused or not.

The speech model is Phonon-2 by Fermion Research (CC BY 4.0), built on NVIDIA Parakeet TDT.

### Overlay

The captions overlay is set up on this tab. It does not need the New Overlay picker or the code editor.

![Captions, Overlay tab](images/captions-overlay.png)
<!-- shot: captions-overlay.png | /captions | Overlay tab: Make the captions overlay pressed, then Show a sample; the address is the throwaway server's with its token masked -->

1. Press **Make the captions overlay**.
2. Under **Add it to OBS**, press **Add to OBS** and pick a scene. To do it by hand, press **Copy** and paste the address into an OBS Browser Source, set to the width and height the tab shows.
3. Set the look beside the **Preview**. The preview is the overlay itself, scaled down. While captions are stopped it shows a sample line; **Show a sample** and **Sample with a guest** put one there at any time.

The **Look** settings, in groups:

- **Text**: font (93 to pick from, sorted by name, or **Custom (URL below)** for a web font of your own), font size, weight, text color, and uppercase.
- **Style**: outline color and width, background color and opacity.
- **Layout**: vertical position, horizontal position, and text align.
- **Behavior**: max lines, and **Clear after silence (s)**.
- **Guests**: **Names while a guest is on screen**, and **Your name beside your captions** (empty uses your channel name).

A change shows in the preview at once, saves itself a moment later, and reaches OBS by itself.

It is an ordinary overlay underneath: it is in your Overlays list and can be opened in the overlay editor. **Make another one** makes a second captions overlay, for example for another scene, and a menu at the top picks which one you are editing.

If you already had a Closed Captions overlay, the tab finds it and keeps its address. When it was made with an earlier version of LuckyBot, a notice offers **Update the overlay**: your settings are kept, and code you changed by hand in the overlay editor is replaced. Guests' names need the updated overlay.

### Filters

Filters run before anything reaches your overlay or your saved transcripts. Changes save by themselves.

![Captions, Filters tab](images/captions-filters.png)
<!-- shot: captions-filters.png | /captions | Filters tab as it starts: Slurs and Other words with the presets and the five groups -->

- **Slurs**: always hidden. Choose **Remove the word** (the default) or **Show \*\*\* instead**. **Your names** lists names to protect: speech engines sometimes hear a name as a slur, and when a hidden word sounds like one of these names the captions write the name instead.
- **Other words**: five groups, each set to **Leave in**, **Stars**, or **Remove**:
  - Strong swearing
  - Mild swearing
  - Sexual terms
  - Abuse terms
  - Anatomy and medical words

  Three presets set them all at once: **As spoken** (everything left in, the default), **Clean**, and **Family friendly**. **Never hide these words** keeps the words you list whatever the groups are set to. Slurs are hidden regardless.
- **Clean up**: remove filler words (um, uh, er, hmm), remove repeated words ("I I think" becomes "I think"), and capitalize the start of each line and "I".
- **Word fixes**: when the captions hear the left side, they write the right side. Good for your channel name, friends' names, and game words the engine keeps getting wrong. Up to 100.
- **Always hide**: more words to hide, the same way as slurs.
- **Try it**: type a sentence and see what the filters make of it.

The filters also apply to what guests say.

Word lists adapted from the List of Dirty, Naughty, Obscene, and Otherwise Bad Words by Shutterstock (CC BY 4.0).

### Guests

Invite up to 3 people to caption their own microphone onto your captions, for example co-streamers or a podcast guest.

![Captions, Guests tab](images/captions-guests.png)
<!-- shot: captions-guests.png | /captions | Guests tab; LuckyBot Cloud is stood in for (connection and /api/captions/guests answered) with a masked invite link and two made-up guests -->

- Press **Make an invite link** and send the link with **Copy**.
- A guest opens the link in Chrome or Edge on a computer. They need no account and nothing to install. The speech engine runs on their computer (the first start downloads the same 165 MB model there), and only the caption text is sent.
- **On your captions now** lists who joined, with **Talking**, **Connected**, or **Muted** beside each name, and **Mute** and **Remove** buttons. Remove takes someone off; to keep them out, make a new link.
- **Make a new link** or **Turn invites off** removes everyone who joined with the current link.
- While a guest's captions are on screen, each speaker gets a row with their name. On your own, your captions look the way they always do.
- Guest lines go into your transcript under the guest's name.

Inviting guests needs a paid LuckyBot Cloud account connected in Settings, because guests reach you through LuckyBot Cloud and need the internet. Your own captions stay free and work offline. To show guests on stream, update your captions overlay on the Overlay tab if it asks.

### Transcripts

Captions are saved as one transcript per stream. Transcripts stay on your PC.

![Captions, Transcripts tab](images/captions-transcripts.png)
<!-- shot: captions-transcripts.png | /captions | Transcripts tab; the transcript list answered with two made-up streams -->

- **Save a transcript while captions are running** turns saving on or off. A transcript starts with your first finished line.
- **End the transcript when OBS stops streaming or recording** (on by default) finishes the transcript when you stop your stream or your recording in OBS. If you stream and record at once, it ends when the last of the two stops. It needs LuckyBot connected to OBS. **Stop captions then too** also switches captions off at that moment; with it off, your next line starts a new transcript.
- Each transcript has subs, raids, cheers, tips, redeems, game and title changes, stream markers, clips, and chat activity on the same timeline as your words. **Show stream events** hides or shows them.
- **Search every transcript** finds a word or phrase across all of them.
- The name follows your stream title. Rename it to keep your own; clear the name to follow the stream title again.
- **Chat activity** charts chat messages over the stream. Click a bar to jump there.
- **Chat spikes** lists moments when chat ran well above its usual pace, which are good places to look for clips.
- **Chapters** are built from game and title changes and stream markers. **Copy for YouTube** copies them for a VOD description.
- **Export**: text with timestamps, text only, subtitles (SRT) for the VOD, subtitles (WebVTT), YouTube chapters, or everything (JSON).
- **Finish transcript** ends the one being recorded; **Delete** removes a transcript.

### Captions in a browser

[cloud.luckybot.app/captions](https://cloud.luckybot.app/captions) runs the same speech engine in your browser, without the app. It is free with a LuckyBot Cloud account. It has the same filter groups and fonts, and it gives you its own caption overlay address for OBS.
