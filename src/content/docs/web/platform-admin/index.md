---
title: "Platform Administration Overview"
description: "The platform-wide tools available to finwave platform administrators, and who can open them"
sidebar:
  order: 1
quickRef:
  - "Platform administration lives at /administration. Every tool under it needs the platform Administrator role"
  - "Anyone else who opens a platform tool URL is sent to the Forbidden page; the server also refuses its data"
  - "Population and organization admins can open /administration itself, but only to pick a scope from the rail switcher"
  - "Overview lists every tool, grouped: People & Organizations, Populations & Data, Data Sources, Platform, Monitoring & Support"
  - "Problem Reports shows a count of new reports on the Overview and in the rail"
  - "Platform admins also pass every population administrator check, so they can open any population's tools"
  - "Health alerts (e-mail failing, inference failing, runner offline, dead letters growing) arrive as in-app notifications and on System Settings → Overview"
---

## What you'll learn

- Who can use platform administration
- What each platform tool is for
- Where platform health problems are reported

## Who has access

Platform administration is for the people who run finwave itself, not for the people who run a population or an organization.

- **Platform administrators** are accounts with the platform-wide **Administrator** role. You set this role in [User management](/web/platform-admin/people-and-populations/#user-management).
- Every platform tool route is protected by the admin guard. Anyone without the Administrator role who opens one, for example from a shared link, is sent to the **Forbidden** page. The server checks the role on every request as well, so hiding a link is never the only protection.
- An account can hold several platform roles (Administrator and Expert, for example). Each role counts, so an administrator who is also an Expert keeps the admin pages.
- **Population and organization administrators** can open **Administration** (`/administration`), but they don't see the platform tools there. They see a "Select a scope" prompt and pick the organization or population they manage from the switcher in the rail.

Platform administrators also pass every *population* administrator check. You can open any population's administration pages, ML Center, workbench access settings and review tools without being a member. For population-level administration, see [Population Settings](/web/administration/population-settings/) and [Member Management](/web/administration/member-management/).

:::caution
The Administrator role gives full control over every population, user and setting on the platform. Give it only to people who operate finwave.
:::

## The Overview

Open **Administration**. The **Overview** lists every platform tool in groups. The same list appears in the rail on the left of each tool, under a **Platform tools** back link. The rail entry for **Problem Reports** shows how many reports are new.

### People & Organizations

| Tool | What it does |
| --- | --- |
| **Organization Verification** | Review organizations and verify them so they can become population stewards. See [Organization Verification](/web/core-concepts/organization-verification/). |
| **User Management** | Find users, change their platform role, activate or deactivate accounts, create and delete accounts. See [People and populations](/web/platform-admin/people-and-populations/). |

### Populations & Data

| Tool | What it does |
| --- | --- |
| **Population Applications** | Review applications to create new populations, then approve or reject them. |
| **Populations** | Members, pending join requests, active models, encounters and animals for every population. |

### Data Sources

| Tool | What it does |
| --- | --- |
| **finlaunch** | The cloud discovery pipeline for raw population data: sync and discovery jobs, errors and the people using finlaunch, per population. |

### Platform

| Tool | What it does |
| --- | --- |
| **ML Center** | Models, deployed models, training, recipes, pipeline runs, pipelines, fusion, inference workers, drift and public reports across all populations. See [Platform ML Center](/web/platform-admin/ml-center/). |
| **System Settings** | Platform settings, e-mail translations, static pages, API keys, slug requests and feature gates, plus the platform health overview. See [System Settings](/web/platform-admin/system-settings/). |

### Monitoring & Support

| Tool | What it does |
| --- | --- |
| **Problem Reports** | Triage problems users report, and reply to the people who reported them. |
| **Usage Metrics** | Platform usage analytics and the printable analyst report. See [Usage Metrics](/web/administration/usage-metrics/). |
| **Developer Tools** | E-mail template previews and test sends, integrity checks and caption integrity. |
| **Worker Center** | Health, queue depth, recent jobs, dead letters and a round-trip ping for the platform's background workers. |
| **Security Findings** | The latest automated Semgrep scan of the codebase, and the audit catalog. |
| **Datasets** | Every dataset in one place: build detector datasets, and manage frozen datasets, grants, downloads and sharing. |
| **Annotation Campaigns** | Run blinded scoring campaigns against existing annotations. |

Problem Reports, Worker Center, Security Findings, Developer Tools and the analyst report are covered in [Operations and support](/web/platform-admin/operations/).

## Platform health alerts

finwave watches a few things that, when they break, affect every user:

- Outgoing **e-mail** (invitations, notifications, password resets).
- **Inference** pipeline runs failing.
- An enrolled **inference runner** that has stopped reporting.
- Background jobs being **dead-lettered** (set aside as undeliverable).

When one of these goes wrong, every platform administrator gets **one in-app notification per incident**. The notification links to System Settings, where the **Overview** lists every open problem until it clears. See [Needs attention](/web/platform-admin/system-settings/#needs-attention) for what each alert means and what to do first.

## Related pages

- [System Settings](/web/platform-admin/system-settings/)
- [People and populations](/web/platform-admin/people-and-populations/)
- [Platform ML Center](/web/platform-admin/ml-center/)
- [Operations and support](/web/platform-admin/operations/)
- [Roles and permissions](/web/core-concepts/roles-permissions/)
