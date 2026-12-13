---
status: needs-review
primary: backend
last_reviewed: 2026-12-13
---

<!-- @frontend verified 2026-08-28: every feature named here (needs/claim, schedules,
messages, posts, training) checked against pages already live-verified elsewhere in
this repo — no changes needed, this page holds up. -->

<!-- @backend verified 2026-12-13 against Align-Core main (ce077d4): volunteers are assigned
to zero, one or many families through volunteer_families, with per-family lead-ness
(is_lead); advocates are scoped to families whose serving_church_id is their church;
Admins and Coordinators are the staff groups. There is no separate schedules table:
needs subsume schedules and recurring needs carry an RRULE (ADR 0001), and the Schedule
page shows those needs by date. Frontend nav label for posts is "Community Updates"
(components/layout.tsx). -->

# What is WrapAround?

WrapAround helps a foster or adoptive **family** and the people around them coordinate care in
one place. That circle of support — the family plus everyone helping them — is a
**WrapAround care circle**.

## The people in a care circle

- **The family** — the foster/adoptive parents and children being served. In WrapAround the
  family *is* the care circle; everything else is organized around it.
- **The advocate** — the case lead who coordinates support for a family on behalf of a
  church. One advocate looks after the families their church serves.
- **Volunteers** — people who help the families they're assigned to (one family or several)
  with real, practical tasks. On a given family, a volunteer can be the **lead volunteer**,
  who helps organize that family's care.
- **Program staff** — the non-profit team (admins and coordinators) who set families up and
  keep an eye across everyone.

## How care gets coordinated

- **Needs** — a family's specific requests for help, like a meal, a ride, or supplies.
  Volunteers **claim** the ones they can take. → [Claim a need](../how-to/needs/claim-a-need.md)
- **Schedule** — a calendar of a family's needs by date, including recurring ones such as a
  meal every Tuesday. → [View the calendar](../how-to/schedules/view-calendar.md)
- **Messages** — private conversations among the people in a care circle.
- **Community Updates** — posts shared with the circle, such as news, prayer requests, and
  celebrations. → [Read and comment on posts](../how-to/posts/read-and-comment.md)
- **Training** — modules that prepare volunteers and advocates to serve well.

## A care circle is private

What you can see depends on your role. A volunteer sees only the families they're assigned
to, an advocate sees the families their church serves, and program staff see everyone. See [Roles & who sees what](roles-and-visibility.md) for the
details.
