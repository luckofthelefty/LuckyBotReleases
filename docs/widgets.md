# Widgets

A widget is an always-on overlay that shows live numbers: goals, counters, totals, and labels. Widgets update in realtime with no other software, straight from your Twitch login.

![Widget templates](images/overlays-template-widgets.png)
<!-- shot: overlays-template-widgets.png | /overlays | three overlays made through the API, + New Overlay clicked, Widget tab -->

---

## Ready-made widgets

The fastest start is the **Widget** tab in the New Overlay browser. **Set up a goal or a counter step by step** at the top asks what to count, the target, and how it should look. See [Overlays](overlays.md#a-goal-or-a-counter). Below it are prebuilt, fully styled widgets:

- **Twitch Goal**: a bar that follows whichever follower, subscriber, or Bits goal you are running on Twitch. See [Twitch goals and charity](#twitch-goals-and-charity).
- **Follower Goal**: total followers toward a target.
- **Sub Tracker (Current Total)**: active subscriber count toward a goal.
- **Daily Sub Goal**: subs this stream, resets when you go live.
- **Bits Tracker (Monthly Total)** and **Daily Bits Goal**.
- **Simple Tracker**: one number, one label.
- **Goal Stack (Subs + Bits)**: three stacked goal lines in one overlay.

Pick one, name it, click **Add to OBS**, and it works. Open it in the editor to restyle anything.

---

## Showing any number

You do not need any setup to put a live number on screen. Add a text layer, click **Insert a variable** in its properties, and pick from the tabs:

- **Session**: counts for the current stream (followers, subs, gifted subs, resubs, cheers, raids, raiders, tips).
- **Totals**: all-time totals.
- **Aggregates**: weekly, monthly, and rolling 30-day counts.
- **Labels**: latest and recent contributors (latest follower, latest sub, and so on).
- **Goals**: goal targets and progress from the Stats page.
- **Leaderboards**: top cheerers, tippers, and gifters.
- **Chatbot Counters**: every counter from the [chatbot](chat-bot.md), like `{{counter_deaths}}`.

The picker also has a **Charity** group and a **Twitch goals** group. See [Twitch goals and charity](#twitch-goals-and-charity).

Faster still: **+ Add > Label** opens a searchable list of every live label and drops a styled text box already bound to the one you click. Check **Marquee** for lists that should scroll, like recent followers or top gifters.

The variable updates on the overlay the moment the underlying number changes. All of these numbers can be viewed and adjusted on the Stats page (see [Stream Tools](stream-tools.md#stats)).

---

## Goals and progress bars

To track a count toward a target with a progress bar, open **More > Advanced widget setup** in the editor's top bar and add a goal. Each goal reads as a sentence:

> Track [Subscribers] [this stream] toward a goal of [50]

- **Metrics**: Followers, Subscribers, Bits, Raids, Raiders.
- **Periods**: This stream, Weekly, Monthly, Every 30 days, All-time.
- The goal's variable name is generated automatically (for example `streamSubs`), with `{{streamSubs}}`, `{{streamSubsTarget}}`, and `{{streamSubsPct}}` tokens. A Rename button is there if you want your own name.
- **+ Add label & bar to canvas** drops a ready-made styled label and a bound progress bar in one click. A goal with no target offers **+ Add label to canvas** instead.

![Advanced widget setup with one goal](images/widget-advanced-setup.png)
<!-- shot: widget-advanced-setup.png | /overlays/<widget overlay>/alerts/<canvas> | a Follower Goal widget made from the picker, More > Advanced widget setup clicked; clipped to the window -->

Progress bar layers bind to a goal through the Counter dropdown in their properties, and fill as the count approaches the target. The same dropdown offers your Twitch goals and a charity campaign.

A bar's look is set on its **Content** tab:

- **Fill**: its color, **Fade the fill into a second color** for a gradient (along the bar or across it), **Change color as it fills** (one color under a third, another under two thirds, the Fill color from there), **A different color when the bar is full**, and **Gloss** for a soft highlight.
- **Fills**: left to right, right to left, bottom to top, or top to bottom. For an upright bar, make the layer tall and narrow and choose one of the last two. The end of the fill can be rounded or square, and a gap can be left between the fill and the bar's edge.
- **Pattern**: plain, stripes (their size, strength, color, and slant), or blocks (their size and the gap between them).
- **Animation**: moving stripes, a shine that sweeps along the fill, or a pulse, each slow, normal, or fast.
- **Track and border**: the track color (or a fade between two), the corner radius, a border with its own color, and evenly spaced marks across the bar.
- **Show a label on the bar**: what it shows (count and target, percent, count only, or what is left), text before and after it, its font, size, side (left, center, right), color, bold or not, and a dark edge so it reads over any color.

When a count changes, the bar grows to its new length instead of jumping.

To put a picture or any other layer on the tip of a bar, select that layer, open its **Layout** tab and choose the bar under **Ride a progress bar**. The layer sits on the end of the bar's fill and moves as the bar fills. Where you place it along the bar does not matter; **Offset** nudges it forward or back. (**Attach to** is for following a layer that moves; a bar stays where it is while its fill grows.)

---

## Twitch goals and charity

Two kinds of goal come from Twitch itself, not from LuckyBot's own counting. Both are covered in full on [Goals and Charity](goals-and-charity.md). In short:

**Twitch creator goals.** The follower, subscriber, and Bits goals you set up under Goals on Twitch.

- The **Twitch Goal** template on the Widget tab is one line of text over one bar, and follows whichever goal you are running.
- The **Twitch goals** group in the variable picker has the count, the target, the percent, how much is left, and the goal's name. There is one set for the first goal running (`{{twitchGoal}}`, `{{twitchGoalTarget}}`, and so on) and one each for the follower, sub, and Bits goals (`{{twitchFollowerGoal}}`, `{{twitchSubGoal}}`, `{{twitchBitsGoal}}`).
- Two more, Plus Level 1 and Plus Level 2, are an estimate of Plus Program points worked out from your subscriber list. Twitch does not give apps the real number, so it will not always match.
- Goals need a permission that older Twitch sign-ins lack. If the values stay empty, sign out of Twitch in Settings and sign back in.

**Charity campaigns.** For a campaign run with Twitch's own Charity tool, the **Charity** tab in New Overlay has two widgets:

- **Charity Bar**: a header bar (raised, progress, goal, the charity, last donation), a scrolling donation ticker, the top donation, and a recent donations list. Each piece is its own canvas, so you can switch it off, move it, or restyle it.
- **Charity Goal**: one goal bar, like the sub and bits trackers.

The **Charity** group in the variable picker has the amount raised, the goal, the percent, the last donation, the top donation, and recent donations, such as `{{charityRaised}}`, `{{charityGoal}}`, and `{{charityRecent}}`. The top donation is the donor who has given the most with all their donations added up. The largest single donation has its own variables (`{{charityLargestDonor}}`, `{{charityLargestAmount}}`, `{{charityLargestDonation}}`).

The bar moves the moment a donation is made. While no campaign or goal is running, the editor shows sample values so you can design ahead, and the page in OBS shows zeros or stays empty.

---

## Testing a widget

Widget editors have a **Simulate** menu instead of Test: Follow, Sub, Gift Sub, Gift Bomb, Resub, Cheer, Raid, and Go Live (which resets the session). A simulated event moves the widget for a few seconds so you can see it react, then the real numbers come back. Nothing is counted or saved.

![The Simulate menu in a widget editor](images/widget-simulate-menu.png)
<!-- shot: widget-simulate-menu.png | /overlays/<widget overlay>/alerts/<canvas> | the same Follower Goal widget with Simulate clicked in the top bar -->

---

## Counter widgets

Chatbot counters make great widgets. The quickest path is the **Create overlay** button next to a counter on the Chatbot page, which builds a styled counter widget in one click. See [Chatbot](chat-bot.md#counters).

---

## Streamer.bot-driven widgets

For advanced setups, a widget can be driven by Streamer.bot instead of native tracking: an action or Custom Event supplies the widget's variables, seeded on load, updated live, or both. The toggle is at the bottom of Advanced widget setup. Most widgets never need this.
