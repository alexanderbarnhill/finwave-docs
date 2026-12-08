---
title: "Profile Images"
description: "Show profile images on graph nodes, choose side and category per graph or per node, and lock a node's image"
sidebar:
  order: 7
quickRef:
  - "Build → Load profile images… opens a dialog with Side, Category, and 'Show any available if preferred not found'"
  - "Side and Category both 'Any' = each individual's current profile picture (falls back to a matching image if it has none)"
  - "Choosing a side or category picks a matching image instead; the fallback option fills gaps with any image"
  - "Node → animal matching: the node's linked animal first, else identifier match (case-insensitive). Graph-link and manual-only nodes are skipped"
  - "The choice saves with the graph — re-opening auto-loads images with the same settings"
  - "Per node: Inspector → Profile image → Side / Category (or 'Graph default'), then Load / refresh. Reset override returns to the graph setting"
  - "Lock image (Inspector) keeps that node's image visible even when the graph's images are off. Locked nodes have a green border"
  - "Build → Clear images removes images and the saved graph setting (current graph only)"
  - "Image nodes are 80 px tall, width follows the photo's aspect ratio; label moves under the image. No photo = placeholder icon"
---

## What you'll learn

- How profile images get attached to nodes
- The side/category filters and the fallback option
- How the image setting is saved per graph and restored
- How to choose a different image for one node, and lock it
- How nodes resolve to animals in the population catalogue

## Loading profile images

**Toolbar → Build → Load profile images…** opens the **Load Profile Images** dialog.

| Control | Options | Effect |
|---|---|---|
| **Side** | Any · Left · Right · Front · Back · Other | Restricts to images with that side. |
| **Category** | Any · Dorsal Fin · Eye Patch · Head · Fluke · Body · Other | Restricts to images of that body part. |
| **Show any available if preferred not found** | Checkbox (on by default) | If an individual has no image matching the side/category filter, fall back to any image. |

Click **Load** to fetch and apply. While images load, a loader covers the canvas and **Loading images…** shows in the toolbar.

### Which image each node gets

- **Side and Category both *Any*** — each individual's **current profile picture** is used, so nodes show the same photo as the individual's profile. An individual without a profile picture gets a matching image from its catalogue images instead.
- **A side and/or category chosen** — the first image matching the filter is used. If the fallback option is on, individuals with no match get any available image.
- **Per-node overrides** (see [below](#choosing-the-image-for-one-node)) take precedence over the graph setting for that node.

![Flowchart of how a node's image is chosen: unmatched and graph-link nodes are skipped; a per-node override wins; with Side and Category on Any the current profile picture is used; otherwise the first matching image, then any available image if fallback is on, else a no-photo placeholder.](/diagrams/workbench/wb-cb-image-resolution.svg)

### How nodes get matched to animals

For each node on the active graph, finwave resolves it to an animal in the population catalogue:

1. If the node was added from the palette, it's already linked to its animal.
2. Otherwise, finwave matches the node's **identifier** against the population's animals (case-insensitive).
3. [Graph-link nodes](/web/workbench/catalog-builder/sub-graphs-and-graph-links/#how-a-graph-link-node-behaves) are always skipped, as are nodes that can't be matched (for example a [manually added](/web/workbench/catalog-builder/adding-individuals/#adding-an-individual-manually) animal that isn't in finwave).

A notification reports the result:

- *"Loaded images for 14 node(s)"*
- *"Loaded images for 12 node(s) (2 without photos)"*
- *"No images found for 19 node(s)"*
- *"No animals found on graph"* — none of the nodes could be matched to an animal.

## How images display

- A node with an image becomes **80 px tall**, with its width following the photo's aspect ratio. The photo fills the node and the label moves below it on a dark band.
- A node whose animal has no image shows a faded **no-photo icon** with the label on top.
- Loading images doesn't change the **Width** / **Height** settings in the Styles tab; those apply to nodes without images.

![Catalog graph nodes showing dorsal-fin profile photos with labels underneath, and the selected node's Inspector with its Profile image section showing the image as Locked.](/screenshots/web/workbench/wb-cb-images-loaded.png)

## The saved image setting

Loading images saves the side, category, and fallback choices with the graph. This means:

- Re-opening the graph **automatically re-loads images** with the same settings. You don't have to re-trigger Load each session.
- Each graph has its own setting. A different graph in the same population can use a completely different side/category combination.
- Loading images marks the graph as changed, so the setting saves with the next autosave or manual save.

## Choosing the image for one node

Select a node and look at the **Profile image** section of the Inspector:

- A preview of the node's current image — or *Images off for this graph* / *No image available*.
- **Side** and **Category** — pick values for this node only, or leave them on **Graph default** to follow the graph setting. Click **Load / refresh** to fetch the image with the new choice.
- **Lock image** — keeps this node's image showing even when the graph's images are turned off (*"Locked images render even when graph-level 'Load profile images' is off"*). Locked nodes get a green border on the canvas and a **Locked** badge in the Inspector.
- **Reset override** — clears this node's side, category, and lock, and re-applies the graph setting.

Per-node choices save with the graph and are re-applied whenever images load. They're useful when one animal's best photo is a different side or body part from the rest.

Profile-image controls aren't available for nodes without a linked animal.

## Clearing images

**Toolbar → Build → Clear images** removes all images from nodes on the active graph and clears the saved graph setting. Nodes with a locked image show it again the next time the graph is opened.

This only affects the current graph — images on other graphs are unaffected.

## Where the images come from

The images come from the same image search the rest of finwave uses: each individual's profile picture and its catalogue images (typically from confirmed [annotations](/web/core-concepts/annotations/) in encounters). This means:

- When an individual's profile picture changes, the builder shows the new one the next time images load.
- An individual with no profile picture and no catalogue images has no image in the builder, even with the fallback option.
- The image search respects whatever filtering finwave applies to you (visibility, organisation, licence).

Loaded images are included in [PNG exports](/web/workbench/catalog-builder/styling-and-export/#export).

## Related

- [Adding & Editing Individuals](/web/workbench/catalog-builder/adding-individuals/) — the Inspector for individuals.
- [Styling, Layout & Export](/web/workbench/catalog-builder/styling-and-export/) — node width/height and text styling.
- [Annotations](/web/core-concepts/annotations/) — how images get associated with individuals in the first place.
