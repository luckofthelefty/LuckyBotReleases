# Stream Credits

Stream Credits is an overlay that rolls end-of-stream credits, like the end of a film: the names of everyone who was part of this stream, sorted into sections. Moderators, VIPs, new subscribers, gifters, cheers, tips, raiders, new followers and chat.

LuckyBot keeps the list for you all stream. You put the overlay in your ending scene, and it rolls from the start each time that scene comes on.

It is made from the **Stream Credits** template, under the Advanced tab of the New Overlay browser on the Overlays page.

![Stream Credits rolling, with the Moderators, VIPs and New Subscribers sections](images/stream-credits-rolling.png)
<!-- shot: stream-credits-rolling.png | /overlay/<token> | a Stream Credits overlay made from the picker, its page opened at 1920 by 1080 with /api/credits/seed answered with made-up names and a dark page background added, taken about 13 seconds into the roll -->

---

## Setting it up

1. On the **Overlays** page, start a new overlay, open the **Advanced** tab and pick **Stream Credits**. Name it and create it.
2. Copy the overlay's address and add it to your ending scene in OBS as a browser source, 1920 by 1080.
3. Open the overlay in the editor and set its look in the **Settings** panel under the preview (see the settings below).

While this stream has no names yet, the editor's preview shows sample names, so there is something to style. To see sample names in OBS as well, switch on **Show sample names**, and turn it off before your stream.

LuckyBot only has to be open during the stream. The list fills in whether or not the overlay is on screen.

See [Overlays](overlays.md) for making overlays and adding them to OBS, and [Advanced Editor](advanced-editor.md) for the editor the settings are in.

---

## What it lists

Each section is a title with names under it. You choose which sections show, what each is called, and their order.

| Section | Who is in it |
|---|---|
| **Moderators** | Moderators who chatted or were in the viewer list. |
| **VIPs** | VIPs who chatted or were in the viewer list. |
| **New Subscribers** | First-time subs this stream, on any platform you have connected. |
| **Resubscribers** | Resubs this stream, with their month count. |
| **Gifted Subs** | People who gifted subs, with how many. |
| **Cheers** | Bits cheered and bits Power-Ups, added up per person. |
| **Tips** | Tips and donations from every source you have connected, added up per person. |
| **Raiders** | Channels that raided you, with how many viewers they brought. |
| **New Followers** | New follows this stream. |
| **Subscribers Who Were Here** | Everyone with a sub badge who was here, not only new subs. Off to start with. |
| **Chat** | Everyone who chatted, and lurkers when that setting is on. |

The names come from everything LuckyBot hears during the stream: its own Twitch connection, Streamer.bot and LuckyBot Cloud. While you are live it also reads the Twitch viewer list every few minutes, so a mod who lurked all stream is still credited.

Test events and replayed events are never added to the list.

---

## The list starts over with each stream

- A new stream starts the list over by itself. If your stream drops and you are back within ten minutes, it is the same stream and the list carries on.
- If you open LuckyBot in the middle of a stream, a list saved during an earlier stream is dropped.
- **Clear the list**, a button at the end of the Motion settings, starts this stream's list over by hand.

---

## It rolls when the scene comes on

With **Start over each time the scene is shown in OBS** on (it is on to start with), the overlay reads the newest names and rolls from the start whenever its scene goes live. So the overlay can sit in your ending scene all stream, and the credits are right when you switch to it.

**Roll again**, a button in the Motion settings, rolls the credits again in OBS without switching scenes.

---

## Settings

The settings are grouped in the Settings panel.

### Sections

For each section: **Show**, its **title** (blank for no title) and its **position** (lower comes first).

### Header and footer

- **Opening title** ("Thanks for watching!" to start with) and a **line under the title**. In that line, `{channel}` is your channel name and `{today}` is the date.
- **Closing line** ("See you next stream!").
- **Line shown when nobody is listed yet**.
- A **logo or picture**, above the opening title, below the closing line, or both, with its height.

### Names

- **Order names**: biggest first (bits, gifts, tips, months), in the order it happened, or A to Z.
- **Show amounts beside names** (bits, gifts, tips, months, raid size, sub tier), beside the name or under it.
- **Count viewers who never typed**, from the Twitch viewer list.
- **Show each person in one section only** (their first).
- **Most names in one section** (0 for all of them).
- **Leave out bots**, **Leave yourself out**, **Leave out anonymous gifts and cheers**, and **Never show these names**.
- **Show sample names**, for setting up the look in OBS.

### Layout

- The **credits area**: its left edge, width, top edge and height as a percent of the screen, so the credits can roll in one part of the scene, beside a camera for example.
- **Columns of names** (1 to 8), column width, the space between columns and between names, and whether names fill across or down.
- How names and titles line up (left, center, right), and the space under a title, between sections, and after the opening and before the closing.
- **Fade at the top and bottom of the area**.

### Text styles

Three styles, each with its own font, size, weight, color, capitals and letter spacing: the **opening title**, the **section titles** and the **names**. The section titles can have a line under them, and amounts have their own color and size. The closing line uses the opening title's font and color, with its own size.

For a font that is not on the list, pick **Custom** and type its name: any Google Fonts name, or a font installed on the PC. The **Fonts** group also takes the address of a font file or a stylesheet.

### Effects

Text shadow, text outline, and a backdrop behind the credits with its color, opacity and corner rounding. The backdrop is see-through to start with.

### Motion

- **Scroll speed**, or **roll for exactly this many seconds**. With a set length the speed changes so the whole list fits, which is handy for an ending scene of a set length.
- **Start**: rising in from the bottom, or with the opening already on screen. **Wait before rolling** a number of seconds.
- **At the end**: stop with the closing line in the middle, roll again from the start (after a pause you set), or fade away.
- **Start over each time the scene is shown in OBS**.
- The **Roll again** and **Clear the list** buttons.

---

## Good to know

- Events from a channel you moderate, opened as a chat tab, are not added to your credits. Only your own channel counts.
- The overlay keeps the code it was made with. After a LuckyBot update that changes the template, use **Update template** in the editor to bring an existing credits overlay up to date.
