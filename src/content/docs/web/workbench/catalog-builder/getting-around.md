---
title: "Getting Around"
description: "Tour the toolbar, the palette, the canvas, find and filter, and the graph switcher"
sidebar:
  order: 2
quickRef:
  - "Toolbar two rows: status (name, undo/redo, save, lock state) + menus (Build, Layout, Associations, Delete selected, Graph) and quick actions"
  - "Save state cloud icons: cloud_done = saved, cloud_queue = pending, cloud_off = error, sync_problem = version conflict"
  - "Click graph name to rename (only after first save). '(unsaved)' tag shows until then. Graph → Edit details… sets name + description"
  - "Left palette 'Add to graph': Individuals + Other graphs. Drag onto canvas or click to add. Toggle with the add_box icon"
  - "Canvas: click select, Shift/Ctrl/Cmd-click to add to selection, drag to move, scroll to zoom, right-click for context menus"
  - "Select-region mode (highlight_alt icon): plain drag draws a selection box; Shift+drag works in any mode"
  - "Find: Ctrl/Cmd+F or /. Searches identifier, label, alt IDs. Filter chips: Female/Male/Sex unknown, Deceased/Alive, Isolated, YOB ≥ / ≤"
  - "Layout → Trace path between two nodes: click A then B to highlight the shortest path"
  - "Switch graphs with Ctrl/Cmd+K (or swap_horiz icon) — each row shows its category; search by name or category"
  - "Right panel = Inspector (selection details) + Styles (per-graph appearance) + Activity (change history)"
---

## What you'll learn

- What every menu, button, and indicator in the toolbar does
- How the graph name, save status, and lock status are surfaced
- How the Add-to-graph palette works
- How to find and filter nodes, and trace a path between two of them
- How to switch between graphs in the same population
- How the right panel's Inspector, Styles, and Activity tabs work

## The toolbar

The toolbar is split into two rows: a **status row** (graph name, undo/redo, save, lock) and a **menu row** (Build, Layout, Associations, Delete selected, Graph, plus quick actions on the right).

![The Catalog Builder toolbar: the status row with the graph name, undo, redo, save, the green saved cloud icon and the lock indicator, and below it the menu row with Build, Layout, Associations, Delete selected and Graph menus plus quick-action icons.](/screenshots/web/workbench/wb-cb-toolbar.png)

### Status row

- **Graph name** — click to rename (only available once the graph has been saved at least once; before that the tooltip says *"Save first to rename"*). An "(unsaved)" tag appears next to the name until the first save. A small `edit` icon next to the name reminds you it's clickable. Press `Enter` or the check button to save the new name.
- **Undo** (`Ctrl/Cmd+Z`) and **Redo** (`Ctrl/Cmd+Shift+Z`).
- **Save** (`Ctrl/Cmd+S`) — manual save. Disabled in read-only mode.
- **Save state indicator** — a cloud icon to the right of Save:
  - `cloud_done` — all changes saved.
  - `cloud_queue` — unsaved changes; autosave will run shortly.
  - `cloud_off` — save error.
  - `sync_problem` — version conflict; refresh needed.
- **Lock indicator** — appears once the graph has been saved:
  - `lock_open` (*You have the lock*) — you can edit.
  - `lock` (*Locked by another user - click to take over*) — clicking it asks whether to take over editing. The graph is read-only until you do.
- **Read-only badge** — visible when you don't hold the lock.
- A small loader appears while a save is in flight, and a **Loading images…** indicator while profile images load (a larger loader also covers the canvas).

When a save fails or hits a version conflict, a bar appears at the bottom of the builder with the reason, a **Retry** button (for errors), and a dismiss button.

See [Saving, Locks & Collaboration](/web/workbench/catalog-builder/saving-and-locks/) for the full lock model.

### Menu row

| Menu | Items |
|---|---|
| **Build** | *Add individual manually…* · *Load profile images…* · *Clear images* · *Connect nodes (E)* · *Start edge from selection (Shift+E)* · *Cancel edge (Esc)* |
| **Layout** | *Organise A-Z* · *Organise circle* · *Fit all* · *Fit largest (L)* · *Focus deceased (D)* · *Collapse all groups* · *Expand all groups* · *Trace path between two nodes* · *Group selection to new graph* |
| **Associations** | *Auto-associate & split* |
| **Delete selected** | Removes the selected node(s) or connection(s). Same as `Delete` / `Backspace`. |
| **Graph** | *New graph* · *Clone graph* · *Edit details…* · *Delete graph* |

The quick actions to the right of the menus:

- **Switch graph** (`swap_horiz`, `Ctrl/Cmd+K`) — opens the [graph switcher](#switching-between-graphs).
- **Category** (`label` icon) — assign, create, rename, or delete a graph category. See [Categories](#categories).
- **Export** (`download` icon) — PNG / SVG, each with a transparent-background variant. See [Styling, Layout & Export](/web/workbench/catalog-builder/styling-and-export/#export).
- **Toggle add-nodes palette** (`add_box` / `chevron_left`).
- **Auto-layout** (`grid_view`) — same as *Organise A-Z*.
- **Toggle connect-mode** — same as `E`.
- **Select region** (`highlight_alt`) — see [Selecting](#selecting).
- **Zoom out** (`-`), **Zoom in** (`+`), **Fit all** (`O`).
- **Toggle inspector panel** (`tune` / `chevron_right`) — show/hide the right panel.

When you enter edge-draw mode, an **Edge Drawing Mode** sub-bar appears underneath the menu row with a *Start from selection (Shift+E)* button, a *Press Esc to cancel* hint, and a **Cancel** button. See [Relationships & Edges](/web/workbench/catalog-builder/relationships/).

## The Add-to-graph palette

The left-hand **Add to graph** panel is open when the builder starts. It has two collapsible sections:

- **Individuals** — every individual in the population, sorted by identifier, with nickname and alternate IDs (*"also: …"*) under each one. Search by identifier, nickname, or alternate ID.
- **Other graphs** — every other graph in the population, with its category. Search by name, description, or category.

Drag an entry onto the canvas to drop it where you release, or click it to add it. Individuals already on the graph are marked as duplicates (you can still add them again). Adding an entry from **Other graphs** creates a [graph-link node](/web/workbench/catalog-builder/sub-graphs-and-graph-links/).

**Show profile images** at the top of the palette adds a thumbnail beside each individual.

Close the palette with its `close` button or the toolbar toggle.

## The canvas

- **Click** a node or edge to select it (the Inspector opens with its details).
- **Shift-, Ctrl- or Cmd-click** to add to the selection.
- **Click-and-drag** a node to move it.
- **Click-and-drag** the empty canvas to pan (unless select-region mode is on).
- **Scroll** to zoom.
- **Right-click** an empty area or a node for its context menu.
- **Double-click** a graph-link node to open the graph it links to.

### Selecting

- **Shift+drag** on the empty canvas draws a selection box in any mode.
- **Select region** mode (`highlight_alt` in the toolbar) turns a plain drag into a selection box instead of a pan — handy for selecting a whole area and pressing `Delete`. Turning on select-region mode turns off edge-draw mode, and vice versa.

### Canvas context menu (right-click empty area)

- *Add individual* — opens the Add-to-graph palette.
- *Enter edge draw* / *Exit edge draw*.
- *Organise A → Z* — grid layout sorted by label.
- *Organise circle* — circular layout.
- *Fit overview* — frame all nodes.
- *Fit largest component* — frame only the largest connected component.
- *Clear selection*.
- *Export PNG* / *Export SVG*.

### Node context menu (right-click a node)

- *Copy node ID* — the internal node id (the canvas-local identifier).
- *Copy identifier* — the catalog identifier you see on the node label.
- *Zoom to node*.
- *Start edge from here* — begins drawing an edge with this node as the source.
- *Lock position* / *Unlock position* — pins the node so layout commands won't move it.
- *Open sub-graph* — shown on group nodes. For a matriline group from Auto-Associate & Split, this offers to create the group's graph first — see [Opening a matriline as its own graph](/web/workbench/catalog-builder/auto-associate-and-split/#opening-a-matriline-as-its-own-graph).

## Finding and filtering nodes

Press `Ctrl/Cmd+F` or `/` to open the **Find** overlay above the canvas. Type to highlight matching nodes; the canvas zooms to the matches. The search matches:

- Identifier (e.g. `T049A2`)
- Display label
- Any **alternate ID** stored on the node

Below the search box, filter chips dim every node that doesn't match (filters combine):

- **♀ Female** / **♂ Male** / **Sex unknown**
- **Deceased** / **Alive**
- **Isolated** — nodes with no edges
- **YOB ≥** / **YOB ≤** — birth-year range

While a filter is active, a *"N / total match"* count and a **Clear** button appear. Close the overlay with its close button.

![The Find overlay above the canvas with the Female filter on: female individuals stay bright, the rest are dimmed, and a 7 / 13 match count and Clear button appear.](/screenshots/web/workbench/wb-cb-find.png)

## Tracing a path between two nodes

**Layout → Trace path between two nodes**, then click the first node and the second. finwave highlights the shortest path between them (edge direction is ignored) and dims everything else, with a notification such as *"Path traced: 3 hop(s)."* — or *"No path between those two nodes."* Clear the highlight with `Esc`, the notification's **Clear** action, or **Layout → Clear path / exit trace mode** (the menu item stays available while a path is shown). An active Find filter is re-applied afterwards.

![Diagram of path tracing: after clicking two individuals, the shortest path between them is highlighted (three hops, ignoring edge direction) and every other node and edge is dimmed.](/diagrams/workbench/wb-cb-trace-path.svg)

## Switching between graphs

- **Graph switcher** (`Ctrl/Cmd+K`, or the `swap_horiz` icon) — a dialog listing every graph in the population with its category underneath, filterable by name or category. The current graph is highlighted. Click a result (or press `Enter` for the first match) to switch.
- **Other graphs** in the palette, or a graph-link node — to *link* to another graph rather than switch.
- **Graph menu → New graph / Clone graph / Delete graph** — for graph lifecycle. *New graph* asks for a name and creates the graph straight away. *Clone graph* creates a copy (named `<name> (copy)` by default) and offers an *Open* action.

If the current graph has unsaved changes, finwave saves it before switching.

## Categories

The **Category** (`label`) menu lists the population's graph categories. Click one to assign it to the current graph, or **No category** to clear it. Type a name in *New category…* and press `Enter` (or the `+` button) to create a category and assign it.

Each category row has **Rename** and **Delete** buttons. Deleting asks for confirmation and removes the category from every graph that uses it — the graphs themselves aren't deleted, they become uncategorized. Categories can't be changed in read-only mode, or before the graph's first save.

## The right panel

The right panel is a tabbed sidenav. Selecting a node or edge opens it on the Inspector tab. Toggle it with the toolbar's `tune` / `chevron_right` icon; `Esc` while the panel has focus closes it (or cancels edge-draw first).

### Inspector tab

Shows the **currently selected** item:

- **Nothing selected** — *"Select a node or edge to edit its details."*
- **Node selected** — see [Adding & Editing Individuals](/web/workbench/catalog-builder/adding-individuals/#the-inspector).
- **Edge selected** — see [Relationships & Edges](/web/workbench/catalog-builder/relationships/#editing-an-edge).

The Inspector header has a **Delete** button for the selection and a **Close** button.

### Styles tab

Per-graph appearance controls (canvas background, node geometry, deceased styling, edge curve and colours). See [Styling, Layout & Export](/web/workbench/catalog-builder/styling-and-export/).

### Activity tab

A newest-first history of the graph: who did what, and when — created, renamed, description or category changed, saved, cloned, locks acquired/released/taken over, nodes and edges added, edited or removed, images loaded or cleared, styles changed, layouts applied. **Load more** fetches older entries. Activity starts recording once the graph has been saved.
