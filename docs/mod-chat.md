# Mod chat

Mod chat is a private line between you and your mods. Your mods type in a private channel of your own Discord server, from any device. LuckyBot shows what they write to you while you stream, and lets you answer without opening Discord.

The **Mod chat** page is in the sidebar under Live. The chat is on the left and the setup is on the right.

Discord carries every message. Nothing goes through LuckyBot Cloud, and a mod chat message is never shown on an overlay.

![Mod chat, connected](images/mod-chat.png)
<!-- shot: mod-chat.png | /mod-chat | GET /api/mod-chat and /api/mod-chat/setup answered with made-up data: connected to #mod-chat in "LuckyStreamer's Lounge", six messages from made-up mods, all three steps done -->

---

## What you need

- A Discord server of your own, with a private channel for you and your mods.
- A small Discord bot that you make yourself (step 1 below). Discord only lets a bot read a channel for an app, so there is no way around this part. LuckyBot runs the bot for you on your PC while the app is open. There is nothing to host or install.

Your mods need nothing but Discord.

---

## Setup

The three steps are on the page itself. Each one ticks itself off when it is done.

### 1. Make your bot on Discord

1. Click **Open Discord's developer site** on the page, press **New Application** there and give it a name. The name is what your mods will see posting your answers.
2. Open the application's **Bot** page and switch on **Message Content Intent**. Save.
3. On the same page press **Reset Token** and copy the token.
4. Paste the token into the box on the Mod chat page and press **Save**.

The page then says what your bot is called.

The token is the bot's password. Do not show it on stream or share it. LuckyBot keeps it encrypted on this PC. It is never shown again, never sent to LuckyBot Cloud and never put in an export.

### 2. Add it to your server

Press **Add it to my server**. Discord opens and asks which server. The permissions the bot needs (seeing the channel, reading its history and sending messages) are already ticked. Approve it.

The step ticks itself off a few seconds after you add the bot. **Check again** looks right away.

### 3. Choose the channel

Pick the channel from the list. Mod chat switches on when you choose one.

A channel the bot cannot use is listed greyed out, marked "the bot is not in this channel". That is normal for a private channel: open the channel's settings in Discord, then Permissions, then Add members or roles, and add your bot. It becomes choosable in LuckyBot a few seconds later.

When it is connected, the line above the chat reads "Connected" with the channel's name and the bot's name.

---

## Reading and answering

Messages from the channel show on the left of the page, newest at the bottom.

- Type in the box at the bottom and press **Send** to write to your mods. The bot posts it in the channel with your name in front.
- Hover a message and press **Answer** to reply to that message. In Discord it shows as a reply, and the mod you answer is notified.

### Your name on what you send

Under **Options**, **Your name on what you send** is put in front of your lines, because they are posted by the bot. It starts as your Twitch name. Leave it empty to send them bare.

### Tagging people

Type `@name` and that person is notified in Discord. It works with a nickname, a display name or a username, and with role names such as `@Mods`.

`@everyone` and `@here` never notify anyone from LuckyBot.

---

## In your chat windows

With **Also show each mod message as a private line in my chat windows** on (under Options), each mod message also shows as a "Mod Chat" card in your own chat windows, so you see it without leaving chat.

- Only you see the card. The chat overlay in OBS never draws it.
- Click a card to answer it. Your answer goes to Discord as a reply to that message, and shows under the card.
- Each chat window can hide these cards or change their color by itself: the chat window's settings, **Events** tab, **Mod chat** row.

See [Chat](chat.md) for the chat windows.

---

## What a message shows

Messages read the way Discord shows them:

- Tags read by name: a person, a role or a channel, in place of a string of numbers.
- Pictures your mods paste show in the card and on the page. Click one to open it full size.
- GIFs play in place. A link Discord makes a preview for shows the preview.
- Your server's own emotes are drawn as pictures.
- Up to four pictures or clips are shown per message. Any other kind of file is noted as "A file, see Discord".

---

## Switching it off and removing the bot

- The switch at the top right of the page turns mod chat off and on.
- **Forget the token** removes the saved token from LuckyBot and switches mod chat off. To stop the bot for good, also delete the application on Discord's developer site or remove the bot from your server.

---

## If something goes wrong

The page says what is wrong in a notice at the top.

| What the page says | What to do |
|---|---|
| That does not look like a bot token | You pasted something else. The token is on the Bot page of your Discord application, under Token. Press Reset Token there and copy the new one. |
| Discord did not accept the bot token | The token is old or was copied in part. Press **Reset Token** on the application's Bot page, copy the new token and save it in LuckyBot. |
| The bot is not allowed to read messages yet, or Message Content Intent is still off | On the application's Bot page, switch on **Message Content Intent** and save. Then press **Check again**. |
| The bot cannot see that channel | Add the bot to the channel (step 3 above) and make sure it may view the channel, read its history and send messages. |
| Discord would not post that | The bot needs permission to send messages in the channel. |
| Discord cannot be reached right now | Nothing to do. LuckyBot keeps trying. |

A refused token or a missing Message Content Intent is not tried again by itself: fix it, and the page picks it up.

Mod chat works while LuckyBot is open. Messages your mods write while it is closed stay in Discord, and the page loads the channel's recent messages the next time it connects.
