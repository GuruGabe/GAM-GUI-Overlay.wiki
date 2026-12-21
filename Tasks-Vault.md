Matters, holds, searches and exports for investigations and legal cases.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Matters**

- [Create a matter - searches, holds and exports (workflow)](#create-a-matter---searches-holds-and-exports-workflow)
- [Check a matter and download its exports (workflow)](#check-a-matter-and-download-its-exports-workflow)
- [Close a matter - remove its holds, close it (DESTRUCTIVE)](#close-a-matter---remove-its-holds-close-it-destructive)
- [List matters](#list-matters)
- [Matter info](#matter-info)
- [Create matter](#create-matter)
- [Update matter (name / description / collaborators)](#update-matter-name--description--collaborators)
- [Close matter](#close-matter)
- [Reopen matter](#reopen-matter)
- [Delete matter (DESTRUCTIVE)](#delete-matter-destructive)
- [Undelete matter](#undelete-matter)

**Holds**

- [List holds](#list-holds)
- [Hold info](#hold-info)
- [Create hold](#create-hold)
- [Update hold (add/remove accounts)](#update-hold-addremove-accounts)
- [Delete hold (DESTRUCTIVE)](#delete-hold-destructive)

**Saved searches**

- [List saved queries (CSV/Sheet)](#list-saved-queries-csvsheet)
- [Saved query info](#saved-query-info)
- [Create a saved search query](#create-a-saved-search-query)
- [Copy a saved search to another matter](#copy-a-saved-search-to-another-matter)
- [Count matching items (before exporting)](#count-matching-items-before-exporting)
- [Delete a saved query (DESTRUCTIVE)](#delete-a-saved-query-destructive)

**Exports &amp; downloads**

- [List exports](#list-exports)
- [Export info](#export-info)
- [Create export](#create-export)
- [Download export](#download-export)
- [Delete export (DESTRUCTIVE)](#delete-export-destructive)
- [Download a Takeout export bucket](#download-a-takeout-export-bucket)
- [Copy a Takeout bucket to your own bucket](#copy-a-takeout-bucket-to-your-own-bucket)
- [Download one Cloud Storage file](#download-one-cloud-storage-file)

---

## Matters

### Create a matter - searches, holds and exports (workflow)

Creates ONE Vault matter step by step: a saved search for each service you include (same people, words and dates), an optional hold, counts for Gmail and Groups, and - unless you choose 'No exports now' - an export per service, which GAMGUI waits for and downloads into the matter's folder (Stop is safe - 'Check a matter' finishes later). A record of it all (matter.json and Matter summary.txt) is saved in that folder. Exports hold other people's mail and files - keep the folder somewhere only the right people can open. Search words: AND, OR, NOT and AROUND work only in CAPITALS - a lowercase 'and' / 'or' is searched as an ordinary word (budget OR invoice, not budget or invoice). Use fewer than 20 ORs. Chat search treats every word as AND, and Calendar search takes no operators.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Matter name (also the name of its folder) | Yes |  |
| Description (optional - Vault users see it) |  |  |
| Gmail | Yes | Choose: Include - search Gmail; Leave out. Starts as: Include - search Gmail. |
| Drive | Yes | Choose: Include - search Drive; Leave out. Starts as: Include - search Drive. |
| Chat | Yes | Choose: Include - search Chat; Leave out. Starts as: Include - search Chat. |
| Calendar | Yes | Choose: Include - search Calendar; Leave out. Starts as: Leave out. |
| Groups | Yes | Choose: Include - search Groups; Leave out. Starts as: Leave out. |
| Gemini | Yes | Choose: Include - search Gemini; Leave out. Starts as: Leave out. |
| Gemini in Workspace apps | Yes | Choose: Include - search Gemini in Workspace apps; Leave out. Starts as: Leave out. |
| Whose data | Yes | Choose: These people (emails, comma separated); People in a CSV column (file:column); A group's members; An OU (and its sub-OUs); Everyone in the domain (very large). |
| Emails / file:column / group / OU path (blank only for Everyone) |  |  |
| Groups to search (group addresses - Groups only) |  |  |
| Search words (blank = everything in the dates; AND / OR / NOT in CAPITALS) |  |  |
| From date (YYYY-MM-DD, optional) |  |  |
| To date (YYYY-MM-DD, optional, included) |  |  |
| Gmail only: From (optional) |  |  |
| Gmail only: To (optional) |  |  |
| Gmail only: Subject words (optional) |  |  |
| Also place a hold (preserve the data while the request is open) | Yes | Choose: No; Yes - add a hold per service. Starts as: No. |
| Gmail export format | Yes | Choose: MBOX; PST (Outlook). Starts as: MBOX. |
| Collaborators - share the matter with (emails, optional) |  |  |
| Exports | Yes | Choose: Make exports - wait here and download them (checks every minute); Make exports - I will download them later with 'Check a matter'; No exports now - saved searches only. Starts as: Make exports - wait here and download them (checks every minute). |
| Folder for matters (each matter gets its own folder) | Yes | Starts as: C:\\GAMExports\\Vault matters. |

### Check a matter and download its exports (workflow)

For a matter made with 'Create a matter': shows each export's status (done / still building / failed, and the days left before Vault deletes it - 15 days after it was made) and downloads every finished export not downloaded yet into the matter's folder, one folder per service. Run it again later for the rest. 'Finish the matter' makes whatever is missing - saved searches, holds (when chosen) and exports, also for a matter made without exports - redoes failed exports, then waits and downloads them. 'Package the matter' makes ONE .zip - every downloaded file, Matter summary.txt and Files.csv (not matter.json) - with its SHA-256 beside it.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| The matter's record (matter.json) - or leave blank and give the matter |  | *Browse...* picks the file. |
| Or the matter's name or ID (when there is no record) |  | *Pick...* lists them. |
| What to do | Yes | Choose: Check and download; Finish the matter - make what is missing (exports too), redo failed exports; Package the matter (one .zip with its checksum). Starts as: Check and download. |
| Folder for matters (each matter gets its own folder) | Yes | Starts as: C:\\GAMExports\\Vault matters. |

### Close a matter - remove its holds, close it (DESTRUCTIVE)

After you type CLOSE: removes the matter's holds and closes it. Downloaded files, the record and the matter stay (a closed matter can be reopened with 'Reopen matter').

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| The matter's record (matter.json) - or leave blank and give the matter |  | *Browse...* picks the file. |
| Or the matter's name or ID (when there is no record) |  | *Pick...* lists them. |
| Folder for matters (each matter gets its own folder) | Yes | Starts as: C:\\GAMExports\\Vault matters. |

### List matters

Prints Vault matters. Optionally filter by state.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| State (optional) |  | Choose: (blank); Open; Closed; Deleted. |

```
gam print matters [matterstate <State>] [todrive]
```

### Matter info

Shows a matter's details. 'full' also lists its holds and permissions.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Matter (name or ID) | Yes | *Pick...* lists them. |
| Detail | Yes | Choose: Basic; Full (also who can see the matter). Starts as: Basic. |

```
gam info matter <Matter> <Detail>
```

### Create matter

Creates a Vault matter (the container that holds legal holds and exports). Collaborators are people allowed to work in the matter.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Matter name | Yes |  |
| Description (optional) |  |  |
| Collaborator email(s), comma separated (optional) |  |  |

```
gam create matter name <Matter name> [description <Description>] [collaborators <Collaborator email(s)>]
```

### Update matter (name / description / collaborators)

Renames a matter, changes its description, or adds/removes collaborators. Leave a field blank to leave it unchanged.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Matter (name or ID) | Yes | *Pick...* lists them. |
| New name (optional) |  |  |
| New description (optional) |  |  |
| Add collaborator(s), comma separated (optional) |  |  |
| Remove collaborator(s), comma separated (optional) |  |  |

```
gam update matter <Matter> [name <New name>] [description <New description>] [addcollaborators <Add collaborator(s)>] [removecollaborators <Remove collaborator(s)>]
```

### Close matter

Closes a matter. Its holds are released. It can be reopened later.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Matter (name or ID) | Yes | *Pick...* lists them. |

```
gam close matter <Matter>
```

### Reopen matter

Reopens a previously closed matter.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Matter (name or ID) | Yes | *Pick...* lists them. |

```
gam reopen matter <Matter>
```

### Delete matter (DESTRUCTIVE)

Deletes a matter. The matter must be closed first. Recoverable with Undelete for a limited time.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Matter (name or ID) | Yes | *Pick...* lists them. |

```
gam delete matter <Matter>
```

### Undelete matter

Restores a recently deleted matter.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Matter (name or ID) | Yes | *Pick...* lists them. |

```
gam undelete matter <Matter>
```

## Holds

### List holds

Prints the holds in one or more matters (comma separate matter IDs).

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Matter(s) (name/ID, comma separated, optional) |  | *Pick...* lists them. |

```
gam print holds [matters <Matter(s)>] [todrive]
```

### Hold info

Shows a hold's scope, corpus, and query.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Hold (name, or id:&lt;ID&gt;) | Yes |  |
| Matter (name or ID) | Yes | *Pick...* lists them. |

```
gam info hold <Hold> matter <Matter>
```

### Create hold

Places a legal hold. Corpus is the data type. Scope it to specific accounts (comma separated) OR an OU. Query/terms/date-range options go in the advanced box, e.g. terms project falcon \| starttime 2025-01-01 endtime 2025-12-31. Search words: AND, OR, NOT and AROUND work only in CAPITALS - a lowercase 'and' / 'or' is searched as an ordinary word (budget OR invoice, not budget or invoice). Use fewer than 20 ORs. Chat search treats every word as AND, and Calendar search takes no operators.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Matter (name or ID) | Yes | *Pick...* lists them. |
| Hold name | Yes |  |
| Data type | Yes | Choose: Gmail; Drive; Groups; Calendar; Chat; Voice; Gemini; Gemini in Workspace apps. |
| Account email(s), comma separated (optional) |  |  |
| OU path instead of accounts (optional) |  | *Pick...* lists them. |

```
gam create hold matter <Matter> name <Hold name> corpus <Data type> [accounts <Account email(s)>] [orgunit <OU path instead of accounts>]
```

### Update hold (add/remove accounts)

Adds or removes held accounts on an existing hold. Comma separate multiple addresses.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Hold (name, or id:&lt;ID&gt;) | Yes |  |
| Matter (name or ID) | Yes | *Pick...* lists them. |
| Add account(s) (optional) |  |  |
| Remove account(s) (optional) |  |  |

```
gam update hold <Hold> matter <Matter> [addaccounts <Add account(s)>] [removeaccounts <Remove account(s)>]
```

### Delete hold (DESTRUCTIVE)

Removes a legal hold. Held data is no longer preserved by this hold. Undo: create the hold again - anything deleted while no hold applied may be gone for good.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Hold (name, or id:&lt;ID&gt;) | Yes |  |
| Matter (name or ID) | Yes | *Pick...* lists them. |

```
gam delete hold <Hold> matter <Matter>
```

## Saved searches

### List saved queries (CSV/Sheet)

Prints the saved search queries in one or more matters.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Matter(s) (name/ID, comma separated, optional) |  | *Pick...* lists them. |

```
gam print vaultqueries [matters <Matter(s)>] [todrive]
```

### Saved query info

Shows one saved query's scope and search terms.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Saved query (name or ID) | Yes |  |
| Matter (name or ID) | Yes | *Pick...* lists them. |

```
gam info vaultquery <Saved query> matter <Matter>
```

### Create a saved search query

Saves a reusable search inside a matter (the same thing as a saved query in the Vault web UI). Scope it to accounts (comma separated) OR an OU. Search terms and date range go in the advanced box, e.g. terms project falcon \| starttime 2025-01-01 endtime 2025-12-31. Search words: AND, OR, NOT and AROUND work only in CAPITALS - a lowercase 'and' / 'or' is searched as an ordinary word (budget OR invoice, not budget or invoice). Use fewer than 20 ORs. Chat search treats every word as AND, and Calendar search takes no operators.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Matter (name or ID) | Yes | *Pick...* lists them. |
| Saved query name | Yes |  |
| Data type | Yes | Choose: Gmail; Drive; Groups; Calendar; Chat; Voice; Gemini; Gemini in Workspace apps. |
| Account email(s), comma separated (optional) |  |  |
| OU path instead of accounts (optional) |  | *Pick...* lists them. |

```
gam create vaultquery <Matter> name <Saved query name> corpus <Data type> [accounts <Account email(s)>] [orgunit <OU path instead of accounts>]
```

### Copy a saved search to another matter

Copies a saved Vault search (query) into another matter - reuse a search across investigations.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Source matter (name or ID) | Yes | *Pick...* lists them. |
| Saved search (name or ID) | Yes |  |
| Target matter (name or ID) | Yes | *Pick...* lists them. |

```
gam copy vaultquery <Source matter> <Saved search> targetmatter <Target matter>
```

### Count matching items (before exporting)

Reports how many messages match a search, so you can size an export before you run it. Scope to accounts (comma separated) OR an OU. Add date range in the advanced box, e.g. starttime 2025-01-01 endtime 2025-12-31. Search words: AND, OR, NOT and AROUND work only in CAPITALS - a lowercase 'and' / 'or' is searched as an ordinary word (budget OR invoice, not budget or invoice). Use fewer than 20 ORs. Chat search treats every word as AND, and Calendar search takes no operators.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Matter (name or ID) | Yes | *Pick...* lists them. |
| Data type | Yes | Choose: Gmail; Groups. |
| Account email(s), comma separated (optional) |  |  |
| OU path instead of accounts (optional) |  | *Pick...* lists them. |

```
gam print vaultcounts matter <Matter> corpus <Data type> [accounts <Account email(s)>] [orgunit <OU path instead of accounts>] [todrive]
```

### Delete a saved query (DESTRUCTIVE)

Deletes a saved search query from a matter. Exports already made from it are not affected. Undo: create it again (Create a saved search query).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Saved query (name or ID) | Yes |  |
| Matter (name or ID) | Yes | *Pick...* lists them. |

```
gam delete vaultquery <Saved query> matter <Matter>
```

## Exports &amp; downloads

### List exports

Prints all Vault exports.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print exports [todrive]
```

### Export info

Shows an export's status (check here before downloading) and details.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Export (name, or id:&lt;ID&gt;) | Yes |  |
| Matter (name or ID) | Yes | *Pick...* lists them. |

```
gam info export <Export> matter <Matter>
```

### Create export

Starts a Vault export. Scope to accounts (comma separated) OR an OU. Format and region options are in the advanced box, e.g. format mbox \| region us \| starttime 2025-01-01 endtime 2025-12-31. Gemini exports are XML and Gemini in Workspace apps exports are JSON (GAM chooses; Gemini in Workspace apps needs GAM 7.57.00 or newer). Search words: AND, OR, NOT and AROUND work only in CAPITALS - a lowercase 'and' / 'or' is searched as an ordinary word (budget OR invoice, not budget or invoice). Use fewer than 20 ORs. Chat search treats every word as AND, and Calendar search takes no operators.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Matter (name or ID) | Yes | *Pick...* lists them. |
| Export name | Yes |  |
| Data type | Yes | Choose: Gmail; Drive; Groups; Calendar; Chat; Voice; Gemini; Gemini in Workspace apps. |
| Account email(s), comma separated (optional) |  |  |
| OU path instead of accounts (optional) |  | *Pick...* lists them. |

```
gam create export matter <Matter> name <Export name> corpus <Data type> [accounts <Account email(s)>] [orgunit <OU path instead of accounts>]
```

### Download export

Downloads a finished export's files. By default they land in the current folder; add targetfolder C:\\path in the advanced box to choose where.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Export (name, or id:&lt;ID&gt;) | Yes |  |
| Matter (name or ID) | Yes | *Pick...* lists them. |

```
gam download export <Export> matter <Matter>
```

### Delete export (DESTRUCTIVE)

Deletes an export and its generated files from Vault. Undo: none in GAM - create a new export if needed.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Export (name, or id:&lt;ID&gt;) | Yes |  |
| Matter (name or ID) | Yes | *Pick...* lists them. |

```
gam delete export <Export> matter <Matter>
```

### Download a Takeout export bucket

Downloads every file in a Google Takeout (data export) storage bucket into a folder on this PC. These exports can be very large.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Bucket e.g. takeout-export-6454fb47-... | Yes |  |
| Folder on this PC | Yes | Starts as: C:\\GAMExports. |

```
gam download storagebucket <Bucket> targetfolder <Folder on this PC>
```

### Copy a Takeout bucket to your own bucket

Copies a Takeout export bucket into another Cloud Storage bucket you own (optionally under a folder prefix), before the export expires.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Source bucket (takeout-export-...) | Yes |  |
| Target bucket | Yes |  |
| Target folder prefix (optional) e.g. export\_2027/ |  |  |

```
gam copy storagebucket sourcebucket <Source bucket> targetbucket <Target bucket> [targetprefix <Target folder prefix>]
```

### Download one Cloud Storage file

Downloads a single object from Cloud Storage. Name looks like gs://bucket/path/file or bucket/path/file.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Object e.g. gs://bucket/path/file.zip | Yes |  |
| Folder on this PC | Yes | Starts as: C:\\GAMExports. |

```
gam download storagefile <Object> targetfolder <Folder on this PC>
```
