# Alerts and Variants

---

## Alerts

An alert is a canvas animation that plays when a specific event fires. Each overlay can have multiple alerts.

![Alert list for an overlay](images/alerts-list.png)
<!-- shot: alerts-list.png | /overlays/<id> | the Stream Alerts starter; a sound and a chat message added to New Follow, a chat message to Bits, and the Bits row opened to show its variant -->

Clicking an overlay card opens this page: a preview of every alert's layers on the left, and the alert list on the right. Static overlays list canvases here instead, and widget overlays list widget canvases. The header has **Add to OBS** (see [Overlays](overlays.md#add-to-obs)), **Copy Overlay URL**, and a **Tour** button that walks through the page and ends on adding the overlay to OBS.

Each alert row reads like the rest of the app. **When** lists the events that set it off. **Do** says what it does: how long it shows (or "Show until the sound ends"), the sound it plays, "Read aloud" when text-to-speech is on, and the chat message it posts. The play button at the end of the row tests it. See [Testing](#testing).

### Creating an alert

Click **+ New**. The New alert window asks what sets the alert off, what it shows, its sound, and how it moves, with a preview beside the questions. [Overlays](overlays.md#an-alert) goes through each step. **Create and open the editor** takes you on to the alert editor.

To build one from nothing, click **Start from blank instead** in that window, type a name, and press Enter. The alert editor opens.

The strip across the top of the editor sums up the alert as **When**, **Only if**, and **Do**: its events, any event conditions (or, for a variant, its condition), and what it shows, plays, reads aloud, and posts, plus how it joins the queue and which alert it chains to. Click a chip to open the setting that changes it.

![The alert editor with the When, Only if and Do strip](images/alert-editor-strip.png)
<!-- shot: alert-editor-strip.png | /overlays/<id>/alerts/<alertId> | the Bits alert of the Stream Alerts starter with an event condition (bits >= 100) and a chat message set through the API; Alert tab, Chat message open -->

The alert's own settings are on the **Alert** tab, the last of the five tabs on the editor's right panel. The other four (Content, Layout, Animation, Effects) are about the layer you have selected. See [Visual Editor](visual-editor.md). The Alert tab has four tabs of its own:

- **Events**: which events trigger the alert, plus filters and queue behavior.
- **Duration**: how long the alert holds on screen, in milliseconds. 0 holds it until the alert's sound finishes. With variants, **Apply to all variations** copies this duration to every variant. This tab also has **Stay on screen until the next alert**. See [An alert that stays on screen](#an-alert-that-stays-on-screen).
- **Chat message**: an optional line posted to chat when the alert fires, with `{{username}}` and other variables. It posts once per alert, even when several copies of the overlay are open. A variant's message replaces the alert's when that variant plays.
- **TTS**: optional text-to-speech for this alert. See [Text-to-speech](#text-to-speech).

A variant has the Duration, Chat message, and TTS tabs. Its events come from its alert.

Then build the alert on the canvas. See [Visual Editor](visual-editor.md). The editor's **Tour** button walks through it.

### Choosing events

Click **Choose events** in the Events tab to open the event picker. It has three tabs: **Native** (events LuckyBot gets itself from your Twitch login, plus Streamlabs, StreamElements, TikTok, and TreatStream when connected), **Streamer.bot**, and **Cloud** (locked until LuckyBot Cloud is connected). An alert can respond to any number of event types.

YouTube Gifts bought with Jewels arrive through Streamer.bot as **YouTube > JewelsGifted**, with the gift's name, image, and Jewel count as variables.

The follower, subscriber, and Bits goals you run on Twitch have events too: **GoalBegin**, **GoalProgress**, **GoalEnd**, and **GoalReached**, which fires once at the moment a goal hits its target. They need a Twitch sign-in made after this was added. See [Goals and Charity](goals-and-charity.md).

Extra filters appear for certain events:

- **Command filter**: for chat command events, only fire for a specific command.
- **Channel point rewards**: for channel point events, **Choose rewards** limits the alert to the rewards you pick. With nothing picked it fires for every reward.
- **Only fire when**: a condition that gates the whole alert, using the same kind of conditions as variants. For example, a Bits alert that only fires at 100 bits or more. Click **+ Add condition** to add a row. A **Variables** list under the conditions shows what the event carries, with values from the last real event beside them. Click one to use it in the selected row.

### Sub upgrades

When a viewer continues a gifted sub, upgrades from Prime to a paid sub, or pays a gift forward, Twitch sends its own event type for it. If the overlay has an alert for that exact type, that alert plays. If it does not:

- **GiftPaidUpgrade** and **PrimePaidUpgrade** play your **Sub** alert (or your **ReSub** alert if there is no Sub alert).
- **PayItForward** plays nothing by itself. When a viewer pays a gift forward, Twitch sends a notice and the gift as two events. The gift plays your gift sub alert as any gift does. The notice plays only an alert made for **PayItForward**, so the moment is not alerted twice.

The event data carries `isPaidUpgrade` and `upgradeType`, so a variant condition can tell an upgrade from a plain sub.

### Queue behavior

When the overlay is assigned to a blocking queue, each alert picks how it joins:

- **Queue**: waits its turn.
- **Skip Queue**: plays immediately alongside whatever else is playing.
- **Skip if Busy**: plays only if nothing else is playing, otherwise it is dropped.
- **Replace Same**: replaces a queued alert of the same type instead of stacking up.

### Chaining

**Chain to Alert** plays another alert automatically when this one finishes. Use it for multi-part sequences. A chain stops when it comes back to an alert it already played, or after five alerts.

### Enabling, chance, renaming, deleting

- Each alert has an enable toggle in the list. Disabled alerts never play.
- Each alert has a chance percentage. When multiple alerts are bound to the same event, LuckyBot picks one based on these weights. An alert with a variant that matches the event goes first. See [When two alerts hear the same event](#when-two-alerts-hear-the-same-event).
- Rename with the pencil icon, or right-click an alert row for rename, add variant, and delete options.
- Deleting an alert or a variant opens a pop-up that names it and asks "Are you sure you want to delete it?". An alert's variants go with it. After you confirm, **Undo** in the notification brings it back for a few seconds.

### An alert that stays on screen

On the **Duration** tab, tick **Stay on screen until the next alert**. When the alert's time is up it is not hidden. It stays where it is, and the next alert on that overlay takes its place. This suits a picture that changes with each redemption: variants follow their alert, so each new redemption swaps the picture that is showing.

- **Hide by itself after**: under the checkbox, set a number and pick sec, min, or hr. If no new alert plays in that time, the alert that stayed hides. A new alert starts the count again. Leave it empty to stay until the next alert, however long that is.
- Sounds and text-to-speech still end as usual, and the queue keeps moving.
- **Skip** takes down an alert that stayed, when nothing else is playing. Reloading the overlay in OBS clears it too.
- If an overlay has several alerts, tick the box on each one that should stay. An alert without it replaces what is showing and then hides as normal.
- The editor's Test preview still hides the alert when its time is up. The overlay in OBS is what keeps it.

---

## Variants

Variants play a different version of an alert based on conditions: a special animation for Tier 3 subs, a bigger alert for raids over 100 viewers, and so on.

Each variant has its own canvas layout, duration, and condition rules. The parent alert is the default when no variant matches, unless you turn on [Only play when a variant matches](#match-mode).

### Creating a variant

Right-click an alert row and choose **+ New Variant**. The same menu can start a variant from a copy of the alert's own layers. Use **Duplicate & Edit** on an existing variant to copy its canvas and conditions.

### Variant conditions

Click **Variant Setup** in the top bar of the variant editor, or click the condition chip in the strip under the top bar.

- **Simple view**: one condition per row, all joined with AND. Quick-condition chips cover common cases like sub tiers.
- **Advanced view**: condition groups with AND and OR logic, nestable, with a Wrap Selected action for grouping existing rules.

A condition has a field name, an operator, and a value. The operators are `==`, `!=`, `>`, `>=`, `<`, `<=`, and three for text: **contains**, **starts with**, and **ends with**. The text ones are for what a viewer types, such as the message sent with a channel point reward: "starts with Luigi" catches "Luigi Touring".

Text is matched the way people type it. Capital letters, spaces at either end, and doubled spaces do not count, so "mario  touring " matches "Mario Touring". Tick the **Aa** box on a row if capitals should match exactly.

The **Variables** panel lists every value the event can carry, with values from a real event beside them when one has come in. Click a variable to use it in the selected row. The [Activity Feed](activity-feed.md) shows the full payload of any real event.

A variant with no conditions matches every event of the parent type.

### A variant for chosen rewards

On an alert that plays on channel point redemptions, Variant Setup has a **Channel point rewards** section with **Choose rewards**. With rewards chosen, the variant plays only for those. It needs no condition: the reward is enough. With nothing chosen, the variant plays for any reward the alert plays for.

### Your own numbers in a condition

A condition can also compare numbers LuckyBot keeps, not only what the event carries. They are at the end of the field list, named with `lb.` in front:

- `lb.counter_<name>`: a chatbot counter. A counter named Deaths is `lb.counter_deaths`.
- `lb.points`: the balance, in your main currency, of the viewer who set the event off. A viewer the bot has never paid has 0.
- `lb.points_<short name>`: the same viewer's balance in an extra currency.
- Every stats, goal, and charity value a widget can show, under its own name, such as `lb.dataTotalFollowers` or `lb.charityRaised`.

The same names work in an alert's text, for example `{{lb.points}}`.

When an alert reads one of these numbers, LuckyBot waits for the chat bot to finish with the same event before it picks the variant, so a command that adds a point on the redemption is counted. The alert starts a fraction of a second later because of that.

**A punch card.** One picture per punch, changing each time a viewer redeems a reward:

1. On the Chatbot page, add an extra currency, for example Punches.
2. Make a command set to **Events only** on the reward's redemption, with a **Give currency** step that gives 1 of that currency. See [Commands](commands.md).
3. Make an alert on the same redemption, with one variant per picture. Give the first variant the condition `lb.points_punches` `==` 1, the second 2, and so on.
4. Tick [Stay on screen until the next alert](#an-alert-that-stays-on-screen) if the card should stay up between redemptions.

**Also fire this variant on**, at the bottom of Variant Setup, reuses the variant's canvas for other events, each with its own optional condition. For example, one "big supporter" canvas for Bits 500 or more, a tip of 5 or more, or a gift sub.

### Match mode

When an alert has variants, the **Matching** dropdown on the alert row picks how ties are resolved:

- **Priority (top-most)**: the first matching variant in list order wins. Drag variants to reorder.
- **Random among matches**: picks randomly from all matching variants.

Next to it, **Only play when a variant matches** decides what happens when none does. It is off by default, so the alert's own design plays. Turn it on if you would rather nothing show.

Variants also have their own chance percentage, and can be enabled or disabled individually from their right-click menu.

### When two alerts hear the same event

When several alerts in one overlay are set to the same event, the alerts that have a variant matching the event go first, and the chance pick happens only among those. So if you have a general channel points alert and a second alert with a variant for one reward, that reward always plays the second alert. When no alert has a matching variant, it is the chance pick among all of them. An alert with **Only play when a variant matches** turned on stays out of an event none of its variants matches.

---

## Testing

### From the alert list

Every alert and variant of a basic overlay has a play button at the end of its row. It plays exactly that one, in the preview on the page and in OBS.

![Testing the raid alert from the list](images/alerts-test.png)
<!-- shot: alerts-test.png | /overlays/<id> | the alerts-list.png setup with the overlay open in a second tab; the play button on Raid pressed -->

- The example values fit what you test: a variant for 20 or more gift subs is shown with 20.
- An alert set to **Only play when a variant matches** plays its first variant that is switched on.
- The sound plays in LuckyBot and in OBS. Text-to-speech is heard from OBS only.

A message says where it played. "Played here only" comes with the reason:

- **The overlay is not open in OBS.** Use **Add to OBS**, or switch to a scene that has it.
- **The alert or variant is switched off.** You can still see it here.
- **The queue is paused.**
- **The page in OBS had not loaded.** LuckyBot has just reloaded it, so press the button again.

### From the editor

The editor's **Test** button plays the alert with sample data in the preview. Its arrow menu offers:

- **Test as**: on an alert that plays on several events (Sub, ReSub, Gift Sub), which of them the test plays as. The preview, the overlay in OBS, and the commands all use the event you pick.
- **Test with custom data**, where you edit the event payload first.
- **Also fire on live overlays**, which sends the test to every connected browser source including OBS. LuckyBot then says whether the test reached an open page of the overlay, or that the overlay is not open in OBS.
- **Also run commands for this event**, which also runs every chatbot command set to run on the same event, such as a confetti command on new subs. Chat messages from those commands are sent for real. Points and counters are not changed.

While a queue is paused, this Test asks you to unpause it first.

### With real events

A real event that arrives while the editor is open plays in the editor only when it would play what you have open. With a variant open, an event that matches a different variant does not play there.

To see how a real event plays, **Replay** it from the [Activity Feed](activity-feed.md). A replay goes through event matching and queues exactly like the original.

---

## How alerts play in OBS

A few things happen behind the scenes so the first alert of a stream plays like the tenth:

- When the overlay loads, it fetches every alert sound and video (variants and random media pools included) and refreshes them every 20 minutes.
- An alert waits for its media to be ready before its animation and hold time start. The wait is short and **Skip** in the queue cancels it.
- If a sound or video stops getting data partway through, it asks for the rest from where it stopped.
- A sound still playing when its alert's visuals end finishes off screen (up to 30 seconds) without holding up the next alert.
- Text-to-speech is read after the alert, and the next alert waits until the reading is done. See [Text-to-speech](#text-to-speech).
- An alert that arrives while its overlay's page is not connected, for example while the browser source reloads, is kept for 30 seconds and plays when the page is back. The queue moves on in the meantime.
- Saving an alert while one is playing does not cut it off. The page reloads when the alert is over.
- The same overlay open in two sources plays each alert once per source and moves through the queue one alert at a time.
- One broken layer does not stop the rest of the alert.

After updating LuckyBot, refresh your alert browser sources in OBS so they load the latest version.

---

## The Deck

**Popout Deck** in the alert list header (desktop app) opens a small always-on-top window with one button per alert. Click a button to fire that alert with the last real event's data for its type, for example to replay a follow alert on demand. Alerts with variants open a folder view with the base alert and each variant.

![The Deck](images/deck.png)

The bar at the top pauses, skips, or clears the overlay's queue. Right-click an alert for **Replay (Edit)**, which opens the custom-data test, or to enable and disable it. Right-click empty space to set the window's transparency. The window remembers its position per overlay.

---

## Text-to-speech

Each alert and variant configures TTS independently, in the **TTS** tab of Alert Settings:

- Enable TTS for this alert.
- **Message**: a template with insertable `{{variable}}` chips (for example `{{user}} just followed!`).
- **Volume** (0 to 100).
- **Timing**: **After the alert ends (default)** reads the message once the alert has left the screen and its own sound has finished, so the speech never gives the alert away. **During the alert, after a set delay** reads it a set time after the alert appears, over whatever is playing. Either way you can add a delay in milliseconds, and the next alert waits until the reading is done. **Skip** ends it early.
- **Minimum amount**: only read aloud when the amount (bits, tip, raid viewers, gifted subs) is at least this. It applies to the alert and all its variants unless a variant overrides it. 0 reads every one; the alert itself still shows either way.
- **Voice override**, if you want a different voice than the default.

The provider and default voice are configured in **Settings > Audio**. See [Settings](settings.md). The choices are ElevenLabs, Amazon Polly, TTS.Monster, and **Built-in voices (free, on this PC)**. The built-in voices need no account and cost nothing: the speech is made on your own PC. Download them once in Settings > Audio, then keep the LuckyBot window open while you stream, because alerts can only speak with these voices while it is open.
