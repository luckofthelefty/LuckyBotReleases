# Goals and Charity

LuckyBot has ready-made goal bars for followers, subscribers and bits, a kit of overlays for a Twitch charity campaign, and it can follow the goals you set up on Twitch itself. All of it comes from your Twitch login, with no Streamer.bot setup.

Everything here is made from the New Overlay browser on the Overlays page: goal bars are on the **Widget** tab and the charity overlays are on the **Charity** tab.

---

## Goal widgets

The **Widget** tab of the New Overlay browser has ready-made, fully styled goals:

- **Follower Goal**: total followers toward a target
- **Sub Tracker (Current Total)**: active subscriber count toward a goal
- **Daily Sub Goal**: subs this stream, resets when you go live
- **Bits Tracker (Monthly Total)** and **Daily Bits Goal**
- **Goal Stack (Subs + Bits)**: three stacked goal lines in one overlay
- **Twitch Goal**: the goal you set up on Twitch (see [Twitch's own goals](#twitchs-own-goals) below)

Pick one, name it, copy its address into OBS as a browser source, and it works. Open it in the editor to restyle anything, or build your own goal from any metric and period with **Advanced widget setup**. Targets and current counts can be edited on the Stats page. See [Widgets](widgets.md) for the full picture.

For a goal that also adds time or points to a subathon, see [Thons](thons.md).

---

## The Charity kit

The **Charity** tab of the New Overlay browser is for a campaign you run with Twitch's own Charity tool. It has three ready-made overlays. They read your campaign from Twitch, so there is nothing to connect, and they move the moment a donation is made.

![The Charity tab of the New Overlay browser](images/overlays-template-charity.png)
<!-- shot: overlays-template-charity.png | /overlays | + New Overlay clicked, Charity tab -->

### Charity Alerts

An alert overlay with the donation alert already made. It plays when someone donates to your campaign, and comes with two example tiers, one for $25 or more and one for $100 or more. Add your own sounds and images, and change or remove the tiers.

In the alert's text, `{{amountText}}` is the amount with its currency sign, such as $12.50.

See [Alerts and Variants](alerts-and-variants.md) for how tiers work.

### Charity Bar

A widget overlay in four pieces:

- **Header bar**: raised, progress, goal, the charity and the last donation
- **Donation ticker**: a scrolling line of donations
- **Top donation**
- **Recent donations**

Each piece is its own canvas of ordinary layers, so you can switch it off, move it or restyle it in the editor.

![The Charity Bar header in the editor, with sample values](images/charity-bar-editor.png)
<!-- shot: charity-bar-editor.png | /overlays/<Charity Bar overlay>/alerts/<Header bar canvas> | a Charity Bar made from the picker with no campaign running (sample values), its Header bar canvas opened and the progress bar layer selected -->

### Charity Goal

One goal bar, like the sub and bits trackers: the charity, raised of goal and the percent, over one progress bar.

### With no campaign running

In OBS the charity overlays show zeros until a campaign is running. In the editor they show sample values, so there is something to style.

### The charity variables

The same numbers are available to any widget text. They are under **Charity** in the variable picker:

| Variable | What it is |
|---|---|
| `{{charityName}}` | The charity's name |
| `{{charityRaised}}` | Raised so far |
| `{{charityGoal}}` | The campaign's goal |
| `{{charityPercent}}` | Percent of the goal (can pass 100) |
| `{{charityRemaining}}` | Still to raise |
| `{{charityDonationCount}}` | Number of donations |
| `{{charityLastDonor}}`, `{{charityLastAmount}}`, `{{charityLastDonation}}` | The last donation: who, how much, or both on one line |
| `{{charityTopDonor}}`, `{{charityTopAmount}}`, `{{charityTopDonation}}` | The top donor: who, their total, or both on one line |
| `{{charityLargestDonor}}`, `{{charityLargestAmount}}`, `{{charityLargestDonation}}` | The largest single donation |
| `{{charityRecent}}` | Recent donations on one line |
| `{{charityActive}}` | Whether a campaign is running (true or false) |

A progress bar layer can be pointed at the campaign from its counter list, and fills as the campaign nears its goal.

### Top donation means the most given in all

The top donation goes to the donor who has given the most with all their donations added up. One viewer's single $200 does not stay on top of another who has given more than that across several smaller donations. On equal totals, the donor who got there first stays on top.

The largest single donation is still there if you want it on its own line, as the three `charityLargest` variables.

### Elsewhere

- The charity values can be used in an alert variant's condition (as `lb.charityRaised` and the rest) and in chat bot commands (as `$(stat:charityRaised)` and the rest). See [Alerts and Variants](alerts-and-variants.md) and [Commands](commands.md).
- An earlier Charity Goal was an HTML overlay. Overlays made from it keep working. To get the new one, make it from the Charity tab.
- The kit was tested with made-up donations. If something looks wrong during a live campaign, use Report a bug or idea in the sidebar.

---

## Twitch's own goals

The follower, subscriber and Bits goals you set up under Goals in your Twitch Creator Dashboard can be used in LuckyBot. The numbers come from Twitch, so there is no target to set in LuckyBot, and a bar moves the moment the goal does.

### Sign in to Twitch again first

Goals need a Twitch permission that older sign-ins do not have. If you signed in to LuckyBot before goals were added (version 0.6.418), sign out of Twitch and back in under Settings. Until then the goal values stay empty and the goal events do not fire. No restart is needed after signing in.

### A goal bar in one click

New Overlay, **Widget** tab, **Twitch Goal**: the goal's description, how far along it is and a progress bar. It follows whichever goal you are running.

![The Twitch Goal widget in the editor, with sample values](images/twitch-goal-widget.png)
<!-- shot: twitch-goal-widget.png | /overlays/<Twitch Goal overlay>/alerts/<canvas> | a Twitch Goal widget made from the picker with no goal running (sample values), the progress bar layer selected -->

### Variables for any text or bar

The variable picker has a **Twitch goals** group. Twitch lets a channel run several goals at once, so there is one set of variables per kind, plus one for whichever goal was started first:

| Starts with | Which goal |
|---|---|
| `twitchGoal` | The first goal running, of any kind. Use this if you only ever run one. |
| `twitchFollowerGoal` | The follower goal |
| `twitchSubGoal` | The subscriber goal |
| `twitchBitsGoal` | The Bits goal |

Each set has the same endings. For the follower goal:

| Variable | What it is |
|---|---|
| `{{twitchFollowerGoal}}` | The count so far |
| `{{twitchFollowerGoalTarget}}` | The goal |
| `{{twitchFollowerGoalPercent}}` | Percent of the goal (can pass 100) |
| `{{twitchFollowerGoalRemaining}}` | Still to go |
| `{{twitchFollowerGoalName}}` | The goal's description on Twitch |
| `{{twitchFollowerGoalType}}` | What it counts |
| `{{twitchFollowerGoalActive}}` | Whether one is running (true or false) |

A progress bar layer's counter list offers each goal, so a bar can be bound to any of them. In the editor, a kind of goal that is not running shows sample values.

### Goal events for alerts and commands

Four events can play an alert or run a chat bot command:

- **Goal Begin**: a goal started.
- **Goal Progress**: the count moved.
- **Goal End**: a goal ended. It says whether the goal was reached.
- **Goal Reached**: fires once per goal, at the moment it hits its target. If a goal ends as reached and that was not announced yet, it fires then.

Goal Reached carries the goal's description, what it counts, the count and the target, for use in the alert's text or the command's message.

With LuckyBot's own Twitch connection running, these events come from LuckyBot, and Streamer.bot's copies of them are dropped so nothing plays twice.

### In commands and conditions

The same numbers are in the chat bot as `$(stat:twitchGoal)` and the rest, and in alert variant conditions as `lb.twitchGoal` and the rest.

---

## The Plus Program goal is an estimate

Twitch shows the Plus Program goal on your channel page, but it does not give that number to apps. So LuckyBot works out an estimate from your subscriber list: each sub that was not a gift counts 1, 2 or 6 points by tier.

It is offered as two goals to bind a bar or a text to, in the same Twitch goals group:

- **Plus Level 1 (estimate)**, `twitchPlusL1`, with a target of 100 points
- **Plus Level 2 (estimate)**, `twitchPlusL2`, with a target of 300 points

It will not always match Twitch's own number, for two reasons:

- **It counts Prime subs.** Twitch leaves Prime subs out of Plus points, but the subscriber list does not mark which subs are Prime, so the estimate runs high by those.
- **It counts every sub active now.** Twitch's number starts each month at 0 and climbs as subs renew, so early in the month the estimate is ahead of it.

The estimate is refreshed every 15 minutes or so. Treat it as a guide and check Twitch for the real number.
