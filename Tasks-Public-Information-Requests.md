A public records request from start to finish: search, export, download, package and close.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Start a request - search and export (workflow)](#start-a-request---search-and-export-workflow)
- [Check a request and download its exports (workflow)](#check-a-request-and-download-its-exports-workflow)
- [Close a request - remove its holds, close the matter (DESTRUCTIVE)](#close-a-request---remove-its-holds-close-the-matter-destructive)
- [List requests (CSV)](#list-requests-csv)

---

### Start a request - search and export (workflow)

For a Public Information Request: creates ONE Vault matter, a saved search for each service you include (same people, words and dates), an optional hold, counts for Gmail and Groups, and an export per service - then saves a record of it all (request.json and Request summary.txt) in the request's folder. Google builds exports in minutes to hours: by default GAMGUI waits and downloads them into the request's folder (Stop is safe - 'Check a request' finishes later). Exports hold other people's mail and files - keep the folder somewhere only the right people can open. Search words: AND, OR, NOT and AROUND work only in CAPITALS - a lowercase 'and' / 'or' is searched as an ordinary word (budget OR invoice, not budget or invoice). Use fewer than 20 ORs. Chat search treats every word as AND, and Calendar search takes no operators.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Request number or name (e.g. PIR 2026-0147) | Yes |  |
| Requestor (optional - added to the matter's name, which Vault users see) |  |  |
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
| When the exports are made | Yes | Choose: Wait here and download them (checks every minute); Stop - I will download them later with 'Check a request'. Starts as: Wait here and download them (checks every minute). |
| Folder for requests (each request gets its own folder) | Yes | Starts as: C:\\GAMExports\\Public Information Requests. |

### Check a request and download its exports (workflow)

Shows each export's status (done / still building / failed, and the days left before Vault deletes it - 15 days after it was made) and downloads every finished export not downloaded yet into the request's folder, one folder per service. Run it again later for the rest. 'Finish the request' makes whatever a stopped Start did not (saved searches, holds, exports), redoes failed exports, then waits and downloads them like Start does. 'Package the request' makes ONE .zip to hand over - every downloaded file, Request summary.txt and Files.csv (not request.json) - with its SHA-256 beside it.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| The request's record (request.json) - or leave blank and give the matter |  | *Browse...* picks the file. |
| Or the matter's name or ID (when there is no record) |  | *Pick...* lists them. |
| What to do | Yes | Choose: Check and download; Finish the request - make what is missing, redo failed exports; Package the request for hand-over (one .zip with its checksum). Starts as: Check and download. |
| Folder for requests (each request gets its own folder) | Yes | Starts as: C:\\GAMExports\\Public Information Requests. |

### Close a request - remove its holds, close the matter (DESTRUCTIVE)

After you type CLOSE: removes the request's holds and closes its Vault matter. Downloaded files, the record and the matter stay (a closed matter can be reopened in Vault).

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| The request's record (request.json) - or leave blank and give the matter |  | *Browse...* picks the file. |
| Or the matter's name or ID (when there is no record) |  | *Pick...* lists them. |
| Folder for requests (each request gets its own folder) | Yes | Starts as: C:\\GAMExports\\Public Information Requests. |

### List requests (CSV)

Every Public Information Request matter GAMGUI started (found by its description), open or closed, with its matter ID and collaborators. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Folder for the results | Yes | Starts as: C:\\GAMExports. |
