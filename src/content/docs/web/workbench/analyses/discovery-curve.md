---
title: "Discovery Curves"
description: "Visualize new individual discovery rates and assess population saturation"
sidebar:
  order: 4
quickRef:
  - "What it plots: cumulative count of distinct individuals (y) against encounter date (x), one point per encounter"
  - "An individual adds to the curve at its first counted sighting in the date range"
  - "Settings: name, start and end date (required), optional min/max age in years (fractions allowed), curve colour, axis colour, label size (≥ 8)"
  - "Age filter uses age at the encounter from date of birth; animals with no birth date are always included"
  - "Counts confirmed identifications only; hidden and deleted encounters left out, imported encounters included"
  - "Hover a point: date, encounter #, new in that encounter, cumulative total. Export as PNG or SVG"
  - "Steep = still finding new individuals; flattening = approaching saturation; stepped = survey effort comes in seasons or campaigns"
  - "Workbench tool with its own grant (Discovery Curve) — requires finwave Pro and per-role access"
---

## What you'll learn

- What a discovery curve shows and why it matters
- How to run one and which settings are available
- How to interpret the curve shape

## What is a discovery curve?

A discovery curve plots the running total of distinct individuals identified in your population over time. The x-axis is the encounter date and the y-axis is the cumulative number of individuals discovered so far.

This is one of the most fundamental analyses in population ecology. It tells you whether you are still finding new members of the population or whether you have identified most of them.

![A discovery curve rising steeply then flattening, with a tooltip showing a point's date, encounter number, new individuals and cumulative total.](/screenshots/web/workbench/an-discovery-curve-result.png)

## Running a discovery curve

Open **Workbench → Analyze → Discovery curve** and click **New analysis**. The drawer asks for:

| Setting | What it does |
|---|---|
| **Name** | Shown in the job list, as the chart title and as the export file name. Required. |
| **Start Date** / **End Date** | Only encounters in this window count. Both are required; the end date includes the whole day. |
| **Min Age (years)** / **Max Age (years)** | Only count individuals within this age at the time of the encounter. Fractions such as 2.5 are allowed. Leave blank for no bound. |
| **Curve Color** / **Axis Color** | Colours of the curve and of the axes and labels. |
| **Label Size** | Base font size for axis titles and tick labels; at least 8. |

Age is worked out from each individual's date of birth at the encounter date. Individuals with no date of birth are always included, even when an age filter is set.

The job list, details panel, re-running and deleting work as described in [Running Analyses](/web/workbench/analyses/running-analyses/).

## How it works

The analysis takes every counted sighting in the date range, orders the encounters chronologically, and walks through them one by one. Each encounter becomes one point on the curve; an individual adds to the total the first time it is seen.

![Five encounters in date order and the resulting curve: 2, 3, 3, 5 and 5 distinct individuals, each animal counted the first time it is seen.](/diagrams/workbench/an-discovery-curve-how.svg)

Only confirmed identifications count. Hidden and deleted encounters are left out; imported encounters are included. These are the same sightings the composition breakdown and capture history count.

Hover over a point to see its date, the encounter's position in the sequence, how many individuals were new in that encounter, and the cumulative total. If no identified individuals were sighted in the period, the result says **Nothing to plot**.

:::note
The accuracy of the discovery curve depends on your encounter data having reliable dates. If historical sighting dates are approximate or missing, the early portion of the curve may not reflect actual discovery patterns.
:::

### Details and export

The details panel lists the settings used plus a **Data** group: animals in the population, identification links, visible encounters, unique sightings counted, and **Encounter groups** — the number of encounters plotted, which is the number of points on the curve (one per encounter). Use these to sanity-check the result against your catalog.

**Export** saves the chart as **PNG** or **SVG**.

## Interpreting the curve shape

The shape of the discovery curve tells you about the state of your population knowledge.

**Steep and rising** -- you are still discovering new individuals at a high rate. This is typical for populations where survey effort is increasing or where the population is large relative to your observation coverage. There are likely many more individuals to find.

**Flattening (approaching an asymptote)** -- the rate of new discoveries is slowing. You are beginning to reach saturation, meaning you have identified a large proportion of the population. The curve's asymptote gives a rough estimate of total population size.

**Flat (plateau)** -- you have not discovered new individuals for an extended period. This suggests you have identified nearly all individuals in the population, or that your survey effort has stopped.

**Stepped** -- periods of rapid discovery followed by plateaus. This often reflects seasonal survey patterns or intermittent research campaigns. The plateaus correspond to off-seasons or gaps in effort.

![Four illustrative discovery curve shapes: steep, flattening towards an asymptote, plateaued, and stepped by survey season.](/diagrams/workbench/an-discovery-curve-shapes.svg)

:::tip
A curve that never flattens does not necessarily mean the population is enormous. It may indicate inconsistent survey effort or a highly mobile population that moves through your study area unpredictably. Consider pairing discovery curve analysis with survey effort data for a more complete picture.
:::

## What saturation means

When the discovery curve begins to flatten, you are approaching population saturation -- the point at which additional survey effort yields diminishing returns in terms of new individuals. This is informative for:

- **Estimating population size** -- the asymptote of the curve provides a rough ceiling estimate
- **Planning survey effort** -- if the curve is still steep, continued effort is likely to be productive
- **Assessing catalog completeness** -- a flattened curve suggests your catalog is a good representation of the actual population

## Access

Discovery Curves is a Workbench tool with its own grant that requires finwave Pro. Your population administrator controls which roles can access it through the [Workbench Access](/web/administration/workbench-access/) settings.

By default, administrators and professionals have access. Experts and novices do not unless explicitly granted.

## Related

- [Running Analyses](/web/workbench/analyses/running-analyses/) -- the job list, details panel and re-running
- [Workbench Overview](/web/workbench/overview/) -- all Workbench tools and how access works
- [Composition Analysis](/web/workbench/analyses/composition/) -- demographic breakdown of the population
- [Capture History Export](/web/workbench/analyses/capture-history/) -- capture history matrices for mark-recapture analysis
- [Individuals](/web/core-concepts/individuals/) -- how individuals are represented in finwave
