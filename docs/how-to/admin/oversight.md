---
status: needs-review
primary: frontend
last_reviewed: 2026-12-09
---

<!-- @backend verified: every import/key operation is written to the audit log; the audit
     log is visible to Admins and Coordinators, not to advocates or volunteers. -->

<!-- docs-agent 2026-12-09: Align-Core no longer has a trained_not_active onboarding state or
     any auto-promotion on training completion (no reference in src/). A volunteer becomes
     active through their volunteer status (category active / NULL, #455). The Volunteer
     Progress matrix (training-management.tsx) has Search volunteer…, Filter by role and
     Filter by status (Not started / In progress / Completed) controls. -->

<!-- @frontend verified 2026-08-27 against the dev instance, signed in as the demo
Central Admin: Reports & Impact (route /dashboard/reports) with county/church filters
and Export CSV/PDF; the Volunteer Progress matrix under Training Management; and the
Audit Log tab under Admin Management (Action/Actor/Timestamp columns, search + date
range) all confirmed live. -->

# Oversight

**Who this is for:** Program staff (Admins and Coordinators).
**When to use it:** To keep an eye across the whole program — what's covered, who's trained,
and what's changed.
**Before you start:** You're signed in with staff access.

![Reports & Impact, with a county filter and CSV/PDF export.](img/oversight-reports-desktop.png)

## Needs coverage

Admins and Coordinators don't have a needs board of their own — needs live with each family
and are worked by advocates and volunteers. To watch coverage across the program, use
**Reports & Impact**, which surfaces figures like **Needs Fulfilled** alongside families and
volunteers served.

## Training matrix

See who has completed which training modules at a glance.

1. Open **Training Management** and stay on the **Volunteers** tab to see the
   **Volunteer Progress** matrix.
2. Narrow it with the search box, the role filter (**All roles**, **Volunteers**,
   **Advocates**) and the status filter (**Not started**, **In progress**, **Completed**).
3. When someone has **Completed** their training, finishing training doesn't change their
   status on its own. Open them under **Volunteers/Advocates** and set their **Volunteer
   Status** to the one your organization uses for active volunteers.

![The Volunteer Progress matrix under Training Management.](img/oversight-training-matrix-desktop.png)

## County analytics

Coordinators and admins can review **county-level** numbers to understand reach and load by
county. Open **Reports & Impact** and use the **County** filter to focus on one county; you
can **Export CSV** or **Export PDF** for sharing.

## Audit log

Every import and key change is recorded in the **audit log**, so there's always a record of
who did what.

1. Open **Admin Management** and choose the **Audit Log** tab.
2. Search by name, action, or details (or filter by date) to confirm an import landed or to
   trace a change. The audit log is available to Admins and Coordinators only.

![The audit log, under Admin Management.](img/oversight-audit-log-desktop.png)

Many changes can be put back from here. See
[Undo a change from the audit log](undo-a-change-from-the-audit-log.md).

## Related

- [Undo a change from the audit log](undo-a-change-from-the-audit-log.md)
- [Manage volunteers & advocates](volunteers-and-advocates.md)
- [Manage families & people](families-and-people.md)
- [Roles & permissions matrix](../../reference/permissions-matrix.md)
