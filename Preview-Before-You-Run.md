Many tasks have a **Preview (dry run)** button next to **Run**. It asks GAM what a real run *would*
add, remove, move or delete. Nothing is changed.

## How to use it

1. Fill in the task as usual.
2. Click **Preview (dry run)**.
3. Read the output. Each line that would change something contains the word *Preview* or says what
   would happen.
4. If the list is right, click **Run**.

A line in square brackets at the end explains the result. *Nothing matched* is not an error.

> [!NOTE]
> A dry run lists what GAM *plans* to do. It does not ask Google whether each change would be
> accepted, so the real run can still refuse one of them.

## Which tasks have it

- Group members: add, remove, change role, synchronize and the bulk versions
- Licenses: add, remove, swap and synchronize
- Drive: transferring and claiming ownership, collecting orphaned files, deleting old revisions
- Gmail messages: trash, restore, mark as spam, label, forward, export, archive and delete
- Calendar events: removing an event and replacing an attendee
- Chromebooks: powerwash and wipe users, where it shows how many devices would be affected

In the [Task reference](Task-Reference), these tasks say *Has Preview (dry run)*. On other tasks the
button is gray.

## With a CSV file

Dry runs also work with **Run for each CSV row...**. Build the command, click **Preview (dry run)**
to see what every row would do, then click **Run**.

## Tasks without a dry run

Look first with a task that only reads. Before you delete messages, run
[Search mailboxes (preview)](Tasks-Email-Cleanup#search-mailboxes-preview) with the same words. Before you change a group, run
[List members](Tasks-Groups#list-members). Then try the change on one test account.
