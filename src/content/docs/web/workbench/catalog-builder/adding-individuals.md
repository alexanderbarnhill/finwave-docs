---
title: "Adding & Editing Individuals"
description: "Add individuals to the canvas, add animals not in finwave, edit birth and death year, lock positions, and delete"
sidebar:
  order: 3
quickRef:
  - "Add from the left 'Add to graph' palette: drag an individual onto the canvas or click it. Right-click canvas → Add individual opens the palette"
  - "Palette search: identifier, nickname, or alt ID. Individuals already on the graph are flagged but can still be added"
  - "Build → Add individual manually… for deceased animals not in finwave (ID/name, sex, birth year). Added as deceased (†), not linked to a record"
  - "Inspector for finwave individuals: only birth/death year are editable (Demographics pencil); identity, sex, alt IDs and notes are edited on the profile or in population administration"
  - "Birth and death year: pencil in the Inspector's Demographics. Saved to the individual's record everywhere, not just the graph"
  - "A death year marks the node deceased: † prefix, deceased styling, birth–death range on the label (e.g. T012 (♀, 2010–2019))"
  - "Lock position via right-click → Lock position. Layout commands skip locked nodes; you can still drag manually"
  - "Delete: select, then Delete/Backspace, toolbar Delete selected, or the Inspector's delete button. Undo with Ctrl/Cmd+Z"
---

## What you'll learn

- How to add individuals from the population's catalogue
- How to add an animal that isn't in finwave
- What the Inspector shows for an individual, and what you can edit there
- How deceased individuals are marked and shown
- How to lock a node's position so layout commands skip it
- How to delete nodes

## Adding individuals

Individuals are added from the **Add to graph** palette on the left of the builder. It's open when the builder starts; if you've closed it, reopen it with the `add_box` icon in the toolbar, or right-click the empty canvas and choose **Add individual**.

The **Individuals** section lists every individual in the population, sorted by identifier, with the nickname and any alternate IDs under each one. The search box filters by identifier, nickname, or alternate ID.

To add an individual:

- **Drag** it onto the canvas — the node lands where you drop it, or
- **Click** it — the node is added to the canvas.

![The Add to graph palette: a searchable list of the population's individuals with nicknames and alternate IDs; individuals already on the graph are greyed out and hovering one shows Already on graph (drag/click to add anyway).](/screenshots/web/workbench/wb-cb-palette.png)

An individual that's already on the graph is flagged as a duplicate (*"Already on graph"*), but you can still add it again if you want a second node.

Turn on **Show profile images** at the top of the palette to see a thumbnail beside each individual.

:::tip
You don't have to add the whole catalogue at once. The graph is meant to grow over time — start with the individuals you know best and build outward.
:::

## Adding an individual manually

Some animals belong in a catalog graph but aren't in finwave — typically individuals that died before the population's records begin. Add them with **Build → Add individual manually…**:

| Field | Notes |
|---|---|
| **ID / name** | Required. Shown on the node label. |
| **Sex** | Unknown (default), Female, or Male. |
| **Birth year** | Optional. |

Click **Add individual** to place the node. The node is **marked deceased** (†, deceased styling) straight away — the dialog is meant for deceased animals. A manual node is **not linked to a finwave record**: it exists only in this graph, and nothing you do to it changes the population catalogue. To add a death year, select the node and edit it in the Inspector — see below.

## The Inspector

Select a node and the right panel's **Inspector** tab shows its details.

### Individuals linked to finwave

For an individual added from the palette, the Inspector summarises the individual's record. Only birth and death year can be edited here (the pencil in **Demographics**):

- **Identity** — the identifier (with a copy button) and any alternate IDs.
- **Demographics** — sex, birth year, death year, and status (*Alive* / *Deceased*), with a pencil to edit the years.
- **Notes** — the individual's notes, if any.
- **Profile image** — see [Profile Images](/web/workbench/catalog-builder/profile-images/#choosing-the-image-for-one-node).
- Links to **Open individual profile** and **Edit in population administration** (both open in a new tab).

![The Inspector for a linked individual, L41: identifier with a copy button, demographics with sex, birth year and status Deceased, the profile-image section, and links to Open individual profile and Edit in population administration.](/screenshots/web/workbench/wb-cb-inspector-node.png)

Identity, sex, alternate IDs and notes are edited on the individual's profile or in population administration — not in the builder.

#### Editing birth and death year

Birth and death year *can* be changed from the builder:

1. Click the pencil (**Edit birth / death year**) in the **Demographics** section.
2. Enter the **Birth year** and/or **Death year**.
3. Click **Apply**.

:::caution[This edits the individual's record]
Birth and death year are saved to the individual's record everywhere in finwave, not just this graph. A confirmation (*"…'s record updated"*) appears when the change is saved. If the record can't be updated — for example because you don't have edit rights on the population — finwave says so; the graph keeps your change, but the individual's record does not.
:::

![Diagram comparing node types: editing birth or death year on a linked individual updates its record everywhere in finwave, while edits to a manually added node stay in the graph.](/diagrams/workbench/wb-cb-linked-vs-manual.svg)

### Manually added individuals

For a manual node, the Inspector shows an **Edit details** form instead: **ID / name**, **Sex**, **Birth year**, and **Death year**. Click **Apply** to update the node. These edits stay in the graph.

## Deceased individuals

A node is shown as deceased when the individual's record has a death year, when you give it a death year in the Inspector, or when it was added with **Add individual manually…** (always added as deceased). Deceased nodes:

- get a `†` in front of their label,
- show the birth–death range on the label — for example `T012 (♀, 1985–2019)`,
- use the separate **Deceased fill**, **Deceased border**, and **Deceased opacity** styles from the **Styles** tab.

Press `D` (or **Layout → Focus deceased**) to zoom to deceased nodes; if there are none, it fits all nodes.

:::note
Deceased nodes are not deleted. They're still part of the catalogue and the graph — they just render differently and can be filtered out by certain operations. [Auto-Associate & Split](/web/workbench/catalog-builder/auto-associate-and-split/), for example, leaves deceased individuals out of the resulting matrilines *unless* they have living descendants. The Find overlay's **Deceased** / **Alive** chips filter on the same flag.
:::

## Locking a position

Once you've arranged a node where you want it, you can pin it so layout commands (Organise A-Z, Organise circle) leave it alone:

- **Right-click the node → Lock position** (the same item reads *Unlock position* once locked).
- You can still select and drag a locked node manually — locking only prevents *automatic* layout from moving it.

## Deleting nodes and connections

Select what you want to remove (Shift-click, or drag a selection box — see [Selecting](/web/workbench/catalog-builder/getting-around/#selecting)), then:

- press `Delete` or `Backspace`, or
- click **Delete selected** in the toolbar, or
- click the delete button in the Inspector header.

Edges attached to a deleted node are removed with it. Deleting triggers a save, and is undoable with `Ctrl/Cmd+Z`.

Deleting a node removes it from this graph only. The individual stays in the population catalogue.
