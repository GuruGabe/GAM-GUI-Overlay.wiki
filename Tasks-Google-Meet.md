Meeting spaces, recordings and transcripts.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [List a user's Meet conferences - CSV/Sheet](#list-a-users-meet-conferences---csvsheet)
- [List participants of a meeting (attendance) - CSV/Sheet](#list-participants-of-a-meeting-attendance---csvsheet)
- [List recordings of a meeting - CSV/Sheet](#list-recordings-of-a-meeting---csvsheet)
- [List transcripts of a meeting - CSV/Sheet](#list-transcripts-of-a-meeting---csvsheet)
- [Meet space info](#meet-space-info)
- [Create a Meet meeting space](#create-a-meet-meeting-space)
- [Change a Meet space's settings](#change-a-meet-spaces-settings)
- [End the meeting running in a space (DESTRUCTIVE)](#end-the-meeting-running-in-a-space-destructive)

---

### List a user's Meet conferences - CSV/Sheet

Prints the Meet conferences (meetings) a user hosted or joined, with their conference names/IDs and times. Start here, then feed a conference into the tasks below.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email (the meeting host) | Yes | *Pick...* lists them. |

```
gam user <User email> print meetconferences [todrive]
```

### List participants of a meeting (attendance) - CSV/Sheet

Prints who attended a specific Meet conference and when they joined/left - useful for class or meeting attendance. Get the conference name from 'List a user's Meet conferences'.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email (the meeting host) | Yes | *Pick...* lists them. |
| Meet conference name/ID | Yes |  |

```
gam user <User email> print meetparticipants <Meet conference name/ID> [todrive]
```

### List recordings of a meeting - CSV/Sheet

Prints the recordings made in a specific Meet conference (with Drive links) - handy for finding a class recording. Get the conference name from 'List a user's Meet conferences'.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email (the meeting host) | Yes | *Pick...* lists them. |
| Meet conference name/ID | Yes |  |

```
gam user <User email> print meetrecordings <Meet conference name/ID> [todrive]
```

### List transcripts of a meeting - CSV/Sheet

Prints the transcripts captured in a specific Meet conference. Get the conference name from 'List a user's Meet conferences'.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email (the meeting host) | Yes | *Pick...* lists them. |
| Meet conference name/ID | Yes |  |

```
gam user <User email> print meettranscripts <Meet conference name/ID> [todrive]
```

### Meet space info

Shows a meeting space's link, code, settings, and any active meeting.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Owner email | Yes | *Pick...* lists them. |
| Space e.g. spaces/abc or a meeting code | Yes |  |

```
gam user <Owner email> info meetspace <Space>
```

### Create a Meet meeting space

Creates a reusable Meet meeting space for a user and prints its link and meeting code. Access type decides who can join without knocking. Add more settings in the advanced box, e.g. autorecording true moderation true

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Owner email | Yes | *Pick...* lists them. |
| Who can join without asking | Yes | Choose: Anyone with the link; People in your organization; Only invited people. |

```
gam user <Owner email> create meetspace accesstype <Who can join without asking>
```

### Change a Meet space's settings

Changes a meeting space's settings. Put them in the box, e.g. accesstype restricted autorecording true autotranscription true chatrestriction hostsonly

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Owner email | Yes | *Pick...* lists them. |
| Space e.g. spaces/abc or a meeting code | Yes |  |
| Settings (required, see example) | Yes |  |

```
gam user <Owner email> update meetspace <Space>
```

### End the meeting running in a space (DESTRUCTIVE)

Ends the active meeting in a meeting space - everyone is removed.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Owner email | Yes | *Pick...* lists them. |
| Space e.g. spaces/abc or a meeting code | Yes |  |

```
gam user <Owner email> end meetconference <Space>
```
