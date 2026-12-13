---
status: needs-review
primary: frontend
last_reviewed: 2026-12-13
---

<!-- @frontend verified 2026-12-13 against Align-FrontEnd main (a44914f), pages/schedule.tsx
(DayRow, #611/#619): a plain volunteer's own claim in the Schedule day popup (and the agenda
list) shows "You're in" with a "Request cover" button (title "Ask the care community to cover
this day") and a "Give up" button. "Request cover" opens a "Request coverage?" confirmation
(confirm "Request coverage", cancel "Never mind"); success toast is "Coverage requested — your
care community was notified" and the row then reads "Coverage requested". The older
need-detail-dialog "Request coverage" control is now reached only by managers. -->

<!-- @backend: please confirm. POST /wraparound/coverage-requests emails the family's care
community and leaves the claim in place (Align-Core care handler, #215). -->

# Request coverage on a need you've claimed

**Who this is for:** Volunteer (on your own claim).
**When to use it:** You've claimed a need or a recurring slot but might not be able to
make it, and want to ask the care community for a replacement without giving up the
slot yet.
**Before you start:** You've already [claimed](claim-a-need.md) the need or that day.

## Steps

1. Go to **Schedule**.
2. Click the day you're signed up for. A popup opens with that day's needs. (In the agenda
   list, the same rows appear without a popup.)
3. Find your need. It shows **You're in**. Click **Request cover** below it.

    ![The Schedule agenda list with a need marked You're in, and the Request cover button outlined.](../../assets/screens/request-coverage/request-cover-button.png)

    ![The same agenda list on a phone, with Request cover outlined.](../../assets/screens/request-coverage/request-cover-button-mobile.png){ width="320" }

4. Read the **Request coverage?** message, then click **Request coverage**. (Click
   **Never mind** to back out.)

    ![The Request coverage? confirmation, explaining that the care community will be emailed and you stay signed up.](../../assets/screens/request-coverage/request-coverage-confirm.png)

    ![The Request coverage? confirmation on a phone.](../../assets/screens/request-coverage/request-coverage-confirm-mobile.png){ width="320" }

## What you'll see

A **Coverage requested — your care community was notified** message, and your row now
reads **Coverage requested**. The family's care community gets an email saying this need
needs another volunteer that day. **You stay signed up** until someone takes over. If no
one steps in, you still hold it.

For a recurring need, requesting coverage only affects the **day you opened**. Your
sign-up on every other day in the series doesn't change.

!!! tip "Not the same as giving it up"
    **Request cover** asks for backup while you keep the slot. If you can't do it at all,
    use **Give up** instead. That removes you from the day and reopens the slot for
    someone else. See [Withdraw a claim](withdraw-a-claim.md).

## Related

- [Withdraw a claim](withdraw-a-claim.md)
- [Claim a need](claim-a-need.md)
- [Request coverage on behalf of a volunteer](../advocate/request-coverage.md): the
  same request, made by an advocate or lead volunteer on someone else's claim.
