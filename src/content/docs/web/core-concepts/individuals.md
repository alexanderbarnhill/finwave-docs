---
title: "Individuals"
description: "Individual profiles, ID codes, aliases, and life history"
sidebar:
  order: 2
quickRef:
  - "What it is: a single identified animal in the population catalog — the unit photo-ID research builds toward"
  - "Required: a primary identifier (e.g. HW-001), unique within the population. Nickname, sex, birth/death year, notes are optional"
  - "Alternate IDs bridge naming conventions across research groups and are shown under the main ID"
  - "Identifier aliases (Settings → Identifier aliases) map variants such as ML001 / MR001 to M001 — and can record the side"
  - "ID matching ignores case and leading zeros (M7 = M007) everywhere: filenames, captions, imports, search"
  - "Provisional animals: an ID suggested during annotation waits in Review Animals for an administrator to approve or reject"
  - "Sighting history comes from confirmed identifications; profile photos only from confirmed boxes"
  - "Editing details and profile images: Professionals and Administrators"
  - "Mark an individual Missing (with a reason): Professionals and Administrators by default"
---

## What you'll learn

- What an individual represents in finwave
- How individuals are identified and cataloged
- What attributes are tracked for each individual
- How alternate IDs and identifier aliases work

## What is an individual?

An individual in finwave represents a single identified animal in a population's catalog. Each individual has a unique identifier and a profile that accumulates sighting history, demographic data and photographs over time.

Individuals are the core of photo-identification research. The goal of the annotation workflow is to link observations (boxes on encounter photos) to individuals, building up each animal's sighting history.

## Individual attributes

Each individual can have:

- **Identifier** -- the primary ID code used by the research team (e.g. "HW-001", "DN-042"). Unique within the population.
- **Alternate IDs** -- identifiers used by other organizations or studies, shown beneath the main ID
- **Nickname** -- an optional friendly name
- **Sex** -- male, female, or unknown
- **Birth year** and **death year** -- if known; age is derived from the birth year
- **Notes** -- free text
- **Profile photos** -- representative crops by category and side, taken from confirmed boxes
- **[Health concerns](/web/core-concepts/health-concerns/)** -- recorded injuries, entanglements, skin conditions and so on, with severity, evidence photos and history (visible to population members only)
- **Missing** -- an optional flag with who set it, when, and why

An individual's profile page has its record facts and a sightings chart on the left, **Photos** (profile photos grouped by category; the tab it opens on), **Timeline** and **Map** tabs in the centre, and **Health** and **Co-occurrence** in the side panel. Professionals and Administrators edit the details with **Edit details**. See [Individual Profiles](/web/features/individuals/profiles/).

![J26's profile on the Timeline tab: the record rail with alternate IDs, sex, birth year, notes, sightings chart and health; the timeline of encounters grouped by year; and the Health panel on the right.](/screenshots/web/core-concepts/cc-individual-profile.png)

## Creating individuals

Population administrators add individuals under **Administration → Individuals**, or in bulk through catalog onboarding. At minimum an identifier is required; everything else can be added later.

:::note[Provisional animals]
When someone with the **Suggest New Animals** permission (Professionals and Administrators by default) names an animal during annotation that isn't in the catalog yet, finwave creates a provisional record. Provisional animals wait in **Review Animals** in population administration, where an administrator approves or rejects each one, optionally with a comment.
:::

![A name entered in the annotator for an unknown animal creates a provisional record that an administrator approves into the catalog or rejects in Review Animals.](/diagrams/core-concepts/cc-provisional-animal-flow.svg)

## Alternate IDs and identifier aliases

Different research groups often use different naming conventions for the same individuals. finwave has two tools for this:

- **Alternate IDs** -- extra identifiers on one individual, shown alongside the primary identifier and searchable.
- **Identifier aliases** -- population-wide rules that collapse identifier *variants* to one catalog animal. For example, a population whose animals are named M001 but whose photo filenames say ML001 (left side) and MR001 (right side) can map both to M001 and record the side from the code. Administrators write and test these rules under **Settings → Identifier aliases** by giving examples; no regular expressions needed.

Whenever finwave turns a name into an individual — model identifications, filenames, photo captions, imports and search — it applies the population's aliases and ignores differences in case and leading zeros. If a name matches more than one individual, finwave does not guess.

![Names from filenames, captions, imports and models are normalised (case, leading zeros) and passed through identifier alias rules to a single catalog individual, M001; ambiguous matches record nothing.](/diagrams/core-concepts/cc-identifier-alias-resolution.svg)

## Marking an individual missing

An individual can be marked **Missing** with a required reason. Everyone sees a *Missing* tag on the profile, in the individuals list and in galleries, with a tooltip saying who marked it and why. By default Professionals and Administrators can set it; administrators can change this in **Settings → Permissions**.

## Sighting history

Each time an individual is identified in an encounter by a confirmed identification, a sighting record is created. Over time this builds the individual's sighting history -- a chronological record of when and where the animal was observed. This history is the foundation for analyses like discovery curves and capture history matrices. Reported (attested) presence also appears in the timeline with its own marker; see [Evidence Tiers](/web/core-concepts/evidence-tiers/).

## Related

- [Individual Profiles](/web/features/individuals/profiles/) -- viewing an individual's full profile
- [Browsing Individuals](/web/features/individuals/browsing/) -- searching and filtering the catalog
- [Merging Individuals](/web/features/individuals/merging/) -- combining duplicate records
- [Encounters](/web/core-concepts/encounters/) -- the observations that generate sighting records
- [Annotations](/web/core-concepts/annotations/) -- how observations are linked to individuals
