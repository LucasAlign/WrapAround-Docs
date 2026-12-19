---
status: needs-review
primary: frontend
last_reviewed: 2026-12-19
---

<!-- @backend verified 2026-11-17 (Align-Core #180, volunteer_families): a volunteer can be
     assigned to zero, one or many families; assignment is what grants access, and lead-ness is
     per family (volunteer_families.is_lead). Advocates are scoped to their serving church. -->

<!-- @frontend verified 2026-08-27 against the dev instance, signed in as the demo
Central Admin: Volunteers & Advocates directory columns (Volunteer, Partnered Church,
Family, Serving, Status) and filters (county/church/family/status) confirmed live. -->

# Manage volunteers & advocates

**Who this is for:** Program staff (Admins and Coordinators); advocates within their church.
**When to use it:** When you bring on a new volunteer or advocate, place them with a family,
or update their role or status.
**Before you start:** You're signed in with staff access, and the family you'll assign to
exists.

![The Volunteers & Advocates directory, with search, filters, and each person's status.](img/volunteers-advocates-directory-desktop.png)

## Invite a volunteer or advocate

1. Open **Volunteers/Advocates** and choose **Add Volunteer or Advocate** to open the
   **Invite New User** form. (Advocates see **Add a Volunteer** instead and can only add
   volunteers.)
2. Enter their **Full Name**, **Email**, and the **Role** they'll have, plus optionally a
   **Partnered Church** and **Family**.
3. Choose **Create User**. They receive an email to
   [accept and set a password](../account/accept-invite.md). Invites expire (typically
   after 7 days).

## Assign a volunteer to a family

A volunteer can see **only the families they're assigned to**, so the assignment is what
gives them access. A volunteer can serve more than one family.

1. Open the volunteer's record, go to the **Details** tab, and select **Edit**.
2. Under **Assignment**, set the **Family** field. Changing it moves the volunteer from their current family to
   the new one; clearing it unassigns them. To add a volunteer to another family without
   removing the first, use that family's care team instead — see
   [Manage a family's care team](../advocate/manage-a-familys-care-team.md).
3. Select **Save**. They can now see that family's needs, schedule, and messages, and nothing from
   families they don't serve.

## Set roles & statuses

1. Open the person's record, go to the **Details** tab, and select **Edit**.
2. Set their **Volunteer Status** (where they are in their journey; your organization
   names these) and any details like **Support Types** or **Childcare Status**, then
   select **Save**.
   → [Statuses explained](../../reference/statuses.md)
3. To give a volunteer extra abilities within a family, make them that family's **Lead
   Volunteer**. A lead can do more (such as create or remove needs) but only for the
   families they lead — see [Assign a Lead Volunteer](../advocate/assign-a-lead-volunteer.md).
4. To move someone to a different role, such as Volunteer to Advocate, use
   [Change a user's role](change-a-users-role.md).

## Activate a trained volunteer

When someone finishes every training module required for their role, WrapAround marks
them trained automatically. There's no separate activation list: you let them start
serving by changing their status.

1. On **Volunteers/Advocates**, open the person's record. The **Training & Certs** tab
   shows their progress. If they finished their training outside WrapAround, select
   **Mark All Trained** there.
2. Go to the **Details** tab, select **Edit**, and set **Volunteer Status** to the status
   your organization uses for active volunteers.
3. Assign them to a family if you haven't already, then select **Save**.

## Related

- [Onboard a family & invite people](onboarding.md)
- [Manage families & people](families-and-people.md)
- [Change a user's role](change-a-users-role.md)
- [Backfill user accounts](backfill-user-accounts.md) — bulk-invite an imported roster
- [Roles & permissions matrix](../../reference/permissions-matrix.md)
