---
title: "Organization Settings"
description: "Configure your organization's profile, logos, members, research permits, licence and submission preferences"
sidebar:
  order: 4
quickRef:
  - "Reachable at /organization/{id}/settings. Organization administrators only — others are sent to the public profile"
  - "Rail: Organization (Overview, Profile Information, Members, Research Permits) · Appearance (Logo, Banner) · Preferences (Data Preferences) · Advanced (Danger Zone)"
  - "The open section is in the address (?module=), so Back, Forward and shared links work"
  - "Overview: data counts, Quick export of the organization's encounters, Needs attention, About, and Recent activity"
  - "Members: one table of members and join requests — Accept/Decline requests, Promote/Demote admins, Remove"
  - "Logo and Banner: a light-theme image plus an optional dark-theme version (falls back to light)"
  - "Research Permits: turn on 'Research organization', then add permits; only one permit is active at a time"
  - "Data Preferences (autosave): default licence; accept submissions from non-members, optionally asking them to join"
  - "Danger Zone: Leave Organization, Delete Organization (type its name to confirm)"
---

## What you'll learn

- Where the page is and who can open it
- What each section contains
- How member requests, permits and submission preferences work

## Where to find it

Open your organization's profile and choose its settings, or go to `/organization/{organization id}/settings`. You can also switch to an organization with the scope switcher at the top of the administration rail.

Only **organization administrators** can use the page. Anyone else sees "Only organization administrators can change these settings." and is taken to the organization's public profile. If finwave can't check your access, you see "Could not verify your access to this organization." and are taken there too.

The section you open is part of the address (`?module=Members`, `?module=Permits`, …), so the browser's Back and Forward buttons and shared links work. Without a module the page opens on the **Overview**.

## Sections

| Group | Section | What it covers |
|---|---|---|
| Organization | **Overview** | Counts, quick export, items needing attention and recent activity |
| Organization | **Profile Information** | Basic information and social links |
| Organization | **Members** | Members, administrators and join requests |
| Organization | **Research Permits** | Research status and permits |
| Appearance | **Logo** | Square logo, light and dark versions |
| Appearance | **Banner** | Wide banner, light and dark versions |
| Preferences | **Data Preferences** | Default licence and submissions from non-members |
| Advanced | **Danger Zone** | Leave or delete the organization |

### Overview

- **Data** -- the organization's encounters, photos, individuals, populations and members.
- **Quick export** -- export the organization's encounters for one population at a time. Exports follow the licence rules: you get your own encounters, CC0 encounters and Organization-licensed encounters of your organizations.
- **Needs attention** -- pending membership requests, linking to Members.
- **About** -- location, founding year, website, contact, members, populations and verification status, plus the list of administrators.
- **Recent activity** -- encounters submitted under the organization, new members, join requests and permit changes. Choose the period (Today, 7, 30 or 90 days, 12 months, or custom dates; default 7 days).

![An organization's settings Overview with data counts, Quick export, Needs attention, recent activity with its period selector, and the About panel with the administrators, beside the section rail.](/screenshots/web/administration/adm-org-settings-overview.png)

### Profile Information

Two summaries, **Basic Information** and **Social Links** (Website, X (Twitter), LinkedIn, Instagram, Facebook, YouTube, GitHub). Click **Edit** on either to change it in a drawer. If you named someone else as the organization's contact and they haven't confirmed yet, a "Contact pending" callout lets you **Withdraw** the invitation.

### Members

One table of members and pending join requests, with a search box ("Search by name or email"), a role filter (All, Administrators, Members, Join requests) and **Add Members**. Click a row to open it:

- **Join request** -- optionally write a response, then **Accept** or **Decline**. Requests created by a non-member's submission say how many photos and encounters they submitted under your organization.
- **Member** -- **Promote to Admin** / **Demote from Admin**, or **Remove**. The only administrator can't be demoted or removed; promote another member first.

### Research Permits

Turn on **Research organization** to manage permits. **Add permit** opens a drawer with **Permit or license number**, **Name**, **Issued by**, **Description**, **Valid from** / **Valid to**, and **Active permit**. Only one permit is active at a time: making one active turns the others off. The active, verified permit is what shows the Verified Research badge (see [Organization Verification](/web/core-concepts/organization-verification/)).

### Logo and Banner

Each has two slots: **Light theme** and **Dark theme (optional)**. The dark theme uses the dark version when there is one, otherwise the light one. Upload or change an image, preview it, optionally **Copy to dark** / **Copy to light**, and **Apply**. The banner works best at 1200×300 (4:1).

### Data Preferences

"Changes save as you make them." Each row shows whether it saved.

- **Default licence** -- used for encounters submitted under the organization when the photographer has no default of their own and doesn't choose one. Applies to new submissions only.
- **Accept submissions from non-members** (off by default) -- lets people who aren't members (for example a tour operator's guests) submit encounters under the organization.
- **Ask non-members to join** (nested; off by default) -- turns such a submission into a join request, which you handle under Members. Only one request is created while one is pending.

![If the organization accepts submissions from non-members, a non-member's submission is accepted and, when Ask non-members to join is on, also creates a join request for the administrators.](/diagrams/administration/adm-org-nonmember-submissions.svg)

### Danger Zone

**Leave Organization**, and **Delete Organization**, which requires typing the organization's name to confirm.

## Related

- [Organizations](/web/core-concepts/organizations/) -- what an organization represents
- [Organization Verification](/web/core-concepts/organization-verification/) -- how the verified badge is granted
- [Member Management](/web/administration/member-management/) -- population membership (a different list)
