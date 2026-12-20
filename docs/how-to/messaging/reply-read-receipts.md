---
status: needs-review
primary: frontend
last_reviewed: 2026-12-19
---

<!-- @frontend verified 2026-11-24 against Align-FrontEnd #837 (pages/messages.tsx,
components/unread-badge.tsx, components/layout.tsx): conversations with unread messages
show a bold name and a count badge, the Messages nav item shows the total, and an open
thread shows a "New" divider above the first message you haven't read. Opening a thread
marks it read (Align-Core #551). There is still no read-receipt (seen-by) indicator. -->

<!-- @frontend verified live 2026-08-26 as WA_VOLUNTEER_USER against
     https://demo.wraparound.lucasalign.com/messages. Correcting the draft: there is no
     read-receipt indicator anywhere in the thread UI (no "Seen" label, no checkmark, no
     names) — confirmed both visually and by searching the frontend source for
     read-receipt/seen-at handling, which turned up nothing message-related. Read
     receipts are not built. Splitting this into a working "Reply" section and a
     not-built "Read receipts" section, matching this repo's convention for confirmed
     unbuilt features (see notifications.md). -->

# Reply to a thread

**Who this is for:** Volunteers, advocates, families, and program staff.
**When to use it:** When you're keeping a conversation going.
**Before you start:** You're in a [thread](start-thread.md), or someone has messaged you.

## Steps

1. Open **Messages** and select the thread from the list on the left. A conversation with
   messages you haven't read shows its name in bold with a red count badge.

    ![Messages list with a group and direct-message threads](img/messages-list-desktop.png)

2. Type in the **Send a message…** box at the bottom and press **Enter** (or click the
   send arrow). Your reply joins the conversation, newest at the bottom.

    ![Open thread with a typed reply sent](img/thread-open-desktop.png)

!!! tip "Unsent replies are kept"
    If you type a reply and switch to another conversation before sending, WrapAround keeps
    what you typed for that conversation on this device and browser, so it's there when you
    come back.

## What you'll see

The conversation in order, with the latest message at the bottom. If there were messages
you hadn't read, a red **New** line marks where they start.

Opening a conversation marks its messages as read, so its badge clears.

!!! tip "Spot unread messages anywhere"
    The **Messages** item in the main menu shows a badge with your total number of unread
    messages, so you can see new messages from any page.

!!! warning "Read receipts aren't available yet"
    WrapAround doesn't show who's read a message — there's no "Seen" indicator, checkmark,
    or list of names anywhere in a thread. If you need to confirm someone got your
    message, ask them directly or wait for a reply.

## Related

- [Start a thread](start-thread.md)
- [Leave a conversation](leave-a-conversation.md)
- [Notifications](notifications.md)
