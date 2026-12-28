# Overlays

An overlay is a browser page that runs inside OBS as a Browser Source. Each overlay has its own URL, its own content, and its own canvas size.

![Overlays page](images/overlays.png)
<!-- shot: overlays.png | /overlays | nine overlays made from the picker's templates and the API, three queues; Stream Alerts open in a second tab so it reads Connected -->



## Creating an overlay

Go to **Overlays** in the sidebar and click **+ New Overlay**. The New Overlay picker opens with eight tabs:

![Template browser](images/overlays-template-browser.png)
<!-- shot: overlays-template-browser.png | /overlays | nine overlays made first (so the guide does not start), then + New Overlay clicked; Starter tab selected -->

**Horizontal** or **Vertical** at the top of the picker sets the shape of what you make: 1920 by 1080 for a normal stream, or 1080 by 1920 for a vertical one. The same choice is above the preview in the setup windows. See [Vertical overlays](#vertical-overlays).

- **Starter**: ready-made drop-ins. Stream Alerts is a full alert set (follow, sub, resub, gift sub, gift bomb, bits, raid). See [The Stream Alerts starter](#the-stream-alerts-starter).
- **Basic**: event-driven alerts built in the drag-and-drop visual editor.
- **Static**: an always-on canvas for persistent graphics.
- **Widget**: always-on goals and live counters: follower, sub, and bits goals, a bar for the goal you run on Twitch, plus a multi-goal stack, all working with no other software. See [Widgets](widgets.md).
- **Charity**: three overlays for a campaign run with Twitch's own Charity tool: Charity Alerts, Charity Bar, and Charity Goal. See [Goals and Charity](goals-and-charity.md).
- **Reactive**: a character that reacts to events. An idle animation loops, and each event you add gets its own animation. See [Reactive Overlays](reactive-overlays.md).
- **Avatar**: a character that talks when you talk. Its mouth follows your voice, and it hops and blinks. See [Avatar Overlays](avatar-overlays.md).
- **Advanced**: the HTML/CSS/JS code sandbox, with templates like Spotify Now Playing, Twitch Polls, Twitch Predictions, Pipes, Weather, Sound Alerts, Subathon Timer, Thon Goals (Milestones), Up Next (Queue), Stream Credits, a Custom WebSocket Feed, and Maze (WIP). Stream Credits has its own page: [Stream Credits](stream-credits.md).

Every ready-made template has a picture of what it looks like, with example content. The search box at the top finds a template under any tab: type a word such as goal, poll, or timer.

Pick a template, give the overlay a name, and click **Create**. Or let LuckyBot ask you a few questions instead: see [Setting one up step by step](#setting-one-up-step-by-step).

Two overlays are not in the picker, because each is made on its own page. The captions overlay is made and styled on the Captions page, in its Overlay tab. See [Closed Captions](stream-tools.md#closed-captions). The giveaway and raffle overlay is made on the Giveaways and Raffles page. See [Giveaways and Raffles](giveaways-and-raffles.md).

### The New Overlay guide

The **Tour** button in the New Overlay header walks through the picker in about a minute: what each tab is for, picking a starting point, and naming it. If you read it to the end and then create an overlay, the guide carries on in the new overlay's page and finishes on getting it into OBS.

The guide starts by itself the first time someone with no overlays opens the picker. On the Overlays page, the **New to overlays?** card has a **Show me how** button that opens the picker with the guide already running. Each overlay's page and each editor also has its own **Tour** button.

### The Stream Alerts starter

The seven alerts are all built the same way: a picture over a line of text, plus a sound, in the same place, for five seconds, with a plain fade. Open an alert, put your own picture and sound in, and move on to the next one.

Four of the alerts come with an example variant, such as a raid of more than 50. They are switched off. To use one, give it a picture and switch it on. See [Alerts and Variants](alerts-and-variants.md).

An overlay made from an earlier version of this starter stays as it is.

---

## Setting one up step by step

Six of the tabs in New Overlay have a card at the top that opens a setup window: Starter and Basic (an alert), Static, Widget, Reactive, and Avatar. You answer a few questions, and a preview beside them shows what you are making.

What comes out is an ordinary overlay. Everything in it can be changed in the editor afterwards. You can move between the steps at any time by clicking them, and nothing is made until you press a create button on the last one.

### An alert

Click **Set up an alert step by step** on the Starter or Basic tab. On the page of a basic overlay you already have, **+ New** opens the same window and puts the alert in that overlay. **Start from blank instead** gives you an empty alert.

![The first step of the New alert window](images/setup-alert-when.png)
<!-- shot: setup-alert-when.png | /overlays | + New Overlay, Basic tab, Set up an alert step by step; Raid chosen, at least 5 viewers -->

1. **What sets it off**: pick an event, or several that should look the same. **More events** opens the full list. For Bits, resubs, gift bombs, raids, and tips you can set a lowest amount. For channel points you can choose the rewards. **Tip** covers Streamlabs, StreamElements, and Ko-fi at once.
2. **What it shows**: a picture, GIF, or video if you want one, one or two lines of text, the size, the text color, and where it goes on the screen.
3. **Sound**: a sound file, and whether the alert is read out loud when it is over. The voice is the one under **Settings > Audio**.
4. **Movement and time**: how it comes in, how it leaves, how fast, and how many seconds it stays. Each choice plays in the preview.
5. **Finish**: name the alert, and choose a new overlay or one you already have. **Create alert** makes it. **Create and open the editor** makes it and opens it in the [Visual Editor](visual-editor.md).

![The What it shows step, with a picture and its text](images/setup-alert-look.png)
<!-- shot: setup-alert-look.png | /overlays | same window, Picture or GIF with the LuckyBot icon -->

![The Movement and time step](images/setup-alert-move.png)
<!-- shot: setup-alert-move.png | /overlays | same window, Drop and bounce chosen, after the preview finished -->

The movement is saved as keyframes, so the editor's timeline has it ready to change.

### Filling in names and amounts

Click a text field in these windows and a larger box opens over it. **Insert a value** lists what can be filled in there, such as who it was and how many viewers they brought. Typing `{{` opens the list too. The words on a static overlay never change, so its fields have no list.

![The text box with the list of values open](images/setup-insert-value.png)
<!-- shot: setup-insert-value.png | /overlays | same window, Main text clicked, Insert a value -->

### A goal or a counter

**Set up a goal or a counter step by step**, on the Widget tab. Choose a goal with a bar, a plain count, or a name such as the latest follower. Then choose what to count (followers, subs, gifted subs, Bits, tips, or raids), over what time, and the target. The second step has the title, the style of the bar, the size, and the colors.

![Choosing what a goal counts](images/setup-widget-counts.png)
<!-- shot: setup-widget-counts.png | /overlays | + New Overlay, Widget tab, the step by step card; the choices it opens with -->

### Something that stays on screen

**Set one up step by step**, on the Static tab. Choose a full screen (starting soon, be right back, stream over), words on screen (your socials, a rule), or a logo or picture. Then fill in the text, the pictures, the colors, and the place.

![Choosing what stays on screen](images/setup-static-kind.png)
<!-- shot: setup-static-kind.png | /overlays | + New Overlay, Static tab, Set one up step by step; the first step -->

### A character that reacts

**Set up a character step by step**, on the Reactive tab. Give it a picture and choose what it does while nothing happens. Then tick the events it reacts to, and for each one pick a move and the words it says. **Play** shows that reaction.

![Choosing what a character reacts to](images/setup-reactive.png)
<!-- shot: setup-reactive.png | /overlays | + New Overlay, Reactive tab, the step by step card; the LuckyBot icon as the picture, second step, Play pressed on Raid -->

### A talking avatar

**Set up a talking avatar step by step**, on the Avatar tab. Add a picture with the mouth closed and one with it open, and eyes closed copies if it should blink. **Make it talk** tries it with a made-up voice. The second step sets where your voice comes from, and there the preview moves when you talk.

![The pictures of a talking avatar](images/setup-avatar.png)
<!-- shot: setup-avatar.png | /overlays | + New Overlay, Avatar tab, the step by step card; two plain labeled cards, Make it talk pressed -->

When a new overlay is made, LuckyBot opens its page with the Add to OBS window, unless you chose to open the editor.

---

## Add to OBS

**Add to OBS** puts an overlay into one of your OBS scenes for you: the browser source, its address, and its size. The button is on every overlay's card, on the overlay's page, in the editors, and on the Captions and Giveaways pages.

![The Add to OBS window](images/add-to-obs.png)
<!-- shot: add-to-obs.png | /overlays/<id> | opened by itself after Create alert; made-up scenes answered for GET /api/obs/overlay/:id -->

1. Open OBS.
2. Click **Add to OBS** and pick the scene. The one on air is chosen for you.
3. Click **Add to OBS** in the window. It says where the overlay went, and **Add to another scene** puts it in a second one.

An overlay in several scenes is one source shared by all of them, so an alert is not heard twice. If a scene has the overlay already, nothing is changed, except that a source that never loaded, because OBS was opened before LuckyBot, is reloaded. An overlay made for the whole screen is fitted to your OBS canvas. A small one, such as a goal bar, starts in the middle for you to drag into place.

### The first time

LuckyBot reaches OBS through OBS's own WebSocket server, which is off until you switch it on. If it cannot reach OBS, the window lists the steps:

![The steps for connecting OBS](images/add-to-obs-connect.png)
<!-- shot: add-to-obs-connect.png | /overlays/<id> | Add to OBS with OBS answered as not reached; the dialog only -->

1. In OBS, open **Tools > WebSocket Server Settings**, tick **Enable WebSocket server**, and press **Apply**.
2. Press **Show Connect Info**, copy the **Server Password**, and paste it into the window in LuckyBot.
3. Click **Connect to OBS**. This also sets up the OBS connection the rest of LuckyBot uses. See [Settings](settings.md#obs-studio).

### Vertical canvases

If a plugin such as Aitum Vertical has added a vertical canvas to OBS, its scenes are in the list too, under the canvas's name. For a vertical overlay, one of those scenes is chosen for you.

![Add to OBS with a scene of a vertical canvas chosen](images/add-to-obs-vertical.png)
<!-- shot: add-to-obs-vertical.png | /overlays/<id> | Add to OBS on "Stream Alerts (vertical)"; made-up scenes of OBS and of an Aitum Vertical canvas answered for GET /api/obs/overlay/:id -->

### Streamlabs Desktop

**Add to OBS** works with Streamlabs Desktop as well, with nothing to set up. Open it on the same PC as LuckyBot, with OBS closed, and its scenes are listed. When both are open, LuckyBot uses OBS. To see whether LuckyBot has found it, look at its card under **Settings > Connections**. See [Settings](settings.md#streamlabs-desktop).

LuckyBot cannot reach Streamlabs Desktop while it runs as administrator. Its Dual Output is not covered, so for a second canvas there, add the overlay by hand.

### Adding it by hand

For other programs, or if you prefer to do it yourself, open **Add it by hand** in the same window. It has the address to copy and the width and height to set. In OBS or Streamlabs Desktop, press **+** under Sources, pick the browser source, paste the address, and type in the size.

Leave "Shutdown source when not visible" off for alert overlays, so the page keeps its connection to LuckyBot between scenes.

---

## Vertical overlays

A vertical overlay is 1080 wide and 1920 high, for a vertical stream or for clips. To start a new one, pick **Vertical** at the top of the New Overlay window.

### Making a vertical copy

To use a wide overlay you already have, open the three dots on its card and click **Make a vertical copy**. You get a second overlay with the same alerts, and its layers rearranged to fit the tall canvas. Layers that belong together stay together, and land in about the same part of the screen as before.

![A vertical copy of Stream Alerts, testing its raid alert](images/overlays-vertical.png)
<!-- shot: overlays-vertical.png | /overlays/<id> | Make a vertical copy of the Stream Alerts starter, then the play button on Raid; no page of it open -->

- The copy starts silent, because it usually runs beside the original. Its sounds are at volume 0, text-to-speech and chat messages are off, and it is in no queue. Turn them on in the copy if you use it by itself.
- It is an overlay of its own, with its own address. Changes to one do not reach the other.
- For an advanced overlay, only the canvas size changes. Its layout comes from its code, and its sounds stay on.

Look through the copy before you go live. Something drawn for the full width, such as a long bar, may need moving by hand.

### A vertical canvas in OBS

OBS has no vertical canvas of its own. A plugin such as Aitum Vertical adds one, and **Add to OBS** then lists its scenes. See [Vertical canvases](#vertical-canvases).

---

## Overlay types

### Basic

Basic overlays use the visual alert editor. You add alerts to the overlay, each alert has layers (text, image, video, GIF, audio, shapes), and each layer has animation settings. See [Visual Editor](visual-editor.md).

### Static

A static overlay is a single always-on canvas built in the same visual editor, without alert events. Use it for frames, badges, and other persistent graphics.

### Widget

Widgets stay on screen and update live: goal bars, counters, and any Stats page number. See [Widgets](widgets.md).

### Reactive

A reactive overlay is an always-on canvas with a looping idle animation and one extra animation per event. A mascot that waves on a follow and jumps on a raid, for example. See [Reactive Overlays](reactive-overlays.md).

### Avatar

An avatar is a reactive overlay with a voice. You give it pictures for mouth closed and mouth open (plus shouting and blinking if you like), and it shows the right one as you speak. The voice comes from a microphone LuckyBot listens to, or from one OBS audio source. See [Avatar Overlays](avatar-overlays.md).

### Advanced

Advanced overlays give you a full code editor with HTML, CSS, JavaScript, and Fields tabs, plus a live preview. The `LUCKYBOT` JavaScript API is injected automatically (`BEACON` still works as an alias for older code):

```js
LUCKYBOT.on('Twitch.Follow', (data) => {
  // data contains the event payload
});
```

See [Advanced Editor](advanced-editor.md) for details.

---

## Managing overlays

The filter chips (All, Basic, Static, Widget, Reactive, Avatar, Advanced) narrow the list by type, and each shows how many overlays it holds. Use the name filter, the sort (Recently updated or Name A-Z), and **Hide disabled** to tidy a long list. These choices are remembered.

Each overlay card has a picture on top, taken from the overlay's own pictures and videos. An overlay with none shows an icon for its type. The corner of the picture has the type. A **Connected** badge shows while a page of that overlay is open, either its browser source in OBS or a Preview tab, so you can tell that alerts and tests will reach it. Under the picture are the name, the canvas size, and when it was last edited. A basic overlay also lists how many alerts it has and the events they react to.

![An overlay card with its three dots menu open](images/overlays-card-menu.png)
<!-- shot: overlays-card-menu.png | /overlays | the overlays.png setup, More clicked on Stream Alerts, cropped to four cards -->

On the card itself:

- **The switch** beside the name turns the overlay on or off. An overlay that is off serves a blank page and never plays alerts.
- **Copy the address** for OBS, the first round button.
- **Preview** the overlay in a new browser tab, the second one.
- **Queue**, the third one, on basic and advanced overlays. It is lit while the overlay is in a queue. Pick **No queue** to take it out. See [Alert Queues](queues.md).
- **Add to OBS** puts it into one of your scenes. See [Add to OBS](#add-to-obs).
- **Edit** opens the overlay's page, or the code editor for an advanced overlay. Clicking anywhere else on the card does the same.

Under the three dots:

- **Rename**. Double-clicking the name does the same.
- **Put in a group**, or **Move to another group**. See [Groups](#groups).
- **Share with a link**. See [Sharing with a link](#sharing-with-a-link).
- **Export to a file**. See [Exporting](#exporting).
- **Duplicate** the overlay. You get a second overlay with the same alerts and settings and its own URL for OBS, in the same group as the first.
- **Make a vertical copy**, on a wide overlay. See [Vertical overlays](#vertical-overlays).
- **Delete** the overlay. A pop-up names the overlay and asks "Are you sure you want to delete it?". It also warns that the overlay's alerts and settings go with it and that any OBS source using its link stops working. After you confirm, **Undo** in the notification brings the overlay back for about eight seconds.

The overlay's page has its alert list. See [Alerts and Variants](alerts-and-variants.md).

### Groups

Groups sort a long list of overlays into sections, such as one per game or one per scene. A group is only a label on the overlay: it changes nothing about how the overlay works, and filing an overlay never reloads its page in OBS.

![Overlays page with groups](images/overlays-groups.png)
<!-- shot: overlays-groups.png | /overlays | six overlays filed with PUT /api/overlays/:id/group (Every stream, Charity stream), Charity stream folded through luckybot:overlays:collapsed, three dots, Put in a group on Starting Soon -->

- **Put an overlay in a group**: click the three dots on its card, then **Put in a group**. The menu lists your groups. To start a new one, type a name in **New group name** and click **Add**. You can also drag a card onto a group's heading.
- **Take it out**: open the same menu and choose **Take out of** with the group's name, or drag the card onto **Not in a group**.

Once any group is in use, the page shows one section per group, A to Z, with **Not in a group** last. Each heading shows how many overlays it holds and how many are on, and has:

- An arrow that folds the section away or opens it again. Clicking the group's name does the same. **Hide all groups** and **Show all groups** above the list fold or open every section at once. Folded sections are remembered on this PC.
- A switch that turns every overlay in the group on or off at once. If only some are on, the switch turns them all off.
- **Rename**, to give the group a new name.
- **Ungroup**, which takes every overlay out of the group. Press it a second time to confirm. The overlays themselves are not touched.

A group exists for as long as an overlay carries its name, so a group with nothing left in it disappears. Exports and share links do not carry the group.

---

## Importing from StreamElements

**From StreamElements** at the top of the page brings an existing StreamElements overlay into LuckyBot, media included.

![StreamElements import](images/overlays-import-se.png)
<!-- shot: overlays-import-se.png | /overlays | click From StreamElements; the Connect step with nothing typed -->

1. **Connect**: paste your StreamElements JWT (streamelements.com > Dashboard > Account > Channels, click Show secrets, copy the JWT Token). It stays on this computer and is only used to read your overlays. If you saved it under Settings > Connections > StreamElements, this step is skipped.
2. **Pick**: choose an overlay from your list, or paste an overlay URL or ID. The main AlertBox is not listed; open it in the StreamElements editor and paste its URL.
3. **Preview**: LuckyBot shows what it will create. Alert overlays become basic alerts with variants; custom widgets run under a StreamElements compatibility layer; image, video, and text layers compose into one overlay; label widgets bind to LuckyBot's live stats; goal widgets become native goal widgets you can restyle. Warnings list anything that cannot be carried over, such as custom code inside a basic alert (its media, text, and sound still import).
4. **Import**: media downloads into your library, overlays and alerts are created disabled. Review each one in the editor, then use **Add to OBS**. Imported overlays join your default queue, so Pause, Skip, and Clear work on them.

Chat bot commands and timers import separately, from the Chatbot page. See [Chatbot](chat-bot.md#import-from-another-bot).

---

## Sharing with a link

Any overlay can be shared with a link that installs it, images, sounds and video included, in someone else's LuckyBot. Share links go through LuckyBot Cloud:

- **Sharing** an overlay needs a paid LuckyBot Cloud subscription.
- **Installing** an overlay from a link needs LuckyBot connected to a cloud account. A free account is enough.

Connect the account in **Settings**, under **Connections**, **LuckyBot Cloud**.

![Share dialog for an overlay that is already shared](images/overlays-share.png)
<!-- shot: overlays-share.png | /overlays | the cloud's answer made up (GET /api/overlay-share/overlay/:id and a share_code on Stream Alerts in GET /api/overlays), three dots, Manage its share link on Stream Alerts; the dialog only -->

### Sharing an overlay

Click the three dots on the overlay's card, **Share with a link**, then **Create link**. LuckyBot packs the overlay with its media, uploads the copy, and gives you a link that looks like `https://cloud.luckybot.app/share/` followed by a long code. **Copy** it and send it to whoever should have the overlay. Keep LuckyBot open until the upload finishes.

- Only people you give the link to can get it. It is not listed anywhere.
- The link gives out the overlay as it was when you last uploaded it. Changes you make afterwards stay on your PC until you press **Update link**.
- **Stop sharing** turns the link off.
- The copy includes the overlay's settings. If you typed an API key or a password into one of its fields, clear it before sharing.

For an overlay that is already shared, the menu says **Manage its share link**, which opens the same dialog to copy, update, or stop the link. If your subscription ends, existing links keep working until you stop sharing them, but they can no longer be updated.

### Installing from a link

Click **From a link** at the top of the Overlays page, paste the link, and click **Look up**. LuckyBot shows the overlay's name, kind, size, and who shared it. **Download and review** downloads it and opens the normal import review, so you see what it is before anything is added. Opening a share link in your browser shows an **Open in LuckyBot** button, which opens this same dialog with the link filled in.

Only install overlays from people you trust. An Advanced overlay runs its own code, and the dialog says so.

---

## Exporting and importing

Overlays export as `.beacon` files you can move to another machine or send to someone.

Keys and tokens saved in an overlay's settings, such as the Spotify widget's client secret and sign-in, are left out of exports and share links. Whoever installs the overlay enters their own.

### Exporting

Click the three dots on the overlay's card, then **Export to a file**. The export dialog lets you rename the export and shows who made it and on which version. **Include media files** bundles the images, videos, and audio into the file so the overlay works out of the box on any machine. Without it, the file is small but media has to be re-added after importing elsewhere.

### Importing

Click **Import** and pick a `.beacon` file, or drag and drop one anywhere on the page. Double-clicking a `.beacon` file in Windows also opens LuckyBot's import.

A confirmation shows the overlay name, type, and alert count before anything is created, and who shared it when it came from a share link. Advanced overlays show a security warning, since the file contains JavaScript that will run in your browser source. Only import files from sources you trust.

Bundles upload their media automatically, including files with less common extensions such as `.jfif` and `.oga`. Anything in a bundle that is not an image, sound, or video is left out. Plain files that reference media open a dialog after import so you can assign replacements from your media library.

Imported alerts arrive switched off, so nothing plays on stream before you have looked at them. Turn on the ones you want on the overlay's page. A static, widget, reactive, or avatar overlay has no alerts to wait for: it arrives switched on and shows as soon as its URL is in OBS.

---

## Canvas size

The canvas size determines the dimensions of the overlay page. Set it to match your OBS browser source size so everything lines up.

Common sizes:
- 1920 x 1080 (standard 1080p)
- 2560 x 1440 (1440p)
- 1280 x 720 (720p)
- 1080 x 1920 (vertical)

Canvas size can be changed from the editor top bar.

---

## Missing media check

The first time you open the Overlays page after starting LuckyBot, it checks your overlays for broken media references (files that were moved or deleted). If any are found, the Missing Media window lets you reassign them from the media library.

A file you add in the LuckyBot app is used from where it sits on your PC, so moving or renaming its folder loses it in every layer at once. When that is the cause, the window offers **Find them in a folder**: choose the folder the files are in now and each one is found again by name. See [Media Library](media-library.md#files-that-were-moved).

---

## Security notice

Every overlay page LuckyBot serves carries a Content Security Policy: only script LuckyBot wrote into the page may run. That closes the door on an attack where a crafted chat message becomes code inside an overlay that inserts viewer text as HTML.

If a page ever runs script from outside the policy, a **Security notice** badge appears on that overlay's card and a banner appears on Home. Click either for details: what tried to run, where, how many times, and when. If you did not add that code yourself and the overlay shows viewer text, treat it as an attack: disable the overlay, remove the code that inserts viewer text as HTML, and keep OBS on its latest version. If it is your own advanced code or an imported widget that uses inline handlers such as `onclick`, it is safe to **Dismiss notice**. The policy currently reports without blocking; LuckyBot's own runtimes never insert viewer text as HTML.

---

## Overlay open twice

When the same overlay URL is open in more than one place at once, LuckyBot shows an **Overlay open twice** banner on the Overlays page, and the overlay's card shows a **2 sources connected** badge. **Dismiss** hides the banner for those overlays; it comes back only if a different overlay is opened twice. Each alert still plays only once in the queue, but every copy plays its sound, so two unmuted copies are heard twice.

A second copy on purpose, such as one on an Aitum Vertical canvas, is fine: tick **Control audio via OBS** on that copy and mute it in the OBS mixer. For a layout made for the tall canvas, use a vertical copy instead, which starts silent. See [Vertical overlays](#vertical-overlays). If the copy is a leftover (often in another scene after re-creating a source), delete it. The badge clears within a few seconds of the extra page closing.
