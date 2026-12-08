---
title: "Importing GeoJSON"
description: "Walkthrough of the Import dialog: paste vs upload, property mappings, parent-code synthesis, overwrite behaviour."
sidebar:
  order: 3
quickRef:
  - "Two input modes: Paste (small files / one-offs) or Upload (.geojson / .json file)"
  - "Property overrides (all optional): Code property, Name property, Description property, Color property"
  - "Parent code property auto-wires sub-area hierarchy. Synthesizes missing parents by unioning their children's polygons"
  - "'Overwrite existing areas with matching codes' (off by default) replaces same-code areas, keeps their ID stable and re-activates them"
  - "Code rule: 1–32 chars matching [A-Z0-9-_] after upper-casing and spaces→dashes. Rejects show the original value"
  - "After import: layer-scoped recompute auto-queues (when anything was created or updated)"
  - "Result reports created / updated / skipped / errors. Skipped = duplicate codes only; each duplicate is also listed under errors"
  - "Import targets a specific layer — pick existing one or create a fresh layer first for an independent dataset"
---

## When to import

Import is the right path when you have a GeoJSON file from a public source (DFO, NOAA, BC Data Catalogue, etc.) or from a colleague. For drawing your own zones one at a time on a map, see [Drawing & editing](../drawing/).

## Open the dialog

1. From your population's administration page, click **Management Areas** in the sidebar.
2. Click a layer's **Manage areas** button (or **New layer** first if you're starting fresh — the import targets a specific layer).
3. On the canvas page (the per-layer view with the map), click **Import GeoJSON** in the top toolbar.

## The dialog

The dialog has two tabs at the top:

- **Paste** — drop the JSON straight into the textarea. Good for small files or one-off polygons.
- **Upload** — pick a `.geojson` or `.json` file from disk. Good for big files (hundreds of polygons).

Either way, finwave parses the input as you type/select and shows a confirmation just below: *"Ready to import 581 features."* If parsing fails you'll see "Invalid JSON." or "Expected a Feature or FeatureCollection." -- run the file through a JSON validator to find the problem.

![The Import GeoJSON dialog on the Upload tab with a file loaded and 'Ready to import 4 features.' confirmed, the Code, Name and Parent code properties set to LABEL, MANAGEMENT_AREA_NAME and MANAGEMENT_AREA, and the overwrite option.](/screenshots/web/administration/adm-ma-import-dialog.png)

## Property mappings

Below the parser status are optional override fields (each labelled "(optional)"):

| Field | What goes here |
|---|---|
| **Code property** | Name of the GeoJSON property that holds each feature's stable code. For DFO PFMAs use `LABEL`. Leave blank to use defaults: `code`, `id`, `PFMA_NAME`, `AREA_NAME`. |
| **Name property** | Property holding the human-readable name. For DFO use `MANAGEMENT_AREA_NAME`. Defaults: `name`, `NAME`, `AREA_NAME`. Falls back to the Code if missing. |
| **Description property** | Optional. Long-form description if your data has one. Defaults: `description`, `DESCRIPTION`. |
| **Color property** | Optional. A 6-char hex color (no leading `#`) per feature. Defaults: `color`, `fill`. If absent, finwave derives a color from the Code so areas read distinctly on the map. |

### Parent code property (sub-area wiring)

If your data has a property that names each zone's parent (like DFO's `MANAGEMENT_AREA`), put that in the **Parent code property** field.

When set, the importer:

1. Imports each feature as a child area.
2. Reads the parent code value (e.g. `28` for a feature whose `LABEL` is `28-1`).
3. If a parent area with that code already exists in this layer, links the child to it.
4. If no parent exists, **synthesizes** one — its geometry is the union of all children pointing at it, and its name defaults to its code (e.g. `Code = 28, Name = "28"`). You can rename synthesized parents afterwards from the layer's canvas page.

![When sub-areas name a parent code that doesn't exist, the importer creates the parent area from the union of its children's polygons.](/diagrams/administration/adm-ma-parent-synthesis.svg)

This is what gives you a clean two-level hierarchy from a single subarea-level file.

### Overwrite existing areas with matching codes

Off by default. With it off, importing a feature whose code already exists in this layer will **skip** that feature and add an entry to the result ("Code already exists; set overwriteByCode=true to replace.").

Turn it on when you're refreshing a layer with a newer version of the same dataset. The importer will replace the existing area's name, description, color, and geometry with the new values, while keeping the area's database ID stable (so encounter assignments don't lose history). An overwritten area that had been deleted (inactive) becomes active again.

## After import

Under **Import complete** the importer reports four counts:

- **created** — new areas added to the layer.
- **updated** — existing areas replaced (only if you ticked the overwrite option).
- **skipped** — features with a code that already exists in the layer (when overwrite is off). Each is also listed under errors.
- **errors** — features that couldn't be imported, each shown as `#<feature number> (<code>): reason`. Common reasons:
  - "Code must be 1-32 chars matching `[A-Z0-9-_]`" followed by `Resolved "…" from property [...] = "…"` — usually an empty label or a code with disallowed characters (slashes, accents…). Fix in the source file or use a different code property override.
  - "Geometry must be Polygon or MultiPolygon (got Point)" — your data has Points or Lines mixed in. Filter the source.
  - "Geometry is empty."
  - "Geometry is invalid (self-intersecting or malformed)" — the publisher's polygon has a topology issue. Open in QGIS or mapshaper to inspect.

![For each feature the importer reports an error, creates a new area, skips an existing code, or updates it when overwrite is on, then queues a layer recompute if anything changed.](/diagrams/administration/adm-ma-import-outcomes.svg)

When an import creates or updates at least one area, finwave automatically queues a **layer-scoped recompute** to re-tag the population's encounters against the layer. You'll see the job in your jobs panel.

The bounding-box span check that applies when drawing or editing a single area (see [Troubleshooting](../troubleshooting/)) does not apply to imports.

## Importing into an existing layer vs creating a new one

The import endpoint always targets a specific layer. The two paths to get there:

- **Add to an existing layer**: open the layer's canvas page → **Import GeoJSON**. The new features are added (or merged via overwrite) into that layer.
- **Make a new layer for this dataset**: from the layers list, click **New layer**, fill in the **Layer name** (`DFO PFMAs 2024`) and **Source** (`DFO`), optionally a color and description, choose **Active** and **Show polygon on encounter detail map**, and click **Create**. Then open the empty layer and import.

Use a fresh layer when the dataset is independent (DFO vs internal). Reuse an existing layer when you're refreshing or extending the same dataset.
