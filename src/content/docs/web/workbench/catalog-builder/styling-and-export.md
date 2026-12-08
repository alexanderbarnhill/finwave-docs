---
title: "Styling, Layout & Export"
description: "Style controls for the canvas, layout commands, search, and PNG/SVG export"
sidebar:
  order: 8
quickRef:
  - "Styles tab: per-graph canvas, node, deceased-variant, and edge controls. All changes save with the graph"
  - "Edge curve: Straight / Bezier / Bundled Bezier (last bundles parallel edges between same pair)"
  - "Edge colours by type: Mother (mother/father-of), Sibling (sibling-of), Assoc (mate-of/association/often-seen-with)"
  - "Deceased nodes auto-render with a † dagger prefix and tunable fill/border/opacity"
  - "Reset returns to finwave defaults for the current theme (light or dark)"
  - "Three layouts: Organise A-Z (grid), Organise circle, Auto-Associate matriline hierarchy. Collapse/Expand all groups for matrilines"
  - "View actions don't move nodes: Fit all (O), Fit largest (L), Focus deceased (D)"
  - "Find on canvas: Ctrl/Cmd+F or /. Searches identifier, label, alternate IDs; chips filter by sex, deceased/alive, isolated, birth year"
  - "Export: PNG or SVG, each with transparent-bg variant. PNG renders at 2× scale; full graph not just viewport"
  - "Background colour from the Styles tab is what non-transparent exports use"
---

## What you'll learn

- Every control in the **Styles** tab and what it does
- The available auto-layouts and what each one does
- How to export a graph as PNG or SVG, with or without a background

## The Styles tab

Open the right panel (`tune` icon in the toolbar) and switch to **Styles** for per-graph appearance controls. Every change takes effect immediately on the canvas, can be undone, and is saved with the graph.

![The Styles tab in the right panel: canvas background colour, node width, height, font size, border width and text max width sliders, fill, border, text and deceased colour pickers, next to the graph on the canvas.](/screenshots/web/workbench/wb-cb-styles-tab.png)

### Canvas

- **Background** — colour picker for the canvas background. Used as the default background for non-transparent exports.

### Node styles

Sliders, with the ranges shown:

| Control | Range | Notes |
|---|---|---|
| **Width** | 100–360 px (step 10) | The node's drawn width (nodes showing a [profile image](/web/workbench/catalog-builder/profile-images/#how-images-display) size to the image instead). |
| **Height** | 48–200 px (step 8) | The node's drawn height (same exception). |
| **Font size** | 8–24 px (step 1) | Label font size. |
| **Border width** | 0–6 px (step 0.5) | Set 0 to hide the border. |
| **Text max width** | 80–320 px (step 10) | Text wraps once it exceeds this width. |

Plus three colour pickers:

- **Fill** — node background colour.
- **Border** — node border colour.
- **Text** — label colour.

### Deceased variant

Separate controls for nodes flagged as deceased:

- **Deceased fill** — colour picker.
- **Deceased border** — colour picker.
- **Deceased opacity** — 0–1 slider (step 0.05).

Deceased nodes also get a **dagger marker** (`†`) prepended to their label automatically, and their birth–death range on the label.

### Edge styles

| Control | Options |
|---|---|
| **Edge curve** | *Straight*, *Bezier*, or *Bundled Bezier* (cytoscape `unbundled-bezier`, which bundles parallel edges between the same pair) |
| **Edge width** | 1–6 px slider (step 0.5) |
| **Mother color** | Colour picker — applied to `mother-of` and `father-of` edges |
| **Sibling color** | Colour picker — applied to `sibling-of` edges |
| **Assoc color** | Colour picker — applied to `mate-of`, `association`, and `often-seen-with` edges |

`often-seen-with` edges and edges marked [presumed](/web/workbench/catalog-builder/relationships/#presumed-relationships) are drawn dashed.

### Style actions

Two buttons at the bottom of the panel:

- **Apply to all graphs** — after a confirmation, saves the current graph's styles into every graph in the population, replacing their styles.
- **Reset** — returns to finwave's defaults for your current theme.

:::note
**Apply to all graphs** skips any graph that someone currently has open for editing (it's locked). The result notification says how many graphs were updated and names any that weren't — re-run it later to catch those.
:::

## Default styles

For reference, finwave's defaults are:

- **Dark theme**: dark canvas (`#262626`), white nodes with grey borders, grey edges.
- **Light theme**: white canvas, dark slate nodes with light text, grey edges.

Both use 180 × 72 px nodes, 12 px labels, Bundled Bezier edges at 1.5 px, Mother color `#64748b`, and Sibling / Assoc color `#94a3b8`. New graphs start with the defaults for the theme you're using.

## Layouts

Three auto-layouts are available from **Toolbar → Layout** or the canvas right-click menu:

| Layout | What it does |
|---|---|
| **Organise A-Z** | Grid layout (six columns) sorted by node label. Also on the toolbar's `grid_view` button. Useful for a clean reference view. |
| **Organise circle** | Circular layout — every node placed evenly around a circle. |
| Output of [Auto-Associate & Split](/web/workbench/catalog-builder/auto-associate-and-split/) | Per-matriline hierarchical layout, top-down by parentage. |

![Diagram comparing layouts: Organise A-Z puts nodes in a six-column grid sorted by label, Organise circle spaces them around a circle, and Auto-associate & split groups matrilines top-down by parentage; locked nodes are not moved.](/diagrams/workbench/wb-cb-layouts.svg)

For graphs organised into matrilines, **Layout → Collapse all groups** shrinks each matriline group to a badge with its member count, and **Expand all groups** restores them.

Plus three "view" actions that don't move nodes — they only change zoom and pan:

- **Fit all** (`O` or `0`) — frame every node on the canvas.
- **Fit largest** (`L`) — frame only the largest connected component (handy on graphs with disconnected fragments).
- **Focus deceased** (`D`) — zoom to deceased nodes, or fit all if no deceased nodes exist.

### Locking nodes against layout

Organise A-Z and Organise circle move every node *unless* it is locked. Lock a node from its right-click context menu (**Lock position**); it stays where you put it until you choose **Unlock position**.

## Find on canvas

Press `Ctrl/Cmd+F` or `/` to open the **Find** overlay above the canvas. Matching nodes are highlighted as you type and the canvas zooms to fit them. Search is matched against:

- **Identifier** (the catalog identifier).
- **Display label** (the rendered node text).
- **Alternate IDs** stored on the node.

Filter chips under the search box dim non-matching nodes: **♀ Female**, **♂ Male**, **Sex unknown**, **Deceased**, **Alive**, **Isolated** (no edges), and **YOB ≥** / **YOB ≤** birth-year bounds. See [Finding and filtering nodes](/web/workbench/catalog-builder/getting-around/#finding-and-filtering-nodes).

## Export

The toolbar's **Export** (`download`) button offers four options. The canvas right-click menu also has *Export PNG* and *Export SVG*.

| Item | Format | Background |
|---|---|---|
| Export PNG | PNG | Canvas background colour (from styles) |
| Export SVG | SVG | Canvas background colour |
| Export PNG (transparent bg) | PNG | Transparent |
| Export SVG (transparent bg) | SVG | Transparent |

All four export the **full** graph (not just the visible viewport). PNG exports render at 2× scale for sharpness and include any loaded profile images. The downloaded file is named after the graph (characters other than letters, digits, `.` and `-` become `_`).

:::tip[Choosing a format]
- **PNG** — best for slides, posters, print. Cleaner edges at large sizes thanks to the 2× rendering, but pixel-based.
- **SVG** — best for figures in publications you'll continue to edit (Adobe Illustrator, Inkscape). Vector-based; scales without loss.
- **Transparent variants** — use when you'll composite the graph onto a non-white background or another design.
:::

## Related

- [Profile Images](/web/workbench/catalog-builder/profile-images/) — image rendering interacts with node geometry.
- [Auto-Associate & Split](/web/workbench/catalog-builder/auto-associate-and-split/) — the third layout, by matriline.
- [Keyboard Shortcuts](/web/workbench/catalog-builder/keyboard-shortcuts/) — every shortcut listed in one place.
