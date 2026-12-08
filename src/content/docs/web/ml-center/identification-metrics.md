---
title: "Identification Metrics"
description: "ID accuracy metric for individual identification models"
sidebar:
  order: 4
quickRef:
  - "ID accuracy = (Confirmed - AnimalIdChanged) / Confirmed × 100"
  - "Every ID change on a confirmed model annotation counts as an error — including filling in an individual where the model gave none"
  - "Denominator is every Confirmed revision for the model, automatic confirmations included"
  - "Shown as the Accuracy column in the Identification table; good at 90+, warning below 70"
  - "Trend down over time often signals retraining is due — common triggers: new individuals, catalog growth, equipment changes"
  - "Distinguish gradual decline (retrain) from a one-time dip (unusual batch of images)"
  - "Researcher review thoroughness directly affects metric reliability — accepted-but-wrong IDs underreport error"
---

## What you'll learn

- What ID accuracy measures and how it is calculated
- Which predictions are included and which are excluded
- What low accuracy means for your identification workflow

## Overview

Identification is the final phase of finwave's ML pipeline. After a feature is detected and its side is classified, an identification model compares the annotation against known individuals in the population and predicts which animal it belongs to. The identification metrics track how often those predictions are correct.

## ID Accuracy

**What it measures:** Of all confirmed ML annotations from the identification model, how many kept the model's ID without a human correction.

> Accuracy = (Confirmed - AnimalIdChanged) / Confirmed x 100

When a researcher reviews an ML annotation and changes the predicted individual ID before confirming, that generates an AnimalIdChanged revision. The metric subtracts those corrections from the total to determine how often the model's ID prediction was right.

![Identification accuracy: confirmed identifications minus those whose individual a reviewer changed, including auto-confirmed matches in the total; example 88%.](/diagrams/ml-center/ml-id-accuracy.svg)

In the ML Center's **Models** section this is the **Accuracy** column of the Identification table. A model's drawer also shows it with an "ID Accuracy" trend chart.

### What is included

- Every AnimalIdChanged revision on the model's annotations counts as a correction, whatever the original value was. If the model left a box without an individual and a researcher fills one in, that also lowers ID accuracy.
- The denominator is every Confirmed revision recorded for the model. Identifications confirmed automatically (see [Automatic identification](/web/administration/sync-settings/)) also record a Confirmed revision and count here.

:::note
ID accuracy therefore answers "how often did reviewers keep the model's ID?" It does not separately measure how often the model fails to recognize individuals it should know.
:::

### Interpreting the values

- **90% or more** (shown as good) -- When the model predicts an individual, it is usually correct. Researchers can trust the suggestions and focus their review on confirming rather than correcting.
- **70-90%** -- The model makes useful predictions but requires regular correction. Researchers should always verify ID suggestions against the catalog.
- **Below 70%** (shown as a warning) -- The model frequently misidentifies individuals. This could indicate that the catalog has grown or changed significantly since the model was last trained, or that image quality varies widely.

:::caution
ID accuracy reflects only the cases where a researcher actively changed the predicted individual. If researchers sometimes accept an incorrect ID without noticing, the true accuracy may be lower than reported. Thorough review practices are essential for both data quality and metric reliability.
:::

### Null values

If no annotations from the model have been confirmed yet (Confirmed = 0), the metric displays as "—". A "Preliminary" chip appears when the model has fewer annotations than the **Metric sample threshold** (default 100, set in Settings › ML settings).

## When to consider retraining

A drop in ID accuracy over time -- visible in the model drawer's **Metrics Trend** (30, 60 or 90 days) -- often signals that the model needs retraining. Common triggers include:

- **New individuals** added to the population that the model has never seen.
- **Catalog growth** that increases the number of possible matches, making the task harder.
- **Changing image conditions** such as new camera equipment or different survey locations.

The trend data in the ML Center helps you distinguish between a gradual decline (likely needs retraining) and a one-time dip (possibly a batch of unusual images).

![Two illustrative ID accuracy trends over 90 days: a gradual decline from about 94% to 76% suggesting retraining, and a short dip that recovers, pointing to an unusual batch of images.](/diagrams/ml-center/ml-id-accuracy-trends.svg)

## Related

- [ML Center Overview](/web/ml-center/overview/) -- How the ML Center works and how metrics are refreshed
- [Detection Metrics](/web/ml-center/detection-metrics/) -- Precision, recall, and bounding box quality
- [Classification Metrics](/web/ml-center/classification-metrics/) -- Side accuracy for classification models
- [Revision Rate](/web/ml-center/revision-rate/) -- Overall human correction effort
- [Individual Profiles](/web/features/individuals/profiles/) -- How individuals are tracked in the catalog
