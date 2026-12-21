People's task lists and Keep notes.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Google Tasks**

- [List a user's Google Tasks lists - CSV/Sheet](#list-a-users-google-tasks-lists---csvsheet)
- [List a user's Google Tasks - CSV/Sheet](#list-a-users-google-tasks---csvsheet)
- [Task details](#task-details)
- [Create a task list](#create-a-task-list)
- [Rename a task list](#rename-a-task-list)
- [Delete a task list (DESTRUCTIVE)](#delete-a-task-list-destructive)
- [Create a task](#create-a-task)
- [Complete, rename, or edit a task](#complete-rename-or-edit-a-task)
- [Move a task (reorder or make it a subtask)](#move-a-task-reorder-or-make-it-a-subtask)
- [Delete a task (DESTRUCTIVE)](#delete-a-task-destructive)
- [Clear completed tasks from a list (DESTRUCTIVE)](#clear-completed-tasks-from-a-list-destructive)

**Google Keep**

- [List a user's Google Keep notes - CSV/Sheet](#list-a-users-google-keep-notes---csvsheet)
- [Keep note details](#keep-note-details)
- [Create a Keep note](#create-a-keep-note)
- [Share a Keep note](#share-a-keep-note)
- [Stop sharing a Keep note (DESTRUCTIVE)](#stop-sharing-a-keep-note-destructive)
- [Download a Keep note's attachments](#download-a-keep-notes-attachments)
- [Delete a Keep note (DESTRUCTIVE)](#delete-a-keep-note-destructive)

---

## Google Tasks

### List a user's Google Tasks lists - CSV/Sheet

Prints the names of the task lists a user has in Google Tasks (the containers their to-do items live in).

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print tasklists [todrive]
```

### List a user's Google Tasks - CSV/Sheet

Prints the to-do items in a user's Google Tasks. Occasionally useful when recovering or reviewing what a departing user had tracked.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print tasks [todrive]
```

### Task details

Shows one task in full (notes, due date, status, links).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Task (tasklistID/taskID) | Yes |  |

```
gam user <User email> info task <Task>
```

### Create a task list

Creates a new task list for a user.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| List title | Yes |  |

```
gam user <User email> create tasklist title <List title>
```

### Rename a task list

Renames one of a user's task lists.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Current list title | Yes |  |
| New list title | Yes |  |

```
gam user <User email> update tasklist tltitle:<Current list title> title <New list title>
```

### Delete a task list (DESTRUCTIVE)

Deletes a task list and every task in it. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| List title | Yes |  |

```
gam user <User email> delete tasklist tltitle:<List title>
```

### Create a task

Adds a to-do item to one of a user's task lists. Google Tasks stores only the DATE of a due date; GAMGUI writes it in the form Google needs (midnight UTC of that date, with no time-zone shift).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Task list title | Yes | Starts as: My Tasks. |
| Task title | Yes |  |
| Notes (optional) |  |  |
| Due date (optional, YYYY-MM-DD or MM-DD-YYYY) |  |  |

```
gam user <User email> create task tltitle:<Task list title> title <Task title> [notes <Notes>] [due <date and time>]
```

### Complete, rename, or edit a task

Changes a task: mark it complete, give it a new title, or both.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Task (tasklistID/taskID) | Yes |  |
| New title (optional) |  |  |
| Status (optional) |  | Choose: (blank); Completed; Not done. |

```
gam user <User email> update task <Task> [title <New title>] [status <Status>]
```

### Move a task (reorder or make it a subtask)

Moves a task within its list: under a parent task (a subtask) and/or after another task. Leave both blank to move it to the top.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Task (tasklistID/taskID) | Yes |  |
| Parent task ID (optional) |  |  |
| Put it after this task ID (optional) |  |  |

```
gam user <User email> move task <Task> [parent <Parent task ID>] [previous <Put it after this task ID>]
```

### Delete a task (DESTRUCTIVE)

Deletes one task. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Task (tasklistID/taskID) | Yes |  |

```
gam user <User email> delete task <Task>
```

### Clear completed tasks from a list (DESTRUCTIVE)

Removes all COMPLETED tasks from a task list; open tasks stay. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| List title | Yes | Starts as: My Tasks. |

```
gam user <User email> clear tasklist tltitle:<List title>
```

## Google Keep

### List a user's Google Keep notes - CSV/Sheet

Prints the notes in a user's Google Keep. Occasionally useful when reviewing or preserving what a departing user kept in Keep.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print notes [todrive]
```

### Keep note details

Shows one Keep note in full, including who it is shared with.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email (note owner) | Yes | *Pick...* lists them. |
| Note name e.g. notes/abc123 | Yes |  |

```
gam user <User email> info note <Note name>
```

### Create a Keep note

Creates a Google Keep note in a user's account.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Title | Yes |  |
| Note text | Yes |  |

```
gam user <User email> create note title <Title> message <Note text>
```

### Share a Keep note

Gives another user or a group access to a Keep note.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email (note owner) | Yes | *Pick...* lists them. |
| Note name e.g. notes/abc123 | Yes |  |
| Share with | Yes | Choose: A user; A group. |
| Their email | Yes | *Pick...* lists them. |

```
gam user <User email> create noteacl <Note name> <Share with> <Their email>
```

### Stop sharing a Keep note (DESTRUCTIVE)

Removes a user's or group's access to a Keep note. Undo: share it again (Share a Keep note).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email (note owner) | Yes | *Pick...* lists them. |
| Note name e.g. notes/abc123 | Yes |  |
| Remove | Yes | Choose: A user; A group. |
| Their email | Yes | *Pick...* lists them. |

```
gam user <User email> delete noteacl <Note name> <Remove> <Their email>
```

### Download a Keep note's attachments

Saves a note's attachments (images, recordings) into a folder on this PC.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email (note owner) | Yes | *Pick...* lists them. |
| Note name e.g. notes/abc123 | Yes |  |
| Folder on this PC | Yes | Starts as: C:\\GAMExports. |

```
gam user <User email> get noteattachments <Note name> targetfolder <Folder on this PC>
```

### Delete a Keep note (DESTRUCTIVE)

Deletes a Keep note. Get its name (notes/...) from 'List a user's Google Keep notes'. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email (note owner) | Yes | *Pick...* lists them. |
| Note name e.g. notes/abc123 | Yes |  |

```
gam user <User email> delete note <Note name>
```
