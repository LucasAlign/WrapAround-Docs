---
status: needs-review
primary: frontend
last_reviewed: 2026-11-30
---

# Manage reference data

**Who this is for:** Central Admin.
**When to use it:** To add, rename, or remove the values in WrapAround's shared lookup
lists — the dropdown options used across every family, church, and county.
**Before you start:** Nothing, but read the warning below before renaming or removing
anything.

## Steps

1. Open **Admin Management** from the top nav, then click **Add/Remove Reference Data**.

    ![Admin Management — Add/Remove Reference Data tab, Support Types table selected, showing entries with edit/delete icons and an Add entry link.](img/reference-data-desktop.png)

2. Pick a table from the left-hand list. The tables you'll manage here are:

    | Table | What it controls |
    |---|---|
    | Support Types | The kinds of help volunteers can offer (Meals, Transportation, Childcare, etc.) |
    | Volunteer Status | Volunteer onboarding status values |
    | Child Relationships | Relationship types between a child and their caregiver |
    | Family Status | Care-circle status values for families (vetting, active, etc.) |
    | User Types | Platform user type classifications |
    | Home Types | Type of foster home (Foster to Adopt, Kinship, Traditional, etc.) |
    | Family Structures | Household composition (Two Parent, Single Mother, Grandparent-Led, etc.) |
    | Agencies | Partner agencies that place or oversee families |
    | Languages | Preferred household languages, for language-matched support |
    | Church Status | Partnership status for churches (Prospective, Partnered, Inactive, etc.) |

3. On the right, each entry has a pencil (edit) and trash (delete) icon. Click **Add
   entry** at the bottom of the list to create a new value.
4. Some tables carry an extra setting alongside the name. Set it when adding or editing
   the entry; a badge on each row shows its current value.

    | Table | Setting | What it does |
    |---|---|---|
    | Family Status | Category: **Vetting / intake**, **Building**, **Active**, **Inactive**, or **No category** | Drives portal access (vetting) and active-family metrics, whatever the status is called |
    | Volunteer Status | Category: **Intake**, **Active**, **Paused**, **Disabled**, or **No category** | Decides who counts as actively serving; paused or disabled people are locked out of the app. A status with no category shows as **Informational** and is treated as active |
    | Support Types | **Childcare clearances required** | Needs of this type can only be claimed or assigned by childcare-approved volunteers |
    | Support Types | **Calendar icon** | The icon shown for this type on the calendar (cosmetic) |
    | Church Status | **Accepts new assignments** | Churches with this status can be newly attached to a volunteer or family. Turning it off never detaches anyone already there |

    ![The Family Status table in Add/Remove Reference Data, with a category badge (Building, Vetting / intake, Active, Inactive) beside each status.](../../assets/screens/reference-data/family-status-categories.png)

5. To delete an entry, click its trash icon, then **Remove** to confirm (or **Keep** to
   cancel). If the entry is the only one carrying a setting the app relies on, the
   confirmation warns you that deleting it changes app behavior.

## What you'll see

Changes apply immediately, everywhere the value is used.

!!! warning "This is global, organization-wide data"
    These lists are **not** per-county or per-family. Renaming an entry relabels it on
    every record that already points at it, across every county, church, and family.
    Removing one affects records still referencing it. There's no per-county copy of
    "Support Types" — editing this table changes it for the whole organization.

!!! tip "Home Types, Family Structures, Agencies, and Languages start empty"
    These four tables ship with no seed data — every organization populates them from
    its own data. Don't be surprised to find them empty on a fresh tenant.

## Related

- [Manage families & people](families-and-people.md)
- [Manage volunteers & advocates](volunteers-and-advocates.md)
