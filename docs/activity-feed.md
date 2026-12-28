# Activity Feed

The activity feed shows stream events from every connected source in real time. Use it to monitor what is happening, replay events, and check event data when building alert conditions.

![Activity feed](images/activity.png)
<!-- shot: activity.png | /activity | made-up rows: eight in the stored feed (luckybot:activity:events) with their chips, a raid and a cheer sent down a stand-in for /api/twitch/native-ws with made-up records from /api/activity/set-off; walkthrough card closed -->

---

## Event sources

Events arrive from up to three places:

- **Twitch**: native events from your Twitch login. Always active, and enough by itself: with no Streamer.bot and no LuckyBot Cloud, the feed shows follows, subs, cheers, raids, and the rest straight from LuckyBot's own Twitch connection. TikTok LIVE and TreatStream events arrive here too when those connections are on, StreamElements tips, merch, and store redemptions do when **Live events** is switched on under **Settings > Connections > StreamElements**, and Streamlabs tips and merch do once you save your token under **Settings > Connections > Streamlabs**.
- **Streamer.bot**: optional, over a local WebSocket. Adds YouTube events (including Super Chats, memberships, and YouTube Gifts), Kick events, and anything else your Streamer.bot connects to.
- **LuckyBot Cloud**: optional, via a cloud token and a subscription. Relays services such as Ko-fi, Streamlabs, StreamElements, Fourthwall, and custom WebSocket feeds.

All can be active at once; duplicate copies of the same event are collapsed automatically. A gift bomb that arrives from both Twitch and Streamer.bot shows as one row. When LuckyBot Cloud sends earlier events as the app starts or reconnects, each one is added once, so nothing doubles after a restart. While LuckyBot's own TreatStream connection is up, Streamer.bot's copy of a treat is ignored, so a treat shows once and fires your chatbot treat trigger once. Connections are set up in **Settings > Connections**.

The feed header shows the connection state, a viewer-count pill (click to show or hide the number), an ad countdown during mid-rolls, a **Pop out** button for a separate window, a second pop-out button that opens the feed together with Chat, a text size switch, the **Show what each event set off** button, and a **Copy OBS dock URL** button so the feed can run as a custom browser dock inside OBS. The popout has a **Keep this window on top** option.

The connection state reads **Connected** when Streamer.bot is connected, and also when Streamer.bot is not connected and the feed is reading Twitch from LuckyBot itself. Hover it to see which.

The text size switch is three **A** buttons: Small, Normal, and Large. The main page, the popout, and the OBS dock each remember their own size.

### Pop-outs and the OBS dock

A pop-out or an OBS dock shows what the app's own feed shows. When one opens it takes the app's recent events, so a dock opened in the middle of a stream is not empty. A dock or pop-out that has never had its tabs changed starts with the app's service tabs. Test events and events from LuckyBot Cloud reach docks and pop-outs too. Hidden event types are still set per window.

The second pop-out button puts the Activity feed and Chat in one window with two tabs. Dragging one of the two pop-outs onto the title area of the other joins them as well. See [Chat](chat.md#activity-and-chat-in-one-pop-out).

---

## The event list

Each row shows the event type as a colored badge, the viewer's name, a summary (tier, months, amount, message), and the arrival time. Click a row to expand the full payload as key/value pairs. Gift bombs fold their individual gifted subs into one row. A single gifted sub shows as one Gift Sub row with the viewer who got it. When a viewer pays a gift forward, the moment shows once, as the gift: the separate Pay Forward row is left out when the same viewer's gift is in the feed. A Twitch Piñata's rows carry a small "Piñata" label.

**Mark all read** and **Clear history** live at the top of the feed. The feed keeps recent events between app restarts and pages older ones in batches of 200. Right-click a row to **Filter to this event** type temporarily.

### What each event set off

Under each event, chips show what it set off in LuckyBot: the alert it played (overlay and alert or variant name), the chatbot command it ran or skipped, the subathon time or points it added, and any thon goal it reached. The chips stay with the row after a restart.

The lightning button in the header turns the chips on and off. Each window remembers the choice.

![Set-off chips under two feed rows](images/activity-set-off.png)
<!-- shot: activity-set-off.png | /activity | same setup as activity.png with Controls folded, cropped to the header (text size and lightning buttons) and the first two rows with their chips -->

---

## Tabs

The tab bar groups events by service (Twitch, YouTube, and so on), plus an **All** tab. Click the **+** button to add or remove service tabs.

Right-click any service tab for:

- **Filter events**: a searchable list of that service's event types. Toggle each on or off, or use select all, deselect all, and reset to defaults. Noisy types like chat messages and viewer-count updates are hidden by default.
- **Remove tab**

---

## Replaying events

Click **Replay** on any event row to send that event through your overlays as if it had just arrived. Overlays evaluate variant conditions and queue matching alerts exactly like a live event. Replay works the same for events that came in through LuckyBot Cloud.

A line under the row then says what the replay reached, for example "Replayed on 1 open overlay. Listening for it: Stream Alerts / Cheer." When nothing played it says why:

- the alerts are paused,
- the overlays listening for it are not open in OBS or a browser,
- no alert listens for that event (it was still sent to your open overlays, so an advanced overlay can react to it).

A replay only plays alerts. Commands, chat messages, and subathon time are not run again, and the replay does not add set-off chips as if the event happened twice.

---

## Customizing event display

Click **Customize** on any expanded event row to change how that event type renders:

- **Label**: override the badge text.
- **User template** and **Meta template**: `{{fieldKey}}` templates for the name and summary columns, with insert buttons for the available fields.
- **Colors and sizes** for the badge, user text, and meta text.

Click **Reset** to remove the customizations for that type. Customizations persist between sessions. A short walkthrough at the top of the page fires a demo Cheer event so you can try it.

---

## Alert queue controls

The **Controls** panel monitors and controls playback without leaving the page. Its header shows how many alerts are playing and queued.

Global controls: **Pause / Resume**, **Skip** (cut the current alert short on every queue), **Clear** (drop every queued alert), **Mute TTS / Unmute TTS**, and **Reload Overlays** (force every connected browser source to reload, which fixes a blank or errored overlay without touching OBS).

Expand the panel for per-queue rows showing the queue name, blocking or non-blocking status, assigned overlays and whether each is currently loaded in OBS, the playing alert, and the waiting count, with the same pause, skip, clear, and mute controls per queue.

Below the controls, live bars appear for hype trains, polls, predictions, and outgoing raids while they are running. A Twitch Piñata's bar carries a small "Piñata" label.

---

## The thon bar

A running or paused [thon](thons.md) shows as a bar on the feed, in the main window, the pop-out, and the OBS dock. It shows the time left on a subathon, or the score on a points thon, and says so when the thon is paused. With a countdown and a points thon running together, each gets its own bar.

Click **View activity** to open the last five things that moved the thon: who added what, and how much. **Hide activity** closes it. In the main window, the thon's name opens the Thons page.

---

## Tabs at the bottom of the feed

Two tabs can sit at the bottom of the feed. Each slides a panel up when clicked. Both are off until you switch them on, and both choices are kept per PC.

- **Song requests**: the song request queue. Switch it on with **Show the queue on the Activity feed** on the Chatbot page's Song Requests tab. The tab only appears while song requests are in use: the feature is on, or a song is on the list. The closed tab says what is playing and how many are waiting.
- **Reward queue**: channel point redemptions waiting for your approval. Switch it on with **Also on the Activity feed** on the Channel Points page. The tab only appears when at least one of your rewards waits for approval. The closed tab says how many are waiting. In the panel, approve or reject each redemption (rejecting gives the points back), or use **Approve all** and **Reject all**. Twitch only lets LuckyBot see and settle redemptions of rewards that were made in LuckyBot.

See [Chatbot](chat-bot.md) for song requests and [Stream Tools](stream-tools.md) for channel points.
