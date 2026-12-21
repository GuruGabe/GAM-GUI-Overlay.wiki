GAM is powerful: one command can change every account you have. GAMGUI adds questions and dry runs, but
you decide. These habits prevent nearly all accidents.

## Before you change something

1. **Check who and where.** Look at *signs in as* and **Section** at the top of the window.
2. **Look first.** Run a task that lists the same accounts, messages or files.
3. **Use Preview (dry run)** when the task has it.
4. **Test on one.** One test account, or the first two rows of the CSV.
5. **Read the question.** The confirmation shows the exact command. If it names an OU or group you did
   not expect, click **No**.

## What cannot be undone

| Action | Can you get it back? |
|---|---|
| Delete a user | Yes, for 20 days, with [Undelete user](Tasks-Users#undelete-user) |
| Trash messages or files | Yes, for about 30 days |
| **Delete** messages (Email Cleanup) | No |
| Purge files, empty the trash | No |
| Delete a group | No. A new group with the same address has no members, settings or access |
| Synchronize a group | Only if you exported the members first |
| Wipe or powerwash a Chromebook | No. Files saved only on the device are lost |
| Deprovision a Chromebook | Only by enrolling it by hand |

Before you synchronize or delete a group, save its members with
[Export all groups + members](Tasks-Groups#export-all-groups--members).

## Passwords

- Leave the password box blank when you can. GAMGUI makes a strong random one and shows it once.
- Passwords and keys are shown as `********` in the session log.
- Do not save a script that contains a password.
- Give people their password by phone or in person, not in a group chat.

## Protecting GAM

Anyone who can read GAM's files can act as you.

- Keep the `gam.cfg` folder where only you can open it.
- Keep GAM and GAMGUI in folders only administrators can change. See
  [the folder warning](Install-GAMGUI#the-folder-warning).
- Give each administrator their own GAM authorization, with only the scopes they need.
- [Rotate GAM's service-account key](Tasks-OAuth-Setup#rotate-gams-service-account-key-destructive) makes a new key if you think the old one was
  copied.
- When an administrator leaves, remove their role *and* their GAM authorization.

## Privacy

Exports, logs and evidence folders hold personal information, and in a school that includes student
records. Keep them only as long as you need them, in a place only the right people can open. Remove
names and addresses before you post a question or a problem report in public.

## What GAMGUI sends out

GAMGUI starts `gam` on your computer, and GAM talks to Google. GAMGUI itself contacts only GitHub, to
look for new versions of GAMGUI and GAM and to download them when you agree. It sends no usage data
and nothing about your organization.
