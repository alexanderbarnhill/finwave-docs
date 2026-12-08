---
title: "Changelog, Roadmap and Model Reports"
description: "See what shipped, what's planned, suggest a feature, and open a public model report"
sidebar:
  order: 12
quickRef:
  - "Changelog (/changelog) is public; open it from the user menu → Changelog"
  - "Changelog filters: All, Features, Improvements, Fixes, Performance, Docs, plus Search changes. Entries are grouped by day; click one for details"
  - "Roadmap (/roadmap) needs sign-in; open it from the user menu → Roadmap"
  - "Roadmap statuses: In progress, Scoped, Back burner, Ideas, Shipped"
  - "Suggest a feature: name it, describe the problem (20+ characters) and say how often you'd use it. It goes to the finwave team"
  - "Add your use case on any unshipped roadmap item sends a suggestion linked to that item"
  - "Your suggestions show up in My reports"
  - "Model reports (/r/{token}) are public links, often shared as QR codes; no account needed"
  - "A report's live demo runs on up to 10 of your photos at a time, with a daily limit; photos are processed and then discarded"
---

## What you'll learn

- Where to see what has changed in finwave
- How to read the roadmap and suggest a feature
- What a public model report shows and how its live demo works

## Changelog

The changelog at `/changelog` lists every user-facing change to finwave, newest first. It is public, so you don't need to sign in. From inside finwave, open your user menu and choose **Changelog** (it opens in a new tab).

At the top, a bar chart shows how many updates shipped on each of the last 30 days. Below it:

- **Type filters** -- **All**, **Features**, **Improvements**, **Fixes**, **Performance** and **Docs**, each with a count
- **Search changes** -- filters entries by text

Entries are grouped by day. Each shows its type, title and the part of finwave it affects. Click an entry to expand its full description and a link to the pull request.

![The finwave changelog: a 30-day activity chart, filters for All, Features, Improvements, Fixes, Performance and Docs, a search box, and entries grouped by day with one expanded to show its description and pull-request link.](/screenshots/web/features/feat-changelog-page.png)

## Roadmap

The roadmap at `/roadmap` shows what the finwave team is building and considering, with the reasoning behind each item. You need to be signed in. Open your user menu and choose **Roadmap**.

The left rail groups items by status:

| Status | Meaning |
|---|---|
| **In progress** | Actively being built |
| **Scoped** | Designed and written up, not started yet |
| **Back burner** | Parked on purpose, behind higher priorities or a blocker |
| **Ideas** | On the radar, not yet scoped |
| **Shipped** | Built and available now |

![The roadmap filtered to In progress, with one item expanded to show Why it matters, Expected impact, Use cases, Open questions and Where we are.](/screenshots/web/features/feat-roadmap-page.png)

Use **Search the roadmap** in the top bar to find an item. Click an item to expand it: **Why it matters**, **Expected impact**, **Use cases**, **Open questions**, **Where we are**, when it was last reviewed, and links to related pull requests.

### Suggesting a feature

Click **Suggest a feature** in the top bar (or **Add your use case** on an expanded item that hasn't shipped). The drawer asks for:

- **Name the feature** (required) -- a short title
- **What problem would it solve?** (required, at least 20 characters, up to 800) -- the problem matters more than the solution
- **Who needs it?** -- pick everyone it would help, from yourself to everyone on finwave
- **How often would you use it?** (required) -- every day, every week, every month, or a few times a year
- **How do you handle it today?** -- optional; "I can't" is a useful answer
- **Related roadmap item** -- optional; link the suggestion to an existing unshipped item

Click **Send suggestion**. The suggestion goes to the finwave team, along with the page you were on and your current population. You can follow it under **My reports**.

## Model reports

A model report is a public page at `/r/{token}` that shows how one of finwave's identification models performs. The finwave team publishes these from the ML Center and shares the link, often as a QR code. Anyone with the link can open it; no account is needed. If the link is no longer valid, the page says the report is unavailable.

A report shows:

- The report name, the model behind it and the date it was generated, with a **Download PDF** button when a PDF is attached
- **Performance** charts: identification accuracy and confidence distribution, plus calibration and images per individual when that data is available
- **Sample predictions (best to worst)** -- photos with the predicted individual, confidence and a correct or incorrect badge. Turn on **Show ground truth** to see the actual individual. Some samples list their **Top candidates**. Click a photo to zoom in.

### Trying the live demo

Some reports include **Try it on your own photos**. Drag photos onto the drop area or choose files, and finwave runs detection and identification on them live. Each detected fin gets a numbered box with the predicted individual and confidence; a fin that doesn't match any known individual is marked **novel**.

- You can add up to 10 photos at a time.
- There is a daily limit per visitor. The drop area shows **Your runs remaining today**, and once you reach the limit you can try again in about 24 hours.
- You may be asked to complete a verification check.
- Photos are processed and then discarded.

The live demo only runs while the model behind the report is still active and unchanged since publication. Otherwise the report explains that the demo isn't available; the metrics and samples still describe the original model.

## Related

- [Release Notes](/release-notes/) -- monthly summaries of what changed
- [ML Center Overview](/web/ml-center/overview/) -- how finwave's models are measured
- [Identification Metrics](/web/ml-center/identification-metrics/) -- reading identification accuracy
