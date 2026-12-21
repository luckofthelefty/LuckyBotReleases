# Stream Deck

LuckyBot has a plugin for the Elgato Stream Deck. With it a key can run one of your commands, switch an overlay on and off, show a live value such as a counter or the song playing, or do something on Twitch. On a Stream Deck + the dials and the touch strip work too.

The plugin talks to the LuckyBot app on the same PC. Nothing goes through the internet and nothing has to be typed in to connect them.

It needs Windows, the Elgato Stream Deck software, and LuckyBot 0.6.447 or newer. The plugin is installed from LuckyBot, not from the Elgato Marketplace.

---

## Installing the plugin

1. Install the Stream Deck software from Elgato and run it once.
2. In LuckyBot open **Settings**, the **Connections** tab, and find **Stream Deck**.
3. Press **Install the plugin**.
4. Quit the Stream Deck software from its icon in the system tray and start it again. It only reads its plugins when it starts.
5. In the Stream Deck software, look in the action list on the right for the **LuckyBot** category.

The Stream Deck section in Settings says whether the plugin is installed and whether it is connected. It shows connected once at least one LuckyBot key is on the page your Stream Deck is showing.

After a LuckyBot update that changes the plugin, the button reads **Update the plugin**. Press it and restart the Stream Deck software the same way.

<!-- shot: Settings, Connections, the Stream Deck section showing connected -->

---

## The keys

Drag an action from the LuckyBot category onto a key. Its settings appear at the bottom of the Stream Deck window. A change is saved as you make it.

| Action | What the key does |
| --- | --- |
| **Run a command** | Runs one of your LuckyBot commands as you, with no cooldown |
| **Twitch action** | Does one thing on Twitch, with no command made for it |
| **LuckyBot action** | Presses one of LuckyBot's own buttons: ads, the alert queue, the thon, a giveaway, Spotify |
| **Switch on or off** | Switches an overlay, an alert, a command, a timer, a reward or captions, and shows whether it is on |
| **Show a value** | Shows text with live values in it, kept up to date every second |

When LuckyBot is not running, a key that shows something says so, and a pressed key shows the yellow warning mark.

### Run a command

Choose the command. **Text after the command** is what you would have typed after it in chat, for a command that reads it.

The command runs as you, so it is allowed whatever its permission level, and its cooldown is skipped. The chat bot and Commands have to be switched on in LuckyBot.

A key on a counter's own command, such as `!death`, adds to the counter on every press. The counter's anti-spam cooldown does not apply to a key.

### Twitch action

Choose what to do. The fields under it change with the choice.

- **Stream:** create a clip, add a stream marker, run an ad, snooze the next ad, set the title, the category or the tags, the branded content label, raid a channel, cancel the raid.
- **Chat:** slow mode, followers-only, subscribers-only, emote-only, unique chat, shield mode, clear chat.
- **Moderation:** time someone out, ban, unban, warn, VIP, moderator.
- **Polls and predictions:** start or end a poll, start, lock, pay out or cancel a prediction.
- **Channel points:** switch a reward, change its cost, name, description, color, cooldown or limits, settle its waiting redemptions.

It is done as you, the moment the key is pressed. LuckyBot has to be signed in to Twitch. The chat bot does not have to be on.

Twitch only lets LuckyBot change channel point rewards that were made in LuckyBot.

### LuckyBot action

| Group | Actions |
| --- | --- |
| **Ad Manager** | Run an ad break now, skip the next break, put the next break off 5 minutes |
| **Alerts** | Skip the alert that is playing, pause the alert queues, resume them, clear the alerts that are waiting |
| **Thon** | Pause or resume the thon, add or take time or points |
| **Spotify** | Next song, back a song, play or pause, mute or unmute, volume up 10, volume down 10 |
| **Giveaway** | Start, draw a winner, draw another winner, end |
| **Raffle** | Start, draw a winner, draw another winner, end |

**Add or take time or points** asks for an amount: seconds for a thon clock, points for a points thon. A minus takes away.

The Spotify actions need Spotify connected in LuckyBot and Spotify Premium. Volume and mute only work on a device whose volume Spotify lets an app set: the desktop app, not a phone. Spotify has no mute of its own, so mute sets the volume to 0 and unmute puts it back where it was.

### Switch on or off

Choose what to switch and name it. **A press** can flip it, switch it on or switch it off. The key is drawn on or off from what LuckyBot says, so it stays right when you change the same thing in the app.

A key cannot show whether a channel point reward or captions are on. Captions run in the LuckyBot window, so the window has to be open.

### Show a value

Type the text for the key. A line break in the box is a line break on the key. **Add a value** puts a live value into the text from a list in groups:

- **Stream:** viewers, uptime, category, title, followers, subscribers, the time.
- **Thon and ads:** the thon clock, thon points, whether the thon is running, the time to the next ad break.
- **Spotify:** the song, the artist, song by artist, the last song.
- **OBS:** the scene, whether it is streaming or recording.
- **Counters, currencies and queues** of your own.
- **Stats, goals and charity:** every value a widget can show.

For example, a deaths key:

```
Deaths
$(counter:Deaths)
```

Other settings:

- **Scroll text that does not fit.** Text that fits is left alone. A line that is too wide stands still for a moment, slides across and comes round again. Good for a song name.
- **A press runs.** A command or a LuckyBot action to run when the key is pressed. With the deaths key above set to run `!death`, the key shows the count and adds one.
- **Colors.** The color of the key and of its text. **Reset** goes back to white on dark.

<!-- shot: a Stream Deck page with a command key, a switch key and a value key showing a counter -->

---

## Dials and the touch strip

These two actions are for the dials of a Stream Deck +. Drag one onto a dial.

### Change with a dial

Turning the dial changes a number, and the touch strip above it shows the number.

| The dial turns | What a click does |
| --- | --- |
| **A counter** | Adds or takes the amount you set, 1 by default |
| **Thon clock** | Adds or takes seconds, 60 by default |
| **Thon points** | Adds or takes points |
| **Spotify volume** | Raises or lowers the volume, 5 percent by default |

Turn right for more, left for less. A fast spin is sent as one change.

**A push runs** and **A tap runs** each choose a command or a LuckyBot action: one for pushing the dial in, one for tapping its part of the touch strip. A tap does what a push does until you give it something of its own. A Spotify volume dial with its push set to **Mute or unmute** is a volume knob.

### Show on the touch strip

Shows a title, a line of text with live values, and a progress bar if you want one.

- **Title** and **Text** work as on a value key. **Scroll text that does not fit** moves long text along a letter at a time.
- **Bar shows** is the value the bar fills from, and **Out of** is what counts as full. Leave **Bar shows** empty for no bar. With **Out of** empty the value is taken as a percent.
- **A push runs**, **A tap runs**, **A turn right runs** and **A turn left runs** each choose a command or a LuckyBot action. A turn runs it once, however far you spin.

For example, a song readout: the text `$(spotifytrack) by $(spotifyartist)` with scrolling on, a turn right set to **Skip to the next song**, a turn left set to **Go back a song**, a push set to **Play or pause** and a tap set to **Mute or unmute**.

<!-- shot: the touch strip of a Stream Deck + with a counter dial, a Spotify volume dial and a scrolling song readout -->

---

## If something does not work

| What you see | What to do |
| --- | --- |
| No LuckyBot category in the Stream Deck software | Quit the Stream Deck software from the system tray and start it again. Closing its window is not enough. |
| A key says "LuckyBot is not running" | Open the LuckyBot app. The keys come back by themselves within a few seconds. |
| The settings of a key say LuckyBot could not be reached | Open LuckyBot, then press **Install again** under Settings, Connections, Stream Deck. |
| A command key shows the warning mark | The chat bot or Commands is switched off, or the command itself is. The reason is in the Stream Deck software's log for the plugin. |
| A Twitch action does nothing | LuckyBot tells you why in your own chat window, as it does for a command's Twitch step. Most often LuckyBot needs a new Twitch sign-in. |
| Spotify volume shows "No device" | Spotify is not playing anywhere, or it is playing on a device whose volume an app cannot set. |
| New settings do not appear after a LuckyBot update | Press **Update the plugin** under Settings, Connections, Stream Deck and restart the Stream Deck software. |

A key that runs a command, the hotkeys on the [Commands](commands.md) page and the remote Deck of [LuckyBot Cloud](settings.md) are three separate things. A Stream Deck key does not need a hotkey set on the command.
