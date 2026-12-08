---
title: "Concepts: layers, areas, sub-areas"
description: "How management areas are structured, how the assignment tie-breaker works, and what the per-layer toggles do."
sidebar:
  order: 1
quickRef:
  - "Layer = versioned zone set from one source. Has Active toggle (assigns) and Show on encounter map (renders) — independent"
  - "Area = one polygon in a layer. Codes unique per layer; same code in different layers = no conflict"
  - "Sub-area = an area whose parent is another area. Parent and child must be in the same layer; depth is unbounded"
  - "Geometry is WGS84 lon/lat. Polygon or MultiPolygon (split-by-water zones)"
  - "Assignment algorithm: per active layer, find all containing polygons, pick smallest km². 0 or 1 per layer"
  - "Polygon edits trigger area-scoped recompute. Layer-level edits trigger layer-scoped recompute. Recompute all sweeps everything"
  - "Recomputes run in background — appear in user's job menu. Old assignments aren't auto-updated row by row"
  - "Encounter detail map shows polygons for layers that are both Active AND Show on encounter map"
---

## Layers

A **layer** is a named, versioned collection of zones from one source. Think of layers as independent tracings on transparent sheets, stacked over your study area. The DFO sheet has its 600-odd subareas; the NOAA sheet has its stocks; your internal sheet has whatever zones you defined.

Each layer has:

- A **name** (`DFO Pacific Fisheries Management Areas 2024`) and an optional **source label** (`DFO`, `NOAA`, `Internal`, anything you want).
- A **color** that applies to every area in it by default — areas can override.
- Two independent toggles:
  - **Active** — when on, this layer participates in encounter assignment. When off, it is excluded from new assignments and from the encounter detail map. Existing tags are not removed right away, but an encounter loses this layer's tag the next time it is saved, and **Recompute all** clears the layer's tags everywhere.
  - **Show on encounter map** — when on, this layer's polygons render on the per-encounter map (in the encounter sidebar). Independent from Active so you can keep a layer assigning silently in the background without cluttering per-encounter views.

Multiple layers can be active in the same population at once, and they're allowed to overlap. An encounter that falls inside polygons from three active layers ends up with three assignments, one per layer.

## Areas

An **area** is one polygon inside a layer. Each area has:

- A **Code** — a short stable identifier (e.g. `28`, `PFMA-19`, `INTERNAL-A`). Codes are unique per layer, so the same code can appear in two different layers without conflict.
- A **Name** — the human-readable label (`Subarea 28-1`, `Strait of Georgia North`).
- A **Geometry** — the polygon itself, in WGS84 (longitude/latitude). Areas can be a single Polygon or a MultiPolygon (for zones split by water etc.).
- A **Color** — overrides the layer default. Used both on the canvas and on the encounter map.
- **Active** — deleting an area sets this to false and clears its encounter assignments. The area stays in the layer as inactive: use **Show inactive** in the area list and **Edit metadata** → Active to bring it back. Its sub-areas are not deleted with it.

## Sub-areas (parent / child)

An area can point at another area as its **parent**, forming a tree. DFO publishes Subarea 28-1 as a child of Area 28; your internal zone might split into Region A, Region B, etc.

The hierarchy is **per-layer** — parents and children must live in the same layer. This keeps the model simple and the UI predictable.

![A population holds layers, each layer holds areas, and areas can have sub-areas within the same layer, such as Area 28 with sub-areas 28-1 and 28-2.](/diagrams/administration/adm-ma-hierarchy.svg)

In practice DFO uses one level (Area → Subarea); finwave allows deeper nesting if some scheme needs it. Sub-area rows can be expanded and collapsed in the area list (**Expand all** / **Collapse all**).

## How assignment works

When an encounter is created or saved, finwave runs this for every active layer in the population:

1. Take the encounter's GPS as a point in WGS84.
2. Find all active polygons in this layer whose geometry contains the point.
3. Pick the one with the **smallest area in km²** — this naturally surfaces the most-specific subarea when an encounter sits inside both a parent and a child.
4. Record one assignment row: `(encounter, layer, area)`.

So an encounter that falls inside `Area 28` *and* its `Subarea 28-1` ends up tagged with `28-1` (smaller). An encounter that falls inside `Area 28` only ends up tagged with `28`.

![Assignment picks the smallest containing area: an encounter inside sub-area 28-1 is tagged 28-1, one inside only Area 28 is tagged 28, and one outside gets no tag from that layer.](/diagrams/administration/adm-ma-smallest-wins.svg)

Each layer contributes 0 or 1 assignments — never more than one per layer. The encounter detail page surfaces all assignments simultaneously.

### Re-running assignment

When polygons change (you edit a vertex, add a new area, import a fresh layer), existing encounters' assignments aren't auto-updated row by row. Instead:

- **Per-area edits** (geometry, metadata, or the description in the area drawer) trigger a recompute job scoped to that area. You can also queue one from an area's `⋮` menu → **Recompute encounters**.
- **Import** and the **Recompute layer** button on a layer's canvas page trigger a layer-scoped recompute.
- The **Recompute all** button on the layers list does a population-wide sweep across every active layer.

Toggling a layer's Active or Show on encounter map setting does not queue a recompute on its own.

Recompute jobs run in the background; their progress and results show up in the user's job menu.

## What encounters see

When you open an encounter page, the location section lists one row per layer that tagged the encounter: the row's label is the layer name and its value is `code — name`. If the assigned area is a sub-area, its parent is listed too, marked "(parent)", with the sub-area indented beneath it. Each row has an eye toggle (**Show on map** / **Hide from map**), and polygons are drawn on the encounter map in the layer's color.

Only layers that are both **Active** and **Show on encounter map** appear here. A layer that is active but has **Show on encounter map** off still tags the encounter behind the scenes, but the encounter page shows no location row, no eye toggle and no polygon for it. The eye toggle only hides or shows a visible layer's polygon on that page; it doesn't change the layer setting.

![The two layer toggles: an active, visible layer tags encounters and draws on the encounter map; an active hidden layer tags silently; an inactive layer neither tags nor draws.](/diagrams/administration/adm-ma-toggles.svg)

## The overlap viewer

**Overlap viewer** on the layers page opens the **Layer overlap viewer**: every layer drawn on one map, with a checkbox per layer (and **Show all** / **Hide all**) so you can check how boundaries from different sources line up. An area's details drawer on the canvas page also lists **Overlaps with other layers** with the shared percentage and km²; click one to jump to that layer.
