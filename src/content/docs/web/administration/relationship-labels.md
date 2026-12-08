---
title: "Relationship Labels"
description: "Customise how the six catalog relationship types display in your population"
sidebar:
  order: 10
quickRef:
  - "Per-population display labels for the six relationship types — vocabulary changes only, never structural"
  - "Internal type ids (mother-of, father-of, sibling-of, mate-of, association, often-seen-with) stay stable across populations"
  - "Where: population administration → Settings → Relationship Labels (Annotation group). Population administrators"
  - "Table: Label (override or default), Type, Shown. Click a row → drawer: Label (max 60 chars) → Save label, or Use default"
  - "Each save applies immediately. An empty label clears the override"
  - "Reset all to defaults (top bar) asks first, then saves at once"
  - "Affects: profile Relations headings, SNA kinship legend, catalog comparison and recovered-relationships list"
  - "Does NOT affect: Population Graphs (catalog editor), stored data, exports, API, cross-population analyses"
---

## What you'll learn

- Why per-population display labels exist and what they don't change
- How to override the default labels for one of the six relationship types
- Where customised labels surface in the app
- Why internal type ids stay stable across populations

## Why labels are population-scoped

Different populations carry different cetological conventions with them. A "mother-of" edge in a killer whale catalog might read more naturally as "Mother of" or "Dam of" depending on the field's convention; harbor seal researchers might prefer "Pup of"; some teams treat "Often seen with" as "Travel companion" because that's the framing in their published work.

The six [Catalog Builder](/web/workbench/catalog-builder/) relationship types are stable across the platform — that's what lets cross-population analyses, [comparison snapshots](/web/workbench/analyses/sna-catalog-compare/#comparison-snapshots), and the API surface keep working regardless of vocabulary choice. What's locally customisable is the *display label* — the right-hand side of `mother-of` → "Mother of".

| Internal type *(stable)* | Default label | Where the label appears |
|---|---|---|
| `mother-of` | Mother of | [Profile Relations headings](/web/features/individuals/profiles/#relationships-catalog-driven), SNA kinship legend, catalog comparison |
| `father-of` | Father of | Same |
| `sibling-of` | Sibling | Same |
| `mate-of` | Mate | Same |
| `association` | Association | Same (soft type) |
| `often-seen-with` | Often seen with | Same (soft type) |

![Two populations share the same stable relationship type ids in their data and comparisons, while each shows its own display labels on profiles and in the social network legend.](/diagrams/administration/adm-rellabels-layers.svg)

## Editing labels

Open population administration → **Settings** → **Relationship Labels** (Annotation group).

The table has one row per type:

- **Label** -- your label, or the platform default marked "Default".
- **Type** -- the internal type id, which is what exports, the API, comparison snapshots and cross-population analyses use.
- **Shown** -- where the label appears.

![The Relationship Labels settings table listing the six types with their labels, and the Label for mother-of drawer open with a custom label typed in.](/screenshots/web/administration/adm-rellabels-table.png)

Click a row to open **Label for *type***. Type a **Label** (up to 60 characters) and click **Save label**; the change applies immediately. Leave the field empty -- or click **Use default** -- to go back to the platform default.

**Reset all to defaults** in the top bar (enabled when any override exists) asks "Reset all labels?" and then restores all six defaults at once.

## What the customisation affects

Customised labels render wherever finwave shows the *display* form of a relationship:

- **Individual profiles** -- the bucket headings of the **Relations** tab.
- **Analysis › Social network** -- the kinship overlay legend, the [catalog comparison](/web/workbench/analyses/sna-catalog-compare/) and its list of recovered relationships.

Labels do **not** affect:

- **Population Graphs** (the Catalog Builder), which uses the standard labels.
- The catalog graph's stored data — the underlying type id is what's persisted.
- Comparison snapshots, exports, the API, or any analytical comparison.

This separation means your customised vocabulary is purely a presentation layer: a population renaming `mate-of` to "Pair-bond" doesn't break a comparison study with another population that uses the platform default. The data stays interoperable; the words don't have to.

## Bucket headings on profiles

The Relations tab applies two cosmetic transforms when it uses a label as a bucket heading:

- A trailing `" of"` is stripped for mother, father, sibling and mate -- `"Mother of"` becomes `"Mother"`, because the bucket lists the *partner* of that relationship.
- An `"s"` is appended for the **sibling** and **association** buckets, which usually hold several rows, when the label doesn't already end in `s`.

Custom labels go through the same transforms: `"Calf of"` → `"Calf"`; `"Half-sib"` → `"Half-sibs"`; `"Pair-bond"` stays `"Pair-bond"` (the mate bucket is not pluralised).

## Related

- [Catalog Builder](/web/workbench/catalog-builder/) — where the relationships these labels describe come from
- [Individual Profiles](/web/features/individuals/profiles/) — the page these labels primarily render on
- [Catalog vs SNA](/web/workbench/analyses/sna-catalog-compare/) — uses display labels in its overlay legend and validation report
