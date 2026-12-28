# Giveaways and Raffles

LuckyBot runs giveaways and raffles from chat and shows them on an overlay. In a giveaway, viewers type a command to enter and everyone who enters has the same chance. In a raffle, viewers hold tickets, and each ticket is one chance in the draw. LuckyBot draws the winner.

The **Giveaways and Raffles** page is in the sidebar under Engage. It has two tabs, **Giveaways** and **Raffles**. Each is set up by itself, with its own commands, chat lines, look and sounds, and one of each can run at the same time.

![Giveaways tab with a giveaway open](images/giveaways.png)
<!-- shot: giveaways.png | /giveaways | Giveaways tab: the overlay made with the page's button, a giveaway with a prize started, eleven made-up viewers typing !enter, the preview set to Live -->

---

## Before you start

- Each tab has a switch at the top right for its chat commands. It is off until you turn it on.
- **The chat bot has to be on** for the chat commands and for LuckyBot to speak in chat. If it is off, the page says so, with a link to the Chatbot page. The buttons on the page still work.
- It all runs in the app, so it works whether or not the overlay is open in OBS. A giveaway that is open when LuckyBot restarts carries on.

---

## Running a giveaway

1. **Start it.** Press **Start a giveaway** on the page, or you or a mod type the start command in chat (`!giveaway` unless you changed it). Whatever is typed after the command is the prize for that one giveaway: `!giveaway A game key`.
2. **Viewers enter** by typing the enter command (`!enter`).
3. **Entries close** when the time you set is up, and LuckyBot draws by itself. **Draw now** on the page, or the draw command (`!draw`), closes entries and draws at once.
4. **The winner** is named in chat and on the overlay.

After the draw:

- **Reroll** (`!reroll`) draws someone else. A reroll never names the same person twice.
- **Clear** (`!endgiveaway`) takes the winner off the overlay. While a giveaway is still running the same button reads **Cancel** and ends it with no winner.

The left side of the page shows how it stands: the time left, how many have entered, and who won. The **Entrants** tab lists everyone who is in.

---

## Giveaway settings

The settings are in tabs on the right. A change saves itself a moment after you make it.

### Giveaway

- **Prize**: shown on the overlay and in chat. Typing something after the start command uses that for one giveaway instead.
- **Entries stay open for** a number of minutes, then it draws by itself. It starts at 5 minutes. 0 keeps entries open until you draw.
- **Keep the winner on the overlay for** a number of seconds (30 to start with).
- **Show names on the overlay as people enter, and spin through them for the winner**.

### Who can enter

- **Everyone**, **Followers** or **Subscribers**. Subscribers and mods count as followers. If Twitch does not answer when LuckyBot asks whether someone follows, the viewer is let in.
- **Mods can enter** and **You can enter (for testing)**.
- **Claim time**: the winner has a number of seconds to say something in chat, or another winner is drawn. Any message counts. 0 means the winner does not have to answer.

### Commands

Five commands, each with a word you can change:

| Command | Who can use it | Starts as (giveaway) | Starts as (raffle) |
|---|---|---|---|
| Start one | You and mods. What is typed after it is the prize. | `!giveaway` | `!raffle` |
| Enter | Viewers | `!enter` | `!enterraffle` |
| Close entries and draw | You and mods | `!draw` | `!drawraffle` |
| Draw someone else | You and mods | `!reroll` | `!rerollraffle` |
| Cancel or clear | You and mods | `!endgiveaway` | `!endraffle` |

Each command needs a word of its own, and a word the other tab already uses cannot be used here. The page marks a box that clashes and saves nothing until the words differ. These commands are answered before your own chat bot commands, so pick words your commands do not use.

### Chat

Every line LuckyBot says: when it starts, when someone enters, when someone may not enter, when entries close, the winner, asking the winner to answer, when the winner answers or does not, when nobody entered, and when it is canceled. Each line lists the values it can use, such as `$(prize)`, `$(user)`, `$(count)` and `$(winner)`. Leave the "someone enters" or "may not enter" line empty to say nothing.

The lines are sent from whichever account the chat bot sends as. The tab says which, with a link to change it on the Chatbot page.

---

## Raffles

A raffle works like a giveaway, with one difference: it draws by ticket. The **Raffles** tab has the same settings as a giveaway plus a **Tickets** tab.

### Setting up tickets

A ticket is one unit of a currency.

1. On the Chatbot page, under Currency, make a currency for the tickets, and a shop item that sells it for the points viewers earn. (You can also use your main currency as the ticket.)
2. On the Raffles tab, open **Tickets** and choose that currency under **A ticket is one**.

The number of tickets a viewer holds is read when they enter. Each ticket is one chance in the draw.

![Raffles tab, Tickets](images/raffles-tickets.png)
<!-- shot: raffles-tickets.png | /giveaways | Raffles tab on its Tickets tab: an extra currency "Raffle tickets" chosen, six made-up viewers holding tickets, a raffle started (they are entered by themselves), the preview set to Live -->

### Ticket options

- **Enter everyone who holds tickets when it starts, so nobody has to type.** Viewers entered this way are not asked the Who can enter rules.
- **Use up the tickets of everyone in the draw once there is a winner.** Everyone who was in the draw goes back to zero tickets once the winner is settled. A reroll after that still works.
- **Also give one free entry to everyone who types the enter command.** With this on, everyone who enters gets one entry, plus one more for each ticket they hold. With it off, it is one entry for each ticket, and a viewer with no tickets is not in the draw.

The page shows how many viewers are in and how many entries they hold between them, and the Entrants tab shows each viewer's entries.

See [Chat Bot](chat-bot.md) for currencies and the shop.

---

## The overlay

Giveaways and raffles share one overlay. It stays invisible until one starts, and shows whichever is running: the prize, how to enter, the time left, names as people enter, and a spin through the names that lands on the winner.

1. On the page, under **The overlay**, press **Make the overlay**.
2. Press **Add to OBS** beside its address and pick a scene. See [Overlays](overlays.md#add-to-obs).

To add it by hand, press **Copy** and make a browser source in OBS with that address, 1920 by 1080.

The overlay follows the page's settings within a second. No refresh is needed in OBS.

**The preview** on the page shows the overlay on a small canvas. The buttons above it choose what it shows: **Live** (the real one, which is empty while none is running), or a made-up one at **Entries open**, **Waiting for the winner** or **Winner**, to set up the look.

![The overlay preview showing a made-up winner](images/giveaways-overlay-winner.png)
<!-- shot: giveaways-overlay-winner.png | /giveaways | the left panel of the Giveaways tab with the preview's Winner button pressed (the app's own made-up winner) -->

**Update it**: when the overlay was made with an earlier version of LuckyBot, the page says so with an **Update it** button. Press it. An overlay made before raffles existed needs this to say Raffle and count tickets.

---

## Look

On the **Look** tab:

- Colors: **Accent**, **Card**, **Text** and **Small text**.
- **Font**: the same list the other overlays use, plus the fonts that come with Windows. **Custom** takes any name (see below).
- **Place**: center, top, bottom or any corner.
- **Size**, **Rounded corners** and **Shadow under the card**.

### Custom fonts

Pick **Custom** in the font list and type a **Font name**:

- Any Google Fonts name works and is loaded for you.
- So does a font installed on the PC that runs OBS. Type its name as Windows shows it.
- For a font kept as a file on the web (.woff2, .woff, .ttf or .otf), put its address in **Font file address**. The name is then only what it is called.

There is no font upload.

---

## Sounds

On the **Sounds** tab, each sound takes a file of your own (**Choose a file** or **From the Media Library**), a volume, and **Hear it** to listen on the page.

- **Music**: loops while entries are open and fades out at the draw.
- **Someone enters**: a short sound works best, because a busy chat plays it a few times a second.
- **Ten seconds left**: plays once.
- **Winner**: plays when the winner's name lands.

The overlay plays the sounds, so they are heard through its browser source in OBS. The preview on the page stays silent.

---

## Limits

- One winner per draw.
- Subscribers do not get extra entries in a giveaway. For weighted chances, use a raffle.
- Entering cannot cost channel points.
