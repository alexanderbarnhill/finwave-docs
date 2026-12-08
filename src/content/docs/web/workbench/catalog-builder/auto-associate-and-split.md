---
title: "Auto-Associate & Split"
description: "Bulk-build matrilines from systematic identifier patterns"
sidebar:
  order: 5
quickRef:
  - "What it does: parses identifiers like T049 → T049A → T049A2 to infer matrilines and group them visually"
  - "Splitting is visual within the active graph (compound group nodes). A group becomes its own graph only if you open its sub-graph and confirm"
  - "Identifier pattern: <root><segments> where root = letters + optional separator + digits, segments alternate letter/digit runs"
  - "Sibling pairs are computed as a chain (A–B, B–C), not a clique — but, like mother-of edges, they are discarded"
  - "Deceased filter: kept only if at least one living descendant exists; filtered ones stay on the canvas but outside the group"
  - "Inferred mother-of links drive the layout; no mother-of or sibling-of edges are added to the canvas or saved — draw them by hand"
  - "Action is non-destructive but stacks groups on repeated runs — undo or delete old groups before re-running"
  - "Layout → Collapse all groups shrinks each matriline to a 'Matriline <root> (N)' badge; Expand all groups restores them"
  - "Best fit: populations with prefixed identifiers encoding kinship. Useless on opaque/random tag IDs"
---

## What you'll learn

- What Auto-Associate & Split actually does
- The identifier pattern it expects, and exactly how it parses one
- How deceased individuals are handled
- What the output looks like on the canvas
- When to use it and when not to

:::note[Naming]
The name *"Auto-Associate & Split"* describes the **intent** of the feature — infer matrilines from identifiers and split them into separate graphs. In the current implementation, the splitting happens **visually within the active graph** (each matriline becomes a compound group node), not as a population of separate graph records. Treat this as a fast organisation tool for one canvas, not a multi-graph factory. You can turn a single matriline into its own graph afterwards — see [Opening a matriline as its own graph](#opening-a-matriline-as-its-own-graph).
:::

## What it does

Open: **Toolbar → Associations → Auto-associate & split**.

When you trigger it, finwave does the following on the active graph:

1. **Reads every non-group node** on the canvas and parses each one's identifier.
2. **Builds a lineage tree** from the identifier patterns. For each node, it finds the parent identifier (the immediately shorter prefix) on the same canvas and treats that as the parent.
3. **Filters deceased members** out of each matriline, *unless* a deceased individual has at least one living descendant somewhere down the tree (in which case they're kept so the lineage can be drawn).
4. **Computes a hierarchical layout** per matriline using the inferred parent-child relationships, sorted by year of birth where available.
5. **Adds a compound "group" node** to the active graph for each matriline, named `Matriline <root>` (e.g. `Matriline T049`), and re-parents every member of the matriline into that group at the computed positions.
6. Shows a notification: *"Organized into N matriline(s)"*.
7. Marks the graph dirty so autosave picks it up.

The result is a canvas where each matriline is visually self-contained, laid out top-down by parentage, and labelled.

## The identifier pattern

The lineage parser looks for an identifier shaped like:

```
<root><segment><segment>…
```

Where:

- **Root** = letters + an optional `-` or `_` + digits. Examples: `T049`, `CA172`, `J-25`, `SRKW_42`.
- **Segments** = alternating letter-runs and digit-runs after the root. Separators (`-`, `_`, `.`, etc.) are stripped before splitting.

The full lineage chain is the root, then the root + first segment, then the root + first two segments, and so on. So:

| Identifier | Parsed lineage |
|---|---|
| `T049` | `[T049]` (root only — no parent on the canvas) |
| `T049A` | `[T049, T049A]` — parent is `T049` |
| `T049A2` | `[T049, T049A, T049A2]` — parent is `T049A` |
| `T049A2B` | `[T049, T049A, T049A2, T049A2B]` — parent is `T049A2` |
| `T049-A2` | Same as `T049A2` (separators stripped after the root) |

![Diagram of identifier parsing: T049A2B splits into root T049 and segments A, 2 and B, giving the lineage T049 → T049A → T049A2 → T049A2B; the result is a Matriline T049 group laid out top-down by parentage, with a deceased individual that has no living descendants left out.](/diagrams/workbench/wb-cb-lineage-parse.svg)

A node is wired up to its parent **only if a node with the parent identifier is on the same canvas**. If the parent isn't present, the child still belongs to the matriline (under the root) but has no mother-of relationship inferred.

If an identifier doesn't match the pattern at all (no leading letters + digits root), the whole identifier is treated as its own root and the node ends up alone in its matriline.

## Sibling chaining

While it builds the lineage tree, the algorithm also pairs up children that share an immediate parent on the canvas. It pairs them as a **chain** — each child with the next one in an internal order — not as a fully-connected clique:

![Diagram: the algorithm computes sibling pairs for three siblings A, B and C as a chain of two pairs rather than the three pairs of a fully connected clique; the pairs are discarded and never drawn on the canvas.](/diagrams/workbench/wb-cb-sibling-chain.svg)

These sibling pairs are **not drawn and not saved**: there is no setting to turn them on, and they don't affect the layout (only the inferred mother-of links do). See [Mother-of and sibling-of edges](#mother-of-and-sibling-of-edges).

## Deceased filtering

For each matriline, finwave keeps a deceased individual *only if* at least one living descendant exists somewhere down their inferred subtree.

- A deceased matriarch with three living daughters: **kept** (she's the structural root).
- A deceased calf with no descendants and no offspring of its own: **filtered out** of the layout.
- A living animal: always **kept**.

The filtering applies only to the layout produced by Auto-Associate & Split. The deceased individuals are *not* deleted from the population catalogue or from the graph's node set — they just aren't included in the matriline group node.

## What ends up on the canvas

After running, you'll see, in the same active graph:

- One **compound group node** per matriline, labelled `Matriline <root>`.
- Each member node re-parented into its group, positioned hierarchically.
- Living and "kept" deceased members visible; filtered deceased members remain on the canvas but are not inside any group.

![The canvas after Auto-associate & split: individuals grouped into labelled Matriline T049, Matriline T046 and Matriline T137 containers, each laid out top-down by generation, with the deceased matriarch T049 kept as the root.](/screenshots/web/workbench/wb-cb-matrilines-result.png)

You can still:

- Click a group label to select the whole matriline.
- Drag a group to move all its members at once.

### Collapsing matrilines

On a large canvas, **Layout → Collapse all groups** shrinks every matriline group to a single badge labelled with its name and member count — e.g. `Matriline T049 (7)` — hiding its members and their edges. **Layout → Expand all groups** brings them back. Collapsing is a viewing aid; it doesn't change the graph's contents.

## Mother-of and sibling-of edges

The algorithm infers mother-of links (parent identifier → child identifier) and sibling pairs for each matriline. The mother-of links are used to compute the top-down layout inside each group. Neither set is **added as edges on the canvas**, and neither is saved with the graph. If you want explicit mother-of / sibling-of edges in the saved graph, draw them by hand after the matrilines are organised — see [Relationships & Edges](/web/workbench/catalog-builder/relationships/).

## Opening a matriline as its own graph

Each matriline group carries a sub-graph reference, but that graph doesn't exist yet. When you open the group's sub-graph (double-click the group, or right-click → *Open sub-graph*), finwave asks **Create sub-graph?** — confirm with **Create and open** to create a new graph from the group's individuals, point the group at it, save the current graph, and open the new one. The new graph gets the group's nodes and any edges you've drawn between them, not the inferred edges.

This needs the current graph to have been saved at least once and to be editable; otherwise a notification explains why it can't be done.

## When to use it

Good fit:

- Populations using systematic prefixed identifiers (`T049`, `CA172`, `SRKW_42`) where parentage is implicitly encoded.
- The first time you build a catalog graph for a population — gives you a much better starting layout than the default grid.
- After bulk-importing many new individuals — re-run to regroup them.

Less useful:

- Populations using opaque or non-hierarchical identifiers (e.g. random tag IDs).
- Populations where the prefix convention does *not* encode kinship (the algorithm will still group by prefix and produce nonsense matrilines).
- Cases where you want explicit edges saved into the graph immediately — you'll still need a manual pass.

## Re-running

The action is idempotent in the sense that it re-derives the matrilines from current identifiers each time. But it **does not** undo previous matriline groupings before adding new ones — repeated runs can stack groups. Use **Undo** (`Ctrl/Cmd+Z`) before re-running, or delete the existing group nodes first.

## Related

- [Relationships & Edges](/web/workbench/catalog-builder/relationships/) — what mother-of and sibling-of edges look like in the saved graph.
- [Sub-graphs & Graph Links](/web/workbench/catalog-builder/sub-graphs-and-graph-links/) — how to extract a matriline as a separate graph if you need that.
- [Adding & Editing Individuals](/web/workbench/catalog-builder/adding-individuals/) — locking nodes so layout passes leave them alone.
