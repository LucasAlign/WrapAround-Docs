---
status: needs-review
primary: frontend
last_reviewed: 2026-11-29
---

<!-- @frontend verified 2026-08-27, re-checked 2026-11-29 against Align-FrontEnd:
notifications.tsx (the in-app "coming soon" empty state), layout.tsx (bell placement:
header bell in the admin/coordinator layouts, sidebar-footer bell for church_advocate
(#588 removed it from their main nav), a "Notifications" nav item for active families, the
mobile top-bar bell for every role, and no desktop entry for volunteers/lead volunteers),
and notification-settings.tsx (the email preferences that ARE live today, documented in
../account/manage-notification-emails.md). -->

# Notifications

**Who this is for:** Volunteers, advocates, program staff, and families.
**When to use it:** To stay on top of new needs, schedule changes, messages, and circle
activity without checking constantly.
**Before you start:** You've [accepted your invite and signed in](../account/accept-invite.md).

!!! warning "In-app notifications aren't built yet"
    WrapAround has a **Notifications** area — a bell icon in the navigation — but it's an
    empty placeholder for now. It reads *"In-app notifications coming soon"*. Until it's
    live, keep up with your circle through its
    [needs](../needs/browse-needs.md), [schedule](../schedules/view-calendar.md), and
    [messages](start-thread.md) directly. This page describes how the in-app list is
    intended to work so it's ready when the feature ships.

## Email notifications work today

While the in-app list is still coming, **email notifications are already live** — and
that's how you get alerted right now. WrapAround emails you when something happens that you
might want to act on (a new need, a volunteer finishing onboarding, a family status
change), and you choose which of those emails you receive.

→ [Manage your notification emails](../account/manage-notification-emails.md)

## Where to find in-app notifications

Open **Notifications** with the **bell icon**. Where it sits depends on your device and
role:

- **On a phone:** the bell is in the top bar, for everyone.
- **Program staff on a computer:** the bell is in the top bar, next to your profile photo.
- **Advocates on a computer:** the bell is at the bottom of the left sidebar.
- **Families on a computer:** **Notifications** is an item in the left sidebar.
- **Volunteers on a computer:** there's no bell yet — open it from your phone.

Today it shows a "coming soon" message rather than a list.

![An advocate's sidebar on a computer, with Notifications highlighted near the bottom.](../../assets/screens/notifications/notifications-bell.png)

![On a phone, the bell icon in the top bar is highlighted.](../../assets/screens/notifications/notifications-bell-mobile.png)

## What in-app notifications will tell you

Once available, WrapAround will flag things that need your attention in your care circle —
such as **new or claimed needs**, **schedule** changes, new **messages**, and circle
**posts**. You'll be able to open each item to jump straight to the need, event, or
message it's about. (The exact events are still being finalized.)

## Related

- [Manage your notification emails](../account/manage-notification-emails.md)
- [Replies & read receipts](reply-read-receipts.md)
- [Browse open needs](../needs/browse-needs.md)
