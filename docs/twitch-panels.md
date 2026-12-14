# Twitch Panels

LuckyBot can show Twitch's own Stream Manager panels inside the app: the stream info form (with the go live notification), Quick Actions, the reward queue and the mod actions log. They are the same panels OBS offers as Twitch docks. You can put them on Home as tiles, open them together in one window called the Twitch dock, or both.

The tiles are added from **Edit Home** on the Home page. The **Twitch dock** button is in the sidebar under Live, right after Chat.

These are Twitch's pages, shown by LuckyBot. They do things Twitch gives apps no other way to do, such as setting the go live notification. They work in the LuckyBot app only, not in a browser, LuckyBot Cloud or the Deck.

---

## Signing in to Twitch, once

The first time a Twitch tile or the Twitch dock loads, it shows Twitch's sign-in page. Sign in there the way you do on twitch.tv.

- Windows may offer a passkey as soon as the page loads. If you have no passkey for Twitch on this PC, close that prompt and sign in with your username and password.
- This sign-in is separate from the Twitch login LuckyBot itself uses. It is kept on this PC and is shared by every Twitch tile, the Twitch dock, the player window and the viewer card.
- To remove it, click **Edit Home** and press **Sign out of Twitch in LuckyBot** on any Twitch tile.

---

## Adding a Twitch tile to Home

1. Open Home and click **Edit Home**.
2. In the bar that appears, click **Add a tile**.
3. The Twitch tiles have "(Twitch)" in their name. Add each one you want.
4. Each new tile lands at the end of the board. Drag it, or use the arrows and width buttons on its bar, to put it where you want it. While you are editing, a Twitch tile shows a description in place of the Twitch page.
5. Click **Done**. The Twitch pages load in their tiles.

<!-- shot: Home with the Quick actions (Twitch) and Stream info (Twitch) tiles -->

The Twitch tiles are not on Home until you add them.

---

## The tiles

| Tile | What it is |
|---|---|
| **Stream info (Twitch)** | Twitch's own form: title, go live notification, category, tags and the rest. Press Done inside the form to save. |
| **Quick actions (Twitch)** | Your Quick Actions buttons: run an ad, clip, raid, start a poll or a prediction. A button acts on your channel as soon as you press it. |
| **Reward queue (Twitch)** | Channel point requests waiting for you, for every reward, not only the ones LuckyBot made. Completing or rejecting one is final. |
| **Mod actions (Twitch)** | The log of bans, timeouts and deleted messages by you and your mods. |

Under each tile:

- **Reload** loads the Twitch page again.
- **Pop out** opens the Twitch dock with that panel in front.

The **Stream info** tile that was already on Home (without "Twitch" in its name) still works and needs no Twitch sign-in. It cannot set the go live notification.

---

## Watch stream

The Stream info (Twitch) tile has a **Watch stream** button. It opens Twitch's player for your channel in a window of its own. Because it is signed in as you, your own channel plays without ads. It starts muted.

The window remembers its size and place.

---

## The Twitch dock

The Twitch dock is one window that holds all four panels, to keep beside OBS.

- Open it from **Twitch dock** in the sidebar, or from **Pop out** on any Twitch tile. You do not need a Twitch tile on Home to use it.
- The bar at the top has a button for each panel: Stream info, Quick actions, Reward queue and Mod actions.
- The dock shows the panels as tabs, one at a time, or stacked one under the other. The **Stack** button switches to stacked, and it then reads **Tabs** to switch back. As tabs, the panel buttons pick the one in view. Stacked, they switch each panel on or off.
- **Reload** loads the panels again.
- **Keep on top** holds the window above other windows.
- The dock remembers its layout, size and place.

### Opening it at startup

Switch on **Open Twitch dock at startup** in Settings, under Startup, and the dock opens by itself when LuckyBot starts, the way you last left it. It is off until you switch it on. If you have not signed in to Twitch inside LuckyBot yet, the dock opens on Twitch's sign-in page.

See [Settings](settings.md) for the other startup choices.

---

## Viewer cards in Chat

Once you are signed in to Twitch inside LuckyBot, clicking a name in [Chat](chat.md) opens Twitch's own viewer card in a LuckyBot window, with mod comments and that viewer's history in the channel.

If you are not signed in, LuckyBot's own card opens as before, with a **Connect to Twitch** link at the bottom. It shows Twitch's sign-in in a window, and when you have signed in it opens that viewer's Twitch card.

---

## Good to know

- None of this works from a browser, LuckyBot Cloud or the Deck. It needs the LuckyBot app.
- Each Twitch tile is a full Twitch page running in the background. Several at once use noticeably more memory. If you mainly use the dock, you can leave the tiles off Home.
- If a panel looks wrong or stops loading after a Twitch update, press **Reload**. If it stays broken, report it from **Report a bug or idea** in the sidebar.
