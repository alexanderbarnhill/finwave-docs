---
title: "Manual Annotations"
description: "Drawing a fresh annotation when the model didn't catch a feature"
sidebar:
  order: 4
quickRef:
  - "Draw: press and drag on the photo. Hold Shift to start a box on top of an existing box. Dragging outside the photo pans instead"
  - "New boxes follow the toolbar's Aspect setting (default 1:1); choose Free for any shape"
  - "Boxes under 10px per side — on screen or in the image — are discarded with a hint"
  - "Drawing on another tab switches you to Annotate automatically"
  - "After drawing, the label panel opens: Side, Category, Identifier → Save (or Enter). Cancel with Esc or Ctrl/Cmd+Z"
  - "Category starts as your last pick if the population still has it enabled, otherwise the population's first enabled category"
  - "Saved boxes are confirmed immediately and credited to you — no separate confirm step"
  - "Unknown identifiers can be registered as provisional new individuals (needs Suggest New Animals)"
  - "Refused if the individual already has a box of that category on this photo"
---

## What you'll learn

- How to draw a new bounding box
- What limits the draw tool enforces
- The label-and-save flow
- What a hand-drawn annotation looks like after you save it

## Starting a draw

Press and drag on the photo to draw a box:

- **On the photo, away from existing boxes** — starts a new box
- **Shift + drag** — starts a new box anywhere on the photo, including on top of an existing box (otherwise pressing on a box selects or moves it)
- **Outside the photo** (the empty canvas around it) — pans the view instead

![Diagram: pressing on the photo starts a box that must be at least 10 pixels per side; the label panel then assigns an existing or provisional individual, and the box is saved as confirmed unless that individual already has the same category on the photo.](/diagrams/features/feat-ann-manual-draw-flow.svg)

Drawing needs the **Create / Edit Annotations** permission and only works when nothing else is in progress. If you can't draw, the toolbar's status icon and a message tell you why: no permission, the image is still loading, or a label panel is already open — finish or cancel it first. If you start drawing while on another tab, the annotator switches to **Annotate** for you ("Switched to "Annotate" to finish your box.").

## While dragging

The box in progress is a dashed white outline that follows your pointer.

Its shape follows the **Aspect** setting in the toolbar — **1:1** by default, or **4:3**, **3:4**, **16:9**, **12:5**. Choose **Free** to draw any rectangle. The setting stays as you move between photos.

## Size limits

When you release, the box must be at least **10 pixels per side** both on screen and in the original image. A smaller box is discarded with "Box too small on screen" or "Box too small in image", so stray clicks don't create annotations. At low zoom a box that looks fine may still be too small in image pixels — zoom in and redraw.

The finished box is clipped to the photo's edges. Boxes are stored relative to the original image, so drawing zoomed in just gives you more precision, and boxes drawn on a rotated photo still land in the right place.

## The label panel

After a successful draw, the label panel opens at the top of the **Annotate** tab and the **Crop preview** shows what you outlined:

- **Side** — starts from the photo's side; change it for this box if needed
- **Category** — chips for the population's enabled categories. Starts as the category you last picked, if the population still has it enabled, otherwise the population's first enabled category
- **Identifier** — type to search individuals by identifier or alternate ID

![A newly drawn box (dashed, with handles) around a dorsal fin, with the label panel open at the top of the Annotate tab (Side, Category chips, Identifier, Cancel and Save) and the Crop preview showing the outlined fin.](/screenshots/web/features/feat-ann-manual-label.png)

Click **Save** (or press Enter) to commit. **Cancel**, **Esc**, or **Ctrl/Cmd+Z** discards the new box.

### Registering a new individual

If the identifier you type doesn't match an existing individual:

- You need the **Suggest New Animals** permission; without it, Save stays disabled.
- If the population validates identifiers, the panel shows whether the identifier is valid as you type, and only a valid one can be saved.
- The new individual is created as **provisional**, pending review by a population administrator, and the box is assigned to it.

An identifier typed exactly as an existing individual's (ignoring case) is assigned to that individual rather than creating a duplicate.

## What gets saved

Before saving, the annotator checks that the individual doesn't already have a box of the same category on this photo. If it does, you'll see "This individual already has a {category} box in this image." and the new box is discarded.

Otherwise the box turns solid in its category colour, gets an identifier label, and appears in the annotation list. A hand-drawn annotation is saved as:

- **Not machine-generated**
- **Confirmed**, credited to you
- With the side, category and individual you chose

There's no separate confirm step (see [Confirming Predictions](/web/features/annotator/confirming/) for model suggestions). The crop is then extracted in the background — the row shows a small loader until it's ready.

To draw another box, just draw again.

## Related

- [Annotator Overview](/web/features/annotator/overview/) — layout, navigation, saving, permissions
- [Confirming Predictions](/web/features/annotator/confirming/) — confirming model suggestions
- [Editing Annotations](/web/features/annotator/editing/) — relabel, change side or category, remove an ID, delete
- [Annotations](/web/core-concepts/annotations/) — what an annotation represents in the data model
