---
title: "Capture History Export"
description: "Generate capture history matrices for mark-recapture population analysis"
sidebar:
  order: 6
quickRef:
  - "What it produces: a binary individuals × occasions matrix where 1 = sighted in that occasion, 0 = not"
  - "Standard input for capture-mark-recapture (CMR) tools: Program MARK, R packages RMark and marked"
  - "Counts the same sightings as discovery curves and composition: confirmed identifications only; hidden/deleted encounters out, imported in"
  - "Occasions: Monthly (default), Yearly, or Per Encounter (one occasion per calendar day with sightings)"
  - "Only periods with at least one counted encounter become columns — months or years with no sightings are not in the matrix"
  - "Optional filters: Sex (Male/Female/Unknown), Side (Left/Right = confirmed photo of that side), Age Class (free text; blank class = Unknown)"
  - "Four downloads: MARK .inp, CSV matrix, R-ready CSV (single ch column), JSON. Built in the browser from the result"
  - "Preview shows the first 50 individuals; download for the full matrix"
  - "Mean capture probability = sightings ÷ (individuals × periods). Low values + many periods = sparse data"
  - "Uses the Social Network Analysis grant plus its own Pro feature"
---

## What you'll learn

- What a capture history matrix is and why it matters
- How sampling occasions are defined
- How to filter the matrix
- What download formats are available and which tools they work with

## What is a capture history?

A capture history is a binary matrix of individuals and sampling occasions. Each row represents one identified individual, and each column represents one sampling occasion. A cell contains 1 if the individual was sighted during that occasion and 0 if it was not.

This matrix is the standard input for capture-mark-recapture (CMR) population models. It is used by tools such as Program MARK, R packages RMark and marked, and other population analysis software to estimate population size, survival rates, and detection probability.

![Capture history result with the summary strip (15 individuals, 22 periods, 162 total sightings, mean capture probability 49.1%) and a preview matrix of individuals by monthly periods filled with 0s and 1s.](/screenshots/web/workbench/an-capture-history-result.png)

## Creating an export

Open **Workbench → Analyze → Capture history** and click **New export**. The drawer asks for:

| Setting | What it does |
|---|---|
| **Name** | Shown in the job list and used as the download file name. Required. |
| **Start Date** / **End Date** | Only sightings in this window are counted. Both are required; the end date includes the whole day. |
| **Period Type** | How sightings are grouped into occasions (matrix columns): **Monthly**, **Yearly** or **Per Encounter**. |
| **Sex** | All, Male, Female or Unknown. |
| **Side** | All, Left or Right. |
| **Age Class** | A single age class such as Adult or Juvenile. Leave blank for all. |

The job list, details panel, re-running and deleting work as described in [Running Analyses](/web/workbench/analyses/running-analyses/).

## How it works

The analysis takes every counted sighting in the date range and groups the encounters into occasions based on the period type. For each individual and each occasion, the cell is 1 if there is at least one sighting, otherwise 0. Rows are sorted by individual ID.

![Sightings of four individuals across January to June become a matrix of 0s and 1s with one column per month that had sightings; March, with none, gets no column.](/diagrams/workbench/an-capture-history-matrix.svg)

:::note
Only confirmed identifications count. Attested and model-suggested identifications are excluded, as are hidden encounters and encounters that are deleted or being deleted. Imported encounters are included. These are exactly the sightings that discovery curves and composition breakdowns count.
:::

## Sampling occasions

**Monthly** -- encounters are grouped by calendar month (columns labelled `2024-01`, `2024-02`, ...). This is the default and works well for populations with regular survey effort throughout the year.

**Yearly** -- encounters are grouped by calendar year (`2024`). Use this for long-term studies where monthly resolution is not needed or where survey effort is sparse.

**Per Encounter** -- each calendar day with sightings is its own occasion (`2024-06-14`). Several encounters on the same day form one occasion. This gives the finest resolution and the widest matrix.

Only periods that contain at least one counted encounter become columns. A month (or year) with no sightings in the window does not appear as an all-zero column. The first and last periods are clipped to the date range, so a monthly window that starts on the 15th reports its first period from the 15th.

![The same encounters grouped into occasions three ways: by month, by year, and by calendar day, where encounters on one day share an occasion.](/diagrams/workbench/an-capture-period-types.svg)

:::tip
The choice of period type affects model assumptions. Most CMR models assume that capture occasions are discrete and that the population is "closed" within each occasion. Because empty periods are omitted, check the period list before treating columns as equally spaced in time.
:::

## Filters

**Sex** -- include only males, females, or individuals whose sex is unknown. Sex spellings such as M/F are recognised.

**Age class** -- include only individuals whose recorded age class matches (case does not matter). Individuals with no age class count as `Unknown`.

**Side** -- keep only sightings where the animal has a confirmed annotation on that body side (Left or Right) in that encounter. This is relevant for species identified by laterally asymmetric markings, where left-side and right-side catalogs are analyzed separately so one animal is not counted as two marks.

## The result

The result shows a summary strip and a preview of the matrix:

- **Individuals** -- the number of rows
- **Periods** -- the number of occasions
- **Total Sightings** -- the sum of all 1s
- **Mean Capture Prob.** -- total sightings divided by individuals times periods

The preview shows each individual's ID, sex and age class with its 0/1 row, for the first 50 individuals. Download the matrix for the complete data.

A low mean capture probability combined with many periods suggests sparse data, which affects the precision of CMR estimates. Consider a coarser period type or a narrower date range if the matrix is very sparse.

The details panel adds a **Data** group (animals in the population, annotations with an ID, visible encounters, unique sightings) for checking the result against your catalog.

## Download formats

Click **Download** and pick a format. The file is built in your browser from the result. The examples below show the same two individuals over seven monthly occasions (`2024-01` to `2024-07`).

### MARK (.inp)

The native input format for Program MARK. Each line holds a comment with the individual's metadata, the capture history string, a frequency count (always 1 for photo-ID data) and a semicolon.

```
/* HW-001, Sex: Female, Age: Adult */ 1101001 1;
/* HW-002, Sex: Male, Age: Juvenile */ 0110110 1;
```

### CSV matrix

A CSV with one row per individual and one column per period. The first columns hold individual metadata (internal ID, identifier, sex, age class), followed by the period columns with 0/1 values.

```
id,identifier,sex,age_class,2024-01,2024-02,2024-03,2024-04,2024-05,2024-06,2024-07
abc123,HW-001,Female,Adult,1,1,0,1,0,0,1
def456,HW-002,Male,Juvenile,0,1,1,0,1,1,0
```

### R-ready CSV

A CSV for direct import into R with the RMark or marked packages. Instead of separate period columns, the capture history is a single string in the `ch` column. The file name ends in `.r.csv`.

```
id,identifier,sex,age_class,ch
abc123,HW-001,Female,Adult,1101001
def456,HW-002,Male,Juvenile,0110110
```

### JSON

The matrix, the period list (label, start and end date, encounter count per period), the summary statistics and the diagnostic counts. Useful for custom processing.

## Access

Capture History Export is a Workbench tool that requires finwave Pro. It has no grant of its own: roles with the Social Network Analysis grant in [Workbench Access](/web/administration/workbench-access/) can use it.

By default, administrators and professionals have access. Experts and novices do not unless explicitly granted.

## Related

- [Running Analyses](/web/workbench/analyses/running-analyses/) -- the job list, details panel and re-running
- [Discovery Curves](/web/workbench/analyses/discovery-curve/) -- tracking new individual discovery rates
- [Composition Analysis](/web/workbench/analyses/composition/) -- demographic breakdown of the population
- [Individuals](/web/core-concepts/individuals/) -- how individuals are represented in finwave
- [Workbench Overview](/web/workbench/overview/) -- all Workbench tools and how access works
