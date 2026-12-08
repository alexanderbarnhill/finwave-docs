---
title: "Comments"
description: "Threaded discussion on encounters, and who gets notified"
sidebar:
  order: 6
quickRef:
  - "Comments live on encounters: the Comments tab in the encounter page's side panel (the tab shows a count)"
  - "Anyone who can see the encounter can read and post; no one else can"
  - "Add a comment → write → Post. Toolbar: bold, italic, link, bulleted/numbered list, block quote, undo/redo"
  - "Only text formatting is kept — images, tables and embeds are removed on save. Max 5,000 characters"
  - "Reply on any comment; Edit and Delete appear only on your own comments"
  - "A deleted comment stays as 'This post has been deleted.' (author shown as Deleted) so replies keep their place"
  - "Notifications: a reply notifies the parent comment's author; a top-level comment notifies the encounter's submitter"
  - "You're never notified about your own comment; turn comment e-mails on/off under Settings → Notifications → Comments"
  - "Merging encounters joins their comment threads"
---

## What you'll learn

- Where comments appear and who can see them
- What the editor supports and what gets saved
- What you can do with each comment
- Who is notified when you post

## Where comments appear

Comments belong to encounters. On an encounter page, open the **Comments** tab in the side panel; the tab shows how many comments there are. Comments follow the encounter's visibility: anyone who can see the encounter can read and post comments, and someone who can't see the encounter can't see its comments either.

Population members can also see the latest comments across the population in the **Recent comments** widget on the dashboard, when the dashboard is available to them. The widget is a feed; post from the encounter.

## Posting a comment

1. Click **Add a comment**.
2. Write your comment in the editor.
3. Click **Post** (or **Cancel** to discard it).

The editor offers **bold**, *italic*, links, bulleted and numbered lists, block quotes, and undo/redo.

What is saved is a cleaned-up version of what you typed: paragraphs, line breaks, bold, italic, strikethrough, lists, block quotes and links (`http`, `https` and `mailto` only — links open in a new tab). Anything else, such as pasted images, tables, embedded media or styling, is removed. A comment can be up to **5,000 characters** of visible text; longer comments are refused with an error.

Each comment shows the author's profile picture (or a generated pattern if they have none), their name and the date. Hover over the date to see the exact time.

## Per-comment actions

| Action | Who sees it | What it does |
|---|---|---|
| **Reply** | Everyone who can see the encounter | Opens an editor under the comment. Your reply is threaded beneath it. |
| **Edit** | The comment's author | Reopens the comment in the editor. **Save** replaces the text. |
| **Delete** | The comment's author | Removes the comment's text and author. |

A deleted comment isn't removed from the thread: it stays in place as *"This post has been deleted."* with the author shown as **Deleted**, so replies to it still make sense.

## Threads

Replies are shown indented under the comment they answer. Replies to replies are listed at the same indent beneath the first reply, so long conversations stay readable in the side panel.

When two encounters are merged, the comments of the encounter being merged in are added to the other encounter's thread. When an encounter is permanently deleted, its comments are deleted with it.

![The encounter inspector on the Comments tab: Add a comment, and threads of top-level comments with indented replies, each with author, date and a reply button.](/screenshots/web/features/feat-comments-thread.png)

## Notifications

Posting a comment notifies one person:

- **A reply** notifies the author of the comment you replied to.
- **A top-level comment** notifies the encounter's submitter.

![Diagram: a top-level comment notifies the encounter's submitter and a reply notifies the author of the comment replied to, via the notifications panel and optionally e-mail; nobody is notified about their own comment.](/diagrams/features/feat-comments-notify.svg)

Nobody is notified about their own comment. The notification appears in the notifications panel and, if the recipient allows it, as an e-mail. Recipients control this with the **Comments** category under user menu → **Settings** → **Notifications**, globally or per population.

## What isn't here

- **Likes, reactions or @mentions** — not available
- **Attachments** — comments are text only
- **Comments on individuals or populations** — comments exist only on encounters

## Related

- [Encounters](/web/core-concepts/encounters/) — what encounters are
- [Browsing Encounters](/web/features/encounters/browsing/) — finding an encounter to comment on
- [Editing Encounters](/web/features/encounters/editing/) — encounter notes and analyst notes, separate from comments
- [Submissions](/web/features/submissions/) — the other notifications your encounters send
