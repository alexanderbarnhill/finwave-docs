---
title: "Social Network Analysis"
description: "Generate social network graphs from co-occurrence data with significance testing and community detection"
sidebar:
  order: 1
quickRef:
  - "What it shows: which individuals are identified together more often than chance, and the communities they form"
  - "Two animals identified in the same encounter form an edge. Only confirmed identifications count"
  - "Edge weight: Simple Ratio Index by default (SRI); HWI, TWI (= SRI here) and raw counts also available"
  - "Edge significance test on by default (200 permutations): edges explained by sighting effort alone are hidden — toggle 'Show effort-artifact edges' to see them"
  - "Age cohort version is optional: with one you get the cohort lens (cohort colours, edge filter, mixing matrix)"
  - "Min sightings (default 1) drops thinly-sighted animals; min encounter size (default 2) drops small encounters"
  - "Algorithms: Louvain (default), edge betweenness (Newman & Girvan), label propagation (non-deterministic)"
  - "Management areas: restrict Encounters (ties measured inside the areas) or Individuals (areas choose who appears)"
  - "Result views: Graph, Mixing matrix (with cohorts), Kinship check (with Show known kinship on)"
  - "Communities + modularity are computed at run time on the full network — they don't recompute under filtering"
---

## What you'll learn

- What Social Network Analysis (SNA) shows and why it matters
- How co-occurrence data drives the network graph
- Which settings are available and what they affect
- How to read and style the result
- How cohorts filter what edges you see
- How to compare the SNA result against your catalog kinship graph

## What is Social Network Analysis?

Social Network Analysis builds an interactive network graph of your population from encounter co-occurrence data. Two animals identified in the same encounter form a network edge; the more often they are seen together relative to how often each is seen, the heavier the edge. A significance test hides ties that sighting effort alone would explain, and a community-detection algorithm groups densely-connected animals into clusters that often correspond to real social units -- family groups, foraging parties, persistent associations.

![Four encounters turn into pair weights (for example A and B: 2 of 3 encounters, SRI 0.67), a significance test hides effort-artifact edges, and community detection splits the animals into two groups.](/diagrams/workbench/an-sna-cooccurrence-to-graph.svg)

This is valuable for:

- Identifying stable social groups
- Tracking changes in association patterns over time
- Discovering which individuals serve as connectors between groups
- Validating known social structure against the data

To look at one group and everyone seen with it rather than the whole population, use [Seeded Cohort Analysis](/web/workbench/analyses/seeded-network/).

![A social network graph of the population with nodes coloured by age/sex cohort, the Show known kinship toggle and cohort legend above it, and the diagnostics strip showing nodes, edges, communities, modularity and index.](/screenshots/web/workbench/an-sna-graph-result.png)

## Prerequisites

1. **Encounters with more than one identified animal.** Encounters with a single animal produce no edges.
2. **(Optional) An [age cohort version](/web/administration/age-cohorts/).** With one, every edge instance is labelled with the cohort each animal was in at the encounter date, which adds the cohort filter and mixing matrix. Without one, the network still runs as a plain co-occurrence and community graph.
3. **(Optional) An active [catalog graph](/web/workbench/catalog-builder/)** for the kinship overlay, kinship check, side-by-side compare and kinship bias documented in [Catalog vs SNA](/web/workbench/analyses/sna-catalog-compare/).

## Submitting a new analysis

Open **Workbench → Analyze → Social network** and click **New analysis**. The drawer has these sections:

### Date range and name

**Name**, **Start Date** and **End Date** are required. Only encounters in the window are used; the end date includes the whole day.

**Age Cohort Version** is optional. Pick the active or an archived version, or **None -- no age/sex lens**. The version is snapshotted into the result, so later changes to the cohort definitions don't affect it.

### Network parameters

| Setting | What it does | Default |
|---|---|---|
| **Min sightings per individual** | Drop animals seen in fewer encounters in the date range. Too few sightings make association values unreliable; 5 is a typical choice. | 1 (no filter) |
| **Min encounter size** | Ignore encounters with fewer identified animals. | 2 |
| **Community detection algorithm** | How the graph is partitioned (see below). | Louvain |
| **Association index** | How edges are weighted (see below). | Simple Ratio Index (SRI) |
| **Test edge significance** | Hide edges consistent with chance given each animal's sighting frequency. | On |
| **Permutations** | Swap-randomisations behind the significance test. Lower it for very large populations. | 200 |
| **Bias toward known kinship** | Add a weight bonus between known kin before community detection. See [Kinship-weighted SNA](/web/workbench/analyses/sna-catalog-compare/#kinship-weighted-sna). | Off |

An **Assumptions** note in the drawer spells out the model: each encounter is one sample, two animals are associated when identified in the same encounter, repeat encounters on one day count separately, and the significance test is one-tailed (it finds ties stronger than chance, not avoidance).

### Management areas (optional)

This section appears when the population has [management areas](/web/administration/management-areas/). Navigate the hierarchy -- layers, then their areas, then sub-areas -- and select any number at any level. Your most recently created layer is at the top and expanded.

With at least one area selected, **What the areas restrict** chooses the mode:

- **Encounters: measure ties inside the areas** (default) -- only encounters inside the areas count, for ties, sighting counts and the significance test.
- **Individuals: show animals seen in the areas** -- the areas choose who appears (animals with at least *Min sightings* encounters inside them), and their ties are measured over all their encounters in the date range.

Leave the section empty to use the whole population.

## Edge weights and significance

| Association index | Meaning |
|---|---|
| **Simple Ratio Index (SRI)** *(default)* | Encounters together divided by encounters with either animal (0 = never together, 1 = always together). |
| **Half-Weight Index (HWI)** | Encounters together divided by encounters together plus half the encounters with only one of the pair. Corrects for animals present but not identified. |
| **Twice-Weight Index (TWI)** | With encounters as samples no pair is ever "seen apart" in one sample, so it equals SRI. |
| **Raw co-occurrence count** | Number of shared encounters. Not corrected for sighting effort, so heavily sighted animals look more connected; kept for comparison. |

With **Test edge significance** on, the analysis compares each observed edge against randomised versions of the data that keep every animal's number of sightings and every encounter's size. Edges that don't beat this null are *effort artifacts*: they are hidden by default and can be shown with **Show effort-artifact edges** above the graph.

## Community detection

| Algorithm | Best for | Notes |
|---|---|---|
| **Louvain** *(default)* | Most populations. Fast, scales well, good modularity on dense networks. | Greedy modularity optimisation. |
| **Edge betweenness (Newman & Girvan)** | Smaller, more deeply-structured networks where the *boundary* between groups matters more than raw modularity. | Slower. Preserves classical SNA structure. |
| **Label propagation** | Quick exploratory partitions; a sanity check against Louvain. | Non-deterministic -- different runs can produce different communities. |

Modularity measures how cleanly separated the communities are: higher means stronger community structure, with values above ~0.4 typically considered meaningful.

:::tip
Compare detected communities against your existing knowledge of the population. Unexpected groupings can reveal associations you hadn't documented; expected groups that fail to appear may indicate gaps in observation data.
:::

## Reading the result

Click a finished job in the job list to show its result (see [Running Analyses](/web/workbench/analyses/running-analyses/) for the job list and details panel). Large networks are laid out in the background, so the page stays responsive while the graph is arranged. Warnings about the result (for example about the management-area data) appear as a band above it.

### Toolbar

- **Result view** -- **Graph**, **Mixing matrix** (when the run has cohort data) and **Kinship check** (when Show known kinship is on).
- **Style** -- Reset styling; **Layout** (Force-directed, Degree-centered, Spring, Circle, Grid); labels and label colours; node colour, size and opacity, **Color by community**, or **Color by age cohort** (only when the run used an age cohort version; the two options exclude each other, and with both off nodes use the single node colour); edge colour, width and opacity; background colour or a transparent background.
- **Compare** -- open the [side-by-side catalog comparison](/web/workbench/analyses/sna-catalog-compare/#side-by-side-compare-view).
- **Fit graph to view** -- recenter on the full graph.
- **Export** -- save the graph as **PNG** or **SVG**. Exports have no background.

### Overlays

- **Show known kinship** -- layer catalog kinship edges on the graph. See [Kinship overlay](/web/workbench/analyses/sna-catalog-compare/#kinship-overlay).
- **Show effort-artifact edges** -- appears when the significance test ran; shows the edges that did not beat the permutation null.

### Cohort filter

When the analysis has cohort data, a **Show** dropdown sits above the graph:

| Mode | What it shows |
|---|---|
| **All edges** | Every edge, regardless of cohort. The cohort chips are a colour legend only. |
| **Edges touching any selected cohort** | Edges where at least one encounter had at least one endpoint in a selected cohort. Surfaces *boundary* edges. |
| **Edges between selected cohorts** | Edges where at least one encounter had *both* endpoints in selected cohorts. Surfaces *within-group* structure. |

![The same network under the three Show modes: all edges, only edges touching the selected calf and juvenile cohorts, and only edges between them.](/diagrams/workbench/an-sna-cohort-filter.svg)

In the two filter modes the chips are toggleable. With no chips selected, the graph and matrix are empty and a hint says so.

### Mixing matrix

The **Mixing matrix** view shows co-occurrence counts between every cohort pair. It follows the cohort filter, so it counts exactly the instances the graph shows; its subtitle reads "All co-occurrences" or "Matches the current edge filter". Switch between **Raw counts** and **Row-normalized** (what fraction of cohort X's co-occurrences were with cohort Y).

### Diagnostics strip

- **Nodes** / **Edges** follow the filter; a faint `/ total` shows when the filter is restricting them.
- **Communities** / **Modularity** are computed at analysis time on the full network and don't recompute under filtering (marked with an info icon).
- **Index** -- the association index used.
- **Significant edges** -- how many observed edges beat the permutation null, and the share.

### About this graph

The details panel opens with **About this graph**: what the graph shows (nodes, edges, weighting, colouring, significance test), the current view (filters applied, how many individuals and edges are shown), the selection and filters the job ran with (date range, management areas and their mode, thresholds, edge weight, significance test, communities, cohorts, kinship bonus), the result (individuals, edges, edges stronger than chance, encounters in the areas, communities, modularity) and the assumptions. Use it when writing up or citing a result.

Below it, **Saved comparisons** lists the [comparison snapshots](/web/workbench/analyses/sna-catalog-compare/#comparison-snapshots) saved for this job.

## Access

Social Network Analysis is a Workbench tool that requires finwave Pro. Your population administrator controls which roles can access it through the [Workbench Access](/web/administration/workbench-access/) settings. The same grant covers Seeded Cohort and Capture History. By default, administrators and professionals have access; experts and novices do not unless explicitly granted.

## Related

- [Running Analyses](/web/workbench/analyses/running-analyses/) -- the job list, details panel and re-running
- [Seeded Cohort Analysis](/web/workbench/analyses/seeded-network/) -- the network around a focal group
- [Catalog vs SNA](/web/workbench/analyses/sna-catalog-compare/) -- kinship overlay, kinship check, side-by-side compare, snapshots and kinship-weighted bias
- [Age Cohorts](/web/administration/age-cohorts/) -- the optional cohort lens
- [Catalog Builder](/web/workbench/catalog-builder/) -- where kinship data comes from
- [Workbench Overview](/web/workbench/overview/) -- all Workbench tools and how access works
