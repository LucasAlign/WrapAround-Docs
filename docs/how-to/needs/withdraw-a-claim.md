---
status: needs-review
primary: frontend
last_reviewed: 2026-12-13
---

<!-- @frontend verified 2026-12-13 against Align-FrontEnd main (a44914f): a plain volunteer
     now has a self-service "Give up" button on their own claim in the Schedule day popup
     and agenda list (pages/schedule.tsx DayRow, #619; title "Remove yourself from this
     day"). It opens a "Give up this day?" confirmation (confirm "Give up this day", cancel
     "Never mind"); success toast "You've been removed from this day". A whole-series claim
     is excused for that date only; a single-day claim is deleted. Manager labels below
     ("This day", "Cover a series volunteer for this day", "Excuse from this day",
     "Excuse", "excused this day", "Assign volunteers") are unchanged. -->

<!-- @backend verified 2026-12-13 against Align-Core care handler DELETE
     /wraparound/need-claims/{id}: the claim holder, an admin, or a manager of the family
     (advocate / lead) may remove a claim or, with ?occurrence_date=, excuse a series claim
     from one date. -->

# Withdraw a claim

**Who this is for:** Volunteers giving up a day they signed up for, and lead volunteers,
advocates, and program staff releasing someone else.
**When to use it:** You (or a volunteer you manage) can no longer do a need, and the slot
should go back to the open list for someone else.
**Before you start:** The need is [claimed](claim-a-need.md). If you might still make it,
[request coverage](request-coverage.md) instead. That keeps you signed up while you look
for backup.

## Give up your own day

1. Go to **Schedule** and click the day you're signed up for.
2. Find your need. It shows **You're in**. Click **Give up**.

    ![The Schedule agenda list with a need marked You're in, and the Give up button outlined.](../../assets/screens/withdraw-a-claim/give-up-button.png)

    ![The same agenda list on a phone, with Give up outlined.](../../assets/screens/withdraw-a-claim/give-up-button-mobile.png){ width="320" }

3. Read the **Give up this day?** message, then click **Give up this day**.

    ![The Give up this day? confirmation, saying the slot reopens for others to claim.](../../assets/screens/withdraw-a-claim/give-up-confirm.png)

    ![The Give up this day? confirmation on a phone.](../../assets/screens/withdraw-a-claim/give-up-confirm-mobile.png){ width="320" }

A **You've been removed from this day** message confirms it. For a recurring need you
signed up for as a whole series, you're only off that one day. You stay on every other
day.

## Release someone else (leads, advocates, and staff)

### For a recurring need (one occurrence)

1. Go to **Schedule** and click the day with the occurrence.

    ![Day popover for a recurring need, with This day and Series buttons](img/day-popover-lead-desktop.png)

2. Click **This day** to open the day's detail dialog.
3. Under "Cover a series volunteer for this day", click the **person-with-an-X icon**
   (hover text: **Excuse from this day**) next to the volunteer's name.

    ![Modify This Day panel with a volunteer's claim struck through and marked excused this day](img/modify-this-day-desktop.png)

4. Click **Excuse** in the confirmation. This can't be undone. The volunteer's name is then
   struck through and labelled **excused this day**.

### For a one-time need

1. Go to **Needs**, find the need, and click the **pencil (edit)** icon on its card.
2. Under **Assign volunteers**, untick the volunteer's name to remove them, or change
   **Status** back to **Open**.
3. Click **Save Changes**.

## What you'll see

- **Recurring, one day:** that date frees up and shows **0 of 1 volunteers** again. The
  volunteer keeps every other occurrence in the series untouched.
- **One-time need:** the need returns to the **Open** list for someone else to claim.

!!! tip "Coverage requests come first"
    If there's a chance you can still go, use [**Request cover**](request-coverage.md)
    first. It asks the care community for backup without giving up your slot.

## Related

- [Request coverage on a need you've claimed](request-coverage.md)
- [Claim a need](claim-a-need.md)
- [Browse open needs](browse-needs.md)
