---
title: "Confirming Predictions"
description: "Confirm a machine-generated annotation as a human-verified record"
sidebar:
  order: 2
quickRef:
  - "Confirm (check_circle) appears only on machine-generated boxes that aren't confirmed yet; it's disabled until the box has an individual"
  - "Confirming marks the box confirmed and credits you; the list then shows 'by {name}' with a timestamp"
  - "After confirming, an inert check mark holds the Confirm slot — a stray second click does nothing"
  - "Relabelling a machine box (pencil) also confirms it in the same step"
  - "Set as profile image lives in the row's ⋮ menu; needs a confirmed box with an individual, Left or Right side"
  - "No bulk confirm in the annotator — use the Confirmation Queue for batches"
  - "No Reject button — use ⋮ → Remove identification (keeps the box) or ⋮ → Delete (removes it)"
---

## What you'll learn

- When the Confirm button is offered and when it isn't
- What confirming does
- How to set a confirmed box as an individual's profile image
- Where bulk review lives (it's not in the annotator)

## Reading the annotation list

The **Annotate** tab lists the photo's annotations grouped by individual (with alternate IDs after the primary identifier). Each row shows:

- A **category** pill (Dorsal fin, Eye patch, Head, Fluke, Body, Other)
- For confirmed boxes, who confirmed or created it — "by {name}", plus "updated by {name}" if someone changed it later. This shows for confirmed model boxes too, not only hand-drawn ones
- **Machine-generated** for model boxes nobody has confirmed yet
- A clock icon with the creation (or last update) time; hover for details
- A small loader while the box's crop is still being extracted

Rows also carry action buttons if you can annotate (see below).

![The Annotate tab: a confirmed J35 Dorsal fin row "by Demo Admin" with its More actions menu open (Set as profile image, Remove identification, Delete), and an Unlabelled machine-generated row below.](/screenshots/web/features/feat-ann-confirm-list.png)

## When the Confirm button appears

The Confirm button — a `check_circle` icon at the start of the row's actions — only shows when the annotation is:

- **Machine-generated**, and
- **Not yet confirmed**

In other words, a fresh model suggestion no human has reviewed. Hand-drawn annotations are confirmed when you save them, so they never show it.

The button is **disabled** when the box has no individual assigned — there's nothing to confirm. Use the pencil (**Relabel**) to pick an individual first; saving a relabel confirms the box in the same step, so you don't need to return to Confirm.

Once a box is confirmed, an inert check mark takes the Confirm button's place. It's deliberately not clickable, so a quick double-click on Confirm can't trigger anything else.

## What confirming does

Clicking Confirm marks the annotation **confirmed** and records you as the person who confirmed it. The change saves automatically (see [How saving works](/web/features/annotator/overview/#how-saving-works)) and the row updates to show your name.

![Diagram: a model suggestion becomes confirmed when you confirm it or relabel and save it; hand-drawn boxes are confirmed on save; removing the identification leaves an unidentified box, and any box can be deleted.](/diagrams/features/feat-ann-confirm-states.svg)

On the server, a confirmed box becomes evidence that the individual was present in the encounter: the encounter's sightings are updated and the box's crop is attached to that individual. See [Evidence Tiers](/web/core-concepts/evidence-tiers/) for how confirmed annotations fit the evidence model.

## Set as profile image

The row's **⋮** (More actions) menu has **Set as profile image**, which makes this box's crop the individual's profile image for its side and category. It only appears when the annotation:

| Requirement | Why |
|---|---|
| Has an individual | Profile images belong to an individual |
| Is confirmed | Only confirmed crops become profile images |
| Has side **Left** or **Right** | Profile images are kept per side |
| Has a known category | Profile images are kept per category (dorsal fin, eye patch, etc.) |

If the crop is ready, you'll see "Profile image updated." If the box was just created and its crop is still being extracted, you'll see "Profile selection saved. It will take effect once annotation jobs finish."

Set as profile image sits in the overflow menu on purpose, so it can't land under your cursor right after you click Confirm.

## What's not in the annotator

- **Bulk confirm** — each annotation is confirmed individually here. For working through many suggestions across encounters, use the [Confirmation Queue](/web/features/confirmation-queue/).
- **Reject** — the nearest equivalents are in the **⋮** menu: **Remove identification** keeps the box but takes the individual off it, and **Delete** removes the box entirely. See [Editing Annotations](/web/features/annotator/editing/).

## Related

- [Annotator Overview](/web/features/annotator/overview/) — layout, navigation, and permissions
- [Editing Annotations](/web/features/annotator/editing/) — change identity, side, category, or box; remove an ID; delete
- [Manual Annotations](/web/features/annotator/manual-annotations/) — drawing a fresh box when the model missed something
- [Evidence Tiers](/web/core-concepts/evidence-tiers/) — how confirmed annotations relate to the evidence model
- [Confirmation Queue](/web/features/confirmation-queue/) — the prioritised review surface across the population
