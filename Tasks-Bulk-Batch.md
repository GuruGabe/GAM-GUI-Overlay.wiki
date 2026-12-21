Run any command for each row of a CSV file or Google Sheet, and tools that prepare CSV files.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Bulk: run a command for each CSV row](#bulk-run-a-command-for-each-csv-row)
- [Bulk: run a command for each Google Sheet row](#bulk-run-a-command-for-each-google-sheet-row)
- [CSV: join two files on a column](#csv-join-two-files-on-a-column)
- [CSV: add each user's OU (by an email column)](#csv-add-each-users-ou-by-an-email-column)
- [CSV: add Chromebook device IDs (by a serial number column)](#csv-add-chromebook-device-ids-by-a-serial-number-column)
- [CSV: combine rows - one row per key, values joined](#csv-combine-rows---one-row-per-key-values-joined)
- [CSV: count rows per value](#csv-count-rows-per-value)
- [CSV: count rows](#csv-count-rows)
- [CSV: remove duplicate rows (by a column)](#csv-remove-duplicate-rows-by-a-column)
- [CSV: values found in every file (e.g. emails)](#csv-values-found-in-every-file-eg-emails)
- [CSV: JSON column to a .json file](#csv-json-column-to-a-json-file)
- [CSV: one row per numbered item (e.g. parents.0, parents.1)](#csv-one-row-per-numbered-item-eg-parents0-parents1)

---

### Bulk: run a command for each CSV row

Pick a CSV file, then type the gam command to run for each row, using \~ColumnName where a cell value goes. Example (CSV has columns email,cal): user \~email add calendars \~cal selected true - runs once per row. ALWAYS test on a small CSV first.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Command per row - required, use \~Column for cells |  |  |

```
gam csv <CSV file> gam
```

### Bulk: run a command for each Google Sheet row

Same as the CSV version but reads a Google Sheet. Give an admin who can open the sheet, the sheet's file ID (the long part of its URL), and the tab name, then the command using \~ColumnName.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| Admin who can open the sheet | Yes |  |
| Sheet file ID (from the URL) | Yes |  |
| Tab name e.g. Sheet1 | Yes |  |
| Command per row - required, use \~Column for cells |  |  |

```
gam csv gsheet <Admin who can open the sheet> id:<Sheet file ID> <Tab name> gam
```

### CSV: join two files on a column

Adds the columns of a second CSV file to each row of the first, matching a column (e.g. email) - like VLOOKUP. A name the first file already has gets '.file2'. Writes a new file; the input files are not changed.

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

### CSV: add each user's OU (by an email column)

Adds orgUnitPath to every row of a CSV, looked up from its email column (GAM lists every user's OU first - read-only). Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Column holding the user email addresses | Yes | Starts as: email. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV: add Chromebook device IDs (by a serial number column)

Adds deviceId to every row of a CSV of Chromebook serial numbers (GAM lists every Chromebook's serial first - read-only), so later commands can use the ID directly - much quicker on many devices. Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Column holding the serial numbers | Yes | Starts as: serialNumber. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV: combine rows - one row per key, values joined

One row per value of a key column with all its values from another column joined - e.g. one row per course with all its students, ready for a bulk command. Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Key column - one row per value of it | Yes |  |
| Values column - its values are joined | Yes |  |
| Other columns to keep from each key's first row (comma separated) |  |  |
| Join the values with | Yes | Choose: Spaces (what GAM's csvkmd / \~\~ lists expect); Commas; Semicolons. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV: count rows per value

How many rows hold each value of a column, most first. Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Column (as in its header row) | Yes |  |
| Show values found at least this many times | Yes | Starts as: 1. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV: count rows

How many data rows a CSV file has (the header row not counted).

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |

### CSV: remove duplicate rows (by a column)

Keeps the first row for each value of a column and leaves out the rest. Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Column (as in its header row) | Yes |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV: values found in every file (e.g. emails)

The values of a column that appear in ALL the files - e.g. users found in several report CSVs. Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV files, separated by ; (2 or more) | Yes |  |
| Column to compare (the same name in every file) | Yes | Starts as: email. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV: JSON column to a .json file

Writes the JSON column of a CSV made with formatjson as one .json file (a list of the objects). Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| JSON column | Yes | Starts as: JSON. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### CSV: one row per numbered item (e.g. parents.0, parents.1)

Turns numbered columns (parents.0.id, parents.1.id...) into one row per item with a single parents.id column. Writes a new file; the input files are not changed.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Numbered columns' name, e.g. parents for parents.0.id, parents.1.id | Yes |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
