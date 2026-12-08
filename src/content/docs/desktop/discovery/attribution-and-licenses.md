---
title: "Attribution and Licenses"
description: "Which organizations encounters are submitted under, and how their license is chosen"
sidebar:
  order: 6
quickRef:
  - "Attribution tab on the manifest page: organizations and license for the manifest's encounters"
  - "Licenses, least to most restrictive: Public open access, Public with attribution, Private within organization, Private within account"
  - "Derived license = the most restrictive default of the photographer and each of the encounter's organizations; Public open access if none is set"
  - "Private within organization needs an organization on the encounter; without one it becomes Private within account"
  - "You can set a license for all encounters, one photographer's, or one encounter (encounter editor). Use derived licence undoes it"
  - "A warning appears when a chosen license is less restrictive than the derived one"
  - "Organization conflict (photographer not a member) holds the encounter back from sync"
  - "Licenses set before approval are applied when the manifest is approved"
---

In this guide you will learn:

- How organizations are assigned to encounters
- How finlaunch chooses each encounter's license
- How to override a license
- What an organization conflict is

## The Attribution tab

Open the manifest page and choose **Attribution**. It shows the organizations the encounters are submitted under, the license each encounter will carry, and any conflicts. The tab's badge counts encounters with an organization conflict.

![The Attribution tab listing organizations, licenses per encounter and an organization conflict holding back six encounters.](/screenshots/desktop/discovery/desk-attr-tab.png)

## Organizations

Before approval, encounters get the organization the app is bound to, if any. New installs are not bound to an organization, so their encounters start without one. After approval (once encounters are prepared for sync) you can add or remove organizations you belong to, for every encounter on this tab or per encounter in the encounter editor or the [pre-sync review](/desktop/onboarding/pre-sync-review/).

An encounter's photographer must be a member of each organization on it. If not, the tab lists the conflict (photographer, organization and encounter count) and the encounters are **held back** from sync (they start unticked when you approve; see [Why an encounter is held back](/desktop/discovery/manifest-editing/#why-an-encounter-is-held-back)). If you include one anyway, finwave keeps only the organizations the photographer belongs to. Fix it by removing the organization from those encounters, or by asking the organization to add the photographer as a member. The conflict card says **blocks approval**, but it only holds those encounters back: the rest of the manifest can still be approved.

## Licenses

finwave has four licenses, from least to most restrictive:

| License | Who can see the encounter |
|---------|---------------------------|
| Public open access | Publicly visible, no attribution required |
| Public with attribution | Publicly visible, credit required |
| Private within organization | Members of the encounter's organizations |
| Private within account | Only the photographer |

### The derived license

Each encounter gets the most restrictive of:

- the photographer's default license, and
- the default license of each of the encounter's organizations.

Preferences that were never set don't count; if nobody set one, the license is **Public open access**. Private within organization needs an organization on the encounter: without one it becomes **Private within account**, never something more open. This way nobody's data is more exposed than they chose.

![License scale from public open access to private within account; the derived license is the most restrictive of the photographer's and the organizations' defaults.](/diagrams/desktop/desk-attr-license-derivation.svg)

### Setting a license yourself

On the Attribution tab, choose the encounters (all encounters, or one photographer's) and pick a license, or set it for one encounter in the encounter editor. Licenses chosen by hand are marked in the Encounters tab. **Use derived licence** clears a hand-picked license so the encounter follows the rule again.

If a chosen license is less restrictive than the derived one, finlaunch warns you: the photographer or an organization asked for more protection. Private within organization is only offered for encounters that have an organization.

Licenses you set before approval are applied when the manifest is approved and can still be changed afterwards. After approval, the pre-sync review also offers **Apply to selected**, **Use derived licence** and **Re-derive all**.

Every encounter needs a license to sync. Because each encounter gets a derived license when it is prepared, a license never holds an encounter back at approval. If an approved encounter has no license anyway (for example one prepared by an older finlaunch), the sync's pre-flight check reports it and leaves it out until it has one.

## Related

- [Manifest Editing](/desktop/discovery/manifest-editing/) -- the manifest page and checklist
- [Photographer Resolution](/desktop/discovery/photographer-resolution/) -- mapping photographers
- [Pre-Sync Review](/desktop/onboarding/pre-sync-review/) -- per-encounter organizations and licenses after approval
