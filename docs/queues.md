# Alert Queues

Alert queues control how alerts are played back. Without a queue, each overlay plays its alerts the moment their event comes in, so alerts from different overlays can land on top of each other. Queues let you manage the timing.

![Alert Queues page](images/alert-queues.png)
<!-- shot: alert-queues.png | /queues | three queues (Main, Sound Effects set to All at once, Channel Points) with nine overlays spread over them -->

---

## Queue types

**One at a time** (blocking): each alert waits for the one before it to finish. Use this when alerts should play cleanly in sequence.

**All at once** (non-blocking): alerts play the moment they arrive, whatever else is playing. Use this for sound effects or anything that does not need to wait.

---

## Creating a queue

Go to **Alert Queues** in the sidebar and click **+ New Queue**. Give it a name and click **Create**. New queues start as **One at a time**; click **All at once** on the card to switch.

---

## Assigning overlays to a queue

Queues are assigned per overlay. On the Overlays page, each basic or advanced overlay card has a queue dropdown. Widget, static, reactive, and avatar overlays have no picker on their card. The Alert Queues page still lists them under the first queue.

If an overlay has no queue assigned, it plays its own alerts one at a time on its page, without waiting for any other overlay. Choose **No queue** in the dropdown to take an overlay out of its queue.

Imported overlays join your default queue, so Pause, Skip, and Clear work on them from the start.

---

## Per-alert queue behavior

Within a blocking queue, each alert chooses how it joins in its Alert Settings: **Queue** (wait in line), **Skip Queue** (play immediately), **Skip if Busy** (play only when idle), or **Replace Same** (replace a queued alert of the same type). See [Alerts and Variants](alerts-and-variants.md).

---

## What a queue waits for

- **Text-to-speech.** An alert's speech is read after the alert, and the alert keeps its place in the queue until the reading is done. A long message gets its full time before the next alert starts. **Skip** stops the speech too. See [Text-to-speech](alerts-and-variants.md#text-to-speech).
- **A page that is not connected.** If an alert comes up while its overlay's page is not open, for example while the browser source reloads, the alert is kept for 30 seconds and the queue moves on. It plays when the page is back.
- **A paused queue holds every alert.** Whatever sent the alert, it waits on LuckyBot's side until you unpause. This is true for both kinds of queue.
- **An alert that stays on screen** gives its place back when its time is up, so the queue keeps moving while it is still showing. See [An alert that stays on screen](alerts-and-variants.md#an-alert-that-stays-on-screen).
- The same overlay open in two sources does not move the queue on twice.

---

## Queue card controls

Each queue card shows the name, how its alerts play, and the assigned overlays.

- **One at a time / All at once**: click either to switch how the queue plays alerts.
- **Rename**: click **Rename** and type the new name.
- **Delete**: click **Delete**, then **Delete** again in the pop-up that names the queue. Overlays using the deleted queue fall back to no queue.

---

## Controlling playback

Pause, skip, clear, and mute controls live on the **Activity Feed** page: global controls that apply to every queue, and per-queue controls in the expandable Alert Queues panel. See [Activity Feed](activity-feed.md). The [Deck](alerts-and-variants.md#the-deck) offers the same pause, skip, and clear for one overlay's queue in a small always-on-top window.
