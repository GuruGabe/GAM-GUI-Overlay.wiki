See, assign, swap and remove Google Workspace licenses.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Show license counts](#show-license-counts)
- [List available license SKUs (names GAM accepts)](#list-available-license-skus-names-gam-accepts)
- [List users with a specific license](#list-users-with-a-specific-license)
- [Licenses held by a set of users (CSV/Sheet)](#licenses-held-by-a-set-of-users-csvsheet)
- [Add license to user](#add-license-to-user)
- [Remove license from user](#remove-license-from-user)
- [BULK: assign a license to many users (by OU / group / query / CSV)](#bulk-assign-a-license-to-many-users-by-ou--group--query--csv)
- [BULK: remove a license from many users (DESTRUCTIVE)](#bulk-remove-a-license-from-many-users-destructive)
- [BULK: swap a license for many users (move A -&gt; B)](#bulk-swap-a-license-for-many-users-move-a---b)
- [BULK: sync a license - exact match (DESTRUCTIVE)](#bulk-sync-a-license---exact-match-destructive)
- [Bulk add/remove licenses (from CSV file)](#bulk-addremove-licenses-from-csv-file)
- [Bulk add/remove licenses (from Google Sheet)](#bulk-addremove-licenses-from-google-sheet)

---

### Show license counts

Domain totals by SKU.

Only reads.

```
gam show licenses
```

### List available license SKUs (names GAM accepts)

Lists the license product/SKU names GAM recognizes for your account - the exact names and SKU ids you can type into the other license tasks. Handy when you are not sure what to call a license.

Only reads.

```
gam show configlicenseskus
```

### List users with a specific license

Lists every user who has the given license, so you can see who is using it. Enter a license NAME (e.g. 'Education Plus') or a SKU id. Use the dropdown to send the result to a Google Sheet instead of the screen.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| License name or SKU | Yes |  |

```
gam print licenses skus <License name or SKU> [todrive]
```

### Licenses held by a set of users (CSV/Sheet)

For the users you pick (an OU, a group, a query...): which Google licenses each one holds - one license per row, so a CSV of it can feed a bulk license change. Was Ross Scroggs' GetLicenseHolders.py (GAM-Scripts) - GAM does it now.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |

```
gam <the target you chose> print users licenses onelicenseperrow [todrive]
```

### Add license to user

Assigns a license to a user. Enter a license NAME (e.g. 'Education Plus') or a SKU id.

Makes a change - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| License name or SKU | Yes |  |

```
gam user <User email> add license <License name or SKU>
```

### Remove license from user

Removes a license from a user. Enter a license NAME or a SKU id. Undo: add it back (Add license to user).

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| License name or SKU | Yes |  |

```
gam user <User email> delete license <License name or SKU>
```

### BULK: assign a license to many users (by OU / group / query / CSV)

Assigns the same license to every user in the chosen scope - e.g. give Education Plus to all students in an OU. Enter a license NAME or SKU.

Makes a change - Has *Preview (dry run)*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| License name or SKU | Yes |  |

```
gam <the target you chose> add license <License name or SKU>
```

### BULK: remove a license from many users (DESTRUCTIVE)

Removes the same license from every user in the chosen scope. Enter a license NAME or SKU. Undo: BULK: assign a license to many users (same scope).

**Asks "Are you sure?" first** - Has *Preview (dry run)*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| License name or SKU | Yes |  |

```
gam <the target you chose> delete license <License name or SKU>
```

### BULK: swap a license for many users (move A -&gt; B)

Moves every user in the chosen scope from one license to another - e.g. upgrade a grade from Education Fundamentals to Education Plus. Enter both as a license NAME or SKU. Undo: swap them back the same way (B -&gt; A).

**Asks "Are you sure?" first** - Has *Preview (dry run)*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| NEW license name or SKU | Yes |  |
| OLD license name or SKU (being replaced) | Yes |  |

```
gam <the target you chose> update license <NEW license name or SKU> from <OLD license name or SKU>
```

### BULK: sync a license - exact match (DESTRUCTIVE)

Makes EXACTLY the users in the chosen scope hold a license: users in the scope without it get it, and users OUTSIDE the scope who have it lose it. Add preview in the advanced box to see the changes first, or addonly / removeonly to do only half. Enter a license NAME or SKU. Undo: add the license back to anyone it was removed from (Add license to user).

**Asks "Are you sure?" first** - Has *Preview (dry run)*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| License name or SKU | Yes |  |

```
gam <the target you chose> sync license <License name or SKU>
```

### Bulk add/remove licenses (from CSV file)

Reads a CSV that has 'Email' and 'License' columns and adds or removes that license for each user. The License cell can be a friendly NAME (e.g. 'Google Workspace for Education Standard', or just 'Education Plus') OR a SKU id (e.g. 1010310005). It lists the changes and asks you to confirm before doing anything.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Action | Yes | Choose: Add; Remove. |

### Bulk add/remove licenses (from Google Sheet)

Same as the CSV version but reads a Google Sheet (columns 'Email' and 'License'). Give an admin who can open the sheet, the sheet's file ID (the long part of its URL), and the tab name.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Admin who can open the sheet | Yes |  |
| Sheet file ID (from the URL) | Yes |  |
| Tab name e.g. Sheet1 | Yes |  |
| Action | Yes | Choose: Add; Remove. |
