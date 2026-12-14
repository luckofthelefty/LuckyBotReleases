# Media Library

The media library (**Media** in the sidebar) is where you manage the images, videos, GIFs, and audio files used in your alerts and overlays.

![Media library](images/media-page.png)
<!-- shot: media-page.png | /media | three generated pictures and three generated sounds uploaded through /api/media/upload; opened in a browser, so the button reads Upload -->

---

## Adding files

Click **Add Files** (in a browser the button reads **Upload**) to open a file picker, or drag and drop files directly onto the library grid. LuckyBot serves the files itself, so overlays can load them in OBS.

A file you pick in the LuckyBot app is not copied. LuckyBot uses it from where it is on your PC, so keep it there. If its folder is moved or renamed, see [Files that were moved](#files-that-were-moved). Only a file uploaded from a web browser is copied into LuckyBot's own folder.

An overlay pulls every alert sound and video it uses into the browser cache when it loads, so the first alert of the stream starts its sound as fast as the tenth.

---

## Browsing the library

Use the toolbar to filter and sort:

- **Type filter**: All, Images, Video, or Audio.
- **Sort**: Newest, Oldest, Name, or Size. The choice is remembered.
- **Search**: filter by file name.

Each card shows a preview and the file size, with **Copy URL** and **Delete** buttons.

---

## Files that were moved

Moving or renaming a folder loses its files in every layer that uses them at once, while their entries stay in the library. When files are missing, the Media page says how many and the folder they were last seen in, with a **Find them in a folder** button. The Missing Media window on the Overlays page has the same button.

1. Click **Find them in a folder**.
2. Choose the folder the files are in now.

LuckyBot looks through that folder and the folders inside it and finds each missing file again by name. Every layer that used them works again, with nothing to pick a second time. Your overlays are not changed, only where LuckyBot looks for the files. If two files in the folder share a name, LuckyBot tells them apart by size, and leaves the entry alone when it cannot tell.

This is in the LuckyBot app only, not in a dashboard opened in a web browser.

---

## Using files in alerts

When editing an image, video, GIF, or audio layer in the visual editor, click **Library** (or **From library**) to browse the library and select a file. A layer can hold several files and use a different one each time. See [Media layers](visual-editor.md#media-layers). Sound steps in the chatbot and audio fields in advanced overlays use the same picker.

---

## Copying a file URL

Each file card has a copy button that puts the file URL on the clipboard, for pasting into any URL field.

---

## Deleting files

Click the trash icon on a file card. LuckyBot checks whether the file is referenced by any alerts and shows the list before the deletion goes through. If the file is in use, you can still delete it, but the alerts referencing it will show a broken reference. An **Undo** button appears in the notification for a few seconds.

To clean up many files at once, tick the checkbox on each card (Shift-click selects a range), or use **Select all**, then **Delete selected**. The confirmation says how many of the chosen files are still used by alerts. Bulk deletes are immediate and cannot be undone.
