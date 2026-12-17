---
status: needs-review
primary: frontend
last_reviewed: 2026-12-17
---

# Start a group training session

**Who this is for:** Advocate
**When to use it:** To lead a live training session for multiple volunteers at once, instead of each person completing modules on their own.
**Before you start:** Pick the family you're working with in **Select Family** at the top of the page. Group sessions belong to a family's care community, so you can't start one without a family selected.

<!-- @backend: confirm who may host a group session. The frontend shows the host controls to
     admins, coordinators and advocates (components/training/group-session-entry.tsx,
     isHostEligible); this page only covers advocates. -->

## Steps

1. Go to **Volunteer Training** (under **More** in the menu) and open the **Group Training** tab.
2. Click **Start group training** at the top right of the tab.

    ![Volunteer Training page, Group Training tab, with the Start group training button highlighted.](../../assets/screens/start-group-training/start-group-training-button.png)

    ![The same Group Training tab on a phone, with Start group training highlighted.](../../assets/screens/start-group-training/start-group-training-button-mobile.png)

3. Optionally type a name in **Session title (optional)** — for example, "Wednesday Night Cohort".
4. Click **Create session**.

    ![Start group training dialog with a session title typed in and the Create session button highlighted.](../../assets/screens/start-group-training/create-session-dialog.png)

    ![The Start group training dialog on a phone.](../../assets/screens/start-group-training/create-session-dialog-mobile.png)

## What you'll see

The session's waiting room opens. It shows a 6-character code and a QR code under **Share this code** — volunteers in the room use either one to [join](manage-group-training.md). Click **Copy code** to copy it. As people join, they appear under **Joined**.

When everyone's in, click **Start session**. To call it off instead, click **Cancel session**.

### Add someone who can't scan the code

If a volunteer in the room can't join on their own device, add them yourself. Next to the **Joined** list (before or during the session), click **Add volunteer**, type a name or email in **Search volunteers…**, and select the person. You see "Added" with their name, and they appear under **Joined**. The list only offers volunteers you can see (your church's volunteers and those serving your families), and leaves out anyone already in the session. If the session has already ended, you see "This session has ended" instead.

<!-- @backend: Align-Core#577 lets a host add "a volunteer or advocate"; the picker lists
     GET /volunteers results, so confirm whether advocates appear in it for an advocate host. -->

!!! tip "Still finishing your own training?"
    Hosting doesn't require your own required modules to be complete. While you still have modules left, your **Training** page also has a **Group training** panel with the same **Start group training** button. Once you've finished all your training, that page shows **Training Complete!** instead, so use **Volunteer Training**.

!!! tip "Left the page?"
    While your session is still running, the **Group training** panel on your **Training** page shows **Resume hosting**. The session is also listed on the **Group Training** tab with its join code. Click its row and choose **Join as host** to go back to the host view, or **Complete session** to end it for everyone. A running session stays open, and can be rejoined, even after its scheduled end time.

## Related

- [Join/manage a live group training](manage-group-training.md)
- [View attendees of a group training](view-training-attendees.md)
