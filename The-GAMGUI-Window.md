![The parts of the GAMGUI window](images/favorites.png)

## The top of the window

| Part | What it is for |
|---|---|
| **Settings, Reports, View, Help** | The menus. See [Settings and menus](Settings-and-Menus) |
| **Section** | Which `gam.cfg` section - that is, which Google Workspace - commands run against. *(default)* is your normal one. **+** adds a section name to the list |
| **Locate gam.cfg...** | Choose the GAM settings file to use |
| **Locate gam.exe...** | Choose the GAM program to use |
| **gam:** line | The GAM program and version, the `gam.cfg` in use, and the account GAM signs in as |

Look at *signs in as* before you make changes, especially if you look after more than one
organization. Results saved to a Google Sheet also land in that account's Drive.

## The task list, on the left

Tasks are grouped in sections, and inside each section under headings. Click the arrow to open a
section, then click a task.

- **Search** looks through the names, descriptions and GAM commands of every task. Every word you
  type must match, in any order: `forwarding off` finds the task that turns forwarding off.
  Everyday words work too: `disable user` finds Suspend, `mfa` finds 2-Step Verification and
  `erase chromebook` finds Powerwash.
- **Favorites**, at the top, holds the tasks you chose. Select a task and click **+ Favorite**, or
  right-click it. **- Favorite** takes it off again.
- **Recent** holds the last 10 tasks you ran, newest first. Right-click the heading and choose
  **Clear the Recent list** to empty it.
- **Run ANY GAM command (advanced)**, at the bottom, is a box for typing a GAM command yourself.
  See [Running any GAM command](Any-GAM-Command).

## The work area, on the right

1. **The description** says what the task does and what to watch out for. Read it the first time
   you use a task.
2. **The boxes** are the form. A star (\*) marks a box you must fill in.
3. **Command preview (editable)** is the exact GAM command. It updates as you type.
4. **The buttons** run it, preview it, save it and explain it.
5. **The output box** shows GAM's answer while it arrives.

### Buttons above the preview

| Button | What it does |
|---|---|
| **+ Favorite** / **- Favorite** | Adds the task to Favorites, or removes it |
| **Syntax** | Shows the exact syntax of the command from the reference that came with *your* GAM. It works without the internet, and its **Find** box searches every GAM command |
| **GAM docs** | Opens GAM's own web page about this command |
| **Save as script...** | Saves the command as a script. See [Scripts and schedules](Scripts-and-Schedules) |
| **Copy** | Copies the command |
| **Build** | Builds the command from the boxes again, which undoes changes you typed in the preview |

### Buttons below the preview

| Button | What it does |
|---|---|
| **Run** | Runs the command in the preview |
| **Preview (dry run)** | Shows what would change without changing it. Only on tasks that support it. See [Preview (dry run)](Preview-Before-You-Run) |
| **Stop** | Stops the running command. Work already done is not undone |
| **Run for each CSV row...** | Runs the task once for every row of a spreadsheet. See [Doing it for many at once](Many-at-Once) |
| **Save output...** | Saves the output box to a text file |
| **Clear output** | Empties the output box |

## Keyboard shortcuts

| Keys | What they do |
|---|---|
| **Ctrl+F** | Go to the Search box |
| **Enter** (in Search) | Open the first match |
| **Esc** (in Search) | Clear the search |
| **Ctrl+Enter** | Run the task, with the same questions as the **Run** button |
| **F1** | Open the GAM documentation for the task |
| **Ctrl +**, **Ctrl -**, **Ctrl 0** | Larger text, smaller text, normal size |

## Making it easier to read

**View > Larger text**, **Smaller text** and **Normal text size** change the size of everything in
the window. **View > Dark mode** switches to a dark, low-contrast screen. Both are remembered.
