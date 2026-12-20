---
status: draft
primary: frontend
last_reviewed: 2026-12-19
---

<!-- @frontend verified 2026-12-19 against Align-FrontEnd pages/messages.tsx: the open
thread's header has a "Leave conversation" icon button (LogOut icon). Selecting it shows
"Leave chat?" with a "Leave" button, or "Delete thread?" with a "Delete" button when you're
the only participant left (the prompt text is hidden on narrow screens; the button still
shows). Success toast: "You have left the conversation."; failure toast: "Couldn't leave
conversation". -->

<!-- @backend verified 2026-12-19 against Align-Core handlers/messaging/index.ts: DELETE
/messaging/thread-participants/{id} and DELETE /messaging/threads/{id} both require isAdmin
(Admins or Coordinators). The frontend shows the Leave button to every role, so for
advocates, volunteers and families the request is refused and the failure toast appears.
Flagged for a human; confirm whether non-staff should be able to leave. -->

# Leave a conversation

**Who this is for:** Central Admins and Coordinators.
**When to use it:** When a conversation no longer needs you in it, or you want to remove a
conversation you're the last person in.
**Before you start:** You're signed in and the conversation is in your **Messages** list.

## Steps

1. Open **Messages** and select the conversation.
2. In the conversation's header, select the **Leave conversation** button (the exit icon
   at the top right).

    ![An open group conversation in Messages, with the Leave conversation button at the top right outlined.](../../assets/screens/leave-a-conversation/leave-button.png)

3. Confirm:
    - **Leave** (with the prompt **Leave chat?**) removes you from the conversation. The
      others in it keep the conversation and its messages.
    - **Delete** (with the prompt **Delete thread?**) appears instead when you're the only
      person left in the conversation. It deletes the conversation and all of its messages.

    To change your mind, select the **X** next to the button.

    ![The conversation header showing the Leave chat? prompt with the Leave button outlined.](../../assets/screens/leave-a-conversation/leave-confirm.png)

## What you'll see

A **You have left the conversation.** message, and the conversation closes. Because staff
can see every conversation, a conversation you left stays in your **Messages** list, but
opening it shows **You are not a member of this chat** and you can't read or send messages
in it. A deleted conversation is gone from everyone's list.

!!! warning "Volunteers, advocates and families can't leave yet"
    The **Leave conversation** button also shows for volunteers, advocates and families,
    but WrapAround doesn't let them leave yet: they see **Couldn't leave conversation**
    and stay in the conversation. If you need to be removed from one, ask your coordinator.

!!! note "Deleting can't be undone"
    Deleting a conversation removes it and its messages for good, including the history
    of people who left it earlier.

## Related

- [Start a thread](start-thread.md)
- [Replies & read receipts](reply-read-receipts.md)
