---
title: "Editing Annotations"
description: "Resize the box, change identity / side / category, remove an ID, or delete an annotation"
sidebar:
  order: 3
quickRef:
  - "Resize: select a box and drag its anchors — aspect ratio is locked, rotation is off. Drag the box itself to move it"
  - "Relabel: row pencil → label panel (Side, Category, Identifier) → Save. Saving also confirms the box and credits you"
  - "A typed identifier that exactly matches an existing individual is assigned to it; otherwise 'Register … as new animal' (needs Suggest New Animals)"
  - "New individuals from the annotator are provisional until an administrator approves them (Review Animals)"
  - "Side options: Left, Right, Front, Back, Other, Unknown — changed per box in the label panel"
  - "Side and category changes in the label panel apply on Save; Cancel discards them"
  - "One box per individual per category per photo — a duplicate is refused"
  - "⋮ → Remove identification keeps the box but takes the individual off it; ⋮ → Delete removes the box. Both undoable with Ctrl/Cmd+Z"
  - "Re-identifying, recategorising or re-siding a confirmed box moves its crop, sighting and profile-image slot to match"
---

## What you'll learn

- How to resize or move a box
- How to change the assigned individual, category, or side
- How to remove an identification without deleting the box
- How to delete an annotation
- What changes downstream when you edit a confirmed box

All of these need the **Create / Edit Annotations** permission (see [Permissions](/web/features/annotator/overview/#permissions)). Every edit saves automatically.

## Resizing and moving a box

Click a box to select it. Resize anchors appear around it; drag any anchor to resize.

- **Aspect ratio is locked** while resizing — the box keeps its shape
- **Rotation is disabled** — boxes are always axis-aligned

Drag inside the box to move it. Holding **Shift** while pressing on a box starts a new box instead of moving it (see [Manual Annotations](/web/features/annotator/manual-annotations/)).

## Changing the assigned individual (relabel)

Click the row's pencil (**Relabel**) button. The label panel opens at the top of the Annotate tab with:

- **Side** — a dropdown
- **Category** — chips for the population's enabled categories
- **Identifier** — type to search individuals in the population by identifier or alternate ID

![The label panel open for a relabel: Side Right, the Dorsal fin category chip selected, and "T999" typed in Identifier with the option Register "T999" as new animal.](/screenshots/web/features/feat-ann-edit-label-panel.png)

Pick an individual and click **Save** (or press Enter). Saving sets the box's individual, category and side, marks it **confirmed**, and credits you. Relabelling a machine suggestion therefore confirms it in one step.

If you type an identifier without picking from the list, finwave looks for an individual with exactly that identifier (ignoring case) and assigns it if one exists.

### Registering a new individual

If nothing matches, the list offers **Register "{identifier}" as new animal**. This needs the **Suggest New Animals** permission; without it, Save stays disabled for an unknown identifier.

If the population validates identifiers (Settings → Annotation → Identifiers), the panel shows **Valid identifier** or the rule's error message as you type, and Save is disabled until the identifier is valid.

A new individual created here is **provisional** — "registered as provisional — pending admin review". Population administrators approve or reject provisional individuals under **Review Animals**.

## Changing the category

Categories describe the body feature the box outlines: **Dorsal fin**, **Eye patch**, **Head**, **Fluke**, **Body**, **Other**. The chips show the categories enabled for the population (Settings → Annotation → Categories), in its configured order. If an existing box uses a category the population has since turned off, that category still shows for the box.

While relabelling, click a category chip. The box outline recolours as a preview; the change is saved when you click **Save**.

**One box per individual per category per photo.** If the individual you pick already has a box of that category on this photo, the save is refused with "This individual already has that category in this image."

## Changing side

Side is one of **Left**, **Right**, **Front**, **Back**, **Other**, or **Unknown**. Change it from the **Side** dropdown in the label panel (open it with the pencil) and click **Save**.

Only **Left** and **Right** boxes can become profile images (see [Set as profile image](/web/features/annotator/confirming/#set-as-profile-image)).

:::note
Side and category changes made in the label panel are applied when you click **Save**; **Cancel** closes the panel and discards them. For a box with no individual, **Save** works with the Identifier left empty: it changes only the side and category, without assigning an individual or confirming the box.
:::

## Removing an identification

When a box is right but the individual is wrong (or unknown), use **⋮ → Remove identification** on the row, or **Remove ID** in the label panel. The box stays on the photo, unidentified and unconfirmed, ready for an ID to be added later. You'll see "Identification removed: the box stays, unidentified."

## Deleting an annotation

Use **⋮ → Delete** on the row, or select the box and press **Delete** / **Backspace**. The box is removed with no confirmation dialog — press **Ctrl/Cmd+Z** to bring it back while the annotator is open.

## What changes downstream

When you edit a **confirmed** box, finwave keeps what was derived from it in step:

- **Re-identifying** it moves its crop and sighting to the new individual, and removes it from the old individual's profile images. Removing the identification takes the crop and sighting off the individual.
- **Changing its category or side** moves any profile image built from its crop to the matching slot — unless another photo already holds that slot, in which case the old profile image is dropped rather than displacing the chosen one.
- **Deleting** it removes the crop from the individual and any profile slot it filled.

![Diagram: re-identifying a confirmed box moves its crop and sighting to the new individual; changing category or side moves its profile image to the matching slot if free; deleting removes the crop and any profile slot it filled.](/diagrams/features/feat-ann-edit-downstream.svg)

Metadata edits elsewhere (date, location) don't touch annotations.

## Related

- [Annotator Overview](/web/features/annotator/overview/) — layout, navigation, saving, permissions
- [Confirming Predictions](/web/features/annotator/confirming/) — confirming a model suggestion without changing it
- [Manual Annotations](/web/features/annotator/manual-annotations/) — drawing a fresh box from scratch
- [Annotations](/web/core-concepts/annotations/) — what an annotation represents
