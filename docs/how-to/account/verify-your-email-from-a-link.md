---
status: draft
primary: frontend
last_reviewed: 2026-12-08
---

<!-- @frontend verified 2026-12-08 against Align-FrontEnd pages/verify-email.tsx and
components/email-link-shell.tsx (#838/#843). Email copy verified against Align-Core
utils/email.ts sendVerificationCodeEmail (subject "Your WrapAround verification code",
fallback button "Verify your email", VERIFICATION_LINK_EXPIRY = 24 hours). Only the
sign-up path is documented: the frontend has no email-change control on Profile, so the
?type=attribute "Verify your new email" path isn't reachable from the UI yet. -->

# Verify your email from a link

**Who this is for:** Anyone who signed up for a WrapAround account themselves.
**When to use it:** You signed up, got an email with a verification code, and can't (or
would rather not) type the code on the **Confirm your account** screen.
**Before you start:** You've started [signing up](volunteer-self-signup.md) and have the
email **Your WrapAround verification code**.

## Steps

1. Open the email **Your WrapAround verification code**.
2. Under "If you're unable to enter the code, use this link instead", select the
   **Verify your email** button. The link expires in **24 hours**.
3. On the **Verify your email** page, check that the address after **Confirm the email
   address for your account:** is yours.
4. Select **Verify my email**.

    ![The Verify your email page for a sample address, with the Verify my email button outlined.](../../assets/screens/verify-your-email-from-a-link/verify-email-page.png)

    ![The Verify your email page on a phone, with Verify my email outlined.](../../assets/screens/verify-your-email-from-a-link/verify-email-page-mobile.png){ width="320" }

## What you'll see

An **Email verified** page says "Your email is verified. You can close any other sign-up
tabs." Select **Sign in** to continue setting up your account.

If you'd already verified, it says "Your email is already verified — sign in to
continue." Select **Sign in**.

## If something goes wrong

- **This link has expired.** Select **Resend verification email**. A new email with a
  fresh code and link arrives. Use the newest one.
- **This link is no longer valid. It may have already been used.** Try signing in. If
  that doesn't work, select **Resend verification email**.
- **This link is incomplete.** Part of the link was cut off. Enter your **Email** and the
  **Verification code** from the email, then select **Continue**. You can also select
  **Resend verification email** from here.
- **Too many attempts, try again later.** Wait a while before you try again.

!!! tip "Didn't get a new email?"
    After you resend, the page says "We've sent an email with a new link and code." If it
    doesn't arrive, check your spam folder and make sure you entered the right email
    address.

## Related

- [Sign up as a volunteer](volunteer-self-signup.md)
- [Troubleshooting: I can't sign in](../../reference/troubleshooting.md#i-cant-sign-in)
