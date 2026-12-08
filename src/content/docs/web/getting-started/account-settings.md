---
title: "Account Settings"
description: "Your profile, password, notification emails, language and personal defaults"
sidebar:
  order: 5
quickRef:
  - "Open with user menu → Settings (/settings). Sections: Profile Picture, Profile Information, Password & Security, Notifications, Language, Preferences, Data access"
  - "Your email is private: others see your name. Turn on 'Show my email on my profile' to show it on your profile page only"
  - "Passwords need at least 8 characters"
  - "Notifications: master Email Notifications switch, then Email and In-App toggles per category"
  - "Per-Population tab overrides your global choices for one population; 'Apply Global to All' resets them"
  - "Every notification email has an unsubscribe link — no sign-in needed; in-app notifications are not affected"
  - "Preferences: Default License (pre-selected on Submit Data) and Home page after sign-in"
  - "Data access: your API keys (shown in full only once); shared datasets are in Workbench → Datasets"
---

## What you'll learn

- Where your account settings live and what each section does
- How to choose which notifications reach you by email and in the app
- How to set your default licence, home page and language
- Where your API keys are

Open **Settings** from the user menu (top-right). The page has a section menu on the left, grouped into **Account**, **Preferences** and **Data**.

## Account

### Profile Picture

Upload a picture and drag the circle to crop it. For best results use a square image of at least 256 × 256 pixels. This is the one place to change or remove your picture.

### Profile Information

Your title, first and last name, email address, a short bio (up to 1000 characters), your current project, and social links.

:::note[Your email address is private]
Other people see your **name**, not your email, everywhere in finwave — on encounters, comments, search results, notifications and pickers. People with no name set appear as "finwave contributor". Population and organization administrators still see members' emails in their member lists and join requests.

If you want your email visible, turn on **Show my email on my profile**. It then appears on your profile page only.
:::

### Password & Security

Enter your current password and choose a new one (at least 8 characters). If you have forgotten your password, sign out and use **Forgot password?** on the sign-in page instead — see [Signing In & Account Access](/web/getting-started/account-access/).

## Preferences

### Notifications

finwave notifies you in two ways: **in-app** (the bell in the top bar) and **email**. Both are controlled here.

On the **Global Settings** tab:

- **Email Notifications** — a master switch. Turn it off to stop all notification emails at once; in-app notifications continue.
- A list of categories, each with its own **Email** and **In-App** toggle. Expand a category to see which notification types it covers.

![Account Settings, Notifications section on the Global Settings tab: the Email Notifications master switch and per-category Email and In-App toggles, with the Comments category expanded to show its New Reply notification type.](/screenshots/web/getting-started/gs-settings-notifications.png)

| Category | Covers |
|---|---|
| Encounters — Created / Updated / Deleted | New, changed and deleted encounters |
| Encounters — Merged & Split | Merges and splits, including failed ones |
| Analysis | Image analysis and processing updates, such as "analysis finished" |
| Comments | New comments and replies |
| Population Membership | Join requests, applications and their outcomes |
| Organizations | Organization membership updates and verification decisions |
| Data Exports | Export ready |
| Review Tasks | You were assigned to a review task |
| User Activity | New members, new users and new individuals in your populations |
| External Sightings | Matching sightings imported from external sources (OBIS-SEAMAP, GBIF, …) |
| Account | Plan limits, replies to your problem reports and other account messages |
| ML Drift Monitoring | Alerts when a model's performance or input data drifts |

On the **Per-Population** tab, pick one of your populations to override the global settings for it. Per-population choices apply to both email and in-app notifications. **Apply Global to All** copies your global settings back onto every population.

#### Who receives population emails

Population notifications go to the people who can act on them:

- **Activity** in a population — new, changed, deleted, merged or split encounters, merged individuals and new individuals — goes to the population's **Administrators** and **Professionals**.
- **Decisions** — join requests, export reviews, plan limits and imported sightings to review — go to **Administrators** only.
- The "analysis finished" email for an encounter is on by default for the encounter's submitter, Administrators and Professionals. If you saved your notification settings before this default changed, your saved choice is kept.

![Notification routing: population activity goes to administrators and professionals, decisions to administrators only; your per-population override or global toggles then decide email (also gated by the master switch) and in-app delivery.](/diagrams/getting-started/gs-notification-routing.svg)

#### Unsubscribing from email

Every notification email has an unsubscribe link at the bottom. It opens a finwave page — no sign-in needed — where you can unsubscribe from that one category, **Unsubscribe from all emails**, or **Manage notification preferences** for each category. Unsubscribing only affects email; in-app notifications are not changed.

### Language

Choose the interface language: English, Français, Español, Português, Русский, Deutsch, Norsk, Suomi, Svenska, Nederlands or Te reo Māori.

### Preferences

- **Default License** — pre-selected on **Submit Data** for new encounters. Leave it blank to use your organization's default.
- **Home page** — where finwave takes you after you sign in: the default home page, your Dashboard (finwave Pro), Encounters, Individuals, your Profile or the populations page.

## Data

### Data access

Lists your **API keys**. Scripts and integrations (such as the [datasets API](/web/administration/datasets-api/)) use them to act on your behalf through the `X-API-KEY` request header. A key is created automatically the first time an administrator grants you dataset access.

The full key value is shown **only once**, in a banner — copy it before you dismiss the banner. Afterwards only the last characters are shown. If you lose a key, use **Reveal** to generate a new value, or **Invalidate** to switch a key off.

Datasets that have been shared with you are in the Workbench under **Datasets**, where you can download them.

## Related

- [Navigating the App](/web/getting-started/navigation/) — the bell panel and user menu
- [Signing In & Account Access](/web/getting-started/account-access/) — sign-up, email confirmation and password resets
- [Roles & Permissions](/web/core-concepts/roles-permissions/) — why some notifications only go to certain roles
