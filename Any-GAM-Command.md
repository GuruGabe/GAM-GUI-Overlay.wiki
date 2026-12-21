**Run ANY GAM command (advanced)** is the last line of the task list. Use it for the parts of GAM
that have no form.

1. Click it. The preview becomes an empty box.
2. Type a GAM command, without the word `gam` in front:

```
info user jsmith@example.com
```

3. Click **Run**.

## What GAMGUI does with it

- It reads the command first. Anything that deletes, removes, wipes, trashes, suspends or
  synchronizes asks *Are you sure?*. So does a `batch` file, because GAMGUI cannot see into it.
- The output starts with one line that says what the command does: *only reads*, *changes
  something* or *DESTRUCTIVE*.
- It warns about commands that hit a known problem in your version of GAM.

## Finding the syntax

- **Syntax** shows GAM's own command reference, and **Find** searches it.
- **GAM docs** opens GAM's own web page.
- Another way: open the form that comes closest, fill it in, click **Copy**, then paste the command
  here and change it.

## Differences from a terminal

Commands go straight to GAM, not through a command shell. Characters such as `&`, `|` and `<` in
subjects and searches are safe. The other side of that: piping with `|` and redirecting with `>` do
not work. Use GAM's own `redirect csv ./file.csv` or `todrive` instead.

Commands that ask questions while they run need a real terminal. The tasks in the *OAuth Setup*
section open one for you.
