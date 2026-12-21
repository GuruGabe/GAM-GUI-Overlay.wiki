Google's activity logs and usage numbers.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Admin activity (7 days)](#admin-activity-7-days)
- [Login activity (3 days)](#login-activity-3-days)
- [Failed sign-in attempts (7 days)](#failed-sign-in-attempts-7-days)
- [Drive activity (7 days)](#drive-activity-7-days)
- [Token (OAuth) activity (7 days)](#token-oauth-activity-7-days)
- [Activity report (advanced)](#activity-report-advanced)
- [User usage snapshot](#user-usage-snapshot)
- [Customer usage snapshot](#customer-usage-snapshot)
- [ALL users - usage &amp; activity report (CSV/Sheet)](#all-users---usage--activity-report-csvsheet)
- [Usage report - users over a date range - CSV/Sheet](#usage-report---users-over-a-date-range---csvsheet)
- [Usage report - whole organization over a date range - CSV/Sheet](#usage-report---whole-organization-over-a-date-range---csvsheet)
- [List usage report parameters - CSV/Sheet](#list-usage-report-parameters---csvsheet)

---

### Admin activity (7 days)

Who changed what in the Admin console over the last week.

Only reads.

```
gam report admin start -7d
```

### Login activity (3 days)

Recent login events across the domain.

Only reads.

```
gam report login start -3d
```

### Failed sign-in attempts (7 days)

Lists FAILED login attempts across the domain over the last week - a quick way to spot brute-force attempts or a user locked out. Change the window in the advanced box, e.g. start -30d.

Only reads.

```
gam report login start -7d event login_failure
```

### Drive activity (7 days)

File create/edit/share/download events across the domain.

Only reads.

```
gam report drive start -7d
```

### Token (OAuth) activity (7 days)

Third-party app authorization events across the domain.

Only reads.

```
gam report token start -7d
```

### Activity report (advanced)

Any activity report. Pick the app and add a date range in the advanced box, e.g. start -30d \| user jsmith@ex.com \| event login\_failure.

Only reads.

| Box | Required | What to enter |
|---|---|---|
| Report | Yes | Choose: Admin console changes (admin); Sign-ins (login); Drive (drive); Apps given access - OAuth (token); Calendar (calendar); Groups (groups); Mobile devices (mobile); Data protection rules (rules); Sign-ins to SAML apps (saml); Chat (chat); Meet (meet); Each user's usage (user); Whole organization's usage (customer); Classroom (classroom); and 24 more. Starts as: Admin console changes (admin). |

```
gam report <Report>
```

### User usage snapshot

Storage and Gmail statistics for one user.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam report user user <User email>
```

### Customer usage snapshot

Account-wide usage totals (accounts, storage, app usage).

Only reads.

```
gam report customer
```

### ALL users - usage &amp; activity report (CSV/Sheet)

Usage and activity statistics for EVERY user (storage, Gmail/Drive counts, last-activity times, and more) - the all-users version of the snapshot above. Can be LARGE and slow on a big domain, and the data lags a couple of days. Narrow or focus it in the advanced box, e.g. date 2026-09-20 \| parameters accounts:last\_login\_time,gmail:last\_interaction\_time (see the GAM Reports wiki for parameter names).

Only reads - Results to screen, Google Sheet or CSV.

```
gam report users [todrive]
```

### Usage report - users over a date range - CSV/Sheet

Prints per-user usage (storage, Gmail and Drive activity, last login, and more) between two dates. Narrow it in the advanced box, e.g. ou /Sales or parameters accounts:last\_login\_time

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Start date (YYYY-MM-DD) | Yes |  |
| End date (YYYY-MM-DD) | Yes |  |

```
gam report usage user start <Start date> end <End date> [todrive]
```

### Usage report - whole organization over a date range - CSV/Sheet

Prints organization-wide usage totals between two dates.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Start date (YYYY-MM-DD) | Yes |  |
| End date (YYYY-MM-DD) | Yes |  |

```
gam report usage customer start <Start date> end <End date> [todrive]
```

### List usage report parameters - CSV/Sheet

Lists the parameter names you can use to narrow the usage reports.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| For | Yes | Choose: Users; The whole organization. Starts as: Users. |

```
gam report usageparameters <For> [todrive]
```
