---
status: needs-review
primary: frontend
last_reviewed: 2026-12-17
---

<!-- @backend verified: completing all assigned modules auto-promotes a trainee to
     "trained, not active"; an admin then activates them before they serve. -->

<!-- @frontend verified 2026-08-27 against the dev instance, signed in as the demo
Volunteer: Required-modules progress bar, per-module Continue/Locked state, and a
"Join a group training session" link all confirmed live on the Training page. -->

# Find your modules & track progress

**Who this is for:** Volunteers and advocates completing training.
**When to use it:** When the program has assigned you training to finish before (or while)
you serve.
**Before you start:** You've [accepted your invite and signed in](../account/accept-invite.md).

![Your training modules with a progress bar and per-module status.](img/volunteer-training-modules-desktop.png)

## Steps

1. From the main menu, open **Training**.
   You'll see your **modules** and your progress on each.
2. Open a module to work through it, then tap **Mark Complete** when you're done.
3. Repeat until every assigned module shows as complete. Your progress updates as you go.

## While your training is locked

Until your required training is recorded, the rest of WrapAround is locked. The top of your **Training** page shows "All volunteer features are locked until your training is complete." You can still open **Training** and your own profile.

If you try to open any other page, WrapAround brings you back to **Training** and shows a **Training required** message. Choose **Go to profile** to update your profile, or **Back to training** to keep going. Every volunteer feature unlocks once your required training is recorded.

## If your organization doesn't allow self-training

Some organizations record required training only at group sessions. When yours does, the
top of your **Training** page says "Your required training will be recorded with your
advocate or at a group session." Instead of a list of required modules, the **Required**
section shows a notice:

- It opens with your organization's name followed by **does not allow self-training.**
  All training must be completed in a group training session. Check the training events listed above it, or ask your
  advocate or coordinator when the next group training event is.
- If you've attended a training and your status still shows untrained, contact your
  church advocate. Their name, email and phone number are listed in the notice when
  WrapAround has them.
- The notice also shows how many of your required modules have been recorded so far.

You can still open any **Optional** modules yourself.

<!-- @backend: confirm the advocate contact list in this notice. FE #851 says GET
/volunteers/advocates returns nothing to a volunteer until Align-Core#568 ships, so the
list may be empty for now. -->

## What happens when you finish

When you complete **all** your assigned modules, WrapAround records you as **trained**. A
program staff member then **activates** you so you can start serving a family — there can
be a short wait for that step.

## What you'll see

A list of your modules with a clear done / not-done state, and an overall sense of how much
is left.

!!! tip "Finish before you're needed"
    Completing training early means you're ready to be activated and placed with a family
    as soon as there's a fit.

## Related

- [Access training resources](resources.md)
- [Statuses explained](../../reference/statuses.md)
