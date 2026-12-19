---
status: draft
primary: frontend
last_reviewed: 2026-12-19
---

# Undo a change from the audit log

**Who this is for:** Admins and Coordinators.
**When to use it:** Someone edited a record by mistake (a family, volunteer, need,
church, county, post or similar) or deleted a need, and you want to put it back the way
it was.
**Before you start:** Know roughly what changed and when, so you can find the entry.

## Steps

1. Open **Admin Management** from the top nav and choose the **Audit Log** tab.
2. Find the change. Use **Search by name, action, or details…**, the actions filter
   (**All actions**), or the **From** and **To** dates. Select **Load more** at the bottom
   to see older entries, or turn on **Load all**.
3. Look for the restore icon at the right end of the row. A circular arrow means the
   change can be restored. An amber shield means it can be restored but needs an extra
   confirmation. Rows without an icon can't be restored.
4. Select the row to expand it. Check **Details** to make sure it's the change you want to
   undo.
5. Under **Restore this change**, select **Restore**.

    ![An expanded USER UPDATED entry in the Audit Log, showing its Details and the Restore this change panel with the Restore button outlined.](../../assets/screens/undo-a-change-from-the-audit-log/restore-button.png)
6. If the change is a sensitive one, a **Restore this change?** dialog warns that
   restoring can re-grant access or bring back removed data. Select **Restore** to go
   ahead.

## What you'll see

A **Restored** message, and the log refreshes. The restore is recorded as a new audit
entry, so you can undo the restore the same way if you need to.

!!! warning "Restoring puts back the whole record"
    **Restore** returns the record to exactly how it was just before that change. If
    someone edited the same record afterwards, those later edits are replaced too. Check
    the newer entries for that record before you restore an older one.

If the restore doesn't go through, the message tells you why:

- **Already restored**: the change was already undone, or the record it belongs to no
  longer exists.
- **Not restorable**: WrapAround didn't keep a copy of the earlier version for this
  change.
- **Entry no longer exists**: the audit entry couldn't be found.

## Related

- [Oversight: needs, training & audit log](oversight.md)
- [Manage families & people](families-and-people.md)
- [Manage volunteers & advocates](volunteers-and-advocates.md)
