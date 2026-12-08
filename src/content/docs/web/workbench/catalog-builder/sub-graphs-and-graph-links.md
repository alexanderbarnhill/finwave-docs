---
title: "Sub-graphs & Graph Links"
description: "Extract a selection into a separate graph and reference it from the parent"
sidebar:
  order: 6
quickRef:
  - "Three similar concepts: Visual group (compound node, single graph), Sub-graph (separate graph record), Graph-link (cross-graph reference node)"
  - "Layout → Group selection to new graph creates a sub-graph AND drops a graph-link node into the parent (one step)"
  - "Palette → Other graphs (drag or click) only adds a link to an existing graph — doesn't create a new one"
  - "Edges leaving the selection are dropped during extraction (only one endpoint left). Both-endpoint edges travel into the sub-graph"
  - "Group-to-new-graph is destructive on the parent — Ctrl/Cmd+Z restores nodes but doesn't delete the new graph record. Delete the new graph too if you want a full reverse"
  - "Graph-link nodes reference by id, not name — renames are tolerated, deletes leave a dead pointer until you remove it"
  - "Open a linked graph: double-click the graph-link node, or select it and use Open sub-graph in the Inspector. Unsaved changes are saved first"
---

## What you'll learn

- The difference between a *sub-graph*, a *graph link*, and a *visual group*
- How to extract a selection into a separate graph
- How to add a graph-link node that references an existing graph
- How to navigate between linked graphs

## Three things that look similar

It's worth being precise here, because three different mechanisms in the Catalog Builder produce visually similar results — a node that "contains" or "stands for" other nodes:

| Concept | What it actually is | Where it lives | When to use |
|---|---|---|---|
| **Visual group** (compound parent node) | A cytoscape compound node that wraps members of one matriline | One graph | Output of [Auto-Associate & Split](/web/workbench/catalog-builder/auto-associate-and-split/). Reorganises a single graph. |
| **Sub-graph** (a separate graph extracted from a selection) | A *separate* graph record in the API, with its own version, lock, and persistence | A new top-level graph in the population | When a subset is interesting enough to warrant its own canvas (e.g. a single matriline you want to view, style, and export independently). |
| **Graph-link node** | A placeholder node on graph A that *references* graph B by id | One graph | When you want a "see also: this other graph" handle on the canvas — clicking it navigates to the other graph. |

![Diagram of three look-alike mechanisms: a visual group wraps a matriline inside one graph; a sub-graph is a separate graph record created from a selection; a graph-link node is a dashed green placeholder on one graph that opens another graph.](/diagrams/workbench/wb-cb-three-mechanisms.svg)

The **Group selection to new graph** action (described below) creates a sub-graph **and** drops a graph-link node into the parent graph in one step. Adding a graph link from the palette's **Other graphs** section only does the second half (it references an *existing* graph, doesn't create a new one).

## Extracting a selection into a sub-graph

1. Select one or more nodes on the canvas (Shift-click, Shift-drag, or [select-region mode](/web/workbench/catalog-builder/getting-around/#selecting)).
2. **Toolbar → Layout → Group selection to new graph.** (The item is disabled while nothing is selected.)
3. The **Extract to New Graph** dialog asks for a name (default for a multi-node selection: `Sub-graph (N)`).
4. On confirm:
   - finwave creates a **new graph record** in the population with the selected nodes and the edges that ran between them.
   - The new graph has its own id, version, and lock.
   - The selected nodes are **removed** from the current graph.
   - A **graph-link node** replacing them is added to the current graph at the centroid of the previous selection.
   - A notification (*Created "<name>"*) appears with an *Open* action that navigates to the new graph.

![Before and after diagram of Group selection to new graph: three selected nodes move into a new graph with the edges between them, a graph-link node replaces them on the original graph, and an edge with only one end in the selection is dropped.](/diagrams/workbench/wb-cb-extract-subgraph.svg)

Group nodes in the selection are ignored; if only group nodes are selected, you'll see *"Select one or more nodes first"*.

:::caution[The selected nodes leave the parent graph]
Group-to-new-graph is destructive on the parent graph in the sense that the original nodes are removed and replaced by a single graph-link node. You can undo with `Ctrl/Cmd+Z`, which restores the nodes on the parent graph — but the new graph record that was created via the API is not deleted by undo. If you want to fully reverse the action, also delete the newly-created graph from the **Graph** menu.
:::

### Edges between extracted nodes

Edges where **both** endpoints are in the selection travel into the sub-graph along with the nodes.

Edges where **only one** endpoint is in the selection are dropped from the parent graph (they have no remaining target). If preserving cross-cutting relationships matters, draw them again on the parent graph after the split, pointing at the new graph-link node.

## Adding a graph-link node to an existing graph

If you already have two graphs in the population and want to add a "see also" handle from one to the other:

1. Open the **Add to graph** palette (left panel; `add_box` in the toolbar if it's closed).
2. Expand **Other graphs**. It lists every other graph in the population (the current graph is left out), with its category. Search by name, description, or category.
3. Drag a graph onto the canvas, or click it. A graph-link node is added referencing that graph by id and name.

If the population has no other graphs, the section says *"No other graphs in this population"*.

## How a graph-link node behaves

A graph-link node looks like a normal node but:

- It renders as a rounded rectangle with a dashed green border, labelled with the linked graph's name.
- Selecting it shows a **Sub-graph** section with an **Open sub-graph** button in the Inspector. Because the node isn't tied to an individual, the Inspector also shows the same **Edit details** form and **Profile image** section as a manually added individual, and the note *"This node isn't linked to an animal record."* — you can ignore those for a graph link.
- It's skipped by profile-image loading and by the Find overlay's property filters.
- Selecting it in edge-draw mode and connecting it to another node creates an edge into the link itself — a useful pattern for "this matriline is associated with these other individuals."

![A graph-link node, J35 matriline (draft), selected on the canvas with a dashed border, and the Inspector showing its Sub-graph section with an Open sub-graph button.](/screenshots/web/workbench/wb-cb-graphlink-inspector.png)

The link is by **graph id**, not by name. If the linked graph is renamed later, the link still works (the displayed name on the link node may need a refresh).

If the linked graph is **deleted**, the graph-link node remains as a dead pointer until you remove it manually.

## Navigating between linked graphs

To follow a graph-link node:

- **Double-click** it on the canvas, or
- select it and click **Open sub-graph** in the Inspector.

If the current graph has unsaved changes, finwave saves them first. The linked graph then opens through the standard graph-load path — finwave requests the edit lock on it, and opens it read-only if someone else holds the lock.

## Related

- [Working with Graphs (in *Getting Around*)](/web/workbench/catalog-builder/getting-around/#switching-between-graphs) — how to switch graphs without going through a graph-link node.
- [Auto-Associate & Split](/web/workbench/catalog-builder/auto-associate-and-split/) — the visual-group alternative when you don't want separate graph records.
- [Saving, Locks & Collaboration](/web/workbench/catalog-builder/saving-and-locks/) — what happens to the lock when you switch graphs.
