### Is GAMGUI free?

Yes. It is open source under the Apache License 2.0. GAM is free too.

### Does it work without GAM?

No. GAMGUI builds commands and `gam` does the work.

### Can GAMGUI see my password?

No. You sign in to Google in your browser while you authorize GAM. GAM keeps its authorization in its
own folder, and GAMGUI never reads it.

### Can I give it to someone who is not a super administrator?

Yes. Give the person their own GAM authorization, made with an account that has only the admin roles
they need. GAMGUI then shows every task, but Google refuses the ones the account may not do. See
[Administrators](How-To-Administrators).

### Does it work with several domains or organizations?

Yes. Domains of one Google Workspace need nothing special. For several organizations use a section in
`gam.cfg` for each one. See [gam.cfg and sections](GAM-Configuration-and-Sections).

### Will it make changes I did not ask for?

No. It runs a command only when you click **Run** (or press Ctrl+Enter). At startup it only reads:
GAM's version, the account it signs in as and whether there is an update.

### Can I see the command before it runs?

Always. It is in the preview box, and you can copy it into a terminal.

### Can I undo something?

There is no general undo. Some tasks save an undo file or a record, and Google keeps deleted users and
trashed items for a while. See [What cannot be undone](Safety-and-Security#what-cannot-be-undone).

### Can I run two tasks at the same time?

Not in one window. For long jobs save a script and run it in a terminal.

### Why do some tasks appear twice in the list?

*Common Tasks* repeats the ones used most, and *GAM Scripts (Ross Scroggs)* collects tasks made from
the scripts of GAM's lead developer. Some of those are in their own section too. A task that appears
twice is the same task.

### How do I turn off the questions about updates?

Untick **Help > Check for updates at startup** and **Help > Check for new GAM versions (once a day)**.

### Is there something like this for Microsoft 365?

Yes: [M365GUI](https://github.com/GuruGabe/M365-Command-GUI-Overlay/wiki), which does the same for the
CLI for Microsoft 365.
