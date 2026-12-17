---
status: needs-review
primary: frontend
last_reviewed: 2026-12-09
---

<!-- docs-agent 2026-12-09: verified against Align-FrontEnd pages/volunteers.tsx +
volunteers-modals.tsx (CreateUserModal, advocate "volunteerInvite" variant) and Align-Core
handlers/onboarding/index.ts (POST /onboarding/invite: non-admin callers may only invite the
Volunteer role, 403 otherwise; duplicate email → "A user with this email already exists.";
new volunteers get the intake-category volunteer status and the new_volunteer training track). -->

# Onboard a new volunteer

**Who this is for:** Advocate
**When to use it:** When someone from your church wants to start volunteering with a family.
**Before you start:** You'll need the volunteer's full name and email address.

## Steps

1. Go to **Volunteers** (on a phone, tap **More** first).
2. Click **Add a Volunteer** (top right).

    ![The Volunteers & Advocates page signed in as an advocate, with the Add a Volunteer button highlighted at the top right.](../../assets/screens/onboard-a-volunteer/volunteers-add-button.png)

    ![The same page on a phone, with the Add a Volunteer button highlighted.](../../assets/screens/onboard-a-volunteer/volunteers-add-button-mobile.png)

3. Under **1. Volunteer basics**, enter the volunteer's **Full Name** and **Email**, and
   optionally their **Phone**. The **Role** is locked to **Volunteer** — the form tells you
   "Advocates can only create volunteer accounts."
4. Under **2. Church and family**, optionally pick their **Partnered Church** and a
   **Family**. Picking a church narrows the family list to the families that church serves.
   To add them without a family for now, leave **Family** on **Invite without a family
   assignment**.
5. Under **3. Additional information (optional)**, add an address if it helps you coordinate
   support.
6. Click **Add Volunteer**.

    ![The Add a Volunteer panel, with the 1. Volunteer basics and 2. Church and family sections and the Role field locked to Volunteer.](../../assets/screens/onboard-a-volunteer/add-a-volunteer-panel.png)

    ![The Add a Volunteer panel on a phone.](../../assets/screens/onboard-a-volunteer/add-a-volunteer-panel-mobile.png)

## What you'll see

The panel shows **Account created for** *name*, then tells you whether the invitation went
out:

- **An invitation email with sign-in instructions was sent to** *email* — they're all set.
  You can still copy the message as a backup.
- **No invitation email was sent automatically** — click **Copy Email Message** and send it
  to them yourself. It's the only way they'll get their temporary password.

The new volunteer appears in your Volunteers list with your organization's intake status
(for example **Prospect**) and is assigned the new-volunteer training. See
[Accept your invite](accept-your-invite.md) for what happens next on their end.

!!! tip "Invite didn't go through?"
    If you see "A user with this email already exists.", that person already has a
    WrapAround account — check [How to view volunteer details](view-volunteer-details.md)
    instead of re-inviting them.

## Related

- [How to view volunteer details](view-volunteer-details.md)
- [How to assign a volunteer as Lead to a family](assign-a-lead-volunteer.md)
