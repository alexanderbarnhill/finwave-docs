---
title: "Catalog vs SNA"
description: "Side-by-side compare view, comparison snapshots, and kinship-weighted Social Network Analysis"
sidebar:
  order: 3
quickRef:
  - "Two views of relationships: catalog (researcher-curated kinship) vs SNA (data-driven co-occurrence)"
  - "Kinship overlay = catalog edges layered on the SNA graph. Missing-endpoint edges land in 'out-of-graph' rather than being silently dropped"
  - "Kinship check view (result toggle, with the overlay on) shows recovery per kin type — how many catalog kin pairs land in the same SNA community"
  - "Mismatches surface bad catalog edges, sparse data, or genuinely finer SNA splits — they're the rows worth investigating"
  - "Side-by-side compare uses the SNA's layout for both panes so the same animal sits in the same spot"
  - "Snapshots pin (catalog version + SNA job + cohort version) by reference — they don't copy data. Listed under Saved comparisons in the job's details panel"
  - "Kinship bias adds a per-edge weight bonus (default 5.0) on known kin pairs before community detection — for sparse data"
  - "Bias only uses the 4 hard kinship types (mother/father/sibling/mate). 'association' / 'often-seen-with' are excluded to avoid double-counting"
  - "Bias requires an active catalog graph; submitting without one returns 400 rather than silently no-op-ing"
  - "Don't bias for discovery analyses — biasing hides the associations the catalog doesn't already know about"
---

## What you'll learn

- How the side-by-side compare view contrasts catalog kinship against the data-driven SNA result
- What the kinship check tells you about how well the algorithm recovered known structure
- How to save a comparison snapshot for reproducible reference later
- When to enable kinship bias on a new SNA run, and what it does to the algorithm

## Two theories of "who's connected to whom"

finwave records relationships from two complementary angles:

- The **catalog graph** is *researcher-curated*. You declare in the [Catalog Builder](/web/workbench/catalog-builder/) that A is the mother of B, that C and D are siblings, that E and F are mates. These are *structural* claims grounded in your domain knowledge.
- The **Social Network Analysis** is *data-driven*. The algorithm walks your encounter records, builds a graph from co-occurrence, and runs community detection on the result. It infers structure from observed associations.

Both refer to the same animals, but neither is a substitute for the other:

- A correctly-recorded mother-of edge in the catalog isn't observable in the SNA if the pair was never recorded in the same encounter.
- A strong SNA edge between two animals tells you they associate, but doesn't say whether the association is kin, mate, or something looser.

![The same animals as a curated catalog graph with mother, sibling and mate edges, and as a co-occurrence network coloured by community; each shows ties the other cannot.](/diagrams/workbench/an-catalog-vs-sna.svg)

The features on this page exist to make the two views talk to each other.

## Kinship overlay

The SNA result has a **Show known kinship** toggle above the graph. Switch it on and finwave fetches the active catalog's relationships and overlays them on the SNA graph as a styled second edge classification. A status line shows how many relationships came from the catalog and how many are out of graph. The legend uses your population's [relationship labels](/web/administration/relationship-labels/):

| Edge style | Catalog type |
|---|---|
| Solid red, with arrowhead | `mother-of` / `father-of` (parent → offspring) |
| Solid amber | `sibling-of` |
| Solid blue | `mate-of` |
| Dashed grey | `association` |
| Dotted grey | `often-seen-with` |

The overlay only renders edges where **both** endpoints exist in the current SNA result. Catalog edges involving an animal that the SNA's filters excluded (min sightings, min encounter size, no co-occurrences in the date range) are listed separately in the kinship check as "out-of-graph" relationships — they're not silently dropped.

:::note
The SNA's kinship overlay uses the **active catalog version** at the moment you toggle it on. If the catalog evolves while the SNA result is open, refresh the page to pick up the new edges.
:::

## Kinship check

When the kinship overlay is active, the **Result view** toggle gains a **Kinship check** view. Its **Catalog vs. SNA** report (headed with the catalog version it used) compares each catalog kinship pair against the SNA's community partition and reports per-type recovery:

![The Kinship check view: the Catalog vs. SNA report lists, per relationship type (mother of, father of, sibling, mate), how many catalog kin pairs fall in the same SNA community; above it, Show known kinship is on with 12 relationships from the catalog and the kinship edge legend.](/screenshots/web/workbench/an-kinship-check.png)

Each row counts how many pairs of that type land in the *same* SNA community. Click the mismatch counter to expand the offenders — animal A in community 2, animal B in community 5 (animals are shown by the first characters of their internal ID). These are the rows worth investigating: either the catalog claim is incorrect, or the SNA has insufficient data to recover the structure, or the algorithm's choice of communities is genuinely capturing a finer split than the kinship category.

If the catalog has no mother-of, father-of, sibling-of or mate-of edges yet, the report says so. A separate collapsible at the bottom lists the catalog relationships that involve animals that didn't make it into this run. These are the catalog edges whose endpoints didn't make it into the SNA result. Listing them keeps known relationships visible even when they're not contributing to the recovery numbers.

:::tip
The mixing matrix and the kinship check don't measure the same thing. The mixing matrix counts cohort co-occurrences derived from encounter data; the recovery report measures whether catalog-asserted kin land in the same algorithmic community. Read them as two views, not as one.
:::

## Side-by-side compare view

For a deeper visual contrast, click **Compare** in the result toolbar (it is unavailable when the population has no catalog). The view swaps the single chart pane for two:

- **Left** — catalog kinship graph, edges styled by relationship type (same legend as the overlay).
- **Right** — SNA co-occurrence graph, edges weighted by frequency, nodes colored by community.

Both panes render the *same* node set with the *same* spatial positions. finwave runs the layout once on the SNA pane (its denser edge set produces the more legible layout), then places every node in the catalog pane at the same position. Same animal, same place across both panes — scan once, see both kinds of relationship.

The footer counts:

- **Animals total**
- **In both** — animals that appear in both graphs (have a kin tie *and* an SNA edge).
- **Only in SNA** — animals with no recorded kin edges.
- **Only in catalog** — animals the SNA filtered out but who appear in catalog kinship edges. They render as "phantom" greyed nodes on the catalog side.

Clicking a node in either pane highlights the same animal in both panes and pans the other view so the matched node is visible. The footer then offers **Open** to go to that individual's page. Close the compare view with the close button in its header.

## Comparison snapshots

The compare view's header has a **Save snapshot** action (available once the comparison has a catalog version and an SNA job to pin). Clicking it pins the current (catalog version, SNA job, age cohort version) tuple together with a name and optional note. Snapshots are reference-only — they don't copy the underlying artefacts, they just record which versions were paired.

Use a snapshot when you want to:

- Cite a specific catalog/SNA contrast in a report or paper.
- Revisit the exact comparison months later, even after the catalog has evolved.
- Share a reproducible reference with collaborators.

### Saving a snapshot

From inside the compare view, click **Save snapshot** in the header. An inline name + note row swaps into the header band:

- **Snapshot name** — defaults to `<job name>, <yyyy-mm-dd>` so a hurried save still produces a meaningful row. Override freely (up to 120 characters).
- **Note (optional)** — a one-liner describing what the comparison answers (up to 280 characters). Shown under the snapshot name in the saved comparisons list.

Click **Save** to commit. A short confirmation appears in the header, and the snapshot is listed under **Saved comparisons** in the job's details panel.

### Loading a saved snapshot

Select the SNA job the snapshot was saved from. Its details panel lists a **Saved comparisons** section with a count; each row shows the name, optional note, creator, save date, and the truncated catalog version id the snapshot was pinned to.

Click **Open** on a row to restore the comparison:

1. finwave fetches the SNA result of the pinned job.
2. In parallel, it fetches the catalog relationships as they were in the pinned catalog version, so the result is identical to what the catalog looked like at save time.
3. The compare view opens with both inputs already in place. Cohort filter, kinship overlay, and kinship check are computed from the loaded data — exactly as they were when the snapshot was saved.

Click the delete icon on a row and confirm to remove the snapshot. The catalog version and SNA result it referenced are not affected.

### Dangling references

If the SNA job or the catalog version is later deleted, the snapshot's references become dangling. **Open** surfaces this — a missing job produces a message that the snapshot's SNA job is no longer available and suggests removing the snapshot, and the load stops cleanly.

## Kinship-weighted SNA

Some populations have data that's too sparse for community detection to recover obvious matrilines on its own — the algorithm fragments related individuals across separate communities purely because they weren't seen together often enough.

The **Bias toward known kinship** toggle in the SNA **New analysis** drawer (Network parameters) addresses this. When enabled:

1. finwave fetches the active catalog's `mother-of`, `father-of`, `sibling-of`, and `mate-of` edges.
2. For each known kin pair, the worker adds a **per-edge weight bonus** (default 5.0) on top of any observed co-occurrence weight. Pairs with no observed co-occurrence get a new edge added at the bonus weight.
3. Community detection runs on the augmented graph.

![Kinship bias adds a weight bonus of 5.0 between known kin before community detection, so a mother and offspring rarely seen together stay in one community; association-type links are excluded.](/diagrams/workbench/an-kinship-bias.svg)

The result is a network that respects observed associations *and* keeps known kin together when the data alone would have split them. The bias never invents structure not present in the catalog — it just nudges the algorithm to honour what you've already documented.

:::caution
Soft catalog types (`association`, `often-seen-with`) are *intentionally excluded* from the bias. Those types are themselves observation-based proxies for co-occurrence; including them would double-count what the encounter data already shows. Only the four fixed kinship types contribute.
:::

The bias toggle is a hard requirement gate: if the population has no active catalog graph, submitting with the toggle on returns a 400 telling you to disable the bias or build a catalog first. We refuse rather than silently no-op so the user's instruction can't be quietly ignored.

### When to use kinship bias

- **Sparse populations** — observation density per individual is low, and known matrilines are fragmenting in the unbiased SNA.
- **Reproducibility checks** — re-run with bias on/off to compare how much the data alone supports the catalog structure.
- **Cohesion studies** — when the research question is about within-matriline behaviour, biasing toward known kin sharpens the relevant signal.

When **not** to use it:

- **Discovery analyses** — if the goal is to find associations the catalog *doesn't* know about, biasing toward the catalog hides the very thing you're looking for.
- **Comparative work across populations** — if you bias one population and not another, their SNA results aren't directly comparable. Use the same setting across the comparison set or document the difference.

The job records whether bias was on plus the catalog version it was based against, so the analysis is reproducible and auditable after the fact. **About this graph** in the details panel shows the kinship bonus among the job's settings.

## Related

- [Social Network Analysis](/web/workbench/analyses/social-network/) — the underlying analysis this page builds on
- [Running Analyses](/web/workbench/analyses/running-analyses/) — the job list and details panel
- [Catalog Builder](/web/workbench/catalog-builder/) — where kinship edges come from
- [Age Cohorts](/web/administration/age-cohorts/) — the third pinned dimension on a comparison snapshot
- [Relationship Labels](/web/administration/relationship-labels/) — per-population display label customisation
