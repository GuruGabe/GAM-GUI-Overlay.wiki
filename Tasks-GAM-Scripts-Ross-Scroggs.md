Tasks made from the scripts of GAM's lead developer, used with permission: mostly reports about sharing, Drive and groups.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Shared Drive sharing**

- [Shared Drive files shared outside your domains](#shared-drive-files-shared-outside-your-domains)
- [Shared Drive files shared with anyone](#shared-drive-files-shared-with-anyone)
- [Shared Drive files shared by link](#shared-drive-files-shared-by-link)
- [Shared Drive files shared with chosen domains](#shared-drive-files-shared-with-chosen-domains)
- [Shared Drive files shared with chosen groups](#shared-drive-files-shared-with-chosen-groups)
- [Shared Drive files shared with chosen users (or a CSV list)](#shared-drive-files-shared-with-chosen-users-or-a-csv-list)
- [Shared Drive sharing with deleted users or groups](#shared-drive-sharing-with-deleted-users-or-groups)
- [All Shared Drive file sharing](#all-shared-drive-file-sharing)
- [Shared Drive guests - file access without drive membership](#shared-drive-guests---file-access-without-drive-membership)
- [Shared Drive sharing with suspended or archived users](#shared-drive-sharing-with-suspended-or-archived-users)
- [Shared Drive files shared only with suspended or archived users](#shared-drive-files-shared-only-with-suspended-or-archived-users)

**Shared Drive members**

- [Members of every Shared Drive - one per row (CSV/Sheet)](#members-of-every-shared-drive---one-per-row-csvsheet)
- [Shared Drive members outside your domains (CSV/Sheet)](#shared-drive-members-outside-your-domains-csvsheet)
- [Shared Drive memberships of deleted users or groups (CSV/Sheet)](#shared-drive-memberships-of-deleted-users-or-groups-csvsheet)
- [Upgrade Shared Drive writers to content managers](#upgrade-shared-drive-writers-to-content-managers)
- [Shared Drive members by role](#shared-drive-members-by-role)
- [Shared Drive members with groups expanded](#shared-drive-members-with-groups-expanded)

**Shared Drive reports**

- [Shared Drive file counts and storage](#shared-drive-file-counts-and-storage)
- [Shared Drive last changed file](#shared-drive-last-changed-file)
- [Shared Drive file lists](#shared-drive-file-lists)

**My Drive sharing**

- [My Drive files shared only with suspended or archived users](#my-drive-files-shared-only-with-suspended-or-archived-users)
- [My Drive files shared with people who have no account here](#my-drive-files-shared-with-people-who-have-no-account-here)
- [My Drive files shared outside your domains](#my-drive-files-shared-outside-your-domains)
- [My Drive files shared with anyone](#my-drive-files-shared-with-anyone)
- [My Drive files shared by link](#my-drive-files-shared-by-link)
- [My Drive files anyone or a domain can find](#my-drive-files-anyone-or-a-domain-can-find)
- [My Drive files shared with chosen domains](#my-drive-files-shared-with-chosen-domains)
- [My Drive files shared with chosen groups](#my-drive-files-shared-with-chosen-groups)
- [My Drive files shared with chosen users (or a CSV list)](#my-drive-files-shared-with-chosen-users-or-a-csv-list)
- [My Drive sharing with deleted users or groups](#my-drive-sharing-with-deleted-users-or-groups)
- [All My Drive file sharing (except the owner)](#all-my-drive-file-sharing-except-the-owner)

**My Drive file reports**

- [Files that are shared - one row per file (CSV/Sheet)](#files-that-are-shared---one-row-per-file-csvsheet)
- [Files that are NOT shared with anyone (CSV/Sheet)](#files-that-are-not-shared-with-anyone-csvsheet)
- [Sharing with folder paths - one row per permission (CSV/Sheet)](#sharing-with-folder-paths---one-row-per-permission-csvsheet)
- [Who has access to each file (by type and role)](#who-has-access-to-each-file-by-type-and-role)
- [Duplicate files (find, trash, put back)](#duplicate-files-find-trash-put-back)
- [Files created per day by type](#files-created-per-day-by-type)
- [User and group file access counts](#user-and-group-file-access-counts)

**Groups**

- [Empty groups - no members, managers or owners (CSV/Sheet)](#empty-groups---no-members-managers-or-owners-csvsheet)
- [Groups a user owns (CSV/Sheet)](#groups-a-user-owns-csvsheet)
- [Every user with their groups - one row per user (CSV/Sheet)](#every-user-with-their-groups---one-row-per-user-csvsheet)
- [Users who are in no group at all (CSV/Sheet)](#users-who-are-in-no-group-at-all-csvsheet)
- [Users who are in many groups (CSV/Sheet)](#users-who-are-in-many-groups-csvsheet)
- [Users' groups and the groups above them (CSV/Sheet)](#users-groups-and-the-groups-above-them-csvsheet)
- [Group members outside your domains - one per row (CSV/Sheet)](#group-members-outside-your-domains---one-per-row-csvsheet)
- [Groups with ONLY outside members (CSV/Sheet)](#groups-with-only-outside-members-csvsheet)
- [How many users and groups are in each group (CSV/Sheet)](#how-many-users-and-groups-are-in-each-group-csvsheet)
- [How many groups a domain has](#how-many-groups-a-domain-has)
- [Users not in a group / OU vs group membership](#users-not-in-a-group--ou-vs-group-membership)
- [Last message sent to each group](#last-message-sent-to-each-group)

**Users, licenses &amp; counts**

- [Sharing counts per user - inside vs outside your domains (CSV/Sheet)](#sharing-counts-per-user---inside-vs-outside-your-domains-csvsheet)
- [Licenses held by a set of users (CSV/Sheet)](#licenses-held-by-a-set-of-users-csvsheet)
- [Users and Chromebooks per OU](#users-and-chromebooks-per-ou)

**Gmail**

- [Gmail filters forwarding outside your domains](#gmail-filters-forwarding-outside-your-domains)
- [Messages per sender](#messages-per-sender)

**Calendar**

- [Delete a user's own future events (DESTRUCTIVE)](#delete-a-users-own-future-events-destructive)
- [Remove a person from future events (DESTRUCTIVE)](#remove-a-person-from-future-events-destructive)
- [Events with one attendee per row](#events-with-one-attendee-per-row)

**Chrome &amp; Classroom**

- [Chrome browser extension report](#chrome-browser-extension-report)
- [Guardians with student emails (CSV/Sheet)](#guardians-with-student-emails-csvsheet)

**Clean-up (contacts, vacation, Sheets)**

- [Delete old contacts](#delete-old-contacts)
- [Convert vacation messages to HTML](#convert-vacation-messages-to-html)
- [Delete / copy protected ranges in Sheets](#delete--copy-protected-ranges-in-sheets)

**CSV tools**

- [CSV - join two files on a column (MergeUserData / AppendUserData / MergeGroupInfoMembers)](#csv---join-two-files-on-a-column-mergeuserdata--appenduserdata--mergegroupinfomembers)
- [CSV - add each user's OU (by an email column) (AddOrgUnit)](#csv---add-each-users-ou-by-an-email-column-addorgunit)
- [CSV - add Chromebook device IDs (by a serial number column) (AddCrosIDfromSN)](#csv---add-chromebook-device-ids-by-a-serial-number-column-addcrosidfromsn)
- [CSV - combine rows - one row per key, values joined (CSVKMD / CombineKeyValues / CombineCourseParticipants)](#csv---combine-rows---one-row-per-key-values-joined-csvkmd--combinekeyvalues--combinecourseparticipants)
- [CSV - count rows per value (CountKeyValues)](#csv---count-rows-per-value-countkeyvalues)
- [CSV - count rows (CountCSVRows)](#csv---count-rows-countcsvrows)
- [CSV - remove duplicate rows (by a column) (DeleteDuplicateRows)](#csv---remove-duplicate-rows-by-a-column-deleteduplicaterows)
- [CSV - values found in every file (e.g. emails) (FindCommonEmails)](#csv---values-found-in-every-file-eg-emails-findcommonemails)
- [CSV - JSON column to a .json file (ConvertCSVtoJSON)](#csv---json-column-to-a-json-file-convertcsvtojson)
- [CSV - one row per numbered item (e.g. parents.0, parents.1) (MakeOneParentPerRow)](#csv---one-row-per-numbered-item-eg-parents0-parents1-makeoneparentperrow)

---

## Shared Drive sharing

### Shared Drive files shared outside your domains

Ross Scroggs' GetSharedExternallyTeamDriveACLs.py, GetNonDomainTeamDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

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

### Shared Drive files shared with anyone

Ross Scroggs' GetSharedWithAnyoneTeamDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Shared Drives (each drive's files, read as one of its organizers). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared with ANYONE (public on the web, or anyone with the link). |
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

### Shared Drive files shared by link

Ross Scroggs' GetLinkSharedTeamDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Shared Drives (each drive's files, read as one of its organizers). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared by LINK - anyone or a whole domain, with the link. |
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

### Shared Drive files shared with chosen domains

Ross Scroggs' GetSharedWithDomainTeamDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Shared Drives (each drive's files, read as one of its organizers). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared with THESE DOMAINS (the domain, or anyone in it). |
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

### Shared Drive files shared with chosen groups

Ross Scroggs' GetSharedWithGroupTeamDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Shared Drives (each drive's files, read as one of its organizers). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared with THESE GROUPS. |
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

### Shared Drive files shared with chosen users (or a CSV list)

Ross Scroggs' GetSharedWithUserTeamDriveACLs.py, GetSharedWithListOfUsersTeamDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Shared Drives (each drive's files, read as one of its organizers). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared with THESE USERS. |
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

### Shared Drive sharing with deleted users or groups

Ross Scroggs' GetTeamDriveDeletedPermissions.py, GetTeamDriveDeletedUsersACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Shared Drives (each drive's files, read as one of its organizers). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared with DELETED users or groups. |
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

### All Shared Drive file sharing

Ross Scroggs' GetTeamDriveFileACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Shared Drives (each drive's files, read as one of its organizers). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: ALL sharing (every permission except the owner). |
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

### Shared Drive guests - file access without drive membership

Ross Scroggs' GetTeamDriveGuestMembers.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Shared Drives (each drive's files, read as one of its organizers). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only). |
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

### Shared Drive sharing with suspended or archived users

Ross Scroggs' GetSuspendedUserSharedDriveACLs.py, GetTeamDriveSuspendedUsersACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Shared Drives (each drive's files, read as one of its organizers). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared with SUSPENDED or ARCHIVED users (they cannot open it any more). |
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

### Shared Drive files shared only with suspended or archived users

Ross Scroggs' GetSharedWithListOfDisabledUsersSharedDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Shared Drives (each drive's files, read as one of its organizers). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared ONLY with suspended or archived users (nobody active can open it but the owner). |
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

## Shared Drive members

### Members of every Shared Drive - one per row (CSV/Sheet)

The same task as in **Shared Drives**: [Members of every Shared Drive - one per row (CSV/Sheet)](Tasks-Shared-Drives#members-of-every-shared-drive---one-per-row-csvsheet).

### Shared Drive members outside your domains (CSV/Sheet)

The same task as in **Shared Drives**: [Shared Drive members outside your domains (CSV/Sheet)](Tasks-Shared-Drives#shared-drive-members-outside-your-domains-csvsheet).

### Shared Drive memberships of deleted users or groups (CSV/Sheet)

The same task as in **Shared Drives**: [Shared Drive memberships of deleted users or groups (CSV/Sheet)](Tasks-Shared-Drives#shared-drive-memberships-of-deleted-users-or-groups-csvsheet).

### Upgrade Shared Drive writers to content managers

Ross Scroggs' UpgradeWritersToContentManagers.py (GAM-Scripts) - GAM now does this itself: list the Contributors ('writers') of every Shared Drive, then change each to Content manager. This is 'Upgrade Shared Drive Contributors to Content managers'; nothing changes until you type UPGRADE, and the record file it saves puts them back.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| What to do | Yes | Choose: Make every Contributor a Content manager; Put them back as Contributors (from a record file). Starts as: Make every Contributor a Content manager. |
| Only Shared Drives whose name contains (optional) |  |  |
| Folder for the record file | Yes | Starts as: C:\\GAMExports. |
| Put back: the record file (SharedDrives-Contributors-...csv) |  | *Browse...* picks the file. |

### Shared Drive members by role

Ross Scroggs' GetTeamDriveMembersByRole.py (GAM-Scripts): GAM lists the members, GAMGUI puts each role in its own column (this also fixes two bugs that stopped the script: it looked drives up by the wrong name, and a domain member made it fail). This is 'Shared Drive members by role - one row per drive (CSV)'. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Only Shared Drives whose name contains (optional) |  |  |
| Members to list | Yes | Choose: Everyone (users, groups and domains); Users only; Groups only. Starts as: Everyone (users, groups and domains). |
| Only members in these domains, comma separated (optional) |  |  |
| Role names in the column headings | Yes | Choose: Google's names (Manager, Content manager, Contributor...); GAM / API names (organizer, fileOrganizer, writer...). Starts as: Google's names (Manager, Content manager, Contributor...). |
| Between the members in a cell | Yes | Choose: A space; A comma; A new line in the cell. Starts as: A space. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Shared Drive members with groups expanded

Ross Scroggs' ExpandSharedDriveGroupMembers.py and GetTeamDriveACLsExpandGroups.py (GAM-Scripts): GAM lists the drive members and the groups' members; GAMGUI puts each group's people in its place. This is 'Shared Drive members with groups expanded - CSV'. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Only Shared Drives whose name contains (optional) |  |  |
| Also keep the group's own row | Yes | Choose: No - only the people; Yes - the group row too. Starts as: No - only the people. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

## Shared Drive reports

### Shared Drive file counts and storage

Ross Scroggs' GetTeamDriveFileCounts.py, GetTeamDriveCountsSize.py, GetTeamDriveStorageInfo.py (GAM-Scripts) - GAM now does this itself: one command per Shared Drive, run as one of its organizers. This is 'Shared Drive reports', already set up for it. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Which report | Yes | Choose: File counts and storage used (size, as in the Admin console); The most recently changed file; Every file, with its folder path. Starts as: File counts and storage used (size, as in the Admin console). |
| Your own domains, comma separated (each drive is read as one of its organizers in them) | Yes |  |
| Only Shared Drives whose name contains (optional) |  |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### Shared Drive last changed file

Ross Scroggs' GetTeamDriveLastModified.py (GAM-Scripts) - GAM now does this itself: one command per Shared Drive, run as one of its organizers. This is 'Shared Drive reports', already set up for it. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Which report | Yes | Choose: File counts and storage used (size, as in the Admin console); The most recently changed file; Every file, with its folder path. Starts as: The most recently changed file. |
| Your own domains, comma separated (each drive is read as one of its organizers in them) | Yes |  |
| Only Shared Drives whose name contains (optional) |  |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### Shared Drive file lists

Ross Scroggs' GetTeamDriveFileLists.py (GAM-Scripts) - GAM now does this itself: one command per Shared Drive, run as one of its organizers. This is 'Shared Drive reports', already set up for it. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Which report | Yes | Choose: File counts and storage used (size, as in the Admin console); The most recently changed file; Every file, with its folder path. Starts as: Every file, with its folder path. |
| Your own domains, comma separated (each drive is read as one of its organizers in them) | Yes |  |
| Only Shared Drives whose name contains (optional) |  |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

## My Drive sharing

### My Drive files shared only with suspended or archived users

Ross Scroggs' GetSharedWithListOfDisabledUsersDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Users' My Drive (the files each user owns). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared ONLY with suspended or archived users (nobody active can open it but the owner). |
| Your own domains, comma separated (needed for Shared Drives and OUTSIDE) |  |  |
| With OUTSIDE: also find 'anyone with the link' / public files |  | Choose: Yes; No. Starts as: Yes. |
| For THESE domains / groups / users: comma separated |  |  |
| ... or a CSV file with them |  | *Browse...* picks the file. |
| Column in that CSV (blank = the first column) |  |  |
| Shared Drives: only drives whose name contains (optional) |  |  |
| Shared Drives: include sharing the files inherit from the drive / folder |  | Choose: No - only sharing set on the file itself; Yes - include inherited sharing. Starts as: No - only sharing set on the file itself. |
| My Drive: whose files |  | Choose: One user (or several, comma separated); An OU and its sub-OUs; A group's members; Everyone (all users). Starts as: Everyone (all users). |
| My Drive: the user(s) / OU / group |  | *Pick...* lists them. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### My Drive files shared with people who have no account here

Ross Scroggs' GetSharedWithNonAccountUsersDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Users' My Drive (the files each user owns). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared with people who have NO account here (outside people, deleted users). |
| Your own domains, comma separated (needed for Shared Drives and OUTSIDE) |  |  |
| With OUTSIDE: also find 'anyone with the link' / public files |  | Choose: Yes; No. Starts as: Yes. |
| For THESE domains / groups / users: comma separated |  |  |
| ... or a CSV file with them |  | *Browse...* picks the file. |
| Column in that CSV (blank = the first column) |  |  |
| Shared Drives: only drives whose name contains (optional) |  |  |
| Shared Drives: include sharing the files inherit from the drive / folder |  | Choose: No - only sharing set on the file itself; Yes - include inherited sharing. Starts as: No - only sharing set on the file itself. |
| My Drive: whose files |  | Choose: One user (or several, comma separated); An OU and its sub-OUs; A group's members; Everyone (all users). Starts as: Everyone (all users). |
| My Drive: the user(s) / OU / group |  | *Pick...* lists them. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### My Drive files shared outside your domains

Ross Scroggs' GetSharedExternallyDriveACLs.py, GetNonDomainDriveACLs.py, GetSharedOnlyExternallyDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Users' My Drive (the files each user owns). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared OUTSIDE your domains (people, groups, domains). |
| Your own domains, comma separated (needed for Shared Drives and OUTSIDE) |  |  |
| With OUTSIDE: also find 'anyone with the link' / public files |  | Choose: Yes; No. Starts as: Yes. |
| For THESE domains / groups / users: comma separated |  |  |
| ... or a CSV file with them |  | *Browse...* picks the file. |
| Column in that CSV (blank = the first column) |  |  |
| Shared Drives: only drives whose name contains (optional) |  |  |
| Shared Drives: include sharing the files inherit from the drive / folder |  | Choose: No - only sharing set on the file itself; Yes - include inherited sharing. Starts as: No - only sharing set on the file itself. |
| My Drive: whose files |  | Choose: One user (or several, comma separated); An OU and its sub-OUs; A group's members; Everyone (all users). Starts as: Everyone (all users). |
| My Drive: the user(s) / OU / group |  | *Pick...* lists them. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### My Drive files shared with anyone

Ross Scroggs' GetSharedWithAnyoneDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Users' My Drive (the files each user owns). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared with ANYONE (public on the web, or anyone with the link). |
| Your own domains, comma separated (needed for Shared Drives and OUTSIDE) |  |  |
| With OUTSIDE: also find 'anyone with the link' / public files |  | Choose: Yes; No. Starts as: Yes. |
| For THESE domains / groups / users: comma separated |  |  |
| ... or a CSV file with them |  | *Browse...* picks the file. |
| Column in that CSV (blank = the first column) |  |  |
| Shared Drives: only drives whose name contains (optional) |  |  |
| Shared Drives: include sharing the files inherit from the drive / folder |  | Choose: No - only sharing set on the file itself; Yes - include inherited sharing. Starts as: No - only sharing set on the file itself. |
| My Drive: whose files |  | Choose: One user (or several, comma separated); An OU and its sub-OUs; A group's members; Everyone (all users). Starts as: Everyone (all users). |
| My Drive: the user(s) / OU / group |  | *Pick...* lists them. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### My Drive files shared by link

Ross Scroggs' GetLinkSharedDriveACLs.py, GetTypeWithLinkDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Users' My Drive (the files each user owns). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared by LINK - anyone or a whole domain, with the link. |
| Your own domains, comma separated (needed for Shared Drives and OUTSIDE) |  |  |
| With OUTSIDE: also find 'anyone with the link' / public files |  | Choose: Yes; No. Starts as: Yes. |
| For THESE domains / groups / users: comma separated |  |  |
| ... or a CSV file with them |  | *Browse...* picks the file. |
| Column in that CSV (blank = the first column) |  |  |
| Shared Drives: only drives whose name contains (optional) |  |  |
| Shared Drives: include sharing the files inherit from the drive / folder |  | Choose: No - only sharing set on the file itself; Yes - include inherited sharing. Starts as: No - only sharing set on the file itself. |
| My Drive: whose files |  | Choose: One user (or several, comma separated); An OU and its sub-OUs; A group's members; Everyone (all users). Starts as: Everyone (all users). |
| My Drive: the user(s) / OU / group |  | *Pick...* lists them. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### My Drive files anyone or a domain can find

Ross Scroggs' GetAllowFileDiscoveryDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Users' My Drive (the files each user owns). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: FINDABLE - anyone or a whole domain can search for it. |
| Your own domains, comma separated (needed for Shared Drives and OUTSIDE) |  |  |
| With OUTSIDE: also find 'anyone with the link' / public files |  | Choose: Yes; No. Starts as: Yes. |
| For THESE domains / groups / users: comma separated |  |  |
| ... or a CSV file with them |  | *Browse...* picks the file. |
| Column in that CSV (blank = the first column) |  |  |
| Shared Drives: only drives whose name contains (optional) |  |  |
| Shared Drives: include sharing the files inherit from the drive / folder |  | Choose: No - only sharing set on the file itself; Yes - include inherited sharing. Starts as: No - only sharing set on the file itself. |
| My Drive: whose files |  | Choose: One user (or several, comma separated); An OU and its sub-OUs; A group's members; Everyone (all users). Starts as: Everyone (all users). |
| My Drive: the user(s) / OU / group |  | *Pick...* lists them. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### My Drive files shared with chosen domains

Ross Scroggs' GetSharedWithDomainDriveACLs.py, GetUserNonOwnerDomainDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Users' My Drive (the files each user owns). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared with THESE DOMAINS (the domain, or anyone in it). |
| Your own domains, comma separated (needed for Shared Drives and OUTSIDE) |  |  |
| With OUTSIDE: also find 'anyone with the link' / public files |  | Choose: Yes; No. Starts as: Yes. |
| For THESE domains / groups / users: comma separated |  |  |
| ... or a CSV file with them |  | *Browse...* picks the file. |
| Column in that CSV (blank = the first column) |  |  |
| Shared Drives: only drives whose name contains (optional) |  |  |
| Shared Drives: include sharing the files inherit from the drive / folder |  | Choose: No - only sharing set on the file itself; Yes - include inherited sharing. Starts as: No - only sharing set on the file itself. |
| My Drive: whose files |  | Choose: One user (or several, comma separated); An OU and its sub-OUs; A group's members; Everyone (all users). Starts as: One user (or several, comma separated). |
| My Drive: the user(s) / OU / group |  | *Pick...* lists them. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### My Drive files shared with chosen groups

Ross Scroggs' GetSharedWithGroupDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Users' My Drive (the files each user owns). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared with THESE GROUPS. |
| Your own domains, comma separated (needed for Shared Drives and OUTSIDE) |  |  |
| With OUTSIDE: also find 'anyone with the link' / public files |  | Choose: Yes; No. Starts as: Yes. |
| For THESE domains / groups / users: comma separated |  |  |
| ... or a CSV file with them |  | *Browse...* picks the file. |
| Column in that CSV (blank = the first column) |  |  |
| Shared Drives: only drives whose name contains (optional) |  |  |
| Shared Drives: include sharing the files inherit from the drive / folder |  | Choose: No - only sharing set on the file itself; Yes - include inherited sharing. Starts as: No - only sharing set on the file itself. |
| My Drive: whose files |  | Choose: One user (or several, comma separated); An OU and its sub-OUs; A group's members; Everyone (all users). Starts as: Everyone (all users). |
| My Drive: the user(s) / OU / group |  | *Pick...* lists them. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### My Drive files shared with chosen users (or a CSV list)

Ross Scroggs' GetSharedWithUserDriveACLs.py, GetSharedWithListOfUsersDriveACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Users' My Drive (the files each user owns). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared with THESE USERS. |
| Your own domains, comma separated (needed for Shared Drives and OUTSIDE) |  |  |
| With OUTSIDE: also find 'anyone with the link' / public files |  | Choose: Yes; No. Starts as: Yes. |
| For THESE domains / groups / users: comma separated |  |  |
| ... or a CSV file with them |  | *Browse...* picks the file. |
| Column in that CSV (blank = the first column) |  |  |
| Shared Drives: only drives whose name contains (optional) |  |  |
| Shared Drives: include sharing the files inherit from the drive / folder |  | Choose: No - only sharing set on the file itself; Yes - include inherited sharing. Starts as: No - only sharing set on the file itself. |
| My Drive: whose files |  | Choose: One user (or several, comma separated); An OU and its sub-OUs; A group's members; Everyone (all users). Starts as: Everyone (all users). |
| My Drive: the user(s) / OU / group |  | *Pick...* lists them. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### My Drive sharing with deleted users or groups

Ross Scroggs' GetSharedFileDeletedPermissions.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Users' My Drive (the files each user owns). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: Shared with DELETED users or groups. |
| Your own domains, comma separated (needed for Shared Drives and OUTSIDE) |  |  |
| With OUTSIDE: also find 'anyone with the link' / public files |  | Choose: Yes; No. Starts as: Yes. |
| For THESE domains / groups / users: comma separated |  |  |
| ... or a CSV file with them |  | *Browse...* picks the file. |
| Column in that CSV (blank = the first column) |  |  |
| Shared Drives: only drives whose name contains (optional) |  |  |
| Shared Drives: include sharing the files inherit from the drive / folder |  | Choose: No - only sharing set on the file itself; Yes - include inherited sharing. Starts as: No - only sharing set on the file itself. |
| My Drive: whose files |  | Choose: One user (or several, comma separated); An OU and its sub-OUs; A group's members; Everyone (all users). Starts as: Everyone (all users). |
| My Drive: the user(s) / OU / group |  | *Pick...* lists them. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### All My Drive file sharing (except the owner)

Ross Scroggs' GetSharedFilePermissions.py, GetUserNonOwnerDriveACLs.py, ShowUserNonOwnerDriveACLs.py, MakeOneItemPerRowACLs.py (GAM-Scripts) - GAM now does this itself with permission matching, so no Python is needed. This is Find sharing, already set up for it (change any box). Read-only; the report feeds 'Remove outside sharing listed in a report'.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Where to look | Yes | Choose: Shared Drives (each drive's files, read as one of its organizers); Users' My Drive (the files each user owns). Starts as: Users' My Drive (the files each user owns). |
| What to look for | Yes | Choose: Shared OUTSIDE your domains (people, groups, domains); Shared with ANYONE (public on the web, or anyone with the link); Public on the web - anyone can FIND it; Anyone WITH THE LINK (not findable); Shared by LINK - anyone or a whole domain, with the link; FINDABLE - anyone or a whole domain can search for it; Shared with THESE DOMAINS (the domain, or anyone in it); Shared with THESE GROUPS; Shared with THESE USERS; Shared with DELETED users or groups; ALL sharing (every permission except the owner); GUESTS - access to Shared Drive files WITHOUT being a member of the drive (Shared Drives only); Shared with SUSPENDED or ARCHIVED users (they cannot open it any more); Shared ONLY with suspended or archived users (nobody active can open it but the owner); and 1 more. Starts as: ALL sharing (every permission except the owner). |
| Your own domains, comma separated (needed for Shared Drives and OUTSIDE) |  |  |
| With OUTSIDE: also find 'anyone with the link' / public files |  | Choose: Yes; No. Starts as: Yes. |
| For THESE domains / groups / users: comma separated |  |  |
| ... or a CSV file with them |  | *Browse...* picks the file. |
| Column in that CSV (blank = the first column) |  |  |
| Shared Drives: only drives whose name contains (optional) |  |  |
| Shared Drives: include sharing the files inherit from the drive / folder |  | Choose: No - only sharing set on the file itself; Yes - include inherited sharing. Starts as: No - only sharing set on the file itself. |
| My Drive: whose files |  | Choose: One user (or several, comma separated); An OU and its sub-OUs; A group's members; Everyone (all users). Starts as: One user (or several, comma separated). |
| My Drive: the user(s) / OU / group |  | *Pick...* lists them. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

## My Drive file reports

### Files that are shared - one row per file (CSV/Sheet)

The same task as in **Drive**: [Files that are shared - one row per file (CSV/Sheet)](Tasks-Drive#files-that-are-shared---one-row-per-file-csvsheet).

### Files that are NOT shared with anyone (CSV/Sheet)

The same task as in **Drive**: [Files that are NOT shared with anyone (CSV/Sheet)](Tasks-Drive#files-that-are-not-shared-with-anyone-csvsheet).

### Sharing with folder paths - one row per permission (CSV/Sheet)

The same task as in **Drive**: [Sharing with folder paths - one row per permission (CSV/Sheet)](Tasks-Drive#sharing-with-folder-paths---one-row-per-permission-csvsheet).

### Who has access to each file (by type and role)

Ross Scroggs' GetSharedFilePermissionsTypeRoleLists.py (GAM-Scripts): GAM lists each file's sharing, GAMGUI groups it by type and role. This is 'Who has access to each file - one row per file (CSV)'. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Whose files | Yes | Choose: One user (or several, comma separated); An OU and its sub-OUs; A group's members; Everyone (all users). Starts as: One user (or several, comma separated). |
| The user(s) / OU / group |  | *Pick...* lists them. |
| Also count them | Yes | Choose: No; Yes - a count column for each list. Starts as: No. |
| Between the names in a cell | Yes | Choose: A space; A comma; A new line in the cell. Starts as: A space. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
| Speed: parallel threads (blank = config default) |  |  |

### Duplicate files (find, trash, put back)

Ross Scroggs' DeleteDuplicateFiles.py (GAM-Scripts), made safer: copies go to the trash (not deleted) and can be put back. This is 'Duplicate files in My Drive - find, trash, put back (workflow)'.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| What to do | Yes | Choose: Find them (read-only report); Move the copies listed in a report to the TRASH; Put them back (untrash the files in a report). Starts as: Find them (read-only report). |
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Folders too | Yes | Choose: No - files only; Yes - folders as well. Starts as: No - files only. |
| Folder for the report | Yes | Starts as: C:\\GAMExports. |
| Trash / put back: the report file (MyDrive-DuplicateFiles-...csv) |  | *Browse...* picks the file. |

### Files created per day by type

Ross Scroggs' GetDailyMimeTypeCreations.py (GAM-Scripts): GAM lists, GAMGUI counts. This is 'Files created per day, by type (CSV)'. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### User and group file access counts

Ross Scroggs' GetUserGroupAccessCounts.py (GAM-Scripts): GAM lists, GAMGUI counts. This is 'Who appears on the most files - users and groups (CSV)'. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

## Groups

### Empty groups - no members, managers or owners (CSV/Sheet)

The same task as in **Groups**: [Empty groups - no members, managers or owners (CSV/Sheet)](Tasks-Groups#empty-groups---no-members-managers-or-owners-csvsheet).

### Groups a user owns (CSV/Sheet)

The same task as in **Groups**: [Groups a user owns (CSV/Sheet)](Tasks-Groups#groups-a-user-owns-csvsheet).

### Every user with their groups - one row per user (CSV/Sheet)

The same task as in **Groups**: [Every user with their groups - one row per user (CSV/Sheet)](Tasks-Groups#every-user-with-their-groups---one-row-per-user-csvsheet).

### Users who are in no group at all (CSV/Sheet)

The same task as in **Groups**: [Users who are in no group at all (CSV/Sheet)](Tasks-Groups#users-who-are-in-no-group-at-all-csvsheet).

### Users who are in many groups (CSV/Sheet)

The same task as in **Groups**: [Users who are in many groups (CSV/Sheet)](Tasks-Groups#users-who-are-in-many-groups-csvsheet).

### Users' groups and the groups above them (CSV/Sheet)

The same task as in **Groups**: [Users' groups and the groups above them (CSV/Sheet)](Tasks-Groups#users-groups-and-the-groups-above-them-csvsheet).

### Group members outside your domains - one per row (CSV/Sheet)

The same task as in **Groups**: [Group members outside your domains - one per row (CSV/Sheet)](Tasks-Groups#group-members-outside-your-domains---one-per-row-csvsheet).

### Groups with ONLY outside members (CSV/Sheet)

The same task as in **Groups**: [Groups with ONLY outside members (CSV/Sheet)](Tasks-Groups#groups-with-only-outside-members-csvsheet).

### How many users and groups are in each group (CSV/Sheet)

The same task as in **Groups**: [How many users and groups are in each group (CSV/Sheet)](Tasks-Groups#how-many-users-and-groups-are-in-each-group-csvsheet).

### How many groups a domain has

The same task as in **Groups**: [How many groups a domain has](Tasks-Groups#how-many-groups-a-domain-has).

### Users not in a group / OU vs group membership

Ross Scroggs' CheckMembership.py, GetUsersNotInGroup.py and CheckOUGroupMembership.py (GAM-Scripts): GAM lists both, GAMGUI compares. This is 'Compare users (an OU, a query...) with a group's members (CSV)'. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Group(s) - one email, or several comma separated | Yes |  |
| People in groups inside the group | Yes | Choose: Count them as members (recommended); Only direct members. Starts as: Count them as members (recommended). |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Last message sent to each group

Ross Scroggs' GetLastGroupEmail.py (GAM-Scripts). This is 'Last message sent to each group - find unused groups (CSV)'. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Which groups | Yes | Choose: These groups (comma separated); A CSV column of group emails (file:column); Every group (slow - every member of every group is checked). |
| Group email(s), comma separated - or the CSV file:column |  | *Pick...* lists them. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

## Users, licenses &amp; counts

### Sharing counts per user - inside vs outside your domains (CSV/Sheet)

The same task as in **Drive**: [Sharing counts per user - inside vs outside your domains (CSV/Sheet)](Tasks-Drive#sharing-counts-per-user---inside-vs-outside-your-domains-csvsheet).

### Licenses held by a set of users (CSV/Sheet)

The same task as in **Licenses**: [Licenses held by a set of users (CSV/Sheet)](Tasks-Licenses#licenses-held-by-a-set-of-users-csvsheet).

### Users and Chromebooks per OU

Ross Scroggs' GetOrgUnitUserCounts.py, GetOrgUnitCrOSCounts.py and GetOrgUnitUserCrOSCounts.py (GAM-Scripts): GAM lists the OUs, users and Chromebooks, GAMGUI counts them. This is 'Users and Chromebooks per OU - counts (CSV)'. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Count | Yes | Choose: Users and Chromebooks; Users only; Chromebooks only. Starts as: Users and Chromebooks. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

## Gmail

### Gmail filters forwarding outside your domains

Ross Scroggs' GetNonDomainFilterForwards.py (GAM-Scripts): GAM lists the filters, GAMGUI keeps the ones forwarding outside. This is 'Gmail filters that forward mail outside your domains (workflow)'.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| What to do | Yes | Choose: Find them (read-only report); Delete the filters listed in a report (DESTRUCTIVE). Starts as: Find them (read-only report). |
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Your own domains, comma separated (forwards to these are fine) |  |  |
| Folder for the report | Yes | Starts as: C:\\GAMExports. |
| Delete: the report file (Gmail-OutsideForwardFilters-...csv) |  | *Browse...* picks the file. |

### Messages per sender

Ross Scroggs' CountFroms.py (GAM-Scripts): GAM lists the senders, GAMGUI counts them. This is 'Who sends the most mail - messages per sender (CSV)'. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Which messages (Gmail search) | Yes | Starts as: in:inbox. |
| Most messages to read per mailbox (blank = all that match) |  | Starts as: 5000. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

## Calendar

### Delete a user's own future events (DESTRUCTIVE)

The same task as in **Calendars**: [Delete a user's own future events (DESTRUCTIVE)](Tasks-Calendars#delete-a-users-own-future-events-destructive).

### Remove a person from future events (DESTRUCTIVE)

The same task as in **Calendars**: [Remove a person from future events (DESTRUCTIVE)](Tasks-Calendars#remove-a-person-from-future-events-destructive).

### Events with one attendee per row

Ross Scroggs' MakeOneAttendeePerRowEvents.py (GAM-Scripts). This is 'Calendar events - one attendee per row (CSV)'. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Calendar (primary, or a calendar ID) | Yes | Starts as: primary. |
| From (now, or a date like 2026-09-01) | Yes | Starts as: now. |
| Until (blank = no end, or a date like 2027-06-01) |  |  |
| Only attendees in these domains (blank = every attendee) |  |  |
| Only these attendees, comma separated (blank = every attendee) |  |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

## Chrome &amp; Classroom

### Chrome browser extension report

Ross Scroggs' BrowserExtensions.py (GAM-Scripts): GAM lists the browsers, GAMGUI makes one row per extension. This is 'Chrome extensions on managed browsers - which machines have each (CSV)'. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Browsers in OU (blank = every managed browser) |  | *Pick...* lists them. |
| Which extensions | Yes | Choose: Every extension; Not installed by policy (users added them, or sideloaded); Sideloaded / developer installs only. |
| Rows | Yes | Choose: One row per extension; One row per extension version. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Guardians with student emails (CSV/Sheet)

Classroom guardians with each student's email address next to the student ID. Was Ross Scroggs' GetGuardianStudentEmails.py (GAM-Scripts) - GAM does it now (showstudentemails). Same as Classroom &gt; List guardians.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Show | Yes | Choose: Accepted guardians and pending invitations; Accepted guardians only; Pending invitations only. |

```
gam print guardians <Show> showstudentemails [todrive]
```

## Clean-up (contacts, vacation, Sheets)

### Delete old contacts

Ross Scroggs' DeleteOldContacts.py (GAM-Scripts). This is 'Remove old addresses from users' contacts - find, delete (workflow)'.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| What to do | Yes | Choose: Find them (read-only report); Delete the contacts listed in a report (DESTRUCTIVE). |
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Old addresses come from | Yes | Choose: Users in an OU (e.g. staff who left); A CSV column of addresses (file:column); These addresses (comma separated). |
| OU path / file:column / addresses (for Find) |  |  |
| Report file (for Delete - the Old-Contacts-...csv) |  | *Browse...* picks the file. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Convert vacation messages to HTML

Ross Scroggs' UpdateVacationToHTML.py (GAM-Scripts). This is 'Plain-text vacation replies to HTML - find, convert, put back (workflow)'.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| What to do | Yes | Choose: Find plain-text replies (read-only report); Convert the replies listed in a report to HTML; Put the original plain text back (same report). |
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Which replies (for Find) | Yes | Choose: Only replies that are switched on; Every saved reply, on or off. |
| Report file (for Convert / Put back - the Vacation-PlainText-...csv) |  | *Browse...* picks the file. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Delete / copy protected ranges in Sheets

Ross Scroggs' DeleteProtectedRanges.py and ExtractProtectedRanges.py (GAM-Scripts). This is 'Protected ranges in Google Sheets - find, remove, put back, copy editors (workflow)'.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| What to do | Yes | Choose: Find protected ranges (read-only report); Remove the ranges listed in a report (DESTRUCTIVE); Put the removed ranges back (same report); Copy protected-range editors from a Sheet to its copy. |
| Sheets' owner (email) |  | *Pick...* lists them. |
| Sheet ID or link (Find: blank = every Sheet they own; Copy: the original) |  |  |
| The copy's ID or link (Copy editors only) |  |  |
| Report file (for Remove / Put back - the Sheet-ProtectedRanges-...csv) |  | *Browse...* picks the file. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

## CSV tools

### CSV - join two files on a column (MergeUserData / AppendUserData / MergeGroupInfoMembers)

Ross Scroggs' MergeUserData.py / AppendUserData.py / MergeGroupInfoMembers.py (GAM-Scripts), done by GAMGUI. Adds the columns of a second CSV file to each row of the first, matching a column (e.g. email) - like VLOOKUP. A name the first file already has gets '.file2'. Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Column (as in its header row) | Yes |  |
| Second CSV file | Yes | *Browse...* picks the file. |
| Matching column in the second file (blank = same name) |  |  |
| Columns to add from the second file (comma separated, blank = all) |  |  |
| Rows of the first file with no match | Yes | Choose: Keep them (added columns blank); Leave them out. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV - add each user's OU (by an email column) (AddOrgUnit)

Ross Scroggs' AddOrgUnit.py (GAM-Scripts), done by GAMGUI. Adds orgUnitPath to every row of a CSV, looked up from its email column (GAM lists every user's OU first - read-only). Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Column holding the user email addresses | Yes | Starts as: email. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV - add Chromebook device IDs (by a serial number column) (AddCrosIDfromSN)

Ross Scroggs' AddCrosIDfromSN.py (GAM-Scripts), done by GAMGUI. Adds deviceId to every row of a CSV of Chromebook serial numbers (GAM lists every Chromebook's serial first - read-only), so later commands can use the ID directly - much quicker on many devices. Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Column holding the serial numbers | Yes | Starts as: serialNumber. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV - combine rows - one row per key, values joined (CSVKMD / CombineKeyValues / CombineCourseParticipants)

Ross Scroggs' CSVKMD.py / CombineKeyValues.py / CombineCourseParticipants.py (GAM-Scripts), done by GAMGUI. One row per value of a key column with all its values from another column joined - e.g. one row per course with all its students, ready for a bulk command. Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Key column - one row per value of it | Yes |  |
| Values column - its values are joined | Yes |  |
| Other columns to keep from each key's first row (comma separated) |  |  |
| Join the values with | Yes | Choose: Spaces (what GAM's csvkmd / \~\~ lists expect); Commas; Semicolons. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV - count rows per value (CountKeyValues)

Ross Scroggs' CountKeyValues.py (GAM-Scripts), done by GAMGUI. How many rows hold each value of a column, most first. Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Column (as in its header row) | Yes |  |
| Show values found at least this many times | Yes | Starts as: 1. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV - count rows (CountCSVRows)

Ross Scroggs' CountCSVRows.py (GAM-Scripts), done by GAMGUI. How many data rows a CSV file has (the header row not counted).

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |

### CSV - remove duplicate rows (by a column) (DeleteDuplicateRows)

Ross Scroggs' DeleteDuplicateRows.py (GAM-Scripts), done by GAMGUI. Keeps the first row for each value of a column and leaves out the rest. Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Column (as in its header row) | Yes |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV - values found in every file (e.g. emails) (FindCommonEmails)

Ross Scroggs' FindCommonEmails.py (GAM-Scripts), done by GAMGUI. The values of a column that appear in ALL the files - e.g. users found in several report CSVs. Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV files, separated by ; (2 or more) | Yes |  |
| Column to compare (the same name in every file) | Yes | Starts as: email. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV - JSON column to a .json file (ConvertCSVtoJSON)

Ross Scroggs' ConvertCSVtoJSON.py (GAM-Scripts), done by GAMGUI. Writes the JSON column of a CSV made with formatjson as one .json file (a list of the objects). Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| JSON column | Yes | Starts as: JSON. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV - one row per numbered item (e.g. parents.0, parents.1) (MakeOneParentPerRow)

Ross Scroggs' MakeOneParentPerRow.py (GAM-Scripts), done by GAMGUI. Turns numbered columns (parents.0.id, parents.1.id...) into one row per item with a single parents.id column. Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Numbered columns' name, e.g. parents for parents.0.id, parents.1.id | Yes |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
