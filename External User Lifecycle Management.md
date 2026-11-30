# External User Lifecycle Management

Manage the lifecycle of external (guest) users in Microsoft Entra ID Governance — time-limited access on request, periodic recertification, and (planned) automated offboarding.

| Step | Result |
|---|---|
| Access package | `External-Partner-Access` created in the General catalog, scoped for external/guest users, approval required, assignments expire after 90 days |
| Recurring review on the package | Access reviews required on the package's assignment policy, review duration 14 days, quarterly recurrence |
| Standalone access review | `Quarterly-Guest-Access-Review-M365-Groups` — scope *Guest users only* across Microsoft 365 groups, resource owners as reviewers, quarterly recurrence, auto-apply **Remove access** if reviewers don't respond |
| Lifecycle Workflows (offboarding automation) | Blocked behind a Microsoft Entra ID Governance premium license this tenant doesn't hold. Activating the free trial turned out to require pre-authorizing a recurring card charge, so it was **not** activated — the licensing wall and the planned workflow design are documented instead of faking a live run |

## Repository layout

```
.
├── External User Lifecycle Management.md   # this file
└── screenshots/                             # account/tenant details redacted
```

## Prerequisites

- A Microsoft Entra ID tenant with Entra ID Governance entitlement management and access reviews enabled. A banner in the portal notes that a **linked Azure subscription** is required to use ID Governance features for guest users specifically (billed per unique guest user per month) — this lab's package and review both target guests, so that banner is expected and not an error.
- An Entra role that can manage the feature being configured: **Identity Governance Administrator** covers entitlement management and access reviews; **Lifecycle Workflows Administrator** (or Global Administrator) is needed for Part 3.
- For Part 3 specifically: an active **Microsoft Entra ID Governance** (or Microsoft Entra Suite) license. Without one, Lifecycle Workflows is visible in the left nav but every action returns a 401/403.

## Part 1 — Entitlement Management: time-limited access for external users

Created an access package, `External-Partner-Access`, in the default General catalog. The package's description states its purpose directly: request/approval, a time-limited assignment, and a recurring review — the three building blocks of external-user lifecycle governance in one object.

The package's policy (`Initial Policy`) requires approval to request access and sets assignments to **expire after 90 days**, with **Require access reviews: Yes**. That expiration is what actually bounds a guest's access — even if a reviewer never acts, the assignment lapses at 90 days on its own.

![Access packages list showing External-Partner-Access](screenshots/01-access-packages-list.png)

![External-Partner-Access overview — description, resource roles, policy count](screenshots/02-access-package-overview.png)

![Initial Policy detail — 90-day expiration, Require access reviews: Yes](screenshots/03-access-package-policy-expiration.png)

## Part 2 — Access Reviews: recurring recertification of guest access

Entitlement management handles the *request* side of the lifecycle; a standalone access review handles ongoing *recertification* for guests who already have access through other means (e.g. direct group membership), not just through an access package.

Created `Quarterly-Guest-Access-Review-M365-Groups`, scoped to **Guest users only** across Microsoft 365 groups, reviewed by the resource (group) owners, recurring **quarterly** with a 14-day review window. "Auto apply results to resource" is enabled, with **Remove access** selected for "If reviewers don't respond" — so a review that nobody acts on still resolves itself instead of silently expiring with stale access left in place.

![Access reviews list showing the quarterly review as Active](screenshots/04-access-reviews-list.png)

![Access review overview — Quarterly recurrence, Scope: Guest users only](screenshots/05-access-review-overview.png)

![When completed settings — auto-apply enabled, Remove access on no response](screenshots/06-access-review-auto-apply-settings.png)

## Part 3 — Lifecycle Workflows: automated offboarding, and the licensing wall

Lifecycle Workflows is the piece that would close the loop — reacting to a guest's inactivity or expiration date and running tasks (disable, remove from groups, send a notification) without anyone opening the portal. This tenant doesn't have the premium license it requires, and that showed up three separate ways: a "Get a license" banner on the Lifecycle workflows Overview, a flat "You do not have sufficient permissions to view or manage guest lifecycle policies" message on the Guests policy page, and a 401 on the Workflows list itself.

![Lifecycle workflows Overview — Get a license / Explore licensing options banner](screenshots/07-lifecycle-workflows-license-gate.png)

![Guests lifecycle policy page — insufficient permissions message](screenshots/08-lifecycle-workflows-guests-permission-error.png)

Microsoft 365 offers a free trial of Entra ID Governance that would unlock this, so that was the plan — until checkout required checking a box authorizing recurring payments: **$7.35/license/month + estimated tax, 25 licenses, auto-billing to the tenant's card on file the day after the trial ends**, with no separate "decline auto-renew" option earlier in the flow. That's a real financial commitment attached to a "free" trial, not a $0 action, so it wasn't activated. In a real tenant this is exactly the kind of licensing decision that should go through whoever owns the Microsoft 365 billing relationship, not get clicked through solo to finish a lab.

**Planned workflow design** (not yet executed against this tenant):

- **Trigger / scope:** guest users, condition on `externalUserState` or days since last sign-in (e.g. no sign-in for 90 days, aligned with the access package's own expiration above).
- **Tasks:** remove the user from all groups and Teams, revoke all sign-in sessions, then (after a grace period) delete the guest account — with a notification task to the sponsor/resource owner before the removal task runs, so there's a human checkpoint before anything destructive fires.
- **Schedule:** daily evaluation, consistent with Microsoft's recommended cadence for lifecycle workflows so changes in sign-in activity are caught promptly rather than monthly.

This stays a design until the licensing question above is actually resolved — it's written up at the same level of confidence as "what I'd build next," not "what I verified Graph returns."

## Notes and gotchas

- **Guest-targeted Entra ID Governance features bill per guest, and require a linked Azure subscription.** The portal surfaces this as a banner on both Access packages and Access reviews — easy to miss the first time and assume it's a permissions issue.
- **"Auto apply" + "Remove access" is a loaded combination.** The access review UI itself warns about this when you enable it: a review nobody acts on will remove the guest's access automatically. That's the intended end-to-end lifecycle behavior for this lab, but it's worth flagging in any handoff doc for a real tenant — a reviewer being on vacation shouldn't silently offboard someone's active partner.
- **A "free trial" licensing flow can still mean a real credit card authorization.** Don't assume $0.00 shown at one step means no payment method gets attached — read the actual authorization text before checking the box.
- **The 401 on Lifecycle Workflows looks like a permissions bug before it looks like a licensing gate.** All three symptoms (banner, inline permissions message, 401 on the list) pointed to the same root cause once cross-checked; any one of them alone could be misread as a role assignment problem.
- **Global Administrator in the demo tenant was not enough to bypass the license requirement** — Lifecycle Workflows gates on tenant licensing, not on role.

## Status and testing

Parts 1 and 2 (the access package and both access reviews) were configured and verified live in a demo Microsoft Entra ID tenant — screenshots above are from the live portal, with the tenant domain, tenant ID, object IDs, and signed-in account redacted. Part 3 was not executed live: the license it requires was not activated (see above), so the workflow design in Part 3 is a plan, not a tested configuration.

## Skills Demonstrated

- Microsoft Entra ID Governance: Entitlement Management, Access Reviews, Lifecycle Workflows
- External/guest user access lifecycle design (request → approve → time-bound → recertify → offboard)
- Reading and diagnosing a licensing gate vs. a permissions/role gate
- Recognizing a recurring-billing commitment inside a "free trial" flow before authorizing it

## Tools Used

- Microsoft Entra admin center (entra.microsoft.com)
- Microsoft 365 admin center Marketplace (billing/licensing flow, evaluated but not purchased)
