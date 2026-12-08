---
title: "Individuals and the Catalog"
description: "Match identifiers in your data to the population catalog, import catalog IDs and handle ID variants"
sidebar:
  order: 5
quickRef:
  - "Individuals tab: every identifier found in folder names, file names and spreadsheets, checked against the population catalog"
  - "Only identifiers that match the catalog are attached to encounters, except alias-rule variants (created on sync)"
  - "Matching ignores case and zero-padding (M15 = M015) and also checks alternate IDs"
  - "Unmatched identifier: Map to… an existing animal (this manifest only) or Add to catalog"
  - "Import catalog IDs: paste a list of identifiers (one per line or comma-separated) to add them with no photos; the preview re-runs"
  - "Identifier alias rules collapse variants like ML001 / MR001 to M001 and record the side (L/R)"
  - "Multi-animal filenames ('Pointer and Barrette ID') record every named individual"
  - "Optional checklist item: unmatched identifiers don't block approval"
---

In this guide you will learn:

- How finlaunch recognizes individual identifiers
- How identifiers are matched to the population catalog
- How to fix unmatched identifiers
- How identifier alias rules work

## How identifiers are found

During the manifest preview, finlaunch looks for individual identifiers in folder names, file names and spreadsheets, using the population's identifier format (identifier verification) and its identifier alias rules. It also understands common filename conventions for photos of several animals, such as "Pointer and Barrette ID" or "Railroad ID(left) Pointer (right)", and records every named individual. Capture years, single characters and filler words are not treated as identifiers.

When a photo is filed under a folder for one individual (for example a `Catalogued/WA009` folder), finlaunch derives that individual from the folder. Only the derived identifier is sent at sync, never the local path.

## Matching against the catalog

Identifiers are checked against the population's catalog on finwave. A match ignores upper and lower case and zero-padding (`M15` matches `M015`), and also checks each animal's alternate IDs. Only identifiers that match an animal in the catalog are attached to encounters. This keeps free text in metadata (for example words from an IPTC caption) from turning into animals. The one exception is an identifier that matches one of the population's [identifier alias rules](#identifier-alias-rules): see below.

![Identifiers from folders, file names and spreadsheets are normalized, checked against the population catalog, and either matched or, if unmatched, mapped, added to the catalog or left off.](/diagrams/desktop/desk-indiv-matching-pipeline.svg)

## The Individuals tab

Open the manifest page and choose **Individuals**. The summary shows how many identifiers match the catalog and how many animals the catalog has. Each identifier shows how many encounters use it and its match:

- **In the catalog** -- an exact match.
- **In the catalog, via an alternate ID** -- matched an animal's alternate ID.
- **Corrected to …** -- matched after normalizing case or zero-padding.
- **Not in the catalog, left off on sync** -- no match.

For an unmatched identifier:

- **Map to…** resolves it to an animal already in the catalog, for this manifest only. Use it for typos and local nicknames.
- **Add to catalog** creates the animal in the population catalog.

![The Individuals tab: identifiers with their catalog match status and the Map to and Add to catalog actions for an unmatched one.](/screenshots/desktop/discovery/desk-indiv-tab.png)

The approval checklist item **Individual identifiers match the catalog** is optional: unmatched identifiers don't stop you approving, they are just left off the encounters.

## Importing catalog IDs

If the population's catalog is empty or incomplete (common when you onboard a catalog for the first time), click **Import catalog IDs**, paste the identifiers (one per line, comma-separated, or a pasted column) and click **Import to catalog**. They are added to the catalog without photos; identifiers that already exist are left unchanged. Large lists are sent in batches with an "Importing N of M" progress line. The result shows how many were sent, created, already present and failed, with the reason for each failure. The preview then re-runs so the new animals match.

## Identifier alias rules

Some populations label left and right photos with variants of the catalog ID, for example `ML001` and `MR001` for animal `M001`. Identifier alias rules collapse such variants to the catalog animal and record which side the photo shows. Variants are recognized directly in filenames and metadata.

A variant is the only kind of identifier that is attached to encounters when its base animal is not in the catalog yet: because it matches an alias rule it can't be free text, so the catalog check is skipped. The encounter carries the base identifier (`M001`), and finwave creates that animal when the encounter syncs, marked for review (if it fails the population's identifier format, it is skipped). On the Individuals tab such an identifier is still listed as **Not in the catalog, left off on sync**; use **Add to catalog** to create it before syncing instead. All other identifiers must match the catalog to be attached.

Alias rules are set per population and shared with the web app's population settings. In finlaunch, open **Sources & rules** on the manifest page to view and test them, and to save changes (population administrator or professional role needed).

## Adding individuals to one encounter

To add an animal to a single encounter, open the encounter editor and add it from the population catalog. Only animals in the catalog can be added; add missing ones on the Individuals tab first. After approval you can also edit individuals per encounter in the [pre-sync review](/desktop/onboarding/pre-sync-review/#editing-known-individuals).

## Related

- [Manifest Editing](/desktop/discovery/manifest-editing/) -- the manifest page and checklist
- [Ensure Individuals](/desktop/onboarding/pre-training/) -- create missing animals on finwave before syncing
- [Manifesting](/desktop/discovery/manifesting/) -- how encounters are built
