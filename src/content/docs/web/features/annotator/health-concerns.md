---
title: "Health Concerns"
description: "Record, follow up, and resolve health observations on individuals from the annotator"
sidebar:
  order: 5
quickRef:
  - "Raised from the annotator's Health tab on an encounter photo; the concern is about one individual identified on that photo"
  - "Fields: Type (population list), Severity (Low, Moderate, High, Critical), Body region, Status, Subject, Notes, Related to"
  - "Status: Active (needs attention), Monitoring (watched over later encounters), Resolved"
  - "'Use this photo as evidence' links the photo (and the selected box) into the concern's evidence strip"
  - "Seeing an individual again? Record follow-up on its open concern — severity now, status, observation, this photo as evidence"
  - "Resolving a concern offers to resolve its related unresolved concerns too"
  - "Every report, follow-up and status change is kept in the concern's History"
  - "Visible to population members only; managing needs Manage Health Concerns (default Administrator + Professional)"
  - "Individual profile: Health tab in the side panel with Active / Resolved concerns; types are set in Settings → Vocabularies → Health concerns"
---

## What you'll learn

- Where health concerns are recorded and where they show up
- What a concern records
- How to follow up on a concern in a later encounter
- Who can see and manage concerns

## What a health concern is

A health concern documents something worth tracking about an individual's condition — a lesion, rake marks, an entanglement, a vessel-strike injury, poor body condition — together with the photos that show it. Concerns belong to an individual and are tracked across encounters, so you can see how a condition develops over time.

## Recording a concern

Concerns are recorded from the [annotator](/web/features/annotator/overview/):

1. Open a photo of the individual in the annotator and switch to the **Health** tab.
2. Optionally select the box of the affected individual on the canvas — it's linked to the concern.
3. Click **Add Concern** (or the **+** in the tab header). The **New health concern** drawer opens.
4. Fill in the fields and click **Add concern**.

The drawer has two parts.

**Classification**

| Field | What it means |
|---|---|
| **Individual** | The individual on this photo the concern is about. Only individuals identified on the photo are offered. |
| **Type** | What kind of concern it is — e.g. Skin lesion, Rake marks, Wound or injury, Entanglement, Vessel strike, Poor body condition, Deformity, Parasites, Other. The list is set per population. |
| **Severity** | How serious it looks now: **Low**, **Moderate**, **High**, or **Critical** (or Not assessed). Follow-ups update it. |
| **Body region** | Where on the body, e.g. Dorsal fin, Left flank, Flukes. Optional. |
| **Status** | **Active** needs attention; **Monitoring** means it's being watched over later encounters. |

**Description**

| Field | What it means |
|---|---|
| **Subject** | A short title, e.g. "Lesion behind dorsal fin". |
| **Notes** | Free-text detail. |
| **Related to** | Link to an earlier concern of the same individual. For a new sighting of an existing concern, record a follow-up instead. |
| **Use this photo as evidence** | Adds the photo (and the selected box) to the concern's evidence strip. |

## On the Health tab

The Health tab shows the concerns documented on the photo on screen, grouped by individual, with a count of active ones in the tab header. Each concern shows its status, severity, type and body region, subject, notes, who reported it, and a strip of evidence photos. Clicking an evidence photo from another encounter opens that encounter on that photo.

![The annotator Health tab on a photo with no concerns of its own ("1 concern elsewhere in this encounter") and Add Concern, followed by Open concerns from other encounters with Record follow-up buttons.](/screenshots/web/features/feat-ann-health-tab.png)

Each concern has a **History** button showing its timeline: the original report, every follow-up, and every status change, with who made it and when.

If another photo in the encounter has concerns but this one doesn't, the tab says so ("No health concerns on this photo yet (N concerns elsewhere in this encounter)").

### Following up in a later encounter

When an individual on the photo has **open concerns from other encounters**, they're listed under **Open concerns from other encounters**. Click **Record follow-up** on one to log what you see now:

- **Severity now** — becomes the concern's current severity
- **Status** — change it only if this sighting changes the status
- **Observation** — what you see
- **Use this photo as evidence** — adds this photo to the concern's evidence

![Diagram: a health concern is reported once, followed up in later encounters with new severity and evidence, and its status changed to Resolved, keeping one history that appears on the individual's profile; related concerns are grouped under the root concern.](/diagrams/features/feat-ann-health-lifecycle.svg)

Following up keeps one concern per condition, with its history across encounters, rather than a new concern every time the individual is photographed.

### Editing, changing status, deleting

The **⋮** menu on a concern offers **Edit**, **Change status**, and **Delete**.

- **Change status** records the new status with your name and the date, plus optional notes, on the concern's history.
- When you set a concern to **Resolved** and it has related concerns that are still unresolved, finwave asks whether to resolve them all.
- **Delete** asks for confirmation and removes the concern.

## On the individual's profile

An individual's profile has a **Health** tab in its side panel listing its concerns under **Active**, with **Show resolved** to reveal resolved ones. Related concerns are grouped under the concern they relate to. The tab shows a badge with the number of active concerns, and encounters with an open concern are flagged on the individual's timeline.

Click a concern to open its details — status, subject, reported date and reporter, notes, type, severity, body region, evidence photos, history, a **View encounter** link, and for resolved concerns who resolved it, when, and their notes. If you can manage concerns, the details drawer also offers **Change status**, and **Edit** while the concern is unresolved.

Concerns move with the individual when individuals are [merged](/web/features/individuals/merging/).

## Who can see and manage concerns

- **Seeing** concerns is limited to **members of the population**.
- **Adding, editing, following up, changing status and deleting** need the **Manage Health Concerns** permission — by default Administrators and Professionals. Population administrators change this under **Settings → Permissions**. Without it, the Health tab is read-only.
- **The list of concern types** is managed by population administrators under **Settings → Vocabularies → Health concerns**. A population starts with a built-in list for cetaceans; saving makes it the population's own. Turn a type off (retire it) rather than deleting it — concerns that use it keep their label.

## Related

- [Annotator Overview](/web/features/annotator/overview/) — the Health tab and the rest of the workspace
- [Individual Profiles](/web/features/individuals/profiles/) — where an individual's concerns are summarised
- [Roles & Permissions](/web/core-concepts/roles-permissions/) — population roles
