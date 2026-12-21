Give, limit, review and remove administrator rights.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Set up &amp; assign admins**

- [Set up an administrator (account, roles, OUs)](#set-up-an-administrator-account-roles-ous)
- [List admin role assignments](#list-admin-role-assignments)
- [Admin role review - every role, 2-Step Verification, suspended, last sign-in (CSV)](#admin-role-review---every-role-2-step-verification-suspended-last-sign-in-csv)
- [Assign admin role (whole domain)](#assign-admin-role-whole-domain)
- [Assign admin role (scoped to an OU)](#assign-admin-role-scoped-to-an-ou)
- [Assign a TEMPORARY admin role (whole domain)](#assign-a-temporary-admin-role-whole-domain)
- [Assign a TEMPORARY admin role (scoped to an OU)](#assign-a-temporary-admin-role-scoped-to-an-ou)
- [Remove admin assignment (DESTRUCTIVE)](#remove-admin-assignment-destructive)

**Roles &amp; privileges**

- [List admin roles](#list-admin-roles)
- [Admin role details (privileges)](#admin-role-details-privileges)
- [List privileges](#list-privileges)
- [Create custom admin role](#create-custom-admin-role)
- [Rename or edit a custom admin role](#rename-or-edit-a-custom-admin-role)
- [Delete a custom admin role (DESTRUCTIVE)](#delete-a-custom-admin-role-destructive)

---

## Set up &amp; assign admins

### Set up an administrator (account, roles, OUs)

The same task as in **Users**: [Set up an administrator (account, roles, OUs)](Tasks-Users#set-up-an-administrator-account-roles-ous).

### List admin role assignments

Prints who is assigned which admin role and at what scope. Temporary roles show their end time in the expirationDetails.expireTime column (GAM shows it in gam.cfg's time zone - UTC unless you changed it).

Only reads - Results to screen, Google Sheet or CSV.

```
gam print admins [todrive]
```

### Admin role review - every role, 2-Step Verification, suspended, last sign-in (CSV)

Every admin role assignment - Super Admin first - with, for each person, whether they are suspended, enrolled in and made to use 2-Step Verification, and their last sign-in. Points out what is worth a second look: admins without 2-Step Verification (super admins first), suspended accounts that still hold a role, a role held by an account that no longer exists, admins who have not signed in for a while, one person with many roles, fewer than two super admins (Google recommends a backup), and temporary roles with their end date. Three read-only GAM commands, one CSV.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Point out admins who have not signed in for this many days | Yes | Starts as: 90. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Assign admin role (whole domain)

Grants a user, group, or service account an admin role across the whole domain, with no end date. Role is a role name or ID (see List admin roles). For access that should end on its own, use 'Assign a TEMPORARY admin role'.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User, group, or service account email | Yes | *Pick...* lists them. |
| Role name or ID | Yes | *Pick...* lists them. |

```
gam create admin <User> <Role name or ID> customer
```

### Assign admin role (scoped to an OU)

Grants a user, group, or service account an admin role limited to one OU, with no end date.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User, group, or service account email | Yes | *Pick...* lists them. |
| Role name or ID | Yes | *Pick...* lists them. |
| OU path | Yes | *Pick...* lists them. |

```
gam create admin <User> <Role name or ID> org_unit <OU path>
```

### Assign a TEMPORARY admin role (whole domain)

Grants an admin role across the whole domain that EXPIRES on its own - e.g. covering for someone on leave, a project, or an audit. Enter the expiration in your local time; GAMGUI converts it to UTC (Zulu) for Google, and the preview shows the converted time. Leave the time blank for midnight at the start of that date. Must be within one year. The primary super admin cannot be given a temporary role.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User, group, or service account email | Yes | *Pick...* lists them. |
| Role name or ID | Yes | *Pick...* lists them. |
| Expires on - date (YYYY-MM-DD or MM-DD-YYYY) | Yes |  |
| Expires at - time, your local time (optional, e.g. 17:30 or 5:30 PM; blank = midnight) |  |  |

```
gam create admin <User> <Role name or ID> customer expires <date and time>
```

### Assign a TEMPORARY admin role (scoped to an OU)

Grants an admin role limited to one OU that EXPIRES on its own. Enter the expiration in your local time; GAMGUI converts it to UTC (Zulu) for Google. Leave the time blank for midnight at the start of that date. Must be within one year.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User, group, or service account email | Yes | *Pick...* lists them. |
| Role name or ID | Yes | *Pick...* lists them. |
| OU path | Yes | *Pick...* lists them. |
| Expires on - date (YYYY-MM-DD or MM-DD-YYYY) | Yes |  |
| Expires at - time, your local time (optional, e.g. 17:30 or 5:30 PM; blank = midnight) |  |  |

```
gam create admin <User> <Role name or ID> org_unit <OU path> expires <date and time>
```

### Remove admin assignment (DESTRUCTIVE)

Revokes an admin role assignment by its assignment ID (from List admin role assignments). Undo: assign the role again.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Role assignment ID | Yes |  |

```
gam delete admin <Role assignment ID>
```

## Roles &amp; privileges

### List admin roles

Prints all built-in and custom admin roles.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print adminroles [todrive]
```

### Admin role details (privileges)

Shows an admin role and every privilege it grants.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Role name or ID | Yes | *Pick...* lists them. |

```
gam info adminrole <Role name or ID> privileges
```

### List privileges

Prints all admin privileges that roles can grant.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print privileges [todrive]
```

### Create custom admin role

Creates a new custom admin role. Privileges: all\_ou gives everything that can be limited to an OU - use it for an admin who manages only some OUs (then assign it with 'Assign admin role (scoped to an OU)'). all gives every privilege, but such a role can only be given for the whole organization. Or click Pick... to choose single privileges. (Set up an administrator does all of this in one window.)

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Role name | Yes |  |
| Description (optional) |  |  |
| Privileges - all\_ou, all, or names separated by commas | Yes | Starts as: all\_ou. |

```
gam create adminrole <Role name> [description <Description>] privileges <Privileges>
```

### Rename or edit a custom admin role

Changes a custom admin role's name, description, and/or privileges. New privileges REPLACE the role's current ones (Pick... lists them; all\_ou = everything that can be limited to OUs). Leave a box blank to keep what it has now.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Role name or ID | Yes | *Pick...* lists them. |
| New name (optional) |  |  |
| New description (optional) |  |  |
| New privileges (optional) - all\_ou, all, or names separated by commas |  |  |

```
gam update adminrole <Role name or ID> [name <New name>] [description <New description>] [privileges <New privileges>]
```

### Delete a custom admin role (DESTRUCTIVE)

Deletes a custom admin role. Remove it from any admins first. Undo: none in GAM - note its privileges first (Admin role details).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Role name or ID | Yes | *Pick...* lists them. |

```
gam delete adminrole <Role name or ID>
```
