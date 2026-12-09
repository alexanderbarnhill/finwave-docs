---
title: "Evidence Tiers"
description: "How finwave tracks the strength of evidence behind each identification"
sidebar:
  order: 7
quickRef:
  - "Core principle: history can tolerate uncertainty, the image corpus cannot"
  - "Four tiers: 0 Attested, 1 ModelSuggested, 2 ModelCorroborated, 3 Confirmed"
  - "Attested = contributor report (desktop client list, photo caption, filename/folder ID), no box, no crop, but in sighting history"
  - "ModelSuggested = ML guess with no corroboration; review it in the annotator. NOT in sighting history"
  - "ModelCorroborated = ML + Attested agree above threshold. In history but no image extraction"
  - "Confirmed = human-verified bounding box + identity. Only tier that extracts crops into the image corpus"
  - "Tiers only promote upward. To 'demote' you delete and recreate at the correct tier"
  - "Same animal can have multiple tiers per encounter (e.g. Attested + Confirmed) — they merge on promotion"
  - "Confirmation queue (Workbench) lists ModelCorroborated items only"
  - "Pill icons: Confirmed = verified check, Model-corroborated = sparkle, Attested = person outline; model-suggested = light bulb (encounter inspector only)"
---

## What you'll learn

- What evidence tiers are and why finwave uses them
- The four tiers and what each one means
- Which tiers appear in sighting histories and which do not
- Why only confirmed identifications produce images in an individual's profile
- How the confirmation queue helps work through the backlog
- How tiers are shown in the app

## Why evidence tiers?

In finwave, an identification is the link between an individual animal and an encounter -- it says "this animal was present at this sighting event." But not all identifications carry the same weight of evidence.

Some identifications come from decades of contributor knowledge -- a researcher's catalog that says "individual X was photographed here on this date." Others come from ML models that detected and recognized an animal in a photo. And some come from a human expert who drew a bounding box on a specific image and confirmed the identity.

These are all valid forms of evidence, but they have very different confidence levels. Evidence tiers let finwave track the distinction rather than erasing it.

:::note[The core principle]
**The history can tolerate uncertainty. The image corpus cannot.** An animal's sighting timeline can include records of varying confidence -- that's just good provenance tracking. But an animal's image collection (the crops used as profile images and reference data for future identifications) must never contain a wrongly-attributed photo. One bad image corrupts the reference set that all future IDs depend on.
:::

![Two containers: the sighting history holds Attested, Model-corroborated and Confirmed records; the image corpus holds only Confirmed ones. Model-suggested records stay outside both until reviewed.](/diagrams/core-concepts/cc-history-vs-corpus.svg)

## The four tiers

| Tier | Name | How it's created | Has bounding box? | Images extracted? | In sighting history? |
|------|------|------------------|-------------------|-------------------|----------------------|
| 0 | **Attested** | Imported from contributor's historical records | No | No | Yes |
| 1 | **ModelSuggested** | ML model proposed an ID without corroboration | Yes (unconfirmed) | No | **No** |
| 2 | **ModelCorroborated** | ML model matched + attested records agree | Yes (unconfirmed) | No | Yes |
| 3 | **Confirmed** | Human reviewed and confirmed the box and identity | Yes (confirmed) | **Yes** | Yes |

### Attested (Tier 0)

An attested identification is a claim that "this animal was at this encounter," backed by the contributor's authority. It is an *unannotated* identification — the photos from the encounter are available for inspection, but no specific region of any photo has been identified as showing the animal. Despite that, attested records appear in the animal's sighting history immediately, so contributors see their knowledge reflected in finwave from day one.

#### How attested records get created

Attested is **not** a historical-only tier. It is the standard way of recording "I saw individual X at this encounter" any time you don't yet have a confirmed bounding box for it. Attested records are created in several ways, which apply equally to brand-new uploads and to historical archive imports:

- **Desktop client import metadata** — when bulk-onboarding an archive through the [desktop client](/desktop/getting-started/what-is-it/), each encounter folder can declare a list of individuals known to be present. Those individuals become attested records on the encounter when the manifest is synced.
- **Photo captions, filenames and folders** — when the population has auto-tagging switched on, finwave reads identifier tokens from each photo's IPTC caption, its filename, or (for desktop uploads) the catalog folder it was filed under. Tokens that match known individuals — using the population's identifier aliases, ignoring case and leading zeros — become attested records. This is the bridge for photographers who already write IDs into their photos as part of their normal workflow.

A caption or filename on its own produces an attested record, not a **Confirmed** identification: confirmation needs a confirmed box on a photo. The one exception is the 1:1 auto-assign: with auto-tagging on, if a photo's caption, filename or catalog folder names **exactly one** catalogued individual **and** the detector finds **exactly one** animal in that photo, finwave confirms that box as the individual straight away (see [Creating encounters](/web/features/encounters/creating/)). If a name matches more than one individual, nothing is recorded rather than guessing; if the detector finds no animal or several, the name stays attested.

#### Adding visual IDs to encounters today

> **What's currently in the web app.** The web submission form does not have a "list individuals you saw" field. Attested records on web-uploaded encounters come from photo captions and filenames (with auto-tagging on).
>
> If you want every individual you saw to appear immediately as an attested record on a freshly uploaded encounter, either (1) **put the IDs in the photo captions or filenames** before uploading, or (2) **submit through the desktop client**, where you can list the individuals present in each encounter.

Attested records have no bounding box and no image crop. They will only contribute photos to an individual's image collection once a human promotes them to **Confirmed** by drawing and verifying a bounding box.

### ModelSuggested (Tier 1)

A model-suggested identification means an ML model detected an animal in a photo and proposed an identity, but there is no corroborating evidence from the contributor's records. This is a candidate for review, not a historical record.

:::caution
ModelSuggested identifications do **not** appear in an animal's sighting history. They are reviewed box by box in the annotator; in an encounter's gallery, the **Suggested** filter shows the photos that have them. This prevents unreliable model predictions from polluting an animal's timeline.
:::

### ModelCorroborated (Tier 2)

A model-corroborated identification means an ML model found an animal in a photo **and** the contributor's attested records agree that this animal was present at the encounter. The model's confidence must meet the population's corroboration threshold.

This is the strongest evidence short of human confirmation. It appears in sighting histories but does not produce image crops until a human confirms it.

### Confirmed (Tier 3)

A confirmed identification means a human has reviewed the bounding box and the identity and verified both are correct. This is the only tier that triggers image extraction -- the crop enters the animal's image collection and can be used as a profile image or reference data for future identifications.

## Key rules

- **Tiers only move upward.** An attested record can be promoted to model-corroborated or confirmed. A model-suggested record can be promoted to model-corroborated or confirmed. Records never demote -- if a confirmation is later found to be wrong, the identification is deleted and recreated at the correct tier.

- **Image extraction happens exclusively at Tier 3.** No crop enters an animal's image collection until a human has confirmed the bounding box and identity. This is the hard rule that protects the image corpus.

- **Multiple tiers can coexist.** The same animal can have both an attested and a model-suggested record for the same encounter. These are merged when one is promoted.

![Tier promotion: attested and model-suggested records can be promoted to model-corroborated or confirmed, model-corroborated to confirmed; tiers never move down.](/diagrams/core-concepts/cc-evidence-tier-promotion.svg)

## The confirmation queue

The [confirmation queue](/web/features/confirmation-queue/) in the Workbench lists **model-corroborated** identifications only: the model drew a box on a specific fin *and* agrees with a contributor's report. Every item is something you can confirm on a specific photo. More recent encounters come first.

Attested records (no box yet) and model-suggested ones (no corroboration) are not in the queue. Attested records are promoted by drawing and confirming a box in the annotator; model-suggested boxes are reviewed in the annotator directly.

Over time, as identifications are confirmed, the animal's sighting history fills in with photo-backed records and the individual's image collection grows.

## How tiers appear in the UI

Animal pills on encounter cards, and the animal list in the encounter page's inspector, carry an icon for their tier, with a tooltip:

| Tier | Label in the app | Icon |
|---|---|---|
| 3 | **Confirmed** | verified check mark (a check in a circle in the encounter page's inspector) |
| 2 | **Model-corroborated** | sparkle |
| 1 | **Model-suggested** | light bulb (encounter page's inspector only) |
| 0 | **Attested** | person outline |

**Model-suggested** (tier 1) identifications get no pill on encounter cards, because they are only candidates. In the encounter page's inspector, an individual that has a model suggestion but no model-corroborated or confirmed identification is marked with a light bulb. You review suggestions box by box in the annotator.

![An encounter card with animal pills: confirmed pills with a verified check, J38 and K20 with a sparkle (model-corroborated) and L87 with a person outline (attested); the tooltip on J38 reads "Model corroborated: ML prediction agrees with an attested record, awaiting human review".](/screenshots/web/core-concepts/cc-evidence-tier-pills.png)

When you filter the Encounters page by an individual, that individual's pill is highlighted on each result so you can see the tier of the match. In an encounter's gallery, the annotation filter switches between **All**, **Confirmed** (confirmed boxes only) and **Suggested** (model-suggested boxes only).

## Related

- [Confirmation Queue](/web/features/confirmation-queue/) -- reviewing and confirming identifications
- [Annotations](/web/core-concepts/annotations/) -- how bounding boxes and identifications work
- [Automatic Identification](/web/administration/sync-settings/) -- configuring auto-confirm thresholds
- [Individuals](/web/core-concepts/individuals/) -- individual profiles and sighting history
