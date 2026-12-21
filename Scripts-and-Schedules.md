**Save as script...** turns the command in the preview into a file you can run later, without
opening GAMGUI: a `.bat` file on Windows or a `.sh` file on macOS and Linux.

## Saving a script

1. Set up the task and check the preview. Run it once to be sure it does what you want.
2. Click **Save as script...** and choose where to keep the file.

The script runs exactly the command you saw, with the same GAM and the same `gam.cfg`. Each run is
written, with the time, to a *Logs* folder next to the script, and the script ends with GAM's exit
code so a scheduler can tell whether it worked.

GAMGUI warns you before it saves a command that contains a password, which would be stored as plain
text, and before it saves one that deletes, because a script does not ask first.

## Scheduling it on Windows

1. Open **Task Scheduler** and choose **Create Task...**.
2. **General:** give it a name. Choose the account that has the GAM authorization, and select *Run
   whether user is logged on or not*.
3. **Triggers:** add the day and time.
4. **Actions:** choose *Start a program* and pick the `.bat` file.
5. Right-click the new task, choose **Run**, and look in the *Logs* folder.

Keep the script in a folder only you or administrators can change, whose path has none of these
characters: `& ( ) % ^ !`. A script that runs with administrator rights from a folder other people
can change is a way in for them.

## Scheduling it on macOS and Linux

Run `chmod +x` on the script, run it once by hand, then add it to `crontab -e` with its full path.
This line runs it at 6:00 every morning:

```
0 6 * * * /home/admin/scripts/nightly-export.sh
```

## Several reports in one script

For daily reports, use the [Report builder](Report-Builder). It makes one script that runs all of
them, files the results by date and can email a summary.
