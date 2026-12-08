---
title: "Encounters"
description: "What an encounter is and how images, metadata, and IDs relate"
sidebar:
  order: 1
quickRef:
  - "What it is: photos from a single observation event by one photographer at one time and place"
  - "Bounded by one photographer, one day, one contiguous group — a different group later the same day = new encounter"
  - "Required: date, location (name + coordinates), images, licence. Optional: organizations, behaviors, predation, notes, coverage"
  - "Analysis status: New / In progress / Finished — set by the submitter, Professionals or Administrators"
  - "Coverage: complete / incomplete / unknown (were all animals present photographed?). Change it with the Coverage button on the encounter page"
  - "Mark complete only when every individual present was photographed — it affects mark-recapture validity. Add a comment when you revise it"
  - "Licences: Public open access, Public with attribution, Private within organization"
  - "Deleting asks for a reason and is recoverable: administrators can restore it for 30 days by default"
  - "Many-to-many: many individuals per encounter, many encounters per individual — this is what enables population analyses"
  - "Encounters are the observational record; annotations and IDs are the editable interpretation on top"
---

## What you'll learn

- What an encounter represents in finwave
- What metadata is associated with an encounter
- How encounter status, coverage and licences work
- How encounters relate to individuals and annotations

## What is an encounter?

An encounter is a collection of photographs from a single observation event at a specific time and location. It may be defined as the period starting and ending when a group of individuals were first and last photographed by an individual photographer on a given day. It is the fundamental unit of data in finwave -- everything else (annotations, identifications, individual sighting histories) flows from encounters.

Each encounter represents a single bout of field observations. A whale-watching trip or research expedition that produces 200 photos of the same group of whales on one date is one encounter. If the same excursion photographs another non-interacting group of whales at a different location on the same day, that is a different encounter. Likewise, if the same group is photographed again later in the day after individuals have joined or left, that later observation is a separate encounter.

![Timeline of one day: photographer A produces three separate encounters (a group, a different group, and the first group again after others joined); photographer B photographing the same group is a fourth, separate encounter.](/diagrams/core-concepts/cc-encounter-boundaries.svg)

:::note
Encounters from different photographers that include the same group of whales on the same day may be merged outside of finwave prior to some formal analyses. Inside finwave, an encounter has a single photographer, and encounters can only be merged within the same population. Merging encounters from different photographers is restricted to population administrators and asks for confirmation first.
:::

## Encounter metadata

Every encounter carries:

- **Date** -- when the encounter took place
- **Location** -- where it took place: a name plus coordinates, set on a map or typed in decimal degrees or degrees and minutes
- **Photographer** -- who captured the images (one per encounter)
- **Images** -- the photographs
- **Licence** -- who may see and use the data (see below)
- **Population** -- shown at the top of the encounter page

Optional metadata includes the **organizations** the encounter was collected with, observed **behaviors**, a **predation event** with prey and kill sites, **notes**, and **health concerns** recorded on individuals in the photos.

### Location privacy

Some populations protect sensitive animals by **generalizing coordinates**. When this is switched on, exact positions are rounded for roles that are not granted precise access (by default, Experts and Novices see rounded locations; Professionals and Administrators see exact ones). The rule applies everywhere an encounter appears, including the camera GPS stored in photo metadata. You always see your own submissions exactly.

## Status indicators

### Analysis status

The analysis of an encounter is done by human experts, supported by machine learning:

- **New** -- uploaded, but analysis has not started
- **In progress** -- analysis is under way
- **Finished** -- analysis is done

The analysis status can be set by the encounter's submitter and by the population's Professionals and Administrators.

### Coverage

Coverage records whether every animal present was photographed:

- **Complete** -- all individuals present during the encounter are represented in the images
- **Incomplete** -- one or more individuals present are not represented
- **Unknown** -- it is not known whether all individuals were photographed

This distinction matters for population analysis. Complete encounters are more valuable for mark-recapture models because absence from a complete encounter is informative (the individual was genuinely not present), while absence from an incomplete encounter is ambiguous.

The submitter sets coverage on **Submit Data** ("Does this encounter include images of every individual present?"). Afterwards, click **Coverage** in the left column of the encounter page, or use **Edit details**. The submitter and anyone with the population's *Manage Encounters* permission (Professionals and Administrators by default) can change it.

:::note[Coverage can be revised after the fact]
The submitting photographer makes the initial call, but coverage is not fixed at submission. Someone with knowledge of the population can update it later — for example, after recognising regular associates of the individuals already identified and concluding the rest of the social group must have been present (or absent). Coverage should reflect the best current understanding, not just the photographer's first impression in the field.

If you change coverage after submission, add a comment on the encounter explaining why, so downstream analysts can see the reasoning.
:::

### Predation events

An encounter can be flagged as a predation event, which adds a predation icon to the encounter card and shows kill sites on the encounter map. This is used to track predation observations as part of behavioral and ecological monitoring.

## Licence and visibility

Each encounter has one of these licences:

| Licence | Who can see it |
|---|---|
| **Public open access** | Everyone. Creative Commons, non-commercial; no attribution required. |
| **Public with attribution** | Everyone. Creative Commons, non-commercial; the photographer must be credited. |
| **Private within organization** | Members of the organizations linked to the encounter. |

Whatever the licence, the submitter always sees their own encounters, and the population's Administrators, Professionals and contributor proxies can see every encounter in the population. Comments, searches and an individual's sighting history follow the same rule. Your default licence is set in [Account Settings → Preferences](/web/getting-started/account-settings/#preferences-1).

An encounter can be linked to several organizations: ones you are an approved member of, and organizations that accept submissions from non-members. See [Organizations](/web/core-concepts/organizations/).

## Deleting and restoring

Deleting an encounter asks for a reason and does not remove it straight away. The encounter is hidden and scheduled for permanent removal after the population's retention period (30 days by default). Until then, population administrators see it with a red **Being deleted** ribbon and can restore it — or remove it early — from **Deleted Encounters** in population administration. People who follow the population are notified when an encounter is deleted or restored.

![State diagram: deleting an encounter (with a reason) moves it to Being deleted for the retention period, from where administrators can restore it or remove it early; otherwise it is removed permanently.](/diagrams/core-concepts/cc-encounter-deletion-lifecycle.svg)

The submitter can delete their own encounters; deleting other people's needs the *Manage Encounters* permission.

## How encounters connect to individuals

When images in an encounter are processed -- by finwave's ML models or by human annotators -- boxes are placed on identifying features (typically dorsal fins). Each box can be linked to an individual in the population catalog. This creates a sighting record: individual X was seen in encounter Y.

A single encounter can contain sightings of multiple individuals. An individual can appear in many encounters over time. This many-to-many relationship between encounters and individuals is what makes population-level analyses possible.

![Diagram: encounters contain photos with boxes; each confirmed box links one individual to one encounter, so an encounter can include many individuals and an individual appears in many encounters.](/diagrams/core-concepts/cc-encounter-individual-model.svg)

If an individual was linked to an encounter by mistake, a population administrator can remove it from the encounter completely from the encounter page: its boxes stay in the photos, unidentified and unconfirmed, ready for another ID, and its crops and any profile photos from those boxes are removed.

:::note
Encounters are the raw observational record. They represent something that happened in the field. Annotations and identifications are the interpretive layer on top of encounters and can be updated as knowledge improves.
:::

## Related

- [Creating Encounters](/web/features/encounters/creating/) -- how to upload images and submit encounters
- [Browsing Encounters](/web/features/encounters/browsing/) -- searching, filtering, and viewing encounters
- [Annotations](/web/core-concepts/annotations/) -- what annotations are and how they link encounters to individuals
- [Individuals](/web/core-concepts/individuals/) -- individual profiles and sighting histories
