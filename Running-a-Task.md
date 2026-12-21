Every task works the same way.

1. **Find it** in the list, or type a word in **Search**.
2. **Read the description.** It says exactly what will happen.
3. **Fill in the boxes.** Stars mark the ones you must fill in. See
   [Filling in the boxes](Filling-In-the-Boxes).
4. **Read the command preview.** If it shows *(Missing required value: ...)*, a box with a star is
   still empty.
5. **Click Run,** or **Preview (dry run)** first if the task has it.
6. **Read the result** in the output box.

## A worked example: suspend an account

1. Open *Users* and click [Suspend / unsuspend user](Tasks-Users#suspend--unsuspend-user).
2. In **User email** type the address, or click **Pick...** and choose the person.
3. **What to do** already says *Suspend*.
4. To move the account to another organizational unit at the same time, click **Browse OUs...** next
   to **Also move to OU** and pick it. Leave it blank to keep the account where it is.
5. The preview shows something like this:

```
gam update user jsmith@example.com suspended on org /Suspended
```

6. Click **Run**. GAMGUI asks *Are you sure?* because suspending blocks the person's sign-in.
   Check the address and click **Yes**.
7. The output says `User: jsmith@example.com, Updated` and `[exit code 0]`.

To let the person sign in again, run the same task with *Unsuspend*.

## What the output tells you

GAM's answer appears as it arrives. The last line is the exit code.

| Line | Meaning |
|---|---|
| `[exit code 0]` | It worked |
| `[exit code 50]` or `[exit code 60]` | Usually not an error. GAM skipped some accounts, or nothing matched. GAMGUI adds a line that says so |
| Any other number | Something failed. Read the message above it |
| `[What this usually means: ...]` | GAMGUI explains a common error in plain words and says what to do |

## Questions GAMGUI asks

- **Are you sure?** appears before anything that deletes, removes, wipes, suspends or
  synchronizes, and shows the exact command. That includes commands you type yourself. Read it; if
  it is not what you meant, click **No**.
- **Type a word** (such as DELETE, REMOVE or HANDOFF) appears before the largest changes. Typing
  anything else cancels.
- **Your GAM is too old for this** appears when a task needs a newer GAM, with an offer to update.

## Guided tasks

Tasks marked *Guided task* in the [Task reference](Task-Reference) run several steps in a sensible
order, tell you what they found and ask before they change anything. Many keep a record of what was
there before, so you can put things back. **Stop** ends a guided task after the step it is on.

## Long-running commands

A command that covers every mailbox or every Drive can take minutes or hours in a large
organization. The window stays usable and the output keeps moving. One command runs at a time; leave
GAMGUI open until it finishes. For jobs that run every night, use a
[script](Scripts-and-Schedules) instead.

## Changing the command by hand

The preview can be edited. What you see there is what runs. If your change makes the command delete
or remove something, GAMGUI still asks first. **Build** puts the original command back.
