There are two ways to do something to many accounts, devices or groups in one go:

- a **BULK** task, which works on an OU, a group, a search or everyone
- **Run for each CSV row...**, which runs almost any task once for every row of a spreadsheet

## BULK tasks

Most tasks whose names start with *BULK:* have a **Target ... by** dropdown that says who or what to
act on, and a **Scope value** box for its value.

| Target | What to type | Example |
|---|---|---|
| An OU | The OU path | `/Students/Grade9` |
| An OU and its sub-OUs | The OU path | `/Staff` |
| A group | The group's address | `staff@example.com` |
| A search query | Google's search language | `orgUnitPath=/Students` |
| A CSV column | The file, a colon, the column name | `C:\Lists\leavers.csv:Email` |
| Everyone | Nothing | |

The exact choices differ a little from task to task. Some examples:

- [BULK: suspend users](Tasks-Users#bulk-suspend-users-by-ou--group--query--csv-destructive) - suspend a whole graduating class, and move it to another OU
- [BULK: set email signature](Tasks-Gmail#bulk-set-email-signature-for-many-users) - one signature for all staff
- [BULK: move devices to an OU](Tasks-Chromebooks#bulk-move-devices-to-an-ou) - move a cart of Chromebooks
- [BULK: add members to a group](Tasks-Groups#bulk-add-members-to-a-group-from-a-group--ou--csv---adds-only) - fill a group from an OU

## Run for each CSV row

![Matching a task's boxes to spreadsheet columns](images/bulk.png)

1. Save your list as a CSV file. The first row must hold the column names, for example `Email`,
   `First Name`, `Last Name`.
2. Open the task, for example [Create user](Tasks-Users#create-user), and fill in the boxes that are the same for
   everyone.
3. Click **Run for each CSV row...** and pick the file.
4. For each box choose the column that holds its value, or leave it on *(use the value in the
   form)*. GAMGUI matches columns with obvious names for you.
5. Type `2` in **Test run: only the first N rows** for a trial.
6. Click **Build command**. The preview shows one GAM command that runs the task for every row:

```
gam csv staff.csv maxrows 2 gam create user ~Email firstname "~First Name" lastname "~Last Name"
```

7. If the task has **Preview (dry run)**, click it to see what every row would do.
8. Click **Run** and check the result.
9. If it is right, do steps 3 to 8 again with the test box empty.

Boxes marked *(form value only)* are the same for every row: dropdowns, dates and license names that
GAMGUI translates. Changing a box in the main form afterwards rebuilds the command for a single run.

Results that would appear on the screen can go to one CSV file or one Google Sheet for all rows.

## Tasks that read a CSV by themselves

Some tasks, such as [BULK: create users from a CSV](Tasks-Users#bulk-create-users-from-a-csv), ask for the file directly. Their
descriptions say which columns the file needs.

## Working with CSV files

The *Bulk / Batch* section has tools that prepare files on this computer. They change nothing in
Google and always write a new file: [CSV: join two files on a column](Tasks-Bulk-Batch#csv-join-two-files-on-a-column),
[CSV: remove duplicate rows](Tasks-Bulk-Batch#csv-remove-duplicate-rows-by-a-column), [CSV: add each user's OU](Tasks-Bulk-Batch#csv-add-each-users-ou-by-an-email-column) and more.

## Doing it safely

1. Try the task on one test account.
2. Try the first two rows of the file.
3. Use the dry run if there is one.
4. Run it for everyone, and save the output with **Save output...**.
