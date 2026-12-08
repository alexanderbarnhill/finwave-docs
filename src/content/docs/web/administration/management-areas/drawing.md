---
title: "Drawing & editing on the map"
description: "How to create new polygons by clicking, edit existing geometry by dragging vertices, and hand-paste GeoJSON for surgical changes."
sidebar:
  order: 4
quickRef:
  - "Use Draw when you have ≤dozens of zones not in any public dataset; use Import for big authoritative datasets"
  - "Toolbar: Recompute layer, Draw new area (click points), New area (paste GeoJSON), Show all encounters, Import GeoJSON"
  - "Drawing: click each corner, click the first vertex again to close, then fill in the New management area dialog"
  - "Editing geometry: list-row ⋮ → Edit geometry. Drag vertices to move; drag midpoint markers to insert new vertices"
  - "Only one polygon edit at a time — list-row Edit is disabled while another edit is in progress"
  - "Edit metadata (code/name/color/parent/active) doesn't touch geometry — separate dialog, faster than draw/save"
  - "Parent dropdown excludes self and descendants — can't accidentally create a cycle"
  - "Geometry must be valid (no self-intersections), Polygon or MultiPolygon, WGS84, and span ≤5° (default). Save triggers recompute"
  - "Click an area (list or map) for its details drawer: size, encounters, parent, status, description, overlaps with other layers"
---

## When to draw

Drawing is the right path when:

- You have a small number of zones (one to maybe a dozen) that don't exist in any public dataset.
- You want to define an internal study area that follows your group's conventions.
- You're iterating on an experimental boundary and don't want to round-trip through QGIS or shapefiles.

For dozens of zones from an authoritative dataset (DFO, NOAA), [Importing](../importing/) is much faster.

## Where the tools live

Open your population's administration → **Management Areas** (Analysis & ML) → click a layer's **Manage areas** button. You're now on the per-layer canvas page: a list of areas on the left, a map on the right.

The toolbar at the top of the page has these buttons (when no edit is in progress):

- **Recompute layer** — re-tags the population's encounters against this layer.
- **Draw new area** — enters polygon-draw mode on the map.
- **New area** — opens the create dialog without drawing first; you'll paste GeoJSON for the geometry.
- **Show all encounters** / **Hide all encounters** — pins every encounter in the layer on the map.
- **Import GeoJSON** — bulk import from a file (see [Importing](../importing/)).

The area list has **Expand all** / **Collapse all** for sub-areas and **Show inactive** / **Hide inactive** for deleted areas.

![The per-layer canvas page for the DFO areas layer: the area list with Area 28 expanded to show its sub-areas 28-1 to 28-5 on the left, the layer's polygons on the map, and the toolbar with Recompute layer, Draw new area, New area, Show all encounters and Import GeoJSON.](/screenshots/web/administration/adm-ma-canvas.png)

## Drawing a new polygon

1. Click **Draw new area**. **Draw new area** and **New area** are replaced by a red **Cancel drawing** button; the other toolbar buttons stay.
2. On the map, click each corner of your polygon in order. Each click drops a vertex.
3. Click the first vertex again to close the polygon. The map won't let you draw edges that cross each other.
4. The **New management area** dialog opens with the geometry pre-filled.
5. Fill in **Code** (upper-cased automatically), **Name**, optionally Description / Color / **Parent area** (or "— none (top-level) —"), and click **Create**.

The polygon appears on the map in its layer's color. An assignment recompute fires automatically — encounters whose GPS now falls inside this polygon get tagged.

You can hit **Cancel drawing** at any time before closing the polygon to discard the in-progress shape.

## Editing an existing polygon's vertices

1. In the area list (left sidebar), find the area you want to reshape.
2. Click its `⋮` menu → **Edit geometry**.
3. In the toolbar, **Draw new area** and **New area** are replaced by a banner reading "Editing geometry — drag vertices, then save" with **Cancel** and **Save geometry** buttons. **Recompute layer**, **Show all encounters** and **Import GeoJSON** stay beside it.
4. The polygon now shows draggable handles at every vertex, plus midpoint markers between them. Drag a vertex to move it; drag a midpoint to insert a new vertex there.
5. When you're happy, click **Save geometry**. The polygon is updated and an assignment recompute fires.
6. **Cancel** discards the in-flight edit and restores the polygon to whatever was on disk.

![Editing a polygon's geometry: draggable vertex handles and midpoint markers on the CORE area, and the toolbar banner 'Editing geometry — drag vertices, then save' with Cancel and Save geometry.](/screenshots/web/administration/adm-ma-edit-geometry.png)

You can only edit one polygon at a time. The list-row menu's Edit geometry option is disabled while another edit (or a draw) is in progress, and selecting another area tells you to "Finish editing geometry first — Save or Cancel in the toolbar."

## Editing the metadata (no geometry change)

For everything that *isn't* the polygon — code, name, color, parent area, active flag — use the area's `⋮` menu → **Edit metadata**. The dialog leaves geometry alone and is faster than going through draw/save.

The Parent area dropdown is filtered to other areas in this same layer, with self and any descendants excluded — you can't accidentally make a cycle.

## Pasting raw GeoJSON for surgical changes

The create dialog (opened by **New area**) has a **Geometry (GeoJSON)** textarea where you can paste a Polygon or MultiPolygon GeoJSON object (or a Feature wrapping one) directly. Use this when:

- You have geometry from another tool (QGIS, mapshaper, custom script) and want it without re-drawing.
- You want to base a new polygon on an existing one — go to the canvas, hit Edit geometry on the source, copy the GeoJSON from the API response (use the browser dev tools), make your tweak in a text editor, paste into Create.

Geometry must be valid (no self-intersections), be Polygon or MultiPolygon, and use WGS84 coordinates. The dialog rejects invalid input ("Invalid JSON.", "Geometry must be a Polygon or MultiPolygon.", "Geometry is required.").

Areas you create, draw or edit by hand must also span no more than 5° of latitude or longitude (a guard against accidentally saving a whole ocean as one zone). Larger zones should be imported; the span check does not apply to imports.

## Map controls

- **Zoom** — mouse wheel, or `+`/`–` buttons in the corner. Zoom range is `2` to `19`.
- **Pan** — click and drag.
- **Click a polygon or a list row** — zooms to that area and opens its details drawer.

## The area details drawer

Selecting an area opens a drawer with:

- **Overview** — size, number of encounters (with a **View encounters** link to the encounters page filtered to this area), parent area, status (Active/Inactive), created and updated dates.
- **Description** — editable in place; **Save changes** stores it.
- **Encounters** — the encounters tagged with this area, each with **Open encounter**.
- **Overlaps with other layers** — areas from other layers that overlap this one, with the shared percentage and km². Click one to open that layer.

The row's `⋮` menu has **Edit metadata**, **Edit geometry**, **Recompute encounters** (queue a recompute for just this area) and **Delete**.

The basemap is the same one used on the encounter map view — ArcGIS World Ocean Base for low zoom, World Imagery for high zoom.
