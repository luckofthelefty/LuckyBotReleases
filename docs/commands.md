# Commands

How to build a chat command in LuckyBot: the Blueprint editor and the form, the fields every command has, hotkeys, every variable available in a response, and the full list of steps.

![Command editor](images/chatbot-new-command.png)
<!-- shot: chatbot-new-command.png | /chatbot | Edit on a saved !so command (a Shoutout step and a Send message step), Blueprint view, the Send message step clicked so the side panel shows its fields -->

---

## Creating a command

Go to **Chatbot > Chat commands > Your commands** and click **+ New command**. The editor opens in a pop-up, as a [Blueprint](#blueprint) by default. **Advanced (form)** at the top switches to the form, where the same settings sit in three sections: **When** (what starts the command), **Only if** (who can use it and when), and **Do** (what it does). In the Blueprint, When and Only if are edited by clicking the When box.

At the top of When, pick how the command starts: **Typed in chat**, **Events only** (see [Event triggers](#event-triggers)), or **Hotkey** (see [Hotkeys](#hotkeys)).

Every command has:

- **Command name** - the trigger word, typed after your prefix (`!` by default). No spaces.
- **Where in the message** - where the trigger has to appear: **Start of message** (the default), **Exact message**, **Anywhere in message**, or **Regex pattern**. **Requires the ! prefix** can be turned off for phrase triggers. A regex pattern has a box to try a test message against it.
- **Aliases** - extra trigger words that run the same command, with commas between them.
- **Who can use it** - the minimum permission to use it: Everyone, Subscriber, VIP, Moderator, or Broadcaster.
- **Cooldown per viewer** and **Cooldown for everyone**, in seconds. The first limits one viewer; the second limits everyone combined. 0 means no wait.
- **Works while the stream is** - Live or offline, Live only, or Offline only.
- **Only while OBS is on these scenes** - see [Commands that go by OBS scene](#commands-that-go-by-obs-scene).
- **Price** - currency charged to run it, when Currency is on. With extra currencies, **Charged in** picks which one.
- **Who replies in chat** - the bot's usual account from the Settings tab, or always your own account, or always the bot account.
- **Group** - an optional group name that organizes the command list. Commands in a group sit together and can be switched on or off together. Type a new name to create a group.
- **What it does** - steps in the Blueprint, or in the form One action or Several steps, described below.

**Save** works with no name filled in: LuckyBot asks for the name, then saves.

### Testing a command

**Test** runs the draft right away without saving it: chat replies post to your chat for real and sounds, media, TTS, and confetti play on your Sound Alerts overlay, while currency, counters, and on/off switches are left alone. The result shows under the editor.

When the command posted nothing in chat, Test says whether anything could be heard: that its sound was sent to your Sound Alerts overlay, or that nothing was heard because you have no Sound Alerts overlay yet, the overlay is not open in OBS right now, or the overlay it was set to play on was deleted.

**Test with**, beside Test, chooses what Test runs with. Nothing in it is saved with the command.

- For a typed command: the viewer to pretend typed it, and the words typed after the command.
- For a command that starts on an event: the event to test as (when it has more than one) and the values that event would carry, such as the viewer, the amount, or the sub tier. Only the values the command reads are listed, each starting at an example.

Each command card on the list has its own **Test** button too.

### Duplicate and Share

On the command list, **Duplicate** makes a copy under the next free name and opens it. The copy starts switched off, and it leaves out the original's aliases and hotkey. **Share** saves that one command as a file that another LuckyBot user adds with **Import a shared file**. To share several at once, tick them and use the Export button above the list.

### Event triggers

A command can also fire on events (gift subs, raids, cheers, follows, channel point redemptions, thon grants, and any other event overlay alerts can fire on), alongside its typed trigger or in place of it. At the top of When, pick **Typed in chat** or **Events only**; an Events only command has a name for your lists and nothing to type. Click **+ Choose events** to add events. Each event takes an amount range ("at least" and "to"), for example only cheers of 100 bits or more; leave "to" empty for no cap, or set both the same for an exact amount. A command with an exact amount wins over range commands for the same event. A channel point trigger can be narrowed to one reward. The chips beside each event insert the event's own values, such as `$(gifts)` on a gift bomb.

Twitch events work on their own. Other sources (YouTube, Kick, donations) need Streamer.bot connected; YouTube Gifts count their amount in Jewels. StreamElements events work with Live events switched on under Settings > Connections, and Streamlabs tips with your token saved there. Event triggers also need the **Let events start commands** switch at the top of the Chat commands tab, which is off by default. The editor warns when it is off and has a **Turn event triggers on** button.

Channel point redemptions ignore the command's cooldowns, because the viewer's points are spent the moment they redeem. Set cooldowns and per-viewer limits on the reward itself in Twitch.

The alert editor's Test can run these commands too: open the arrow next to Test there and tick **Also run commands for this event**. See [Alerts and Variants](alerts-and-variants.md).

### Hotkeys

A key combination on your PC can run a command. At the top of When, pick **Hotkey**, click the Hotkey field, and press the combination you want. From then on, pressing it anywhere on the PC runs the command, even with a game in front.

- It runs as you, with no cooldown.
- Chat stays quiet unless the command has a step that says something.
- To count something with a key (deaths, wins), give the command a Change counter step. Every press counts.
- The program in front does not get the key while LuckyBot is listening for it, so pick a combination your game does not use: Ctrl + Alt + a key, or a spare key such as F13. A plain letter or number by itself is not accepted.
- If another program already uses the combination, the editor tells you so. Pick another.
- A command or a chat bot that is switched off gives its key back to Windows.
- LuckyBot has to be running, and hotkeys only work in the LuckyBot app on that PC, not in a browser.

A Hotkey command has a name for your lists and nothing to type in chat. It can also start on events. **Clear** removes the combination.

### Commands that go by OBS scene

Under Only if, **Only while OBS is on these scenes** limits a command to the scenes you pick. With none picked, the command answers on every scene. With scenes picked, it answers only while OBS shows one of them, and not at all while OBS is closed. Two commands can then take turns by scene, for example one for each game you play.

The scenes are picked from a list when OBS is connected; otherwise type a scene name and press Enter. This needs the OBS connection under **Settings > Connections**, or Streamlabs Desktop open on this PC, which needs no setup.

The scene OBS is showing is also a value, `$(obsscene)`, with `$(obsstreaming)` and `$(obsrecording)` beside it, for messages and for Condition and Branch steps. See [Variables](#variables).

---

## Blueprint

![Blueprint with a Branch step](images/chatbot-blueprint.png)
<!-- shot: chatbot-blueprint.png | /chatbot | Edit on a saved !hug command whose steps are one Branch with a Send message on each side; the True side's message clicked, so the $(user) and $(touser) wires show -->

The Blueprint shows a command as boxes joined by wires, running left to right:

- **When** is the first box. It shows what starts the command and its Only if conditions. Click it to edit them in the panel on the right.
- **Steps** are the boxes after it. Click a step to edit it in the panel on the right. Right-click a step for **Duplicate**, **Turn off** (or **Turn on**), and **Delete**.
- **White wires** set the order steps run in. Drag from the pin on the right of a step to the next step to wire it.
- **Colored wires** show where a value such as `$(user)` comes from: When, or an earlier step that sets it.

To add a step, click **+ Add step**, or right-click the empty canvas, or drag a white wire out to an empty spot. The **+** on a white wire puts a new step on that wire, between the two steps it joins. The step menu is searchable and grouped by kind. A step that is not wired to When will not run or be saved; the editor warns about it.

The Blueprint has one bar across the top. It holds the command's title and the Blueprint / Advanced (form) switch, **+ Add step**, **Undo** (Ctrl+Z) and **Redo** (Ctrl+Y), **Tidy up** to lay the steps out left to right again, **Fit** to bring everything into view, **All wires**, **Tour**, and the editor's Delete, Test, Test with, Cancel, and Save. Nothing is saved until you press Save.

The panel on the right folds away with the arrows at its top when you want more room for the canvas. LuckyBot remembers that on this PC.

### Naming a step

Select a step and type a name in **Name this step (optional)** at the top of its panel. The name becomes the card's title, and the line under it still says what the step does. A name is only for you: it changes nothing about how the step runs.

### Branch and Split

Two Flow steps send a command down more than one path:

- **Branch (if / else)** compares two values, like a Condition. Steps wired from **True** run when it matches, steps wired from **False** when it does not. Wire both paths into the same step to carry on after the branch.
- **Split (at the same time)** runs 2, 3, or 4 paths at once. Wire the paths into the same step to carry on once all of them finish. A long Delay in one path does not hold up the others. A **Stop here** inside a path ends only that path, unless it is set to end the whole command. If two paths set the same value, the editor warns that it ends up holding whichever path finished last.

In the form, Branch shows its True and False step lists inside it, and Split shows a step list per path.

### Using values

The When box lists the values in use as colored pins, and a link under them such as "4 more values" shows every other value When hands over, dimmed until a step uses it. Steps that set a value (Fetch URL, Set variable, Read from file, a Twitch action that makes a clip, and so on) get a pin for it too. A step's card shows the values it uses.

- **Drag a value's pin onto a step** to use it there. The wire appears and the value is written into the step's field. One value can feed as many steps as you like.
- A step with more than one field asks which one the value goes in.
- While you drag, steps that cannot take the value are dimmed: steps with no text field, and steps that run before the value is set.
- To remove a wire, click it and press Delete, or right-click it. Ctrl+Z brings it back.

Colored wires are drawn for the selected step only, which keeps a big command readable. **All wires** on the bar shows every value wire at once. It is off to start with and remembered on this PC.

### Typing in a step's text field

Click a step's text field, or Tab into it, and a roomier text box opens over it that shows the whole line. What you type is written into the field as you go.

- **Insert a value** under the box unfolds a searchable list of every value you can use there. Typing `$(` opens the same list.
- Enter closes a one-line field, Esc closes the box, and Tab moves on to the next field. **Done** closes it too.

The list has the values from When, the values set by the steps before this one, your own currencies, counters, and queues, the stats, goal, and charity values, and other values looked up when the command runs. This works in the Blueprint and the form alike. See [Variables](#variables).

### Tour

The first time the Blueprint opens, a short tour offers to walk through it. The **Tour** button on the Blueprint's bar plays it again.

Timers (Action steps) and walk ons use the same Blueprint, starting from a **Timer fires** or **Viewer walks on** box. Their schedule and who they are for stay as fields above it.

---

## One action or Several steps in the form

In **Advanced (form)**, the Do section starts with a choice: **One action** or **Several steps**.

### One action

A command that does one thing picks it from a single list:

- **Reply in chat** - a text reply. Type it directly, or click the `$(...)` chips under it to put values in where the cursor is.
- **Play a sound** - plays a sound through a Sound Alerts overlay. Pick a file from the media library or paste a URL, set the volume, trim the start and end, and choose which Sound Alerts overlay plays it under **Plays on** (or any of them).
- **Show an image or video**, **Speak (TTS)**, **Announcement**, **Shoutout**, **Twitch action**, **Change a counter**, **Give currency**, **Control OBS**, **Spotify**, **Home Assistant**, **Run another command**, **Write to a file**, **Stop sounds** - the same single action as the matching step below, without building a list.

Steps that only make sense between other steps (a Condition, a Delay, Set variable, Fetch URL, and the like) are under Several steps.

### Several steps

A step list. Steps run top to bottom, in order, and each one can read values set by an earlier step. Add as many as you like. The step picker is searchable and grouped: Chat, Sound and media, Apps and devices, Viewers and currency, Flow, and Data and code. Branch, Split, and Repeat group hold their own step lists inside them.

---

## Where sounds play

Sounds, media, speech, and confetti from a command come out of a **Sound Alerts overlay**, a page you add to OBS once. Every Play sound, Show media, Speak (TTS), and Confetti step says where it plays, under **Plays on**:

- With no Sound Alerts overlay yet, the step says nothing will play and **Make a Sound Alerts overlay** makes one on the spot.
- When the overlay exists and is not open in OBS, the step tells you, with **Copy its address** to paste into a Browser source in OBS (size 1920 x 1080).
- With more than one Sound Alerts overlay, pick the one this step plays on, or leave it on any of them.

---

## Variables

Any message or text field in a step can use these. Click the field and press **Insert a value**, or type `$(` in it, to pick from a searchable list. The list holds everything the bot can fill in, grouped by where it comes from.

| Variable | Resolves to |
|---|---|
| `$(user)` | The viewer who ran the command |
| `$(touser)` | The first typed argument (with a leading `@` stripped), or `$(user)` if there is none. The usual "target" for a command like `!hug` |
| `$(args)` | Everything typed after the command, as one string |
| `$(1)`, `$(2)`, `$(3)`... | Individual typed arguments by position (`$(1)` is the first word after the command) |
| `$(count)` | How many times this command has run. On a counter's own commands, the counter's value |
| `$(channel)` | Your channel name |
| `$(commandname)` | The name of the command that is running |
| `$(game)` | The current stream category |
| `$(title)` | The current stream title |
| `$(uptime)` | How long the stream has been live |
| `$(followage)` | How long the viewer has followed |
| `$(followcount)` | Your total follower count |
| `$(viewers)` | Current viewer count, 0 when offline |
| `$(watchtime)`, `$(watchminutes)` | How long the viewer has watched, in words or as a number of minutes |
| `$(watchtimeuser)`, `$(watchminutesuser)` | The same for the viewer named after the command |
| `$(quote)`, `$(quote 1)` | A random quote from the Quotes list, or one quote by its number |
| `$(commands)` | A list of your available commands |
| `$(random 1-100)` | A random whole number in the given range |
| `$(pick a\|b\|c)` | A random choice from a `\|`-separated list |
| `$(math 1+2*3)` | Evaluates a simple arithmetic expression. Other values can go inside it |
| `$(time)` | The current time |
| `$(date)` | The current date |
| `$(urlencode text)` | URL-encodes the given text |
| `$(urlfetch url)` | Fetches a URL and drops its raw response inline |
| `$(customapi url)` | Fetches a URL and lets you reference specific parts of a JSON response |
| `$(readline C:\file.txt)` | The first line of a file. Add `\|7` after the path for line 7 |
| `$(readrandline C:\file.txt)` | A random line of a file |

### Event values

A command that starts on an event can use every plain value that event carries, not only the usual ones. The picker lists them first, under the event's name: for example `$(amount)`, `$(gifts)` on a gift bomb, `$(tier)` on a sub, or `$(userInput)` and `$(rewardName)` on a channel point redemption.

### Your own values

| Variable | Resolves to |
|---|---|
| `$(points)` | The viewer's balance in your main currency |
| `$(points:slug)` | The viewer's balance in an extra currency |
| `$(rank)`, `$(rank:slug)` | The viewer's rank in a currency. 1 is the viewer with the most |
| `$(holders:slug)` | How many viewers have any of an extra currency |
| `$(counter:name)` | A counter's number right now |
| `$(queue:word)` | How many are waiting in a viewer queue |
| `$(queuenext:word)` | Who is at the front of a viewer queue |
| `$(stat:name)` | Any stats, goal, or charity value your widgets can show, such as `$(stat:dataTotalFollowers)`. An unknown name is empty |

The picker lists your real currencies, counters, and queues by name, so there is nothing to memorize.

### OBS and Spotify values

| Variable | Resolves to |
|---|---|
| `$(obsscene)` | The scene OBS is showing now. Empty when OBS is not reachable |
| `$(obsstreaming)`, `$(obsrecording)` | `true` or `false` |
| `$(spotifytrack)`, `$(spotifyartist)` | The song playing now and who it is by. Empty when nothing is playing |
| `$(spotifyplaying)` | `yes` or `no` |
| `$(spotifyurl)` | A link to the song playing now |
| `$(spotifyprevioustrack)`, `$(spotifypreviousartist)`, `$(spotifypreviousurl)` | The same for the song before this one |

An unrecognized `$(...)` is left in the response untouched rather than removed, which usually means the name is misspelled.

---

## Step reference

These steps are the same in the Blueprint and in Several steps. Each step's own fields can also use `$(...)` variables, including ones set by earlier steps in the same run.

| Step | What it does |
|---|---|
| **Send message** | Posts a chat message. Add more than one and one is picked at random or in order. |
| **Announcement** | Sends a Twitch announcement (highlighted in chat) in a chosen color. |
| **Shoutout** | Runs a Twitch shoutout for a channel name (or `$(touser)`). |
| **Twitch action** | Does something on Twitch, chosen from a list: make a clip, set the title or category, run an ad, start a poll or prediction, switch a chat mode, time someone out, change a reward, and more. See [Twitch action step](#twitch-action-step). |
| **Confetti** | Fires confetti on a Sound Alerts overlay for a chosen number of seconds. |
| **Play sound** | Plays a sound through a Sound Alerts overlay, same options as Play a sound under One action. |
| **Show media** | Shows an image or video on a Sound Alerts overlay: position, duration, width, volume, and an optional weighted pool of extra files to pick from randomly. |
| **Speak (TTS)** | Speaks text aloud through a Sound Alerts overlay, with its own volume. |
| **Stop sounds** | Stops whatever is playing and clears the queue on a Sound Alerts overlay. |
| **Home Assistant** | Turns a device on or off, toggles it, runs a scene or script, presses a button, or calls a service (advanced). See [Home Assistant step](#home-assistant-step). |
| **Lumia Stream** | Triggers a Lumia command, sets a light color (a hex value, a color name, or `$(userInput)` such as "red 40"), fires a Lumia alert, or returns Lumia to its default state. A color can play once, hold as a state for N minutes, or run as a temporary cycle. Requires Lumia Stream under Settings > Connections. |
| **OBS control** | Shows/hides a source, switches a scene, turns a filter on or off, or mutes an input. A shown source can automatically revert after a chosen number of seconds. Works with Streamlabs Desktop too, except for filters. |
| **Press key** | Sends a keystroke to the focused window: press, hold for a moment, key down, key up, toggle, or block a key temporarily. Made for hotkey-only apps such as a ReShade toggle; the app must be focused. |
| **Spotify** | Play, pause, skip to the next or previous track, queue a fixed track by link, or turn `$(args)` into a song request. A song request sets `$(track)`, `$(artist)`, and `$(trackUri)` on success for later steps. A song added here shows on the Song Requests tab. On a channel point reward, what the viewer wrote on the reward is the song. This step does not apply the song request limits (songs per viewer, repeats, wait time); for those, use a Run command step with your song request word. Requires Spotify Premium connected under Settings > Connections, with Spotify playing on a device. |
| **Change counter** | Adds, subtracts, or sets a counter's value. |
| **Give currency** | Gives, sets a balance, moves a whole balance into another currency, or clears every balance in a currency. |
| **Viewer queue** | Opens, closes, toggles, clears, or advances a viewer queue, or joins the triggering viewer to one. See [Chatbot: Queues](chat-bot.md#queues). |
| **Branch (if / else)** | Compares two values the same way as Condition, then runs the True path when it matches and the False path when it does not. See [Branch and Split](#branch-and-split). |
| **Split (at the same time)** | Runs 2 to 4 paths at once. The step after the Split waits for every path to finish. |
| **Repeat group** | Runs a nested list of steps for a number of seconds or a number of cycles, with a pause between cycles. Pair it with Press key to tap a key repeatedly. |
| **Condition** | Compares a left value against a right value. On failure, either stops the command or skips a chosen number of the following steps. See [Comparing values](#comparing-values). |
| **Delay** | Waits before continuing: milliseconds, a duration in seconds/minutes/hours/days, or until a fixed date and time. Waits of 60 seconds or more are kept through an app restart; they show up under the Scheduled tab until they run. |
| **LuckyBot controls** | Switches an overlay, an alert, a command, a timer, or a channel point reward on or off. See [LuckyBot controls step](#luckybot-controls-step). |
| **Enable/disable command** | Enables, disables, or toggles another command. |
| **Enable/disable timer** | Enables, disables, or toggles a timer. |
| **Reset timer countdown** | Restarts a timer's interval from now, without changing its enabled state. |
| **Run command** | Runs another command using this run's user and arguments. |
| **Skip steps** | Unconditionally skips a fixed number of the following steps. |
| **Stop here** | Ends the command; nothing after this step runs. Inside a Split it ends only its own path, unless **Inside a Split, end the whole command** is ticked. |
| **Fetch URL** | Calls a URL, optionally pulls one value out with a JSON path (`data.0.name`), and stores it in a variable. |
| **Read from file** | Reads a random line, a specific line, the whole file, or checks whether a file exists, storing the result in a variable. |
| **Run custom script** | Runs one of your uploaded Python scripts (see [Chatbot: Scripts](chat-bot.md#scripts)). Arguments and the trigger context are passed in; whatever the script prints is stored in a variable. |
| **Run JavaScript** | Runs a short script with `user`, `args`, `argString`, `channel`, `count`, and `vars` available. Whatever it returns is stored in a variable. |
| **Set variable** | Stores a value under a name, usable later as `$(name)`. |
| **Write to file** | Appends a line to a file, or overwrites it, with text that can use `$(...)` variables. |

Any step can be switched off without deleting it (right-click it in the Blueprint and choose **Turn off**). A step that is switched off is skipped.

---

## Comparing values

Condition and Branch steps compare a left value with a right value: equal, not equal, greater than, less than, at least, at most, contains, starts with, ends with, matches regex, is empty, is not empty.

- **Text is compared the way people type it.** Capital letters, spaces at either end, and doubled spaces do not count, so a check that `$(userInput)` equals `Mario` is true for "mario" and " Mario ". Alert conditions compare text the same way.
- **The Aa box** on the step makes capitals count, for when "Mario" and "mario" have to be told apart.
- **Equal needs the whole text to match.** To match part of what a viewer typed, use contains, starts with, or ends with.
- **Numbers written with commas are numbers.** A balance of 1,234 compares as 1234, so "at least 1000" works on balances and stats.
- **A sub tier compares with its number.** `$(tier)` holds "tier 1", "tier 2", or "tier 3". Comparing it with 1, 2, or 3 works, and so does Twitch's 1000, 2000, or 3000, or the words "tier 1".

What can be compared is whatever the value list offers: event values, your currencies, counters, queues, stats, OBS values, and the rest. See [Variables](#variables).

---

## Twitch action step

One step with a list of things to do on Twitch. Pick the action, then fill in its fields. Everything is done as you, the streamer.

| Group | Actions |
|---|---|
| **Stream** | Create a clip, set the stream title, set the category, add a stream marker, run an ad, snooze the next ad, set, add, remove, or clear stream tags, branded content label, raid a channel, cancel the raid |
| **Chat** | Slow mode, followers-only chat, subscribers-only chat, emote-only chat, unique chat, shield mode, clear chat, reply to the viewer's message |
| **Moderation** | Time someone out, ban someone, unban or end a timeout, warn someone, make or remove a VIP, make or remove a moderator |
| **Polls and predictions** | Start a poll, end the poll, start a prediction, lock it, pay it out, cancel it (refund) |
| **Channel points** | Switch a reward on or off or pause it, change its cost, name, description, color, cooldown, or limits, settle a reward's waiting redemptions, refund or approve a viewer's redemption |
| **Look something up** | Ad schedule, latest follower, subscriber count, a viewer's Twitch account |

Things to know:

- **Create a clip** clips the last 30 seconds or so and only works while you are live. The clip's link is `$(clipurl)` in the steps after it, so a Send message step can post it.
- The **Look something up** actions do nothing on Twitch. They set values for the steps after them, such as `$(latestfollower)` or `$(subcount)`. The step says which values it sets.
- An action can be aimed at whoever a viewer names, for example `$(touser)`. Only the first word of what the viewer typed is used.
- Only rewards made in LuckyBot can be changed. Twitch does not let an app touch the others.
- A step that cannot run tells you alone, in a LuckyBot card in your own chat window. Nothing is posted in chat.
- The editor's **Test** says what each action would do and changes nothing on Twitch.
- Some actions need a permission that older Twitch sign-ins lack. If Twitch refuses one, sign in to Twitch again under Settings.

### Refund or approve a viewer's redemption

Under Channel points, **Refund or approve a viewer's redemption** rejects one viewer's waiting redemption so Twitch gives the points back, or approves it. Left as it comes, its two boxes read `$(rewardName)` and `$(user)`, which on a command started by that reward is the redemption that ran the command. It can settle the viewer's newest waiting redemption or all of theirs.

- Twitch only gives points back while a redemption is still waiting, so the reward must not be set to Auto-fulfill on the Channel Points page, and it has to be a reward made in LuckyBot.
- A command that refunds on one branch should approve on the other, or the waiting list fills up.
- If there is nothing waiting to refund, you are told in the LuckyBot card in your own chat window.

---

## LuckyBot controls step

Switches one of LuckyBot's own things on or off from a command. Pick what to do (**Switch on**, **Switch off**, or **Flip**), what to switch, and which one:

- **Overlay** - a whole overlay.
- **Alert in an overlay** - pick the overlay, then the alert.
- **Command**
- **Timer**
- **Channel point reward** - only rewards made in LuckyBot can be switched. Rewards made on Twitch are shown greyed out.
- **Captions** - starts or stops closed captions. There is nothing to pick. On a hotkey command this is a mute button for captions; see "Pausing while your microphone is muted" under [Closed Captions](stream-tools.md#closed-captions). The LuckyBot window has to be open.

Each of the others is chosen from a list of what you have. **Type a name** in the list is for a name that comes from a value, such as `$(1)`.

When an overlay or an alert is switched, the overlay's page in OBS loads again to take the change, once the alert it is playing is over.

---

## Home Assistant step

Connect Home Assistant under **Settings > Connections** first. Then the step lists your real devices by name.

Pick what to do (**Turn on**, **Turn off**, **Toggle**, **Run a scene**, **Run a script**, **Press a button**, or **Call a service (advanced)**), then the device. The device list only offers devices that fit the action, and **Refresh devices** loads it again from Home Assistant.

- **Turn on** for a light also takes a **Color** (a name like `red`, a hex value like `#ff8800`, or a color temperature like `3000k`) and a **Brightness %**. Both can be values, so `!lights red` can pass the color in as `$(1)`.
- Turn on, Turn off, and Toggle can **put it back the way it was after** a number of seconds (up to an hour; 0 leaves it).
- **Call a service** takes a service name such as `light.turn_on`, an optional device, and service data as JSON.

### What viewers can control

When the device itself comes from what a viewer types (for example the device field is `$(1)`), the viewer is choosing the device. LuckyBot only lets that through for devices marked **Viewers can control** on the Home Assistant page. Locks, alarms, garage doors and other covers, cameras, valves, and sirens can never be chosen that way. A **Call a service** step cannot take its device or target from a value at all; pick the device directly.

A step with a fixed device runs it whoever typed the command, so use the command's user level to decide who can use it.

---

## Examples

**A simple counter command.** One action, Reply in chat: `Deaths this stream: $(count)`, bound to a counter's view command.

**A greeting with a random line.** A Send message step with several message options added, one picked at random each time, for example `Welcome, $(touser)!` and `Hey there, $(touser).`.

**A gamble command.** Several steps: Condition checking `$(args)` is not empty (else stop), Give currency to subtract the bet, a Condition on `$(random 1-100)` to decide win or lose, then a Send message reporting the result and a Give currency step paying out on a win.

**A coin flip with Branch.** In the Blueprint: When (`!flip`) wired to a Branch checking that `$(random 1-2)` equals `1`. From True, a Send message "Heads, $(user)!"; from False, a Send message "Tails, $(user)!".

**A death counter on a key.** When: Hotkey, Ctrl + Alt + D. One step: Change counter, add 1 to Deaths. Every press counts, and chat stays quiet.

**A clip command.** When (`!clip`), Only if Moderator, then a Twitch action step set to Create a clip, wired to a Send message: `Clipped: $(clipurl)`.

**A reward that gives the points back.** When: Events only, on a reward that asks the viewer to write something. A Branch checking whether `$(userInput)` is empty. From True, a Twitch action step set to Refund or approve a viewer's redemption, rejecting it so the points go back. From False, the steps the reward is for, then the same action set to approve.

**A command for one scene only.** A command limited to your gameplay scene under Only if, so it stays quiet on the starting and ending scenes.

**A starting soon switch.** When (`!live`), Only if Broadcaster, then a LuckyBot controls step that switches the Starting Soon overlay off and another that switches your alerts overlay on.

**Room lights from chat.** When (`!lights`), Only if Subscriber, then a Home Assistant step: Turn on `light.desk_lamp` with Color `$(1)` and put it back after 30 seconds. A viewer types `!lights purple`.

**A lookup command that calls an API.** Several steps: Fetch URL with a JSON path pulling one field into a variable, then Send message using `$(that_variable)` in the reply.

**A punch card.** An extra currency, a command set to Events only on a channel point reward with a Give currency step that gives 1, and an alert with one variant per picture chosen by the viewer's balance. See [Alerts and Variants](alerts-and-variants.md).

Giveaways and raffles have their own page and their own chat commands. See [Giveaways and Raffles](giveaways-and-raffles.md).
