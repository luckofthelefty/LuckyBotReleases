# Stream Summary

LuckyBot keeps a record of each stream it is open for: every sub, gift sub, cheer, raid, tip and follow, title and category changes, how busy chat was minute by minute, and your viewer count. Two places use it:

- The **Stream Summary** page (sidebar, under Live) shows each stream's numbers and the moments worth a look.
- The clip editor in the **Video Manager** draws the same moments on a VOD's timeline, so you can jump to a moment and clip it.

![Stream Summary page](images/stream-summary.png)
<!-- shot: stream-summary.png | /stream-summary | /api/stream-log answered with three made-up streams; the chosen one is three hours with two chat spikes, built with the server's own rules (lib/stream-log.js) from made-up events and minutes -->

---

## What gets recorded

- Recording starts by itself when you go live with LuckyBot open, and stops when the stream ends. If the stream drops and comes back within ten minutes, it is the same stream.
- A stream that was already live when you opened LuckyBot is picked up within about a minute, from that point on.
- It does not need captions or the chat bot.
- Nothing is recorded while you are offline. Test events and replayed events are not recorded.
- Everything stays on your PC. The newest 200 streams are kept.
- Streams from before this feature was added (version 0.6.421) have nothing to show.

---

## The Stream Summary page

The list on the left has your streams, newest first, each with its date, title, length, peak viewers and number of chat messages. A stream that is still going is marked **Live** and keeps filling in. Click a stream to open it.

### The numbers

- **Peak viewers**, with the average
- **Chat messages**, with how many a minute and the busiest minute
- **Subs and resubs**, with gifted subs counted beside them
- **Bits**, with the number of cheers
- **Raids**, with how many viewers they brought in
- **Follows**
- **Tips**

### The stream, start to end

A graph of the whole stream. Chat activity is the filled shape and viewers are the line. Each event is a dot at its time, and each chat spike has a numbered badge. Hover a dot or a badge to read what it was.

### Moments worth a look

The moments that stood out: chat spikes, raids, gift subs and larger cheers.

### Everything that happened

Every event in order, with its time into the stream. The chips above the list show or hide a kind: Chat spikes, Gift subs, Subs, Bits, Raids, Tips, Follows, Rewards, Title and category. Follows and Rewards start hidden. The same chips decide which dots are on the graph.

### Opening a moment in the VOD

Click a moment, in either list or on the graph, and the Video Manager opens on that stream's VOD with a clip already placed around the moment. This needs the stream's VOD to still be on Twitch.

### Deleting a stream's summary

**Delete** on a finished stream removes its events, chat activity and viewer counts from LuckyBot. It asks first. The VOD on Twitch is not touched.

---

## The event timeline in the clip editor

Open the **Video Manager**, find a VOD, and press **Create Clip**. If LuckyBot recorded that stream, the clip editor shows:

- **The graph under the VOD track.** It is the same graph as on the Stream Summary page, with chat activity, viewers, a dot per event and a numbered badge per chat spike. It scrolls and zooms with the track.
- **A list of the stream's moments beside the player**, with a chip for each kind to show or hide it. Follows and Rewards start hidden.

Click a moment in the list or on the graph. The player jumps there, and the clip is placed from 20 seconds before the moment to 10 seconds after, ready to trim.

If nothing was recorded for a VOD, the editor says so under the track and works as before.

See [Stream Tools](stream-tools.md#video-manager) for the rest of the Video Manager.

---

## Good to know

- LuckyBot has to be open while you are live. A stream it was closed for is not in the list.
- Peak viewers reads "Not read" when LuckyBot could not get a viewer count for that stream.
- A chat spike is a stretch where chat was much busier than usual for that stream. They are often the funniest or loudest moments, so they are a good place to start looking for clips.
