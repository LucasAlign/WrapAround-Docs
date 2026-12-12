---
status: draft
primary: frontend
last_reviewed: 2026-12-12
---

<!-- @frontend verified 2026-12-12 against Align-FrontEnd components/family-photo-card.tsx
(button labels, file types, toasts), pages/family-intake.tsx (Family photo card, always
editable for the family), pages/family-details.tsx + components/layout.tsx (My Family at
/family/details for an active family; Home only while in intake; My Family folds into More on
phones). Backend: Align-Core #573 (v1.20.1) lets a family user mint a photo upload URL for
their own family only; any other family is 404. No WA_FAMILY_* credentials were available, so
the steps weren't walked live and there are no screenshots yet. -->
<!-- @backend: confirm #573 is deployed to every tenant before this page ships. Before it, a
family's upload failed with "Failed to upload photo" (403 on the upload-url step). -->

# Add a family photo

**Who this is for:** Families.
**When to use it:** To give your care team a picture of your family, or to change or remove
the one they see.
**Before you start:** You've signed in and signed your participation agreement. Have the photo
on the device you're using: a JPEG, PNG, WebP or HEIC image, up to 10 MB.

## Steps

1. Open your family's information page:
    - **While your family is still being reviewed**, it's your **Home** page.
    - **Once your family is active**, open **My Family** from the menu. On a phone, tap
      **More**, then **My Family**.
2. Find the **Family photo** card.
3. Click **Add a family photo** (or **Change family photo** if you already have one).
4. Choose the photo from your device.

## What you'll see

The photo appears in the card right away, and a **Family photo updated** message confirms it
was saved. You don't need to click **Save my information** for the photo.

To take the photo down, click **Remove** under it. You'll see **Family photo removed**.

!!! warning "If the photo won't upload"
    - **Can't use that image** means the file isn't a JPEG, PNG, WebP or HEIC image, is empty,
      or is larger than 10 MB. Pick a different photo.
    - **Failed to upload photo** means the upload didn't go through. Try again, and if it keeps
      failing, contact your coordinator.

## Related

- [Upload your photo](../account/upload-photo.md) (your own profile picture)
- [Roles & who sees what](../../concepts/roles-and-visibility.md)
