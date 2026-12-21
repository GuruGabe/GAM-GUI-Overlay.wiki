Groups, their members, who can post, their settings and clean-up reports.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Group reports &amp; clean-up (from Ross Scroggs' scripts)**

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
- [Compare users (an OU, a query...) with a group's members (CSV)](#compare-users-an-ou-a-query-with-a-groups-members-csv)
- [Last message sent to each group - find unused groups (CSV)](#last-message-sent-to-each-group---find-unused-groups-csv)

**Create &amp; change groups**

- [Create group](#create-group)
- [Update group name / description / email](#update-group-name--description--email)
- [Update group settings (advanced)](#update-group-settings-advanced)
- [Group info](#group-info)
- [Delete group (DESTRUCTIVE)](#delete-group-destructive)

**Members**

- [Add member](#add-member)
- [Change member role](#change-member-role)
- [Remove member](#remove-member)
- [Add a member who expires on a date](#add-a-member-who-expires-on-a-date)
- [Remove ALL members (DESTRUCTIVE)](#remove-all-members-destructive)

**Who is in a group? (look up &amp; export)**

- [List members](#list-members)
- [List EVERYONE in a group, including nested groups - CSV/Sheet](#list-everyone-in-a-group-including-nested-groups---csvsheet)
- [List members by ROLE (one or more groups) - CSV/Sheet](#list-members-by-role-one-or-more-groups---csvsheet)
- [List group members with expirations - CSV/Sheet](#list-group-members-with-expirations---csvsheet)
- [Show a group's nested tree (sub-groups) - CSV/Sheet](#show-a-groups-nested-tree-sub-groups---csvsheet)
- [Is a user in a group? (check membership)](#is-a-user-in-a-group-check-membership)
- [A user's membership details in a group](#a-users-membership-details-in-a-group)
- [What groups is a user in? (their memberships) - CSV/Sheet](#what-groups-is-a-user-in-their-memberships---csvsheet)
- [Export all groups](#export-all-groups)
- [Export all groups + members](#export-all-groups--members)

**Sync members (exact match)**

- [Sync group from OU (DESTRUCTIVE)](#sync-group-from-ou-destructive)
- [Sync group members from a CSV (DESTRUCTIVE)](#sync-group-members-from-a-csv-destructive)
- [Sync a user's groups - exact list (DESTRUCTIVE)](#sync-a-users-groups---exact-list-destructive)

**Bulk changes**

- [BULK: add members to a group (from a group / OU / CSV) - adds only](#bulk-add-members-to-a-group-from-a-group--ou--csv---adds-only)
- [BULK: remove members from a group (from a group / OU / CSV) (DESTRUCTIVE)](#bulk-remove-members-from-a-group-from-a-group--ou--csv-destructive)
- [BULK: add ONE user to MANY groups (from a CSV of groups)](#bulk-add-one-user-to-many-groups-from-a-csv-of-groups)
- [BULK: remove ONE user from MANY groups (from a CSV of groups) (DESTRUCTIVE)](#bulk-remove-one-user-from-many-groups-from-a-csv-of-groups-destructive)
- [BULK: create groups from a CSV](#bulk-create-groups-from-a-csv)
- [BULK: delete groups from a CSV (DESTRUCTIVE)](#bulk-delete-groups-from-a-csv-destructive)

**Outside (external) members**

- [Let a group have outside (external) members](#let-a-group-have-outside-external-members)
- [Block outside (external) members in a group](#block-outside-external-members-in-a-group)

**Who can post to a group**

- [Who can post to a group? (one group)](#who-can-post-to-a-group-one-group)
- [Who can post - every group - CSV/Sheet](#who-can-post---every-group---csvsheet)
- [Change who can post to a group](#change-who-can-post-to-a-group)
- [BULK: change who can post - from a CSV](#bulk-change-who-can-post---from-a-csv)
- [BULK: change who can post - from a Google Sheet](#bulk-change-who-can-post---from-a-google-sheet)

**Group settings (join, see, contact, find, post)**

- [Group settings - one group (join, see, contact, find, post)](#group-settings---one-group-join-see-contact-find-post)
- [Group settings - every group - CSV/Sheet](#group-settings---every-group---csvsheet)
- [Change a group's settings](#change-a-groups-settings)
- [BULK: change group settings - from a CSV](#bulk-change-group-settings---from-a-csv)
- [BULK: change group settings - from a Google Sheet](#bulk-change-group-settings---from-a-google-sheet)

**Security, dynamic &amp; locked groups**

- [Create a security group](#create-a-security-group)
- [Make an existing group a security group (DESTRUCTIVE)](#make-an-existing-group-a-security-group-destructive)
- [Create a dynamic group (members by query)](#create-a-dynamic-group-members-by-query)
- [Lock or unlock a group](#lock-or-unlock-a-group)
- [Group info (Cloud Identity view)](#group-info-cloud-identity-view)
- [List groups with Cloud Identity details - CSV/Sheet](#list-groups-with-cloud-identity-details---csvsheet)

---

## Group reports &amp; clean-up (from Ross Scroggs' scripts)

### Empty groups - no members, managers or owners (CSV/Sheet)

Every group with nobody in it - candidates for clean-up. Was Ross Scroggs' GetEmptyGroups.py (GAM-Scripts) - GAM does it now.

Only reads - Results to screen, Google Sheet or CSV.

```
gam config csv_output_row_filter TotalCount:count=0 print groups memberscount managerscount ownerscount totalcount [todrive]
```

### Groups a user owns (CSV/Sheet)

Every group the person is an OWNER of - e.g. before they leave. Was Ross Scroggs' GetGroupsOwnedByUser.py (GAM-Scripts) - GAM does it now.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes |  |

```
gam print groups showownedby <User email> [todrive]
```

### Every user with their groups - one row per user (CSV/Sheet)

Each user and the groups they belong to (with a count). Optionally only the users a search finds, e.g. orgUnitPath='/Staff'. Was Ross Scroggs' ConvertGroupUsersToUserGroups.py (GAM-Scripts) - GAM does it now.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Only users matching (optional) e.g. orgUnitPath='/Staff' |  |  |

```
gam print users [query <Only users matching>] groups [todrive]
```

### Users who are in no group at all (CSV/Sheet)

Users who belong to no group - often missed when groups give access to Drive, sites or mail lists. Was Ross Scroggs' GetUsersNoGroups.py (GAM-Scripts) - GAM does it now.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Only users matching (optional) e.g. orgUnitPath='/Staff' |  |  |

```
gam config csv_output_row_filter GroupsCount:count=0 print users [query <Only users matching>] groups [todrive]
```

### Users who are in many groups (CSV/Sheet)

Users who belong to at least the number of groups you pick. Was Ross Scroggs' GetUsersGroupCounts.py (GAM-Scripts) - GAM does it now.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| At least | Yes | Choose: 5 groups or more; 10 groups or more; 20 groups or more; 50 groups or more. Starts as: 10 groups or more. |
| Only users matching (optional) e.g. orgUnitPath='/Staff' |  |  |

```
gam config csv_output_row_filter <At least> print users [query <Only users matching>] groups [todrive]
```

### Users' groups and the groups above them (CSV/Sheet)

For each user: every group they are in AND the groups those groups are in (the whole chain up). Was Ross Scroggs' ConvertGroupUsersToUserGroupParents.py (GAM-Scripts) - GAM does it now.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |

```
gam <the target you chose> print grouptree [todrive]
```

### Group members outside your domains - one per row (CSV/Sheet)

Every member, manager and owner of any group whose address is NOT in your domains. Was Ross Scroggs' GetGroupsWithExternalMembers.py (GAM-Scripts) - GAM does it now.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Your own domains, comma separated | Yes |  |

```
gam print group-members external internaldomains <Your own domains> fields email,type,role [todrive]
```

### Groups with ONLY outside members (CSV/Sheet)

Groups where every member, manager and owner is outside your domains - nobody of yours is in them. Was Ross Scroggs' GetGroupsWithOnlyExternalMembers.py (GAM-Scripts) - GAM does it now.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Your own domains, comma separated | Yes |  |

```
gam config csv_output_row_filter 'TotalInternalCount:count=0','TotalExternalCount:count>0' print groups internal external internaldomains <Your own domains> memberscount managerscount ownerscount totalcount [todrive]
```

### How many users and groups are in each group (CSV/Sheet)

For every group: how many of its members are users, groups, or 'everyone in the organization'. Was Ross Scroggs' GetGroupTypeCounts.py (GAM-Scripts) - GAM does it now.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print groups memberscount showmembertypes [todrive]
```

### How many groups a domain has

Counts the groups in one of your domains. Was Ross Scroggs' CountGroupsByDomain.py (GAM-Scripts) - GAM does it now.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Domain | Yes |  |

```
gam print groups domain <Domain> showitemcountonly
```

### Compare users (an OU, a query...) with a group's members (CSV)

Who is in the users you pick (an OU, a query, a CSV...) but NOT in the group, and who is in the group but NOT in those users - e.g. staff missing from the staff list, or people still on it who left the OU. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Group(s) - one email, or several comma separated | Yes |  |
| People in groups inside the group | Yes | Choose: Count them as members (recommended); Only direct members. Starts as: Count them as members (recommended). |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Last message sent to each group - find unused groups (CSV)

For each group: the newest message that came through it, who sent it and how many days ago - groups nobody uses come first. Google keeps no 'last post' date, so GAM looks in the members' mailboxes (newest message only): slow for big groups. Messages sent Bcc to a group are not seen. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Which groups | Yes | Choose: These groups (comma separated); A CSV column of group emails (file:column); Every group (slow - every member of every group is checked). |
| Group email(s), comma separated - or the CSV file:column |  | *Pick...* lists them. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

## Create &amp; change groups

### Create group

Creates a Google Group (mailing list / access list).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes |  |
| Display name (optional) |  |  |
| Description (optional) |  |  |

```
gam create group <Group email> [name <Display name>] [description <Description>]
```

### Update group name / description / email

Renames a group, changes its description, or changes its email address. Leave a field blank to leave it unchanged.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| New display name (optional) |  |  |
| New description (optional) |  |  |
| New group email (optional) |  |  |

```
gam update group <Group email> [name <New display name>] [description <New description>] [email <New group email>]
```

### Update group settings (advanced)

Changes access/posting settings. Type settings in the box, e.g. whocanpostmessage ALL\_MEMBERS\_CAN\_POST \| whocanjoin INVITED\_CAN\_JOIN \| whocanviewgroup ALL\_MEMBERS\_CAN\_VIEW \| allowexternalmembers true. See the GAM wiki 'Group Settings' page for all settings. For the everyday ones (who can join, see, contact, find, post) use 'Change a group's settings' - it has plain-word choices.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| Settings to change |  |  |

```
gam update group <Group email>
```

### Group info

Shows a group's settings, aliases, and member counts.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |

```
gam info group <Group email>
```

### Delete group (DESTRUCTIVE)

Deletes the group itself. Member accounts are not affected. Undo: none in GAM - export its members first (List members) if you may need to recreate it.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |

```
gam delete group <Group email>
```

## Members

### Add member

Adds one address to a group with the chosen role.

Makes a change - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| Role | Yes | Choose: Member; Manager (can manage the members); Owner (full control of the group). Starts as: Member. |
| Member email | Yes | *Pick...* lists them. |

```
gam update group <Group email> add <Role> <Member email>
```

### Change member role

Changes an existing member's role (member / manager / owner).

Makes a change - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| New role | Yes | Choose: Member; Manager (can manage the members); Owner (full control of the group). Starts as: Member. |
| Member email | Yes | *Pick...* lists them. |

```
gam update group <Group email> update <New role> <Member email>
```

### Remove member

Removes one address from a group. Undo: add them back (Add member).

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| Member email | Yes | *Pick...* lists them. |

```
gam update group <Group email> delete member <Member email>
```

### Add a member who expires on a date

Adds a user to a group with an expiration - they are removed automatically at that time (e.g. a contractor or a substitute). Enter the date and time in your local time; GAMGUI converts it to UTC for Google. Leave the time blank for midnight at the start of that date.

Makes a change - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| User email | Yes | *Pick...* lists them. |
| Remove them on - date (YYYY-MM-DD or MM-DD-YYYY) | Yes |  |
| Remove them at - time, your local time (optional, e.g. 17:30 or 5:30 PM; blank = midnight) |  |  |

```
gam update cigroups <Group email> add member expire <date and time> user <User email>
```

### Remove ALL members (DESTRUCTIVE)

Empties the group: removes every member, manager, and owner. The group itself remains. Undo: none in GAM - export the members first (List members) if you may need to put them back.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |

```
gam update group <Group email> clear member manager owner
```

## Who is in a group? (look up &amp; export)

### List members

Shows the full roster of a group (all roles). Choose Screen, a Google Sheet, or a CSV file to export it.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |

```
gam print group-members group <Group email> [todrive]
```

### List EVERYONE in a group, including nested groups - CSV/Sheet

Opens up every group inside the group (and groups inside those) and lists the result. Choose People to see every person who gets the group's email or access, or Nested groups to see every group inside it - including EMPTY groups, which the people list cannot show.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| Show | Yes | Choose: People (everyone, through all nested groups); Nested groups only (even empty ones); People and nested groups. Starts as: People (everyone, through all nested groups). |
| A person in two sub-groups |  | Choose: List them once; List them once per sub-group. Starts as: List them once. |

```
gam print group-members group <Group email> recursive [<A person in two sub-groups>] [types <Show>] [todrive]
```

### List members by ROLE (one or more groups) - CSV/Sheet

Lists the members of ONE group or SEVERAL groups (comma separated), filtered to the role(s) you pick: just Members, just Managers, just Owners, or a combination. The output has a 'group' column and a 'role' column so you can tell which group each person is in and what they are. Send it to the screen, a Google Sheet, or a CSV file.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Group(s) - one email, or several comma separated | Yes |  |
| Which role(s) | Yes | Choose: Members only; Managers only; Owners only; Members + Managers; Managers + Owners; Everyone (all roles). |

```
gam print group-members select <Group(s)> roles <Which role(s)> [todrive]
```

### List group members with expirations - CSV/Sheet

Prints a group's members through the Cloud Identity API, including when each membership expires.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |

```
gam print cigroup-members cigroup <Group email> [todrive]
```

### Show a group's nested tree (sub-groups) - CSV/Sheet

Shows a group's full tree: the groups nested inside it (and inside those), so you can see the whole membership hierarchy. Give one group or several (comma separated).

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Group(s) - one email, or several comma separated | Yes |  |

```
gam print grouptree <Group(s)> [todrive]
```

### Is a user in a group? (check membership)

Checks whether a user belongs to one or more groups (comma separated), optionally counting membership through nested groups.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Group(s), comma separated | Yes |  |
| Count membership through nested groups? |  | Choose: No; Yes. |

```
gam user <User email> check groups [<Count membership through nested groups?>] <Group(s)>
```

### A user's membership details in a group

Shows a user's role and email-delivery setting in a group.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Group email | Yes | *Pick...* lists them. |

```
gam user <User email> info member <Group email>
```

### What groups is a user in? (their memberships) - CSV/Sheet

Lists every group ONE user belongs to (and their role in each) - the everyday help-desk lookup of a person's group memberships. Send it to the screen, a Google Sheet, or a CSV.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print groups [todrive]
```

### Export all groups

Prints every group in the domain.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print groups [todrive]
```

### Export all groups + members

Prints every group WITH its members, managers, and owners.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Split members into users / groups (optional, GAM 7.46.09+) |  | Choose: No; Yes - separate user and group members. Starts as: No. |

```
gam print groups roles members,managers,owners [<Split members into users / groups>] [todrive]
```

## Sync members (exact match)

### Sync group from OU (DESTRUCTIVE)

Makes group membership EXACTLY match the users in an OU tree: missing users are added and anyone else is REMOVED from the group. Undo: none in GAM - export the members first (List members) if you may need to put them back.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| OU path e.g. /Staff/Building1 | Yes | *Pick...* lists them. |

```
gam update group <Group email> sync member notsuspended ous_and_children <OU path>
```

### Sync group members from a CSV (DESTRUCTIVE)

Makes a group's membership EXACTLY match a CSV list of email addresses: anyone in the CSV who is missing is ADDED, and anyone in the group who is NOT in the CSV is REMOVED. The CSV needs an email column. TEST first - it removes members who are not in your list. Undo: none in GAM - export the members first (List members) if you may need to put them back.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| CSV file of member emails | Yes | *Browse...* picks the file. |
| Column name holding the email | Yes | Starts as: email. |

```
gam update group <Group email> sync member csvfile <CSV file of member emails>:<Column name holding the email>
```

### Sync a user's groups - exact list (DESTRUCTIVE)

Makes a user's group memberships EXACTLY match the groups you list (comma separated), with the role you pick: missing groups are joined and the user is REMOVED from every other group. Limit it to one domain's groups with the optional domain box. Undo: none in GAM - list their groups first (What groups is a user in?) if you may need to put them back.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Role in these groups | Yes | Choose: Member; Manager; Owner. |
| Groups, comma separated | Yes |  |
| Only touch groups in this domain (optional) |  |  |

```
gam user <User email> sync groups [domain <Only touch groups in this domain>] <Role in these groups> <Groups>
```

## Bulk changes

### BULK: add members to a group (from a group / OU / CSV) - adds only

Adds many members to ONE group in a single pass, WITHOUT removing anyone already in it (unlike Sync). Pick the role, then enter the source of members. Good for topping up a distribution list from a class OU or group.

Makes a change - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| Add them as | Yes | Choose: Members; Managers; Owners. |
| Source - email / group &lt;email&gt; / ou &lt;path&gt; / csvfile &lt;file&gt;:&lt;col&gt; | Yes |  |

```
gam update group <Group email> add <Add them as>
```

### BULK: remove members from a group (from a group / OU / CSV) (DESTRUCTIVE)

Removes many members from ONE group in a single pass. Enter the source of members to remove (an email, a group, an OU, or a CSV column). Leave the role as 'Any role' to remove them no matter what role they hold. Undo: add them back (BULK: add members to a group) with the same source.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| Remove from role |  | Choose: Any role; Members; Managers; Owners. |
| Source - email / group &lt;email&gt; / ou &lt;path&gt; / csvfile &lt;file&gt;:&lt;col&gt; | Yes |  |

```
gam update group <Group email> remove [<Remove from role>]
```

### BULK: add ONE user to MANY groups (from a CSV of groups)

Adds a single person to every group listed in a CSV column - e.g. dropping a new staff member into all their distribution lists at once.

Makes a change - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| CSV file of group emails | Yes | *Browse...* picks the file. |
| Column name holding the group emails | Yes | Starts as: group. |
| Add them as | Yes | Choose: Members; Managers; Owners. |
| User to add | Yes | *Pick...* lists them. |

```
gam update groups csvfile <CSV file of group emails>:<Column name holding the group emails> add <Add them as> <User to add>
```

### BULK: remove ONE user from MANY groups (from a CSV of groups) (DESTRUCTIVE)

Removes a single person from every group listed in a CSV column - e.g. pulling a departing staff member out of all their lists at once. Leave the role as 'Any role' to remove them regardless of the role they hold. Undo: BULK: add ONE user to MANY groups with the same CSV.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| CSV file of group emails | Yes | *Browse...* picks the file. |
| Column name holding the group emails | Yes | Starts as: group. |
| Remove from role |  | Choose: Any role; Members; Managers; Owners. |
| User to remove | Yes | *Pick...* lists them. |

```
gam update groups csvfile <CSV file of group emails>:<Column name holding the group emails> remove [<Remove from role>] <User to remove>
```

### BULK: create groups from a CSV

Creates many groups in ONE pass from a CSV - e.g. a distribution list per grade or class at the start of the year. The CSV needs a group-email column and (optionally) a name column; column names are case-sensitive.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Group-email column header | Yes | Starts as: Email. |
| Group-name column header | Yes | Starts as: Name. |

```
gam csv <CSV file> gam create group ~<Group-email column header> name ~<Group-name column header>
```

### BULK: delete groups from a CSV (DESTRUCTIVE)

Deletes every group listed in a CSV column in ONE pass. This cannot be undone - the groups and their membership lists are gone. TEST your CSV first.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| CSV file of group emails | Yes | *Browse...* picks the file. |
| Column name holding the group emails | Yes | Starts as: group. |

```
gam delete groups csvfile <CSV file of group emails>:<Column name holding the group emails>
```

## Outside (external) members

### Let a group have outside (external) members

Allows people outside your organization in a group, and says who may add them: the group's own owners/managers, or only Workspace admins. 'Who can add or remove members' sets which of the group's people can manage membership (Owners only = what Ross Scroggs suggests for letting group owners add outsiders).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| Who may add outside members | Yes | Choose: The group's owners/managers; Only Workspace admins. |
| Who can add or remove members (optional) |  | Choose: (leave as it is); Owners only; Owners and managers; All members; Nobody. Starts as: (leave as it is). |

```
gam update group <Group email> allowexternalmembers true whocanaddexternalmembers <Who may add outside members> [whocanmoderatemembers <Who can add or remove members>]
```

### Block outside (external) members in a group

Stops people outside your organization from being added to a group. Outsiders who are already members are NOT removed - use the group's member list for that.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |

```
gam update group <Group email> allowexternalmembers false
```

## Who can post to a group

### Who can post to a group? (one group)

Shows who is allowed to post (send email) to one group: everyone, only people in the organization, members, managers, owners, or nobody.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |

```
gam info group <Group email> fields whocanpostmessage
```

### Who can post - every group - CSV/Sheet

Lists who is allowed to post (send email) to EVERY group. Pick a setting in the optional box to list only those groups - for example the groups that anyone outside the organization can email.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Only the groups where this can post (optional) |  | Choose: Group members (all\_members\_can\_post); Anyone in the organization (all\_in\_domain\_can\_post); Group managers and owners (all\_managers\_can\_post); Group owners only (all\_owners\_can\_post); Nobody (none\_can\_post); Anyone, even people OUTSIDE the organization (anyone\_can\_post). |

```
gam print groups [matchsetting whocanpostmessage <Only the groups where this can post>] settings fields whocanpostmessage [todrive]
```

### Change who can post to a group

Sets who is allowed to post (send email) to a group. 'Anyone, even people OUTSIDE the organization' lets the whole internet email the group - spam and phishing included.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| Who can post | Yes | Choose: Group members (all\_members\_can\_post); Anyone in the organization (all\_in\_domain\_can\_post); Group managers and owners (all\_managers\_can\_post); Group owners only (all\_owners\_can\_post); Nobody (none\_can\_post); Anyone, even people OUTSIDE the organization (anyone\_can\_post). |

```
gam update group <Group email> whocanpostmessage <Who can post>
```

### BULK: change who can post - from a CSV

Changes who can post (send email) to every group listed in a CSV, in ONE pass. Give every group the same setting, or use each row's own whoCanPostMessage column: export 'Who can post - every group' to a CSV, change that column (values like all\_members\_can\_post) and use the file here. Column names are case-sensitive.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Group-email column header | Yes | Starts as: email. |
| Who can post | Yes | Choose: Group members (all\_members\_can\_post); Anyone in the organization (all\_in\_domain\_can\_post); Group managers and owners (all\_managers\_can\_post); Group owners only (all\_owners\_can\_post); Nobody (none\_can\_post); Anyone, even people OUTSIDE the organization (anyone\_can\_post); Each row's own setting (whoCanPostMessage column). |

```
gam csv <CSV file> gam update group ~<Group-email column header> whocanpostmessage <Who can post>
```

### BULK: change who can post - from a Google Sheet

Same as the CSV version but reads a Google Sheet: give an admin who can open the sheet, its file ID (the long part of its URL) and the tab name. Tip: 'Who can post - every group' can send its report straight to a Sheet - change the whoCanPostMessage column there, then use it here.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| Admin who can open the sheet | Yes |  |
| Sheet file ID (from the URL) | Yes |  |
| Tab name e.g. Sheet1 | Yes |  |
| Group-email column header | Yes | Starts as: email. |
| Who can post | Yes | Choose: Group members (all\_members\_can\_post); Anyone in the organization (all\_in\_domain\_can\_post); Group managers and owners (all\_managers\_can\_post); Group owners only (all\_owners\_can\_post); Nobody (none\_can\_post); Anyone, even people OUTSIDE the organization (anyone\_can\_post); Each row's own setting (whoCanPostMessage column). |

```
gam csv gsheet <Admin who can open the sheet> id:<Sheet file ID> <Tab name> gam update group ~<Group-email column header> whocanpostmessage <Who can post>
```

## Group settings (join, see, contact, find, post)

### Group settings - one group (join, see, contact, find, post)

Shows a group's everyday settings: who can join, see the members, read the conversations, contact the owners, find the group and post, and which messages are held for approval.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |

```
gam info group <Group email> fields whocanjoin,whocanviewmembership,whocanviewgroup,whocancontactowner,whocandiscovergroup,messagemoderationlevel,whocanpostmessage
```

### Group settings - every group - CSV/Sheet

Lists the everyday settings of EVERY group (who can join, see the members, read the conversations, contact the owners, find the group and post, and moderation). Send it to a Sheet or CSV, change the cells, and use it with 'BULK: change group settings' to apply the changes.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print groups settings fields whocanjoin,whocanviewmembership,whocanviewgroup,whocancontactowner,whocandiscovergroup,messagemoderationlevel,whocanpostmessage [todrive]
```

### Change a group's settings

Changes any of a group's everyday settings at once. Leave a box blank to keep that setting as it is. A choice ending in 'OUTSIDE the organization' opens that part of the group to the whole internet.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| Who can join (blank = leave it as it is) |  | Choose: Only people who are invited (invited\_can\_join); People can ask to join (can\_request\_to\_join); Anyone in the organization can join (all\_in\_domain\_can\_join); Anyone, even people OUTSIDE the organization (anyone\_can\_join). |
| Who can see the members (blank = leave it as it is) |  | Choose: Group members (all\_members\_can\_view); Anyone in the organization (all\_in\_domain\_can\_view); Group managers and owners (all\_managers\_can\_view); Group owners only (all\_owners\_can\_view). |
| Who can read the conversations (blank = leave it as it is) |  | Choose: Group members (all\_members\_can\_view); Anyone in the organization (all\_in\_domain\_can\_view); Group managers and owners (all\_managers\_can\_view); Group owners only (all\_owners\_can\_view); Anyone, even people OUTSIDE the organization (anyone\_can\_view). |
| Who can contact the group's owners (blank = leave it as it is) |  | Choose: Anyone in the organization (all\_in\_domain\_can\_contact); Group members (all\_members\_can\_contact); Group managers and owners (all\_managers\_can\_contact); Group owners only (all\_owners\_can\_contact); Anyone, even people OUTSIDE the organization (anyone\_can\_contact). |
| Who can find the group (blank = leave it as it is) |  | Choose: Anyone in the organization (all\_in\_domain\_can\_discover); Group members only (all\_members\_can\_discover); Anyone, even people OUTSIDE the organization (anyone\_can\_discover). |
| Messages held for approval (blank = leave it as it is) |  | Choose: None - nothing is held (moderate\_none); From new members (moderate\_new\_members); From people who are not members (moderate\_non\_members); Every message (moderate\_all\_messages). |
| Who can post (blank = leave it as it is) |  | Choose: Group members (all\_members\_can\_post); Anyone in the organization (all\_in\_domain\_can\_post); Group managers and owners (all\_managers\_can\_post); Group owners only (all\_owners\_can\_post); Nobody (none\_can\_post); Anyone, even people OUTSIDE the organization (anyone\_can\_post). |

```
gam update group <Group email> [whocanjoin <Who can join>] [whocanviewmembership <Who can see the members>] [whocanviewgroup <Who can read the conversations>] [whocancontactowner <Who can contact the group's owners>] [whocandiscovergroup <Who can find the group>] [messagemoderationlevel <Messages held for approval>] [whocanpostmessage <Who can post>]
```

### BULK: change group settings - from a CSV

Changes the settings of every group listed in a CSV, in ONE pass. For each setting choose one value for all groups, 'Each row's own setting' (a column of the 'Group settings - every group' report - edit it and use it here), or leave it blank to keep it. Column names are case-sensitive.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Group-email column header | Yes | Starts as: email. |
| Who can join (blank = leave it as it is) |  | Choose: Only people who are invited (invited\_can\_join); People can ask to join (can\_request\_to\_join); Anyone in the organization can join (all\_in\_domain\_can\_join); Anyone, even people OUTSIDE the organization (anyone\_can\_join); Each row's own setting (whoCanJoin column). |
| Who can see the members (blank = leave it as it is) |  | Choose: Group members (all\_members\_can\_view); Anyone in the organization (all\_in\_domain\_can\_view); Group managers and owners (all\_managers\_can\_view); Group owners only (all\_owners\_can\_view); Each row's own setting (whoCanViewMembership column). |
| Who can read the conversations (blank = leave it as it is) |  | Choose: Group members (all\_members\_can\_view); Anyone in the organization (all\_in\_domain\_can\_view); Group managers and owners (all\_managers\_can\_view); Group owners only (all\_owners\_can\_view); Anyone, even people OUTSIDE the organization (anyone\_can\_view); Each row's own setting (whoCanViewGroup column). |
| Who can contact the group's owners (blank = leave it as it is) |  | Choose: Anyone in the organization (all\_in\_domain\_can\_contact); Group members (all\_members\_can\_contact); Group managers and owners (all\_managers\_can\_contact); Group owners only (all\_owners\_can\_contact); Anyone, even people OUTSIDE the organization (anyone\_can\_contact); Each row's own setting (whoCanContactOwner column). |
| Who can find the group (blank = leave it as it is) |  | Choose: Anyone in the organization (all\_in\_domain\_can\_discover); Group members only (all\_members\_can\_discover); Anyone, even people OUTSIDE the organization (anyone\_can\_discover); Each row's own setting (whoCanDiscoverGroup column). |
| Messages held for approval (blank = leave it as it is) |  | Choose: None - nothing is held (moderate\_none); From new members (moderate\_new\_members); From people who are not members (moderate\_non\_members); Every message (moderate\_all\_messages); Each row's own setting (messageModerationLevel column). |
| Who can post (blank = leave it as it is) |  | Choose: Group members (all\_members\_can\_post); Anyone in the organization (all\_in\_domain\_can\_post); Group managers and owners (all\_managers\_can\_post); Group owners only (all\_owners\_can\_post); Nobody (none\_can\_post); Anyone, even people OUTSIDE the organization (anyone\_can\_post); Each row's own setting (whoCanPostMessage column). |

```
gam csv <CSV file> gam update group ~<Group-email column header> [whocanjoin <Who can join>] [whocanviewmembership <Who can see the members>] [whocanviewgroup <Who can read the conversations>] [whocancontactowner <Who can contact the group's owners>] [whocandiscovergroup <Who can find the group>] [messagemoderationlevel <Messages held for approval>] [whocanpostmessage <Who can post>]
```

### BULK: change group settings - from a Google Sheet

Same as the CSV version but reads a Google Sheet: give an admin who can open the sheet, its file ID (the long part of its URL) and the tab name. Tip: send 'Group settings - every group' to a Sheet, change the cells, then use 'Each row's own setting' here.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| Admin who can open the sheet | Yes |  |
| Sheet file ID (from the URL) | Yes |  |
| Tab name e.g. Sheet1 | Yes |  |
| Group-email column header | Yes | Starts as: email. |
| Who can join (blank = leave it as it is) |  | Choose: Only people who are invited (invited\_can\_join); People can ask to join (can\_request\_to\_join); Anyone in the organization can join (all\_in\_domain\_can\_join); Anyone, even people OUTSIDE the organization (anyone\_can\_join); Each row's own setting (whoCanJoin column). |
| Who can see the members (blank = leave it as it is) |  | Choose: Group members (all\_members\_can\_view); Anyone in the organization (all\_in\_domain\_can\_view); Group managers and owners (all\_managers\_can\_view); Group owners only (all\_owners\_can\_view); Each row's own setting (whoCanViewMembership column). |
| Who can read the conversations (blank = leave it as it is) |  | Choose: Group members (all\_members\_can\_view); Anyone in the organization (all\_in\_domain\_can\_view); Group managers and owners (all\_managers\_can\_view); Group owners only (all\_owners\_can\_view); Anyone, even people OUTSIDE the organization (anyone\_can\_view); Each row's own setting (whoCanViewGroup column). |
| Who can contact the group's owners (blank = leave it as it is) |  | Choose: Anyone in the organization (all\_in\_domain\_can\_contact); Group members (all\_members\_can\_contact); Group managers and owners (all\_managers\_can\_contact); Group owners only (all\_owners\_can\_contact); Anyone, even people OUTSIDE the organization (anyone\_can\_contact); Each row's own setting (whoCanContactOwner column). |
| Who can find the group (blank = leave it as it is) |  | Choose: Anyone in the organization (all\_in\_domain\_can\_discover); Group members only (all\_members\_can\_discover); Anyone, even people OUTSIDE the organization (anyone\_can\_discover); Each row's own setting (whoCanDiscoverGroup column). |
| Messages held for approval (blank = leave it as it is) |  | Choose: None - nothing is held (moderate\_none); From new members (moderate\_new\_members); From people who are not members (moderate\_non\_members); Every message (moderate\_all\_messages); Each row's own setting (messageModerationLevel column). |
| Who can post (blank = leave it as it is) |  | Choose: Group members (all\_members\_can\_post); Anyone in the organization (all\_in\_domain\_can\_post); Group managers and owners (all\_managers\_can\_post); Group owners only (all\_owners\_can\_post); Nobody (none\_can\_post); Anyone, even people OUTSIDE the organization (anyone\_can\_post); Each row's own setting (whoCanPostMessage column). |

```
gam csv gsheet <Admin who can open the sheet> id:<Sheet file ID> <Tab name> gam update group ~<Group-email column header> [whocanjoin <Who can join>] [whocanviewmembership <Who can see the members>] [whocanviewgroup <Who can read the conversations>] [whocancontactowner <Who can contact the group's owners>] [whocandiscovergroup <Who can find the group>] [messagemoderationlevel <Messages held for approval>] [whocanpostmessage <Who can post>]
```

## Security, dynamic &amp; locked groups

### Create a security group

Creates a group labeled as a SECURITY group - usable to grant access in Google Cloud and some apps. Note: a security group can never be changed back to a plain group.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes |  |
| Group name | Yes |  |
| Description (optional) |  |  |

```
gam create cigroup <Group email> name <Group name> [description <Description>] makesecuritygroup
```

### Make an existing group a security group (DESTRUCTIVE)

Adds the SECURITY label to an existing plain group. This cannot be undone - a security group cannot go back to a plain group.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |

```
gam update cigroup <Group email> makesecuritygroup
```

### Create a dynamic group (members by query)

Creates a group whose members are kept up to date automatically from a query on user attributes. Example query: user.organizations.exists(org, org.department=='Sales')

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes |  |
| Group name | Yes |  |
| Membership query | Yes |  |

```
gam create cigroup <Group email> name <Group name> dynamic <Membership query>
```

### Lock or unlock a group

A LOCKED group's membership can only be changed by admins (owners and managers cannot add or remove people).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| Action | Yes | Choose: Lock; Unlock. |

```
gam update cigroup <Group email> <Action>
```

### Group info (Cloud Identity view)

Shows a group through the Cloud Identity API - including security / dynamic / locked labels, the dynamic query, and member expirations.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |

```
gam info cigroups <Group email>
```

### List groups with Cloud Identity details - CSV/Sheet

Prints groups with Cloud Identity details - security / dynamic / locked labels and dynamic-group queries. To list only security groups, put in the advanced box: query "'cloudidentity.googleapis.com/groups.security' in labels"

Only reads - Results to screen, Google Sheet or CSV.

```
gam print cigroups [todrive]
```
