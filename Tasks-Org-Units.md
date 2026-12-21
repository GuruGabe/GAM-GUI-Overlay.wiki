See, create, rename and delete organizational units and move accounts into them.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Show OU tree](#show-ou-tree)
- [List OUs (CSV/Sheet)](#list-ous-csvsheet)
- [Users and Chromebooks per OU - counts (CSV)](#users-and-chromebooks-per-ou---counts-csv)
- [OU info (details and users)](#ou-info-details-and-users)
- [Create OU](#create-ou)
- [Update / rename OU](#update--rename-ou)
- [Move users into OU](#move-users-into-ou)
- [Is this OU empty? (check before deleting)](#is-this-ou-empty-check-before-deleting)
- [Delete OU (DESTRUCTIVE)](#delete-ou-destructive)
- [BULK: create OUs from a CSV](#bulk-create-ous-from-a-csv)
- [BULK: delete OUs from a CSV (DESTRUCTIVE)](#bulk-delete-ous-from-a-csv-destructive)

---

### Show OU tree

Displays the whole OU hierarchy.

Only reads.

```
gam show orgtree
```

### List OUs (CSV/Sheet)

Prints every organizational unit.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print ous [todrive]
```

### Users and Chromebooks per OU - counts (CSV)

One row per OU (empty ones too): how many users are in it directly (and how many of them are suspended), and how many Chromebooks, split by status (ACTIVE, DISABLED, DEPROVISIONED...). Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Count | Yes | Choose: Users and Chromebooks; Users only; Chromebooks only. Starts as: Users and Chromebooks. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### OU info (details and users)

Shows an OU's details and the users in it. Add children in the advanced box to include sub-OUs, or nousers to skip the user list.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| OU path e.g. /Sales | Yes | *Pick...* lists them. |

```
gam info org <OU path>
```

### Create OU

Creates an organizational unit. Use 'buildpath' in the advanced box to auto-create missing parent OUs.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Full OU path e.g. /Students/Building1 | Yes | *Pick...* lists them. |
| Description (optional) |  |  |
| Parent OU (optional) |  | *Pick...* lists them. |

```
gam create org <Full OU path> [description <Description>] [parent <Parent OU>]
```

### Update / rename OU

Renames an OU, changes its description, or moves it under a new parent. Leave a field blank to leave it unchanged.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| OU path | Yes | *Pick...* lists them. |
| New name (optional) |  |  |
| New description (optional) |  |  |
| New parent OU (optional) |  | *Pick...* lists them. |

```
gam update org <OU path> [name <New name>] [description <New description>] [parent <New parent OU>]
```

### Move users into OU

Moves the listed users into the target OU. For more than one user, separate with commas and NO spaces.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target OU path e.g. /Students/Building1 | Yes | *Pick...* lists them. |
| User email(s), comma separated no spaces | Yes | *Pick...* lists them. |

```
gam update org <Target OU path> move users <User email(s)>
```

### Is this OU empty? (check before deleting)

Checks an OU for users, Chromebooks, browsers, Shared Drives, and sub-OUs and reports whether it is empty - run it before deleting an OU.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| OU path e.g. /Old/Unused | Yes | *Pick...* lists them. |

```
gam check ou <OU path> [todrive]
```

### Delete OU (DESTRUCTIVE)

Deletes an OU. It must be empty (no users/devices) first. Undo: create it again (Create OU) - settings and policies that were set on it are not restored.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| OU path | Yes | *Pick...* lists them. |

```
gam delete org <OU path>
```

### BULK: create OUs from a CSV

Creates many organizational units in ONE pass from a CSV - e.g. one per grade, campus, or department at the start of the year. The CSV needs a column of full OU paths (like /Students/Grade9). Add 'buildpath' in the advanced box to auto-create any missing parent OUs.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| OU-path column header | Yes | Starts as: OrgUnit. |

```
gam csv <CSV file> gam create org ~<OU-path column header>
```

### BULK: delete OUs from a CSV (DESTRUCTIVE)

Deletes every OU whose path is listed in a CSV column. Each OU must be empty (no users or devices) first. This cannot be undone - TEST your CSV.

**Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| OU-path column header | Yes | Starts as: OrgUnit. |

```
gam csv <CSV file> gam delete org ~<OU-path column header>
```
