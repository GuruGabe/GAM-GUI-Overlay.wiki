Printers that Chromebooks and Chrome users get from the Admin console.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [List printers](#list-printers)
- [Printer info](#printer-info)
- [List printer models](#list-printer-models)
- [Create printer (advanced)](#create-printer-advanced)
- [Update a printer](#update-a-printer)
- [Delete printer (DESTRUCTIVE)](#delete-printer-destructive)

---

### List printers

Prints the Chrome printers registered in the domain.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print printers [todrive]
```

### Printer info

Shows details for one Chrome printer by ID.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Printer ID | Yes | *Pick...* lists them. |

```
gam info printer <Printer ID>
```

### List printer models

Prints the printer models Chrome supports (for makeandmodel values).

Only reads - Results to screen, Google Sheet or CSV.

```
gam print printermodels [todrive]
```

### Create printer (advanced)

Registers a Chrome printer. Provide attributes in the advanced box, e.g. displayname "Library HP" ou /Staff makeandmodel "HP LaserJet" uri ipp://... (double quotes around text with spaces).

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| Printer attributes (see example) |  |  |

```
gam create printer
```

### Update a printer

Changes a Chrome printer. Put the changes in the box, e.g. displayname "Library Printer" description "Room 12" ou /Library

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Printer ID | Yes | *Pick...* lists them. |
| Changes (required, see example) | Yes |  |

```
gam update printer <Printer ID>
```

### Delete printer (DESTRUCTIVE)

Removes a Chrome printer by ID. Undo: none in GAM - create it again if needed.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Printer ID | Yes | *Pick...* lists them. |

```
gam delete printer <Printer ID>
```
