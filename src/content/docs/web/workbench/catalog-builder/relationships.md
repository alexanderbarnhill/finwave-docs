---
title: "Relationships & Edges"
description: "How to draw edges, the relationship-type reference, presumed relationships, and how to edit existing edges"
sidebar:
  order: 4
quickRef:
  - "Two ways to draw: edge-draw mode (E) and drag node to node, or Start from selection (Shift+E) and click the target"
  - "Six relationship types: 4 fixed (mother-of, father-of, sibling-of, mate-of) + 2 soft (association, often-seen-with)"
  - "Fixed types persist in an edge registry; soft types live as inline graph edges only"
  - "mother-of and father-of are directed (parent → calf, with arrowhead). Others are undirected"
  - "New edges default to 'association' — change the type from the Inspector dropdown"
  - "Presumed / uncertain toggle in the Inspector draws the edge dashed (e.g. a presumed but unconfirmed mother)"
  - "Multiple edges between the same pair are allowed (e.g. sibling-of + often-seen-with)"
  - "When in doubt: use 'association'. Unrecognised relationship strings normalise to it"
  - "Delete an edge: select it, then Delete/Backspace, toolbar Delete selected, or the Inspector's delete button"
---

## What you'll learn

- The ways to create an edge between individuals
- Every supported relationship type and what it means
- The difference between *fixed* and *soft* relationship types
- How directed vs undirected edges render
- How to mark a relationship as presumed
- How to edit or delete an existing edge

## Creating an edge

### 1. Edge-draw mode (drag from one node to another)

Switch the canvas into **edge-draw mode** and click-and-drag from one node to another to create an edge between them. Equivalent entry points:

- **Toolbar → Build → Connect nodes (E)** (the item shows *Active* while the mode is on).
- The **Toggle connect-mode** icon in the toolbar's quick actions.
- **Right-click empty canvas → Enter edge draw**.
- Press **`E`**.

While in edge-draw mode, the toolbar shows an **Edge Drawing Mode** sub-bar with a *Start from selection (Shift+E)* button, a *Press Esc to cancel* hint, and a **Cancel** button. Each successful click-drag creates a new edge. Edge-draw mode and [select-region mode](/web/workbench/catalog-builder/getting-around/#selecting) are mutually exclusive — turning one on turns the other off.

![Edge-draw mode in the Catalog Builder: the green Edge Drawing Mode bar under the toolbar with Start from selection (Shift+E), a Press Esc to cancel hint and a Cancel button, above the canvas.](/screenshots/web/workbench/wb-cb-edge-draw.png)

To leave edge-draw mode, press `Esc`, click *Cancel* in the sub-bar, or right-click the canvas and choose *Exit edge draw*.

### 2. Start from a selected node

If you've already selected a node and want to draw an edge from it:

- **Right-click the node → Start edge from here**, or
- Press **`Shift+E`** with the node selected, or
- **Toolbar → Build → Start edge from selection (Shift+E)**.

Your cursor is now bound to the node as the source of an edge — click any other node to complete it.

### Bulk layout from identifiers

[Auto-Associate & Split](/web/workbench/catalog-builder/auto-associate-and-split/) groups individuals into matrilines from identifier patterns (like `T049` → `T049A` → `T049A2`). It also adds the mother-of and sibling-of relationships it infers as [presumed](#presumed-relationships) (dashed) edges, which you accept or delete one by one.

## What gets stored when you draw an edge

When you create an edge by drawing it, finwave initially classifies it as an **`association`** edge. You can then change the type from the Inspector — the relationship-type dropdown in the right panel offers all six supported types. Edges of any type can carry a free-text **note** and can be marked **presumed**.

## Relationship types

There are six supported relationship types, in two categories.

### Fixed types (stored in the edge registry)

| Type | Display label | Directed? | Default colour |
|---|---|---|---|
| `mother-of` | Mother of | **Directed** (mother → calf) | "Mother" colour from styles (default `#64748b`) |
| `father-of` | Father of | **Directed** (father → calf) | "Mother" colour |
| `sibling-of` | Sibling | Undirected | "Sibling" colour (default `#94a3b8`) |
| `mate-of` | Mate | Undirected | "Assoc" colour |

These four types are *fixed* — they are stored in the persistent edge registry alongside their endpoints, type, note, and timestamps. They survive serialization and are the basis for cross-graph reasoning (e.g. matriline grouping).

### Soft types (inline / local)

| Type | Display label | Directed? | Default colour |
|---|---|---|---|
| `association` | Association | Undirected | "Assoc" colour (default `#94a3b8`) |
| `often-seen-with` | Often seen with | Undirected | "Assoc" colour, dashed line |

These types are *soft* — they live as inline edges on the graph. They're the right choice when you want to record that two animals are seen together without making a structural claim about kinship.

![Legend of catalog relationship types: fixed types mother-of and father-of (directed arrows, Mother colour), sibling-of and mate-of (undirected); soft types association and often-seen-with (dashed); and a presumed mother-of drawn dashed while keeping its arrow and colour.](/diagrams/workbench/wb-cb-edge-types.svg)

### Picking a type

A useful default mapping when you're starting out:

- Recording a known **family link** → `mother-of` or `father-of` (directed) or `sibling-of` (undirected).
- Recording **pair-bond / breeding pair** observations → `mate-of`.
- Recording **co-occurrence above chance** without a kin claim → `association`.
- Recording **frequent co-sighting** as opposed to a one-off pairing → `often-seen-with`.

When in doubt, use `association` — it's the catch-all and it's also what unrecognised relationship strings normalise to.

## Editing an edge

Click an edge to select it. The right panel's **Inspector** tab shows the **edge form**:

| Field | What it does |
|---|---|
| **ID** *(read-only)* | The edge's stable id — useful as a handle. |
| **Relationship type** | Dropdown of all six types listed above. Changing this re-types the edge and re-styles it accordingly. |
| **Presumed / uncertain** | Toggle. Draws the line dashed — e.g. a presumed but unconfirmed mother — while keeping the type's colour and arrow. |
| **Note** | Free-text scratch space, multi-line. |

Press **Apply** to commit; **Cancel** to discard.

![The edge Inspector: read-only edge ID, Relationship type set to Mother of, the Presumed / uncertain toggle switched on, the Note field and Cancel / Apply buttons.](/screenshots/web/workbench/wb-cb-edge-inspector.png)

## Presumed relationships

Published ID catalogs often draw an uncertain relationship — a presumed but unconfirmed mother, for example — as a dashed line. Turn on **Presumed / uncertain** for the edge in the Inspector and press **Apply** to do the same. The edge keeps its type (a presumed `mother-of` still has its arrowhead and the Mother colour); only the line style changes. Turn the toggle off to draw it solid again.

Relationships added by [Auto-Associate & Split](/web/workbench/catalog-builder/auto-associate-and-split/#inferred-relationships) start as presumed. Switching the toggle off is how you accept one.

## Multiple edges between the same pair

You can define **more than one edge** between the same pair of individuals if the relationship is multifaceted. For example, `sibling-of` and `often-seen-with` between the same two animals are both valid.

## Deleting an edge

Select the edge, then press `Delete` or `Backspace`, click **Delete selected** in the toolbar, or click the delete button in the Inspector header. Undoable with `Ctrl/Cmd+Z`.

## How edges render

Visual styling for edges is controlled by the **Styles** tab in the right panel:

- **Edge curve**: *Straight*, *Bezier*, or *Bundled Bezier* (cytoscape `unbundled-bezier` — bundles parallel edges).
- **Edge width** in pixels.
- Three colour pickers: **Mother color** (`mother-of`, `father-of`), **Sibling color** (`sibling-of`), **Assoc color** (`mate-of`, `association`, `often-seen-with`).

Directed edges (`mother-of`, `father-of`) render with an arrowhead pointing from source to target. Undirected edges have no arrowhead. `often-seen-with` edges and any edge marked presumed are drawn dashed.

The relationship-type label is also rendered on the edge so you can read the graph at a glance.

## Related

- [Adding & Editing Individuals](/web/workbench/catalog-builder/adding-individuals/) — the other half of every edge.
- [Auto-Associate & Split](/web/workbench/catalog-builder/auto-associate-and-split/) — group matrilines from identifier patterns.
- [Styling, Layout & Export](/web/workbench/catalog-builder/styling-and-export/) — full styling reference.
