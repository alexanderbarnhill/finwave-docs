---
title: "Welcome to finwave"
description: "What finwave is, who it's for, key concepts, and where to start"
sidebar:
  order: 1
quickRef:
  - "What it is: a wildlife photo-identification platform — recognising individuals from natural markings"
  - "Built around three things: catalogs of individuals, encounters (raw observations), and identifications (linking the two)"
  - "Every identification carries an evidence tier so you always know how strong the link is"
  - "Audiences: researchers, conservation orgs, citizen-science contributors, field photographers"
  - "Population is the scoping unit — almost every page is scoped to one"
  - "Population roles: Novice, Expert, Professional, Administrator — what you can do depends on your role in each population"
  - "After confirming your email you land on the welcome page: tour, docs, first encounter, find your organization"
  - "Replay the welcome tour any time: user menu → Take a tour"
  - "Bulk historical onboarding: use the desktop client (finlaunch). Day-to-day work: use the web app"
---

## What you'll learn

- What finwave is and what problem it solves
- Who it's for
- The key concepts you'll see again and again
- Where to go next

## What is finwave?

finwave is a platform for **wildlife photo-identification** — the practice of recognising individual animals from photos of their natural markings (dorsal fin nicks, fluke patterns, body scars, eye-patches, and so on).

It is built around three things:

- **Catalogs of individuals** — every recognised animal in a population gets a profile with images, sighting history, and relationships to other individuals.
- **Encounters** — every time an observer photographs a group of animals in the field, the resulting set of photos is recorded as an *encounter*. Encounters are the raw observational record everything else flows from.
- **Identifications** — the link between an individual in the catalog and a photo in an encounter. finwave uses ML models to propose identifications, but every identification is tracked with an [evidence tier](/web/core-concepts/evidence-tiers/) so you always know how strong the evidence is.

![finwave links encounters (field photos) to a catalog of individuals through identifications, each carrying an evidence tier, within a population.](/diagrams/getting-started/gs-finwave-core-model.svg)

## Who is finwave for?

- **Researchers** running population studies (mark-recapture, social network, predator-prey, distribution).
- **Conservation organizations** maintaining long-running catalogs for a population.
- **Citizen-science contributors** submitting opportunistic encounters to a population they've joined.
- **Field photographers** who want their photos turned into useful long-term observational records.

If you're not sure which of these applies to you, **start anyway** — what you can do adapts to your role inside each population.

## Key concepts at a glance

| Concept | One-line summary |
|---|---|
| [Population](/web/core-concepts/populations/) | A bounded study group (e.g. "Southern Resident Killer Whales"). Almost everything in finwave is scoped to a population. |
| [Encounter](/web/core-concepts/encounters/) | One field observation: photographer + location + date + photos. |
| [Individual](/web/core-concepts/individuals/) | A recognised animal with a profile, sighting history, and (optionally) social relationships. |
| [Annotation](/web/core-concepts/annotations/) | A box on a photo identifying which animal is shown. |
| [Evidence tier](/web/core-concepts/evidence-tiers/) | How strong the evidence behind an identification is — Attested, Model-suggested, Model-corroborated, or Confirmed. |
| [Organization](/web/core-concepts/organizations/) | The team or institute under which an encounter was submitted. Controls who can see organization-only data. |
| [Role](/web/core-concepts/roles-permissions/) | Your permission level inside a population — Novice, Expert, Professional, or Administrator. |

You don't need to memorise these now. They are linked from every page that uses them.

## The welcome page and tours

When you confirm your email address, finwave opens a **welcome page** (`/welcome`) with four ways to start:

- **Take the welcome tour** — a two-minute walkthrough of the population switcher, the main links, the submit page and the individuals catalog.
- **Read the docs** — opens this site.
- **Submit your first encounter** — goes straight to **Submit Data**.
- **Find your organization** — browse the organization directory or create one for your team.

![The welcome page: Take the welcome tour, Read the docs, Submit your first encounter and Find your organization cards, with Skip — go to my dashboard at the bottom.](/screenshots/web/getting-started/gs-welcome-page.png)

You can skip the tour at any step and replay it later from the user menu → **Take a tour**.

## What's next?

1. [Quick Start](/web/getting-started/quickstart/) — create an account, join a population, and submit your first encounter.
2. [Navigating the App](/web/getting-started/navigation/) — what is in the top bar, the bell and the user menu.
3. [Core Concepts](/web/core-concepts/encounters/) — read in order if you'd like a guided tour.
4. [Getting Help](/web/getting-started/getting-help/) — problem reports, platform status and the changelog.

If you have a backlog of thousands of historical photos sitting in a folder or cloud bucket, also see the [Desktop Client](/desktop/getting-started/what-is-it/) (finlaunch) — it is the right tool for bulk onboarding.
