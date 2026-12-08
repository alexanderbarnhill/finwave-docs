---
title: "Health Concerns"
description: "Recording and following injuries, entanglements and other health observations on individuals"
sidebar:
  order: 8
quickRef:
  - "What it is: a health observation on an individual (wound, entanglement, skin lesion …) backed by photos"
  - "Each concern has a type, a severity (Low, Moderate, High, Critical — shown as 1–4), an optional body region and a status"
  - "Status: Active → Monitoring → Resolved; a resolved concern can be reopened"
  - "Raised in the annotator on a selected box; later sightings can add a follow-up to an open concern"
  - "Evidence photos and a history of status changes and follow-ups are kept across encounters"
  - "Shown on the encounter page and in the Health panel of the individual's profile"
  - "Visible to population members only (and platform administrators)"
  - "Recording and editing: 'Manage Health Concerns' permission — Professionals and Administrators by default"
  - "Administrators edit the list of types in Settings → Health concerns"
  - "Merging encounters or individuals keeps their health concerns"
---

## What you'll learn

- What a health concern records
- How concerns are raised and followed over time
- Who can see and record them

## What is a health concern?

A health concern records something about an individual's health that was seen in the field — a wound, rake marks, an entanglement, a vessel strike, poor body condition and so on. It is tied to the individual and backed by photos, so a concern can be followed from the first sighting to its resolution.

Each concern has:

- **Type** — from the population's list. The default list is: Skin lesion, Rake marks, Wound or injury, Entanglement, Vessel strike, Poor body condition, Deformity, Parasites and Other.
- **Severity** — Low, Moderate, High or Critical, shown as a small 1–4 scale.
- **Body region** — optional, for example dorsal fin, left flank or flukes.
- **Status** — **Active**, **Monitoring** or **Resolved**. A resolved concern can be reopened.
- **Evidence photos** — the photos that show it, from any of the individual's encounters.
- **History** — when it was reported, every status change, and every follow-up.

![Lifecycle of a health concern: Active, Monitoring and Resolved, with reopening and follow-ups from later sightings, and a 1–4 severity scale from Low to Critical.](/diagrams/core-concepts/cc-health-concern-lifecycle.svg)

## Raising and following a concern

Concerns are recorded in the annotator: select the box showing the animal and raise a concern on it, so the evidence photo is linked to the right individual. Concerns can be recorded on any photo of an encounter.

When the animal is seen again, you can record a **follow-up** on its open concern from the new encounter in the annotator. The follow-up adds the new photos as evidence and appears in the concern's history, so the whole course of an injury is visible in one place.

![A single entanglement concern on HW-007 raised from one encounter and followed up from two later ones until resolved; it appears in the encounter inspector, the profile's Health panel and as a badge.](/diagrams/core-concepts/cc-health-concern-across-encounters.svg)

## Where concerns appear

- On the **encounter page**, in the inspector, with type, severity, photos and history.
- On the **individual's profile**, in the **Health** side panel.
- As a health badge on individuals and as "has health concern" filters when searching.

![A health concern opened from J26's profile: status Active, subject, reported date, reporter, notes, a link to the encounter, its history, and Edit and Change status buttons.](/screenshots/web/core-concepts/cc-health-panel.png)

## Who can see and record them

Health concerns, the health badge and the health filters are shown only to **members of the population** (and to platform administrators).

Recording and editing concerns needs the population's **Manage Health Concerns** permission — Professionals and Administrators by default; administrators can change this in **Settings → Permissions**. Administrators adjust the list of concern types under **Settings → Health concerns**.

When two encounters or two individuals are merged, their health concerns move to the merged record rather than being lost.

## Related

- [Individuals](/web/core-concepts/individuals/) — the profiles concerns belong to
- [Annotations](/web/core-concepts/annotations/) — the boxes concerns are raised on
- [Roles & Permissions](/web/core-concepts/roles-permissions/#adjustable-permissions) — the Manage Health Concerns permission
