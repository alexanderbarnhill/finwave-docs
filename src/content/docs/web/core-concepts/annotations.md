---
title: "Annotations"
description: "What annotations are, ML vs human annotations, and the annotator"
sidebar:
  order: 5
quickRef:
  - "What it is: a labeled box on an encounter photo — links a feature (usually a dorsal fin) to an individual"
  - "Records: box, category, side, individual (if identified), confidence (machine boxes)"
  - "Categories: Dorsal fin, Eye patch, Body, Fluke, Head, Other — each population chooses which it uses and its primary one"
  - "Sides: Left, Right, Front, Back, Other, Unknown"
  - "Two sources: machine (ML pipeline, with a confidence score) or human (drawn or confirmed in the annotator)"
  - "Only confirmed annotations count in discovery curves, composition breakdowns and capture histories, and only they produce crops/profile images"
  - "Who can edit: 'Create / Edit Annotations' permission — Professionals and Administrators by default"
  - "Changing a confirmed box's individual moves the sighting, crop and profile image to the new individual"
  - "Workflow: submit → ML creates machine boxes → reviewer confirms/corrects/adds in the annotator → confirmed records feed analyses"
---

## What you'll learn

- What an annotation is and what it represents
- The difference between machine and human annotations
- How annotations connect encounters to individuals
- What the confirmation workflow looks like

## What is an annotation?

An annotation is a labeled region on an encounter photo that identifies a specific feature of an individual animal -- typically a dorsal fin. Annotations are the link between raw photographs (encounters) and the population catalog (individuals).

Each annotation records:

- **Location** -- a box on the image
- **Category** -- what kind of feature it is: **Dorsal fin**, **Eye patch**, **Body**, **Fluke**, **Head** or **Other**
- **Side** -- which side of the animal is visible: **Left**, **Right**, **Front**, **Back**, **Other** or **Unknown**
- **Individual** -- which individual from the catalog this feature belongs to (if identified)
- **Confidence** -- for machine annotations, how certain the model is

![Diagram of an annotation: a bounding box around a dorsal fin on an encounter photo, with call-outs for its location, category, side, linked individual and, for machine boxes, a confidence score.](/diagrams/core-concepts/cc-annotation-anatomy.svg)

Each population chooses which categories it uses, their order, and a **primary category** (for example Dorsal fin for cetaceans, Head for harbor seals). New boxes, model detections and profile images default to the primary category. Administrators set this under **Settings → Categories**. Each enabled category runs its own chain of models; see [Annotation categories and pipelines](/web/core-concepts/annotation-categories-and-pipelines/).

## Machine vs human annotations

Annotations come from two sources:

**Machine annotations** are created by finwave's ML pipeline when an encounter is processed. The models detect features in images, classify their side, and suggest individual identifications. Machine annotations have a confidence score between 0 and 1.

**Human annotations** are created or confirmed by people in the annotator. When a person confirms a machine annotation, it becomes a confirmed annotation. People can also draw boxes for features the model missed.

Whether you can create and edit annotations depends on the population's **Create / Edit Annotations** permission — Professionals and Administrators by default; administrators can extend it to Experts or Novices. See [Roles & Permissions](/web/core-concepts/roles-permissions/#adjustable-permissions).

:::note
Only confirmed annotations (verified by a person) are used in population analyses like discovery curves, composition breakdowns and capture-history exports. Unconfirmed machine annotations are suggestions until reviewed. See [Evidence Tiers](/web/core-concepts/evidence-tiers/).
:::

## The confirmation workflow

The typical workflow is:

1. An encounter is submitted and the ML pipeline creates machine annotations
2. A reviewer opens a photo from the encounter's gallery in the annotator
3. They review each machine annotation -- confirming correct ones, correcting wrong ones, and adding any the model missed
4. Confirmed annotations become part of the population's sighting record

![Flow: an encounter is submitted, the ML pipeline creates machine annotations, a reviewer confirms, corrects or adds boxes in the annotator, and confirmed annotations feed sighting history, profile images and analyses.](/diagrams/core-concepts/cc-annotation-confirmation-workflow.svg)

This human-in-the-loop approach combines the speed of ML processing with the accuracy of expert review. Corroborated identifications waiting for review are also collected in the [confirmation queue](/web/features/confirmation-queue/).

## How annotations connect encounters to individuals

When an annotation is confirmed with an individual, it creates a sighting record: "Individual X was observed in Encounter Y." This is the fundamental data relationship in finwave. A confirmed box also produces a crop that can become one of the individual's profile images.

Corrections keep this consistent:

- Changing a confirmed box to a **different individual** moves the sighting, the crop and any profile image cut from that photo to the new individual.
- Changing a box's **side or category** updates its crop and any profile image made from it.
- **Remove identification** (in the annotator's row menu) clears the individual from one box, leaving the box in place.

![Before and after: changing a confirmed box from HW-001 to HW-014 moves its sighting, crop and profile image to HW-014.](/diagrams/core-concepts/cc-annotation-reassignment.svg)

Multiple annotations in the same encounter can link to different individuals (multiple animals in one sighting event). The same individual can be annotated across many encounters over time. This many-to-many relationship between encounters and individuals, mediated by annotations, is what enables population-level analyses.

## Related

- [Annotator Overview](/web/features/annotator/overview/) -- how to use the annotation tool
- [Confirming Annotations](/web/features/annotator/confirming/) -- reviewing ML predictions
- [Evidence Tiers](/web/core-concepts/evidence-tiers/) -- how strong each identification is
- [Encounters](/web/core-concepts/encounters/) -- the images that contain annotations
- [Individuals](/web/core-concepts/individuals/) -- the catalog entries that annotations link to
