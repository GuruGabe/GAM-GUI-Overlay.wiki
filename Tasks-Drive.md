Find, share, move, restore and hand over files, and find sharing outside the organization.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Look up a file**

- [File info](#file-info)
- [File details (full, with its folder path)](#file-details-full-with-its-folder-path)
- [Where does a file live? (its folder path) - CSV/Sheet](#where-does-a-file-live-its-folder-path---csvsheet)
- [Show a file's folder tree - CSV/Sheet](#show-a-files-folder-tree---csvsheet)
- [Who owns this file? (by ID) - CSV/Sheet](#who-owns-this-file-by-id---csvsheet)
- [Who owns this file? (by name) - CSV/Sheet](#who-owns-this-file-by-name---csvsheet)
- [Is this a shortcut? (check)](#is-this-a-shortcut-check)
- [List a file's revisions (CSV/Sheet)](#list-a-files-revisions-csvsheet)
- [List comments on a file - CSV/Sheet](#list-comments-on-a-file---csvsheet)

**Look at a user's Drive**

- [List a user's files](#list-a-users-files)
- [Count a user's files](#count-a-users-files)
- [Files created per day, by type (CSV)](#files-created-per-day-by-type-csv)
- [Who appears on the most files - users and groups (CSV)](#who-appears-on-the-most-files---users-and-groups-csv)
- [Show a user's folder tree (CSV/Sheet)](#show-a-users-folder-tree-csvsheet)
- [How big is a folder? (disk usage) - CSV/Sheet](#how-big-is-a-folder-disk-usage---csvsheet)
- [Show a user's Drive settings - CSV/Sheet](#show-a-users-drive-settings---csvsheet)
- [Which of a user's Docs, Sheets and Slides have comments? (counts) - CSV/Sheet](#which-of-a-users-docs-sheets-and-slides-have-comments-counts---csvsheet)
- [What has a user been doing in Drive? (activity log) - CSV/Sheet](#what-has-a-user-been-doing-in-drive-activity-log---csvsheet)
- [Find empty folders in a user's Drive - CSV/Sheet](#find-empty-folders-in-a-users-drive---csvsheet)
- [Find dormant Drives (last-modified per user) - CSV/Sheet](#find-dormant-drives-last-modified-per-user---csvsheet)
- [Files in a user's 'Shared with me' - owner and path (CSV/Sheet)](#files-in-a-users-shared-with-me---owner-and-path-csvsheet)

**Sharing**

- [List a file's sharing (ACLs)](#list-a-files-sharing-acls)
- [Share a file/folder](#share-a-filefolder)
- [Unshare a file/folder (DESTRUCTIVE)](#unshare-a-filefolder-destructive)
- [Bulk SHARE files matching a query (add a person)](#bulk-share-files-matching-a-query-add-a-person)
- [Bulk UNSHARE files matching a query (remove a person) (DESTRUCTIVE)](#bulk-unshare-files-matching-a-query-remove-a-person-destructive)
- [Sharing counts per user (sharing / DLP audit) - CSV/Sheet](#sharing-counts-per-user-sharing--dlp-audit---csvsheet)

**Outside sharing &amp; bad files**

- [Find outside sharing on Shared Drives - CSV report](#find-outside-sharing-on-shared-drives---csv-report)
- [Find sharing (Shared Drives or users' My Drive) - CSV report](#find-sharing-shared-drives-or-users-my-drive---csv-report)
- [Files that are shared - one row per file (CSV/Sheet)](#files-that-are-shared---one-row-per-file-csvsheet)
- [Files that are NOT shared with anyone (CSV/Sheet)](#files-that-are-not-shared-with-anyone-csvsheet)
- [Sharing with folder paths - one row per permission (CSV/Sheet)](#sharing-with-folder-paths---one-row-per-permission-csvsheet)
- [Who has access to each file - one row per file (CSV)](#who-has-access-to-each-file---one-row-per-file-csv)
- [Sharing counts per user - inside vs outside your domains (CSV/Sheet)](#sharing-counts-per-user---inside-vs-outside-your-domains-csvsheet)
- [Remove outside sharing listed in a report (DESTRUCTIVE)](#remove-outside-sharing-listed-in-a-report-destructive)
- [Put back sharing from an undo file](#put-back-sharing-from-an-undo-file)
- [Remove access to an OUTSIDE file (not owned by us) - by name or ID](#remove-access-to-an-outside-file-not-owned-by-us---by-name-or-id)
- [PERMANENTLY delete a file from EVERYONE's Drive (by name or ID)](#permanently-delete-a-file-from-everyones-drive-by-name-or-id)

**Ownership &amp; transfers**

- [Transfer ownership of a file/folder](#transfer-ownership-of-a-filefolder)
- [Claim ownership of a file/folder](#claim-ownership-of-a-filefolder)
- [Transfer ownership of files matching a query (to another user)](#transfer-ownership-of-files-matching-a-query-to-another-user)
- [Transfer My Drive to another user](#transfer-my-drive-to-another-user)
- [Transfer a user's ENTIRE Drive to another user (offboarding)](#transfer-a-users-entire-drive-to-another-user-offboarding)
- [Collect orphaned files](#collect-orphaned-files)
- [Collect orphaned files into a folder](#collect-orphaned-files-into-a-folder)

**Upload, create, copy &amp; move**

- [Upload a file from this PC](#upload-a-file-from-this-pc)
- [Download a file](#download-a-file)
- [Create a folder path (nested folders)](#create-a-folder-path-nested-folders)
- [Create a shortcut to a file or folder](#create-a-shortcut-to-a-file-or-folder)
- [Copy a file/folder](#copy-a-filefolder)
- [Move a file/folder](#move-a-filefolder)
- [Rename a file or folder](#rename-a-file-or-folder)
- [Replace a file's contents from a file on this PC](#replace-a-files-contents-from-a-file-on-this-pc)

**Trash, restore &amp; delete**

- [Duplicate files in My Drive - find, trash, put back (workflow)](#duplicate-files-in-my-drive---find-trash-put-back-workflow)
- [Delete a file/folder (DESTRUCTIVE)](#delete-a-filefolder-destructive)
- [Trash files matching a query (from a user's Drive) (DESTRUCTIVE)](#trash-files-matching-a-query-from-a-users-drive-destructive)
- [Restore (untrash) a file](#restore-untrash-a-file)
- [Restore (untrash) files matching a query](#restore-untrash-files-matching-a-query)
- [Permanently purge a trashed file (DESTRUCTIVE)](#permanently-purge-a-trashed-file-destructive)
- [Empty a user's Drive trash (DESTRUCTIVE)](#empty-a-users-drive-trash-destructive)
- [Empty a user's Drive trash](#empty-a-users-drive-trash)
- [Empty EVERYONE's Drive trash (reclaim storage) (DESTRUCTIVE)](#empty-everyones-drive-trash-reclaim-storage-destructive)
- [Delete old file revisions (DESTRUCTIVE)](#delete-old-file-revisions-destructive)
- [Delete empty folders in a user's Drive (cleanup) (DESTRUCTIVE)](#delete-empty-folders-in-a-users-drive-cleanup-destructive)

**Drive labels**

- [List Drive labels (classification labels) - CSV/Sheet](#list-drive-labels-classification-labels---csvsheet)
- [Drive label info](#drive-label-info)
- [Apply or remove a Drive label on a file](#apply-or-remove-a-drive-label-on-a-file)
- [List who can use a Drive label - CSV/Sheet](#list-who-can-use-a-drive-label---csvsheet)
- [Let a user or group use a Drive label](#let-a-user-or-group-use-a-drive-label)
- [Remove a user or group from a Drive label (DESTRUCTIVE)](#remove-a-user-or-group-from-a-drive-label-destructive)

---

## Look up a file

### File info

Shows details for one Drive file or folder by ID.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File/folder ID | Yes |  |

```
gam user <File owner> info drivefile <File/folder ID>
```

### File details (full, with its folder path)

Shows everything about one file - owner, size, dates, sharing, labels - plus the folder path it lives in and, for a Shared Drive file, the Shared Drive's name. The user must be able to see the file (for a Shared Drive file: a member of that drive).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User with access | Yes | *Pick...* lists them. |
| File ID | Yes |  |

```
gam user <User with access> show fileinfo <File ID> filepath showdrivename
```

### Where does a file live? (its folder path) - CSV/Sheet

Shows the full folder path to a file inside a user's Drive - useful when a user says 'I can't find my file' or you need to know where a shared file actually sits.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| File owner (whose Drive to look in) | Yes | *Pick...* lists them. |
| File ID (from the file's URL) | Yes |  |

```
gam user <File owner> print filepath <File ID> [todrive]
```

### Show a file's folder tree - CSV/Sheet

Prints every folder above a file, up to My Drive or the Shared Drive - handy for 'where is this file?'.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User with access | Yes | *Pick...* lists them. |
| File ID | Yes |  |

```
gam user <User with access> print fileparenttree <File ID> [todrive]
```

### Who owns this file? (by ID) - CSV/Sheet

Looks up who owns a file when you have its ID (from the URL). Works district-wide without knowing whose Drive it is in - handy for the malicious-file and lost-file investigations. To search by NAME instead, use the next task.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| File ID (from the file's URL) | Yes |  |

```
gam print ownership <File ID> [todrive]
```

### Who owns this file? (by name) - CSV/Sheet

Looks up who owns a file (or files) matching a name, district-wide. Every file with that exact name is listed with its owner and ID - so you can then act on the right one by ID.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Exact file name | Yes |  |

```
gam print ownership drivefilename <Exact file name> [todrive]
```

### Is this a shortcut? (check)

Reports whether a Drive item is a shortcut and, if so, what it points to.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File ID | Yes |  |

```
gam user <File owner> check drivefileshortcut <File ID>
```

### List a file's revisions (CSV/Sheet)

Prints the version history of one file.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File ID | Yes |  |

```
gam user <File owner> print filerevisions <File ID> [todrive]
```

### List comments on a file - CSV/Sheet

Prints the comments left on one file (who said what and when) - useful for investigations or for reviewing feedback on a shared document.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| File owner (whose Drive to look in) | Yes | *Pick...* lists them. |
| File ID (from the file's URL) | Yes |  |
| Include deleted comments (optional) |  | Choose: No; Yes. Starts as: No. |

```
gam user <File owner> print filecomments <File ID> [<Include deleted comments>] [todrive]
```

## Look at a user's Drive

### List a user's files

Prints the files a user owns. Warning: can be large; a query like mimeType contains 'video/' narrows it.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Drive query (optional) e.g. mimeType contains 'video/' |  |  |

```
gam user <User email> print filelist fields id,name,mimetype [query <Drive query>]
```

### Count a user's files

Reports how many files a user owns, grouped by type.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print filecounts [todrive]
```

### Files created per day, by type (CSV)

For the users you pick: how many files they created each day, by type (Docs, Sheets, PDFs...), newest day first. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Who appears on the most files - users and groups (CSV)

Across the files the users you pick own: every user and group that has access, with how many files as Owner / Editor / Commenter / Viewer - who can see the most. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Show a user's folder tree (CSV/Sheet)

Prints a user's Drive folder hierarchy.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print filetree [todrive]
```

### How big is a folder? (disk usage) - CSV/Sheet

Reports the total size of a folder and everything inside it, in a user's Drive - useful for finding what is eating a user's storage. Enter the folder's ID (from its URL).

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Folder owner (whose Drive to look in) | Yes | *Pick...* lists them. |
| Folder ID (from the folder's URL) | Yes |  |

```
gam user <Folder owner> print diskusage <Folder ID> [todrive]
```

### Show a user's Drive settings - CSV/Sheet

Prints a user's Drive settings (storage quota and usage, upload limits, folder-color defaults, and more) - useful when troubleshooting sync or storage complaints.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print drivesettings [todrive]
```

### Which of a user's Docs, Sheets and Slides have comments? (counts) - CSV/Sheet

Lists only the Google Docs, Sheets and Slides a user owns that have comments, with how many comments and replies each has - a quick way to find where discussions are happening before opening each file.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print filecomments my_commentable_items positivecountsonly [todrive]
```

### What has a user been doing in Drive? (activity log) - CSV/Sheet

Prints a user's recent Drive activity - files created, edited, shared, moved, renamed, trashed, and by whom. Useful for investigations or for reconstructing what happened to a file. Narrow it in the advanced box, e.g. start 2026-09-01 \| drivefilename Report.docx.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print driveactivity [todrive]
```

### Find empty folders in a user's Drive - CSV/Sheet

Lists folders in a user's Drive that contain no files - handy for tidying up or reclaiming a messy Drive before an account is archived.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print emptydrivefolders [todrive]
```

### Find dormant Drives (last-modified per user) - CSV/Sheet

Prints the date each user's Drive was last modified - useful for finding abandoned or dormant Drives before archiving or reclaiming licenses. Runs across all users, so it can take a while.

Only reads - Results to screen, Google Sheet or CSV.

```
gam all users print drivelastmodification [todrive]
```

### Files in a user's 'Shared with me' - owner and path (CSV/Sheet)

For the users you pick: every file and folder in their 'Shared with me' - name, type, the owner (owners.0.emailAddress - the Owner column is just the user listed) and the folder path. Read-only.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |

```
gam <the target you chose> print filelist choose sharedwithme fields id,name,mimetype,owners.emailaddress filepath [todrive]
```

## Sharing

### List a file's sharing (ACLs)

Shows everyone who has access to one file or folder.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File/folder ID | Yes |  |

```
gam user <File owner> show drivefileacls <File/folder ID>
```

### Share a file/folder

Adds a permission on one file or folder (find the ID in the URL or a filelist export).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File/folder ID (from the file's URL) | Yes |  |
| Share with | Yes | *Pick...* lists them. |
| Role | Yes | Choose: Viewer; Commenter; Editor. |

```
gam user <File owner> add drivefileacl <File/folder ID> user <Share with> role <Role>
```

### Unshare a file/folder (DESTRUCTIVE)

Removes one person's permission on a file or folder. Undo: share it again (Share a file/folder).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File/folder ID | Yes |  |
| Person to remove (email) | Yes | *Pick...* lists them. |

```
gam user <File owner> delete drivefileacl <File/folder ID> <Person to remove>
```

### Bulk SHARE files matching a query (add a person)

Grants one person access to EVERY file in a user's Drive that matches a query - e.g. give a co-teacher reader access to all files in a project folder. Test the query with 'Find files (query)' first.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner (whose Drive) | Yes | *Pick...* lists them. |
| Drive query e.g. 'FOLDER\_ID' in parents | Yes |  |
| Person to give access | Yes | *Pick...* lists them. |
| Access level | Yes | Choose: Viewer (read); Commenter; Editor (write). |

```
gam user <File owner> add drivefileacl query <Drive query> user <Person to give access> role <Access level>
```

### Bulk UNSHARE files matching a query (remove a person) (DESTRUCTIVE)

Removes one person's access from EVERY file in a user's Drive that matches a query - e.g. pull a departing collaborator off all of a project's files. Undo: Bulk SHARE files matching a query, with the same query.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner (whose Drive) | Yes | *Pick...* lists them. |
| Drive query e.g. 'FOLDER\_ID' in parents | Yes |  |
| Person whose access to remove | Yes | *Pick...* lists them. |

```
gam user <File owner> delete drivefileacl query <Drive query> <Person whose access to remove>
```

### Sharing counts per user (sharing / DLP audit) - CSV/Sheet

Prints how many files each user has shared and in what ways (internal, external / anyone-with-link, etc.) - a quick data-loss / oversharing review across the domain. Runs across all users, so it can take a while.

Only reads - Results to screen, Google Sheet or CSV.

```
gam all users print filesharecounts [todrive]
```

## Outside sharing &amp; bad files

### Find outside sharing on Shared Drives - CSV report

Scans every Shared Drive (or the ones whose name contains your text) for sharing that reaches OUTSIDE your domains: outside members of the drive, and files or folders inside it shared with outside people, groups or domains, or opened to 'anyone with the link' / the web. Read-only - nothing is changed. It reads each drive's files as one of its organizers; a drive with no organizer in your domains cannot be read, so it is listed in a separate 'NotScanned' file instead of looking clean. To remove what it finds: open the OutsideSharing CSV, DELETE the rows you want to keep, save, and use 'Remove outside sharing listed in a report'. Big districts: this can take a while.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Your own domains, comma separated (include sub-domains) | Yes |  |
| Also find 'anyone with the link' / public files | Yes | Choose: Yes; No. Starts as: Yes. |
| Only Shared Drives whose name contains (optional) |  |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### Find sharing (Shared Drives or users' My Drive) - CSV report

Finds sharing on Shared Drives or in users' My Drive: outside your domains, with anyone, by link, findable, with chosen domains / groups / users, with deleted users or groups, or everything. GAM does the filtering itself (permission matching), one permission per row. Read-only - nothing is changed. To remove what it finds: open the report, DELETE the rows you want to keep, save, and use 'Remove outside sharing listed in a report' (it saves an undo file first).

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Shared Drives (each drive's files, read as one of its organizers). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared OUTSIDE your domains (people, groups, domains). |
| Your own domains, comma separated (needed for Shared Drives and OUTSIDE) |  |  |
| With OUTSIDE: also find 'anyone with the link' / public files |  | Choose: Yes; No. Starts as: Yes. |
| For THESE domains / groups / users: comma separated |  |  |
| ... or a CSV file with them |  | *Browse...* picks the file. |
| Column in that CSV (blank = the first column) |  |  |
| Shared Drives: only drives whose name contains (optional) |  |  |
| Shared Drives: include sharing the files inherit from the drive / folder |  | Choose: No - only sharing set on the file itself; Yes - include inherited sharing. Starts as: No - only sharing set on the file itself. |
| My Drive: whose files |  | Choose: One user (or several, comma separated); An OU and its sub-OUs; A group's members; Everyone (all users). |
| My Drive: the user(s) / OU / group |  | *Pick...* lists them. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### Files that are shared - one row per file (CSV/Sheet)

Every file the user(s) own that anyone else can see (any sharing at all), one row per file. Was Ross Scroggs' GetSharedFiles.py (GAM-Scripts) - GAM does it now. For WHO it is shared with, use Find sharing.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |

```
gam <the target you chose> print filelist showownedby me fields id,name,mimetype,webviewlink pm notrole owner em [todrive]
```

### Files that are NOT shared with anyone (CSV/Sheet)

Every file the user(s) own that nobody else can see. Was Ross Scroggs' GetNonSharedFiles.py (GAM-Scripts) - GAM does it now.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |

```
gam <the target you chose> print filelist showownedby me fields id,name,mimetype,webviewlink pm notrole owner em pma skip [todrive]
```

### Sharing with folder paths - one row per permission (CSV/Sheet)

Every permission on the user(s)' files, one per row, with the file's folder path and the owner's address in their own columns. Was Ross Scroggs' GetPermissionsByPath.py, GetFilePermissionsWithPaths.py and UpdateOwnerFromPermissions.py (GAM-Scripts) - GAM does it now. To remove sharing afterwards use Find sharing (its report feeds 'Remove outside sharing listed in a report').

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Which files | Yes | Choose: Files they own; Every file they can see (owned by anyone). Starts as: Files they own. |
| The owner's own entry | Yes | Choose: Leave it out (only the sharing); Include it. Starts as: Leave it out (only the sharing). |

```
gam <the target you chose> print filelist showownedby <Which files> fields id,name,mimetype,permissions,owners.emailaddress filepath oneitemperrow [pm <The owner's own entry> owner em pmfilter] [todrive]
```

### Who has access to each file - one row per file (CSV)

For every file the user(s) own that is shared: the people, groups, domains and 'anyone' links that can open it, grouped by what they can do (Viewer, Commenter, Editor...) - one row per file. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Whose files | Yes | Choose: One user (or several, comma separated); An OU and its sub-OUs; A group's members; Everyone (all users). Starts as: One user (or several, comma separated). |
| The user(s) / OU / group |  | *Pick...* lists them. |
| Also count them | Yes | Choose: No; Yes - a count column for each list. Starts as: No. |
| Between the names in a cell | Yes | Choose: A space; A comma; A new line in the cell. Starts as: A space. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### Sharing counts per user - inside vs outside your domains (CSV/Sheet)

For the users you pick: how many of their files are shared, and how - with people and groups inside your domains, outside them, a whole domain, or anyone with the link. Optionally a total row. Was Ross Scroggs' GetUserShareCounts.py and GetExternalShareCounts.py (GAM-Scripts) - GAM does it now.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Your own domains, comma separated | Yes |  |
| Totals |  | Choose: One row per user; Per user, plus a total row; Only the total row. Starts as: One row per user. |

```
gam <the target you chose> print filesharecounts internaldomains <Your own domains> [summary <Totals>] [todrive]
```

### Remove outside sharing listed in a report (DESTRUCTIVE)

Countermeasure for two reports: the Report builder's 'Files shared outside your domains' (My Drive files) and 'Find outside sharing on Shared Drives'. Open the CSV in Excel or Sheets, DELETE the rows you want to keep, save it, then pick it here. GAMGUI removes the outside access and/or the 'anyone with the link' / public link on each listed file - as the file's owner, or for Shared Drives as the drive's organizer (a drive's own outside members are removed with admin rights). Access that was already removed is skipped. Before anything changes, an UNDO file is saved next to the report (use 'Put back sharing from an undo file'). You type REMOVE to confirm.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Report CSV (rows you want to keep already deleted) | Yes | *Browse...* picks the file. |
| What to remove | Yes | Choose: Everything listed (outside people AND public links); Only outside people; Only 'anyone with the link' / public links. Starts as: Everything listed (outside people AND public links). |

### Put back sharing from an undo file

Re-adds the sharing that 'Remove outside sharing listed in a report' took away, using the undo file it saved (same people, same roles; links come back as view-only). No notification emails are sent. You type RESTORE to confirm.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Undo file (...-undo-....csv) | Yes | *Browse...* picks the file. |

### Remove access to an OUTSIDE file (not owned by us) - by name or ID

For a file OWNED BY AN EXTERNAL user that was shared with your people (a malicious file with no email to clean up). Two-phase: finds EVERY internal user in the chosen scope who has the file (by NAME or file ID), lists them, then - after you type DELETE - removes each user's access. IMPORTANT: Google only lets a user drop their OWN access when they were given EDIT rights; VIEW-ONLY external shares CANNOT be removed this way (a Google platform limit, not GAM) - for those, use the Admin console Security Investigation Tool ('Remove access'). Either way you get a CSV of exactly who has the file, which is what you need for the investigation tool. Evidence saved under Logs.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Find by | Yes | Choose: File name; File ID. |
| File name, or file ID | Yes |  |
| Whose access to remove | Yes | Choose: One or more users (comma separated); A whole domain; An OU and its sub-OUs; A group; Everyone (all users). |
| User(s) / domain / OU path / group (blank only for Everyone) |  |  |
| Speed: parallel threads (blank = config default) |  |  |

### PERMANENTLY delete a file from EVERYONE's Drive (by name or ID)

Two-phase: searches Drives across the domain for a file - ANY type (Google Docs/Sheets, Office files, PDFs, mp3s, anything) - by its NAME or by its file ID, shows how many OWNED copies were found, then - after you type DELETE to confirm - PERMANENTLY DELETES each owned copy (NOT recoverable, it does not go to Trash). Only the Drives that actually have the file are touched. Built to pull a malicious file out of the whole domain. By NAME finds every separate copy (each user's own file); by ID targets one specific file. Evidence is saved to a timestamped folder under Logs.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Find by | Yes | Choose: File name; File ID. |
| File name, or file ID | Yes |  |
| Search scope | Yes | Choose: All users; Specific domain(s); An OU and its sub-OUs; A group. |
| Scope value (domain(s)/OU/group; blank for All) |  |  |
| Speed: parallel threads (blank = config default) |  |  |

## Ownership &amp; transfers

### Transfer ownership of a file/folder

Makes another user the owner of a specific file or folder (and its contents). Undo: transfer ownership back the same way.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Current owner | Yes | *Pick...* lists them. |
| File/folder ID | Yes |  |
| New owner email | Yes | *Pick...* lists them. |

```
gam user <Current owner> transfer ownership <File/folder ID> <New owner email>
```

### Claim ownership of a file/folder

Makes the given user the owner of a file, or of a FOLDER and everything inside it (every sub-folder down), no matter how many different people own the items - e.g. hand a shared curriculum folder to a role account such as curriculum@ at the end of the school year, so the work survives staff turnover. The previous owners keep edit access unless you choose otherwise. Items owned by accounts in ANOTHER domain (e.g. a student domain) are skipped unless you list that domain. Click Preview (dry run) first: it lists every item that would change hands. Do it before departing staff accounts are deleted - deleting an account deletes the files it still owns. Undo: transfer ownership back (Transfer ownership of a file/folder).

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User who will own it (e.g. a role account) | Yes | *Pick...* lists them. |
| File or FOLDER ID (a folder includes everything inside it) | Yes |  |
| What the previous owners keep |  | Choose: Edit access (GAM's default); Comment only; View only; No access. Starts as: Edit access (GAM's default). |
| Also items owned by these other domains (optional, comma separated, e.g. student.example.org) |  |  |
| Include items in the trash |  | Choose: No; Yes. Starts as: No. |
| Show each item's folder path (handy with Preview) |  | Choose: No; Yes. Starts as: No. |

```
gam user <User who will own it> claim ownership <File or FOLDER ID> [retainrole <What the previous owners keep>] [subdomains <Also items owned by these other domains>] [<Include items in the trash>] [<Show each item's folder path>]
```

### Transfer ownership of files matching a query (to another user)

Transfers ownership of only the files that match a Drive query from one user to another - e.g. move just the files in a shared project. Query syntax is the Drive search language, e.g. name contains 'Budget' \| 'folderID' in parents. Undo: transfer them back the same way.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Current owner | Yes | *Pick...* lists them. |
| Drive query e.g. name contains 'Budget' | Yes |  |
| New owner | Yes | *Pick...* lists them. |

```
gam user <Current owner> transfer ownership query <Drive query> <New owner>
```

### Transfer My Drive to another user

Moves ownership of EVERYTHING the old user owns to the new user. Handles a SUSPENDED or ARCHIVED old account automatically: GAM cannot transfer files out of a disabled account, so this temporarily enables it, transfers, then restores it to EXACTLY the state it was in. GAM lands the files in a subfolder named '&lt;old user&gt; old files' (NOT the root); leave the folder name blank for that default or set your own (tags: #user# = old email, #username# = name before the @).

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Old user | Yes |  |
| New user | Yes |  |
| Folder name in new user's Drive (optional) |  |  |

### Transfer a user's ENTIRE Drive to another user (offboarding)

Gives ownership of ALL of a leaving user's My Drive files to another user (they land in a folder in the new owner's Drive). The classic offboarding step so a departing person's work is not lost. Does not touch Shared Drive files (those are owned by the Shared Drive). Undo: transfer the files back (Transfer ownership of a file/folder).

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Leaving user (current owner) | Yes | *Pick...* lists them. |
| New owner (receives the files) | Yes | *Pick...* lists them. |

```
gam user <Leaving user> transfer drive <New owner>
```

### Collect orphaned files

Gathers a user's orphaned files (files with no parent folder) so they are reachable again. Add targetuserfoldername "Name" in the advanced box to name the collection folder.

Makes a change - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> collect orphans
```

### Collect orphaned files into a folder

Finds a user's orphaned files (files whose parent folder was deleted, so they are hard to find) and gathers them into a single folder in their Drive so nothing is lost.

Makes a change - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> collect orphans
```

## Upload, create, copy &amp; move

### Upload a file from this PC

Uploads a file into a user's Drive, optionally into a folder and optionally converted to a Google Doc / Sheet / Slides (e.g. .docx -&gt; Doc, .xlsx or .csv -&gt; Sheet, .pptx -&gt; Slides).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| File on this PC | Yes | *Browse...* picks the file. |
| Folder ID (optional, blank = My Drive) |  |  |
| Convert to (optional) |  | Choose: (blank); Google Doc; Google Sheet; Google Slides. |

```
gam user <User email> create drivefile localfile <File on this PC> [parentid <Folder ID>] [mimetype <Convert to>]
```

### Download a file

Downloads a Drive file to disk. By default it lands in the current folder; add targetfolder C:\\path in the advanced box to choose where. 3.16: to get an OLDER version, put its revision ID in 'Which version' - 'List a file's revisions' shows the IDs and dates. This works for Google Docs, Google Sheets and ordinary files (PDF, Word...); Google does not offer it for Slides or Drawings. Google files are saved in Open Office format unless you add a format in the advanced box, e.g. format docx

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File ID | Yes |  |
| Which version (revision ID; blank = the current version) |  |  |

```
gam user <File owner> get drivefile <File ID> [revision <Which version>]
```

### Create a folder path (nested folders)

Creates a path of nested folders in a user's My Drive in one step; any folder that does not exist yet is created. Example: Projects/2027/Budget

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Folder path e.g. Projects/2027/Budget | Yes |  |

```
gam user <User email> create drivefolderpath fullpath <Folder path>
```

### Create a shortcut to a file or folder

Adds a Drive shortcut that points to a file or folder. To place it in a particular folder, add parentid &lt;folderID&gt; in the advanced box.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| File/folder ID to link to | Yes |  |
| Shortcut name (optional) |  |  |

```
gam user <User email> create drivefileshortcut <File/folder ID to link to> [shortcutname <Shortcut name>]
```

### Copy a file/folder

Copies a Drive file or folder. Add newfilename "Name" or parentid &lt;folderId&gt; in the advanced box to rename or place the copy. Google Sheets: choose whether their protected ranges (and who may edit them) come along (GAM 7.49.05 or later for folders).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File/folder ID | Yes |  |
| Protected ranges in Google Sheets | Yes | Choose: As Drive copies them; Copy them and who may edit them. Starts as: As Drive copies them. |

```
gam user <File owner> copy drivefile <File/folder ID> [<Protected ranges in Google Sheets>]
```

### Move a file/folder

Moves a file/folder into another folder (a folder in a Shared Drive works too). Keep its sharing, or remove it first so only the destination's sharing applies - handy when moving into a Shared Drive. For a folder, choose which files inside it move - e.g. only the ones this user owns, when other people own some of them (the original folders then stay, holding the files that did not move). To move to the TOP of a Shared Drive put teamdriveparentid &lt;driveId&gt; in the advanced box instead of a folder ID. (Removing sharing needs GAM 7.45 or newer; choosing the files inside, GAM 7.51.)

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File/folder ID | Yes |  |
| Move into folder ID (optional) |  |  |
| Keep who it is shared with |  | Choose: Yes - keep its sharing; No - remove its sharing first. Starts as: Yes - keep its sharing. |
| Files inside a folder that move |  | Choose: All of them; Only the ones this user owns (the rest stay); Only the ones other people own (the user's own stay). Starts as: All of them. |

```
gam user <File owner> move drivefile <File/folder ID> [parentid <Move into folder ID>] [movefilepermissions <Keep who it is shared with>] [movesubfilesownedby <Files inside a folder that move>]
```

### Rename a file or folder

Renames a file or folder in a user's Drive.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File/folder ID | Yes |  |
| New name | Yes |  |

```
gam user <File owner> update drivefile <File/folder ID> newfilename <New name>
```

### Replace a file's contents from a file on this PC

Uploads a local file as the NEW contents of an existing Drive file, keeping its ID, sharing, and link - e.g. publish an updated handbook without breaking anyone's links.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File ID | Yes |  |
| Local file to upload | Yes | *Browse...* picks the file. |

```
gam user <File owner> update drivefile <File ID> localfile <Local file to upload>
```

## Trash, restore &amp; delete

### Duplicate files in My Drive - find, trash, put back (workflow)

Finds files that are exact copies by name, type and folder in the same person's My Drive - the newest one is kept, every older copy is listed. Then, if you want: delete the rows to KEEP from the report and move the rest to the TRASH (you type TRASH first; Drive keeps trashed files 30 days, and 'Put them back' untrashes them from the same report).

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| What to do | Yes | Choose: Find them (read-only report); Move the copies listed in a report to the TRASH; Put them back (untrash the files in a report). Starts as: Find them (read-only report). |
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Folders too | Yes | Choose: No - files only; Yes - folders as well. Starts as: No - files only. |
| Folder for the report | Yes | Starts as: C:\\GAMExports. |
| Trash / put back: the report file (MyDrive-DuplicateFiles-...csv) |  | *Browse...* picks the file. |

### Delete a file/folder (DESTRUCTIVE)

Sends a file/folder to the owner's Drive trash (recoverable). Add purge in the advanced box to delete it permanently instead.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File/folder ID | Yes |  |

```
gam user <File owner> delete drivefile <File/folder ID>
```

### Trash files matching a query (from a user's Drive) (DESTRUCTIVE)

Moves every file matching a Drive query into the user's trash (recoverable until the trash is emptied). Use it to clean up in bulk - e.g. old exports. ALWAYS test the query with 'Find files (query)' first. To delete PERMANENTLY instead, put purge in place of the default in the advanced box (replace 'trash').

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| Drive query e.g. name contains 'Old Export' | Yes |  |

```
gam user <File owner> delete drivefile query <Drive query> trash
```

### Restore (untrash) a file

Moves a file out of the owner's Drive trash and back where it was.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File ID (from its URL) | Yes |  |

```
gam user <File owner> untrash drivefile <File ID>
```

### Restore (untrash) files matching a query

Restores every trashed file in a user's Drive that matches a query - e.g. undo a bulk cleanup. Example query: trashed = true and name contains 'Budget'

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| Drive query e.g. trashed = true and name contains 'Budget' | Yes |  |

```
gam user <File owner> untrash drivefile query <Drive query>
```

### Permanently purge a trashed file (DESTRUCTIVE)

Permanently deletes a file that is already in the owner's trash. It cannot be recovered afterward.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File ID (from its URL) | Yes |  |

```
gam user <File owner> purge drivefile <File ID>
```

### Empty a user's Drive trash (DESTRUCTIVE)

Permanently removes everything in a user's Drive trash.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> empty drivetrash
```

### Empty a user's Drive trash

Permanently empties one user's Drive trash, reclaiming that storage. Files already in the trash are gone for good; files not in the trash are not touched.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> empty drivetrash
```

### Empty EVERYONE's Drive trash (reclaim storage) (DESTRUCTIVE)

Permanently empties the Drive trash of EVERY user in the domain - a domain-wide storage reclaim. Anything sitting in any user's trash is gone for good. This runs across all users and can take a while.

**Asks "Are you sure?" first**.

```
gam all users empty drivetrash
```

### Delete old file revisions (DESTRUCTIVE)

Permanently removes old versions (revisions) of a file to reclaim space - the current version is never removed. Pick which revisions to delete, e.g. 'All except the newest N' with 5 keeps only the 5 newest. Run 'List a file's revisions' first to see what is there. (Before v2.40 this task only previewed and never deleted - it was missing GAM's 'doit'.)

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| File owner | Yes | *Pick...* lists them. |
| File ID | Yes |  |
| Delete which revisions | Yes | Choose: All except the newest N (keep N newest); The oldest N; The newest N; All except the oldest N; Everything before a date/time; Everything after a date/time; One revision by its ID. |
| N, date/time (e.g. 2026-01-01), or revision ID | Yes |  |

```
gam user <File owner> delete filerevisions <File ID> select <Delete which revisions> <N> doit
```

### Delete empty folders in a user's Drive (cleanup) (DESTRUCTIVE)

Removes folders that contain no files from a user's Drive - tidies up after files are moved out. Use 'Find empty folders' first to preview.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> delete emptydrivefolders
```

## Drive labels

### List Drive labels (classification labels) - CSV/Sheet

Prints your organization's Drive labels (e.g. Confidential / Internal) and their fields.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print classificationlabels adminaccess [todrive]
```

### Drive label info

Shows one Drive label in full. Use its name from 'List Drive labels' (labels/...).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Label name e.g. labels/abc123 | Yes |  |

```
gam info classificationlabels <Label name> adminaccess
```

### Apply or remove a Drive label on a file

Adds a Drive label (e.g. Confidential) to a file, or removes it. Use the label ID from 'List Drive labels'.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User with edit access | Yes | *Pick...* lists them. |
| File ID | Yes |  |
| Action | Yes | Choose: Apply the label; Remove the label. |
| Label ID | Yes |  |

```
gam user <User with edit access> process filedrivelabels <File ID> <Action> <Label ID>
```

### List who can use a Drive label - CSV/Sheet

Prints the permissions on a Drive label (who can apply, edit, or manage it).

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Label name e.g. labels/abc123 | Yes |  |

```
gam print classificationlabelpermissions <Label name> adminaccess [todrive]
```

### Let a user or group use a Drive label

Grants a user or group a role on a Drive label.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Label name e.g. labels/abc123 | Yes |  |
| Grant to | Yes | Choose: A user; A group. |
| Their email | Yes | *Pick...* lists them. |
| Role | Yes | Choose: Can apply the label; Can read it; Can edit it; Can manage it. |

```
gam create classificationlabelpermission <Label name> <Grant to> <Their email> role <Role> adminaccess
```

### Remove a user or group from a Drive label (DESTRUCTIVE)

Removes a user's or group's role on a Drive label. Undo: Let a user or group use a Drive label.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Label name e.g. labels/abc123 | Yes |  |
| Remove | Yes | Choose: A user; A group. |
| Their email | Yes | *Pick...* lists them. |

```
gam delete classificationlabelpermission <Label name> <Remove> <Their email> adminaccess
```
