---
title: "Runner regions"
description: "Approving which inference runners may host models trained on a population whose data stays in its own region"
sidebar:
  order: 7
quickRef:
  - "Where: population administration → ML Center → Runner regions (population administrators)"
  - "Only for populations whose data is stored in their own region: their models are stored there too"
  - "A regional model goes only to runners approved for that region"
  - "A platform administrator proposes a runner with a basis; an administrator of any population stored in the region approves it"
  - "Approving = this machine may host models trained on this population's data, for 12 months. Platform admins still choose the models"
  - "Statuses: Proposed, Approved, Expired, Revoked. 'N waiting for you' counts proposals"
  - "Revoke: the region's models come off the runner at its next refresh (runners older than 1.1.0 keep them until they update)"
  - "Turn down closes a proposal; the runner can be proposed again later"
  - "Every proposal, approval and revocation shows in the population's recent activity"
---

## What you'll learn

- Why some populations approve the runners that host their models
- How to approve, turn down or revoke a runner

## Why approve runners

Some populations keep their data in their own region (for example in Norway). Models trained on that data are stored in the same region, and so are their model reports' sample photos. Such a model leaves the region only for an inference runner that is approved for the region.

If your population's data is stored centrally, there is nothing to approve here.

## Approving a runner

1. A platform administrator proposes a runner for the region, with a **basis**: who runs the machine, where it is, and the agreement that covers it.
2. Open your population's administration, then **ML Center → Runner regions**. The table lists each **Runner**, **Region**, **Status** and **Basis**, with a chip counting the proposals **waiting for you**.
3. Choose **Approve**, add a note if you like, and confirm.

Approving means: this machine may host models trained on this population's data, for **12 months**. Platform administrators still choose which models go to it, and its owner still accepts each one. Any administrator of a population stored in the region can approve. If no population is stored in a region, a platform administrator approves alone, and the approval says so.

| Status | Meaning |
|---|---|
| **Proposed** | Waiting for a population administrator of the region |
| **Approved** | May host the region's models until the date shown |
| **Expired** | The 12 months are over; it needs a new proposal |
| **Revoked** | Approval taken back |

## Turning down or revoking

- **Turn down** closes a proposal. The runner can be proposed again later.
- **Revoke** an approval, with a reason, at any time. Models trained on data stored in the region come off the runner at its next refresh. Runners older than 1.1.0 keep them until they update.

Every proposal, approval and revocation shows in the recent activity of each population stored in the region.

## Related

- [Model review](/web/ml-center/model-review/)
- [Platform ML Center: region approvals](/web/platform-admin/ml-center/#region-approvals)
- [Roles & Permissions](/web/core-concepts/roles-permissions/#models-and-runners-who-decides-what)
