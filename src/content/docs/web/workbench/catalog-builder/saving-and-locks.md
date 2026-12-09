---
title: "Saving, Locks & Collaboration"
description: "Autosave timing, manual save, the lock model, version conflicts, and read-only mode"
sidebar:
  order: 9
quickRef:
  - "Save state cloud icons: cloud_done (saved) / cloud_queue (pending) / cloud_off (error) / sync_problem (version conflict)"
  - "Autosave fires after 30s of inactivity — debounces on every change. Skipped if read-only or never saved"
  - "A graph started with 'New catalog' needs a manual first save (Ctrl/Cmd+S). Graph → New graph inside the builder saves it straight away"
  - "Applying Inspector edits and deleting nodes/edges save immediately; other changes wait for autosave"
  - "One editor at a time per graph. Loading auto-acquires the lock; if denied you enter read-only mode"
  - "Server lock lasts 5 minutes and is refreshed every 2 minutes; failed heartbeat = lock lost = read-only, with a Re-acquire action"
  - "Take over the lock by clicking the lock icon → 'Take over editing?' → Take over. The other user may lose unsaved work"
  - "Version conflict (rare with locks) = reload graph and re-apply edits. No auto-merge"
  - "Switching graphs while dirty saves first, but check the indicator — the switch may proceed if the save fails"
  - "Read-only mode: Save disabled, write actions blocked, but pan/zoom/search/export still work"
---

## What you'll learn

- When changes are saved automatically and when you need to save manually
- The lock model — why only one editor at a time, how locks expire, and how to take a lock from someone else
- Every save state the toolbar shows and what triggers each one
- How version conflicts are detected and what to do
- How to recover when you've lost the lock mid-edit

## The save lifecycle

The toolbar's save indicator (the cloud icon to the right of the Save button) is the most reliable way to know what state you're in. The four states it can show:

| Icon | State | Meaning |
|---|---|---|
| `cloud_done` | **saved** | Everything is on the server. |
| `cloud_queue` | **pending** | You have unsaved changes; autosave is queued. |
| `cloud_off` | **error** | A save attempt failed (network, server, or lock error). The graph is editable but new changes haven't been persisted. |
| `sync_problem` | **conflict** | The server's version has moved on since you loaded — your save would clobber someone else's work. |

![State diagram of the save indicator: changes move the graph from saved to pending; autosave after 30 seconds of inactivity, a manual save, Apply or a delete return it to saved; a failed save shows error and a server-side version change shows conflict, resolved by reloading.](/diagrams/workbench/wb-cb-save-states.svg)

Opening a saved graph shows `cloud_done`. Opening or viewing a graph is not a change: if you don't edit it, it stays **saved** and nothing is autosaved.

A small loader appears in the toolbar during the save itself. When a save fails or conflicts, a bar also appears at the bottom of the builder with the reason, a **Retry** button (for errors), and a dismiss button.

## Autosave

While the graph is open and you have the lock:

- Every change marks the graph **dirty** (`saveState: 'pending'`).
- After **30 seconds** of inactivity, an autosave fires and pushes the changes to the server.
- Autosave is skipped if the graph is read-only, has no unsaved changes, or has never been saved to the API at all (a brand-new "(unsaved)" graph requires a manual first save — see below).

Autosave debounces — every additional change resets the 30-second timer. If you stop editing for 30 s, the save fires; if you keep editing, it waits.

Some actions don't wait for autosave: pressing **Apply** in the Inspector and deleting nodes or connections save straight away.

## Manual save

Press **`Ctrl/Cmd+S`** or click the **Save** button at any time to save immediately. Manual save is the only way to:

- Persist a brand-new "(unsaved)" graph — one opened with **New catalog** in the Catalogs list — for the first time. The first save creates the graph record, gives it a stable id, and acquires a lock. (**Graph → New graph** inside the builder asks for a name and creates the record straight away, so it doesn't need this step.)
- Force a save right now (e.g. before navigating away) without waiting for the 30 s autosave timer.

## Renaming, cloning, deleting

These three operations live in the **Graph** menu and on the title itself:

- **Rename** — click the graph name in the toolbar, or use **Graph → Edit details…**, which also sets the description. Available only after the first save.
- **Clone graph** — creates a copy of the current graph (default name `<name> (copy)`). You stay on the current graph; the notification has an *Open* action for the copy. Available only after the first save.
- **Delete graph** — opens a **Delete graph?** confirmation and, on confirm, releases the lock and deletes the graph **permanently, for everyone in the population**. There is no undo or restore — clone the graph first if you want to keep a copy. A graph that was never saved is simply discarded.

Graphs can also be renamed, described, categorised, tagged, set as active, or deleted from the [Catalogs list](/web/workbench/catalog-builder/#opening-the-catalog-builder) without opening the builder.

## The lock model

Only **one editor at a time** can modify a saved graph. The lock model is built around three states from your perspective:

| Lock state | Toolbar shows | What you can do |
|---|---|---|
| **You hold it** | `lock_open` icon | Full edit access. Changes save normally. |
| **Someone else holds it** | `lock` icon (clickable) | The graph is **read-only** (you'll see *"Graph opened in read-only mode (locked by another user)"*). You can browse, search, and export — but Save is disabled and most edit actions are blocked. Click the lock icon to take it over. |
| **No one holds it** | (no lock icon yet — typical for a brand-new unsaved graph) | n/a |

### When the lock is acquired

- **Loading an existing graph**: finwave automatically requests the lock as part of the load. If granted, you have the lock for the session. If denied, you enter read-only mode.
- **First save of a new graph**: as part of creating the API record, finwave acquires a fresh lock.

### How the lock stays alive: heartbeats

A lock lasts **5 minutes** on the server. Once you have it, the builder sends a **heartbeat every 2 minutes** to extend it. If the heartbeat fails (server unreachable, network drop, or the server says no), the builder treats the lock as lost and switches the graph to read-only, with the message *"Lock expired. Re-acquire the lock to continue editing."*

If you're idle for a long time and the server-side lock expires before the heartbeat catches up, the next save attempt may fail with `LOCK_EXPIRED` or `NO_LOCK`. In that case, finwave automatically tries to **re-acquire the lock and retry the save once** before reporting failure.

![Timeline of the edit lock: opening a graph acquires a 5-minute lock that a heartbeat renews every 2 minutes; a second person opening the graph gets read-only mode; if heartbeats stop the lock lapses and the graph switches to read-only, and another user can take over editing.](/diagrams/workbench/wb-cb-lock-timeline.svg)

### Force-acquiring (taking the lock from someone else)

If the lock is held by another user and they appear to have stepped away, you can take the lock:

1. Click the `lock` icon in the toolbar.
2. A **Take over editing?** confirmation warns that the other user may lose their unsaved changes.
3. Click **Take over**. If the server agrees, the lock transfers to you (*"Lock acquired. You can now edit."*) and the graph becomes editable.

The other user's builder switches to read-only when it next fails to refresh or save with the lock. When a save fails because of the lock, the notification *"Lock lost. Click the lock icon to re-acquire editing access."* has a **Re-acquire** action.

:::caution[Coordinate with the other user]
Force-acquiring is for the case where someone else genuinely abandoned the graph. If the other user is actively editing, force-acquiring will likely lose their work. Prefer to ask them to release first.
:::

### When the lock is released

- When you leave the builder (unsaved changes are saved first).
- When you delete the graph.
- When the heartbeat stops — for example after you switch to another graph or close the tab — the lock lapses once its 5 minutes run out.

## Read-only mode

You enter read-only mode whenever you don't hold the lock — either because someone else has it, or because you lost it. In read-only mode:

- The **Read-only** badge appears next to the lock icon.
- The **Save** button is disabled.
- Most write actions are blocked at the persistence layer (e.g. category changes are silently ignored if `isReadOnly` is true).
- You can still: pan, zoom, search, switch graphs, open the inspector, change styles temporarily *in the UI* (these won't persist), and export PNG/SVG.

![The Catalog Builder toolbar in read-only mode: a red closed lock icon with the tooltip Locked by another user - click to take over, a Read-only badge and a disabled Save button.](/screenshots/web/workbench/wb-cb-readonly.png)

To leave read-only mode, click the lock icon and force-acquire (if the previous holder is gone), or close and re-open the graph after they release.

## Version conflicts

The persistence layer uses **optimistic concurrency** — every save includes the version you loaded. If the server's version is newer (because someone else saved in between), the server returns `VERSION_CONFLICT` or `CONCURRENT_MODIFICATION` and the toolbar switches to the `sync_problem` icon (`saveState: 'conflict'`).

This is rare in practice because the lock prevents simultaneous edits. It can happen when:

- Network split: two clients both believed they had the lock for a while.
- Server restart that re-bumped versions while a client was offline.

To resolve, **reload the graph**. The Catalog Builder doesn't currently merge changes — the safe path is reload, re-apply your edits, and save again.

## Switching graphs while dirty

If you switch graphs (via `Ctrl/Cmd+K` or a graph-link node) while the current graph has pending changes, the builder saves before switching. If the save fails, you'll see the error state — switching may still proceed, but check the indicator before assuming your changes landed.

## What survives a session

Persisted to the server with each save:

- Nodes, edges, group nodes, graph-link nodes.
- Per-node positions, position locks, and profile-image choices (side, category, image lock).
- Per-graph styles (canvas / node / edge / deceased) and image setting.
- Graph metadata (name, description, category, tags, version).

The viewport (zoom and pan) is also saved with the graph, so re-opening drops you back where you left off.

## Error codes you might see

If a save fails with a specific error code, the toolbar's tooltip will display it. The codes the persistence layer recognises:

| Code | Meaning | Recovery |
|---|---|---|
| `NO_LOCK` | The server doesn't think you have the lock at all. | Auto-retry: re-acquire and try again once. If that fails, you're in read-only — click the lock icon to force-acquire. |
| `LOCK_EXPIRED` | Your lock timed out before the heartbeat refreshed it. | Same as above. |
| `LOCK_HELD_BY_OTHER` | Someone else holds the lock. | You're in read-only. Force-acquire if appropriate. |
| `LOCK_LOST` | Internal: detected by the heartbeat watch. | The graph switched to read-only automatically. Force-acquire to continue. |
| `VERSION_CONFLICT` / `CONCURRENT_MODIFICATION` | Another save raced yours. | Reload the graph and re-apply your edits. |

Other errors (network, 5xx) show a generic *"Failed to save"* and stay in the **error** state until your next change triggers a retry.

## Related

- [Getting Around](/web/workbench/catalog-builder/getting-around/#status-row) — toolbar indicators reference.
- [Sub-graphs & Graph Links](/web/workbench/catalog-builder/sub-graphs-and-graph-links/) — switching between graphs and what happens to locks.
