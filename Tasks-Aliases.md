Extra addresses for users and groups, and finding out what an address belongs to.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Create alias](#create-alias)
- [Move an alias to another user or group](#move-an-alias-to-another-user-or-group)
- [Delete alias](#delete-alias)
- [Alias info](#alias-info)
- [What is this address?](#what-is-this-address)
- [Export all aliases](#export-all-aliases)
- [BULK: create aliases from a CSV](#bulk-create-aliases-from-a-csv)
- [Bulk delete aliases from a CSV (DESTRUCTIVE)](#bulk-delete-aliases-from-a-csv-destructive)

---

### Create alias

Adds an extra receive-address to a user or group.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Alias address | Yes |  |
| The alias is for | Yes | Choose: A user; A group; Let GAM work out which. Starts as: A user. |
| Target email | Yes |  |

```
gam create alias <Alias address> <The alias is for> <Target email>
```

### Move an alias to another user or group

Moves an existing alias from whoever has it now to a different user or group in one step (e.g. hand info@ to a new person).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Alias email | Yes | *Pick...* lists them. |
| Move to | Yes | Choose: A user; A group. |
| New owner (user or group email) | Yes | *Pick...* lists them. |

```
gam update alias <Alias email> <Move to> <New owner>
```

### Delete alias

Removes an alias. The target keeps its primary address.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Alias address | Yes | *Pick...* lists them. |

```
gam delete alias <Alias address>
```

### Alias info

Shows what an alias points to.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Alias address | Yes | *Pick...* lists them. |

```
gam info alias <Alias address>
```

### What is this address?

Tells you whether an address is a user, a group, or an alias.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Email address | Yes |  |

```
gam whatis <Email address>
```

### Export all aliases

Prints every user and group alias in the domain. To list only the aliases in ONE domain (e.g. an old secondary domain), type it in the box. To then delete them: save as a CSV file, check the list, and use 'Bulk delete aliases from a CSV' (its column is 'Alias').

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Only aliases in this domain (optional, e.g. old.example.com) |  |  |

```
gam print aliases [aliasmatchpattern .*@<Only aliases in this domain>] [todrive]
```

### BULK: create aliases from a CSV

Adds many aliases in ONE pass from a CSV - e.g. give everyone a firstname.lastname@ alias. The CSV needs an alias column and a target (user email) column; column names are case-sensitive. (For group aliases, add target in place of user in the advanced box.)

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Alias-address column header | Yes | Starts as: Alias. |
| Target-user-email column header | Yes | Starts as: Email. |

```
gam csv <CSV file> gam create alias ~<Alias-address column header> user ~<Target-user-email column header>
```

### Bulk delete aliases from a CSV (DESTRUCTIVE)

Deletes EVERY alias listed in a CSV, one per row. GAM figures out on its own whether each is a user or group alias. Point the column name at the column holding the alias addresses (the 'Alias' column from 'Export all aliases' works; change it to match your file). The target accounts keep their primary addresses. TEST on a one-row CSV first. Undo: create them again (BULK: create aliases from a CSV) - keep the CSV.

**Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| CSV file of aliases to delete | Yes | *Browse...* picks the file. |
| Column name holding the alias address | Yes | Starts as: Alias. |

```
gam csv <CSV file of aliases to delete> gam delete alias ~<Column name holding the alias address>
```
