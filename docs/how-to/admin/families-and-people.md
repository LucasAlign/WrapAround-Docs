---
status: needs-review
primary: frontend
last_reviewed: 2026-12-09
---

<!-- @backend verified: a "community" IS a family (1:1 merge); the family is the WrapAround
     care circle. Family records hold parents and children; one parent is the primary contact.
     CSV import of families is supported and every import is written to the audit log. -->

# Manage families & people

**Who this is for:** Program staff (Admins and Coordinators); advocates for their church's
families.
**When to use it:** When you set up a new family or update who's in one.
**Before you start:** You're signed in with staff access.

![The Families directory, as Central Admin — search, filters, and a New Family button.](img/families-directory-desktop.png)

## The family is the care circle

In WrapAround a **family** *is* the care circle — everything else is organized
around it. A family record holds its **parents** and **children**, with one parent set as
the **primary contact**. Each family also contains lots of information regarding the family and how they can be served.

## Add a family (Admins and Coordinators)
**NOTE:**
While working in this new family page your changes will be saved as you go. This means you can refresh, navigate to other pages or tabs to look up information and when you return your changes will still be there. When you come back, a small message at the top of the page says "Restored your unsaved draft from 9:19 PM. Nothing has been created yet." Click **Start over** on that message to clear every field. To discard your changes instead of keeping them as a draft, click **Cancel** at the bottom of the page. The information you have filled in is saved locally in your browser, it will survive a refresh, but it will **not** survive closing and re-opening the tab.

1. Open **Families** and choose **New Family**.
2. Fill in, at minimum, the **Family Name** and **Primary Contact** information.
	- **Family Name** This is not forced as a unique value, but ideally you don't want duplicate family names. You will be warned if the family name you have entered is a duplicate. Current best practice is to use the first and last name of the primary contact.
	- **Primary Contact** means adding a parent with a name, email address, and checking the primary contact checkbox.
	- **NOTE:** The **Create Family** button will be disabled until you have entered at least these two items.
3. Clicking on **Create Family** will create the family, save all your entered data, and then take you directly to the new family page.
![The New Family form, with the required-fields callout and a staff-only Intake Notes panel.](img/new-family-form-desktop.png)

<!-- @frontend verified 2026-08-27 against the dev instance, signed in as the demo
Central Admin: /families/new shows a "To create a family you need" callout (Family
Name; one parent marked primary contact with an email), plus County, Serving Church,
Attending Church, and Address fields, and a staff-only "Intake Notes" side panel not
previously documented. -->

## Update a family

1. Open the family from **Families**.
2. Click **Edit Details** in the top right.
3. Make any changes you want.
4. Click **Save Changes** in the top right, then **Save Changes** again in the
   **Save changes?** confirmation.

## Add a parent or child to a family

1. Open the family and scroll to its **Household** section.
2. Click **Add Parent** below the parents (or **Add Child** below the children).
3. An inline form opens. For a parent: enter **Full name** (required), optionally **Phone** and **Email**, and check **Primary contact** if this person is the family's main point of contact.

    ![Household section with the "New Parent / Caregiver" inline form open, showing Full name, Phone, Email, and Primary contact fields](img/add-parent-modal-desktop.png)

    ![Same form on mobile](img/add-parent-modal-mobile.png)

4. Click **Add**.

**What you'll see:** the new parent or child appears immediately in the Household list.

!!! tip "Advocates"
    Advocates can add and edit parents and children in the families their church serves
    ([steps](../advocate/add-parent-or-child-info.md)).
    Permanently deleting a child stays with Admins; an Advocate archives the child instead
    (see [Archive a family or child](archive-a-family.md)).

### Send family emails to a parent without an account

Family notification emails only reach parents who have a WrapAround login. When you add
or edit a parent who has no account, turn on **Force enable emails** to send them family
notification emails anyway. Without an account they can't choose which emails they get.
If the parent already has an account the switch is on and locked, and they manage their
emails in their own notification preferences. Parents with an account show a **Has login**
badge in the Household list.

## Family photo

### Add or change a photo
1. Open the family. The photo sits beside the **Family Bio** at the top of the page.
2. Click **Add a family photo** (or **Change family photo** if it already has one).
3. Choose an image. JPEG, PNG, WebP or HEIC files up to 10 MB work. You'll see
   "Family photo updated" when it's saved.

### Remove a family photo
1. Open the family.
2. Click **Remove** below the photo. You'll see "Family photo removed".

!!! warning "Never use real PII in examples or templates you share"
    Family information is sensitive. Keep any exported or filled-in CSV files secure and out
    of shared locations.

## Related

- [Archive a family or child](archive-a-family.md)
- [Manage volunteers & advocates](volunteers-and-advocates.md)
- [Onboard a family & invite people](onboarding.md)
- [Manage churches & counties](organizations.md)
- [Oversight](oversight.md)
