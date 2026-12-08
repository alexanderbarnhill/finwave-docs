---
title: "Sighting Intelligence"
description: "Import and manage external sighting data from public databases like OBIS-SEAMAP, GBIF and OBIS"
sidebar:
  order: 7
quickRef:
  - "Where: population administration → Data Sources → Sighting Intelligence. Sections: Overview, Sightings, Map, Imports, Cross-References, Gap Analysis"
  - "Imports public sighting metadata as context — never as encounters, never images. Excluded from your stats and exports"
  - "Import sighting data: Upload CSV (OBIS-SEAMAP, GBIF or OBIS) or Sync GBIF + OBIS in the background"
  - "Syncs search ±10° around the population location; 'Choose taxon' picks the exact GBIF / OBIS taxon"
  - "Duplicates: same source record, or another source's record on the same day within 0.5 km"
  - "Each sighting is linked to the nearest finwave encounter within 25 km and ±1 day — never to an individual by proximity alone"
  - "Cross-references link an external individual ID (e.g. Happywhale) to a finwave individual; existing and future sightings follow"
  - "Gap analysis: external sightings with no finwave encounter nearby (±1 day, 5 km), by area and by month"
  - "Attribution and licence are kept per record; most data is CC BY-NC"
---

## What you'll learn

- What Sighting Intelligence is and why it matters
- How to import sighting data from OBIS-SEAMAP, GBIF and OBIS
- How external sightings are linked to your encounters and individuals
- How gap analysis highlights areas and periods your data does not cover

## What is Sighting Intelligence?

Sighting Intelligence (formerly the ESI Center) brings public cetacean sighting data from external databases into finwave as a **contextual overlay**. It answers the question: "What sightings of this species exist outside of what we have collected ourselves?"

External sightings are kept separate from your population's encounter data. They never become encounters and are not included in your statistics or exports. Instead, they provide geographic and temporal context that helps you understand coverage gaps and how your population moves beyond your own survey area.

:::note
External sighting data is metadata only -- dates, locations, species, group sizes, and observer names. No images are imported. Photographs remain on the source platform.
:::

![Sighting Intelligence imports OBIS-SEAMAP, GBIF and OBIS records, removes duplicates and keeps them as a separate layer that is matched to encounters, linked to individuals through cross-references, and compared in a gap analysis.](/diagrams/administration/adm-esi-pipeline.svg)

## Getting started

Open population administration → **Sighting Intelligence** (in the Data Sources group). Population administrators manage it. The rail has six sections:

| Section | What it shows |
|---|---|
| **Overview** | What needs attention, key facts, recent activity |
| **Sightings** | Every external sighting: date, location, group size, source, contributor, individual ID, and its finwave match |
| **Map** | finwave encounters, external sightings, and matched sightings on one map |
| **Imports** | Each import or sync with its status and imported, duplicate and skipped counts |
| **Cross-References** | Links between external individual IDs and your individuals |
| **Gap Analysis** | Where and when external sightings have no finwave encounter nearby |

![The Sighting Intelligence map showing finwave encounters, external sightings and matched sightings together over the Salish Sea.](/screenshots/web/administration/adm-esi-map.png)

The **Overview** lists anything that needs attention -- no search area (the population has no usable location), a taxon to confirm, or a last sync that failed or found nothing -- and facts such as species, taxon, search area, number of sightings and matches, date range, contributors and last import. **Activity** shows the latest syncs, imports and cross-references. While a sync runs, a progress card appears at the top.

## Importing data

Click the **Import sighting data** button in the top bar. The drawer offers:

### Upload a CSV

Download a CSV from the source (OBIS-SEAMAP is the main source for marine mammal sightings, including Happywhale datasets), choose its **Source** (OBIS-SEAMAP, GBIF or OBIS), optionally give a **Dataset Name**, and click **Upload CSV**.

### Sync from GBIF and OBIS

**Sync GBIF + OBIS** (or **Sync GBIF only** / **Sync OBIS only**) fetches occurrence records for the population's taxon in the background; you are notified when it finishes. The sync searches an area of ±10° around the population's location, so the population needs a usable location.

The progress card shows, per source, how many records were received, new, updated, duplicates and skipped, and lets you **Show log**. A sync that fails or finds nothing offers **Choose taxon**.

### Choosing the taxon

By default finwave matches the population's species to each database automatically. If that finds the wrong thing -- or nothing -- click **Choose taxon**, search by scientific or common name, and pick the taxon for each source (GBIF backbone key, OBIS/WoRMS AphiaID). Candidates show how many records they have in your area. **Go back to automatic matching** undoes the choice. This doesn't change the population's species.

### Duplicates

Every import is checked against existing records:

- A record already imported from the **same source** is a duplicate.
- A record from **another source** on the same date within 0.5 km of an existing one is a duplicate.
- Records at 0,0 coordinates are skipped.

The Imports section shows how many records each import added, flagged as duplicates, or skipped.

## Matching to your encounters

After each sync (or with **Re-run Auto-match** in the import drawer), every external sighting is linked to the nearest finwave encounter on the same day (±1 day) within 25 km. The **FW Match** column of Sightings shows the result.

A sighting is linked to an **individual** only when it carries an external individual ID that you have cross-referenced (below). Proximity to an encounter never names an individual, because encounters usually include several animals.

## Individual mapping

Some external datasets include individual identification codes -- for example, Happywhale assigns IDs to identified humpback whales. If your population tracks the same individuals, create **cross-references** that link the external ID to your finwave individual.

Open **Cross-References** and click **New cross-reference**. Enter the **External individual ID**, its **Source**, the finwave individual (identifier or nickname) and optional **Notes**, then **Create cross-reference**.

A cross-reference applies to sightings already imported and to future imports. **Remove cross-reference** unlinks those sightings again.

Cross-references enable:

- **Cross-reference** -- see which of your cataloged individuals also appear in external databases
- **Sighting enrichment** -- an individual's profile gains an **External** tab with its external sightings

:::tip
Start by cross-referencing your most frequently sighted individuals. Even a few links add a lot of value, because those individuals often appear across multiple datasets.
:::

## Gap analysis

The gap analysis compares your encounters with the external sighting layer. An external sighting counts as covered when a finwave encounter is nearby (±1 day, within 5 km).

![An encounter with a 5 km coverage circle and a 25 km matching circle: sightings inside 5 km on the same day count as covered, sightings within 25 km are linked but can still be gaps, and sightings farther away or on other days are gaps.](/diagrams/administration/adm-esi-radii.svg)

- **Coverage summary** -- external sightings, how many match an encounter, how many have no finwave encounter nearby, and the match rate.
- **Coverage by area** -- a grid of cells showing where external sightings have no finwave encounters. These are areas where your species is present but you are not surveying.
- **Coverage over time** -- months with external activity only, finwave activity only, or both. These may indicate seasonal movements you are missing.
- **Individual coverage gaps** -- gaps for individuals linked through cross-references.

Gap analysis helps prioritize survey effort and is valuable context for grant applications that need to justify expanding coverage.

## External sightings on individual profiles

When an individual has external sightings, its profile has an **External** tab with a summary, the external ID and source, and each sighting marked **Matched** or as a gap (no finwave encounter). Population members can see it; it never appears on public pages.

## What is not imported

- **No images** -- external sightings are metadata only
- **No encounters created** -- external records never become finwave encounters
- **No statistical mixing** -- external data is excluded from population statistics and exports
- **No automatic trust** -- external records are contextual references, not verified identifications ("Not photo-verified")

## Data licensing

External sighting data carries licensing obligations from the source platform. finwave stores the dataset, citation and licence for each record and shows attribution with external data. Most OBIS-SEAMAP data is **CC BY-NC**; GBIF records are often **CC BY**.

:::caution
If you use external sighting data in publications or grant applications, cite the original datasets according to their licence terms.
:::

## Related

- [Population Settings](/web/administration/population-settings/) -- general population configuration
- [Encounters](/web/core-concepts/encounters/) -- how finwave encounters differ from external sightings
- [Individual Profiles](/web/features/individuals/profiles/) -- where external sightings appear
