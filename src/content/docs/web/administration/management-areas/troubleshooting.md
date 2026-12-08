---
title: "Troubleshooting"
description: "Common issues with management areas and how to fix them."
sidebar:
  order: 5
quickRef:
  - "Code rejected: empty or contains chars outside [A-Z0-9-_] (spaces become dashes). Often DFO buffer fragments — safe to ignore"
  - "Geometry type error: feature is Point or Line. Filter source data; mapshaper.org can drop non-polygon features"
  - "Self-intersecting geometry: open in QGIS or mapshaper, run 'fix geometry' / 'snap to grid' / 'buffer 0', re-export"
  - "Encounter not auto-tagged: check for real GPS (lat=0,lon=0 = no GPS), Active layers, encounter inside a polygon, recompute job finished"
  - "Polygon in wrong place: source file is non-WGS84. Export from mapshaper as WGS84; for DFO ArcGIS REST append &outSR=4326"
  - "Recompute stuck: jobs processing >30 min are reset and retried automatically; subdivide via per-area recomputes"
  - "Code-already-exists during import: tick 'Overwrite existing areas with matching codes', or delete the existing area first"
  - "Polygon not on encounter map but tagged: layer is Active but Show on encounter map is off — turn that on"
  - "Drawn/edited areas spanning >5° lat or lon are rejected (not imports). Import large zones instead"
---

## "Code must be 1-32 chars matching `[A-Z0-9-_]`"

The most common import error. The feature's code resolved to either:

- An empty/whitespace-only string. Often the source data has buffer or edge fragments without labels (DFO ships ~100 of these alongside its real subareas). They're safe to ignore — they're just polygon padding, not actual zones.
- A string with characters outside the allowed set (slashes, asterisks, accents…). Lower-case letters are upper-cased and spaces become dashes, so those alone don't cause rejection.

The import error includes the property it read and the original value (`Resolved "…" from property [LABEL] = "…"`) so you can see exactly what was rejected. Either fix the source data or use a different **Code property** that has cleaner values.

## "Geometry must be Polygon or MultiPolygon (got …)"

The feature has a Point or Line geometry. The Import dialog only accepts polygon-shaped features. Filter your source data or open it in [mapshaper](https://mapshaper.org/) to drop non-polygon features.

## "Geometry is invalid (self-intersecting or malformed)"

The polygon has a topology issue — usually a vertex chain that crosses itself. Open the file in QGIS or mapshaper, run a "fix geometry" / "snap to grid" / "buffer 0" operation, then re-export and re-import.

## A new encounter wasn't auto-tagged

Check, in order:

1. Does the encounter have GPS? Encounters with a latitude or longitude of exactly 0 are treated as "no GPS" and aren't tagged. Open the encounter's location dialog and confirm it has real coordinates.
2. Does the population have any **Active** layers? On the layers list page, the Active toggle on each layer controls whether it contributes to assignment.
3. Does the encounter's GPS actually fall inside any polygon? Open the encounter detail page — the location map shows polygons for active+visible layers. If your encounter sits outside everything, that's expected behaviour.
4. If you just imported or edited a layer, the **recompute job** runs in the background. Check your jobs panel — assignments appear after the job finishes, not instantly.
5. If you turned a layer on after the encounter was saved, run **Recompute layer** on that layer (toggling Active does not recompute by itself).

![Checklist for an untagged encounter: real GPS, an active layer, a point inside a polygon, a finished recompute job, and a Recompute layer if the layer was activated later.](/diagrams/administration/adm-ma-untagged-checklist.svg)

## A polygon shows up but in the wrong place

Most likely the source file is in a non-WGS84 projection. Authoritative public datasets use WGS84 by default; if you're working with custom data, run it through mapshaper and explicitly export as WGS84.

If you're working with the DFO ArcGIS REST API, **append `&outSR=4326` to your query URL** to force WGS84. Without it you'll get Web Mercator coordinates (in metres), which finwave can't use as longitude/latitude — the import typically fails with "Import failed."

![WGS84 coordinates are degrees and import correctly; Web Mercator coordinates are millions of metres and fail, so reproject with mapshaper or request outSR=4326.](/diagrams/administration/adm-ma-projection.svg)

## Recompute job failed

Open the job from your jobs panel and look at the error. If it mentions a database error, report a problem so the finwave team can look at it.

Very large populations (hundreds of thousands of encounters) can make a population-wide recompute slow. A recompute that has been processing for more than 30 minutes is reset and retried automatically. If you keep hitting this, recompute one layer (**Recompute layer**) or one area (`⋮` → **Recompute encounters**) at a time instead of **Recompute all**.

## "Area code 'Y' already exists in this layer."

Codes are unique per layer. Either pick a different code or delete the existing area first.

During import the same problem shows as "Code already exists; set overwriteByCode=true to replace." It means a previous import (or manual creation) already added that code. Tick **Overwrite existing areas with matching codes** in the Import dialog to replace existing areas, or delete the layer and start fresh.

## Polygons don't render on the encounter map

Each layer has two independent toggles: **Active** (participate in assignment) and **Show on encounter map** (render on the per-encounter map overlay). A layer can be active but invisible on encounter maps — useful when you want assignment-driven analytics but don't want the encounter detail page cluttered.

If your polygon isn't showing up on a specific encounter:

1. Confirm the layer's **Show on encounter map** is on.
2. Confirm the encounter has GPS and that the GPS falls inside the polygon.
3. Confirm the layer's **Active** is on (and was on at the time the encounter was last created/updated). If the layer was inactive when the encounter was saved and is now active, run a **Recompute layer** to re-tag.
4. Confirm the row for that layer on the encounter page isn't hidden with its eye toggle (**Show on map**).

## I want to start over with a layer

Two options:

- **Refresh in place** — re-import with **Overwrite existing areas with matching codes** ticked. Existing areas with the same codes get replaced; new codes get added. Codes that don't appear in the new file are left alone (still in the layer).
- **Delete and recreate** — on the layer's card in the layers list, `⋮` → **Delete layer**. This cascades through every area in the layer plus their assignments. Then create a fresh layer and import.

Deleting a layer is irreversible. The confirmation tells you the area count and that encounter assignments tied to the layer will be cleared — read it before clicking through.

## A drawn or edited area is rejected as too large

"Geometry spans more than 5° in lat or lon…" — areas you create, draw or edit by hand must span no more than 5° of latitude or longitude (a guard against accidentally saving an entire ocean as one zone). The limit is a population setting with no control in the app; if you genuinely need larger zones, import them as GeoJSON (imports skip this check). Note that an area imported larger than the limit hits the same error if you later edit its geometry, metadata or description by hand.

## Coordinates look wrong after import

Longitude must be in `[-180, 180]` and latitude in `[-90, 90]`. If your source uses another projection (Web Mercator coordinates are in the millions of metres, not degrees), reproject it to WGS84 first — see "wrong place" above.
