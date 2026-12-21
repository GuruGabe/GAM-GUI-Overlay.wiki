Phones and tablets that people use with their work or school account.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [List mobile devices](#list-mobile-devices)
- [Mobile device info](#mobile-device-info)
- [Approve mobile device](#approve-mobile-device)
- [Block mobile device](#block-mobile-device)
- [Account-wipe mobile device (DESTRUCTIVE)](#account-wipe-mobile-device-destructive)
- [Delete mobile device (DESTRUCTIVE)](#delete-mobile-device-destructive)

---

### List mobile devices

Prints managed mobile devices (phones/tablets).

Only reads - Results to screen, Google Sheet or CSV.

```
gam print mobile [todrive]
```

### Mobile device info

Shows details for one device by its resource ID (from List mobile).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device resource ID | Yes | *Pick...* lists them. |

```
gam info mobile <Device resource ID>
```

### Approve mobile device

Approves a pending device for access.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device resource ID | Yes | *Pick...* lists them. |

```
gam update mobile <Device resource ID> action approve
```

### Block mobile device

Blocks a device from accessing account data.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device resource ID | Yes | *Pick...* lists them. |

```
gam update mobile <Device resource ID> action block
```

### Account-wipe mobile device (DESTRUCTIVE)

Removes the account and its data from the device (not a full factory wipe). Use for a lost or reassigned device. Undo: none - the data is gone from the device.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device resource ID | Yes | *Pick...* lists them. |

```
gam update mobile <Device resource ID> action accountwipe
```

### Delete mobile device (DESTRUCTIVE)

Removes the device record from management.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device resource ID | Yes | *Pick...* lists them. |

```
gam delete mobile <Device resource ID>
```
