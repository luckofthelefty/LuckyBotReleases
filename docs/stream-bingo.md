# Stream Bingo

LuckyBot connects to Stream Bingo, the bingo game of the Stream Bounty extension on Twitch. Once it is connected a command, an event or a Stream Deck key can call a square, and what happens in the game (a square called, a bingo, a game starting) can set off an alert or a command.

To do that LuckyBot needs your list of squares from Stream Bingo. This page is about getting that list in, one list for each kind of bingo game you run.

It needs LuckyBot 0.6.451 or newer.

---

## What a list is

On Stream Bingo each square of a game has a link of its own that calls it. Stream Bingo shows those links as lines like this, one per square:

```
Player Death: https://api.stream-bingo.com/games/events/12345678/your-key/0ed329da-d135-4035-8be0-6bfa9dee5501/call
```

The name in front is the square. The link holds your channel, your API key and the square. LuckyBot reads all three from the lines you paste, so there is nothing else to fill in.

If you have more than one set of squares on Stream Bingo, for example one for a horror game and one for chatting, each set has its own links. Each one is a list in LuckyBot.

---

## Copying a list from Stream Bingo

1. In LuckyBot, under **Settings**, **Connections**, **Stream Bingo**, click **Open Stream Bounty's configuration on Twitch** (LuckyBot 0.6.452 or newer). Or get there by hand: on Twitch, open your **Creator Dashboard**, then **Extensions**, then **My Extensions**, and click the gear on **Stream Bounty**. The address is `https://dashboard.twitch.tv/u/your-name/extensions/manage` with your channel name in it.
2. In the Extension Configuration window, click **Bot Integration** in the list on the left, then **Bot Event Calls** under it.
3. Under **Bot Event Calls** each of your sets of events is a row with its name and how many events it has. Press **Copy All** on the row you want. The whole list is now on your clipboard.

![Bot Integration, Bot Event Calls, Copy All](images/stream-bingo-copy-all.png)

Stream Bingo calls a square an event and a set of squares an event set. Squares are added and changed under its **Event Configuration**, which the same page links to.

Your API key is part of every link. Treat the list like a password: do not show it on stream or paste it anywhere public.

---

## Adding the list to LuckyBot

1. In LuckyBot open **Settings**, the **Connections** tab, and click **Stream Bingo**.
2. Paste the list into the box.
3. Type a name for it under **Name for this list**, for example the game it is for. With no name it is saved as "My squares".
4. Press **Save**.

The line at the top reads "Key saved" with the number of squares known, and the list appears at the bottom of the section with its name and how many squares it has. Click it to see the squares.

![Settings, Connections, Stream Bingo](images/stream-bingo-settings.png)

### Adding another list

Do the same again for the next set of squares: press its Copy All on Stream Bingo, paste, give it a different name, and save. The lists are kept side by side.

<!-- shot: the Stream Bingo section with two saved lists (from Nick) -->

### Changing a list

When you add, rename or delete squares on Stream Bingo, press that set's Copy All again and paste the list under **the same name**. That list is replaced whole and the others are left alone.

### Removing a list

Click the list at the bottom of the section, then press **Remove this list** twice. Your key and your other lists stay. **Remove key and squares** takes everything out.

---

## Using your squares

### In a command

Add a **Twitch action** step to a command and choose one under **Stream Bingo**: call a square, take a square back, call a random square, call every square, or start a vote. For a square, pick the list and then the square, or type its name.

![The Stream Bingo actions of the Twitch action step](images/stream-bingo-actions.png)

A game has to be running on Stream Bingo for a call to do anything.

### When a square is called

In a command's events, pick **SquareCalled** under StreamBingo on the Native tab.

![The Stream Bingo events in the event list](images/stream-bingo-events.png)

 Left as it is the command runs for any square. To run it only for some, pick the list and then each square.

### The same square in two lists

You do not tell LuckyBot which game is running. If "100 Bits" is in two of your lists, a call for "100 Bits" goes to whichever of them the running game has.

---

## Squares that call themselves

In the same Settings section, **Squares that call themselves** has LuckyBot call a square the moment its thing happens: a cheer of 200 Bits calls your "200 Bits" square, three gifted subs call "3 Gift Subs". It is off until you switch it on.

If Streamer.bot or Stream Bingo's own automations already call these squares, leave this off or switch those off, so a square is not called twice.

---

## Connecting with the key alone

You can paste only your API key in place of a list. LuckyBot then has no squares until your next game starts on Stream Bingo, and reads them from the game. Random, all and the vote work right away. Pasting the list is the dependable way and gives you the squares at once.

---

## If something is not right

| What you see | What to do |
| --- | --- |
| "No list saved yet" in a step | Paste a list under Settings, Connections, Stream Bingo |
| A square is missing from the dropdown | It was added on Stream Bingo after the list was pasted. Paste that set's list again under the same name |
| A call does nothing | Check that a game is running on Stream Bingo and that the square is part of it |
| Stream Bingo did not accept the key | The key was made again on Stream Bingo. Press Copy All again and paste the list under the same name |
