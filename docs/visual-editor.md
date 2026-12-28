# Visual Editor

The visual editor is the main way to build alerts in a basic overlay, and the canvas for static, widget, reactive, and avatar overlays. It has the layers panel on the left, the canvas in the center, a panel of five tabs on the right (four for the selected layer, one for the alert itself), and the keyframe timeline along the bottom, which stays closed until you ask for it. The canvas is fitted to the window and centered when the editor opens.

![Visual editor with a text layer selected](images/visual-editor-text-selected.png)
<!-- shot: visual-editor-text-selected.png | /overlays/<basic overlay>/alerts/<alert> | a follow alert made through the API (sound, star picture, two text layers), the "Follower name" text layer clicked in the Layers list -->

New to the editor? Click **Tour** in the top bar for a one-minute walk through it: the layers, the canvas, the right panel, the alert's settings, the keyframes, and the Test and Save buttons. It starts on its own only the first time you open the editor after the New Overlay guide walked you through making your first overlay.

---

## Top bar

- **Back button**: returns to the overlay page.
- **Alert name**: click to edit inline. An Unsaved indicator appears when there are changes, and a rename, an undo, or a redo counts as one.
- **Canvas size**: presets (1080p, 1440p, 4K, 720p, Vertical) or a custom width and height. Shrinking the canvas asks first when it would cut layers off.
- **Zoom**: minus and plus buttons, click the percentage to type a value, **Fit** to fit the canvas to the window.
- **Show Others / Hide Others**: toggles faint outlines of the other alerts in this overlay, for aligning elements across alerts.
- **Streamer.bot status**: a dot showing the Streamer.bot connection (when configured).
- **Copy URL**, **Add to OBS**, and **Open preview**: the overlay's address, a window that puts it into one of your OBS scenes (see [Overlays](overlays.md#add-to-obs)), and a new-tab preview.
- **Tour**: a guided walk through the editor.
- **Wiki**: opens this page in your browser.
- **Variant Setup**: only when editing a variant; opens the condition builder.
- **Test**: plays the alert with sample data. The arrow next to it opens **Test as** (which of the alert's events to test), **Test with custom data**, where you edit the event payload first, **Also fire on live overlays**, which sends the test to OBS too and says whether it reached an open page, and **Also run commands for this event**. See [Testing](alerts-and-variants.md#testing).
- **Save**: saves all changes. Ctrl+S also works.

### Unsaved work is kept

If the app closes or crashes with unsaved changes on the canvas, opening that alert again offers to bring them back. Click **Bring back** to return to where you were, or **Discard** to stay on the saved version. This covers the layers and the alert's name. After bringing them back, Ctrl+Z returns to the saved version and Save keeps the recovered one.

Widget overlays replace Test with **Simulate** (follow, sub, gift bomb, cheer, raid, go live) and add **More > Advanced widget setup**. Reactive and avatar overlays replace it with **Test reaction**. See [Widgets](widgets.md), [Reactive Overlays](reactive-overlays.md), and [Avatar Overlays](avatar-overlays.md).

### When, Only if, Do

Under the top bar, an alert reads itself back in one line:

- **When**: the events that set it off.
- **Only if**: its event conditions, or a variant's condition.
- **Do**: how long it shows, its sound, text-to-speech, chat message, queue behavior, and the alert it chains to. Parts that are off show as muted chips, such as "No text-to-speech".

Click a chip to open the **Alert** tab on the setting that changes it. On a variant, the condition chip opens Variant Setup.

---

## Layers panel

The layers panel lists every box on the canvas. Layers draw in order from bottom to top.

![The Add menu](images/visual-editor-add-menu.png)
<!-- shot: visual-editor-add-menu.png | /overlays/<static overlay>/alerts/<canvas> | a static "Starting soon" canvas made through the API, + Add clicked in the Layers panel so the menu shows Visualizer -->

**+ Add** offers:

- **Text**: a text box, with `{{variable}}` placeholders from event data.
- **Image**: a static image from a URL or the media library.
- **Video**: a video file, plays during the alert.
- **Gif**: an animated GIF.
- **Audio**: an audio file, plays during the alert. Image, video, GIF, and audio layers can each hold several files. See [Media layers](#media-layers).
- **Html**: a block of your own HTML.
- **Visualizer** (static, reactive, and avatar overlays): your sound drawn as bars, lights, or a wave. See [Visualizer](#visualizer) below.
- **Shapes**: Rectangle, Ellipse, Line, Arrow, Polygon, Star, Custom path, and Freehand.
- **Group**: an empty group to drag layers into. See [Groups](#groups).
- **Import from**: copies every layer (position, size, settings, and media) from another alert or variant in the same overlay onto this canvas.
- **Label** (widget overlays): a styled text box already bound to a live stats variable. See [Widgets](widgets.md).
- **Progress** (widget overlays): a progress bar bound to a goal or counter.

Each layer row has a visibility toggle, a lock toggle, and a delete button. Double-click to rename. Drag to reorder. Click a layer to select it and edit its settings in the right panel. A locked layer cannot be resized or deleted with the keyboard.

The canvas shows what is in each layer without pressing Test: pictures, a video's first frame, and text with sample names and numbers.

### Shapes

Shapes have a stroke color, width, and style (solid, dashed, dotted), a fill that can be solid or a linear or radial gradient with separate start and end opacity, and an optional glow. Polygons have a side count, stars have a point count and inner radius, arrows have head and shaft sizing, and rectangles have a corner radius.

**Custom path** and **Freehand** open the path editor first. Place points by clicking (or drag to draw freehand), hold Shift to snap angles, turn **Smooth curves** off for sharp corners, and check **Closed path** to join the ends. A path layer can hide its own line, which is useful when it only exists to guide motion (see Follow path below).

### Visualizer

A Visualizer layer draws sound as it plays. It is in the **+ Add** menu of static, reactive, and avatar overlays, and its settings are in the **Content** tab.

![A Visualizer layer and its settings](images/visual-editor-visualizer.png)
<!-- shot: visual-editor-visualizer.png | /overlays/<static overlay>/alerts/<canvas> | the same static canvas, the Visualizer layer "Music bars" clicked in the Layers list, Content tab -->

- **Style**: **Spectrum bars** (bars with falling caps), **LED meter** (columns of lights), or **Oscilloscope** (a single line, the shape of the sound).
- **Bars** and **Gap between bars** for bars and the LED meter, **Lights per bar** for the LED meter, and **Line width** for the oscilloscope.
- **Colors**: **Classic: green, yellow, red**, or your own. Bars and lights take two colors, low to high; the oscilloscope takes one.
- **Peak caps** with their own **Cap color**, for bars and the LED meter.
- **Grow from the middle** and **Rounded bars**, for spectrum bars.
- **Glow**, for every style.
- **Sensitivity** makes quiet sound draw taller. **Fall speed** sets how fast bars drop after a loud moment.
- **Sound**: **Everything this PC plays**, the **Default audio input**, or one audio input by name. Every Visualizer layer draws the same sound, so changing it here changes it for all of them. **Everything this PC plays** is offered in the LuckyBot app; a dashboard opened in a web browser lists only audio inputs.

For music only, send the music to a virtual audio cable and pick that cable as the input.

In the editor the layer moves with made-up sound so you can judge the look. Tick **Listen now, to preview with the real sound** to see it with the sound you picked.

LuckyBot listens to the sound itself and passes only the bar heights to the overlay, so LuckyBot has to stay open while a visualizer is on stream.

### Groups

Select two or more layers and click **Group**, or choose **+ Add > Group** for an empty group and drag layers into it. **Ungroup** releases the layers where they are. Members keep their own keyframes and attachments.

In the Layers list a group is one row with its layers set in under it:

- Click the group's row to select the whole group. From that row you can fold it, rename it (double-click), hide it, lock it, or drag it to move the whole group in the stack.
- Click a layer under the group to select that one layer. It then moves and resizes by itself on the canvas.
- Drag a layer onto a group's row, or onto one of its layers, to put it in. Drag it onto a layer outside the group to take it out.
- Right-click the group for **Rename group**, **Ungroup (keep the layers)**, and deleting the group. Right-click a layer in a group for **Take out of the group**.
- An empty group is kept only once it holds a layer. It is gone when you leave the editor.

On the canvas, clicking a grouped layer selects the whole group, and a double-click selects the one layer. Dragging a group moves every layer by the same amount, each with its own position and keyframes, and the shared handles scale every member at once. There are no groups inside groups.

Layers of one group slide together. A slide or directional fade normally moves a layer by its own size, so a wide card and the narrow name on it would drift apart on the way in. Inside a group, they travel the group's width or height instead, so with the same Show animation and duration they arrive as one piece. The keyframe entrance and exit presets do the same.

### Attachments

In a layer's properties, **Attach to** makes it follow another layer's movement and rotation while keeping its own animation, such as a wing attached to a body. The **Rotation pivot** grid and X/Y percentages set the point a layer rotates around. Place the pivot where the wing meets the body, then animate the wing's rotation.

---

## Canvas

- Click a box to select it, drag to move, use the handles to resize. Hold Shift while dragging a corner to keep the layer's proportions.
- Hold Alt and drag a handle to trim the layer instead of resizing it. See [Trim](#trim).
- Arrow keys nudge 1px; Shift + arrows nudge 10px.
- Shift-click to select multiple boxes and move them together. Several selected layers get one frame and one toolbar on the canvas (hide, lock, Group or Ungroup). With a selection, the Layers panel shows Group, Ungroup and Duplicate, plus an Arrange block: align to the selection or the canvas, and Space X / Space Y for equal gaps between three or more objects.
- Right-click a box (or a row in the Layers panel) for Duplicate, Hide, Lock, Bring to Front, Send to Back, and Delete.
- Ctrl+C copies the selected layers, Ctrl+V pastes them, and Ctrl+D duplicates them. A copied layer can be pasted into another alert.
- K toggles the keyframe panel; Ctrl+S saves.
- Ctrl+Z to undo, Ctrl+Y or Ctrl+Shift+Z to redo. Rapid moves merge into a single undo step.

---

## Right panel

The right panel is one row of five tabs. **Content**, **Layout**, **Animation**, and **Effects** are about the selected layer, and their sections vary by layer type. The fifth, **Alert**, is the alert itself: its events, duration, chat message, and text-to-speech. See [Alerts and Variants](alerts-and-variants.md). On static, reactive, and avatar overlays the fifth tab reads **Canvas**. Widget overlays have the four layer tabs only.

Selecting a layer returns to the layer tab you used last. Clicking empty canvas, or a chip on the When / Only if / Do line, shows the Alert tab. What you typed in one tab is still there after a look at another.

### Number fields

Any number in the right panel can be changed by dragging it, as well as by typing. Press on the field and move the pointer left or right: the number goes down or up, and the canvas follows as you drag.

- One step of the field for each pixel you move. A field that counts in whole pixels moves by 1, and one that counts in tenths moves by 0.1.
- Hold Shift for fine control: one step for every 10 pixels.
- Hold Ctrl to go ten steps at a time.
- Press Esc before letting go to put the number back.
- A field stops at its lowest and highest value.

A click without moving starts typing as before, with the number selected so the next key replaces it. A field you are already typing in does not drag, so you can still select part of its text with the mouse. A whole drag is one step for Ctrl+Z.

### Layout

- Position (X, Y), size, and z-order. Tick **Keep proportions** under Width and Height to make them change together, here and when a corner is dragged.
- **Trim**: hide part of the layer from its edges. See [Trim](#trim) below.
- **Overflow**: **Cut off at the box**, or **Show past the box** to let content spill outside the layer. Layers with rounded corners and scrolling text are still cut off at the box.
- Transform: rotation, flip, and skew, followed by the attachment and rotation pivot controls described above.
- **Visibility Condition**: show this layer only when a condition matches the incoming event. For example, a crown image only when `tier == 3000`.

### Trim

Trim cuts a layer in from its edges while it keeps its size and place. Use it to show part of a picture, or to make scrolling text come in and go out at a set spot: a marquee uses the trimmed part as its window.

- On the canvas, hold Alt and drag a handle. An edge handle trims that edge, and a corner handle trims two.
- Or type the amounts in the **Trim** fields on the Layout tab: **Left**, **Right**, **Top**, **Bottom**, in pixels. **Clear trim** removes it.

While a trimmed layer is selected it shows whole, with the trimmed part dimmed and a dashed line around what is left. The dashed line has its own handles on the trimmed edges, which change the trim with no key held. The handles on the layer's real border still resize it. When the layer is not selected it is cut as it will be in OBS. Trim turns and moves with the layer, and rounded corners are kept. It cannot be animated with keyframes.

### Animation

- **Show** and **Hide** animation presets with direction, duration, and delay.
- **Enable Keyframe Animator** switches the layer to a custom timeline instead (see below).

### Effects

- Opacity, blend mode, color adjustments (brightness, contrast, saturation, hue, grayscale, sepia, invert, blur), and a tint overlay.

### Text layers (Content tab)

- **Content**: the text, with `{{fieldName}}` placeholders like `{{user}}`. An **Insert a variable** button opens a searchable picker; a common-variables list shows fields for the alert's event type.
- **Variable Style**: different size and weight for the variable portions of the text.
- **Typography**: font family (Google Fonts supported), size, weight, style, letter spacing, line height.
- **Alignment**: horizontal, vertical, padding.
- **Color**: text color, background, opacity.
- **Text Shadow**: offset, blur, and color.
- **Text Outline**: a letter stroke with width and color, for readable text on any background.
- **Box Border**: width, style, radius, and color.
- **Text Animation** lives in the Animation tab: marquee plus bounce, pulse, wave, wiggle and other per-letter effects, with an option to animate only the variable portions.

### Media layers

Image, GIF, video, and audio layers take files from your PC, a pick from the [media library](media-library.md), or a link. Drop files on the layer's Content tab or click to browse.

![A sound layer with three files, the second one open](images/visual-editor-sound-files.png)
<!-- shot: visual-editor-sound-files.png | /overlays/<basic overlay>/alerts/<alert> | a sound layer with three generated WAV files (content.url plus content.urls), selected, its second row clicked open; clipped to the right panel -->

**Several files in one layer.** A layer can hold up to 100 files, and the alert uses one of them each time it plays. A different rescue cat on every donation, for example. Add them with **Add pictures** (or sounds, videos, GIFs), **From library**, or **Add a link**. With more than one file, **Which one shows** (or **plays**) picks how:

- **Random**: any of them, by chance.
- **A different one each time**: every file gets a turn before any comes round again.
- **In order**: from the first to the last, then from the first again.

The last two keep their place through an OBS restart. In the editor, Test plays the next one each time you press it.

**File rows.** Each file is a row. Click a row to open that file's own settings:

- **Volume** and **Trim**, on a sound or a video. Each file has its own, so a loud sound and a quiet one can share a layer.
- **How often it is picked**, when the layer picks at random. 100 is the usual. Higher comes up more often, and 0 never.
- **Replace** swaps the file for another from your PC, **Library** for one from the media library, and the link box takes a web address.
- **Remove this picture** (or sound, video, GIF) takes the file out of the layer.

**The trim slider.** Drag its two handles to play only part of a sound or video. While you drag, the handle shows the moment it is on. Under the slider are where the part starts, how long it plays, and where it ends, plus the length of the whole file. **Listen** plays the trimmed part, and **Whole file** removes the trim. An alert set to last as long as its sound ends with the trimmed sound.

**Other settings.** Images, GIFs, and videos have a **Fit Mode** (Contain, Cover, Fill). Videos have **Muted** and **Loop**. Sounds have **Loop**, and **Fade In** and **Fade Out** in milliseconds: the volume rises at the start of the sound and falls at its end, following the trim if there is one. A looping sound fades in once and fades out when the alert ends.

---

## Keyframe animator

Enable the keyframe animator on a layer to animate position, size, rotation, and opacity along a custom timeline instead of entrance and exit presets.

![Keyframe timeline](images/visual-editor-keyframes.png)
<!-- shot: visual-editor-keyframes.png | /overlays/<basic overlay>/alerts/<alert> | a sub alert whose picture and text layers were given keyframes through the API, the picture layer selected, the Timeline bar clicked open and the ruler clicked at 2 s -->

The timeline panel at the bottom of the editor opens with K, or when you switch the animator on:

- Drag on the time ruler to move the playhead and preview that moment; the canvas updates as you scrub. Space plays from the playhead.
- Click an empty spot on a layer's track to add a keyframe there. It captures the layer's current state.
- Drag keyframes to retime them.
- Right-click a keyframe for Cut, Copy, Paste, Delete, and its easing curve, picked from grouped presets with curve previews.
- **Loop** repeats the keyframed animation, with an optional loop count and loop region.
- **Clear selected** removes the selected layers' keyframes, and **Clear all keyframes** every layer's. Undo brings them back.

A layer is animated by its keyframes once it has at least two. With the panel open and one layer selected, its motion path is drawn on the canvas and the keyframe dots can be dragged directly.

### Open or closed timeline

What an edit on the canvas does to a keyframed layer depends on the timeline:

- **Open**: moving or resizing the layer sets a keyframe at the playhead.
- **Closed**: the same edit moves the layer's whole animation. The canvas shows each keyframed layer where the playhead was left, not back at the start.

That is why the timeline stays closed until you open it.

### Resizing the timeline

Drag anywhere on the bars at the top of the timeline to make it taller or shorter: the KEYFRAMES bar, the line under it with the grip mark, or the row of timeline buttons. Its height is remembered on this PC. The tracks keep their room and scroll under a time ruler that stays put. Picking a keyframe opens a box of its values under the tracks, and that box is the part that shrinks and scrolls on a small screen.

### Several keyframes at once

- Drag a box over the tracks to pick every keyframe it touches, on any layers.
- Hold Shift and drag on the ruler to pick every keyframe in that stretch of time, on every layer.
- Ctrl-click or Shift-click a keyframe to add it to the pick or drop it.

With several picked, Ctrl+C, Ctrl+X, and Delete act on all of them, the arrow keys nudge them, and dragging any picked keyframe moves them together. Ctrl+V pastes at the playhead, onto the layers the keyframes came from, with their spacing kept.

Right-click a picked keyframe for **Reverse**. It swaps the picked keyframes end for end within the time they cover, so the motion plays backwards. Copy a layer's entrance, paste it at the end, reverse it, and you have the matching exit.

### Switching the animator off

Unticking **Enable Keyframe Animator** deletes nothing. The keyframes are put aside, the layer goes back to the Show and Hide animation it had before, and a note under the switch says the keyframes are kept. Tick it again and they come back. With several layers selected, the switch applies to every one of them.

### Follow path

**Follow path** in the keyframe panel turns a drawn path into motion. Select one layer, pick a Custom path or Freehand layer, set the start and end time, and click **Apply motion**. LuckyBot writes position keyframes so the layer's pivot travels along the path. Options: **Rotate along path** so the layer faces its direction of travel, **Return to start** for a round trip, and **Flip horizontally on return** so a character faces forward both ways. The route uses the path's current position and shape, so apply it again after editing the path. Hide the path layer afterward if it was only a guide.
