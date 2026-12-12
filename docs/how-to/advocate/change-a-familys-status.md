---
status: draft
primary: frontend
last_reviewed: 2026-11-29
---

<!-- @backend: confirm the advocate rules below match evaluateAdvocateStatusWrite
(Align-Core#434): advocates only when `families.advocate_can_change_status` is on; with
`families.advocate_status_change_excludes_intake` on (default), never from or into an
intake (`vetting`-category) status. Frontend source: advocateStatusAccess in
Align-FrontEnd lib/tenant-settings.ts and the Change Status control in
pages/family-detail.tsx. -->

# Change a family's status

**Who this is for:** Program staff (admins and coordinators). Advocates, only if your
organization has turned this on.
**When to use it:** To move a family along — for example from intake into care, or to an
inactive status when their care ends.
**Before you start:** Open the family from **Families**. To move a family out of intake,
they must have signed the current participation agreement.

## Steps

1. Go to **Families** and open the family.
2. Click **Change Status**, next to the status badge at the top of the page.

    ![The family page header with the Change Status button highlighted.](../../assets/screens/change-a-familys-status/change-status-button.png)

    ![On a phone, Change Status sits beside the status badge under the family name.](../../assets/screens/change-a-familys-status/change-status-button-mobile.png)

3. In the **Change status** list, click the status the family moves into. Inactive
   statuses sit at the bottom, shown in red.

    ![The Change status list, with an inactive status shown in red at the bottom.](../../assets/screens/change-a-familys-status/change-status-list.png)

    ![The Change status list on a phone.](../../assets/screens/change-a-familys-status/change-status-list-mobile.png)

4. If you picked an inactive status, confirm in the **Move … to …?** dialog by clicking
   **Move to** *status*.

## What you'll see

A confirmation ("Status updated — now *status*") and the new status in the badge at the
top of the family's page.

Moving a family to an inactive status closes their care. Their record, care team and
history are kept, and you can move them back at any time.

!!! note "Waiting on signed agreement"
    If a family in intake hasn't signed the current participation agreement, you'll see
    **Waiting on signed agreement** beside the button. Until they sign, the list offers
    only inactive statuses — you can close the family, but not move them into care.

!!! tip "For advocates"
    - You see **Change Status** only if your organization lets advocates change a
      family's status. If you don't see it, ask your coordinator.
    - Your organization may also keep intake to staff. Then, for a family still in intake,
      the button is greyed out with **Families in intake can only be moved by staff.**, and
      intake statuses never appear in your list.
    - You can't change **Status** from **Edit Details** — that field is read-only for
      advocates.

## Related

- [How to modify a family's profile](modify-a-familys-profile.md)
- [Statuses](../../reference/statuses.md)
- [Roles & who sees what](../../concepts/roles-and-visibility.md)
