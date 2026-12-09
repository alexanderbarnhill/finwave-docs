---
title: "Automatic Identification"
description: "Auto-tagging from file names and metadata, corroboration and auto-confirm thresholds for model matches, and the image size sent to the models"
sidebar:
  order: 6
quickRef:
  - "Where: population administration → Settings → Automatic identification. Changes save as you make them"
  - "Applies to every upload — Submit data, finlaunch and catalog onboarding — not only desktop sync"
  - "Auto-tag single-animal photos (off by default): one detected animal + a photo naming one individual → confirmed at once, model not consulted"
  - "Sources (each off by default): file name (uses alias rules), IPTC caption/keywords, individual's folder (finlaunch only)"
  - "Corroboration threshold 30–100%, default 70%: model match with an attested individual at/above it = model-corroborated, else a suggestion (annotator only, not in the queue)"
  - "Confirm corroborated matches automatically: off by default. Auto-confirm threshold 50–100% (default 95%), Minimum catalog images (default 5)"
  - "Auto-confirm needs the match and the model's own confidence at/above the threshold, enough catalog images, and the model's saved box naming that individual"
  - "Histogram shows recent identification confidence with the thresholds as dashed lines (after the nightly drift analysis)"
  - "Threshold changes apply to new identifications only; nothing already processed is revisited"
  - "Image size sent to the models: Original (default), 1024, 1536, 2048, 3072 or Custom 512–8192 px; Compare with the original samples 2% by default (0–25%)"
---

## What you'll learn

- The two ways a photo can get an individual without anyone reviewing it
- What each setting does and its default
- How to choose thresholds
- How to choose the image size sent to the models, and what it costs

## Where to find these settings

Open population administration → **Settings** → **Automatic identification** (Automation group). Population administrators change these settings; platform administrators can change them for any population. Each change saves as you make it and shows whether it saved.

The settings apply to every photo of the population however it was uploaded: Submit data, finlaunch, or catalog onboarding.

![Decision tree: a photo is confirmed immediately by auto-tagging when one animal is detected and its name source names one individual; otherwise model matches against attested individuals become suggestions, corroborations, or automatic confirmations depending on the thresholds.](/diagrams/administration/adm-autoid-decision.svg)

:::note
These settings used to live under the finlaunch section as "Sync settings". The old **Sync Enabled** toggle and the 50–100% "auto-confirm threshold" slider are gone: the slider's value is now part of the corroboration threshold, and automatic confirmation is a separate switch.
:::

## Auto-tagging from file names and metadata

When the detector finds **exactly one animal** in a photo and the photo names **exactly one individual** of the catalog, that individual is confirmed on the photo straight away. The model's identification is not consulted.

| Setting | Default | What it does |
|---|---|---|
| **Auto-tag single-animal photos** | Off | Turns auto-tagging on. Off: every detection waits for a person, even when the file name or IPTC says who it is |
| **Read the file name** | Off | Match parts of the file name against identifiers, alternate IDs and nicknames, using your identifier alias rules (e.g. `030714_Odyssey_L.jpg`) |
| **Read the IPTC caption and keywords** | Off | For photos tagged in a desktop photo manager before upload |
| **Use the individual's folder** | Off | For catalogued photos filed in one folder per individual (`…/Catalogued/WA009/…`). finlaunch uploads only; only the derived identifier is sent, never the path |

The three sources only work while **Auto-tag single-animal photos** is on. Changes apply to photos whose detection finishes afterwards.

## Model matches against attested individuals

When an encounter lists the individuals present -- **attested** in finlaunch, Submit data or on the encounter page -- the model's identification of each photo is compared with that list.

### Recent identification confidence

A histogram of the model's identification confidence for this population over recent days, with a dashed line at the corroboration threshold and, when automatic confirmation is on, a second one at the auto-confirm threshold. Each threshold field below says what share of recent predictions reach it. The histogram appears after the nightly drift analysis has run for the population.

![The Automatic identification settings: the auto-tagging switches above the Recent identification confidence histogram, with a dashed line at the corroboration threshold, and the Corroboration threshold field.](/screenshots/web/administration/adm-autoid-histogram.png)

### Corroboration threshold

Default **70%**, range 30–100%. A model match with an attested individual at or above this confidence is recorded as **model-corroborated** and appears in the individual's history. Below it -- or when the matched individual is not attested for the encounter -- the match is recorded only as a **model suggestion**. Suggestions are not in the [confirmation queue](/web/features/confirmation-queue/) or the individual's history: they show as model-predicted boxes on the photo, reviewed in the annotator (the encounter gallery's **Suggested** filter lists the photos that have them).

### Confirming corroborated matches automatically

| Setting | Default | What it does |
|---|---|---|
| **Confirm corroborated matches automatically** | Off | Promote a corroborated match to **Confirmed** without review. Off: corroborated matches wait in the confirmation queue |
| **Auto-confirm threshold** | 95% (50–100%) | Confidence a corroborated match needs to be confirmed automatically. Higher is safer and confirms fewer photos; mature catalogs typically use 95% or more |
| **Minimum catalog images** | 5 | An individual needs at least this many catalog images before its matches are confirmed automatically, so a new individual is not confidently mis-assigned. Lower it (to 1) while a young catalog is being built |

![A 0–100% confidence scale: below the 70% corroboration threshold matches are suggestions, from 70% they are model-corroborated, and from 95% they can be confirmed automatically when that switch is on.](/diagrams/administration/adm-autoid-thresholds.svg)

When a match is confirmed automatically:

1. The identification is promoted to **Confirmed** ([Tier 3](/web/core-concepts/evidence-tiers/)).
2. The photo is cropped into the individual's catalog images, and can become its profile image.
3. A Confirmed revision is recorded for the model, so automatic confirmations count in the [ML Center](/web/ml-center/overview/) metrics.

This is the same as pressing **Confirm** in the confirmation queue: the box is confirmed, and the crop and profile image are created.

#### Which matches are confirmed automatically

A corroborated match is confirmed automatically only when all of these hold:

- **Confirm corroborated matches automatically** is on for the population.
- The match's confidence is at or above the **auto-confirm threshold**.
- The model's own confidence for that fin (its first choice) is also at or above the threshold. When only one individual is attested, the match's confidence can reach 100% even if the model was unsure, so both are checked.
- The individual has at least **Minimum catalog images**.
- The model's box for the fin has been saved, and the model named this individual for it. If the match picked a different attested individual than the model's first choice, a person decides.

The match and the model's box are saved separately, usually a few moments apart. finwave checks the rules when the match is made and again when the box is saved, so a match is confirmed as soon as both are there. Matches that don't meet every rule wait in the [confirmation queue](/web/features/confirmation-queue/).

:::tip[Start conservative]
Leave automatic confirmation off for new populations, or keep the threshold at 95% or higher. Use the histogram and the [ML Center](/web/ml-center/overview/) to judge how the model performs before lowering it.
:::

:::caution
An incorrect automatic confirmation places a wrong image in an individual's catalog, which can affect future ML predictions. See [Evidence Tiers](/web/core-concepts/evidence-tiers/) for why this matters.
:::

All threshold changes apply to identifications made afterwards. Suggestions and corroborations already recorded, and matches already waiting in the queue, stay as they are.

:::note[Re-checking matches already in the queue]
A population administrator can have finwave re-check the model-corroborated matches made since a given date against the current rules. There is no button for this in the app yet: it is an API request, `POST /api/populations/<population id>/confirmation-queue/auto-promotion/reevaluate?since=<date>`, made while signed in. By default it is a dry run that only reports what would happen to each match; add `&dryRun=false` to confirm the ones that qualify.
:::

## Image sent to the models

The inference runners download each photo to detect and identify animals. By default they get the full original. You can send them a smaller image instead: it downloads and runs faster, at some cost to the fin quality check.

Boxes are stored as fractions of the photo, so they land in the same place on the original whichever image the runner saw. Crops, profile images and everything you see in finwave still come from the stored photo.

![Which image the runner gets: if the size is Original, or the photo's longest edge is not larger than the chosen size, the runner gets the original; otherwise it gets a reduced copy (2048 px reuses a copy finwave already stores, other sizes are made once). A sample of reduced photos is also run on the original, only to compare the answers in the running estimate. On any error the original is sent.](/diagrams/administration/adm-autoid-image-size.svg)

| Setting | Default | What it does |
|---|---|---|
| **Image size** | Original | Longest edge of the image the runner gets when the original is larger: **Original**, **1024**, **1536**, **2048**, **3072** or **Custom** (512 to 8192 px). Smaller photos are always sent as they are. 2048 px reuses the copy finwave already stores; other sizes are made once per photo and kept |
| **Compare with the original** | 2% | Share of the photos sent at a reduced size that are also run on the original, only to compare the two answers. The extra run is never stored as a detection or identification and nobody reviews it, but it costs one more runner job per sampled photo. 0 turns it off; at most 25%. Available when a size other than Original is chosen |

The size applies to photos sent for inference after the change. Results already stored are not rerun. If the reduced image can't be made or found, the original is sent.

### Running estimate

The **Running estimate** row covers the last 30 days: how many photos were sent at a reduced size, and how much data the runners downloaded compared with sending every original. For the sampled photos it shows:

| Figure | Meaning |
|---|---|
| **Download saved** | Share of bytes the runners didn't download, compared with sending every original |
| **Compared with the original** | Sampled photos whose run on the original has come back |
| **Fins also found** | Of the detections on the original, the share also found on the reduced image |
| **Same individual** | Paired detections where both runs named the same individual first |
| **In the original's top 5** | Paired detections where the reduced image's individual is among the original's top 5 |
| **Rejected (reduced / original)** | Detections the fin quality check rejected in each run |

### Choosing a size

In a December 2026 test at 2048 px, compared with the originals:

- detection was unchanged;
- identification differed by no more than re-encoding the same image does;
- runners downloaded about 5.7 times less data and processed each photo about 1.7 times faster;
- but the fin quality check rejected 3 to 7% more fins that were in fact identifiable.

A rejected fin is not identified automatically. If your photographers' originals are much larger than 2048 px and download or runner time matters, 2048 px is a reasonable choice. Keep **Compare with the original** on, and watch **Fins also found**, **Same individual** and **Rejected** in the running estimate, and the [confirmation queue](/web/features/confirmation-queue/). Sizes below 2048 px were not part of the test.

## Related

- [Evidence Tiers](/web/core-concepts/evidence-tiers/) -- attested, corroborated and confirmed identifications
- [Confirmation Queue](/web/features/confirmation-queue/) -- reviewing identifications that were not confirmed automatically
- [finlaunch](/web/administration/finlaunch/) -- sync sessions and manifests from the desktop app
- [ML Center Overview](/web/ml-center/overview/) -- monitoring model performance
