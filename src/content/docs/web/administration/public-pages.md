---
title: "Public Pages"
description: "Configuring public population landing pages"
sidebar:
  order: 5
quickRef:
  - "What it is: a search-indexed, shareable population landing page at {slug}.finwave.io"
  - "Visitors see curated content + aggregate stats only — no search, filter, or export"
  - "Where: population administration → Public Page group (Public Page, Highlights). finwave Pro; population administrators"
  - "Enabled/Disabled toggle in the top bar saves at once; Save Settings saves the cards (slug, hero, CTA, social links)"
  - "Slug rules: 3–24 chars, lowercase letters/numbers/hyphens, no leading/trailing hyphen, unique. Request Slug → platform admin approves (then locked) or rejects (request another)"
  - "Sections: hero (your image), stats bar (auto), about, featured individuals, highlights feed, CTA, footer"
  - "Featured individuals: by default the 4 most-encountered individuals"
  - "Highlights: Story / Paper / Announcement / Milestone. Feed shows 3 published, pinned first. Image upload after first save"
  - "Hidden from public by design: GPS coordinates, contributor names, full image library, encounter records, data export"
  - "Locations are shown by general name only (e.g. 'Salish Sea') — never raw lat/long"
---

## What you'll learn

- What public population pages are and what they show
- How to enable and configure a public page
- How to select featured individuals and customize the call to action
- How to create and manage highlights
- What data is and is not exposed publicly

## What are public pages?

Every finwave population can have a publicly accessible landing page at its own subdomain -- for example, `srkw.finwave.io`. These pages give your population a search-engine-indexed, shareable web presence separate from the authenticated finwave app. They help visitors discover your research, learn about your population, and sign up as contributors.

:::note
Public pages are not part of the finwave app. Visitors see curated highlights and aggregate statistics, not raw datasets. They cannot search, filter, or export data.
:::

## Enabling a public page

Open population administration → **Public Page** (in the Public Page group). Public pages are part of finwave Pro; without it the entry is locked with an upgrade prompt.

1. In the **Subdomain** card, enter a **Slug** -- this becomes the `{slug}.finwave.io` URL -- and click **Request Slug**. The request is reviewed by finwave's platform administrators; its status chip shows Pending until then (use **Update Request** to change a pending slug). A platform administrator either approves the slug or rejects it; a rejected request clears the slug, the chip shows Rejected, and you can enter a different slug and click **Request Slug** again.
2. Fill in the other cards (below) and click **Save Settings** in the top bar.
3. Switch the top-bar toggle to **Enabled**. The toggle saves immediately.
4. Use **Preview Page** to open the page once it has an address.

The slug must be 3--24 characters of lowercase letters, numbers and hyphens, must not start or end with a hyphen, and must be unique across all populations. Examples: `srkw`, `biggs`, `norkw`.

![A requested slug is pending until a platform administrator approves it, after which it is permanent, or rejects it, after which you can request another; enabling the page makes it live at the slug's address.](/diagrams/administration/adm-public-slug-lifecycle.svg)

:::caution
Once your slug is approved, it cannot be changed ("Approved slugs cannot be changed to preserve external links."). Choose carefully before requesting it.
:::

The settings cards are:

- **Subdomain** -- the slug, as above.
- **Hero Image** -- drag and drop or **Browse files** (JPEG, PNG or WebP, up to 10 MB), plus an **Image Credit**.
- **Call to Action** -- **CTA Text**, **Button Label** and **Button URL**.
- **Social Links** -- Website, Instagram, Twitter / X, Facebook and YouTube. Empty links are not shown.

![Public Page settings: the Subdomain card with the Approved chip, and the Hero Image, Call to Action and Social Links cards, with the Enabled toggle, Preview Page and Save Settings in the top bar.](/screenshots/web/administration/adm-public-settings.png)

## Page sections

Your public page displays the following sections from top to bottom. Some are auto-generated; others you configure directly.

<!-- screenshot: Full public page showing hero, stats bar, about, featured individuals, highlights, and CTA -->

- **Hero** -- Full-width image with your population name, species, and region overlaid, from the **Hero Image** card. If no image is set, a default gradient is used.
- **Stats bar** -- Key metrics computed automatically from your data: known individuals, encounters, images, contributors, and tracking period.
- **About** -- Your population description (from **Settings › Description**) followed by organization cards for the organizations that look after the population.
- **Featured individuals** -- A grid of individuals, each with profile image, name or alpha code, encounter count, and first-seen date. By default the four most-encountered individuals are shown; the settings page currently has no picker for choosing them.
- **Highlights feed** -- Up to three published highlights, pinned ones first, then by publish date. See [Managing highlights](#managing-highlights) below.
- **Call to action** -- A prominent CTA encouraging visitors to contribute. You can customize the text, button label, and button URL. Defaults point to the finwave registration page with your population pre-selected.
- **Footer** -- Links to the main finwave site, terms, privacy policy, and any social links you have configured.

:::tip
Highlights are the part of the page you control most directly -- a mix of field stories, papers and milestones keeps the page alive between visits.
:::

## Managing highlights

Highlights let you share news, papers, and milestones on your public page. You manage them from population administration → **Highlights**. Each highlight is a card showing its type, date, Published or Draft, and a pin if pinned; the card menu has **Preview on public page**, **Edit** and **Delete**.

To create a highlight, click **New Highlight** and fill in the form:

- **Content** -- **Type** (Story, Paper, Announcement or Milestone), **Title** (required, up to 200 characters) and **Summary** (up to 1,000 characters).
- **Image** -- **Upload Image** (JPEG, PNG or WebP, up to 10 MB) and an **Image Credit**. You can add the image once the highlight has been saved: create it first, then edit it.
- **Link** -- **Link URL** (for papers, the DOI link) and a **Link Label**.
- **Publishing** -- **Publish Date** (shown on the highlight and used for ordering), **Published** (off saves a draft) and **Pinned** (pinned highlights appear first).

Click **Create** (or **Update** when editing).

| Type | Use case |
|------|----------|
| Story | Field reports, seasonal updates, general news |
| Paper | Published research papers citing your population data |
| Announcement | Events, calls for contributors, funding news |
| Milestone | New individual discovered, encounter count milestone |

## What is not exposed publicly

Public pages limit what is visible to protect sensitive data:

- **No GPS coordinates** -- Locations use general names (e.g., "Salish Sea"), never raw latitude/longitude.
- **No contributor information** -- Only an aggregate count, never names or contact details.
- **No full image library** -- Only admin-selected images appear. The library is not browsable.
- **No encounter details** -- Encounters appear as aggregate counts, not individual records.
- **No data export** -- No download or export capability.

## Related

- [Population Settings](/web/administration/population-settings/) -- editing the population description and other settings used by the public page
- [Member Management](/web/administration/member-management/) -- managing who can administer the population
- [Organization Settings](/web/administration/organization-settings/) -- configuring the organization cards shown on the public page
