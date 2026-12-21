Your own fields on user accounts, such as an employee number.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [List schemas](#list-schemas)
- [Schema info](#schema-info)
- [Create schema (advanced)](#create-schema-advanced)
- [Add a field to a schema](#add-a-field-to-a-schema)
- [Remove a field from a schema (DESTRUCTIVE)](#remove-a-field-from-a-schema-destructive)
- [Delete schema (DESTRUCTIVE)](#delete-schema-destructive)
- [Set a user's schema value](#set-a-users-schema-value)
- [BULK: set a schema field for many users from a CSV](#bulk-set-a-schema-field-for-many-users-from-a-csv)

---

### List schemas

Prints the custom user schemas defined for the domain.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print schemas [todrive]
```

### Schema info

Shows one schema's fields.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Schema name | Yes |  |

```
gam info schema <Schema name>
```

### Create schema (advanced)

Creates a custom user schema. Define at least one field in the advanced box, e.g. field StudentID type string endfield field GradYear type int64 endfield.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Schema name | Yes |  |
| Field definitions (see example) |  |  |

```
gam create schema <Schema name>
```

### Add a field to a schema

Adds one field to an existing custom schema (existing fields stay).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Schema name | Yes |  |
| New field name | Yes |  |
| Field type | Yes | Choose: Text; Whole number; Decimal number; True / false; Date; Email; Phone. |

```
gam update schema <Schema name> field <New field name> type <Field type> endfield
```

### Remove a field from a schema (DESTRUCTIVE)

Deletes one field from a custom schema - every user's value for it is lost. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Schema name | Yes |  |
| Field name | Yes |  |

```
gam update schema <Schema name> deletefield <Field name>
```

### Delete schema (DESTRUCTIVE)

Deletes a custom user schema and all values stored in it. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Schema name | Yes |  |

```
gam delete schema <Schema name>
```

### Set a user's schema value

Sets one custom-schema field on a user. Field is Schema.Field, e.g. SIS.StudentID.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Schema.Field e.g. SIS.StudentID | Yes |  |
| Value | Yes |  |

```
gam update user <User email> <Schema.Field> <Value>
```

### BULK: set a schema field for many users from a CSV

Sets a custom-schema field (like SIS.StudentID or SIS.GradYear) on many users in ONE pass, using a DIFFERENT value per row from a CSV. The CSV needs an email column and a value column; column names are case-sensitive. The schema and field must already exist (see 'Create schema').

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Email column header | Yes | Starts as: Email. |
| Schema.Field e.g. SIS.StudentID | Yes |  |
| Value column header | Yes | Starts as: Value. |

```
gam csv <CSV file> gam update user ~<Email column header> <Schema.Field> ~<Value column header>
```
