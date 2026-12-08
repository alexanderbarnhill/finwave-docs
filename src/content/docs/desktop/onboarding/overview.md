---
title: "Onboarding Overview"
description: "The end-to-end pipeline for getting your image archive into finwave with finlaunch"
sidebar:
  order: 1
quickRef:
  - "Pipeline: Scan → Discover → Manifest (review + approve) → Sync"
  - "Two source types: local folders (read on your machine) and Azure Blob Storage (scanned by a finwave cloud worker)"
  - "Azure-sourced images are copied server side at sync; they never pass through your computer"
  - "Approving prepares the encounters for sync; the pre-sync review lets you adjust them one by one"
  - "Every stage is saved locally; close finlaunch at any point and pick up where you left off"
  - "Interrupted or paused syncs resume with what isn't on finwave yet; nothing is duplicated"
---

In this guide you will learn:

- The stages of onboarding with finlaunch
- What you do at each stage
- How local and cloud-stored data are handled differently

## What onboarding does

Onboarding gets an existing photo archive into finwave. finlaunch reads your files, groups photos into encounters, helps you fix what's missing, and uploads the approved encounters to finwave, where they are processed like any other upload.

## The pipeline

![Onboarding pipeline: scan and discover, build and review the manifest, approve, optionally adjust in the pre-sync review, sync, then finwave ingests and analyses.](/diagrams/desktop/desk-onb-pipeline.svg)

### 1. Scan and discover

Create a scan for a population, add local folders or Azure blob locations, and run it. Discovery then reads EXIF and IPTC metadata, spreadsheets and folder names.

[Learn more about Discovery](/desktop/discovery/discovery/)

### 2. Build and review the manifest

Generate a manifest. finlaunch groups photos into encounters and fills in date, location, photographer and individuals from the most trusted source. On the manifest page you:

- map photographer names to finwave users
- match identifiers to the population catalog
- fill in missing locations and coordinates
- check organizations and licenses
- review low-confidence encounters

The approval checklist shows what is left.

[Learn more about Manifesting](/desktop/discovery/manifesting/)

### 3. Approve

Choose which encounters to include and approve the manifest. Encounters missing a photographer, date or location, or assigned to an organization their photographer is not in, are held back automatically. Approving prepares the encounters for sync; nothing is uploaded yet. If you want to adjust encounters one by one after approval (licenses, organizations, individuals, approve or deny), use the pre-sync review.

[Learn more about Pre-Sync Review](/desktop/onboarding/pre-sync-review/)

### 4. Sync

On the Sync page, preview the sync, check the pre-flight checks and start it. The sync engine:

- registers the manifest with finwave
- checks which photographers you may submit encounters for
- creates encounters (reusing any that already exist), oldest first
- uploads images directly to finwave's cloud storage, or copies them server side for Azure sources
- retries transient failures and reports anything that still fails

finwave then ingests and analyzes the images. The Sync page's **Pipeline** view shows how far each image has got.

[Learn more about Sync](/desktop/sync/how-sync-works/)

## Resumability

Each stage saves its state locally:

- **Scans and discovery results** stay in the local database.
- **Manifests** are saved as you edit them, with every version kept.
- **Prepared encounters** persist across sessions.
- **Syncs** can be paused and resumed. An interrupted sync continues with the encounters and images that are not on finwave yet; encounters an earlier run created are reused, not duplicated.

## Local vs. cloud data

| | Local folders | Azure Blob Storage |
|---|---|---|
| Scan and discovery | On your machine | finwave cloud worker; large containers can take hours |
| Metadata read | Full EXIF/IPTC | Image headers (first 128 KB of each file) |
| Upload at sync | finlaunch uploads each image to finwave's storage | finwave copies each image server side; no image data crosses your network |

![Local folders are scanned on your computer and uploaded by finlaunch; Azure sources are scanned by a finwave cloud worker and copied server side.](/diagrams/desktop/desk-onb-local-vs-cloud.svg)

:::tip
For large archives already in Azure, the cloud path avoids downloading and re-uploading every image.
:::

## Related

- [Azure Blob Storage](/desktop/onboarding/azure-storage/) -- connecting cloud storage
- [Ensure Individuals](/desktop/onboarding/pre-training/) -- creating missing animals before sync
- [Upload Process](/desktop/onboarding/upload-process/) -- technical upload details
- [Getting Help](/desktop/getting-started/getting-help/) -- support and diagnostics
