# Ad Manager

LuckyBot can run your ad breaks for you. You say how many minutes of ads an hour you want, and LuckyBot starts each break at its time, the same as typing /commercial. It waits for a good moment first, so a break does not land on a hype train or a raid, and it can tell chat before a break starts.

The **Ad Manager** page is in the sidebar under Live. It is off until you switch it on with the switch at the top right of the page.

![Ad Manager while live](images/ad-manager.png)
<!-- shot: ad-manager.png | /ad-manager | switched on with 1.5 min every 30 min and two profiles saved; the status in the answer to GET /api/ad-manager replaced with a made-up live stream (1 h 47 min in, three breaks run, the next in about 3 minutes) -->

---

## What it is and what it is not

- It is LuckyBot's own ad schedule. It cannot read or change the settings of Ads Manager in your Twitch dashboard.
- **Switch off Ads Manager on Twitch first**, or both run ads and your viewers get more than you set. The top of the page has a link to it. During a stream, if Twitch has a break of its own planned, the page says so.
- LuckyBot has to be open for the breaks to run. It does not need the chat bot.
- Twitch only lets the streamer start ads, and only on an affiliate or partner channel that is live.

---

## Switching it on

1. Switch off Ads Manager in your Twitch dashboard (the link is at the top of the page).
2. On the **Schedule** tab, choose how breaks are timed (see below).
3. Flip the switch at the top right. It reads **Running your ads** when it is on.

Every change on the page saves itself a moment after you make it. There is no Save button.

When you go live, LuckyBot first asks Twitch when your last break was, so a restart in the middle of a stream does not run a break at once. It can take a minute or two to notice a stream that just started.

---

## The schedule

The **Schedule** tab has two ways to time breaks.

### A set amount

- **Minutes of ads per hour**: a slider from 1 minute to 22 minutes 30 seconds, the same range as Twitch's own Ads Manager. 3 minutes is marked Recommended, because Twitch turns pre-rolls off for a channel that runs 3 minutes of ads an hour or more.
- Under the slider are the ways to split that amount, for example "1.5 min every 30 min". Pick one.
- **Custom** takes any break length (30 sec to 3 min) with any gap from 8 minutes up. Twitch makes a channel wait 8 minutes between breaks, so that is the shortest gap.
- **Pre-roll ads for incoming viewers** shows whether your amount keeps pre-rolls off or leaves them on for part of each hour.
- **Run a break sooner when pre-rolls are about to come back**: with a smaller amount, this adds a break each time your pre-roll free time is about to run out. That means more breaks than the calendar shows.

A break is counted from the start of the last break, whoever started it. A break you run yourself moves the next one along.

### Only enough to keep pre-rolls off

Pick a break length. A break of that length runs just before your pre-roll free time runs out, and no more often than that.

### First break

**First break no sooner than** a number of minutes into the stream keeps the start of a stream free of ads.

---

## Don't interrupt

A break that is due can wait while something better is going on. On the **Don't interrupt** tab, pick what it waits for:

- **Hype train**
- **Raid just came in**
- **Poll open**
- **Prediction open**
- **Gift subs or a big cheer**
- **Thon in its last 5 minutes**

Then set the limits:

- **Wait at most** a number of minutes, then the break runs anyway.
- After a hype train, poll or prediction ends, wait a number of seconds more.
- With gift subs or a big cheer picked: how many gift subs at once, and how many bits in a cheer, count.
- With raids picked: how many minutes a raid keeps a break away.

While a break is waiting, the page says what it is waiting for and the latest it will run.

---

## OBS scenes

The **OBS scenes** tab ties breaks to your scenes. OBS has to be connected on the OBS page and open.

- **Start a break when OBS switches to** a scene you name, such as a be right back scene. The break starts within ten seconds of the switch, with no warning in chat, unless a break ran in the last 8 minutes.
- **Never start a break while OBS is on** a scene you name. A break that is due waits until you leave the scene, for as long as the limit under Don't interrupt allows.

Type each scene's name as OBS shows it, with commas between scenes.

---

## Telling chat

On the **Chat** tab:

- **Tell chat** a number of seconds before a break, with a line you write. It can be sent as an announcement.
- **Tell chat when a break LuckyBot started is over**, with its own line.

In either line, `$(in)` is the time until the break and `$(length)` is how long it lasts.

If something comes up after chat was warned and the break has to wait, the warning is taken back.

---

## Run, Skip and Snooze

The left side of the page shows what is happening: the count to the next break, your pre-roll free time, and three buttons.

- **Run an ad now** starts a break right away. It works with the Ad Manager switched off too.
- **Skip the next one** drops the next break.
- **Snooze 5 min** puts the next break off by five minutes. Press again for five more.

When Twitch's own Ads Manager has a break planned, the page says when, and **Snooze it 5 minutes** uses one of the snoozes Twitch gives you.

The **History** tab lists the breaks LuckyBot ran, waited for or skipped, and why. The list is kept until the app is closed.

---

## The calendar

Under the buttons is a calendar of the stream, an hour to a row, with each break a block at its minute. While you are live it shows the breaks that ran, the next one, the planned ones and where the stream is now. While you are offline it shows how a stream would go with the schedule on screen.

With "Only enough to keep pre-rolls off", breaks are placed as the stream goes, so the calendar fills in once you are live.

---

## Profiles

A profile is a different set of ad settings for a kind of stream. Profiles are the tabs across the top of the page: **Default**, one for each profile, and **New profile**. Click a tab to see and change that profile's settings.

![A profile's Used when tab](images/ad-manager-profile.png)
<!-- shot: ad-manager-profile.png | /ad-manager | the same made-up live stream, the "Charity stream" profile's tab (No ads, title contains charity or fundraiser) on its Used when tab -->

- A new profile starts as a copy of Default. It has its own schedule, first break delay, what a break waits for, OBS scenes and chat lines. The main switch is shared.
- The **Used when** tab says which streams the profile is for: the category contains a word, the title contains a word, there are fewer than a number of viewers, or the stream has been live for more than a number of minutes. Commas separate words, and any one of them is enough. Everything you fill in has to fit. A box left empty is not asked.
- **Use this profile when it fits** switches a profile off without deleting it.
- A profile's Schedule tab has a third choice, **No ads**, for a charity stream or a sponsored one. LuckyBot starts no breaks while that profile is in use. Run an ad now still works.
- When more than one profile fits, the one furthest left is used. **Move left** and **Move right** change the order. When none fits, Default is used.
- While you are live, the tab in use is marked **In use**. Offline no tab is marked, because the category is only read from a live stream.

---

## The Home tile

Home has an **Ad Manager** tile: the count to the next break, the pre-roll time, **Skip the next one**, **Run an ad now** and the calendar. It is not on Home until you add it: **Edit Home**, then **Add a tile**.

---

## If it asks you to sign in to Twitch

Starting an ad needs a Twitch permission that older sign-ins do not have. When Twitch refuses, the page shows a notice asking you to sign in again, with a button to Settings. Sign out of Twitch and back in there. LuckyBot notices the new sign-in within a few seconds and carries on by itself.

If Twitch refuses a break for another reason, the page says what Twitch answered and LuckyBot tries again in a couple of minutes.
