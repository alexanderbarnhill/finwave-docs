---
title: "Ensure Individuals"
description: "Creating missing individuals on finwave before syncing encounters"
sidebar:
  order: 4
quickRef:
  - "Creates any individual named in a manifest's syncable encounters that isn't on finwave yet"
  - "Run it from Sync → ⋮ → Ensure individuals, or with Ensure in the sync preview's pre-flight checks"
  - "Optional: individuals not on finwave are otherwise created with the encounters during sync"
  - "Progress: 'Ensuring individuals on finwave: 12 of 45, <ID>'. Result: total, already existed, created, failed"
  - "Safe to re-run; existing individuals are left unchanged"
  - "Needs a valid sync key"
  - "Resync individuals only (⋮, after a sync) adds animals to encounters already on finwave without re-uploading images"
---

In this guide you will learn:

- What Ensure individuals does
- When it is useful
- How to read the result
- How to add animals to encounters that are already synced

## What it does

Ensure individuals goes through the encounters in a manifest that can sync, collects every individual identifier they name, and creates on finwave any that the population catalog doesn't have yet. Existing individuals are left unchanged.

It is optional. Individuals that are not on finwave yet are also created with their encounters during sync. Running Ensure first lets you see and fix any failures before uploading.

![Ensure individuals collects identifiers from syncable encounters and creates the ones missing from the catalog, reporting existing, created and failed counts.](/diagrams/desktop/desk-ensure-individuals-flow.svg)

## When to run it

The sync preview's pre-flight check **Individuals exist on finwave** tells you how many individuals are already in the catalog and how many are not on finwave yet, with an **Ensure** button. You can also run it any time from the manifest row on the Sync page: **⋮ → Ensure individuals**.

Re-running is safe. It is useful again after you add identifiers to the manifest.

## Reading the result

While it runs, the manifest row shows progress, for example `Ensuring individuals on finwave: 12 of 45, M015`. When it finishes, it shows a summary:

- the total number of individuals
- how many **already existed**
- how many were **created**
- how many **failed**, with the first few error messages

:::caution
Ensure individuals needs a valid sync key. If it is unavailable, check **Settings → Account → Sync key**. See [Sync Configuration](/desktop/sync/configuration/).
:::

## Adding animals to synced encounters

If you synced a manifest and later added or corrected individuals, use **⋮ → Resync individuals only** on the manifest row. It updates the individuals on encounters that are already on finwave without re-uploading their images.

## Related

- [How Sync Works](/desktop/sync/how-sync-works/) -- the full sync pipeline
- [Individuals and the Catalog](/desktop/discovery/individual-resolution/) -- matching identifiers before approval
- [Sync Configuration](/desktop/sync/configuration/) -- the sync key
