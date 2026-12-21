Create, change, suspend, archive, hand over and delete accounts, one at a time or in bulk.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Create &amp; change accounts**

- [Create user](#create-user)
- [Set up an administrator (account, roles, OUs)](#set-up-an-administrator-account-roles-ous)
- [Update user - any attribute (advanced)](#update-user---any-attribute-advanced)
- [Rename user (display name)](#rename-user-display-name)
- [Change primary email](#change-primary-email)
- [Update job info (title + department)](#update-job-info-title--department)
- [Set recovery email](#set-recovery-email)
- [Set recovery phone](#set-recovery-phone)
- [Move user to OU](#move-user-to-ou)

**Passwords, suspend, archive &amp; sign-out**

- [Reset password](#reset-password)
- [Suspend / unsuspend user](#suspend--unsuspend-user)
- [Is a user suspended?](#is-a-user-suspended)
- [Archive / unarchive user](#archive--unarchive-user)
- [Sign out user (revoke sessions)](#sign-out-user-revoke-sessions)

**Look up &amp; reports**

- [User info](#user-info)
- [Export users to CSV/Sheet](#export-users-to-csvsheet)
- [Export users - advanced (query / fields / OU)](#export-users---advanced-query--fields--ou)
- [Count users by OU](#count-users-by-ou)
- [Suspended users report - CSV/Sheet](#suspended-users-report---csvsheet)
- [Archived users report - CSV/Sheet](#archived-users-report---csvsheet)
- [Dormant / never-signed-in users report - CSV/Sheet](#dormant--never-signed-in-users-report---csvsheet)
- [Deprovision candidates: accounts suspended or archived for a while - CSV/Sheet](#deprovision-candidates-accounts-suspended-or-archived-for-a-while---csvsheet)
- [Export EVERY address in the domain (users+groups+aliases) - CSV/Sheet](#export-every-address-in-the-domain-usersgroupsaliases---csvsheet)

**Leaving staff &amp; deleting accounts**

- [Staff departure hand-off (mailbox, calendar, Drive) (DESTRUCTIVE)](#staff-departure-hand-off-mailbox-calendar-drive-destructive)
- [Deprovision user (offboarding) (DESTRUCTIVE)](#deprovision-user-offboarding-destructive)
- [Delete user (DESTRUCTIVE)](#delete-user-destructive)
- [Bulk delete users from a CSV (DESTRUCTIVE)](#bulk-delete-users-from-a-csv-destructive)
- [Undelete user](#undelete-user)

**Bulk changes (many users)**

- [BULK: create users from a CSV](#bulk-create-users-from-a-csv)
- [BULK: update users from a CSV (per-row values)](#bulk-update-users-from-a-csv-per-row-values)
- [BULK: change users (any attribute) (by OU / group / query / CSV)](#bulk-change-users-any-attribute-by-ou--group--query--csv)
- [BULK: move users to an OU (by OU / group / query / CSV)](#bulk-move-users-to-an-ou-by-ou--group--query--csv)
- [BULK: suspend users (by OU / group / query / CSV) (DESTRUCTIVE)](#bulk-suspend-users-by-ou--group--query--csv-destructive)
- [BULK: unsuspend users (by OU / group / query / CSV)](#bulk-unsuspend-users-by-ou--group--query--csv)
- [BULK: archive users (by OU / group / query / CSV) (DESTRUCTIVE)](#bulk-archive-users-by-ou--group--query--csv-destructive)
- [BULK: unarchive users (by OU / group / query / CSV)](#bulk-unarchive-users-by-ou--group--query--csv)

**Profile photos**

- [Download a user's profile photo](#download-a-users-profile-photo)
- [Set a user's profile photo from a file](#set-a-users-profile-photo-from-a-file)
- [BULK: set profile photos from a folder](#bulk-set-profile-photos-from-a-folder)
- [Delete a user's profile photo (DESTRUCTIVE)](#delete-a-users-profile-photo-destructive)

**Directory &amp; address list**

- [Hide/show in Global Address List](#hideshow-in-global-address-list)
- [Show or hide a user in the directory](#show-or-hide-a-user-in-the-directory)
- [Is a user shown in the directory?](#is-a-user-shown-in-the-directory)
- [List directory profiles (People API) - CSV/Sheet](#list-directory-profiles-people-api---csvsheet)

**Inviting unmanaged accounts**

- [Can this address be invited? (unmanaged account check)](#can-this-address-be-invited-unmanaged-account-check)
- [Invite an unmanaged account to join the organization](#invite-an-unmanaged-account-to-join-the-organization)
- [Invitation status for an address](#invitation-status-for-an-address)
- [List pending user invitations - CSV/Sheet](#list-pending-user-invitations---csvsheet)
- [Cancel an invitation](#cancel-an-invitation)

---

## Create &amp; change accounts

### Create user

Creates a new user account. If OU is given the account is created directly in that OU so campus policies apply immediately. Leave the password blank for a random one: GAMGUI shows it to you once (it is never saved in a log) and the 'Email credentials to' address gets it too. Choose Yes to make the user pick a new password at first sign-in.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| New email address | Yes |  |
| First name | Yes |  |
| Last name | Yes |  |
| Password (blank = random, shown once) |  |  |
| Require a password change at next sign-in |  | Choose: No; Yes. Starts as: No. |
| OU path e.g. /Staff/Building1 (optional) |  | *Pick...* lists them. |
| Email credentials to (optional) |  |  |

```
gam create user <New email address> firstname <First name> lastname <Last name> password <Password> [changepasswordatnextlogin <Require a password change at next sign-in>] [ou <OU path>] [notify <Email credentials to>]
```

### Set up an administrator (account, roles, OUs)

Creates an admin account (or uses an existing one) and gives it admin roles for the whole organization or only chosen OUs, in one window. Same as Admin Roles &amp; Privileges &gt; Set up an administrator. Click Run to open the window.

Guided task (several steps).

### Update user - any attribute (advanced)

The catch-all editor: type any user attribute in the box below. Examples: organization title Teacher department Math primary \| phone type work value 432-555-0100 primary \| employeeid 12345 \| gender female \| location clear. See the GAM wiki 'Users - Attributes' page for every attribute. This just runs 'gam update user &lt;email&gt; ...'.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Attributes to set |  |  |

```
gam update user <User email>
```

### Rename user (display name)

Changes first/last name only. The email address does not change.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| New first name (optional) |  |  |
| New last name (optional) |  |  |

```
gam update user <User email> [firstname <New first name>] [lastname <New last name>]
```

### Change primary email

Changes the sign-in address. The old address automatically becomes an alias so mail to it still arrives.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Current email | Yes | *Pick...* lists them. |
| New email | Yes |  |

```
gam update user <Current email> username <New email>
```

### Update job info (title + department)

Sets the primary organization's job title and department together. NOTE: updating the organization REPLACES the primary organization record, so provide both fields (blank ones are cleared).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Job title | Yes |  |
| Department | Yes |  |

```
gam update user <User email> organization title <Job title> department <Department> primary
```

### Set recovery email

Sets the account recovery email address.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Recovery email address | Yes |  |

```
gam update user <User email> recoveryemail <Recovery email address>
```

### Set recovery phone

Sets the account recovery phone. Must be in E.164 format, e.g. +14325550100 (plus sign, country code, no spaces or dashes).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Recovery phone (E.164, e.g. +14325550100) | Yes |  |

```
gam update user <User email> recoveryphone <Recovery phone>
```

### Move user to OU

Moves the account to a different OU. Policies of the new OU apply.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| New OU path e.g. /Students/Building1 | Yes | *Pick...* lists them. |

```
gam update user <User email> org <New OU path>
```

## Passwords, suspend, archive &amp; sign-out

### Reset password

Sets a new password for a user. Leave the password blank for a random one: GAMGUI shows it to you once (it is never saved in a log) and the notify address gets it too, if filled in. Choose Yes to make the user change it at their next sign-in; leave No for accounts whose users may not change their own password (for example students). Google keeps an earlier 'must change' in place - No does not take it away (tested). In Run for each CSV row a blank password lets GAM make one - only a notify address ever sees that one.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| New password (blank = random, shown once) |  |  |
| Require a password change at next sign-in |  | Choose: No; Yes. Starts as: No. |
| Email new password to (optional) |  |  |

```
gam update user <User email> password <New password> [changepasswordatnextlogin <Require a password change at next sign-in>] [notify <Email new password to>]
```

### Suspend / unsuspend user

Suspending blocks sign-in but keeps all data and licenses. Unsuspending restores access. (2.81: the choices say what they do - GAM's own words are 'suspended on' = suspend, 'suspended off' = unsuspend.) 3.15: fill in 'Also move to OU' to move the account in the same step - for example to an OU for suspended accounts when suspending, or back to their usual OU when unsuspending. Leave it blank to keep the account where it is.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| What to do | Yes | Choose: Suspend (block sign-in; data and license kept); Unsuspend (let them sign in again). Starts as: Suspend (block sign-in; data and license kept). |
| Also move to OU (optional) e.g. /Suspended |  | *Pick...* lists them. |
| Also remove them from everyone's contacts | Yes | Choose: No; Yes - their Other contacts entries and saved addresses, every user. Starts as: No. |

```
gam update user <User email> suspended <What to do> [org <Also move to OU>]
```

### Is a user suspended?

Quick check of whether one account is suspended.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes |  |

```
gam check suspended <User email>
```

### Archive / unarchive user

Archiving is for people who leave but whose data you keep (e.g. former staff): like suspending it blocks sign-in and keeps all their data, but the account moves from a regular Workspace license to an Archived User license. Your organization needs Archived User licenses for that edition, or Google refuses. Unarchiving makes it a normal account again and needs a free regular license.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| What to do | Yes | Choose: Archive (block sign-in; keep data; Archived User license); Unarchive (normal account again; needs a free license). Starts as: Archive (block sign-in; keep data; Archived User license). |

```
gam update user <User email> archived <What to do>
```

### Sign out user (revoke sessions)

Signs the user out of all active web and device sessions. They must sign in again. Useful after a password reset or suspected compromise.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> signout
```

## Look up &amp; reports

### User info

Shows everything about one account: OU, aliases, groups, licenses, and the unique Google user ID.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam info user <User email>
```

### Export users to CSV/Sheet

Prints users with common fields. Output target 'todrive' creates a Google Sheet; 'screen' shows results below.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print users fields primaryemail,firstname,lastname,orgunitpath,lastlogintime,suspended [todrive]
```

### Export users - advanced (query / fields / OU)

Prints users you choose. Query examples: orgUnitPath=/Students \| isSuspended=True \| email:jsmith\*. Fields is a comma list, e.g. primaryemail,name,orgunitpath,lastlogintime. Leave fields blank for the defaults.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Query (optional) |  |  |
| Fields, comma separated (optional) |  |  |

```
gam print users [query <Query>] [fields <Fields>] [todrive]
```

### Count users by OU

Reports how many users are in each organizational unit.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print usercountsbyorgunit [todrive]
```

### Suspended users report - CSV/Sheet

Lists every suspended (locked) account with its OU and last login - useful for periodic cleanup or deciding which accounts to delete.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print users query isSuspended=True fields primaryemail,name,orgunitpath,lastlogintime [todrive]
```

### Archived users report - CSV/Sheet

Lists every archived account with its OU and last sign-in. Add 'disabledbefore -90d' in the advanced box for accounts archived more than 90 days ago (GAM 7.45+).

Only reads - Results to screen, Google Sheet or CSV.

```
gam print users isarchived fields primaryemail,name,orgunitpath,archived,lastlogintime [todrive]
```

### Dormant / never-signed-in users report - CSV/Sheet

Lists accounts that have NOT signed in since a date you choose (never-used accounts show a very old last-login) - useful for reclaiming licenses and security cleanup. Enter the cutoff date (YYYY-MM-DD or MM-DD-YYYY); accounts last active before it are listed.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Not signed in since (YYYY-MM-DD or MM-DD-YYYY) | Yes | Starts as: 2025-01-01. |

```
gam print users query lastLoginTime<<Not signed in since>T00:00:00Z fields primaryemail,orgunitpath,lastlogintime,suspended [todrive]
```

### Deprovision candidates: accounts suspended or archived for a while - CSV/Sheet

Lists accounts that are suspended OR archived, with the date they were turned off (disabledTime) - the usual list for deciding which accounts to delete or free licenses from. Pick how long they must have been off. Needs GAM 7.45 or newer.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Turned off for more than |  | Choose: (any length of time); 30 days; 90 days; 180 days; 1 year; 2 years. Starts as: (any length of time). |

```
gam print users isdisabled true [disabledbefore <Turned off for more than>] fields primaryemail,name,orgunitpath,suspended,archived,lastlogintime [todrive]
```

### Export EVERY address in the domain (users+groups+aliases) - CSV/Sheet

Prints every email address in the domain in one list - user accounts, groups, and their aliases, each tagged by type. Useful as a complete address inventory or to check whether a given address exists anywhere.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print addresses [todrive]
```

## Leaving staff &amp; deleting accounts

### Staff departure hand-off (mailbox, calendar, Drive) (DESTRUCTIVE)

Hands a departing staff member's account to the person taking over, in one run - each step can be turned off: give them access to the old mailbox (delegate) and calendar (editor), forward new mail to them (keeping a copy), set an auto-reply, transfer all Drive files (Google Data Transfer), and optionally remove the old account from all groups. A suspended or archived old account is enabled for the steps that need it. AFTERWARDS choose: keep it ACTIVE but locked (new random password, signed out, app passwords / backup codes / POP-IMAP removed) so forwarding and the auto-reply keep working - it still uses a license; or SUSPEND it - Google then BLOCKS new mail to the old address, so forwarding and the auto-reply stop working; or put it back the way it was. You type HANDOFF to confirm.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Departing staff member (old account) | Yes |  |
| Person taking over (new account) | Yes |  |
| Give them access to the old mailbox (delegate) | Yes | Choose: Yes; No. Starts as: Yes. |
| Give them editor access to the old calendar | Yes | Choose: Yes; No. Starts as: Yes. |
| Forward new mail to them (keep a copy) | Yes | Choose: Yes; No. Starts as: Yes. |
| Turn on an auto-reply | Yes | Choose: Yes; No. Starts as: Yes. |
| Auto-reply subject |  | Starts as: Automated reply. |
| Auto-reply message (#old# and #new# are filled in; \\n = new line) |  | Starts as: Thank you for your email. #old# is no longer with our organization. Please send future messages to #new#.\\n\\nThis is an automated reply.. |
| Transfer all their Drive files to them | Yes | Choose: Yes; No. Starts as: Yes. |
| Remove the old account from ALL groups | Yes | Choose: No; Yes. Starts as: No. |
| Remove them from everyone's contacts (every user) | Yes | Choose: No; Yes. Starts as: No. |
| Afterwards, the old account should be | Yes | Choose: Kept ACTIVE but locked (mail keeps flowing; uses a license); SUSPENDED (Google blocks new mail to the old address); Put back the way it was. Starts as: Kept ACTIVE but locked (mail keeps flowing; uses a license). |

### Deprovision user (offboarding) (DESTRUCTIVE)

Offboarding cleanup for a leaving user: removes POP/IMAP access, signs the user out of all sessions, revokes application-specific passwords, OAuth tokens and backup codes, and turns off 2-Step Verification. Does NOT delete the account or its data. If your domain ENFORCES 2-Step Verification, the 2SV part fails (exit 50) - everything else is still done. Undo: none for the removed app passwords, backup codes and app access - the user sets them up again.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> deprovision popimap signout turnoff2sv
```

### Delete user (DESTRUCTIVE)

Deletes the account. Recoverable with Undelete for about 20 days, after that everything is gone. Transfer Drive/Calendar data first! 'Also remove them from everyone's contacts' = Yes: afterwards their address and aliases are taken out of every user's contacts (Remove a person from everyone's contacts).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Also remove them from everyone's contacts | Yes | Choose: No; Yes - their Other contacts entries and saved addresses, every user. Starts as: No. |

```
gam delete user <User email>
```

### Bulk delete users from a CSV (DESTRUCTIVE)

Deletes EVERY user listed in a CSV, one per row. The CSV needs a column of user email addresses (the column name defaults to 'email'). Accounts are recoverable with Undelete for about 20 days, then gone - TRANSFER Drive/Calendar data first, and TEST on a one-row CSV before the whole list.

**Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| CSV file of user emails | Yes | *Browse...* picks the file. |
| Column name holding the email | Yes | Starts as: email. |

```
gam csv <CSV file of user emails> gam delete user ~<Column name holding the email>
```

### Undelete user

Restores a user deleted within the last \~20 days.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Restore to OU (optional) |  | *Pick...* lists them. |

```
gam undelete user <User email> [ou <Restore to OU>]
```

## Bulk changes (many users)

### BULK: create users from a CSV

Creates many accounts in ONE pass from a CSV - the start-of-year way to stand up a class or a staff list. The CSV needs columns for the email, first name, last name, and password; column names are case-sensitive. SECURITY: the CSV holds plaintext passwords - store it somewhere safe and delete it afterward. Add changepasswordatnextlogin on and org \~OrgUnit in the advanced box to force a reset and place accounts in an OU.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Email column header | Yes | Starts as: Email. |
| First-name column header | Yes | Starts as: First. |
| Last-name column header | Yes | Starts as: Last. |
| Password column header | Yes | Starts as: Password. |

```
gam csv <CSV file> gam create user ~<Email column header> firstname ~<First-name column header> lastname ~<Last-name column header> password ~<Password column header>
```

### BULK: update users from a CSV (per-row values)

Updates many users from a CSV, using a DIFFERENT value per row (unlike the scope change above, which applies one value to everyone). Reference any column in the advanced box with a tilde, e.g. title \~Title department \~Dept org \~OrgUnit. The CSV needs an email column to identify each user.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Email column header | Yes | Starts as: Email. |
| Changes (advanced) e.g. title \~Title org \~OrgUnit | Yes |  |

```
gam csv <CSV file> gam update user ~<Email column header>
```

### BULK: change users (any attribute) (by OU / group / query / CSV)

Applies the SAME change to MANY users at once. Pick the target set, then put the change in the advanced box, e.g. changepasswordatnextlogin on \| org /Students/Grade10 \| title Student. This is the power tool - it can make big changes, so TEST on a small scope first.

**Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Change to apply (advanced) e.g. changepasswordatnextlogin on | Yes |  |

```
gam update users <the target you chose>
```

### BULK: move users to an OU (by OU / group / query / CSV)

Moves MANY users into a different OU at once - e.g. promoting a grade of students to next year's OU. Pick the target set, then the destination OU.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Destination OU path e.g. /Students/Grade10 | Yes | *Pick...* lists them. |

```
gam update users <the target you chose> org <Destination OU path>
```

### BULK: suspend users (by OU / group / query / CSV) (DESTRUCTIVE)

Suspends MANY accounts at once - a fast offboarding / lockout step (e.g. suspend a whole graduating class OU). Suspended users cannot sign in but their data is kept. Pick the target set with the scope dropdown. 3.15: fill in 'Also move to OU' to move them all in the same step (e.g. to an OU for suspended accounts); blank keeps them where they are.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Also move to OU (optional) e.g. /Suspended |  | *Pick...* lists them. |

```
gam update users <the target you chose> suspended on [org <Also move to OU>]
```

### BULK: unsuspend users (by OU / group / query / CSV)

Re-enables MANY suspended accounts at once (e.g. the returning students in an OU). Pick the target set with the scope dropdown. 3.15: fill in 'Also move to OU' to move them all in the same step (e.g. back to their usual OU); blank keeps them where they are.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Also move to OU (optional) e.g. /Suspended |  | *Pick...* lists them. |

```
gam update users <the target you chose> suspended off [org <Also move to OU>]
```

### BULK: archive users (by OU / group / query / CSV) (DESTRUCTIVE)

Archives MANY accounts at once (e.g. last year's departed staff): sign-in blocked, data kept, each moved to an Archived User license. Your organization needs enough Archived User licenses for that edition, or Google refuses the ones it cannot cover.

**Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |

```
gam update users <the target you chose> archived on
```

### BULK: unarchive users (by OU / group / query / CSV)

Makes MANY archived accounts normal accounts again - each needs a free regular Workspace license.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |

```
gam update users <the target you chose> archived off
```

## Profile photos

### Download a user's profile photo

Saves a user's profile photo into a folder on this PC.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Folder on this PC | Yes | Starts as: C:\\GAMPhotos. |

```
gam user <User email> get photo targetfolder <Folder on this PC>
```

### Set a user's profile photo from a file

Uploads an image file (JPG or PNG) as a user's profile photo.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Photo file | Yes | *Browse...* picks the file. |

```
gam user <User email> update photo <Photo file>
```

### BULK: set profile photos from a folder

Sets profile photos for many users at once from a folder of images named after each user - by default &lt;email&gt;.jpg (e.g. jsmith@example.com.jpg). Change the file-name pattern to match yours; tokens: #email#, #user#, #username#.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Folder of photos | Yes | Starts as: C:\\GAMPhotos. |
| File-name pattern | Yes | Starts as: #email#.jpg. |

```
gam <the target you chose> update photo sourcefolder <Folder of photos> filename <File-name pattern>
```

### Delete a user's profile photo (DESTRUCTIVE)

Removes a user's profile photo. Undo: upload it again (Set a user's profile photo from a file) - download it first if you may need it.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> delete photo
```

## Directory &amp; address list

### Hide/show in Global Address List

Hidden users do not appear in the directory when people compose mail.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| In the Global Address List | Yes | Choose: Hide this user; Show this user. Starts as: Hide this user. |

```
gam update user <User email> gal <In the Global Address List>
```

### Show or hide a user in the directory

Controls whether a user appears in the organization's shared directory (Gmail / Contacts auto-complete and people search) - e.g. hide a service account or a protected staff member.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Directory | Yes | Choose: Hide from the directory; Show in the directory. |

```
gam user <User email> profile <Directory>
```

### Is a user shown in the directory?

Shows whether a user's profile is shared in the organization's directory.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> show profile
```

### List directory profiles (People API) - CSV/Sheet

Prints the organization's directory profiles as other users see them (names, emails, phones, titles). Optional query, e.g. a last name.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Query (optional) |  |  |

```
gam print people [query <Query>] [todrive]
```

## Inviting unmanaged accounts

### Can this address be invited? (unmanaged account check)

Checks whether an email address belongs to an UNMANAGED (personal) Google account that uses your domain. Such accounts can be invited to join your organization.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Email address | Yes |  |

```
gam check isinvitable <Email address>
```

### Invite an unmanaged account to join the organization

Sends an invitation to an unmanaged (personal) Google account that uses your domain, so its owner can move it into your organization.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Email address | Yes |  |

```
gam send userinvitation <Email address>
```

### Invitation status for an address

Shows the status of an invitation sent to an unmanaged account.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Email address | Yes |  |

```
gam info userinvitation <Email address>
```

### List pending user invitations - CSV/Sheet

Prints outstanding invitations sent to unmanaged / external accounts to join the organization that have not been accepted yet - useful for tracking who still needs to accept, or spotting invitations you did not expect.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print userinvitations [todrive]
```

### Cancel an invitation

Cancels a pending invitation to an unmanaged account. Undo: invite the address again.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Email address | Yes |  |

```
gam cancel userinvitation <Email address>
```
