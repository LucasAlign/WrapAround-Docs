---
status: draft
primary: frontend
last_reviewed: 2026-12-14
---

<!-- @backend: please confirm the audience. The Reinvite button and Registration column only
     render when the frontend isAdmin flag is set and GET /admin/backfill/users succeeds
     (Auth: Admins or Coordinators group, per the API reference). -->

# Reinvite volunteers who haven't signed in

**Who this is for:** Admins and Coordinators.
**When to use it:** Some volunteers or advocates never got a login, or got an invite but never
signed in, and you want to send them a fresh one.
**Before you start:** Nothing. The **Volunteers & Advocates** page shows a **Registration**
column once everyone's sign-in status has loaded.

## Steps

1. Select the **Volunteers/Advocates** tab in the menu at the top of the screen.
2. Find the people to reinvite. The **Registration** column shows **No account** (no login has
   been created yet) or **Invited** (has a login but has never signed in). Click the
   **Registration** header to sort, so the people who still need an invite come first, or
   click the **Not registered** filter to show only them.

    ![The Volunteers & Advocates list sorted by the Registration column, with No account badges on the first rows.](../../assets/screens/reinvite-volunteers/registration-column.png)

3. Tick the checkbox next to each person. To pick everyone in the list, tick the checkbox in
   the header row.
4. In the bar that appears at the bottom of the screen, click **Reinvite**.

    ![One volunteer ticked, with the Reinvite button highlighted in the selection bar at the bottom of the screen.](../../assets/screens/reinvite-volunteers/reinvite-button.png)

5. Check the preview in the **Reinvite N people** panel. It tells you how many:
    - **with no account will get one**, plus an invite email with a temporary password;
    - **invited but never signed in will get a new temporary password** (their old one stops
      working);
    - **will be skipped**, and why: *already registered*, *login status unknown* or *no email
      on file*.

    ![The Reinvite 1 person panel saying one person with no account will get one, with Cancel and Send 1 invite buttons.](../../assets/screens/reinvite-volunteers/reinvite-preview.png)

6. Click **Send N invites**.

## What you'll see

A summary of how many people were reinvited and how many weren't sent, with the reason for
each one that wasn't. Your selection clears once the invites are sent.

!!! warning "If an email couldn't be delivered"
    The summary lists anyone whose invite email failed, with their temporary password. That
    password is shown **once** and isn't stored. Share it with the person yourself, then close
    the panel.

!!! tip "Nothing to send?"
    If everyone you picked has already signed in, has no email on file, or has an unknown
    status, the panel says "Nobody in this selection can be reinvited." Add an email to the
    person's profile first, or pick different people.

## Related

- [Volunteers & advocates](volunteers-and-advocates.md)
- [Send an invite link](send-an-invite-link.md)
- [Accept your invite](../account/accept-invite.md)
