# Getting Started

## What you need

- Windows 10 or later (64-bit)
- OBS Studio or any software that supports browser sources
- A Twitch account

That is everything. LuckyBot connects to Twitch directly with your login, so events, chat, and channel actions work with no other software. Streamer.bot and LuckyBot Cloud are optional add-ons covered in Step 5.

---

## Install

Download the latest installer from the [Releases](https://github.com/luckofthelefty/LuckyBotReleases/releases) page and run it. LuckyBot is added to your Start menu and desktop, and updates itself when new versions come out, taking a database backup first.

Only one copy of LuckyBot runs at a time. Clicking the icon again, or opening a LuckyBot link or file, brings you to the LuckyBot that is already running.

---

## First launch

Open LuckyBot. A local server starts on port 58315 and an embedded database initializes automatically. There is nothing else to install or configure.

Click **Sign in with Twitch**. The app shows a code and a link. Open the link in your browser, enter the code, and approve the login. The dashboard opens on the Home page.

Coming from another PC that has LuckyBot on it? Click **Moving from another PC?** on the sign-in page to bring everything over. See [Settings](settings.md#move-to-another-pc).

On a new install, a **Thanks for installing LuckyBot** window comes up once. It names who to ask on Discord (luckofthelefty) and links to this wiki, the Terms of Service, and the Privacy Policy. Click **Get started** to close it, or **Open the Wiki**.

After it comes the **Usage data** notice. It lists what LuckyBot's once-a-day check-in sends and what it never sends. Pick **Sounds good** or **No thanks**. You can change it later under **Settings > System > Privacy**.

---

## Home

![Home page](images/home.png)
<!-- shot: home.png | /home | nine overlays (one open in a second tab, as OBS would have it), three chat timers; the Stream info tile and Recent activity answered with made-up Twitch data -->

Home is a board of tiles that you arrange. A new install starts with four:

- **Running now**: what is on right now: a running or paused thon with its time left, how many timers are on, and how many overlays are on and open in OBS. Click a row to open the page that controls it.
- **Stream info**: edit your title, category, and tags.
- **Recent activity**: the latest follows, subs, bits, and raids.
- **Your overlays**: every overlay with its on and off switch and its address for OBS.

Above the tiles, a **Getting started** card lists four steps to your first alert and ticks them off as you finish them.

### Arranging Home

Click **Edit Home**. Every tile gets a bar with its name and five buttons.

- **Move a tile**: drag it by its bar, or use **Move earlier** and **Move later**.
- **Resize a tile**: **Narrower** and **Wider** change how many columns it takes. The board is four columns wide in a wide window, and fewer in a narrow one.
- **Remove a tile**: the **Remove** button. It can be added again later.
- **Add a tile**: click **Add a tile** and pick from the list. Each kind of tile can be on the board once.
- **Start over** puts the starting board back. **Undo start over** takes that back.

Changes are kept as you make them, on this PC. Click **Done** when you are finished.

![Home in Edit Home mode](images/home-edit.png)
<!-- shot: home-edit.png | /home | same setup as home.png; Getting started card dismissed, then Edit Home and Add a tile clicked -->

The tiles you can add:

| Tile | What it shows |
|------|---------------|
| **Running now** | Overlays, timers, and a thon that are on, each linking to its page. |
| **Stream info** | Your stream title, category, and tags on Twitch. |
| **Recent activity** | The latest events. Choose 5, 10, or 15 rows. |
| **Your overlays** | Every overlay with its switch and its address for OBS. |
| **Thon** | The time left on a running or paused thon. |
| **Chat bot** | Whether the bot is on, and how many commands and timers it has. |
| **Shortcuts** | Buttons to the pages you open most. You choose which while editing Home. |
| **Ad Manager** | The time to your next ad break and the calendar of breaks for the stream, with Run an ad now. See [Ad Manager](ad-manager.md). |
| **Notes** | A place to type reminders for the stream. Kept on this PC. |
| **Stream info (Twitch)** | Twitch's own stream info form, with the go live notification. |
| **Quick actions (Twitch)** | Twitch's own Quick Actions: run an ad, clip, raid, start a poll or a prediction. |
| **Reward queue (Twitch)** | Twitch's own queue of channel point requests, for every reward, not only the ones LuckyBot made. |
| **Mod actions (Twitch)** | Twitch's own log of what you and your mods did: bans, timeouts, deleted messages. |

The four Twitch tiles show Twitch's own pages. They work in the desktop app only, and you sign in to Twitch inside the app once for all of them. See [Twitch Panels](twitch-panels.md).

A tile added in a later version of LuckyBot does not appear on your board by itself. Look for it under **Add a tile**.

---

## Finding your way around

### The connection strip

A strip above every page has one light per connection: Twitch, OBS, Cloud, and Streamer.bot, plus Home Assistant once you have set it up. Each light says whether that connection is working, for example "Signed in", "Sign in again", "Connected", "Not set up", or "Off (optional)". If you use Streamlabs Desktop in place of OBS, its light shows where the OBS one was. Click one to open Settings.

### The sidebar

The sidebar lists the pages in groups:

**Home**: the board of tiles described above.

**Create**

- **Overlays**: make and manage overlays and copy their addresses for OBS. See [Overlays](overlays.md).
- **Media**: your images, video, and audio. See [Media Library](media-library.md).
- **Alert Queues**: how alerts are ordered and timed. See [Alert Queues](queues.md).

**Live**

- **Activity**: every stream event as it happens. See [Activity Feed](activity-feed.md).
- **Chat**: the built-in Twitch chat client. See [Chat](chat.md).
- **Twitch dock**: a button, not a page. It opens Twitch's own panels in one window (desktop app only). See [Twitch Panels](twitch-panels.md).
- **Moderation**: unban requests and blocked terms. See [Stream Tools](stream-tools.md#moderation).
- **Mod chat**: your mods' private Discord channel, shown to you inside LuckyBot. See [Mod Chat](mod-chat.md).
- **Stats**: followers, subs, bits, and other channel numbers. See [Stream Tools](stream-tools.md#stats).
- **Stream Summary**: what happened in each stream: events, chat, and viewers over time. See [Stream Summary](stream-summary.md).
- **Video Manager**: your VODs and clips, with a clip editor. See [Stream Tools](stream-tools.md#video-manager).
- **Ad Manager**: LuckyBot runs your ad breaks on a schedule you set. See [Ad Manager](ad-manager.md).
- **OBS**: scenes, sources, the audio mixer, and stream and record controls. See [Stream Tools](stream-tools.md#obs).
- **Home Assistant**: lights, scenes, and devices. See [Home Assistant](home-assistant.md).

**Engage**

- **Polls and Predictions**: start and end Twitch polls and predictions. This page used to be called Engagement. See [Stream Tools](stream-tools.md#polls-and-predictions).
- **Channel Points**: your rewards and the redemption queue. See [Stream Tools](stream-tools.md#channel-points).
- **Giveaways and Raffles**: a giveaway run from chat, with an overlay. See [Giveaways and Raffles](giveaways-and-raffles.md).
- **Thons**: subathons and points goals. See [Thons](thons.md).
- **Chatbot**: commands, timers, currency, games, and song requests. See [Chatbot](chat-bot.md).
- **Captions** (Beta): live closed captions made on your PC. See [Stream Tools](stream-tools.md#closed-captions).

At the bottom are **Settings** (see [Settings](settings.md)), **Report a bug or idea**, and **Support on Ko-fi**. Under them are your name, the app version, and the **Sign out** button.

The sidebar folds two ways, and both are remembered on this PC:

- **To an icon rail**: the double arrow next to the LuckyBot name folds the whole sidebar down to a narrow strip of icons. Hover an icon to see the page's name. Click the arrow again to bring the names back.
- **By section**: click the **Create**, **Live**, or **Engage** heading to fold that section away, and click it again to open it. The page you are on is never folded away. The icon rail always shows every page.

The dashboard's colors follow the theme you pick under **Settings > Appearance**, on every page. High contrast colors, larger text, easier to read fonts, and other reading options are under [Settings > Accessibility](settings.md#accessibility).

### Guided tours

A spotlight with a short card points at each part of a page in turn:

- **New Overlay**: with no overlays yet, the picker shows a short guide to making your first overlay and adding it to OBS. It carries on in the new overlay's own page. The Overlays page has a **New to overlays?** card with **Show me how** to run it again, and the picker has a **Tour** button.
- **Alert editor**: a tour of the canvas, layers, and settings. It starts by itself when the New Overlay guide brought you there; otherwise use the editor's **Tour** button.
- **Blueprint**: a tour of the command graph in the chatbot, the first time you open one. Replay it from its **Tour** button.

The overlay page and the advanced editor have a **Tour** button too.

---

## Step 1: Create an overlay

Click **Overlays** in the sidebar, then **+ New Overlay**.

![Template browser](images/overlays-template-browser.png)
<!-- shot: overlays-template-browser.png | /overlays | nine overlays made first (so the guide does not start), then + New Overlay clicked; Starter tab selected -->

The template browser has eight tabs:

- **Starter**: ready-made drop-ins. Stream Alerts gives you a full alert set (follow, sub, resub, gift sub, gift bomb, bits, raid) in one click. All seven look alike, so you only add your own pictures and sounds.
- **Basic**: event-driven alerts built in the drag-and-drop visual editor.
- **Static**: always-on graphics.
- **Widget**: goals and live counters, including ready-made follower, sub, and bits goals that need no setup.
- **Charity**: ready-made alerts, a bar, and a goal for a campaign run with Twitch's own Charity tool. See [Goals and Charity](goals-and-charity.md).
- **Reactive**: a character that reacts to events, moving along paths you draw and returning to an idle loop.
- **Avatar**: a character that talks when you talk (a PNGTuber), driven by your microphone or an OBS audio source. See [Avatar Overlays](avatar-overlays.md).
- **Advanced**: an HTML/CSS/JS code sandbox, with templates like Spotify Now Playing, Twitch Polls, and a subathon timer.

There are two easy ways to begin:

- **Answer a few questions.** Click **Set up an alert step by step** at the top of the Starter tab. A window asks what sets the alert off, what it shows, its sound, and how it moves, with a preview beside it. The Static, Widget, Reactive, and Avatar tabs have a setup like it.
- **Start with a full set.** Pick **Stream Alerts**, give it a name, and click **Create**. Every other template works the same way.

![Setting up an alert step by step](images/setup-alert-when.png)

[Overlays](overlays.md#setting-one-up-step-by-step) goes through every step. If this is your first overlay, the picker's guide walks you through it (see [Guided tours](#guided-tours)).

Someone can also send you an overlay as a share link. See [Overlays](overlays.md) for installing one.

---

## Step 2: Add the overlay to OBS

With OBS open, click **Add to OBS** on the overlay's card, pick a scene, and click **Add to OBS** in the window. LuckyBot makes the browser source for you, at the right size.

![Picking the scene in the Add to OBS window](images/add-to-obs.png)

The first time, OBS's WebSocket server has to be switched on. The window shows the steps, and [Overlays](overlays.md#add-to-obs) has them too.

To do it yourself instead:

1. On the overlay's card, click the first round button to copy its address.
2. In OBS, add a new **Browser Source** and paste the address into the URL field.
3. Set the width and height to the size shown on the card (usually 1920 x 1080).

Leave "Shutdown source when not visible" off for alert overlays, so the page keeps its connection to LuckyBot between scenes.

---

## Step 3: Customize an alert

Open the overlay and click any alert to open the editor.

![Visual editor](images/visual-editor-text-selected.png)

1. Pick which events trigger it: on the right panel, open the **Alert** tab, then its **Events** tab.
2. Add and style layers (text, image, video, GIF, audio, shapes) on the canvas.
3. Set show and hide animations, or use the keyframe animator for full timelines.
4. Set the hold duration in the Alert tab's **Duration** tab.
5. Click **Save** or press Ctrl+S.

See [Alerts and Variants](alerts-and-variants.md) and the [Visual Editor](visual-editor.md) for details.

---

## Step 4: Test an alert

Click **Test** in the editor's top bar to play the alert with sample data. Use the arrow next to it and tick **Also fire on live overlays** if you want the test to fire in OBS as well as in the preview. The same menu has **Test as**, to pick which event to test when an alert plays on several, and **Also run commands for this event**, which runs the chatbot commands set to run on that event along with the alert.

Once real events have come in, you can replay any of them from the [Activity Feed](activity-feed.md). Replay tells you which open overlays it reached and which alerts were listening for it.

---

## Step 5: Optional connections

LuckyBot works fully on its own. **Settings > Connections** shows a card for every service with its status and what connecting it adds. These add more event sources:

### Streamer.bot

Connecting a local [Streamer.bot](https://streamer.bot) instance adds YouTube and Kick events and anything else your Streamer.bot connects to. In Streamer.bot, enable the WebSocket server (Servers/Clients > WebSocket Server, default `127.0.0.1:8080`), then set the URL in **Settings > Connections > Streamer.bot** and click **Save & Reconnect**.

### Streamlabs and StreamElements

Tips from both can come straight into the app, free, with nothing else running. Paste your token under **Settings > Connections** in the card for the one you use. For StreamElements, tick **Live events** as well. See [Settings](settings.md#streamlabs).

### LuckyBot Cloud

[LuckyBot Cloud](https://cloud.luckybot.app) has free and paid accounts. A free account installs overlays shared with a link and gives you chat and your activity feed in any browser. A subscription adds Ko-fi, Fourthwall, Streamlabs, and StreamElements events without Streamer.bot, the remote Deck, remote OBS control, and sharing your own overlays. Get a token at cloud.luckybot.app, paste it in **Settings > Connections > LuckyBot Cloud**, and click **Save & Connect**.

When more than one source delivers the same Twitch event, LuckyBot fires exactly one alert. Twitch's own feed wins, then Streamer.bot, then Cloud.

Other connections (OBS Studio, Lumia Stream, Home Assistant, Spotify, TikTok LIVE, TreatStream, Stream Bingo, Stream Deck) are described in [Settings](settings.md).

### Signing in to Twitch again

Some features added in later versions need a Twitch permission that an older sign-in does not have. The page then says Twitch needs you to sign in again. Click **Sign out and in again** under **Settings > Connections > Twitch** and sign in with Twitch once more. See [Settings](settings.md#twitch).

---

## Where to go from here

- [Overlays](overlays.md): manage overlays, import from StreamElements, export and import
- [Alerts and Variants](alerts-and-variants.md): conditions, variants, match modes, the Deck
- [Visual Editor](visual-editor.md): layers, shapes, paths, animations, and the canvas
- [Reactive Overlays](reactive-overlays.md): a character that reacts to events
- [Avatar Overlays](avatar-overlays.md): a character that talks when you talk
- [Advanced Editor](advanced-editor.md): the HTML/CSS/JS sandbox and its API
- [Widgets](widgets.md): goals, counters, and live stats on screen
- [Chat](chat.md): the built-in chat client, moderation tools, and the OBS chat overlay
- [Chatbot](chat-bot.md): commands, timers, currency, watch time, games, song requests, and bot imports
- [Commands](commands.md): every response type, variable, and multi-action step, with examples
- [Stream Tools](stream-tools.md): stats, polls, predictions, channel points, moderation, the Video Manager, OBS control, captions
- [Twitch Panels](twitch-panels.md): Twitch's own pages inside LuckyBot, the Twitch tiles on Home, and the Twitch dock
- [Ad Manager](ad-manager.md): ad breaks on a schedule LuckyBot runs
- [Mod Chat](mod-chat.md): your mods' private Discord channel inside LuckyBot
- [Stream Summary](stream-summary.md): what happened in each stream
- [Giveaways and Raffles](giveaways-and-raffles.md): giveaways run from chat, with an overlay
- [Goals and Charity](goals-and-charity.md): Twitch's creator goals and charity campaigns on stream
- [Stream Credits](stream-credits.md): end-of-stream credits
- [Home Assistant](home-assistant.md): lights, scenes, and devices from your stream
- [Thons](thons.md): subathons and point-a-thons with a live timer and goals
- [Activity Feed](activity-feed.md): view and replay stream events
- [Alert Queues](queues.md): control how alerts are ordered and timed
- [Media Library](media-library.md): your images, video, and audio
- [Settings](settings.md): connections, audio, appearance, accessibility, and system options
