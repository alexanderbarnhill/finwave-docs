---
title: "Creating Encounters"
description: "Upload images, enter metadata, and submit encounters"
sidebar:
  order: 2
quickRef:
  - "Open Submit Data from the main navigation; the encounter goes to your active population, shown under the page title"
  - "Required: date (DD/MM/YYYY, no future dates), location (name + map point or typed coordinates), at least one image, a license, and the rights checkbox"
  - "Images: JPEG, PNG, WebP, HEIC/HEIF (GIF and TIFF by drag and drop). Empty 0-byte files and duplicates (same name + size) are rejected"
  - "Coordinates can be typed as decimal degrees or degrees + decimal minutes; use negative values for south and west"
  - "Locations are reused when the name matches and coordinates are within ~11 m — agree on naming conventions with your team"
  - "Organizations: yours, plus organizations open to non-member submissions (marked 'Not a member'; some turn your submission into a join request after you confirm)"
  - "License: Public open access, Public with attribution, or Private within organization (needs at least one organization)"
  - "Predation: Yes/No, then one row per prey item with a count and an optional kill site"
  - "Uploads go straight to storage a few files at a time; retry failed files, skip them, or cancel and keep what already uploaded"
  - "Administrators, professionals and contributor proxies can submit on behalf of another contributor"
---

## What you'll learn

- What information is required to create an encounter
- What each form field means and how it affects your data downstream
- How licensing and organization association work together
- What happens while your images upload and after you submit

## The submission form

Open **Submit Data** from the main navigation. The page title reads **Submit Encounter Data**, and the name of your active population sits underneath it — the encounter is created in that population, so switch populations first if it is the wrong one.

The form is organized into sections: **Required Information**, **Organization Association**, **Additional Details**, **Consistency and Coverage**, **Rights & Licensing**, and **Review & Submit**. A summary card and a confirmation checkbox sit at the bottom.

If you have a large backlog to bring in, the **Need to upload bulk data?** link at the top of the page points to the [bulk onboarding paths](/onboarding/) instead.

![The top of the submission form: Encounter Date filled, Location named Haro Strait with a pin on the map and decimal coordinates, and four photos added in the Images card.](/screenshots/web/features/feat-enc-create-form.png)

## Required information

The **Submit Encounter** button stays disabled until the date, location, at least one image, a valid license, and the rights confirmation are all in place. Hints under the button list whatever is still missing.

### Date

Pick the date the encounter occurred, or type it as **DD/MM/YYYY**. Future dates are not allowed.

The date becomes part of the encounter's identity. It is used throughout finwave for chronological ordering, seasonal filtering, and time-series analyses such as discovery curves and capture history exports. An encounter is confined to a single day -- observations of the same group on a later date are recorded as a separate encounter.

### Location

A location needs a **name** and a **point**. Both are required.

- **Location name** -- a free-text label (e.g. "Haro Strait").
- **Map** -- click the map to drop the pin. The map opens centred on your population's area.
- **Coordinates** -- type the position instead of (or to fine-tune) the pin. Switch between **Decimal** and **Deg / min** (degrees and decimal minutes); use negative values for south and west. The format you pick is remembered for the rest of your session, including in the edit drawer and the kill-site editor.

The map pin and the typed coordinates stay in sync, so you can drop a pin and then correct the numbers from a GPS log.

finwave reuses locations behind the scenes: if a location with the same name and coordinates within ~11 meters already exists, that record is reused rather than creating a duplicate. This keeps the location list clean for filtering.

:::tip
Consistent location naming makes filtering much more useful. Agree on standard location names with your team before your first season of data entry.
:::

:::note
Some populations generalize locations for certain roles. Other members may then see an approximate position for your encounter, but you always see your own submissions exactly.
:::

### Images

Drag and drop photographs onto the upload area or click **Browse files**. Accepted formats are **JPEG**, **PNG**, **WebP** and **HEIC/HEIF** (HEIC photos are converted on the server); **GIF** and **TIFF** files can also be dragged in.

The upload area rejects:

- **Duplicates** -- a file with the same name and size as one already added
- **Empty files** -- 0-byte files, which typically come from dragging photos straight out of an app such as Photos or Mail, or from cloud-synced files that aren't downloaded yet. Export or copy the photos to a folder on your computer first, then add them from there.

At least one image is required, and there is no upper limit on how many you add. Previews are small thumbnails generated a few at a time, so selecting a large folder doesn't freeze the page. Each photo's capture date is read from its EXIF data when it is processed.

After submission, finwave's ML pipeline processes each image automatically -- see [What happens after submission](#what-happens-after-submission).

## Organization association

Associate the encounter with one or more organizations. This section is optional but directly affects who can see the encounter when you choose an organization-only license.

The **Choose organizations** list offers:

- **Your organizations** -- organizations where you are a member (pending memberships don't count).
- **Open to non-members** -- organizations that accept submissions from people who are not members, such as a tour operator you went out with. Each is marked **Not a member**. Some of these turn your submission into a request to join them; they are marked accordingly, and if you already asked to join, the entry says your join request is pending.

If any selected organization sends a join request, finwave asks you to confirm before anything is saved. **Submit and request to join** continues; **Back** returns you to the form with nothing sent. The organization's administrators see your name and what you submitted, and can accept or decline.

If a research organization has an active permit, it is shown next to the organization's name.

:::note
Organization association is independent of licensing. You can associate an encounter with an organization and still choose a public license -- the encounter is then visible to everyone, and the organization link is still recorded.
:::

## Additional details

These fields are optional but improve the research value of your data.

### Predation event

Answer **Predation observed?** with **Yes** to open the prey editor. Each row records one prey item:

- **Count** -- how many were taken (defaults to 1)
- **Prey** -- chosen from the population's prey list, maintained by your population administrators
- **Kill site** -- the place button shows **At the encounter** by default. Click it to give the kill its own name and position on a map or with typed coordinates; **Use encounter location** resets it.

Use **Add prey** for more rows, drag the handle to reorder them, and remove a row with its close button. Order and kill site are optional.

Predation data appears on the encounter page, kill sites with their own position are drawn on the encounter's map, and predation is available as an encounter filter. If your population studies predator-prey dynamics, recording this consistently is valuable.

### Observed behaviors

Select any behaviors from the population-specific behavior list. Behaviors are tags -- you can select several. They appear on the encounter page and are available as filters in encounter search.

Every population defines its own list. If you do not see a behavior you need, ask your population administrator to add it. If the population has no behaviors defined, the card says so.

### Encounter notes

A rich-text field for anything else worth recording -- field conditions, group composition, equipment used, or notable events. Notes are shown on the encounter page and keep their formatting when edited later.

## Consistency and coverage

These two questions help researchers assess the quality and completeness of your data. They have defaults, but answer them deliberately -- they affect how your encounter is interpreted in analyses.

### Location precision

**"Is the location you've chosen the exact coordinates of the encounter?"**

- **Yes, exact** -- the coordinates are the actual location of the encounter (e.g. from a handheld GPS or boat GPS log)
- **No, approximate** (default) -- the coordinates are an approximation (e.g. a general area picked on the map from memory)

The summary and the encounter page tag the coordinates as "exact" or "approximate".

### Encounter completeness

**"Does this encounter include images of every individual present?"**

- **Yes** -- all individuals in the group were photographed
- **No** -- some individuals were present but not photographed (partial coverage)
- **Not sure** (default) -- you cannot determine whether coverage was complete

This is critical for mark-recapture analyses. A "complete" encounter means the entire group was sampled, which affects capture probability calculations. If you are unsure, leave it at "Not sure" -- overstating completeness produces worse statistical results than admitting uncertainty. Coverage can be changed later from the encounter page.

:::caution
Encounter completeness directly affects the validity of population size estimates derived from capture history data. Mark-recapture models assume that within a "complete" encounter, every individual present had an equal chance of being photographed. If you mark encounters as complete when they are not, abundance estimates will be biased downward.
:::

## Rights and licensing

The license determines who can see and use your data. The **Data License** card is required.

### Public visibility

**"Can your data be publicly viewed?"**

- **Yes, public** (default) -- anyone who can see the population's encounters can see yours. The data is protected by a **Creative Commons Non-Commercial** license.
- **No, organization only** -- only members of the organizations you selected can see the encounter. **At least one organization must be selected**; otherwise an inline error appears and you cannot submit.

### Attribution requirement (public only)

If you chose public visibility, a follow-up question appears:

**"Should you be contacted before your data is used?"**

- **No, no contact needed** (default) -- your data may be used for conservation, science, and education without contacting you. This is the most permissive option and maximizes the reach of your contribution.
- **Yes, contact me** -- anyone wishing to use your data must contact you first.

![Diagram: choosing public and no contact gives Public open access; public with contact gives Public with attribution; organization only gives Private within organization, visible to members of the selected organizations. You and the population's administrators, professionals and contributor proxies always see the encounter.](/diagrams/features/feat-enc-create-licence-decision.svg)

### How the three license levels work

| Public? | Contact required? | License | Who can see it |
|---------|-------------------|---------|----------------|
| Yes | No | Public Non-Commercial Open Access | Everyone who can see the population's encounters |
| Yes | Yes | Public Non-Commercial With Attribution | Everyone; usage requires contacting you |
| No | N/A | Private Within Organization | Members of the selected organizations |

Whatever the license, you always see your own encounters, and population administrators, professionals and contributor proxies see every encounter in their population.

The selected license is shown with its Creative Commons logos and a short description. It applies to the encounter and all its images, and can be changed later under **Visibility & licence** in the encounter's [Manage drawer](/web/features/encounters/managing/#visibility--licence).

### Rights confirmation

You must check the confirmation box before submitting:

> *"I confirm that I have the legal right to submit these images and data, and I agree to the selected license terms."*

This is a legal acknowledgment. Do not submit data you do not own or have authorization to share.

## Submission summary

Before submitting, review the **Submission Summary** card. It shows the photographer, date, location, coordinates (with the exact/approximate tag), image count, completeness, organizations, number of prey targets, number of behaviors, whether notes are included, and the license.

Anything shown as **"Not set"** or **"None"** in red is missing and must be completed. **Reset Form** clears the form back to its defaults.

## Submitting on behalf of another user

If you are a **population administrator**, a **professional**, or a member marked as a **contributor proxy**, a **Submit on behalf of another contributor** panel appears at the top of the form.

You can:

- **Search for a contributor** by name
- **Create new contributor** by entering their first name, last name and email. If the email already belongs to an account, use the search instead. Turn on **Send activation email** to send them a link to activate their account and set a password.

While another contributor is selected, the panel shows **Submitting as** with their name; the close button resets it to yourself. The encounter and its images are credited to the selected contributor, not to you.

This is useful for onboarding historical data from field photographers who are not yet on the platform, or for centralizing data entry when contributors prefer to hand off their images.

## What happens after submission

A **Submission Progress** card replaces the bottom of the form. While it runs, the form is locked and finwave keeps you on the page -- the browser also asks before you close the tab -- until the submission finishes or you cancel it.

![Diagram: after you submit, the encounter is saved, images upload directly to storage with retry, skip and cancel options, then the ML pipeline runs detection, classification and identification in the background before you view the encounter.](/diagrams/features/feat-enc-create-after-submit.svg)

### Step 1: Encounter saved

The encounter record is created with its metadata, organization links, behaviors and predation targets. If the save fails, the card shows why and nothing is uploaded.

### Step 2: Image upload

Images upload **directly to storage** from your browser, a few files at a time (the number is set by the platform). Upload links are requested group by group as the batch progresses, so a large batch on a slow connection can finish without being split up by hand. Each file shows its own progress bar, and the header counts files finished.

If a file fails:

- Use the retry button on that file's row, or
- **Retry Failed** to retry every failed file, or
- **Skip & Continue** to finish without them -- you can add missing images later from the encounter page's [**Add images** drawer](/web/features/encounters/gallery-management/).

While images are uploading you can **Cancel upload**. finwave asks what to do with what has already arrived: keep the uploaded images as an encounter you can finish later, **Discard all** (the encounter is deleted), or **Never mind** to keep uploading.

### Step 3: Analysis starts

Once the uploads are finished, the encounter is finalized, added to the population's activity feed, and each image is processed by the ML pipeline:

1. **Detection** -- the model finds identifiable features (typically dorsal fins). Detections become bounding-box annotations.
2. **Classification** -- detections are classified, for example by body side.
3. **Identification** -- detections are compared against the population's catalog and possible matches are suggested.

Population administrators and professionals are notified about the new encounter once, however many photos it has.

:::note
If your population has auto-tagging turned on, a photo whose file name or IPTC caption/keywords names exactly one catalogued individual, and in which the detector finds exactly one animal, is confirmed as that individual straight away. A caption alone records the individual as *reported* for the encounter, not confirmed. Auto-tagging is configured by population administrators in the population's automation settings.
:::

### Step 4: View encounter

When the card shows **Submission complete!**, click **View Encounter** to open the encounter page. If finalizing fails, you can still view the encounter. Images may take a few moments to finish processing -- the pipeline runs in the background and results appear as they become available. You can follow the analysis status from the encounter list and review results in the [annotator](/web/features/annotator/overview/).

## How your photos are stored

finwave keeps every photo exactly as you uploaded it. What else it stores depends on the file:

| You upload | finwave keeps |
|---|---|
| A JPEG that is already upright (most camera and phone photos) | The file itself, byte for byte, with all its metadata. It is also the full-size image you see in finwave. |
| A JPEG with a rotation tag, a HEIC/HEIF, PNG, WebP or TIFF file, a camera raw file (such as CR2 or NEF, which keep their own extension), or a JPEG with extra data such as a motion photo | The untouched upload, plus an upright JPEG working copy (quality 92) that finwave shows, annotates and identifies. |

From the full-size image finwave also makes smaller copies for display and for the models: the 2048 px copy (JPEG quality 80) and smaller previews and thumbnails (quality 86). Fin crops are saved at quality 92.

The [catalog export](/web/administration/population-data/#catalog-export) contains the full-size image: your upload itself for upright JPEGs, and the upright working copy for other files.

## Related

- [Encounters](/web/core-concepts/encounters/) -- what encounters represent in finwave
- [Browsing Encounters](/web/features/encounters/browsing/) -- finding and filtering encounters
- [Editing Encounters](/web/features/encounters/editing/) -- modifying encounter details after submission
- [Gallery Management](/web/features/encounters/gallery-management/) -- managing images after submission
- [Annotator Overview](/web/features/annotator/overview/) -- reviewing and confirming ML results
- [Upload Errors](/web/troubleshooting/upload-errors/) -- when uploads fail
- [Roles & Permissions](/web/core-concepts/roles-permissions/) -- who can submit on behalf of others
- [Organizations](/web/core-concepts/organizations/) -- how organization membership affects data visibility
