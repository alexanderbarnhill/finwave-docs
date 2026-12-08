---
title: "Onboarding"
description: "Guides for contributors getting their data into finwave"
sidebar:
  order: 1
quickRef:
  - "Three ways in: web Submit Encounter form (one at a time), Azure Storage Explorer + SAS link (batch handed to us), or the finlaunch desktop app (large archives you organize yourself)"
  - "Submit Encounter is the form you're already on — best for a handful of encounters with hand-entered metadata"
  - "SAS-link path: we email you a link, you install Microsoft's free tool, drag and drop. No finwave login required"
  - "finlaunch: reads EXIF/IPTC, spreadsheets and folder names, groups photos into encounters for you to review, then runs a resumable sync. Needs finlaunch access on your account"
  - "Pick by volume: a few encounters → web form; a batch we process for you → SAS link; large archive you want to review yourself → finlaunch"
---

These guides walk contributors through the steps for handing data over to finwave. There are three onboarding paths — pick the one that matches how you'll be working with finwave.

## Which path is mine?

![Decision tree: a SAS link from finwave leads to Azure Storage Explorer; a few encounters lead to the web Submit Encounter form; a large archive you want to review yourself leads to finlaunch.](/diagrams/onboarding/onb-choose-path.svg)

| | **Web — Submit Encounter** | **Azure Storage Explorer + SAS link** | **finlaunch desktop app** |
|---|---|---|---|
| You install | Nothing — it's a page in the finwave web app | Microsoft's free Azure Storage Explorer | finlaunch (Windows, macOS, Linux) |
| Your credential | Your finwave login | A one-time SAS link we email you | Your finwave login, with finlaunch access enabled (request it in the app) |
| Best for | Submitting encounters one at a time, with full metadata | One-off batch uploads of an existing dataset | Large archives on local drives or Azure Blob Storage that you want to organize and review yourself |
| Volume | A handful of encounters | Hundreds to thousands of files in a single dataset | Thousands to hundreds of thousands of images |
| Metadata | You fill in date, location, license, organization, behaviors per encounter | We do it on our side after upload | Read automatically from EXIF/IPTC, spreadsheets and folder names; you fix the gaps |
| Manifest + review | Not needed — you ARE the review | We do it on our side after upload | You do it in finlaunch before sync, with an approval checklist |
| Picks up where it left off | Browser remembers an in-progress draft | No — re-uploading is your job | Yes — every stage is saved, and syncs can be paused and resumed |

**Use the web Submit Encounter form if:** you have a few encounters to log right now and want full control over each one's metadata, license, and organization. This is the same form you use day-to-day in the app.

**Use the SAS-link path if:** we sent you an email with a link ending in `?sv=…&sig=…` and asked you to upload a batch of files.

**Use finlaunch if:** you have a large archive (on local drives or in Azure Blob Storage) that you want finwave to group into encounters automatically, and you want to review the result yourself before it is uploaded. To add new photos later, run the scan again.

## Guides

- **[Submit Encounter (web)](/web/features/encounters/creating/)** — Use the in-app submission form to log a single encounter with images, location, license, and other metadata.
- **[Uploading via Azure Storage Explorer](/onboarding/azure-storage-explorer/)** — You received a SAS link from us. Install Microsoft's tool, attach the container, drag and drop your files. No Azure account or finwave login required.
- **[Desktop Client Onboarding](/desktop/onboarding/overview/)** — Install finlaunch, scan your folders or Azure storage, review and approve a manifest, and sync. Designed for large archives. Start with [Download](/desktop/download/).
