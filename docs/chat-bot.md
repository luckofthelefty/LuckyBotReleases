# Chatbot

LuckyBot has a built-in chatbot: custom commands, timers, messages at a set time of day, walk ons, counters, quotes, viewer queues, a currency with a shop and watch time, chat games and custom minigames, Spotify song requests, custom scripts, spam filters, and banned words. It runs server-side from your account or a dedicated bot account, works with no other software, and keeps running with the dashboard closed.

![Chatbot page](images/chatbot-commands.png)
<!-- shot: chatbot-commands.png | /chatbot | Chat commands tab, Your commands, nine made-up commands (two in a Links group); taken 1600 by 1250 so five cards with their When / Only if / Do chips fit -->

The Chatbot page has fourteen tabs, sorted into five named groups:

| Group | Tabs |
|---|---|
| Chat | **Chat commands**, **Timers**, **Scheduled**, **Walk Ons** |
| Keep track | **Counters**, **Quotes**, **Queues** |
| Viewers | **Currency**, **Games**, **Song Requests** |
| Moderation | **Spam filters**, **Banned words** |
| Setup | **Scripts**, **Settings** |

Features that another bot commonly handles (event triggers, walk ons, viewer queues, currency, games, minigames, banned words) start off, so nothing replies twice next to Streamer.bot or StreamElements.

Commands, timers, and walk ons are listed as cards that read the same way: **When** (what starts it), **Only if** (who can use it, cooldowns, cost, live or offline), and **Do** (what it does). A cooldown chip says who waits, for example "30s cooldown per viewer" or "1m cooldown" for all of chat. A command card also has its on/off switch, **Test**, **Edit**, **Duplicate**, and **Share**. Edit opens the editor in a pop-up. The pop-up closes only with Cancel, Save, or its X, so a stray click outside it keeps your edits.

When the chat bot is switched off, each tab says so at the top, with a **Turn the chat bot on** button.

Deleting anything saved on this page (a command, timer, counter, walk on, quote, banned word, viewer queue, script, shop item, currency, a currency's balances, or minigame) opens one pop-up that names what you are deleting and asks "Are you sure you want to delete it?" with **Cancel** and **Delete**. When something else goes with it, the pop-up says so; deleting a counter also deletes its commands.

---

## Import from another bot

**Import from another bot** at the top of the page brings your existing setup over. Imports only add; nothing you already have gets overwritten, and re-importing never duplicates.

![Import from another bot](images/chatbot-import-chooser.png)
<!-- shot: chatbot-import-chooser.png | /chatbot | Import from another bot pressed, the pop-up that lists the bots -->


| Bot | What you provide | What comes over |
|---|---|---|
| **Firebot** | A Firebot v5 backup .zip (Settings > Backups > Backup Now) | Commands, channel point rewards, event commands, timers, counters, extra currencies, quotes, banned words, currency balances. Media copies in automatically when you import on the PC that runs Firebot. |
| **StreamElements** | Nothing extra: it uses the StreamElements connection from Settings, or a pasted command share link | Commands and timers with their access levels, cooldowns, online/offline state, and costs; counters, quotes, banned words, spam filter settings. |
| **Nightbot** | A one-time Nightbot app authorization (Client ID and Secret from nightbot.tv) | Commands and timers with user levels, cooldowns, and usage counts; the blacklist as banned words; spam filter settings. |
| **Streamlabs Cloudbot** | A one-time Streamlabs login inside the app (never saved) | Commands and timers with permissions, cooldowns, and costs; counters, quotes, loyalty balances. |
| **Streamlabs Chatbot** (desktop) | A .zip of its "Create Excel Files" export | Commands, timers, quotes with game and date, currency balances. Command groups are not in the export unless you add a Group column first. |
| **Mix It Up** | A .miubackup file (Settings > Backup) | Commands, event commands, timers, counters, quotes, banned words, currency balances, extra currencies and inventories, and overlay alerts recreated as a LuckyBot overlay. |

Each importer shows what it will bring, what it has to skip, and lets you tick individual items. Balances are never lowered. Reward and event commands need **Let events start commands** turned on (Chat commands tab) to fire.

**Import a shared file** (on the Chat commands and Timers toolbars) imports a share file another LuckyBot user made. To make one, tick commands or timers and use the **Export to file** button that appears above the list, or press **Share** on a single command's card. Sound and media files ride along in the file (up to 10 MB each), counters travel by name, and name clashes can be imported renamed.

---

## Chat commands

Commands live under two sub-tabs: **Your commands** and **Built-in commands** (the ones that come with LuckyBot: managing the bot from chat with `!addcom` and friends, the shoutout command, and quotes; turn each on or off, change its word, and choose who can use it).

Two switches sit above the list. **Answer commands typed in chat** lets LuckyBot answer your commands and the built-in ones; turn it off if another bot already answers them. **Let events start commands** lets commands run when something happens on stream (gift subs, raids, cheers, follows, and more) with nobody typing them; it is off by default. The master switch for the whole bot is **Chat bot enabled** on the [Settings](#settings) tab.

![Command editor](images/chatbot-new-command.png)
<!-- shot: chatbot-new-command.png | /chatbot | Edit on a saved !so command (a Shoutout step and a Send message step), Blueprint view, the Send message step clicked so the side panel shows its fields -->

A command opens as a **Blueprint**: a graph where When is the first box and every step is a box wired after it. **Advanced (form)** at the top of the editor switches to the form, with When, Only if, and Do as sections. Both edit the same command, and LuckyBot remembers which one you used last.

Each command has:

- How it starts: **Typed in chat** (a name and optional aliases), **Events only** (nothing typed in chat starts it), or **Hotkey** (a key combination on your PC runs it, even with a game in front).
- **Where in the message**: the trigger word at the start of the message, an exact match, anywhere in the message, or a regular expression.
- **Who can use it**: Everyone, Subscriber, VIP, Moderator, or Broadcaster.
- A **cooldown per viewer** and a **cooldown for everyone**, in seconds.
- Whether it works while the stream is live, offline, or both.
- **Only while OBS is on these scenes**: an optional list of OBS scenes the command answers on.
- A **Price** in currency, if Currency is on.
- What it does: steps in the Blueprint, or in the form **One action** (a chat reply with insertable `$(variables)`, a sound, an image or video, TTS, an announcement, a shoutout, a Twitch action, an OBS action, a Home Assistant action, and so on) or **Several steps**, a step list that runs top to bottom.

**Save** works with no name filled in: LuckyBot asks for the name, then saves. **Test** runs the draft right away without saving it, and **Test with** chooses the viewer and values that Test runs with.

On the list, **Duplicate** makes a copy of a command under the next free name and opens it. The copy starts switched off, so a command that runs on an event does not answer twice, and it leaves out the original's aliases and hotkey. **Share** saves that one command as a file another LuckyBot user adds with **Import a shared file**.

A command that plays a sound, media, or speech needs a Sound Alerts overlay open in OBS to be heard. If you have none, the tab says so above the list and **Make a Sound Alerts overlay** makes one on the spot.

See [Commands](commands.md) for the Blueprint, hotkeys, the full list of variables, and every step, with examples.

---

## Timers

Timers post on an interval, with separate intervals for when you are live and offline. **Only if** can hold a timer back until chat is active (a minimum number of chat lines in the last 5 minutes) or to certain stream title keywords or categories.

Under **Do**, a timer does one of three things each time it fires:

- **Messages**: one or more messages, rotated in order or picked at random. Messages support the same `$(...)` variables.
- **Run a command**: runs one of your commands as if you typed it, so its steps, sounds, and replies all happen. Add up to 10 commands to rotate or pick from at random. It runs as you, so commands limited to mods or subscribers still run; the command's cooldowns and cost do not apply, and a command that is turned off is skipped.
- **Action steps**: a full step list, edited as a Blueprint or in the form like a command.

Save works with no name filled in: LuckyBot asks for one.

Timers can cycle as a **group**: one member posts per interval, in order or shuffled, instead of every timer firing at once. **Seconds between timer posts** sets a minimum gap between any two timer posts, so timers that share a cadence take turns rather than stampeding chat. Set it to 0 to turn it off.

Timers repeat every so many minutes. For a message at a time of day, use [At a set time](#at-a-set-time) on the Scheduled tab.

---

## Scheduled

The Scheduled tab has two sections: **At a set time**, for things that go out at a time of day, and **Waiting to finish**, for the steps of commands that are sitting out a long Delay.

### At a set time

![Scheduled tab](images/chatbot-scheduled.png)
<!-- shot: chatbot-scheduled.png | /chatbot | Scheduled tab with three entries made through POST /api/chatbot/clock-messages: an announcement on Fridays, a chat message every day (only while live), a reminder every day -->

Send something at a time of day, by the clock on your PC. Click **Add** and fill in:

- **What**: **Chat message**, **Announcement** (a highlighted Twitch announcement, with a color), **Reminder only I see**, or **Run a command**.
- **Time**: the time of day.
- **How often**: **Once, on a date**, **Every day**, or **On these days** (pick the days of the week).
- The text, or the command to run. A command can take something after it, as if you had typed it, such as a name for a shoutout. The command runs with all its steps, and inside it `$(user)` is you.
- **Only while live**: switch it on and the message is skipped on a day you are not streaming at that time.

A row of variables sits under the text. Click one to put it in; each is filled in at the moment the message goes out. A chat message that starts with a slash works too, such as `/commercial 60`.

A **Reminder only I see** shows as a LuckyBot card in your own chat window in the app. It is not sent to Twitch and it does not show on the chat overlay in OBS. Your chat window has to be open to see it. Good for things like "turn raids off".

Each saved entry shows when it goes out next and has its own on/off switch, **Send now** to try it straight away, **Edit**, and a delete button.

LuckyBot has to be open at that time. An entry missed by more than ten minutes is skipped, not sent late. These need the chat bot switched on, and nothing else.

### Waiting to finish

When a command hits a Delay step of 60 seconds or more, the rest of its steps wait here and run when due, keeping the original trigger context like `$(user)`. They survive app restarts, updates, and reboots. **Cancel** anything that should not run, or **Refresh** the list to see what is currently waiting.

---

## Walk Ons

A walk on runs once per viewer per stream, the first time they chat since you went live (not their first message ever). Target one viewer by name, a role like VIPs, a minimum sub tier, or everyone. When several walk ons match one arrival, only the most specific fires: named viewers beat roles and tiers, which beat catch-alls. Under **What happens**, the steps can do anything a command can: chat a message, run a Twitch shoutout, play a sound or media on an overlay, TTS, and more. They open as a Blueprint, starting from a **Viewer walks on** box, or in the form.

Off by default: leave it off if Streamer.bot or another tool already does walk ons, so nothing fires twice.

Type a viewer's name and use **Check a viewer** to see which walk on would fire for that viewer without anything actually running, and **Start arrivals over** to forget who has already chatted this stream so you can re-test without going live again.

---

## Counters

Counters are named tallies driven from chat: deaths, wins, anything. Presets cover common setups, or build a custom one.

Each counter has up to three bound commands: **view**, **increment**, and **decrement**, each with its own permission level and response using `$(count)`. A new counter fills its commands in from its name: a counter named Deaths gets `!deaths` to view, `!death` to add one, and `!undeath` to take one away, with the reply "Deaths: $(count)". Any of them can be changed by hand. Save works with no name filled in: LuckyBot asks for the name and fills the commands in from it.

Each counter on the list has buttons to take one away or add one without typing the command.

**Create overlay** builds a ready-made widget overlay showing the counter, updating live the moment a command runs. Once one exists the button becomes **Open overlay**. Counters are also available to any widget as `{{counter_name}}` variables. See [Widgets](widgets.md). In a command, `$(counter:name)` reads any counter, and an alert variant can be chosen by a counter's number. See [Alerts and Variants](alerts-and-variants.md).

---

## Quotes

A quote list with search. Add quotes from the page or from chat with `!quote add`. Each quote records its number, the game, who added it, and the date. `$(quote)` pulls a random one into any response.

---

## Queues

Viewers line up for something (a coaching slot, a 1v1, a giveaway spot) with a chat command, optionally adding a note. This is separate from [Alert Queues](queues.md), which control alert playback timing.

Each queue gets its own command word. Viewers join with `!word` (anything typed after it becomes their note), check their spot with `!word pos`, and leave with `!word leave`. `!word list` shows the front of the line. Mods use `open`, `close`, `next`, `remove` with a name, and `clear`. A new queue starts closed. Viewer queues are off by default: switch **Run viewer queues** on at the top of the tab.

Commands and walk ons can control queues with the Viewer queue step, and `$(queue:word)` (how many are waiting) and `$(queuenext:word)` (who is next) work in any response.

Each queue's row has a switch that opens and closes it, **Next** to call up the viewer at the front and announce them in chat, and **Edit**. Click the row to see who is in line without opening Edit. Every viewer in the line has two buttons:

- **Skip** lets the viewer behind them go first. The skipped viewer stays in line, one place back.
- **Remove** takes them out of the line.

![Queues tab](images/chatbot-queues.png)
<!-- shot: chatbot-queues.png | /chatbot | Queues tab, a queue "Viewer games" opened by a mod and joined from chat by three made-up viewers (two with notes), its row clicked to show the line -->

In **Edit**, **Also tag who is next in line** makes the call-up message tag two viewers: the one who is up, and the one who is now first in line, so they can get ready. Edit also has the name, the command word, a maximum size, and **Clear**.

For drawing a winner from chat, see [Giveaways and Raffles](giveaways-and-raffles.md).

---

## Currency

Viewers earn points for being active in chat, and commands can cost points. Off by default: only turn it on if StreamElements or Streamer.bot loyalty is not already doing this, so viewers are not served twice.

![Currency tab](images/chatbot-currency.png)
<!-- shot: chatbot-currency.png | /chatbot | Currency tab, its first sub-tab, with the currency switched on and named "coins" -->


Set a currency name, a balance command (`!points` by default), how much viewers earn and how often, whether earning happens while you are offline (**Earn while offline**), and bonus amounts for subs, VIPs, and mods. Everyone in chat, lurkers included, earns each interval; bonuses stack on top. Set to online only, nobody is paid while the stream is offline. You and the bot accounts listed under Watch time are never paid. Set a **Price** on any command to charge for it. Advanced overlays can read and move currency too, for games that pay out.

### Watch time

Counts the minutes each viewer is present, lurkers included. On by default; totals already recorded are kept if you turn it off. Choose whether to count while offline (**Count while offline**; set to online only, no minutes are added while the stream is offline), and list bot accounts to leave out so they do not sit at the top of the board. You are never counted.

Use `$(watchtime)` in a command reply for "20 hours and 34 minutes", `$(watchtimeuser)` for the person the command names, or `$(watchminutes)` for the raw number. The leaderboard on this tab is searchable and every value is editable, and **Import watch time from another bot** takes a JSON or CSV export keyed by Twitch user ID, either adding to or overwriting existing totals.

### Extra currencies

Named ledgers alongside your main currency (tickets, raffle entries, event coins). Give one its own balance command and, if you like, let it auto-earn from chat just like the main currency. Use `$(points:slug)` in any command reply to show a balance. Each extra currency has its own **Earn while offline** choice.

An extra currency can also be the ticket for a raffle (see [Giveaways and Raffles](giveaways-and-raffles.md)), and an alert variant can be chosen by a viewer's balance, which is how a punch card is built (see [Alerts and Variants](alerts-and-variants.md)).

### Shop

Viewers spend currency on items, which can grant another currency (buy raffle tickets with points). Off by default. Viewers type `!buy <item> [amount]`; in the reply, `$(item)` is the item, `$(qty)` how many were bought, `$(total)` the price paid, `$(got)` how many it gave, and `$(balance)` how many the viewer now has (of what the item gives, or of the currency they paid with when it gives nothing).

### Balances

Search and edit individual viewer balances for the main currency or any extra currency, and bulk-delete a currency's balances if needed.

---

## Games

### Betting games

Chat games played with your currency: **Slots** (three reels, pairs pay a little, triples pay big), **Roulette** (double or nothing on a configurable win chance), and **Heist** (a join window opens, the crew rolls together, survivors multiply their bet). Off by default: turn on only if another bot is not already running chat games, so nothing replies twice.

Bets come out before the roll and wins pay back in, so the house edge is whatever the odds say. Viewers can bet a number or "all". Solo games have a per-viewer cooldown to keep chat readable. Requires Currency to be turned on.

### Raffles and guessing games

Session games you build yourself: ghost guessing, raffles, closest-number, trivia lists. A round opens, viewers enter, entries close, winners are announced. Off by default.

![Minigames builder](images/chatbot-minigames.png)
<!-- shot: chatbot-minigames.png | /chatbot | Games tab, "Raffles and guessing games" sub-tab, switched on, with the Ghost Guessing and Raffle presets added -->


For a giveaway or a ticket raffle with its own page and overlay, see [Giveaways and Raffles](giveaways-and-raffles.md).

Start from a preset (**Ghost Guessing** for Phasmophobia or The Other Side, **Closest Number**, **Raffle**) or a blank game, and share games as `.lbgame` files. Each game defines:

- **Basics**: what viewers submit (a pick from a list, a number in a range, free text, or just joining), whether they can change their entry, how a round resolves (a mod announces the answer, a random draw, or closest number wins), auto-close and entry caps, lifetime win tracking, and an optional currency payout per winner.
- **Lists**: the options for pick games, one per line with optional aliases.
- **Commands**: the words for starting a round, entering, closing entries, resolving, cancelling, showing top winners, and showing the options. Mod-only actions stay mod-only automatically.
- **Messages**: every bot reply, with `$(user)`, `$(entry)`, `$(answer)`, `$(winners)`, `$(entrycount)`, and more.

The game card runs a round from the dashboard too: **Start round**, **Close entries**, type the answer and **Resolve**, or **Cancel round**, with a live count of entries.

---

## Song Requests

Viewers request Spotify tracks from chat, and LuckyBot manages the request queue against your Spotify account. Requires a Spotify Premium account connected under Settings > Connections.

Viewers use `!sr <song name or Spotify link>` to request a song. Requests are sent into Spotify's own queue and play after the songs already ahead of them. Spotify has to be playing something for a request to be taken. If Spotify is not connected, the tab says so at the top with a button to Settings.

Only a track that fits the request is queued. LuckyBot checks that what Spotify found matches what the viewer asked for, searches again around a typo, and tells the viewer the song was not found when nothing fits.

Mods and you can type `!srpause` (stop taking requests for a while), `!srresume` (take them again), `!srskip` (skip the requested song that is playing), and `!srclear` (empty the waiting list).

The tab has two sub-tabs, **Queue** and **Settings**.

### Queue

The switch at the top reads **Taking requests** or **Not taking requests**. Off, new requests are turned down with a note in chat, and songs already asked for still play. Beside it are **Pop out** (the queue in a small window of its own, to keep beside OBS while you are live), **Skip** (skips the requested song that is playing now), and **Clear**.

Each request shows the song, who asked for it, and where it stands: Playing now, Sent to Spotify and waiting its turn, Waiting for Spotify, Played, Skipped, or Did not play. Use **Play now**, **Send again** (puts a finished or failed request back in Spotify's queue), **Remove**, or **Open in Spotify**. A song queued by a Spotify step, for example from a channel point reward, shows on the list too, under the viewer's name.

### Settings

- **Take song requests**: the whole feature, on or off. To pause for a while, use the switch above the queue.
- **The word viewers type**: `sr` by default.
- **Who can ask**: a minimum user level.
- **Songs one viewer can have waiting** (1 to 20), **Seconds between a viewer's requests**, and **Allow the same song twice**.
- **Show the queue on the Activity feed**: adds a tab at the bottom of the feed that slides the queue up. Off unless you turn it on, and kept per PC.
- **Where requests play**: which Spotify device requests play on. Left on Auto, Spotify may choose a phone or a speaker when more than one is open.
- **Playlist for when requests run out**: an optional Spotify playlist link. It starts once the last request has played.

**Check Spotify** at the top of Settings says whether Spotify is ready to take a request.

---

## Scripts

Run your own Python scripts as part of the bot. **Action step** scripts run once from a **Run custom script** command step: your arguments arrive on the command line, the trigger context arrives as JSON on stdin, and whatever they print becomes a variable for later steps. **Event** scripts stay running, see every chat line and Twitch event as JSON lines on stdin, and act by printing JSON lines back (say, announce, timeout, ban, play a sound).

Streamlabs Chatbot script packages are detected on upload and run as-is under a compatibility harness, with their settings panel rendered on the page. Scripts run unsandboxed with your full user permissions, so only run scripts you trust.

Set the full path to `python.exe` and click **Test**, then upload a script as a `.zip` (recommended, so everything in its folder comes along) or as loose files. Each script has a log and an error view.

---

## Spam filters

A master toggle with sensitivity presets (Off, Minimum, Medium, Maximum) and individual filters: Caps, Symbols, Paragraph (walls of text), Emotes, Repetition, Zalgo, Links (with allowed domains), and One-man spam. Each filter has its own thresholds, an action (delete, timeout, or ban), an optional warning message, and can exempt subscribers or VIPs. Moderators and the broadcaster are always exempt. Actions run from your bot account when you reply as the bot (make it a moderator), otherwise from you.

---

## Banned words

Patterns that trigger an automatic action when they appear in chat. Each pattern matches as a whole word, a phrase, a wildcard, or a regular expression, with a delete, timeout, or ban action. **Import CSV** takes one word or phrase per line, with optional columns for match type, action, and duration. Off by default if another bot or AutoMod handles this.

---

## Settings

- **Chat bot enabled**: the master switch.
- **Command prefix**: the character commands start with (default `!`).
- **Bot account**: connect a dedicated bot account with a device code: open the shown link in a browser signed in as the bot account and enter the code. Make the bot a moderator in your channel; it raises rate limits and lets the bot run spam filter and banned word actions itself. **Send replies as** then picks your account or the bot account. The bot's sign-in renews itself in the background. If Twitch stops accepting it (usually after the bot account's password changed or its connection to LuckyBot was removed on Twitch), the bot account shows **Reconnect needed** with a **Reconnect** button, and replies come from your own account until you reconnect it.
- **When Streamer.bot is also running**: prefer Streamer.bot and only answer commands it does not have (recommended), pause LuckyBot while Streamer.bot is running, or prefer LuckyBot and answer everything.

Messages the bot sends itself never trigger its own commands, so a reply cannot loop.
