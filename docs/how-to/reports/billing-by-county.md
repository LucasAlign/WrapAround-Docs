---
status: draft
primary: frontend
last_reviewed: 2026-11-30
---

<!-- @backend: the module's own description calls it "Admin-only", but the frontend
     doesn't gate it. Anyone who can open Reports & Impact (Admins and Coordinators) can
     add it from Add metric. Please confirm the intended audience. -->

# Billing by County

**Who this is for:** Program staff (Admins and Coordinators).
**What it is:** A worksheet on the **Reports & Impact** page. It splits your organization's
monthly WrapAround subscription across counties, based on how many active care communities
each county has.

## What it shows

A table with one row per county:

| Column | What it means |
|---|---|
| **County** | The county name |
| **Active** | The county's families whose status counts as active |
| **Monthly share** | That county's portion of the monthly subscription |

A **Total** row sums the table. The line under the title shows the tier, the monthly amount,
how many of the tier's included communities are in use (for example `42/100 used`), and
whether the bill is split **by usage** or **by capacity**.

!!! note "An on-screen calculator only"
    Billing by County doesn't change what your organization is billed. Your choices are
    saved with your report layout in this browser, like any other panel's options, and
    nothing is sent to a billing system.

## Add it to a report

Billing by County isn't part of a new report. To add it:

1. Open **Reports & Impact**.
2. Select **Add metric**, then choose **Billing by County** under **Charts**. It's added to
   the bottom of the report. A report can hold only one Billing by County panel.

    ![The Add metric menu open on Reports & Impact, with Billing by County highlighted under Charts.](../../assets/screens/billing-by-county/add-metric-billing.png)

3. Select **Options** (the gear icon) in the top-right corner of the new panel to set it up
   (see below).

## Options you can change

- **Label**: a custom title for the panel. Leave blank to keep "Billing by County".
- **Billing tier**: the subscription tier to split up.

    | Tier | Monthly price | Active care communities included |
    |---|---|---|
    | Seed | $249 | 25 |
    | Growth (default) | $599 | 100 |
    | Scale | $1,700 | 300 |
    | Flourish | $2,900 | 600 |
    | Network | custom | no fixed limit |

- **Monthly amount (USD)**: appears only for **Network**. Enter your contract's monthly
  amount.
- **Allocate across counties**:
    - **By actual usage**: divides the monthly amount by the number of active communities,
      so the county shares add up to exactly the monthly amount.
    - **By tier capacity (show unused)**: divides the monthly amount by the tier's included
      capacity, so every slot costs the same whether it's used or not. Unused slots show as
      an **Unused / central budget** row (only when no County or Church filter is set).

    **Network** has no fixed capacity, so it always splits by actual usage.

![A Billing by County panel showing counties with their monthly share, and its options open: Label, Billing tier (Growth), and Allocate across counties (By actual usage).](../../assets/screens/billing-by-county/billing-options.png)

## Which filters affect it

**County** and **Church** narrow which rows you see. A filtered view shows
"Filtered: showing part of the network's bill." Each county's share is still worked out
from the whole organization's active count, so filtering never changes a county's share.

**Date range does not apply.** The worksheet uses today's active count, and the app keeps no
history of status changes. When a date range is set, the panel shows a small **Date range N/A** badge.

## Tips & notes

!!! warning "Over capacity"
    If your organization has more active communities than the chosen tier includes, the panel
    says "Active communities exceed this tier's capacity — a higher tier may apply."

!!! note "What counts as active"
    A family counts when its status has the **Active** category, the same rule the
    Active Care Communities metric uses. Renaming a status doesn't change the count. If no
    family statuses are set up yet, the panel warns that counts may read as zero.

The worksheet is included in the CSV export (columns County, Active Communities and Monthly
Share (USD), plus the Unused and Total rows) and in printed and PDF reports.

## Related

- [Build a Reports & Impact report](../admin/reports-and-impact.md)
- [Families Served](families-served.md)
- [Manage reference data](../admin/reference-data.md)
