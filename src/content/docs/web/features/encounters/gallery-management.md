---
title: "Gallery Management"
description: "View, filter, and add photos, and select, delete, rotate, de-duplicate, and set side or quality in bulk"
sidebar:
  order: 4
quickRef:
  - "Toolbar: All / Confirmed / Suggested annotation filter and an image search (name, individual, caption, photographer, keyword)"
  - "View options: group by individual, labelled, side, annotation type or review status; focus on one individual"
  - "Add opens the Add Images drawer; uploads keep running if you close it, with progress in a strip above the gallery"
  - "Manage enters selection mode: Delete, Duplicates, Set side, Set quality, Split, plus a rotate button on each photo"
  - "Delete is permanent — the dialog warns how many selected photos carry confirmed identifications"
  - "Duplicates: identical file hash first, then same filename + dimensions + capture date; one copy per group is kept"
  - "Set side: Left, Right, or Other. Set quality: None, Noteworthy, Good, Excellent"
  - "Rotation is in 90° steps and non-destructive; confirmed crops are re-made in the new orientation"
  - "Selection actions are for the encounter's submitter and the population's professionals and administrators"
---

## What you'll learn

- How to filter, group, and focus the encounter gallery
- How to add photos to an existing encounter
- How to select photos and act on them in bulk
- How to find and remove duplicates, rotate photos, and set side or quality

## The gallery

The gallery fills the middle of the encounter page. Click a photo to open it in the [annotator](/web/features/annotator/overview/); closing the annotator returns you to the same place in the gallery.

The gallery toolbar holds:

- **All / Confirmed / Suggested** — show every photo, only photos with confirmed annotations, or only photos with model-suggested annotations.
- **Search images** — narrows the gallery to photos whose name, folder-derived individual name, or metadata (caption, keywords, photographer and more) match.
- **Add** and **Manage** — for people who can edit the encounter (see below).
- **View options** (tune icon) — grouping, focus, and **Find duplicates**.
- **Inspector toggle** — shows or hides the animals, notes, and comments panel.

Filters and search run on the server across the whole encounter, so matches on photos you haven't scrolled to yet are included and the counts stay accurate.

### Grouping and focus

Under **View options → Group by**, choose **No grouping**, **Individual ID**, **Labelled / Unlabelled**, **Image side**, **Annotation type**, or **Review status**. A chip in the toolbar shows the active grouping; click it to remove it.

**Focus on individual** lists the animals in the encounter with their photo counts. Focusing shows every photo of that individual across the whole encounter. You can also focus from the inspector's **Animals** tab. Links to a specific photo (for example from an individual's profile) open the encounter scrolled to that photo.

## Adding photos

Click **Add** (or **Add images** on an empty gallery) to open the **Add Images** drawer:

1. Drop files on the drop zone or browse for them. The drawer shows the total size of your selection and how many HEIC photos will be converted.
2. Remove any photo you don't want from the preview.
3. Click **Start upload**.

Photos upload straight to storage, a few at a time, with a progress bar per file and overall. You can keep working on the encounter: closing the drawer does not cancel the upload, and a strip above the gallery keeps showing progress. Failed files show the reason with a **Retry** button (the strip offers **Retry** for all failures at once, and **Details** reopens the drawer). When everything has settled, choose **Add more** or **Done**.

New photos are processed by the ML pipeline like any other upload, and stored exactly as uploaded -- see [How your photos are stored](/web/features/encounters/creating/#how-your-photos-are-stored).

## Selection mode

Click **Manage** in the gallery toolbar to enter selection mode. Each photo gets a checkbox, and the toolbar switches to the selection actions. The checkbox at the left of the toolbar selects or clears every photo and shows how many are selected. Click **Done** to leave selection mode.

![The gallery in selection mode: "3 of 8 selected" with Delete, Duplicates, Set side, Set quality, Split and Done, and checkboxes on each photo.](/screenshots/web/features/feat-enc-gallery-select.png)

| Action | What it does |
|---|---|
| **Delete** | Permanently deletes the selected photos |
| **Duplicates** | Scans the whole encounter for duplicate photos |
| **Set side** | Applies one side to every selected photo |
| **Set quality** | Applies one quality rating to every selected photo |
| **Split** | Moves the selected photos to a new encounter — see [Splitting an encounter](/web/features/encounters/editing/#splitting-an-encounter) |
| Rotate (on each photo) | Turns that photo 90° clockwise |

:::tip
To delete most photos but keep a few, select all and then clear the ones you want to keep.
:::

## Deleting photos

Select photos and click **Delete**. The confirmation shows up to 12 thumbnails (with "+N more" for larger selections) and warns how many of the selected photos have confirmed identifications that will be lost.

:::caution
Deleting photos is permanent, and removes all of their annotations. Confirmed identifications on those photos disappear from your population's sighting history. This cannot be undone.
:::

## Finding duplicates

Click **Duplicates** in selection mode, or **Find duplicates** under View options. finwave scans the whole encounter in two passes:

1. **Hash match** — photos with the identical file content (SHA-256), whatever their names.
2. **Metadata match** — photos with the same filename, dimensions, and capture date, which catches re-encoded copies.

![Diagram: duplicates are found by an identical-hash pass and then a filename, dimensions and capture-date pass; in each group the first copy is kept and the others are selected for removal before you confirm.](/diagrams/features/feat-enc-gallery-duplicates.svg)

A banner reports how many duplicate groups were found and how many photos are marked for removal. Duplicates are highlighted and the rest of the gallery is dimmed; in each group the first copy is kept and the others are selected for removal. Change the selection to keep a different copy, then click **Remove duplicates** (which uses the same delete confirmation), or **Cancel**.

:::note
Duplicate detection compares photos within one encounter only. It doesn't look across encounters.
:::

## Setting side and quality

Select photos and click **Set side** to apply **Left**, **Right**, or **Other (Front, Back, etc.)** to all of them — handy for a batch shot from one side. Side affects how annotations are grouped and which side-specific catalog they feed.

**Set quality** works the same way, with **None**, **Noteworthy**, **Good**, or **Excellent**, instead of setting quality one photo at a time in the annotator.

Both open a confirmation showing the affected photos before anything changes.

## Rotating photos

Photos shot sideways can be turned with the rotate button on each photo in selection mode. Each click turns the photo 90° clockwise, and the rotation sticks everywhere the photo appears. Rotation is non-destructive (the original file is untouched), and confirmed crops from that photo are re-made in the new orientation.

## Who can use this

**Add**, **Manage**, and the selection actions are available to the encounter's submitter and to the population's professionals and administrators. Everyone who can see the encounter can filter, search, group, and focus the gallery.

## Related

- [Editing Encounters](/web/features/encounters/editing/) -- encounter details and splitting
- [Managing Encounters](/web/features/encounters/managing/) -- merge, move, delete, and maintenance
- [Creating Encounters](/web/features/encounters/creating/) -- the original upload
- [Annotations](/web/core-concepts/annotations/) -- what annotations are attached to images
