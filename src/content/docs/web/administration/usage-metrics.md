---
title: "Usage Metrics"
description: "Platform-wide activity analytics, performance timings and analyst workload for administrators"
sidebar:
  order: 8
quickRef:
  - "Platform-admin only. Platform tools → Monitoring & Support → Usage Metrics"
  - "Sections: Overview, Activity, Engagement, Performance, Reach, Workload — each has its own link"
  - "Top-bar filters apply everywhere: population, role, period (Today … Last 12 months, or custom up to a year; default 30 days)"
  - "Days and hours are counted in your time zone; filters stay in the address"
  - "Overview tiles compare the period with the previous one: active users, sessions, encounters, images, analysed, reviews, problem reports"
  - "Funnel: Encounters → Images → Reviews → Matches. Engagement buckets by events: Casual 1–5 … Power 100+"
  - "Performance: p50/p95 timings for page loads, searches, annotator image loads and annotation saves; HD image use"
  - "Workload: analyst speed and share; Analyst report = printable PDF for the selected population, role and period"
  - "For platform health, not individual performance evaluation — use accordingly"
---

## What you'll learn

- What the usage metrics dashboard shows
- How the filters work
- What each section contains
- How to produce the analyst productivity report

## What are usage metrics?

The usage metrics dashboard gives platform administrators a view of how finwave is used across all populations and organizations: activity, engagement, performance as users experience it, reach, and analysis workload.

:::note
Usage metrics is a **platform administration** feature, available only to finwave platform administrators. Population-specific analytics are available through the Workbench analysis tools.
:::

## Accessing the dashboard

From the platform tools, open **Usage Metrics** (in the Monitoring & Support group). The dashboard has its own rail: **Overview**, then the sections **Activity**, **Engagement**, **Performance**, **Reach** and **Workload**. Each section has its own address, so Back and Forward move between sections.

## Filters

The top bar holds three filters that apply to every section:

- **Population** -- All populations, or one population.
- **Role** -- All roles, or one role.
- **Period** -- Today, Last 7 days, Last 30 days (default), Last 90 days, Last 12 months, or a **Custom range** of up to one year.

Days and hours are counted in your own time zone. The filters are kept in the address, so a reload or a shared link shows the same view. The bar also has a refresh button and a link to this page.

## Overview

Seven tiles for the selected period: **Active users**, **Sessions**, **Encounters created**, **Images uploaded**, **Encounters analysed**, **Annotations reviewed** and **Problem reports**. Each shows the change against the previous period of the same length (for example "+12% vs the previous 30 days"). Click a tile to open the section behind it.

![The Usage Metrics Overview: population, role and period filters above seven tiles with change against the previous period, beside the section rail.](/screenshots/web/administration/adm-usage-overview.png)

## Activity

- **Daily Active Users** -- distinct users active each day.
- **Sessions per Day** -- a session ends after 30 minutes without activity.
- **New Accounts** -- accounts by registration date.
- **Peak Usage** -- the five busiest hours by event count.
- **Activity Heatmap** -- events by day of week and hour. Useful for planning maintenance windows and releases.

## Engagement

- **Workflow Funnel** -- distinct items through each stage: **Encounters → Images → Reviews → Matches**, with the conversion between stages.
- **Engagement Distribution** -- users bucketed by their number of events in the period:

  | Bucket | Events in the period |
  |--------|---------------------|
  | **Casual** | 1–5 |
  | **Light** | 6–20 |
  | **Active** | 21–50 |
  | **Heavy** | 51–100 |
  | **Power** | More than 100 |

  ![The workflow funnel from encounters to images, reviews and matches, and the engagement buckets from Casual (1–5 events) to Power (more than 100).](/diagrams/administration/adm-usage-funnel.svg)

- **Top Users** -- the 15 most active users by event count.
- **Feature Adoption Trends** -- weekly counts for the top 10 event types.
- **Top Individuals Viewed** -- the individuals whose profiles are opened most.

## Performance

- **Performance Timing** -- count, p50, p95, mean and max time for operations such as page loads, encounter page and individual profile loads, timeline loads, encounter and individual searches, annotator image and HD image loads, and annotation saves.
- **Timing Over Time** -- daily p50 and p95 per operation.
- **HD Image Use** -- who loads HD images in the annotator, how often, and how long they take.
- **Event Breakdown** -- share of all recorded events by type.
- **Search filter customisation** -- how users customise their search filters.

## Reach

- **Population Activity** -- events, users and events per user for each population.
- **Platform Usage** -- activity by platform: Desktop Web, Mobile Web, Desktop App.
- **Language adoption** -- which languages people use finwave in.
- **Email Click Tracking** -- clicks on links in finwave's e-mails, by campaign and per day.
- **User Activity Map** -- where located activity happens, on a coarse grid.

## Workload

How analysis work is spread across analysts. Extra filters: **Fusion** (any, with or without co-occurrence fusion) and **Encounter size** (small ≤5 images, medium 6–30, large >30). Panels show each analyst's median speed, each analyst's share of encounters, the effect of fusion, and completed analyses.

### Analyst report

**Analyst report** opens a printable **Analyst productivity** report for the selected population, role and period: totals (encounters analysed, analysts, images, annotations confirmed, median time per encounter), a chart of each analyst's share of encounters analysed, and the analysts ranked by encounters analysed. It always uses the light, paper style; use your browser's print dialog to save it as PDF.

:::note
Usage metrics show aggregate activity patterns. They are designed for understanding platform health, not for evaluating individual performance. Use this data responsibly.
:::

## Related

- [Population Settings](/web/administration/population-settings/) -- per-population configuration
- [Workbench Overview](/web/workbench/overview/) -- population-level analysis tools
- [ML Center Overview](/web/ml-center/overview/) -- ML model performance metrics
