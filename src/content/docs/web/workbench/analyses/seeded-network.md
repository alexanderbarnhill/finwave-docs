---
title: "Seeded Cohort Analysis"
description: "Plot a focal cohort from a catalog graph together with every individual seen with it"
sidebar:
  order: 2
quickRef:
  - "What it shows: a focal cohort (the seeds) plus every individual identified in the same encounter as a seed in the date range"
  - "The seeds are the individuals of a catalog graph you pick — build one in the Catalog Builder first"
  - "Settings: name, seed graph, start and end date (all required); association index (SRI default); edge significance (on, 200 permutations); community detection (off by default)"
  - "Filters: min sightings, min encounters with the cohort, min encounter size. Seed animals are always kept"
  - "Optional management areas: restrict Encounters, or use them to choose which neighbours stay (Individuals)"
  - "Relationship filter: All relationships / With the cohort / Within the cohort"
  - "Edges are coloured by class: seed–seed, seed–neighbour, neighbour–neighbour. Seeds and neighbours styled separately"
  - "Descriptive by design — 'who travels with these animals'. Turn on community detection to colour the neighbourhood by community"
  - "Uses the Social Network Analysis grant — requires finwave Pro and per-role access"
---

## What you'll learn

- What a seeded cohort analysis shows and how it differs from the whole-population network
- How to pick the focal cohort and tune the neighbourhood
- How to read and style the result

## What is a seeded cohort analysis?

A [Social Network Analysis](/web/workbench/analyses/social-network/) looks at the whole population. A seeded cohort analysis starts from a group you choose -- for example a matriline, a pod or a study group -- and plots it together with every individual that was identified in the same encounter as any member of the group. It answers "who travels with these animals, and how strongly?"

The focal individuals are the **seeds**; the individuals found around them are **neighbours**.

![Seeds from a catalog graph in the centre with every animal seen in an encounter with them around them; edges are classed seed–seed, seed–neighbour and neighbour–neighbour.](/diagrams/workbench/an-seeds-and-neighbours.svg)

![A seeded cohort graph in the Seed-centered layout: the seed animals J35 and J26 in the centre and the neighbours seen with them around them, with the metrics row below.](/screenshots/web/workbench/an-seeded-graph.png)

## Before you start

The focal cohort comes from a catalog graph. Build one in the [Catalog Builder](/web/workbench/catalog-builder/) containing the animals you want to study. If the population has no catalog graphs, the drawer says so.

## Submitting a seeded analysis

Open **Workbench → Analyze → Seeded cohort** and click **New seeded analysis**.

### Seed graph and date range

- **Name** -- shown in the job list, as the graph title and in export file names. Required.
- **Seed graph** -- the catalog graph whose animals are the focal cohort. The population's active graph is marked. Required.
- **Date range** -- only encounters in this range are used. Required; the end date includes the whole day.

### Edge weighting and significance

- **Association index** -- Simple Ratio Index (SRI, default), Half-Weight Index (HWI), Twice-Weight Index (TWI) or Raw co-occurrence count. See [Edge weights and significance](/web/workbench/analyses/social-network/#edge-weights-and-significance).
- **Test edge significance** (on by default) with **Permutations** (200) -- swap-randomises the neighbourhood's sightings and hides ties consistent with chance given how often the animals are photographed.

### Community detection

Off by default: the seeded plot is descriptive. Turn on **Run community detection** and pick an **Algorithm** (Louvain, Edge betweenness, Label propagation) to colour the neighbourhood by community.

### Network filters (optional)

| Filter | What it does | Default |
|---|---|---|
| **Min sightings (with or without a seed)** | Drop neighbours seen in fewer encounters in the date range. | 1 |
| **Min encounters with the cohort** | Drop neighbours that appear in fewer encounters that include a seed -- keeps only animals that repeatedly turn up with the cohort. | 1 |
| **Min encounter size** | Ignore encounters with fewer identified animals. | 2 |

Seed animals are always kept, whatever the filters.

### Management areas (optional)

As in the whole-population analysis, you can pick layers, areas and sub-areas. With areas selected, **What the areas restrict** offers:

- **Encounters** (default) -- only encounters inside the areas count, both for finding neighbours and for measuring ties.
- **Individuals** -- neighbours are found and ties measured over the whole date range, then only neighbours with at least *Min sightings* encounters inside the areas are kept.

## Reading the result

Click a finished job to show it (see [Running Analyses](/web/workbench/analyses/running-analyses/)). The toolbar offers:

- **Relationship filter** -- **All relationships** (every tie in the neighbourhood), **With the cohort** (ties that involve a seed), or **Within the cohort** (only ties between seeds). Outside "All relationships", neighbours left without an edge are hidden; seeds always stay.
- **Style** -- Reset styling; **Layout** (Force-directed, Seed-centered, Spring, Circle, Grid); labels; seed and neighbour colours and sizes; colours for **Seed–seed**, **Seed–neighbor** and **Neighbor–neighbor** edges; edge width; background.
- **Fit graph to view**
- **Export** -- PNG or SVG.

![The seeded result under the three relationship filters: all relationships, only ties with the cohort, and only ties within the cohort.](/diagrams/workbench/an-seeded-relationship-filter.svg)

When the significance test ran, **Show effort-artifact edges** reveals the ties that did not beat the permutation null.

The metrics row shows nodes, edges, communities and modularity (when community detection ran), the association index and the share of significant edges. When the relationship filter hides part of the network, a **Showing** count comes first; the other figures always describe the whole network.

The details panel holds the settings the job ran with and **About this graph**, which describes the focal cohort, the date range, areas, thresholds and results in plain sentences.

## Access

Seeded Cohort Analysis uses the Social Network Analysis grant in [Workbench Access](/web/administration/workbench-access/) and requires finwave Pro. By default, administrators and professionals have access; experts and novices do not unless explicitly granted.

## Related

- [Social Network Analysis](/web/workbench/analyses/social-network/) -- the whole-population network
- [Running Analyses](/web/workbench/analyses/running-analyses/) -- the job list, details panel and re-running
- [Catalog Builder](/web/workbench/catalog-builder/) -- where seed graphs are built
- [Management Areas](/web/administration/management-areas/) -- defining the areas used to restrict an analysis
