---
title: "Quick Start"
description: "Create an account, join a population, and log your first encounter"
sidebar:
  order: 2
quickRef:
  - "Time budget: ~10 minutes from zero to a submitted encounter in the ML pipeline"
  - "Step 1: Sign Up at finwave.io, click the link in the confirmation email, then sign in. Your account is independent of any population"
  - "Step 2: join a population on /populations — card buttons: Join population (instant), Request to join (admin approves), Request pending, Open population (already a member)"
  - "New members join with the Novice role; administrators can change it"
  - "Step 3: Submit Data (top bar). Required: date, location, at least one image, a licence, and the rights confirmation tick"
  - "Uploads show per-file progress; Cancel upload lets you keep what already uploaded or discard the encounter"
  - "Step 4: ML runs automatically (detection → classification → identification), usually within minutes. Photos may take a minute to appear"
  - "Step 5: click a photo in the encounter's gallery to open the annotator (desktop and laptop screens only)"
  - "Population switcher (next to the logo) is the most important control — almost every page is scoped to it"
---

This page walks you from "I have nothing" to "I have a submitted encounter that the ML pipeline is processing." It should take about 10 minutes.

![Quick start in five steps: create an account, join a population, submit an encounter, let the ML pipeline run, review the results in the annotator.](/diagrams/getting-started/gs-quickstart-path.svg)

## What you'll learn

- How to create an account and sign in
- How to join a population
- How to submit your first encounter
- What happens after submission

## 1. Create an account

Go to [finwave.io](https://finwave.io/), click **Sign Up** and fill in your name, email and a password (at least 8 characters). If you mistype a common email domain, the form offers a one-click fix ("Did you mean …?").

finwave sends you a confirmation email — click the link in it. Confirming takes you to the **welcome page**, where you can start the guided tour, open these docs, submit your first encounter or find your organization. Until you confirm, a banner at the top of the app reminds you and offers **Resend Confirmation**.

Your account is independent of any population. Once it exists, you can join one or more populations and one or more organizations. See [Signing In & Account Access](/web/getting-started/account-access/) if anything goes wrong.

## 2. Join a population

You need to be a member of at least one population before you can do useful work. If you are not a member of any yet, finwave offers to take you to the **[populations page](/web/core-concepts/populations/#joining-a-population)** (`/populations`) when you sign in. Every population you are allowed to see is listed there, and each card has a button that tells you how to get in:

- **Join population** (badge: *Open*) — you're in immediately, no approval needed.
- **Request to join** (badge: *Request*) — sends a request to the population's administrators, who approve or decline it.
- **Request pending** (badge: *Pending*) — you've already asked; wait for an answer.
- **Open population** (badge: *Member*) — you're already a member; this switches your workspace into it.
- **Not open to join yet** (badge: *In preparation*) — the population is still being set up.

New members start with the **Novice** role. An administrator can give you a different role — see [Roles & Permissions](/web/core-concepts/roles-permissions/).

If an administrator added you directly, the population already appears in your population switcher — you don't need to visit `/populations` first.

:::caution[Looking to contribute? Don't click "Create a new population"]
The "Create a new population" button is for starting a brand-new tracked population (new species, new region). If the working group that pointed you at finwave already has a population on the platform, find their card on `/populations` and use **Join population** or **Request to join** on it.
:::

If you're not sure which population to join, ask the person who pointed you at finwave. Most working groups have a designated administrator.

:::tip
The **population switcher** next to the finwave logo is your single most important navigation control. Almost every page in finwave changes its contents depending on which population is active.
:::

## 3. Submit your first encounter

Click **Submit Data** in the top bar. The page header shows which population you are submitting to. These are required:

1. **Encounter Date** — when the observation happened.
2. **Location** — pick it on the map or type coordinates, and give it a name.
3. **Images** — drag and drop your photos (JPG, PNG, GIF or TIFF).
4. **Data License** — answer the licensing questions to choose who may see and use the data.
5. **Confirmation** — tick the box confirming you have the right to submit the images.

Everything else (organization, predation event, observed behaviors, notes, coverage) is optional but improves the research value of your data. See [Creating Encounters](/web/features/encounters/creating/) for every field.

Click **Submit Encounter**. A progress card shows the encounter being saved and then each photo uploading with its own progress bar. If your connection stalls, **Cancel upload** asks whether to keep the photos that already uploaded (as an encounter you can finish later) or discard the whole submission. When everything is in, the card shows **Submission complete!** and a **View Encounter** button.

![The Submission Progress card: Encounter saved ticked, Files (6 of 12) with an overall bar, finished photos at 100%, two photos still uploading with their own bars, and Cancel upload.](/screenshots/web/getting-started/gs-submit-progress.png)

## 4. Watch the ML pipeline work

After submission, finwave automatically pushes your images through three ML stages:

1. **Detection** — the model finds candidate animals in each photo (typically the dorsal fin).
2. **Classification** — the body side (left / right / unknown) is assigned to each detection.
3. **Identification** — each detection is compared against the population's catalog of known individuals.

![The ML pipeline: detection finds the fin, classification assigns its side and identification ranks catalog candidates, producing machine annotations for review.](/diagrams/getting-started/gs-ml-pipeline-stages.svg)

You don't have to do anything to trigger this. It usually takes a few minutes for a small encounter.

:::tip
**Photos may take a moment to appear** in the encounter after upload — thumbnails and ML results arrive in the background. Give it a minute or two before you assume something went wrong, especially for larger encounters.
:::

## 5. Review the results

Once the pipeline has finished, open the encounter and click any photo in its gallery to open the **annotator**. You'll see:

- The boxes the model drew.
- The model's top guesses for each box, with confidence.
- Controls to **confirm** correct identifications, **correct** wrong ones, or **add** boxes the model missed.

Whether you can edit boxes depends on your role in the population: by default, Professionals and Administrators can create and edit annotations. The annotator is built for desktop and laptop screens and does not open on phones.

Confirmed identifications are what turn raw photos into long-term population data. See [Annotator Overview](/web/features/annotator/overview/) for how the review interface works.

## What's next?

- [Navigating the App](/web/getting-started/navigation/) — orient yourself in the top bar and menus.
- [Account Settings](/web/getting-started/account-settings/) — your profile, notification emails and default licence.
- [Core Concepts → Encounters](/web/core-concepts/encounters/) — the deeper model behind what you just did.
- [Core Concepts → Evidence Tiers](/web/core-concepts/evidence-tiers/) — why finwave tracks four levels of confidence in every identification.
