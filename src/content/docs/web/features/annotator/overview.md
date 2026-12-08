---
title: "Annotator Overview"
description: "What the annotator does, where it opens from, and the keyboard / mouse model"
sidebar:
  order: 1
quickRef:
  - "Opens over an encounter, a review task, or the confirmation queue; closing returns you to the same spot in the gallery"
  - "Canvas on the left; sidebar tabs on the right: Annotate, Image info, Health, Image meta"
  - "← / → move between photos; Esc closes (or cancels the open label panel); V shows/hides boxes"
  - "Delete/Backspace removes the selected box; Ctrl/Cmd+Z undo; Ctrl/Cmd+Shift+Z or Ctrl/Cmd+Y redo"
  - "Scroll or pinch to zoom (0.25× to 6×); drag empty canvas to pan. Zooming in past 1.5× loads the full-resolution image (HD badge)"
  - "Toolbar: help, download original (if permitted), prev/next, draw status, box visibility, image adjustments, aspect ratio"
  - "Image adjustments: brightness, contrast, saturation, sharpness (view only); Rotate left/right saves the image's rotation"
  - "Changes save automatically — 'Saving…' then 'All changes saved'. Failed saves are kept in the browser and retried"
  - "Permissions are per population (Settings → Permissions). Defaults: Administrator + Professional annotate, edit image info, manage health concerns, suggest new animals; only Administrators download originals"
---

## What you'll learn

- Where the annotator opens from and what it shows
- The toolbar and the four sidebar tabs
- Keyboard and mouse controls
- How saving works
- Which permissions gate which controls

## What the annotator is

The annotator is a workspace for reviewing the photos in an encounter and the annotations on them. Each annotation is a labelled bounding box that links a feature on a photo (a dorsal fin, eye patch, fluke, etc.) to an individual in the population catalog.

It opens *over* a parent page rather than replacing it. You can launch it on a specific photo from:

- **An encounter page** — click a photo in the gallery
- **A review task** — from the workbench's Review tasks, or a standalone review-task link
- **The confirmation queue** (workbench) — open a suggestion to review it in context

The parent page stays mounted behind the workspace. Closing the annotator (Esc or the close button) drops you back where you were, including your position in the encounter gallery.

![Diagram: the annotator opens over an encounter gallery, a review task or the confirmation queue, and closing it returns you to the same place.](/diagrams/features/feat-ann-overview-entry-points.svg)

## Layout

![The annotator: the toolbar (Close, file name, All changes saved, help, previous/next, draw status, show/hide boxes, image adjustments, Aspect), the photo with the selected J35 box, and the sidebar with the Crop preview open above the annotation list.](/screenshots/web/features/feat-ann-overview-workspace.png)

**Toolbar (top)** — from left to right:

- **Close** and the photo's file name
- A save indicator — **Saving…** while changes are in flight ("You can continue editing"), then **All changes saved**
- An **HD** badge once the full-resolution image is showing (see [Zoom and pan](#zoom-and-pan))
- **Help** — opens a help-and-shortcuts pane
- **Download original image** — only shown if you hold the Download Original Image permission
- **Previous / Next** photo
- A draw-status icon. Hover it to see why drawing is disabled (no permission, not on the Annotate tab, image still loading, or a label panel is open)
- **Show / hide boxes** (V)
- **Image adjustments** (tune icon)
- **Aspect** — the aspect ratio new boxes are drawn with: 1:1 (default), 4:3, 3:4, 16:9, 12:5, or Free

**Canvas (left)** — the photo with annotation boxes overlaid. Box outlines are coloured by category.

**Sidebar (right)** — four tabs:

| Tab | What's there |
|---|---|
| **Annotate** | The label panel (when drawing or relabelling), a collapsible **Crop preview** of the selected box, the annotation list grouped by individual, and — if the population has co-occurrence fusion enabled — the **Co-occurrence Fusion** panel |
| **Image info** | Photo-level fields: **Single animal**, **Eyepatch present**, **Quality** (None, Noteworthy, Good, Excellent), **Notes**, and links to the individuals identified on the photo. Saved with **Save image info** |
| **Health** | Health concerns documented on this photo, and open concerns of the individuals on it from other encounters. See [Health Concerns](/web/features/annotator/health-concerns/) |
| **Image meta** | EXIF, IPTC and XMP data extracted at upload, grouped into Basic, Dates, Credits, Camera and Issues & Inconsistencies |

**Eyepatch present** turns on automatically (and locks) when the photo has an eye-patch box.

On the **Image meta** tab, photos imported from a catalog organised in per-individual folders show **Subject individuals** — the individual(s) the photo was filed under at import. A **Re-extract** button appears when a photo has very little metadata, and the copy button copies the raw metadata as JSON.

### Image adjustments

The tune button opens a panel with **Brightness**, **Contrast**, **Saturation** and **Sharpness** sliders and a **Reset** button. These change only how the photo looks on your screen — the stored image is untouched.

If you can edit image information, the same panel has **Rotate left / Rotate right** buttons and a rotation readout. Rotation is saved on the photo (in 90° steps) for everyone, so photos shot sideways display upright. Boxes keep their position on the photo — rotation doesn't change any stored box.

## Keyboard and mouse model

### Photo navigation

- **← / →** — previous / next photo in the encounter (wraps around at the ends)
- **Esc** — closes the label panel if it's open, otherwise closes the annotator

Shortcuts are ignored while you're typing in a text field, so typing an identifier won't move you to another photo.

### Zoom and pan

- **Mouse wheel / two-finger scroll** — zoom centred on the pointer, between 0.25× and 6×
- **Pinch** — on touchscreens and trackpads (including Safari)
- **Drag on empty canvas** — pan

The canvas starts with a lighter version of the photo. When you zoom in past 1.5×, the full-resolution image is fetched and swapped in; the toolbar shows **Loading HD…** and then **HD**.

### Selection and editing

- **Click a box** — select it; the crop preview and list highlight follow
- **Delete** or **Backspace** — delete the selected annotation
- **V** — show or hide all boxes (display only)
- **Ctrl/Cmd+Z** — undo. If a label panel is open, this cancels it instead
- **Ctrl/Cmd+Shift+Z** or **Ctrl/Cmd+Y** — redo

Drawing boxes is covered in [Manual Annotations](/web/features/annotator/manual-annotations/).

## How saving works

There is no Save button for annotations. Every change — a new box, a resize, a confirm, a relabel, a delete — is queued and sent to the server automatically a moment after you make it. You can keep working while it saves.

If a save fails (for example, a dropped connection), the change is kept in your browser and retried with increasing back-off. After repeated failures you'll see "Failed to save annotation. Changes are preserved locally."; pending changes are replayed the next time the annotator loads (within an hour).

![Diagram: annotation edits are queued and saved automatically; failed saves are kept in the browser, retried with back-off and replayed on the next load within an hour; Image info is saved with its own button.](/diagrams/features/feat-ann-overview-saving.svg)

Image info fields are the exception: they're saved with the **Save image info** button on the Image info tab.

## Permissions

What you can do is set per population by its administrators under **Population administration → Settings → Permissions**. The annotator hides or disables controls you don't hold:

| Permission | What it gates | Default roles |
|---|---|---|
| **Create / Edit Annotations** | Drawing, moving, resizing, relabelling, confirming and deleting boxes | Administrator, Professional |
| **Edit Image Information** | Editing and saving the Image info tab; rotating the photo | Administrator, Professional |
| **Manage Health Concerns** | Adding, editing and following up concerns on the Health tab | Administrator, Professional |
| **Suggest New Animals** | Registering a new individual from the label panel | Administrator, Professional |
| **Download Original Image** | The toolbar's download button | Administrator |

Without the annotate permission the canvas is read-only: boxes don't drag or resize, the list has no action buttons, and drawing is disabled. You can still pan, zoom, switch photos, and read every tab.

## Related

- [Confirming Predictions](/web/features/annotator/confirming/) — confirming a model's suggestion
- [Editing Annotations](/web/features/annotator/editing/) — resize, relabel, change side or category, remove an ID, delete
- [Manual Annotations](/web/features/annotator/manual-annotations/) — drawing a fresh box when the model missed something
- [Health Concerns](/web/features/annotator/health-concerns/) — recording and following up health observations
- [Annotations](/web/core-concepts/annotations/) — what an annotation is in the data model
- [Confirmation Queue](/web/features/confirmation-queue/) — the prioritised review surface that often launches into the annotator
