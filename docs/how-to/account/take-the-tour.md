---
status: draft
primary: frontend
last_reviewed: 2026-12-09
---

<!-- docs-agent 2026-12-09: written from Align-FrontEnd components/product-tour/
(product-tour.tsx, tour-steps.ts, tour-storage.ts), components/take-tour-button.tsx and
components/layout.tsx. The first-run prompt is offered once per role per device (stored in
the browser), on the role's home page (/dashboard, or /family for a family). Steps point at
the nav items and dashboard panels the role actually has; steps whose target isn't on screen
are skipped. -->

# Take the tour

**Who this is for:** Everyone who signs in to WrapAround.
**When to use it:** You're new to WrapAround, or you want a quick reminder of where things
are.
**Before you start:** Sign in.

## Steps

1. The first time you open your home page on a device, a **Welcome to WrapAround** card asks
   "Want a quick tour of your dashboard? It takes about a minute." Click **Take the tour**.
   (Click **No thanks** to skip it — you can start it again any time.)

    ![The volunteer dashboard with the Welcome to WrapAround card in the bottom-right corner and its Take the tour button highlighted.](../../assets/screens/take-the-tour/welcome-prompt.png)

    ![The Welcome to WrapAround card on a phone, with the Take the tour button highlighted.](../../assets/screens/take-the-tour/welcome-prompt-mobile.png)

2. To start the tour again later:
    - **On a computer with a side menu** (advocates, volunteers and families), click
      **Take a tour** near the bottom of the menu.
    - **Admins and Coordinators**, click **Tour** in the top bar.
    - **On a phone**, tap the sparkle icon in the top bar.

    ![The side menu with Take a tour highlighted near the bottom.](../../assets/screens/take-the-tour/take-a-tour-button.png)

    ![The top bar on a phone with the sparkle tour icon highlighted.](../../assets/screens/take-the-tour/take-a-tour-button-mobile.png)

3. Each step highlights one part of the screen and explains it in a sentence. Click
   **Next** to move on, **Back** to go back, or **Skip tour** to stop. The card shows how far
   along you are (for example **Step 2 of 7**).

    ![A tour step highlighting Families in the side menu, with a one-line explanation, Back and Next buttons, Step 2 of 7 and Skip tour.](../../assets/screens/take-the-tour/tour-step.png)

    ![A tour step on a phone highlighting Schedule in the bottom bar, with Back, Next and Skip tour.](../../assets/screens/take-the-tour/tour-step-mobile.png)

4. On the last step, click **Done**.

## What you'll see

The tour only covers the menus and panels your role has, so it's different for a volunteer
than for an advocate or Admin. After you finish or skip it, WrapAround won't offer it again
on that device — open it from the tour button whenever you want it back.

## Related

- [Add WrapAround to your home screen](add-to-home-screen.md)
- [Accept your invite & sign in](accept-invite.md)
