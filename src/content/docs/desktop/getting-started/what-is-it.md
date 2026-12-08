---
title: "What Is the Desktop Client?"
description: "What finlaunch does, how it relates to the web app, and the onboarding workflow"
sidebar:
  order: 1
quickRef:
  - "finlaunch is finwave's desktop app for bulk-onboarding photo archives from local drives or Azure Blob Storage"
  - "Workflow: Scan → Discover → Manifest (review, resolve, approve) → Sync. Every stage ships in finlaunch 1.0"
  - "Scans and discovery run on your machine. Images are only uploaded when you start a sync from the Sync page"
  - "Sign in with your web app account. finlaunch access is switched on per account; request it in the app"
  - "Organized by population: the sidebar lists your populations with their scans and manifests"
  - "Encounters are submitted under each photographer's finwave account; submitting for others needs the contributor proxy role"
  - "Built on Tauri (Rust + system webview + Angular). Local data is kept in an encrypted SQLite database"
---

In this guide you will learn:

- What finlaunch is and when to use it instead of the web app
- The stages of the onboarding workflow
- What stays on your machine and what is sent to finwave
- What your finwave account needs before you can sync

## An onboarding tool, not "finwave on the desktop"

finlaunch is the bulk-data onboarding tool for finwave. Research groups often have years of photo-ID data spread across folders, drives, spreadsheets and naming conventions of their own. finlaunch reads that archive, works out which photos belong to which encounter, lets you review and fix the result, and then uploads it to finwave.

Day-to-day work (reviewing identifications, browsing individuals, running analyses) still happens in the [web app](/web/getting-started/welcome/). If you only have a handful of encounters to add, the web app's Submit Encounter form is simpler. See [Onboarding](/onboarding/) to choose a path.

## The workflow

1. **Scan** -- Index every file in one or more local folders or Azure blob locations. Nothing is uploaded.
2. **Discover** -- Read image EXIF/IPTC metadata, spreadsheets and folder names for dates, places, photographers and individual IDs.
3. **Manifest** -- Group the photos into encounters, then review them: map photographer names to finwave users, match identifiers to the population catalog, fill in missing locations and check organizations and licenses. An approval checklist shows what is left.
4. **Approve** -- Choose which encounters to include. Encounters that are missing a photographer, date or location, or assigned to an organization their photographer is not in, are held back automatically.
5. **Sync** -- Preview what will be created, confirm, and upload. Sync can be paused and resumed, and a live pipeline view shows how far each image has got on finwave.

![finlaunch workflow: Scan and Discover run locally, Manifest and Approve read from finwave, Sync uploads approved encounters to the finwave web app.](/diagrams/desktop/desk-what-workflow.svg)

Each stage saves its state, so you can close finlaunch and continue later.

## What stays on your machine

- **Scanning and discovery** run locally. File contents and metadata are not sent anywhere.
- **Building a manifest** reads from finwave: the population's individual catalog and identifier rules, finwave users (to map photographer names) and existing location names. It does not upload your photos or their metadata.
- **Approving a manifest** registers a summary with finwave (version, grouping rules, encounter and image counts) so population administrators can see what was imported.
- **Syncing** uploads the approved encounters and their images.

![Diagram of what stays on your computer (folders, scans, manifests) versus what finlaunch reads from or sends to finwave, and when.](/diagrams/desktop/desk-what-data-boundary.svg)

You can also choose to send a manifest's rules or encounter list, or your activity log, to the finwave team for support. See [Diagnostics and Support Data](/desktop/it-security/diagnostics/).

## Built on Tauri

finlaunch is built on [Tauri](https://tauri.app/): a Rust backend handles filesystem access, the local database and background work, and the interface is Angular running in your system's webview. Many interface components are shared with the finwave web app.

## What your account needs

- **finlaunch access.** Access is switched on per account by a finwave administrator. The first time you sign in without it, finlaunch lets you send a request. See [Initial Setup](/desktop/getting-started/setup/).
- **Population membership.** You can only scan for, and sync to, populations you are a member of.
- **Permission to submit for others.** Each encounter is submitted under its photographer's finwave account. If the photographers in your archive are other people, a population administrator must give you the contributor proxy role. Without it, finlaunch skips those encounters and syncs the rest.

## Sharing a computer

Scans, manifests and sync history are stored per operating-system user account, not per finwave account. Anyone who signs in to finlaunch under the same operating-system account works with the same local scans and manifests. Use separate operating-system accounts to keep them apart.

## Current features

- **Workspace** -- What needs your attention, what is running and recent activity
- **Scans** -- Local and Azure Blob Storage sources, live progress, and discovery results
- **Manifest page** -- Approval checklist and tabs for encounters, photographers, individuals, locations, attribution and field rules
- **Pre-sync review** -- Per-encounter approval, license and organization editing
- **Sync** -- Previewed, pausable uploads with pre-flight checks, a server-side pipeline view and sync history
- **Activity log** -- Everything the app did, with export
- **Settings** -- Account and sync key, Azure storage connections, theme, updates and diagnostics

## Related

- [Installation](/desktop/getting-started/installation/) -- download and install finlaunch
- [Initial Setup](/desktop/getting-started/setup/) -- sign in, request access and choose populations
- [The Workspace](/desktop/getting-started/workspace/) -- find your way around the app
- [For IT Teams](/desktop/getting-started/for-it-teams/) -- security, network and deployment
