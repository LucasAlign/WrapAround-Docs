---
status: draft
primary: frontend
last_reviewed: 2026-12-13
---

<!-- @frontend verified 2026-12-13 against Align-FrontEnd main (a44914f):
components/family-switcher.tsx (#237, #474) renders a "Select Family" dropdown only when the
caller has two or more families in scope (canSwitch). It sits in a card above the calendar
on Home/Dashboard, Schedule, Needs and Community Updates, and as a strip at the top of other
family-scoped pages; it is hidden on Families, Volunteers, Messages, Notifications,
Training, Profile and My Church. hooks/use-user.tsx promotes a volunteer to lead_volunteer
(menu + care-item controls) only while a family they lead is active. Changing it shows the toast "Now working with {family}".
The choice is kept in sessionStorage (contexts/app-context.tsx, kf_active_family_id), so it
lasts until the browser tab is closed; otherwise the first family alphabetically is used. -->

<!-- @backend: please confirm. GET /people/families returns, for a volunteer, exactly the
families they serve through volunteer_families, and for an advocate the families their
church serves (frontend hooks/use-family-scope.ts relies on this). Lead-ness is per family
(volunteer_families.is_lead), so the selected family decides whether a volunteer gets lead
controls. -->

# Switch between families

**Who this is for:** Volunteers who serve more than one family, and advocates.
**When to use it:** To see the needs, schedule, and updates for a different family you
help.
**Before you start:** You're assigned to two or more families. If you serve only one, you
won't see the family picker, because there's nothing to switch.

## Steps

1. Open your home page (**Home** or **Dashboard**), **Schedule**, the needs page (**Needs**
   or **Ways to Help**), or **Community Updates**.
2. At the top of the page, find **Select Family**.
3. Choose the family you want from the list.

    ![The Schedule page with the Select Family picker outlined at the top.](../../assets/screens/switch-families/select-family.png)

    ![The Schedule page on a phone, with the Select Family picker outlined.](../../assets/screens/switch-families/select-family-mobile.png){ width="320" }

## What you'll see

A **Now working with** message names the family you picked. The page reloads with that
family's needs, schedule, and updates. The other pages that show one family at a time
switch too, so you don't have to pick again on each page.

WrapAround remembers your pick until you close the browser tab. Next time, it starts with
the first family in alphabetical order.

!!! note "Lead on one family, support on another"
    You can be the lead volunteer for one family and a support volunteer for another.
    What you can do follows the family you picked. Lead tools, such as editing a need,
    only appear while a family you lead is selected, and your menu can change to match.

## Related

- [Browse open needs](../needs/browse-needs.md)
- [View the calendar](../schedules/view-calendar.md)
- [Roles & who sees what](../../concepts/roles-and-visibility.md)
