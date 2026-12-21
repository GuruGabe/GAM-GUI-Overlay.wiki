The Report builder makes one script that runs a set of reports. Schedule it once and the results are
waiting every morning. The reports only read; they change nothing in Google.

![The Report builder window](images/reportbuilder.png)

## Making the script

1. Choose **Reports > Report builder...**.
2. Tick the reports you want. Some have a box of their own, such as how many failed sign-ins count
   as *many*.
3. Choose the period. *Yesterday* is the usual one for a script that runs every morning.
4. Choose the **Output folder**, or leave it blank for a *Reports* folder next to the script.
5. Choose the **Script type**: `.bat` for Windows, `.sh` for macOS and Linux.
6. Click **Preview script** to look at it, then **Save script...**.
7. Schedule it as described in [Scripts and schedules](Scripts-and-Schedules).

**Open a saved report script...** loads the choices of a script back into the window so you can
change them.

## Where the results go

Each report gets its own folder, with one folder per day inside it:

```
Reports\Sign-ins from outside\12-21-2026\...csv
```

**Delete dated report folders older than** keeps the folder from growing for ever. `0` keeps
everything. It only touches the dated folders the script made.

## The reports

| Report | What you get |
|---|---|
| Admin activity | Everything every administrator did, one file per administrator |
| Group membership changes | Every member added or removed, and by whom |
| Admin role changes | Roles given, removed, created or edited |
| App access and SSO changes | API access, trusted and blocked apps, single sign-on changes |
| Account changes | Accounts created, deleted, suspended, renamed, moved or given a new password |
| Password changes | People who changed their password |
| Sign-ins from outside your countries | Successful sign-ins from countries you did not list |
| Accounts disabled for a leaked password | Accounts Google locked |
| Suspicious sign-ins | Sign-ins Google flagged |
| Users with many failed sign-ins | One row for each person at or over your number |
| Storage used per user | Drive, Gmail and Photos |
| Active accounts not signed in lately | Includes accounts that never signed in |
| Accounts without 2-Step Verification | Who still needs it |
| Suspended accounts | With the reason and date |
| Chromebooks not used lately | Not synced for the number of days you choose |
| Files shared outside your domains | What was shared, by whom, with whom |
| Accounts using the default profile picture | Everyone, or one OU |

## Google Sheets and email

- **Also update a Google Sheet:** paste the Sheet's link and a **Tab** name next to a report. Every
  run replaces that tab. **Sheets account** is the account that writes to it; blank means the
  account GAM signs in as.
- **Email summary:** send one after every run, or only when a security report found something. It
  lists how many rows each report has and can attach the CSV files. GAM sends the message, so no
  email password is stored.

## Acting on a report

Open *Files shared outside your domains* in a spreadsheet, delete the rows for files that should
stay shared, and save it. Then run [Remove outside sharing listed in a report](Tasks-Drive#remove-outside-sharing-listed-in-a-report-destructive) with that
file. An undo file is saved first.
