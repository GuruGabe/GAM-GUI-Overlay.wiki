Create Shared Drives, manage their members and report on all of them at once.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Find &amp; look up**

- [List Shared Drives](#list-shared-drives)
- [Shared Drive info](#shared-drive-info)
- [Shared Drive details (admin)](#shared-drive-details-admin)
- [List Shared Drives grouped by OU (CSV/Sheet)](#list-shared-drives-grouped-by-ou-csvsheet)
- [List Shared Drive memberships (ACLs)](#list-shared-drive-memberships-acls)
- [List Shared Drive organizers/managers (CSV/Sheet)](#list-shared-drive-organizersmanagers-csvsheet)
- [List members of a Shared Drive](#list-members-of-a-shared-drive)

**Every Shared Drive at once (from Ross Scroggs' scripts)**

- [Members of every Shared Drive - one per row (CSV/Sheet)](#members-of-every-shared-drive---one-per-row-csvsheet)
- [Shared Drive members outside your domains (CSV/Sheet)](#shared-drive-members-outside-your-domains-csvsheet)
- [Shared Drive memberships of deleted users or groups (CSV/Sheet)](#shared-drive-memberships-of-deleted-users-or-groups-csvsheet)
- [Shared Drives with no members or no organizers (CSV/Sheet)](#shared-drives-with-no-members-or-no-organizers-csvsheet)
- [Shared Drive reports: file counts, storage, last change, file lists (CSV)](#shared-drive-reports-file-counts-storage-last-change-file-lists-csv)
- [Upgrade Shared Drive Contributors to Content managers (workflow)](#upgrade-shared-drive-contributors-to-content-managers-workflow)
- [Shared Drive members by role - one row per drive (CSV)](#shared-drive-members-by-role---one-row-per-drive-csv)
- [Shared Drive members with groups expanded - CSV](#shared-drive-members-with-groups-expanded---csv)

**Create &amp; change**

- [Create Shared Drive](#create-shared-drive)
- [Rename Shared Drive](#rename-shared-drive)
- [Hide Shared Drive](#hide-shared-drive)
- [Unhide Shared Drive](#unhide-shared-drive)
- [Delete Shared Drive (DESTRUCTIVE)](#delete-shared-drive-destructive)
- [Empty a Shared Drive - move everything to its trash, put back (workflow)](#empty-a-shared-drive---move-everything-to-its-trash-put-back-workflow)
- [Move a user's Drive INTO a NEW Shared Drive (workflow)](#move-a-users-drive-into-a-new-shared-drive-workflow)

**Members**

- [Add member to Shared Drive](#add-member-to-shared-drive)
- [Change member role on Shared Drive](#change-member-role-on-shared-drive)
- [Remove member from Shared Drive (DESTRUCTIVE)](#remove-member-from-shared-drive-destructive)
- [Copy one Shared Drive's members to another](#copy-one-shared-drives-members-to-another)
- [Sync Shared Drive members - exact match (DESTRUCTIVE)](#sync-shared-drive-members---exact-match-destructive)

**Bulk changes (from a CSV)**

- [BULK: create Shared Drives from a CSV](#bulk-create-shared-drives-from-a-csv)
- [BULK: delete Shared Drives from a CSV (DESTRUCTIVE)](#bulk-delete-shared-drives-from-a-csv-destructive)
- [BULK: add a member to Shared Drives from a CSV](#bulk-add-a-member-to-shared-drives-from-a-csv)
- [BULK: remove a member from Shared Drives from a CSV (DESTRUCTIVE)](#bulk-remove-a-member-from-shared-drives-from-a-csv-destructive)
- [BULK: move Shared Drives to an OU from a CSV](#bulk-move-shared-drives-to-an-ou-from-a-csv)

---

## Find &amp; look up

### List Shared Drives

Prints all Shared Drives visible to the admin.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print shareddrives fields id,name [todrive]
```

### Shared Drive info

Shows a Shared Drive's settings and restrictions.

Only reads.

| Box | Required | What to enter |
|---|---|---|
| Shared Drive name OR ID | Yes | *Pick...* lists them. |

```
gam info shareddrive <Shared Drive name OR ID>
```

### Shared Drive details (admin)

Shows a Shared Drive's settings and restrictions (name or ID).

Only reads.

| Box | Required | What to enter |
|---|---|---|
| Shared Drive (name or ID) | Yes | *Pick...* lists them. |

```
gam show shareddriveinfo <Shared Drive>
```

### List Shared Drives grouped by OU (CSV/Sheet)

Prints every Shared Drive together with the organizational unit it is assigned to - useful for checking which campus/department OU each Shared Drive belongs to.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print oushareddrives [todrive]
```

### List Shared Drive memberships (ACLs)

Prints who has access to which Shared Drives.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print shareddriveacls [todrive]
```

### List Shared Drive organizers/managers (CSV/Sheet)

Prints the Manager (organizer) of every Shared Drive - useful for auditing who controls each one. Add 'includefileorganizers' in the advanced box to also include people granted file-organizer rights.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print shareddriveorganizers [todrive]
```

### List members of a Shared Drive

Prints the members and roles of one Shared Drive.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Shared Drive name OR ID | Yes | *Pick...* lists them. |

```
gam print drivefileacls <Shared Drive name OR ID> [todrive]
```

## Every Shared Drive at once (from Ross Scroggs' scripts)

### Members of every Shared Drive - one per row (CSV/Sheet)

Every member of every Shared Drive, one per row, with the drive's name and created time. Was Ross Scroggs' GetTeamDriveMembers.py and GetTeamDriveNameACLs.py (GAM-Scripts) - GAM does it now.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print shareddriveacls oneitemperrow [todrive]
```

### Shared Drive members outside your domains (CSV/Sheet)

Members of any Shared Drive whose address is NOT in your domains, one per row. Was Ross Scroggs' GetNonDomainTeamDriveACLs.py (GAM-Scripts) - GAM does it now. For the FILES inside the drives use Find sharing.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Your own domains, comma separated (include sub-domains) | Yes |  |

```
gam print shareddriveacls pm notdomainlist <Your own domains> em oneitemperrow [todrive]
```

### Shared Drive memberships of deleted users or groups (CSV/Sheet)

Shared Drive members that are users or groups that no longer exist. Was Ross Scroggs' GetTeamDriveDeletedPermissions.py / GetTeamDriveDeletedUsersACLs.py (GAM-Scripts) - GAM does it now.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print shareddriveacls pm deleted true em oneitemperrow [todrive]
```

### Shared Drives with no members or no organizers (CSV/Sheet)

Lists the Shared Drives that have no members at all, or no organizer (manager) - nobody can manage those. GAM wiki, Shared Drives.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Which Shared Drives | Yes | Choose: With no organizers (managers); With no members at all. Starts as: With no organizers (managers). |

```
gam print shareddrives query <Which Shared Drives> [todrive]
```

### Shared Drive reports: file counts, storage, last change, file lists (CSV)

One report over every Shared Drive (or the ones whose name contains your text): file counts and storage used, the most recently changed file, or every file with its folder path. Each drive is read as one of its organizers in your domains; drives with none are listed in a separate NotScanned file. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Which report | Yes | Choose: File counts and storage used (size, as in the Admin console); The most recently changed file; Every file, with its folder path. Starts as: File counts and storage used (size, as in the Admin console). |
| Your own domains, comma separated (each drive is read as one of its organizers in them) | Yes |  |
| Only Shared Drives whose name contains (optional) |  |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### Upgrade Shared Drive Contributors to Content managers (workflow)

Every Contributor (can add and edit files) of every Shared Drive - or of the drives whose name contains your text - becomes a Content manager (can also move and delete files). First the Contributors are listed and saved to a record file; nothing changes until you type UPGRADE. The record file puts them back as Contributors (choose 'Put them back').

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| What to do | Yes | Choose: Make every Contributor a Content manager; Put them back as Contributors (from a record file). Starts as: Make every Contributor a Content manager. |
| Only Shared Drives whose name contains (optional) |  |  |
| Folder for the record file | Yes | Starts as: C:\\GAMExports. |
| Put back: the record file (SharedDrives-Contributors-...csv) |  | *Browse...* picks the file. |

### Shared Drive members by role - one row per drive (CSV)

One row per Shared Drive with its Managers, Content managers, Contributors, Commenters and Viewers each in their own column. GAM lists every drive's members; GAMGUI puts them side by side. Drives with no members are listed too. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Only Shared Drives whose name contains (optional) |  |  |
| Members to list | Yes | Choose: Everyone (users, groups and domains); Users only; Groups only. Starts as: Everyone (users, groups and domains). |
| Only members in these domains, comma separated (optional) |  |  |
| Role names in the column headings | Yes | Choose: Google's names (Manager, Content manager, Contributor...); GAM / API names (organizer, fileOrganizer, writer...). Starts as: Google's names (Manager, Content manager, Contributor...). |
| Between the members in a cell | Yes | Choose: A space; A comma; A new line in the cell. Starts as: A space. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Shared Drive members with groups expanded - CSV

Every member of every Shared Drive, with each GROUP member replaced by the people in it (groups inside groups too - 'level' and 'subgroup' show how they got there). Answers 'who can REALLY open this drive?'. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Only Shared Drives whose name contains (optional) |  |  |
| Also keep the group's own row | Yes | Choose: No - only the people; Yes - the group row too. Starts as: No - only the people. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

## Create &amp; change

### Create Shared Drive

Creates a new Shared Drive. Optionally place it in an OU or set a theme via the advanced box, e.g. ou /Staff \| theme 'Bird'.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Shared Drive name | Yes |  |

```
gam create shareddrive <Shared Drive name>
```

### Rename Shared Drive

Changes a Shared Drive's name. Enter its NAME or ID (auto-detected).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Shared Drive name OR ID | Yes | *Pick...* lists them. |
| New name | Yes |  |

```
gam update shareddrive <Shared Drive name OR ID> name <New name>
```

### Hide Shared Drive

Hides a Shared Drive from the default view (does not delete it).

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| Shared Drive name OR ID | Yes | *Pick...* lists them. |

```
gam hide shareddrive <Shared Drive name OR ID>
```

### Unhide Shared Drive

Restores a hidden Shared Drive to the default view.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| Shared Drive name OR ID | Yes | *Pick...* lists them. |

```
gam unhide shareddrive <Shared Drive name OR ID>
```

### Delete Shared Drive (DESTRUCTIVE)

Deletes a Shared Drive. It must be EMPTY unless you add 'allowitemdeletion' in the advanced box (which deletes its files too). Undo: none in GAM.

**Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Shared Drive name OR ID | Yes | *Pick...* lists them. |

```
gam delete shareddrive <Shared Drive name OR ID>
```

### Empty a Shared Drive - move everything to its trash, put back (workflow)

Empties a Shared Drive without deleting it: first saves a list of EVERYTHING in it (a record), then - after you type EMPTY - moves its top-level files and folders to the Shared Drive's trash, where they stay 30 days. 'Put back' with the record brings them back. Run it as one of the drive's managers.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| What to do | Yes | Choose: Move everything to the Shared Drive's trash (you type EMPTY first); Put back what was moved (from the record file). |
| A manager of the Shared Drive (email) |  | *Pick...* lists them. |
| Shared Drive ID (Pick... fills it in) |  | *Pick...* lists them. |
| Folder for the record files | Yes | Starts as: C:\\GAMExports. |
| Put back: the record file (SharedDrive-Emptied-...csv) |  | *Browse...* picks the file. |

### Move a user's Drive INTO a NEW Shared Drive (workflow)

Offboarding helper: creates a NEW Shared Drive, moves the old user's My Drive contents into it, hands management to the new user, then removes the temporary access. Designed for a SUSPENDED user - it unsuspends them for the move and re-suspends them at the end. Needs an admin account. (Ported from the Move-UserDrive-to-SharedDrive batch.) Optionally REMOVE the files' old sharing, so only the Shared Drive's members have access - a record of who each file was shared with is saved first (Records folder), in case anyone asks later.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Old user (unsuspended for the move, then re-suspended) | Yes |  |
| New user (becomes the Shared Drive manager) | Yes |  |
| Name for the new Shared Drive | Yes |  |
| Admin account (runs the ACL changes) | Yes |  |
| Remove the files' old sharing (a record is saved first) | Yes | Choose: No; Yes. Starts as: No. |

## Members

### Add member to Shared Drive

Grants a role on a Shared Drive. Enter the Shared Drive's NAME or its ID (either works - it is auto-detected). Roles use Google's names: Manager = full control; Content Manager = add/edit/move/delete files; Contributor = add and edit files; Commenter = comment only; Viewer = read only.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Shared Drive name OR ID (either works) | Yes | *Pick...* lists them. |
| User email | Yes | *Pick...* lists them. |
| Role | Yes | Choose: Viewer; Commenter; Contributor; Content Manager; Manager. |

```
gam add drivefileacl <Shared Drive name OR ID> user <User email> role <Role>
```

### Change member role on Shared Drive

Changes an existing member's role on a Shared Drive.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Shared Drive name OR ID | Yes | *Pick...* lists them. |
| Member email | Yes | *Pick...* lists them. |
| New role | Yes | Choose: Viewer; Commenter; Contributor; Content Manager; Manager. |

```
gam update drivefileacl <Shared Drive name OR ID> <Member email> role <New role>
```

### Remove member from Shared Drive (DESTRUCTIVE)

Removes a member's access to a Shared Drive. Undo: add them back (Add member to Shared Drive).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Shared Drive name OR ID | Yes | *Pick...* lists them. |
| Member email | Yes | *Pick...* lists them. |

```
gam delete drivefileacl <Shared Drive name OR ID> <Member email>
```

### Copy one Shared Drive's members to another

Adds every member (and role) of one Shared Drive to another. Existing members of the target stay. Name or ID for each.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| Copy FROM Shared Drive (name or ID) | Yes | *Pick...* lists them. |
| Copy TO Shared Drive (name or ID) | Yes | *Pick...* lists them. |

```
gam copy shareddriveacls <Copy FROM Shared Drive> to <Copy TO Shared Drive>
```

### Sync Shared Drive members - exact match (DESTRUCTIVE)

Makes the SECOND Shared Drive's members EXACTLY match the FIRST's: missing members are added and extra members are REMOVED from the second drive. The first drive is not changed. Runs as the admin you name (with admin access), the same as GAM's own form of this command. Undo: none in GAM - list the members of the drive you are CHANGING first (List members of a Shared Drive) if you may need to put them back.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Admin email (GAM runs this as that admin) | Yes | *Pick...* lists them. |
| Copy the members FROM - not changed (name or ID) | Yes | *Pick...* lists them. |
| Shared Drive to CHANGE (name or ID) | Yes | *Pick...* lists them. |

```
gam user <Admin email> sync shareddriveacls <Copy the members FROM> with <Shared Drive to CHANGE> asadmin
```

## Bulk changes (from a CSV)

### BULK: create Shared Drives from a CSV

Creates many Shared Drives in ONE pass from a CSV - e.g. one per department or team at the start of the year. The CSV needs a name column.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Name column header | Yes | Starts as: Name. |

```
gam csv <CSV file> gam create shareddrive ~<Name column header>
```

### BULK: delete Shared Drives from a CSV (DESTRUCTIVE)

Deletes every Shared Drive whose ID is listed in a CSV column. Each drive must be EMPTY unless you add 'allowitemdeletion' in the advanced box (which deletes its files too). This cannot be undone - TEST your CSV first.

**Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Shared Drive ID column header | Yes | Starts as: id. |

```
gam csv <CSV file> gam delete shareddrive ~<Shared Drive ID column header>
```

### BULK: add a member to Shared Drives from a CSV

Grants one person a role on every Shared Drive whose ID is listed in a CSV column - e.g. give a new team lead access to all of a department's Shared Drives at once.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file of Shared Drive IDs | Yes | *Browse...* picks the file. |
| Shared Drive ID column header | Yes | Starts as: id. |
| Person to give access | Yes | *Pick...* lists them. |
| Role | Yes | Choose: Viewer; Commenter; Contributor; Content Manager; Manager. |

```
gam csv <CSV file of Shared Drive IDs> gam add drivefileacl ~<Shared Drive ID column header> user <Person to give access> role <Role>
```

### BULK: remove a member from Shared Drives from a CSV (DESTRUCTIVE)

Removes one person's access from every Shared Drive whose ID is listed in a CSV column - e.g. pull a departing staff member off a set of Shared Drives at once. Undo: BULK: add a member to Shared Drives from a CSV (same CSV).

**Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| CSV file of Shared Drive IDs | Yes | *Browse...* picks the file. |
| Shared Drive ID column header | Yes | Starts as: id. |
| Person whose access to remove | Yes | *Pick...* lists them. |

```
gam csv <CSV file of Shared Drive IDs> gam delete drivefileacl ~<Shared Drive ID column header> <Person whose access to remove>
```

### BULK: move Shared Drives to an OU from a CSV

Assigns every Shared Drive whose ID is listed in a CSV column to an organizational unit - useful for organizing Shared Drives by campus or department (see 'List Shared Drives grouped by OU').

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file of Shared Drive IDs | Yes | *Browse...* picks the file. |
| Shared Drive ID column header | Yes | Starts as: id. |
| Destination OU path e.g. /Shared Drives/FSHS | Yes | *Pick...* lists them. |

```
gam csv <CSV file of Shared Drive IDs> gam update shareddrive ~<Shared Drive ID column header> ou <Destination OU path>
```
