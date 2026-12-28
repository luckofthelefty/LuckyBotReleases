# Settings

The Settings page has five tabs: **Connections**, **Audio**, **Appearance**, **Accessibility**, and **System**. System only appears in the desktop app. LuckyBot remembers the tab you were on.

![Settings, Connections tab](images/settings.png)
<!-- shot: settings.png | /settings | Connections tab with the Streamer.bot card chosen; Stream Deck and Streamlabs Desktop answered as not there -->

---

## Connections

Connections opens on a grid of cards, one per service: Twitch, LuckyBot Cloud, Streamer.bot, OBS Studio, Streamlabs Desktop, Lumia Stream, Home Assistant, Spotify, TikTok LIVE, TreatStream, StreamElements, Streamlabs, Stream Bingo, and Stream Deck. Each card shows its status (for example Connected, Set up, Free account, or Not set up) and chips for what connecting it adds. Click a card to open that service's settings below the grid.

Only Twitch is required. LuckyBot talks to Twitch on its own with your login. The connection strip above every page shows the same statuses for Twitch, OBS, Cloud, and Streamer.bot, plus Home Assistant once it is set up. While you use Streamlabs Desktop in place of OBS, its light takes the place of the OBS one. Click a light on the strip to come to this page.

### Streamer.bot

Optional. Connecting a local Streamer.bot instance adds YouTube and Kick events and anything else your Streamer.bot connects to.

- **WebSocket URL**: the address LuckyBot connects to. The default is `ws://127.0.0.1:8080`. In Streamer.bot, enable the server under Servers/Clients > WebSocket Server.
- **Password**: only needed to send chat messages when Streamer.bot's WebSocket authentication is enabled.
- **Enable debug events**: shows Streamer.bot debug events in the activity feed. Off by default because they are noisy.

Click **Save & Reconnect** after making changes. The Streamer.bot light on the connection strip above the page reads "Connected" when the connection is live, and "Off (optional)" when it is not.

### OBS Studio

Connect to OBS WebSocket (v5) for the OBS page (scenes, sources, audio mixer, stream and record controls) and for automatic recovery of LuckyBot browser sources. The **Add to OBS** button on your overlays uses the same connection, and can set it up for you. See [Overlays](overlays.md#add-to-obs).

The three boxes are named the way OBS names them, so you can copy straight across.

1. In OBS, open **Tools > WebSocket Server Settings** and tick **Enable WebSocket server**.
2. Click **Show Connect Info** in the same OBS window.
3. In LuckyBot, leave **Server IP** as `localhost` when OBS runs on this PC. For OBS on another PC, type that PC's address.
4. Copy **Server Port** (4455 unless you changed it) and **Server Password** from OBS into the boxes of the same name.
5. Click **Connect**. Once a connection is set up the button reads **Save & Reconnect**, and **Disconnect** turns the connection off.

![OBS Studio connection](images/settings-obs.png)
<!-- shot: settings-obs.png | /settings | Connections, the OBS Studio card clicked, nothing connected; only the part below the cards -->

A whole address pasted into Server IP is split into its two parts for you, and an empty box gets its default. A connection saved in an earlier version as a port number only works without touching it.

The status line shows Disconnected, Connecting, or Connected. If OBS cannot be reached, the line names the address that was tried and asks whether OBS is open with Enable WebSocket server ticked. A wrong password reads "OBS refused the password. Copy Server Password again from Show Connect Info in OBS." Once connected, LuckyBot also watches its own browser sources in OBS: if one stops talking to the app for 30 seconds, LuckyBot asks OBS to refresh it, which recovers a crashed overlay page without you touching OBS.

If OBS was open before LuckyBot, its overlay sources had nothing to load and stay blank. LuckyBot reloads them when it starts, in every scene. A source set to shut down when it is not visible loads by itself when you switch to its scene.

### Streamlabs Desktop

For streaming with Streamlabs Desktop in place of OBS. There is nothing to fill in: open it on the same PC as LuckyBot, with OBS closed, and LuckyBot finds it. The card says whether it did.

![The Streamlabs Desktop card, connected](images/settings-streamlabs-desktop.png)
<!-- shot: settings-streamlabs-desktop.png | /settings | Connections, the Streamlabs Desktop card clicked; a made-up answer for GET /api/obs/streamlabs: open, showing Gameplay -->

- **Connected**: LuckyBot is using it. The line under the title names the scene it is showing.
- **Not open**: Streamlabs Desktop is not running on this PC.
- **Open, OBS in use**: LuckyBot goes to OBS first. Close OBS to use Streamlabs Desktop. If OBS is on another PC, clear **Server IP** on the OBS Studio card.
- **Cannot reach it**: Streamlabs Desktop is running as administrator. Close it and start it the normal way.

**Add to OBS**, command steps that switch scenes, show sources, or mute, and commands that only run on certain scenes all work with it. The OBS page, filters, and Dual Output do not work with it yet. See [Overlays](overlays.md#streamlabs-desktop).

This card is about the streaming program. Tips from your Streamlabs account are set up on the **Streamlabs** card.

### Lumia Stream

Control your Lumia Stream lights from command, timer, and walk on steps: trigger Lumia commands, set colors, hold a state for minutes, and queue temporary alert cycles. Advanced overlays can control the same lights through the same queue (see [Advanced Editor](advanced-editor.md)).

In Lumia, open Settings, scroll to the API section, turn the API on, and copy the token.

- **API token**: paste the token from Lumia Settings.
- **Port**: default 39231.
- **Min brightness** and **Max brightness**: 1 to 100. Color commands never leave these bounds: a viewer's "red 100" is capped at the max, "red 0" is raised to the min, and a color with no brightness uses the max.

Click **Save**, then **Test connection**. A working setup reports the Lumia version it reached.

![Lumia Stream connection](images/settings-lumia.png)
<!-- shot: settings-lumia.png | /settings | Connections, the Lumia Stream card clicked, nothing saved -->

### Home Assistant

Connect your own Home Assistant so commands, rewards, and stream events can control lights, scenes, and other devices. LuckyBot talks to it directly on your network.

1. Type the **Address** you open Home Assistant at in a browser (for example `http://homeassistant.local:8123`), or click **Find on my network** and pick it from the list.
2. Click **Sign in with Home Assistant**. Home Assistant's login page opens in your browser; log in and approve LuckyBot, and the page updates by itself. Nothing to copy or paste.
3. Or click **Or paste a long-lived access token**: in Home Assistant, open your profile, then the Security tab, scroll to Long-lived access tokens, click Create token, and paste it here. Click **Save and test**.

The status line says which Home Assistant it reached and its version. **Test** checks again, **Sign in again** renews a sign-in, and **Disconnect** removes the saved token. The token is stored on this PC and never shown again.

See [Home Assistant](home-assistant.md) for the Home Assistant page and the command step.

![Home Assistant connection](images/settings-homeassistant.png)
<!-- shot: settings-homeassistant.png | /settings | Connections, the Home Assistant card clicked, the example address http://homeassistant.local:8123 typed into Address, not connected -->

### Spotify

Lets chatbot commands control Spotify (play, pause, skip) and queue song requests with the Spotify step. Playback control needs Spotify Premium, and Spotify must be playing on a device.

Uses your own free Spotify app: create one at developer.spotify.com/dashboard, add `beacon://spotify-callback` as a Redirect URI, and paste its **Client ID** and **Client Secret** here, then click **Connect Spotify**. Your browser opens the Spotify authorization page; approve it and come back.

If a music overlay already has Spotify credentials saved, **Copy from my music overlay** reuses them. You still authorize once for playback control. This connection is separate from a music overlay's own Spotify connection (different permissions), though the same Spotify app works for both.

Once connected, **Test** reports what is playing, and **Disconnect** removes the connection.

### Stream Bingo

Connects LuckyBot to your Stream Bingo game (the Stream Bounty extension), so a command, an event or a Stream Deck key can call a square and the game's own events can set off alerts and commands. Paste your list of event links from Stream Bingo's Bot Integration page, give the list a name, and press **Save**. Paste one list for each kind of bingo game you run.

The whole of it is on the [Stream Bingo](stream-bingo.md) page.

### Stream Deck

Installs LuckyBot's plugin into the Elgato Stream Deck software on this PC, for keys that run commands, switch things on and off, show live values and do things on Twitch, and for the dials and touch strip of a Stream Deck +. Press **Install the plugin**, then quit the Stream Deck software from the system tray and start it again. Windows only.

The whole of it is on the [Stream Deck](stream-deck.md) page.

### LuckyBot Cloud

Optional. [LuckyBot Cloud](https://cloud.luckybot.app) has free and paid accounts.

- **Free**: install overlays shared with a link, and use chat and your activity feed in any browser.
- **Subscription**: adds Ko-fi, Fourthwall, Streamlabs, and StreamElements events without Streamer.bot, the remote Deck, remote OBS control, and sharing your own overlays.

Paste your **Connection token** from cloud.luckybot.app, click **Validate** to confirm it and see which account it belongs to (a free account says "(free account)"), then **Save & Connect**. Use the same Twitch account in LuckyBot and at cloud.luckybot.app, or the token is rejected.

![LuckyBot Cloud connection](images/settings-cloud.png)
<!-- shot: settings-cloud.png | /settings | Connections, the LuckyBot Cloud card clicked; /api/cloud/token, /api/cloud/auth-payload and the cloud's socket answered by a stand-in that accepts the sign-in as LuckyStreamer -->

When configured, the status line shows Connected, Connecting, Reconnecting, or an error. A free account is a normal state: the line reads "Linked to a free account. You can install overlays shared with a link." with a **Subscribe on Ko-fi** link, and LuckyBot asks the cloud again every 30 minutes, so a new subscription takes effect without restarting. **Check again** asks right away. **Disconnect** removes the saved token.

### StreamElements

Used for two things: the StreamElements importer, which reads your StreamElements overlays and AlertBox so they can be brought into LuckyBot (see [Overlays](overlays.md#importing-from-streamelements)), and **Live events**.

Get your JWT token at streamelements.com/dashboard/account/channels (click Show secrets, then copy the JWT Token), paste it into **JWT token**, and click **Connect**. The token is stored encrypted on this computer and only sent to StreamElements. The page then shows the channel it connected as.

Once connected, a **Live events** checkbox appears. It is free and off by default. Switched on, tips, merch, and store redemptions from StreamElements come straight into the app, with no LuckyBot Cloud needed. They reach your alerts, the activity feed, chatbot triggers, thons, and tip goals. A status line under the checkbox says whether events are coming in. If StreamElements refuses the token, click **Disconnect** and paste a new JWT token. If the connection drops, LuckyBot tries again on its own, and **Reconnect** tries right away.

### Streamlabs

Tips and merch from Streamlabs come straight into the app. It is free, and needs neither LuckyBot Cloud nor Streamer.bot. They reach your alerts, the activity feed, chatbot triggers, thons, and tip goals.

1. Click **Open API Settings on Streamlabs** and sign in there.
2. Open **API Tokens** and copy **Your Socket API Token**.
3. Paste it into **Socket API token** and click **Save**.

![Streamlabs connection](images/settings-streamlabs.png)
<!-- shot: settings-streamlabs.png | /settings | Connections, the Streamlabs card clicked, nothing saved -->

The status line reads "Connected. Tips are coming in." once it works. If Streamlabs refuses the token, copy it again and save it here. If the connection drops, LuckyBot tries again on its own, and **Reconnect** tries right away.

- **Bring in tips from Streamlabs** switches it off without removing the token. **Remove the token** deletes it.
- The token is kept encrypted on this computer and only sent to Streamlabs.
- To try it, send a test donation from your Streamlabs dashboard. It plays your alert and shows in the feed. It is not counted toward goals or thons.
- If Streamer.bot sends the same tip as well, your alert plays once.

Follows, subs, and Bits are left out of this connection, because LuckyBot already gets those from Twitch.

### TikTok LIVE

See TikTok LIVE chat alongside your Twitch chat (tagged TT in the combined chat) and fire alerts and command triggers on TikTok gifts, follows, subscribes, likes, and shares. Watch only: LuckyBot cannot send TikTok chat or moderate. Events only arrive while the account is live.

LuckyBot reads TikTok through TikFinity Desktop, which is free. Install and run TikFinity Desktop and connect it to the TikTok account. LuckyBot reads its local Events API automatically while it runs. No TikTok login is needed in LuckyBot. If you change the connected account in TikFinity, click **Reconnect**.

Click **Turn on**. The status line shows Connected, Connecting, or Waiting, plus **Reconnect** and **Turn off** buttons.

![TikTok LIVE connection](images/settings-tiktok.png)
<!-- shot: settings-tiktok.png | /settings | Connections, the TikTok LIVE card clicked, switched off -->

### TreatStream

Connect TreatStream directly so treats arrive complete. Streamer.bot can relay them, but it forwards only part of each treat.

TreatStream needs an app of your own, the same way Spotify does. Open your TreatStream API settings, create an app with the redirect URL `beacon://treatstream-callback`, paste its **Client ID** and **Client Secret**, and click **Save app**. Then click **Connect TreatStream**, approve LuckyBot in the browser, and come back.

Once connected: **Send a test treat** fires a treat through the same path a real one takes (check the Activity feed), **Reconnect** re-opens the live socket, and **Disconnect** removes the connection.

### Twitch

LuckyBot uses your Twitch login for events, chat, and channel actions. Tokens refresh automatically every 15 minutes.

This section shows the refresh token status and expiry. **Refresh Auth Token** forces a refresh and logs each step, which helps when diagnosing a login problem. If Twitch no longer accepts the login, this section and the Twitch light above the page say so. **Sign out and in again** takes you to the sign-in page. Nothing you made is lost.

#### When Twitch needs you to sign in again

What LuckyBot may do on Twitch is fixed at the moment you sign in. When a new version adds a feature that needs a permission your sign-in does not have, that feature waits until you sign in again. Most pages that need it say so: "Twitch needs you to sign in again before this works", with a button to Settings. A few features only stay empty or partial until you do; they are listed below.

To sign in again, click **Sign out and in again** here, or **Sign out** at the bottom of the sidebar, then **Sign in with Twitch**. Refresh Auth Token does not add a permission; only a new sign-in does. The new permissions take effect without restarting the app.

Features that needed a new sign-in when they were added:

- **Twitch creator goals** (follower, subscriber, and Bits goals on overlays): the goal values stay empty until you sign in again. See [Goals and Charity](goals-and-charity.md).
- **Ad Manager**: starting an ad break needs a permission that older sign-ins lack. The Ad Manager page asks for the sign-in when Twitch refuses. See [Ad Manager](ad-manager.md).
- **Moderation lines in Chat**: with an older sign-in you get bans and timeouts only. A new sign-in adds the rest. See [Chat](chat.md#moderation-lines).

This Twitch login is separate from the Twitch sign-in inside the app that the Twitch tiles and the Twitch dock use. See [Twitch Panels](twitch-panels.md).

---

## Audio

Text-to-speech for alerts and the chatbot's Speak step. The built-in voices are free and need no account. The other providers use your own key, stored encrypted.

![Audio settings](images/settings-audio.png)
<!-- shot: settings-audio.png | /settings | Audio tab as it opens, provider ElevenLabs, nothing saved -->

### Provider

Choose **ElevenLabs**, **Amazon Polly (AWS)**, **TTS.Monster**, or **Built-in voices (free, on this PC)**.

- **ElevenLabs**: API Key and Voice ID. **Browse voices** opens the ElevenLabs voice library.
- **Amazon Polly**: AWS Access Key ID, Secret Access Key, Region, and a Voice picker grouped by language (the full Polly catalog; neural voices fall back to standard automatically where a region lacks them). **Full voice list** opens the AWS voice list.
- **TTS.Monster**: API Key and Voice ID. **Get an API key** and **Browse voices** open the TTS.Monster console.
- **Built-in voices**: no key and no account. See below.

### Built-in voices

The built-in voices make the speech on your own PC, so there is nothing to sign up for and nothing to pay.

1. Pick **Built-in voices (free, on this PC)** as the provider.
2. Click **Download the voices**. It is a one-time download of about 383 MB, kept on this PC. The voice files are not part of the installer. They come from Hugging Face, the site their maker publishes them on, and nothing about you or your stream is sent. You can keep using LuckyBot while it downloads. **Stop** pauses it, and **Carry on downloading** picks up where it left off.
3. Pick a **Voice**. There are ten: Female 1 to Female 5 and Male 1 to Male 5.
4. Click **Save**, then **Test** to hear it.

![Audio settings with Built-in voices chosen](images/settings-audio-built-in.png)
<!-- shot: settings-audio-built-in.png | /settings | Audio tab, provider Built-in voices; the voice files were stood in for by empty entries of the right sizes in Cache Storage (luckybot-local-tts-supertonic3-v1) so the page draws its downloaded state -->

Things to know:

- **The LuckyBot window has to be open.** The speech is made by the app's main window, so alerts and commands can only speak with these voices while LuckyBot is open during your stream.
- **Speed depends on your PC.** With a graphics card LuckyBot can use, a line is ready in under a second. Without one, a line takes about as long to make as it takes to say, and a long message is cut at about 220 characters. The page says which applies to this PC.
- **Remove the voice files** deletes the download from this PC. It asks for a second press.
- **The voices have a license of their own.** They are Supertonic 3 by Supertone Inc. Using them means keeping to their license, which the page links. Among its rules: do not use the voices to harass or impersonate anyone, and do not pass the speech off as a real person talking.

In a browser the built-in voices cannot run. Open LuckyBot itself.

### Output Device

If you have more than one audio output, a dropdown lets you choose which device TTS plays through. This only affects playback inside the app (the editor's preview and Test). OBS browser sources route audio through the OBS mixer regardless of this setting.

Click **Save** to apply changes, or **Test** to hear a short sample with the current settings.

---

## Appearance

Click a theme to change the dashboard color theme: Ember (default), Violet, Ocean, Forest, Rose, or Slate. The change applies immediately, and every color in the dashboard follows it.

![Appearance themes](images/settings-appearance.png)
<!-- shot: settings-appearance.png | /settings | Appearance tab, Ember chosen -->

For high contrast colors, see [Accessibility](#accessibility).

---

## Accessibility

Options that make LuckyBot easier to read and use. A change applies right away, in every LuckyBot window that is open.

![The Accessibility tab](images/settings-accessibility.png)

### High contrast colors

A black background with white text and borders that are easy to see. Pick **Yellow**, **Blue**, or **White** as the main color. **Off** goes back to the theme you had before.

![High contrast yellow with the OpenDyslexic font](images/settings-accessibility-contrast.png)

### Text size

Choose **Small**, **Medium**, **Large**, or **Extra large** for the text in the whole app. Medium is the normal size. The text size in Chat's own settings goes on top of this.

### Font

The font is used across the whole app, including Chat and the Activity feed.

- **Standard** is the font LuckyBot normally uses.
- **OpenDyslexic** has letters that are heavier at the bottom, made for readers with dyslexia. It is wider than the others, so the sidebar gets wider with it.
- **Atkinson Hyperlegible** has letters that are hard to mix up, made for low vision.
- **Lexend** has wide, evenly spaced letters.

### Reading and movement

- **More space between letters and lines** spreads text out a little. It works with any font.
- **Orange and blue instead of red and green** changes the colors that say good or bad, such as errors and connection lights.
- **Thick outline on the selected control** shows where you are when you move around with the Tab key.
- **Less movement** turns off animations in the app. Your alerts still move, in the editor and in OBS.

### What these options do not change

- Your overlays, alerts, and chat overlay look the same to viewers. To change an overlay's font or colors, edit the overlay.
- The options are kept on each PC, so set them again on a second one.
- LuckyBot docks inside OBS do not pick them up.

---

## System

Desktop app only.

### Startup

- **Run LuckyBot at Windows startup**
- **Open Activity Feed window at startup**
- **Open Twitch dock at startup**: off by default. Opens the Twitch dock by itself when LuckyBot starts, in the layout, size, and place you last left it. If you have not signed in to Twitch inside LuckyBot yet, the dock opens on Twitch's sign-in page. See [Twitch Panels](twitch-panels.md).
- **Keep running in the background when the window closes**: closing the window hides LuckyBot to the tray and keeps counting subs, follows, and bits, and keeps the chatbot and overlays running. Quit fully from the tray icon. Pair it with "Run at Windows startup" so nothing is missed while your PC is on.
- **Ask for confirmation before closing LuckyBot**: on by default.

Chat windows can also open at startup per channel, under Chat > settings > Popouts & Overlays.

If the Activity feed and your own chat were joined in one pop-out when you last used them, they open as that one window again at startup, where it stood. Split them, or open one by itself, and they go back to opening as two windows. See [Chat](chat.md#activity-and-chat-in-one-pop-out).

Only one copy of LuckyBot runs at a time. Clicking the LuckyBot icon again, opening an overlay share link, double-clicking a `.beacon` file, or coming back from a Spotify login hands the link or file to the LuckyBot that is already running.

### App

- **Open data folder**: opens the folder that holds the database, logs, and backups.
- **Licenses**: opens the folder with LuckyBot's license and the notices for the software it is built with.
- **Terms of Service** and **Privacy Policy**: links to both pages on luckybot.app. The Privacy section below links the policy too.
- **Check for updates**: checks now. The app also checks on startup. If a check fails, a short message says why, and the banner at the top of the window has a **Download manually** link to the releases page. LuckyBot retries on its own a little later.
- **Download updates automatically**: new versions download in the background and install the next time you close LuckyBot. A banner still offers to restart sooner.
- **Restart Now** on the update banner: a small **Updating LuckyBot** window opens and shows three steps as they happen: saving this version in case you want to go back, backing up your data, and closing LuckyBot to install the update. The app's other windows are put away while it works. LuckyBot closes and starts again by itself. It can take a minute or two, so do not turn off your PC.
- **Export all overlays**: saves every overlay as a separate `.beacon` file.

### Privacy

Once a day LuckyBot sends your Twitch name and ID number, the app version, your operating system, how many overlays, commands, and timers you have, and which features and integrations are turned on. It never sends your real name, location, email, or files, your chat, your viewers, your keys, or what your commands and overlays say. **Let the developer know I use LuckyBot** turns this off.

**Viewers who asked not to be kept**: a viewer can ask that their chat is not kept. Type their Twitch name and click **Forget and keep nothing** to delete the chat history, moderation records, and note LuckyBot has for them on this PC and to keep none from then on. **Delete only** deletes what is there now. Points, watch time, and anything else the chatbot keeps stay as they are.

### Diagnostics Logs

Export a ZIP of WebSocket and server logs for troubleshooting. Choose **Include logs from** (last 24 hours, 3 days, 7 days, or all available) and click **Export Logs ZIP**. The same bundle is attached automatically when you send a bug report from the sidebar.

### Backups

LuckyBot takes a database snapshot before each update and can take them on a schedule. A snapshot holds the database (overlays, commands, settings, points), not your media files, and works on this PC only. To take everything to another PC, make a full backup: see [Move to another PC](#move-to-another-pc).

- **Automatic scheduled backups**: on by default. Pick **How often** (Daily, Weekly, Monthly, or Custom weekdays) and the time of day.
- **Skip while I'm live (back up after the stream)**: on by default.
- **Keep the last N backups**: 2 to 50, default 10.
- **Back up now**: takes a snapshot immediately. The local server restarts briefly to do it, so LuckyBot asks first when you are live. It says whether the backup worked.

Each backup lists the app version and time it was taken. **Restore** rolls back to that snapshot and restarts the app. What you had until then is put aside in the data folder, not deleted. If that version's installer is not in the backup folder, you can still choose **Restore database only**.

### Move to another PC

A full backup is one file with everything: overlays, alerts, commands, points, settings, your logins, and your media files, including the ones LuckyBot uses from where they sit on your PC.

![Making a full backup](images/settings-full-backup.png)
<!-- shot: settings-full-backup.png | /settings | System tab with a stand-in for the desktop app, Make a full backup clicked; the section only -->

On the old PC:

1. Click **Make a full backup**. It says about how large the file will be, and how many media files it could not find.
2. Type a password twice, then click **Choose where to save it**. LuckyBot's server restarts for a moment, so do this while you are not live.
3. Copy the file to the new PC, for example on a USB drive.

The file holds your logins, so it is locked with your password. Nobody can open it without the password, and there is no way to get the password back.

On the new PC:

1. Install LuckyBot and open it.
2. On the sign-in page, click **Moving from another PC?** and choose the file. On a PC where you are already signed in, use **Restore a full backup** under **Settings > System > Backups**.
3. Type the password and click **Restore**. LuckyBot restarts with everything in place.

Whatever that PC had before is put aside in the data folder, not deleted.

Not in the file: your OBS scenes, downloaded voices, and the sign-in to Twitch's own pages. Your overlays keep their addresses, so an OBS scene collection you bring over yourself still finds them.

Afterwards, use LuckyBot on one PC at a time. The other one may ask you to sign in to Twitch again.

### How LuckyBot looks after your data

- The database is closed properly when the app quits or updates, and a backup is only ever taken from a closed database.
- Changes are written to disk every five minutes while the app runs.
- If the database will not open, LuckyBot tries again, then tries every backup, newest first, and only starts empty when none of them opens. Nothing is deleted on the way: the database and the backups that would not open are set aside in the data folder, and the message has a button that opens it.
- Only one LuckyBot can have the database open. If another copy still has it, LuckyBot says it is already running and changes nothing.

If LuckyBot ever starts empty, your data may still be on your PC. Ask in the LuckyBot Discord before reinstalling or deleting anything.

---

## Sidebar extras

- **Workspace switcher**: appears under the logo when more than one workspace is available to you, for example one shared by another streamer. Switching reloads the dashboard for that workspace.
- **Folding**: the double arrow next to the LuckyBot name folds the sidebar to a rail of icons, and the Create, Live, and Engage headings each fold their section. Both are remembered on this PC. See [Getting Started](getting-started.md#the-sidebar).
- **Report a bug or idea**: opens a short form. Bug reports can include your recent logs (no passwords or tokens) and a screenshot, and go straight to the developer.
- **Support on Ko-fi**: opens LuckyBot's Ko-fi page.
- **Sign out**: the button next to your name and the app version at the bottom. Signing out and back in is how you give LuckyBot a new Twitch permission (see [Twitch](#twitch)).
