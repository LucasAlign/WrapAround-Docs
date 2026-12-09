---
status: needs-review
primary: frontend
last_reviewed: 2026-12-09
---

<!-- @frontend verified 2026-08-27 against the dev instance, signed in as the demo
Coordinator: Overview tab, county-scoped Impact at a Glance tiles, and the same
nav tabs as Central Admin all confirmed live. -->

<!-- docs-agent 2026-12-09: corrected the scoping claim. Align-Core utils/auth.ts gives the
Coordinators group the same backend access as Admins (no county scoping); the frontend
narrows views client-side only, seeding the dashboard's county filter from the coordinator's
own counties (pages/dashboard.tsx useDefaultCountyFilter, components/county-scope-picker.tsx).
Live check as the demo Coordinator: "Showing 3 Counties" filter, Quick Links panel. -->

# Getting started for coordinators

As a **coordinator** you have the same full access as program staff, with a view focused on
managing your **county**. You can see and manage every family in every county. Your
dashboard starts filtered to your own county (or counties), and you can change that filter
whenever you need a wider view.

![Your coordinator dashboard after signing in — Overview tab, filtered to your county.](img/coord-dashboard-desktop.png)

## Your first day, step by step

1. **Sign in.** Use your invite, set a password, and sign in.
   → [Accept your invite & sign in](../how-to/account/accept-invite.md)
2. **Finish your profile.** Add your details and photo.
   → [Update your profile](../how-to/account/update-profile.md)
3. **Get your bearings on Overview.** Your dashboard opens on **Overview** — a
   panel grid you can rearrange with **Edit layout**. It has **Impact at a Glance** stats
   (Families, Partner Churches, Volunteers, Advocates, Foster Children Served), **Quick
   Links** for adding a volunteer or family and sending invite links, a searchable
   **Service at a Glance** panel (volunteers, advocates, families, churches), a Prayer
   Spotlight, and a To-Do panel. The **Showing** filter at the top right starts on your
   county; open it to pick other counties, or clear it to see every county.

    ![The coordinator Overview, with the Showing county filter highlighted at the top right.](../assets/screens/coordinators/overview-county-filter.png)

4. **Know your nav.** Across the top: **Overview, Volunteers/Advocates, Churches,
   Counties, Families, Training Management, Admin Management, Reports & Impact,
   Settings.** These are the same tabs a Central Admin sees.
5. **Learn the county-wide workflows.** Day to day, your work is the same as program
   staff, focused on your county:
   - [Onboard a family & invite people](../how-to/admin/onboarding.md)
   - [Manage families & people](../how-to/admin/families-and-people.md)
   - [Manage volunteers & advocates](../how-to/admin/volunteers-and-advocates.md)
   - [Oversight: needs, training & audit log](../how-to/admin/oversight.md)
   - [Manage training modules](../how-to/admin/training-management.md)
   - [Manage family agreements](../how-to/admin/family-agreements.md)
   - [Manage reference data](../how-to/admin/reference-data.md)

!!! tip "Reference data is organization-wide, not county-wide"
    Support Types, Volunteer Status, and the other lookup tables under **Admin
    Management → Add/Remove Reference Data** are shared platform-wide — a change you
    make there affects every county, not just yours. See
    [Manage reference data](../how-to/admin/reference-data.md) before editing one.

## What you can do

Your backend access matches an Admin's — see [Roles & who sees what](../concepts/roles-and-visibility.md).
