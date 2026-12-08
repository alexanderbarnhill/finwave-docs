---
title: "Common Issues"
description: "How to read the error messages the web app shows you, and fixes for frequent problems"
sidebar:
  order: 1
quickRef:
  - "Messages appear at the bottom of the screen for 4 s (6 s for errors or Undo); each has a close button"
  - "If the server explains the problem, that explanation is shown; otherwise a message based on the status code"
  - "'Unable to connect to the server' = your request never arrived: check your connection/VPN, then Platform status"
  - "'Your session has expired. Please log in again.' = sign in again; saved data is safe"
  - "Permission problems (403) are shown on the page itself, e.g. 'not a member' — ask a population administrator"
  - "Not found (404): the record was deleted or moved — refresh the list"
  - "Conflict (409): someone saved the same thing at the same time — refresh, redo, save"
  - "Server error (5xx): try again in a minute; if it persists, report it with the trace id shown"
  - "Empty page or missing link? Check the population switcher first"
---

## What you'll learn

- What each kind of error message means and what to do about it
- Fixes for the most frequent "something looks wrong" situations
- What to include when you report a problem

## Reading the error messages

Confirmations, warnings and errors appear as short messages at the bottom of the screen. A colour mark shows whether something worked, failed or needs attention. They disappear after 4 seconds — 6 seconds for errors and for messages with an action such as **Undo** — and every one has a close button.

When the server sends an explanation (for example a validation message such as a missing field), finwave shows that text. Otherwise the message depends on the kind of failure:

| What you see | What it usually means | What to do |
|---|---|---|
| "Unable to connect to the server. Please check your internet connection." | Your browser couldn't reach finwave; the request never arrived. | Check your connection or VPN. If others can't connect either, check [Platform status](/status/). |
| A validation message, or "… Please check your input." | A field you submitted is missing or malformed. | Fix the field named in the message and try again. |
| "Your session has expired. Please log in again." | Your sign-in timed out and couldn't be renewed. | Sign in again. |
| "… The requested item was not found." | The record no longer exists or was moved. Often someone else deleted it. | Refresh the page or list. |
| "… A conflict occurred. Please refresh and try again." | Someone else saved the same record while you were editing. | Refresh, redo your change, save again. |
| "… Server error. Please try again later." | A problem on finwave's side. | Try again in a minute. If it persists, report it with the trace id. |
| "… An unexpected error occurred." | finwave didn't recognise the response. | Try again; if it repeats, report it. |

![Error triage: what to do for connection, validation, session-expired, not-found, conflict and server errors, and for permission messages shown on the page.](/diagrams/troubleshooting/ts-error-triage.svg)

### Permission messages

When you aren't allowed to do something, the page usually tells you in place rather than with a pop-up — for example a disabled button, a locked Workbench tool, or a note that you are **not a member** of the population. If you open population administration for a population you don't administer, finwave explains your current role and offers to switch population or request administrator access. See [Roles & Permissions](/web/core-concepts/roles-permissions/) for who can do what.

## When the message carries a trace id

Server errors can include a **trace id**. If you report the issue, include it — the team can find the exact request in the server logs from it.

## Frequent situations

### A page looks empty or a link is missing

Almost everything is scoped to the active population. Check the **population switcher** next to the finwave logo. Links such as **Workbench**, **Export** and **Administration** only appear when your role and plan include them in the active population.

### I can't see an encounter someone told me about

Encounters licensed *Private within organization* are only visible to members of the linked organizations (and to the submitter and the population's Administrators, Professionals and contributor proxies). Opening an encounter link also switches your active population to the encounter's population.

### Photos haven't appeared yet

Newly uploaded photos are processed in the background. Give it a minute or two. For upload failures, see [Upload Errors](/web/troubleshooting/upload-errors/).

### My export or analysis seems stuck

Open the bell → **Jobs** tab, or the job center (`/jobs`), to see its status and any error. See [Getting Help → Background jobs](/web/getting-started/getting-help/#background-jobs).

### I'm not getting emails

Check your spam folder, then **Settings → Notifications**: the master **Email Notifications** switch and the category's **Email** toggle must both be on, and a per-population setting can override your global choice. If you unsubscribed via an email link, turn the category back on there. See [Account Settings](/web/getting-started/account-settings/#notifications).

### The annotator doesn't open on my phone

The annotator is built for desktop and laptop screens and doesn't open on phones. Use a larger screen to annotate.

## Specific surface troubleshooting

- **Encounter submission** — [Upload Errors](/web/troubleshooting/upload-errors/) covers retries, Skip & Continue and cancelling.
- **ML Center** — [ML Issues](/web/troubleshooting/ml-issues/) explains empty and placeholder states.
- **Desktop client** (sync, photographer resolution, cloud discovery) — [Sync Troubleshooting](/desktop/sync/troubleshooting/).

## When this page doesn't help

Use **Report a Problem** in the user menu — see [Getting Help](/web/getting-started/getting-help/#reporting-a-problem). finwave attaches the page address, browser and app version for you; add:

- The exact message text
- The trace id, if shown
- What you were doing right before it appeared

## Related

- [Upload Errors](/web/troubleshooting/upload-errors/) — upload-specific failure modes
- [ML Issues](/web/troubleshooting/ml-issues/) — when ML metrics or annotations behave unexpectedly
- [Getting Help](/web/getting-started/getting-help/) — platform status, problem reports and the job center
