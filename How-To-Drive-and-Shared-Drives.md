![Drive tasks in GAMGUI](images/drive.png)

Most Drive tasks ask for the **owner** of the file and the file's **ID**. The ID is the long code in
the file's web address, between `/d/` and the next slash. If you do not know the owner, use
[Who owns this file? (by ID)](Tasks-Drive#who-owns-this-file-by-id---csvsheet).

## Give one person's files to another

- [Transfer My Drive to another user](Tasks-Drive#transfer-my-drive-to-another-user) moves everything and can put it in a folder with a name
  you choose.
- [Move a user's Drive INTO a NEW Shared Drive](Tasks-Shared-Drives#move-a-users-drive-into-a-new-shared-drive-workflow) puts it in a Shared Drive instead,
  where it belongs to the organization. It first saves a record of who had access to every file.
- [Transfer ownership of a file/folder](Tasks-Drive#transfer-ownership-of-a-filefolder) is for one item.

Do this before you delete the account.

## Take over a shared folder

A folder that many people add to all year can belong to one account at the end.

1. Open [Claim ownership of a file/folder](Tasks-Drive#claim-ownership-of-a-filefolder).
2. **User who will own it:** for example a role account such as `curriculum@example.com`.
3. **File or FOLDER ID:** the ID of the top folder. Everything inside it is included.
4. **What the previous owners keep:** *Edit access* lets them go on working.
5. If some owners are in another of your domains, enter it under **Also items owned by these other
   domains**.
6. Click **Preview (dry run)**, read the list, then click **Run**.

## Get back deleted files

[Restore (untrash) a file](Tasks-Drive#restore-untrash-a-file) brings one file back, and
[Restore (untrash) files matching a query](Tasks-Drive#restore-untrash-files-matching-a-query) brings back many, while they are still in the
trash (about 30 days).

## Download an older version of a file

1. Run [List a file's revisions](Tasks-Drive#list-a-files-revisions-csvsheet) and note the ID next to the date you want.
2. Open [Download a file](Tasks-Drive#download-a-file), enter the same owner and file ID, and put the revision ID in
   **Which version**.
3. Click **Run**.

This works for Google Docs, Google Sheets and ordinary files such as PDF and Word. It needs GAMGUI 3.16
and GAM 7.57.01 or newer; older versions of GAM save the current version instead, and GAMGUI warns
you. Google does not offer older versions of Slides and Drawings this way: open the file, choose
**File > Version history** and make a copy of the version.

## Upload a file

[Upload a file from this PC](Tasks-Drive#upload-a-file-from-this-pc) puts a file in anyone's Drive and can convert Word, Excel and
PowerPoint files to Google's formats. [Replace a file's contents](Tasks-Drive#replace-a-files-contents-from-a-file-on-this-pc) updates a file and keeps its
link and sharing.

## Find and stop sharing outside your organization

1. **Find it.** For Shared Drives run [Find outside sharing on Shared Drives](Tasks-Drive#find-outside-sharing-on-shared-drives---csv-report). For people's
   own files run [Find sharing (Shared Drives or users' My Drive)](Tasks-Drive#find-sharing-shared-drives-or-users-my-drive---csv-report). Enter *all* of your own
   domains, or your own people are reported as outsiders. Both only read.
2. **Decide.** Open the CSV and delete the rows for sharing you want to *keep*. Save it.
3. **Remove the rest.** Run [Remove outside sharing listed in a report](Tasks-Drive#remove-outside-sharing-listed-in-a-report-destructive), pick the CSV and
   type `REMOVE`.

An undo file is saved first. [Put back sharing from an undo file](Tasks-Drive#put-back-sharing-from-an-undo-file) reverses it.

If the scan also makes a *NotScanned* file, those Shared Drives have no manager in your domains. Add
one and scan again.

## Work with Shared Drives

- [Create Shared Drive](Tasks-Shared-Drives#create-shared-drive), [Rename Shared Drive](Tasks-Shared-Drives#rename-shared-drive) and
  [Delete Shared Drive](Tasks-Shared-Drives#delete-shared-drive-destructive)
- [Add member to Shared Drive](Tasks-Shared-Drives#add-member-to-shared-drive) and
  [Change member role on Shared Drive](Tasks-Shared-Drives#change-member-role-on-shared-drive)
- [Copy one Shared Drive's members to another](Tasks-Shared-Drives#copy-one-shared-drives-members-to-another), for a new drive with the same people
- [Shared Drives with no members or no organizers](Tasks-Shared-Drives#shared-drives-with-no-members-or-no-organizers-csvsheet), to find drives nobody manages
- [Shared Drive reports: file counts, storage, last change, file lists](Tasks-Shared-Drives#shared-drive-reports-file-counts-storage-last-change-file-lists-csv)

## Free up storage

- [Duplicate files in My Drive](Tasks-Drive#duplicate-files-in-my-drive---find-trash-put-back-workflow) finds copies, and can trash them and put them back.
- [How big is a folder?](Tasks-Drive#how-big-is-a-folder-disk-usage---csvsheet) shows where the space goes.
- [Delete old file revisions](Tasks-Drive#delete-old-file-revisions-destructive) removes old versions of large files.
- [Empty EVERYONE's Drive trash](Tasks-Drive#empty-everyones-drive-trash-reclaim-storage-destructive) frees what is in the trash. That cannot be undone.
