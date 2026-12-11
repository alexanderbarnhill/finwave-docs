---
title: "Annotation categories and pipelines"
description: "How finwave's inference pipeline turns a photo into annotations: one chain of models per annotation category, and which model runs in each step"
sidebar:
  order: 9
quickRef:
  - "A pipeline produces annotations: the category comes from the detector, the side from the checks, the individual from the identifier"
  - "The full scene image is the only input the chains share"
  - "One chain per enabled category (Settings → Categories), primary first: detector → checks (validity, side) → identifier"
  - "Every model declares the annotation category it works on: a detector's boxes, a check's or identifier's crops"
  - "A slot = one current model per population, category and model type. Deploying a version fills its slot"
  - "A step uses the population's slot, else the system default (FIN_DETECT, VVI_DETECT, FIN_SIDE, eye patch detector). Identifiers: the population's own only"
  - "No detector for a category: that category is annotated by hand. An empty check is skipped; no identifier: boxes without ID suggestions"
  - "A population can have several identifiers, one per category (for example dorsal fin and eye patch)"
  - "Saved pipelines: each model step follows the population's model for its category and type, or is pinned to one model"
---

## What you'll learn

- What an inference pipeline produces, and from what
- Why each annotation category has its own chain of models
- How finwave decides which model runs in each step
- What happens when a category has no model

## What a pipeline produces

When a photo is uploaded, finwave's inference pipeline turns it into [annotations](/web/core-concepts/annotations/). Each annotation is a box in the photo with:

- a **category** (dorsal fin, eye patch, head, fluke, body), from the **detector** that found the box;
- a **side**, and whether the box is usable, from the **checks** (validity check, side classifier, quality scorer);
- an **individual**, suggested by the **identifier**.

The only input all of this shares is the full scene image. Everything after the detector works on the crops of one category's boxes.

## One chain per category

So each annotation category has its own chain:

1. a **detector** finds the boxes of that category in the full image;
2. the **checks** for that category look at each crop (is it usable, which side);
3. the **identifier** for that category suggests which individual each crop shows.

A population runs one chain for each category it has enabled under **Settings → Categories**, in that order, with the primary category first. A population can therefore have several identifiers, one per category: for example a dorsal fin identifier and an eye patch identifier for the same animals. The primary category's identifier is the population's main one.

![The full scene image feeds one chain per enabled category: dorsal fin and eye patch each run a detector, checks and an identifier and produce annotations with category, side and ID; a category with no detector (here Head) is annotated by hand. Each step runs the model in its slot.](/diagrams/core-concepts/cc-category-pipelines.svg)

## Every model declares its category

Each detector, check and identifier names the **annotation category** it works on: for a detector, the category its boxes carry; for a check or an identifier, the category of the crops it takes. The category is part of the model card the training toolkit uploads (`annotation_category`), and platform administrators can see and set it in the platform [ML Center](/web/platform-admin/ml-center/#the-model-list). A model without a category can't be deployed.

## Model slots

A **slot** is one place in the pipeline: a population, an annotation category and a model type. Each slot has at most one current model.

- **Deploying** a model version makes it the current model of its slot, and the model it replaces is remembered. Ending the deployment goes back to that model when it is still deployed and approved.
- **System defaults** fill system slots: the shared detectors and checks (FIN_DETECT, VVI_DETECT, FIN_SIDE and the eye patch detector).

For each step, finwave uses:

1. the population's own model for that category and type, if it has one;
2. otherwise the system default, for detectors and checks. Identifiers are never shared: a population's identifier is its own.

Each change of a slot appears in the population's recent activity, for example "Dorsal fin identifier: NKW_miew_id v2 replaced NKW_old v1".

## When a slot is empty

- **No detector** for a category: nothing finds those boxes, so that category is annotated by hand.
- **No check**: that check is skipped, and the crops go straight to the next step.
- **No identifier**: the boxes are found and checked, but get no identification suggestions.

Who decides which model fills a slot follows the normal review: see [Model review](/web/ml-center/model-review/) and [How models reach runners](/web/platform-admin/ml-center/#how-models-reach-runners).

:::note
Populations keep the models their pipeline ran before slots existed. The dorsal fin and eye patch chains still run for every population, and a primary-category identifier that has no detector of its own category (for example a head identifier) runs on the dorsal fin chain until a detector for its category is deployed.
:::

## Saved pipelines: follow or pin

Most populations run the default pipeline, built from their slots as above. A population with its own saved pipeline (made in the pipeline builder) chooses per model step:

- **Follow the population's model**: the step runs the population's current model for its category and type, and changes when a new one is deployed. If the population has none, the step is skipped and that category is annotated by hand.
- **Pinned**: the step keeps the one model it names, whatever is deployed later.

The step's **Model** section in the pipeline builder shows which, for example "This population's dorsal fin identifier (NKW v2)" or "Pinned to NKW v1". Only the population's administrators and platform administrators can switch it. See [Pipeline builder](/web/platform-admin/ml-center/#pipeline-builder).

## Related

- [Annotations](/web/core-concepts/annotations/): categories, sides and the primary category
- [Platform ML Center](/web/platform-admin/ml-center/#model-slots): model slots and deployments
- [Model review](/web/ml-center/model-review/)
- [ML Center Overview](/web/ml-center/overview/)
