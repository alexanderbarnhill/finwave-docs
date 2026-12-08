---
title: "Catalog Builder"
description: "Model population relationships as interactive graphs with individual profiles"
sidebar:
  order: 1
  label: "Overview"
quickRef:
  - "What it is: model your population as an interactive graph — individuals as nodes, relationships as typed edges"
  - "Open it from Workbench → Curate → Catalogs: the list of the population's graphs. Click a name to open it in the builder"
  - "Four areas: Toolbar (name, undo/redo, save, lock, menus), Add-to-graph palette (left), Canvas, Right panel (Inspector / Styles / Activity)"
  - "Each population can have many graphs; at most one is set as 'Active' (Catalogs row menu) and feeds individual profiles and the SNA kinship tools"
  - "Six relationship types: 4 fixed (mother-of, father-of, sibling-of, mate-of) + 2 soft (association, often-seen-with). Any can be marked presumed (dashed)"
  - "Two people on the same graph: only one edits, the other is read-only — see Saving, Locks & Collaboration"
  - "Workbench tool — requires finwave Pro and per-role access"
---

## What you'll learn

- What the Catalog Builder is and when to use it
- Where to find it and how the Catalogs list works
- How its main areas fit together
- What a "graph" actually contains
- Where to go for each task

## What is the Catalog Builder?

The Catalog Builder lets you model your population as an interactive **graph**. Individuals are **nodes**; relationships between them — *mother-of*, *sibling-of*, *association*, and so on — are **edges**. You arrange nodes on a canvas, draw edges between them, group them into matrilines or sub-graphs, attach profile images, and style the result for export.

Use it when:

- Your population has meaningful **social structure** (matrilines, family groups, persistent associations) that you want to record alongside the per-individual catalogue.
- You want a **visual reference** of the population you can share with collaborators or include in publications.
- You want to **bulk-organise** individuals into matrilines from existing identifier conventions (e.g. `T049` → `T049A` → `T049A2`) using [Auto-Associate & Split](/web/workbench/catalog-builder/auto-associate-and-split/).

If your population is a flat list of individuals with no social structure, the Catalog Builder is optional — the standard [Individuals](/web/core-concepts/individuals/) views may be all you need.

## Opening the Catalog Builder

In the [Workbench](/web/workbench/overview/), open **Catalogs** (under *Curate* in the side menu). This is the list of every catalog graph in the population:

- **New catalog** (top bar) opens the builder on a new, unsaved graph.
- Click a graph's **name** (or **Open in builder** in its row menu) to open it. In the Workbench the builder opens in the same tab; its back arrow returns you to Catalogs.
- The table shows each graph's name and description, when it was created and last updated (and by whom), and its version. An **Active** chip marks the population's active graph, and a `lock` icon shows when someone currently holds the edit lock (hover to see who).
- Switch between **List** and **By category** views, sort by name, category, created or updated date, and filter by category (including *Uncategorized*).
- The row menu also has **Edit details** (name, description, category, tags — in a side drawer), **Set as active**, and **Delete** (asks for confirmation; cannot be undone).

Population administrators can reach the same list in population administration under **Population Graphs** (*Analysis & ML* group). From there the builder opens in a new browser tab.

## The builder layout

```
┌──────────────────────────────────────────────────────────────┐
│  Toolbar:  graph name · undo/redo · save · lock · menus      │
├────────┬─────────────────────────────────────────────┬───────┤
│ Add to │                                             │ In-   │
│ graph  │               Graph canvas                  │ spec- │
│ (pal-  │                                             │ tor / │
│ ette)  │                                             │ Styles│
│        │                                             │ / Act.│
└────────┴─────────────────────────────────────────────┴───────┘
```

- **Toolbar** — graph name, undo/redo, save, lock indicator, save-state indicator, the **Build / Layout / Associations / Graph** menus, a **Delete selected** button, and quick actions. See [Getting Around](/web/workbench/catalog-builder/getting-around/).
- **Add to graph palette** (left, open by default) — searchable lists of the population's **Individuals** and **Other graphs**. Drag an entry onto the canvas or click it to add it. See [Adding & Editing Individuals](/web/workbench/catalog-builder/adding-individuals/).
- **Canvas** — the graph itself. Click-and-drag to move nodes, scroll to zoom, right-click for the context menu.
- **Right panel** — tabs for **Inspector** (details of the selected node or edge), **Styles** (canvas/node/edge appearance), and **Activity** (the graph's change history). Toggle it with the icon at the right of the toolbar.

The builder follows your selected language.

## What a "graph" contains

Every graph belongs to one population. A graph stores:

- **Nodes** — references to individuals in the population (identifier, sex, birth and death year, alternate IDs, as read from the individual's record), plus graph-only data such as position, position lock, and a per-node profile-image choice. Nodes can also be [added manually](/web/workbench/catalog-builder/adding-individuals/#adding-an-individual-manually) for animals not in finwave.
- **Edges** — typed relationships between nodes (see [Relationships & Edges](/web/workbench/catalog-builder/relationships/) for the full list).
- **Group nodes** — visual containers that bundle several nodes together as a matriline.
- **Graph-link nodes** — references to a *separate* graph in the same population. Clicking one opens that other graph. See [Sub-graphs & Graph Links](/web/workbench/catalog-builder/sub-graphs-and-graph-links/).
- **Styles** — per-graph canvas background, node geometry and colours, edge curve and colours, deceased-node appearance, and an optional saved profile-image preference.
- **Metadata** — name, optional description, optional category, optional tags, version (for optimistic concurrency on save), and an active-lock holder.
- **Activity** — a log of what happened to the graph (created, renamed, saved, locks taken, nodes and edges added or removed, images loaded, and so on), shown in the right panel's **Activity** tab once the graph has been saved.

![Diagram of what a catalog graph holds: individual nodes (including deceased and manually added animals), typed relationship edges, a matriline group node, and a graph-link node pointing at another graph, plus styles, metadata and an activity log; at most one graph per population is the active graph.](/diagrams/workbench/wb-cb-graph-model.svg)

A population can have any number of graphs. At most one of them is the **active** graph for the population — set it with **Set as active** in the Catalogs list, which moves the flag from whichever graph had it. A population has no active graph until someone sets one (or after the active graph is deleted); until then the tools below have no catalog relationships to use.

## How catalog data flows into other tools

The active population graph isn't only a visual reference — its relationships feed several other surfaces in finwave:

![Diagram: the active catalog graph feeds individual profile relationships (panel currently switched off) and five social-network-analysis features (kinship overlay, kinship check, side-by-side compare, kinship-weighted SNA and comparison snapshots); population relationship labels change only the display names.](/diagrams/workbench/wb-cb-data-flow.svg)

- **[Individual profiles](/web/features/individuals/profiles/#relationships-catalog-driven)** — the per-animal Relationships section is bucketed directly from the active graph's edges (mother, father, siblings, mate, offspring, associations, often-seen-with). The Relations panel is currently switched off on profiles, so this surface is not visible yet.
- **[SNA kinship overlay](/web/workbench/analyses/sna-catalog-compare/#kinship-overlay)** — Social Network Analysis can render catalog kinship as a styled second edge layer on the SNA graph, so you can see at a glance which known relationships the data-driven analysis recovered.
- **[SNA kinship check](/web/workbench/analyses/sna-catalog-compare/#kinship-check)** — quantifies how many catalog kinship pairs landed in the same SNA community, with mismatch lists for inspection.
- **[Side-by-side compare](/web/workbench/analyses/sna-catalog-compare/#side-by-side-compare-view)** — two-pane view of catalog kinship vs SNA result with shared spatial layout and synced selection.
- **[Kinship-weighted SNA](/web/workbench/analyses/sna-catalog-compare/#kinship-weighted-sna)** — optional bias on a new SNA submission that adds edge-weight bonuses on known kin pairs before community detection. Useful for sparse populations where Louvain alone fragments matrilines.
- **[Comparison snapshots](/web/workbench/analyses/sna-catalog-compare/#comparison-snapshots)** — pin (catalog version, SNA result, age cohort version) tuples for reproducible comparison studies.

Display labels for the six relationship types are population-customisable via [Relationship Labels](/web/administration/relationship-labels/). The internal type ids stay stable across populations so cross-population analyses keep working regardless of vocabulary choice.

## What you can do

| Task | See |
|---|---|
| Tour the toolbar, panels, find and filter, path tracing, and the graph switcher | [Getting Around](/web/workbench/catalog-builder/getting-around/) |
| Add individuals from the palette or manually; edit birth and death year; delete; lock positions | [Adding & Editing Individuals](/web/workbench/catalog-builder/adding-individuals/) |
| Draw edges by hand, mark them presumed, and the relationship-type reference | [Relationships & Edges](/web/workbench/catalog-builder/relationships/) |
| Bulk-build matrilines from identifier patterns | [Auto-Associate & Split](/web/workbench/catalog-builder/auto-associate-and-split/) |
| Extract a selection into a separate graph and reference it as a node | [Sub-graphs & Graph Links](/web/workbench/catalog-builder/sub-graphs-and-graph-links/) |
| Show profile images on nodes, by graph or per node | [Profile Images](/web/workbench/catalog-builder/profile-images/) |
| Customise canvas/node/edge styling; auto-layout; export PNG/SVG | [Styling, Layout & Export](/web/workbench/catalog-builder/styling-and-export/) |
| Understand autosave, manual save, locks, version conflicts, and read-only mode | [Saving, Locks & Collaboration](/web/workbench/catalog-builder/saving-and-locks/) |
| Reference card for every keyboard shortcut | [Keyboard Shortcuts](/web/workbench/catalog-builder/keyboard-shortcuts/) |

## Access

The Catalog Builder is a Workbench tool that requires **finwave Pro**. Your population administrator controls which roles can access it through [Workbench Access](/web/administration/workbench-access/) settings. Without access, **Catalogs** shows in the Workbench menu with a lock.

By default, administrators and professionals have access. Experts and novices do not unless explicitly granted.

When two people open the same graph at the same time, only one can edit it. The other gets a read-only view. See [Saving, Locks & Collaboration](/web/workbench/catalog-builder/saving-and-locks/).
