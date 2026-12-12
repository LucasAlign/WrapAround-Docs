---
status: needs-review
primary: frontend
last_reviewed: 2026-12-12
---

<!-- @backend verified: families are associated with a county; advocates are scoped to a
     serving church (distinct from a family's attending church). Churches and communities/
     families can be CSV-imported, with imports recorded in the audit log. -->

<!-- @frontend verified 2026-12-12 against Align-FrontEnd pages/churches.tsx and
churches-modals.tsx, and live as the demo Central Admin: columns Church, County, Status,
Families, Serving, Not Serving, Contact; filters All Counties / All Families / All Statuses;
Add Church opens the Add New Church panel; per-row Edit church / Delete church icons.
The old Overview "Database" panel with Export CSV is gone: MasterListModal is defined in
dashboard-modals.tsx but never rendered, and the Overview now shows "Service at a Glance"
with no export. Backend (Align-Core handlers/organizations): church and county
POST/PUT/DELETE need Admins or Coordinators (isAdmin); an advocate may PUT only their own
church. -->

# Manage churches & counties

**Who this is for:** Program staff (Admins and Coordinators).
**When to use it:** When you set up or update the churches and counties your program works
with.
**Before you start:** You're signed in with staff access.

## Why churches and counties matter

- **Churches** are how advocates are scoped: an advocate can see every family whose
  **serving church** is theirs. (A family's *serving* church — the one coordinating care —
  can differ from the church a family *attends*.)
- **Counties** group families and volunteers geographically; coordinators manage by county.

## Add a church

1. Open **Churches** in the navigation bar, then click **Add Church**.

    ![The Churches directory with the Add Church button highlighted.](../../assets/screens/organizations/churches-add-church.png)

2. In the **Add New Church** panel, enter the **Church Name** (required). Fill in the
   address, **County**, **Status**, **Website** and **Contacts** if you have them.

    ![The Add New Church panel with Church Name, address, County, Status, Website and Contacts fields.](../../assets/screens/organizations/add-new-church-dialog.png)

3. Click **Add Church**. You'll see **Church added**.

## Edit or delete a church

1. In **Churches**, find the church. Search by name, city or contact, or narrow the list
   with **All Counties**, **All Families** and **All Statuses**.
2. Click the pencil (**Edit church**) at the end of its row. You can also click the row to
   open the church, then click **Edit**.

    ![The Churches directory with the Edit church pencil highlighted on the first row.](../../assets/screens/organizations/churches-edit-church.png)

3. Make your changes and click **Save Changes**. You'll see **Church updated**.

To delete a church, click the bin (**Delete church**) in its row, then click **Delete** to
confirm. This can't be undone.

The directory shows each church's **County**, **Status**, how many **Families** it serves,
how many of its volunteers are **Serving** and **Not Serving**, and its primary **Contact**.

!!! tip "For coordinators"
    The Churches list starts filtered to your county. Change **All Counties** to see others.
    You also get **Act as advocate** on each row, to see WrapAround the way that church's
    advocate does.

## Counties

Counties group families and volunteers geographically, and coordinators manage by county.
Admins and Coordinators manage them from **Counties** in the navigation bar — see
[Manage counties](manage-counties.md). Counties show up as a **filter** on the Churches,
Families, and Volunteers directories and as a **County** field when you create a family,
church, or user.

## Related

- [Manage families & people](families-and-people.md)
- [Manage volunteers & advocates](volunteers-and-advocates.md)
- [Roles & who sees what](../../concepts/roles-and-visibility.md)
