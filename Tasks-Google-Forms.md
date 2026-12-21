Forms and their responses.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Show a form's questions / structure - CSV/Sheet](#show-a-forms-questions--structure---csvsheet)
- [Export a form's responses - CSV/Sheet](#export-a-forms-responses---csvsheet)
- [Create a form](#create-a-form)
- [Change a form's title or description](#change-a-forms-title-or-description)
- [Open or close a form for responses](#open-or-close-a-form-for-responses)

---

### Show a form's questions / structure - CSV/Sheet

Prints the questions and settings of a Google Form. Enter the form owner and the form's file ID (from its edit URL).

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Form owner email | Yes | *Pick...* lists them. |
| Form file ID (from the form's URL) | Yes |  |

```
gam user <Form owner email> print forms <Form file ID> [todrive]
```

### Export a form's responses - CSV/Sheet

Prints the responses submitted to a Google Form - a teacher's quiz results or a district survey, exported to a Sheet or CSV. Enter the form owner and the form's file ID (from its edit URL).

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Form owner email | Yes | *Pick...* lists them. |
| Form file ID (from the form's URL) | Yes |  |

```
gam user <Form owner email> print formresponses <Form file ID> [todrive]
```

### Create a form

Creates a new Google Form in a user's Drive with a title and optional description; optionally make it a quiz. Add questions in Forms, or load them from JSON with json file &lt;file&gt; in the advanced box.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Owner email | Yes | *Pick...* lists them. |
| Form title | Yes |  |
| Description (optional) |  |  |
| Quiz? (optional) |  | Choose: (blank); Yes - make it a quiz. |

```
gam user <Owner email> create form title <Form title> [description <Description>] [isquiz <Quiz?>]
```

### Change a form's title or description

Updates a form's title and/or description.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Owner email | Yes | *Pick...* lists them. |
| Form file ID (from its URL) | Yes |  |
| New title (optional) |  |  |
| New description (optional) |  |  |

```
gam user <Owner email> update form <Form file ID> [title <New title>] [description <New description>]
```

### Open or close a form for responses

Starts or stops accepting responses on a form (e.g. close a sign-up at the deadline).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Owner email | Yes | *Pick...* lists them. |
| Form file ID (from its URL) | Yes |  |
| Responses | Yes | Choose: Stop accepting responses; Accept responses. |

```
gam user <Owner email> update form <Form file ID> ispublished true isacceptingresponses <Responses>
```
