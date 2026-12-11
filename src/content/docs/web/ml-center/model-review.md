---
title: "Model review"
description: "How population administrators approve or reject new model versions for their population, and what the review shows"
sidebar:
  order: 6
quickRef:
  - "Where: population administration → ML Center → Model review (population administrators). The rail bubble counts versions waiting for you"
  - "A new version is first checked by the platform team; you can look at it, but can't decide until they release it to you"
  - "Released to you: you get an in-app notification and an e-mail 'Model ready for review'. Status: Sent to you for review"
  - "Approve or Reject needs a note. Your note shows on the training run page next to the decision"
  - "Approving doesn't deploy: a platform administrator then chooses the runners it goes to"
  - "Review shows: release gate (a floor, not an approval), what changed in the training data, same-ground evaluation, production acceptance, decisions"
  - "Not released = the platform team discarded it; their note says why. Rejected versions can be reopened (Reopen review)"
  - "Every population-scoped model goes through this review: detectors, checks and quality models as well as identifiers"
  - "Decisions show in the population's recent activity"
---

## What you'll learn

- How a new model version for your population reaches you for review
- What the review shows and how to decide
- What each status means

## How a version reaches you

When a training run for your population finishes, it uploads the new model version to finwave. Uploading doesn't put the model on any inference runner.

1. **The platform team checks it first.** They compare it with the deployed model and either release it to your population or don't release it. Until then the version shows **Uploaded, being checked by the platform team**. You can open it and look, but you can't approve or reject it yet.
2. **Released to you.** Your population's administrators get an in-app notification and an e-mail, **Model ready for review**, with a **Review the model** button. The version shows **Sent to you for review**, and the **Model review** rail item and the population Overview's **Needs attention** count it.
3. **You approve or reject it** with a note.
4. **A platform administrator deploys** an approved version to the runners. Approving alone doesn't change what the runners serve.

Every model that belongs to your population goes through this review when the platform team releases it to the population: detectors, validity checks, side classifiers and quality scorers as well as identifiers. A model the platform team releases system-wide (for every population) is approved by that release and doesn't come to you. See [Roles & Permissions](/web/core-concepts/roles-permissions/#models-and-runners-who-decides-what).

![How a model version reaches the runners: upload, the platform check, the population's review, approval, a deploy by a platform administrator to chosen runners, and each runner owner's consent.](/diagrams/platform-admin/pa-model-review-deploy-flow.svg)

## The Model review list

Open your population's administration, then **ML Center → Model review**. The list has every version uploaded for the population, newest first: **Model**, **Version**, **Status**, **Uploaded** (and by whom) and **Decided**. **Review** opens a version that waits for you; **Open** opens any other.

| Status | Meaning |
|---|---|
| **Uploaded, being checked by the platform team** | Not released yet; you can look but not decide |
| **Sent to you for review** | Waiting for your decision |
| **Approved** | Approved; a platform administrator can deploy it |
| **Deployed** | Approved and on the runners |
| **Rejected** | Rejected in your review; it can be reopened |
| **Not released** | The platform team didn't release it. Their note says why |
| **Approval revoked** | The approval was taken back; it isn't deployed again |

Hover a status to see the latest note.

## Reviewing a version

The review compares the version with the deployed version of the same model, or the last approved one if none is deployed. When nothing is deployed or approved, it says this would be the first version of the model.

- **Release gate.** What the toolkit checked before upload: calibration, the exported file, and minimum accuracy on the test split. The gate is a floor, not an approval.
- **What changed in the training data.** Individuals in both versions' training data, added and removed; photos added, removed and relabelled; new encounters and catalogue imports; when the added photos were taken; where the labels came from (all photos and added photos). A **Self-training risk** warning appears when many added photos were labelled by automatic promotion rather than by a person.
- **Same-ground evaluation.** Both models run on this version's test photos. For individuals both know, it compares rank-1 and rank-5 accuracy for this version, the deployed model as it is served now, and the deployed model re-enrolled with the new training photos. For individuals new to this version, it shows this version's accuracy and how often the deployed model calls them new.
- **Production acceptance.** How reviewers received the deployed version's suggestions (and this version's, if it has served): suggested, accepted, rejected, auto-confirmed and pending.
- **Decisions.** Every decision so far, with its note.

Populations change, so a lower score than the deployed model isn't on its own a reason to reject: weigh it against what changed in the data.

### Approve or reject

Write a **Note** saying what you weighed, then choose **Approve** or **Reject**. A note is required for both. Your note is shown on the training run page next to the decision, and the uploader and the other administrators are told in the app.

If someone else decided first, the review says **Someone decided first** and shows the current state.

A rejected version can be brought back with **Reopen review**. A version that was **Not released** can only be reopened by the platform team.

## On the training run page

The run's header in **ML Center → Training** shows **Model:** with the same status, and **Review** or **Open review**. The run's **Register** stage explains what happens next for each status.

## Related

- [Runner regions](/web/ml-center/runner-regions/): approving runners for your population's region
- [Platform ML Center: how models reach runners](/web/platform-admin/ml-center/#how-models-reach-runners)
- [ML Center Overview](/web/ml-center/overview/)
- [Roles & Permissions](/web/core-concepts/roles-permissions/#models-and-runners-who-decides-what)
