Most boxes show an example in their label. Follow its shape.

## Buttons next to the boxes

| Button | What it does |
|---|---|
| **Pick...** | Lists what the box takes: users, groups, courses, Shared Drives, rooms, Chromebooks and so on |
| **Browse OUs...** | Shows your organizational units as a tree |
| **Browse...** | Picks a file or folder on this computer |

### Picking a person or group

![Choosing a user from the Pick... list](images/user_picker.png)

1. Click **Pick...**.
2. Type part of the name or address in **Find**.
3. Double-click the right line, or press **Enter** when only one is left.

The list is read from Google once and kept while GAMGUI is open. Click **Refresh list** after you
create a new account. Up to 500 matches are shown at a time; keep typing to narrow it down. A box
that takes a person *or* a group lists both, and the **Type** column says which is which.

For **Chromebooks** and **mobile devices**, type the start of a serial number, a word of the asset
tag or the start of the user's address, then click **Search**.

For **Classroom courses**, only active ones are listed first. Tick **Include archived courses** to
see the rest.

### Picking an organizational unit

![Choosing an OU from the tree](images/ou_picker.png)

Click the arrow next to an OU to see what is inside it, or type part of its name in **Find**.
Double-click the one you want. You can also type the path yourself. It always starts with a slash:
`/Staff/Building1`. The slash alone means the whole organization.

## Kinds of boxes

- **Email address:** the whole address, such as `user@example.com`.
- **Dropdown:** choose one. The choices say what they do.
- **Several values:** separate them with commas unless the label says otherwise.
- **File or folder ID:** the long code in the web address of a Drive file, between `/d/` and the
  next slash. For a folder it is the last part of the address.
- **License:** the license's name (`Google Workspace for Education Plus`), GAM's short name for it
  (`gwep`) or its SKU number (`1010310008`). A License column in a CSV file takes the same.
- **Search or query:** Google's own search language, for example `in:trash from:boss@example.com`
  in Gmail or `name contains 'Budget'` in Drive. The label shows an example. **GAM docs** opens the
  page that explains it.

## Dates and times

Type dates as `10-31-2026` (or `2026-10-31`) and times as `5:30 PM` (or `17:30`), in your own time
zone. GAMGUI converts them to the form Google needs and shows the result in the preview. A few
boxes that go straight to Google ask for the form `YYYY-MM-DD`; their labels say so. Some also take
a time from now, such as `+90d` for 90 days.

## Extra arguments (advanced)

Almost every task ends with this optional box. Whatever you type is added to the end of the GAM
command, so you can use a GAM option that has no box of its own. For example, `fields name,mimetype`
on a Drive list. Put a value with spaces in straight double quotes. Click **Syntax** to see the
options your GAM accepts.

## Pasted text

Word, Outlook and chat programs often change quotation marks to curly ones and add invisible
characters. GAMGUI cleans these out of address and ID boxes. If GAM reports a value *quoted with
curly (smart) quotes*, type the quotes again as straight ones.
