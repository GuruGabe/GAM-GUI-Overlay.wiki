Read, write, format and protect Google Sheets, and work with Google Docs.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Read a range from a Sheet - CSV/Sheet](#read-a-range-from-a-sheet---csvsheet)
- [Show a spreadsheet's tabs and properties - CSV/Sheet](#show-a-spreadsheets-tabs-and-properties---csvsheet)
- [Append rows to a Sheet from a JSON file](#append-rows-to-a-sheet-from-a-json-file)
- [Write values into a Sheet range from a JSON file (DESTRUCTIVE)](#write-values-into-a-sheet-range-from-a-json-file-destructive)
- [Clear a range in a Sheet (DESTRUCTIVE)](#clear-a-range-in-a-sheet-destructive)
- [Create a spreadsheet from JSON (advanced)](#create-a-spreadsheet-from-json-advanced)
- [Protected ranges in Google Sheets - find, remove, put back, copy editors (workflow)](#protected-ranges-in-google-sheets---find-remove-put-back-copy-editors-workflow)
- [Download a Google Doc as JSON (Docs API)](#download-a-google-doc-as-json-docs-api)

---

### Read a range from a Sheet - CSV/Sheet

Prints the cells in a range of a Google Sheet - to the screen, another Sheet, or a CSV file.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User with access to the Sheet | Yes | *Pick...* lists them. |
| Spreadsheet file ID (from its URL) | Yes |  |
| Range e.g. Sheet1!A1:D50 | Yes |  |

```
gam user <User with access to the Sheet> print sheetrange <Spreadsheet file ID> range <Range> [todrive]
```

### Show a spreadsheet's tabs and properties - CSV/Sheet

Prints a spreadsheet's tabs (sheets) and settings.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User with access to the Sheet | Yes | *Pick...* lists them. |
| Spreadsheet file ID (from its URL) | Yes |  |

```
gam user <User with access to the Sheet> print sheet <Spreadsheet file ID> [todrive]
```

### Append rows to a Sheet from a JSON file

Adds rows after the existing data in a Sheet, read from a JSON file shaped like {"range": "Sheet1!A1", "values": \[\["a","b"\],\["c","d"\]\]}

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User with access to the Sheet | Yes | *Pick...* lists them. |
| Spreadsheet file ID (from its URL) | Yes |  |
| JSON file | Yes | *Browse...* picks the file. |

```
gam user <User with access to the Sheet> append sheetrange <Spreadsheet file ID> json file <JSON file>
```

### Write values into a Sheet range from a JSON file (DESTRUCTIVE)

Overwrites a range of a Sheet with values from a JSON file shaped like {"range": "Sheet1!A1:B2", "values": \[\["a","b"\],\["c","d"\]\]} Undo: open the Sheet's version history (File &gt; Version history).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User with access to the Sheet | Yes | *Pick...* lists them. |
| Spreadsheet file ID (from its URL) | Yes |  |
| JSON file | Yes | *Browse...* picks the file. |

```
gam user <User with access to the Sheet> update sheetrange <Spreadsheet file ID> json file <JSON file>
```

### Clear a range in a Sheet (DESTRUCTIVE)

Erases the values in a range of a Google Sheet (formatting stays). Undo: open the Sheet's version history (File &gt; Version history).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User with access to the Sheet | Yes | *Pick...* lists them. |
| Spreadsheet file ID (from its URL) | Yes |  |
| Range e.g. Sheet1!A1:D50 | Yes |  |

```
gam user <User with access to the Sheet> clear sheetrange <Spreadsheet file ID> range <Range>
```

### Create a spreadsheet from JSON (advanced)

Creates a new Google Sheet from a Sheets API create request in a JSON file (title, tabs, starting data).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Owner email | Yes | *Pick...* lists them. |
| JSON file | Yes | *Browse...* picks the file. |

```
gam user <Owner email> create sheet json file <JSON file>
```

### Protected ranges in Google Sheets - find, remove, put back, copy editors (workflow)

Lists the protected ranges (locked cells / tabs) in the Sheets a user owns, with who may edit them; removes the ones in that report after you type REMOVE (the report can put them back). Or copies who may edit each protected range from a Sheet to its copy - a copied Sheet keeps the ranges but only its owner can edit them.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| What to do | Yes | Choose: Find protected ranges (read-only report); Remove the ranges listed in a report (DESTRUCTIVE); Put the removed ranges back (same report); Copy protected-range editors from a Sheet to its copy. |
| Sheets' owner (email) |  | *Pick...* lists them. |
| Sheet ID or link (Find: blank = every Sheet they own; Copy: the original) |  |  |
| The copy's ID or link (Copy editors only) |  |  |
| Report file (for Remove / Put back - the Sheet-ProtectedRanges-...csv) |  | *Browse...* picks the file. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Download a Google Doc as JSON (Docs API)

Saves a Google Doc's full structure (text, styles, suggestions) as a JSON file on this PC - for scripting or records. Use Drive's download tasks for PDF / Word copies.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User with access to the Doc | Yes | *Pick...* lists them. |
| Doc file ID (from its URL) | Yes |  |
| Folder on this PC | Yes | Starts as: C:\\GAMExports. |
| Suggested edits (optional) |  | Choose: Google's default; Shown in the text; As if accepted; Left out. Starts as: Google's default. |
| Comments (optional, GAM 7.48.16+) |  | Choose: Google's default; Included; Left out. Starts as: Google's default. |

```
gam user <User with access to the Doc> get document <Doc file ID> [suggestions <Suggested edits>] [comments <Comments>] targetfolder <Folder on this PC>
```
