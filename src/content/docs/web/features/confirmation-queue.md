---
title: "Confirmation Queue"
description: "Reviewing model-corroborated identifications in the workbench"
sidebar:
  order: 7
quickRef:
  - "Where: Workbench → Confirmation queue. Needs workbench access to the Review queue tool"
  - "Holds only Model-corroborated identifications: the model's box agrees with what the contributor reported"
  - "Attested (no box) and Model-suggested (no corroboration) items are not in this queue"
  - "Order: encounters from the last year first, then the last five years, then older; oldest-queued first within each"
  - "Each tile is cropped to the specific fin, with identifier, tier, confidence and date, location, photographer"
  - "Click a tile to inspect it; double-click or Annotate opens the annotator on that photo"
  - "Actions: Confirm, Annotate, Open encounter, Dispute, Unverifiable — Dispute and Unverifiable need a reason"
  - "Disputed = record is wrong; dropped from the sighting history. Unverifiable = may be right but can't be seen in the photos; stays in history"
  - "Only Confirmed identifications produce profile crops"
  - "24 items per page; the page number is in the URL"
---

## What you'll learn

- What the confirmation queue contains and where to find it
- How items are ordered
- What each review action does
- What Disputed and Unverifiable mean

## What is the confirmation queue?

The confirmation queue is a work list of identifications that are ready for a person to check before they become [Confirmed](/web/core-concepts/evidence-tiers/). It lives in the workbench: open **Workbench** from the main navigation and choose **Confirmation queue**. You need access to the workbench's review tools for the population; see [Workbench access](/web/administration/workbench-access/).

The queue contains only **Model-corroborated** identifications. These are the ones where a quick human check is both possible and meaningful: the model drew a box on a specific fin in a specific photo, *and* its identification agrees with what the contributor reported for that encounter.

Other tiers are handled elsewhere:

- **Attested** records (reported by the contributor, no box yet) need someone to find the animal and draw a box. Work on them in the [annotator](/web/features/annotator/overview/).
- **Model-suggested** identifications (a box, but nothing corroborating it) are reviewed in the annotator as part of normal encounter review.

Identifications that meet the population's automatic-confirmation rules are confirmed without review and don't stay in the queue; see [Automatic confirmation](#automatic-confirmation) below.

![Diagram: attested and model-suggested identifications are handled in the annotator; model-corroborated ones are confirmed automatically when the population's rules are met, otherwise they enter the confirmation queue.](/diagrams/features/feat-cq-tier-routing.svg)

## The queue layout

The queue is a grid of tiles with an inspector panel beside it.

Each tile is cropped to the fin the identification is about, rather than showing the whole photo, and shows:

- the individual's identifier
- the evidence tier (Model-corroborated)
- the model's confidence, as a percentage
- the encounter's date, location and photographer

Click a tile to select it. The inspector shows a larger preview, the same details, and the action buttons. If the inspector is hidden, selecting a tile opens it; use the panel button in the top bar to show or hide it. The same actions also appear on each tile when you hover over it or reach it with the keyboard.

The queue shows 24 items per page. The page number is part of the URL, so you can bookmark or share a page.

![The confirmation queue: a grid of model-corroborated crops with confidence and individual, and the inspector showing the selected item with Confirm, Annotate, Open encounter, Dispute and Unverifiable.](/screenshots/web/features/feat-cq-grid.png)

## Order

Items are ordered so the most useful reviews come first:

1. Identifications from encounters in the **last year**
2. Then encounters from the **last five years**
3. Then older encounters

Within each group, the items that have waited longest come first.

## Review actions

| Action | What it does |
|---|---|
| **Confirm** | Accepts the identification and promotes it to Confirmed. Shown when the item has a box. |
| **Annotate** | Opens the [annotator](/web/features/annotator/overview/) on the photo that holds the box (double-clicking a tile does the same). Use it to adjust the box, change the identity, or confirm the box. |
| **Open encounter** | Opens the encounter page with this individual highlighted. |
| **Dispute** | You believe the identification is wrong. Asks for a reason. |
| **Unverifiable** | The identification may be right, but the animal can't be identified from the photos. Asks for a reason. |

When an item is resolved it disappears from the grid, the next item is selected, and a short message confirms what happened (for example *"T123 confirmed"*).

Confirming an identification also confirms the box behind it as it is (use **Annotate** first if the box needs adjusting), creates the crop, generates the individual's catalog picture if it doesn't have one yet, and replaces any Attested record for the same individual and encounter.

## Disputed and Unverifiable

![Diagram: confirming adds the identification and its crops to the individual; disputing removes it from the sighting history but keeps it for audit; unverifiable keeps it marked in the history; neither produces crops. Items are ordered by encounter recency, then by waiting time.](/diagrams/features/feat-cq-outcomes.svg)

### Disputed

The reviewer believes the identification is wrong — the individual wasn't in this encounter. The record is removed from the individual's sighting history but kept, with your reason, for audit, so the discrepancy can be followed up with the contributor.

### Unverifiable

The reviewer believes the identification may be correct but the animal can't be positively identified in the encounter's photos — common with older photos of poor quality. The record stays in the individual's sighting history, marked as unverifiable, with your reason.

:::note
Neither Disputed nor Unverifiable identifications produce image crops. Only Confirmed identifications add images to an individual's collection.
:::

## Automatic confirmation

A population can let finwave confirm Model-corroborated identifications without review. An identification is confirmed automatically only when all of these hold:

- automatic confirmation is turned on for the population
- the match's confidence, and the model's own confidence for that fin, are at or above the population's auto-confirm threshold
- the individual already has at least the population's minimum number of catalog images
- the model's box for the fin has been saved and the model named this individual for it

finwave checks these when the match is made and again when the model's box is saved, so a qualifying match is confirmed as soon as both are saved and doesn't stay in the queue. An automatic confirmation does the same as **Confirm**: the box is confirmed and the crop and profile image are created.

These settings are managed by population administrators; see [Automatic Identification](/web/administration/sync-settings/#which-matches-are-confirmed-automatically).

## Related

- [Evidence Tiers](/web/core-concepts/evidence-tiers/) — the tier system
- [Workbench overview](/web/workbench/overview/) — the other workbench tools
- [Review Queue](/web/workbench/review-queue/) — standing review tasks
- [Annotator Overview](/web/features/annotator/overview/) — drawing and confirming boxes
- [Individual Profiles](/web/features/individuals/profiles/) — where confirmed identifications appear
