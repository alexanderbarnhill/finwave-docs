---
title: "Composition Analysis"
description: "Analyze the sex and age-cohort breakdown of the individuals sighted in a date range"
sidebar:
  order: 5
quickRef:
  - "What it shows: individuals sighted in the date range, broken down by sex and age cohort"
  - "Needs an active age cohort version with an Unknown cohort — the drawer warns and links to Age Cohorts when missing"
  - "Age cohort per animal: a manual age class matching a cohort wins; otherwise age at the end date from date of birth; no match → Unknown"
  - "Settings: name, start and end date (required), Include individuals with unknown sex and age (on by default)"
  - "Turning Include unknown off drops only animals whose sex AND age are both unknown"
  - "Result views: Sex × Age, Sex Only, Age Only; values as Counts or Proportions. Export PNG or SVG"
  - "Counts confirmed identifications only; hidden and deleted encounters left out, imported encounters included"
  - "A high Unknown share means low signal in the rest — look at it before reading the sex ratio"
  - "Workbench tool with its own grant (Population Composition) — requires finwave Pro and per-role access"
---

## What you'll learn

- What Composition Analysis shows and why it matters
- How each individual is assigned a sex and an age cohort
- How to run the analysis and switch between views
- How to interpret demographic breakdowns

## What is Composition Analysis?

Composition Analysis produces a demographic breakdown of the individuals sighted in your population during a date range, by sex and by age cohort. It shows you the proportions of males, females, calves, juveniles, adults and other categories -- a snapshot of the population's demographic structure.

Understanding composition is essential for assessing population health, reproductive potential, and long-term viability. A population skewed toward older individuals or one sex may face different conservation challenges than a balanced one.

![A composition breakdown with Sex × Age and Counts selected: a bar chart of individuals per age cohort, coloured by female, male and unknown sex.](/screenshots/web/workbench/an-composition-result.png)

## Before you start: age cohorts

The breakdown uses your population's **active age cohort version** (see [Age Cohorts](/web/administration/age-cohorts/)). The version must include an **Unknown** cohort to receive animals whose age is not known.

If no cohorts are configured, the page shows a **No age cohorts configured** warning and the drawer can't be submitted. If the cohorts have no Unknown cohort, the drawer says so and links to Age Cohorts.

## Running a composition breakdown

Open **Workbench → Analyze → Composition** — the page is titled **Composition Breakdown** — and click **New Analysis**. The **New Composition Breakdown** drawer asks for:

| Setting | What it does |
|---|---|
| **Name** | Shown in the job list, as the chart title and as the export file name. Required. |
| **Start Date** / **End Date** | Only individuals sighted in this window are counted. Both are required; the end date includes the whole day. |
| **Include individuals with unknown sex and age** | On by default: unknowns are counted in the Unknown categories. Turn it off to leave out individuals whose sex and age are *both* unknown. |

The drawer also shows which age cohort version will be used. The job list, details panel, re-running and deleting work as described in [Running Analyses](/web/workbench/analyses/running-analyses/).

## How it works

The analysis finds every distinct individual with a counted sighting in the date range -- confirmed identifications only, hidden and deleted encounters left out, imported encounters included -- and classifies each one:

- **Sex** -- read from the individual's record as Male, Female or Unknown.
- **Age cohort** --
  1. If the individual has a manual age class that matches a cohort, that cohort is used.
  2. Otherwise its age at the **end date** of the analysis is worked out from its date of birth, and the first cohort (in cohort order) whose age range and sex fit is used.
  3. Individuals with no date of birth, a birth date after the end date, or no matching cohort go into the Unknown cohort.

![How composition assigns cohorts: a matching manual age class wins, otherwise age at the end date picks the first fitting cohort, and anything else goes to Unknown.](/diagrams/workbench/an-age-cohort-assignment.svg)

:::note
If a large proportion of your population has unknown sex or age, the results will be less informative. Improving data completeness directly improves the value of this analysis.
:::

## Viewing the result

Two toggles sit above the chart:

- **Breakdown**: **Sex × Age** (each cohort split by sex), **Sex Only**, or **Age Only**
- **Values**: **Counts** or **Proportions** (percent)

**Export** saves the current chart as **PNG** or **SVG**. The details panel lists the settings, including whether unknowns were included and the cohort version used.

## Interpreting the results

### Age cohort breakdown

The age breakdown shows how your population is distributed across life stages. The categories are the cohorts defined for your population.

A healthy, growing population typically has representation across all age classes, with a reasonable proportion of juveniles indicating ongoing recruitment. A population dominated by adults with few juveniles may indicate low reproductive success.

### Sex ratio

The sex ratio shows the proportion of males to females. In many species, a roughly balanced sex ratio is expected, though natural variation exists.

Significant skew in the sex ratio can indicate:

- **Sampling bias** -- one sex may be easier to identify or more frequently encountered
- **Differential mortality** -- one sex may face higher mortality rates
- **Natural variation** -- some species naturally show skewed ratios

:::tip
When interpreting sex ratios, consider how sex is determined for your study species. If sex identification relies on visual cues that are difficult to assess in the field, you may have a high proportion of "Unknown" entries that skew the apparent ratio. Factor in the unknowns before drawing conclusions.
:::

## Using composition data

Composition Analysis is most valuable when tracked over time. Because each run covers a date range, running the same breakdown for consecutive periods reveals trends:

- Is the population aging without replacement?
- Are juvenile recruitment rates stable, increasing, or declining?
- Has the sex ratio shifted in recent years?

Use **Run again with these settings** on an existing job to repeat it with a different date range.

## Access

Composition Analysis is a Workbench tool with its own grant that requires finwave Pro. Your population administrator controls which roles can access it through the [Workbench Access](/web/administration/workbench-access/) settings.

By default, administrators and professionals have access. Experts and novices do not unless explicitly granted.

## Related

- [Running Analyses](/web/workbench/analyses/running-analyses/) -- the job list, details panel and re-running
- [Age Cohorts](/web/administration/age-cohorts/) -- defining the cohorts this analysis uses
- [Discovery Curves](/web/workbench/analyses/discovery-curve/) -- tracking new individual discovery rates
- [Capture History Export](/web/workbench/analyses/capture-history/) -- capture history matrices for mark-recapture analysis
- [Workbench Overview](/web/workbench/overview/) -- all Workbench tools and how access works
