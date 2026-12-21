Tasks that list or export something have a **Save results to** box.

| Choice | What happens |
|---|---|
| **Screen** | The results appear in the output box |
| **Google Sheet** | GAM makes a new Google Sheet in the Drive of the account it signs in as, and shows its link |
| **CSV file on this PC** | The results go to the file you name in the next box. **Browse...** picks the place. Open it with Excel or any spreadsheet program |

## Tips

- For a list you want to sort or filter, use a Sheet or CSV file. GAM's screen output of a large
  list is hard to read.
- GAM emails a link to every new Sheet unless `todrive_noemail` is set in `gam.cfg`. You can change
  that, and the Drive folder new Sheets go to, in **Settings > Edit gam.cfg...**.
- A CSV made here can be used again: as the input of **Run for each CSV row...**, or by tasks that
  take a report, such as [Remove outside sharing listed in a report](Tasks-Drive#remove-outside-sharing-listed-in-a-report-destructive).
- To keep what is in the output box as text, click **Save output...**.

## Reports that make several files

Guided reports ask for a **Folder for the results** and put their CSV files there. It starts as
`C:\GAMExports`, which the task makes if it does not exist; choose another folder if you like. See
[Logs, records and settings files](Logs-and-Records).

> [!WARNING]
> Exports contain names, addresses and sometimes personal details. Save them where only the right
> people can open them, and delete them when you no longer need them.
