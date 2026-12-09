---
title: "Populations"
description: "What a population is, including species, regions, joining and visibility"
sidebar:
  order: 3
quickRef:
  - "What it is: the primary scoping unit. Encounters, individuals, annotations, and analyses all belong to one population"
  - "Maps to a real-world study population: species + study area + catalog of identified animals"
  - "Browse + join at /populations (or population switcher → Browse all populations). Search by name, species or region; filter by species, region and joining"
  - "Card buttons: Join population (badge Open, instant) / Request to join (badge Request, admin approves) / Request pending (Pending) / Open population (Member)"
  - "'In preparation' = listed but not open to join yet. 'Members only' = hidden from everyone except members"
  - "Don't 'Create a new population' to join an existing study — use Join / Request to join on the existing card"
  - "Creating one: application with species, location and study area; a platform administrator approves it and you become its first administrator"
  - "Four roles: Novice, Expert, Professional, Administrator. New members start as Novice"
  - "Roles are per population — your role in one has no bearing on another"
  - "ML Center, analyses and population administration are for members only (administration: Administrators)"
---

## What you'll learn

- What a population represents in finwave
- How populations are created
- How to join a population and what the card badges mean
- How populations relate to organizations and encounters

## What is a population?

A population in finwave represents a defined group of individuals of a species that researchers study and track over time. It is the primary organizational unit for all data -- encounters, individuals, annotations, and analyses are all scoped to a population.

A population typically corresponds to a real-world study population: bottlenose dolphins in a specific bay, humpback whales in a breeding ground, or orcas in a particular region. The population defines the species, the geographic study area, and the catalog of known individuals.

![A population contains its encounters, individuals, annotations, analyses, ML models and members; organizations contribute data from outside.](/diagrams/core-concepts/cc-population-scope.svg)

## Creating a population

Any signed-in user can apply to create a new population with **Create a new population** on the populations page. The application asks about the species, the location and the purpose of the study, and lets you outline the **study area** on a map. A platform administrator reviews the application — including any overlap with existing populations' study areas — and approves or declines it.

Once approved, you become the population's first administrator and can configure settings, invite members and start uploading data.

## Joining a population

Open the **populations page** (`/populations`) from the population switcher → **Browse all populations**. Every population you are allowed to see is listed as a card with its banner, species, region and numbers of individuals, photos, encounters and contributors. Use the search box (name, species or region) and the species, region and joining filters to narrow the list. If there is nothing to list, the page says **No populations yet** and offers **Create a new population**; if the list can't be loaded, it says so and offers **Try again**.

### Card badges and buttons

| Badge | What it means | Button |
|---|---|---|
| **Member** | You're already a member. | **Open population** — switches your workspace into it. |
| **Open** | Anyone can join; no approval needed. | **Join population** — one click and you're in. |
| **Request** | An administrator has to approve you. | **Request to join** — sends a request, with an optional message, to the population's administrators. |
| **Pending** | You've already asked and are waiting for a decision. | **Request pending** (disabled). |

Two more badges describe the population itself:

- **In preparation** — the population is still being set up. It is listed, but the button reads **Not open to join yet** and joining is refused.
- **Members only** — the population is hidden from everyone who isn't a member. Members see this badge on their own card.

### What happens after you request to join

The population's administrators get a notification and an email with your message. They approve or decline the request; you are notified either way. If you're approved you join with the **Novice** role. If you don't hear back within a few days, contact the population administrator directly — there's no automatic escalation.

A population that takes join requests cannot be joined directly — membership always goes through an administrator's approval.

![How you become a member: Open populations join instantly as Novice; Request populations go through a pending request that administrators approve or decline; administrators can also add you directly with a chosen role.](/diagrams/core-concepts/cc-population-join-flow.svg)

:::caution[Don't create a new population to join an existing study]
Creating a population is for starting a **brand-new** tracked population (new species, new region, etc.). If the working group you want to contribute to already has a population on finwave, find their card on the `/populations` page and use **Join population** or **Request to join** instead. Creating a duplicate splits the catalog and the encounters across two populations that researchers then have to merge.
:::

### Other ways to become a member

An administrator can add you directly. The population then appears in your population switcher straight away. The administrator picks your role: Novice, Expert, Professional, or Administrator. Each person has exactly one membership — and one role — per population.

### Switching between your populations

The **population switcher** next to the finwave logo lists your populations with their species and your role in each. Almost every page in finwave is scoped to the active population, so the switcher is the single most important navigation control. Opening an encounter from a link switches you to that encounter's population automatically.

## Population roles

Every member of a population has one of four roles: **Novice**, **Expert**, **Professional**, or **Administrator**. Roles determine what the member can see and do within the population, and administrators can fine-tune several permissions per population. See [Roles & Permissions](/web/core-concepts/roles-permissions/).

## Stewards and beneficiaries

A population can name **stewards** — the organizations responsible for it — and **beneficiaries**. Stewards' logos appear at the foot of the population's pages. Population administrators manage them under **Relationships → Stewards & Beneficiaries**.

## Population administration

Population administrators manage the population from **Administration** in the user menu. The left-hand menu is grouped by task: **Catalog** (individuals, review animals, review tasks, profile analysis), **Data Sources** (catalog onboarding, finlaunch, sighting intelligence), **Maintenance** (caption integrity, deleted encounters), **Analysis & ML** (analysis, population data, ML Center, training data), **Community** (members, requests, news), **Public Page**, and **Configuration** (settings, relationships). Some items need finwave Pro. See [Population Settings](/web/administration/population-settings/).

If you open administration for a population you don't administer (for example from a shared link), you see **You don't administer** *population name* with your role in that population, and two buttons: **Switch population** and **Request administrator access**. You can still browse the population's individuals and encounters from the main navigation.

## How populations connect to the rest of finwave

- **Encounters** are submitted to a population and contain the raw photographic observations
- **Individuals** are cataloged within a population and identified across encounters
- **Organizations** contribute data to populations but are managed independently
- **Analyses** (discovery curves, composition breakdowns, capture histories, social networks) are scoped to a single population and can only be run by its members
- **ML models** are configured and evaluated per population; a population's ML Center is open to its members only

:::note
A user can be a member of multiple populations, with a different role in each. Your role in one population has no bearing on your role in another.
:::

## Related

- [Population Settings](/web/administration/population-settings/) -- configuring your population
- [Member Management](/web/administration/member-management/) -- adding members and handling requests
- [Roles & Permissions](/web/core-concepts/roles-permissions/) -- what each role can do
- [Organizations](/web/core-concepts/organizations/) -- how organizations relate to populations
- [Encounters](/web/core-concepts/encounters/) -- the data that lives within populations
