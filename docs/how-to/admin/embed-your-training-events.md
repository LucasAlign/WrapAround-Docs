---
status: draft
primary: frontend
last_reviewed: 2026-12-18
---

<!-- @backend: the frontend shows the Settings tab (and this card) to Admins only, by product
     decision; the tenant-settings API also accepts writes from Coordinators. Confirm the page
     should say Admins only. -->

# Show your training events on your website

**Who this is for:** Admins
**When to use it:** You want your organization's own website to show WrapAround's public
training events list, so visitors can find a training date and RSVP without leaving your site.
**Before you start:** Know your website's address (for example, `https://www.example.org`).
Whoever builds your website adds the events page to it as an iframe; this page covers the
WrapAround side.

## Steps

1. In the navigation bar, open **Admin Management**, then select the **Settings** tab.

    ![The Admin Management page with the Settings tab outlined.](../../assets/screens/embed-your-training-events/step-1-settings-tab.png)

2. Find the **Embedding** card, **Sites allowed to embed your training events**.
3. In **Site address**, type your website's address, then select **Add**. You can type just
   `www.example.org`; WrapAround adds `https://` for you.

    ![The Embedding card listing one allowed site, with the Site address box outlined.](../../assets/screens/embed-your-training-events/step-2-embedding-card.png)

4. Repeat for any other site that should show your events. You can allow up to 10 sites.
5. Select **Save**. An **Embedding sites saved** message confirms it.
6. Give your website builder the address after **Embed this address:** on the card. It ends in
   `/embed/events`.

## What you'll see

Each allowed site appears in the list on the card. Only those sites can show your training
events pages in an iframe; any other site is blocked. Until you add a site, the card says
"No sites allowed yet, so the pages can't be embedded anywhere."

To stop a site from showing your events, select the **X** beside it (**Remove** that site),
then **Save**. **Discard** throws away changes you haven't saved yet.

!!! tip "Which addresses are accepted"
    Use a full site address like `https://www.example.org`, with no page path after it. Sites
    must use `https://`. To allow every subdomain of a site, start it with `*.`, as in
    `https://*.example.org`; that's the only wildcard allowed. If an address isn't accepted,
    the card tells you under the box.

## Related

- [Create a training event](create-a-training-event.md)
- [RSVP to a training event](../training/rsvp-to-a-training-event.md)
