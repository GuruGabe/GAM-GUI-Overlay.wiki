Move the data of one account to another with Google's own transfer service.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [List transferable apps](#list-transferable-apps)
- [Transfer data to another user](#transfer-data-to-another-user)
- [List data transfers](#list-data-transfers)
- [Data transfer info](#data-transfer-info)

---

### List transferable apps

Lists the applications whose data can be transferred between users (e.g. 'Drive and Docs', 'Calendar'), with their app IDs - handy for confirming the exact service names to use in a transfer.

Only reads.

```
gam print transferapps
```

### Transfer data to another user

Transfers a leaving user's app data (e.g. 'Drive and Docs', 'Calendar', 'Data Studio' - GAM 7.48.01+ for Data Studio) to another user. Service list is comma separated, no spaces after the commas.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Old (leaving) user | Yes |  |
| Service(s) e.g. Drive and Docs | Yes | Starts as: Drive and Docs. |
| New (receiving) user | Yes |  |

```
gam create datatransfer <Old> <Service(s)> <New>
```

### List data transfers

Prints past and in-progress data transfers.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print transfers [todrive]
```

### Data transfer info

Shows the status of one transfer by its ID.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Transfer ID | Yes |  |

```
gam info transfer <Transfer ID>
```
