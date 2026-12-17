---
status: draft
primary: frontend
last_reviewed: 2026-12-17
---

<!-- @backend: confirm the audience. Align-Core#586 (GET/POST /users/me/password) applies
     to an admin-invited user whose native Cognito account is still in FORCE_CHANGE_PASSWORD
     and who signed in with Google; every other account gets 409 and never sees this screen. -->

<!-- @frontend: the label of the Google option on the hosted sign-in page isn't in the
     frontend repo (it's Cognito's hosted UI). Confirm it live and name it in step 1. -->

# Set your password after signing in with Google

**Who this is for:** Anyone who was invited to WrapAround by email and signed in with Google instead of the temporary password.
**When to use it:** The first time you sign in with Google and WrapAround shows **Set your password** before anything else.
**Before you start:** You were invited by email, and you're signing in with the Google account that uses the same email address.

## Steps

1. Choose **Sign in** and sign in with Google.
2. If you never set a permanent password, the **Set your password** screen opens in place of the app. It says "Before you continue, choose a password for your account. You can keep signing in with Google; this lets you sign in with your email too."
3. Type a password in **New password**. The checklist under it turns green as you meet each rule: **At least 8 characters**, **An uppercase letter**, **A lowercase letter**, **A number** and **A symbol**.
4. Type the same password in **Confirm new password**. If the two don't match, you see "Passwords don't match."
5. Click **Set password and continue**.

## What you'll see

WrapAround opens as usual. From now on you can sign in either with Google or with your email and the password you just set.

If you see "That password doesn't meet the requirements.", choose a different password and try again. If you see "Couldn't save your password. Please try again.", wait a moment and click **Set password and continue** again.

!!! note "You can't skip this step"
    Until you set a password, every page shows this screen. If you'd rather do it later, click **Sign out**; you'll see the screen again the next time you sign in with Google.

## Related

- [Accept your invite & sign in](accept-invite.md)
- [Reset your password from an email](reset-your-password-from-an-email.md)
