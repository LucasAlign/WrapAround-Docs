---
status: needs-review
primary: frontend
last_reviewed: 2026-12-09
---

<!-- docs-agent 2026-12-09: scope rules confirmed in Align-Core handlers/people/index.ts —
handleChildren lets advocates POST/PUT children in their serviceable families but blocks DELETE
(admins + the family itself only); parent POST forces primary_contact=false for non-admins.
Frontend: family-detail.tsx (canDeleteChildren = isAdmin, canSetPrimaryOnCreate = isAdmin, no
restrictPrimaryContact on the edit form) and families-modals.tsx. -->
# Add parent or child information

**Who this is for:** Advocates (Admins and Coordinators do the same thing).
**When to use it:** A parent or child is missing from a family's Household, or their details
are out of date.
**Before you start:** The family must be one your church serves.

## Steps

1. Open the family and scroll to its **Household** section.
2. To add a parent, click **Add Parent** below the list of parents. In the **New Parent /
   Caregiver** form, enter **Full name** (required), and optionally **Phone** and **Email**.
   Click **Add**. (The **Force enable emails** switch lets a parent without a login receive
   family emails; leave it off unless the family asked for them.)

    ![The New Parent / Caregiver form open in the Household section, with Full name, Phone, Email and Force enable emails, and an Add button.](../../assets/screens/add-parent-or-child-info/household-add-parent-form.png)

    ![The same New Parent / Caregiver form on a phone, with Full name filled in and the Add button at the bottom right.](../../assets/screens/add-parent-or-child-info/household-add-parent-form-mobile.png)

3. To add a child, click **Add Child** below the list of children. In the **New Child** form,
   enter **Full name** (required), and optionally **Birthdate** and **Relationship**. Click
   **Add**.
4. To change someone, hover over their row and click the pencil (**Edit** *name*), change
   the details, then click **Save**.

## What you'll see

The new person appears in the Household list straight away.

## What you can't do

- **Set the primary contact when adding a parent.** The **Primary contact** checkbox isn't
  on the add form for Advocates. Add the parent first, then click their pencil (**Edit**
  *name*), check **Primary contact**, and click **Save**.
- **Remove a child.** Advocates can edit and archive a child (the archive icon), but the
  remove (trash) icon is Admin/Coordinator-only.
- **Remove the primary contact** until another parent is made the primary contact; the
  confirmation explains what to do.

## Related

- [Manage families & people](../admin/families-and-people.md) (Admin/Coordinator)
- [Invite a family's parents](invite-a-familys-parents.md)
- [View child information](view-child-information.md)
