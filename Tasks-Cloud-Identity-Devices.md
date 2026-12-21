Computers and phones registered with Cloud Identity, and who uses them.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Devices**

- [List devices (CSV/Sheet)](#list-devices-csvsheet)
- [Device info](#device-info)
- [Register a company-owned device (advanced)](#register-a-company-owned-device-advanced)
- [Wipe a device (DESTRUCTIVE)](#wipe-a-device-destructive)
- [Cancel a pending device wipe](#cancel-a-pending-device-wipe)
- [Delete a device (DESTRUCTIVE)](#delete-a-device-destructive)

**Device users**

- [List device users (CSV/Sheet)](#list-device-users-csvsheet)
- [Device user info](#device-user-info)
- [Approve a device user](#approve-a-device-user)
- [Block a device user](#block-a-device-user)
- [Wipe a device user (DESTRUCTIVE)](#wipe-a-device-user-destructive)
- [Cancel a pending device-user wipe](#cancel-a-pending-device-user-wipe)
- [Delete a device user (DESTRUCTIVE)](#delete-a-device-user-destructive)

---

## Devices

### List devices (CSV/Sheet)

Prints devices known to Cloud Identity (Endpoint Verification and company-owned inventory). Pick company-owned or personal devices, one device type, and whether to look up who uses each device (slower on big domains). The type is kept by filtering GAM's results - Google's own 'type:' search does not work for ChromeOS (GAM issue #2015). Choose 'Leave out repeats' if Google sends the same device more than once (GAM 7.49.04 or later).

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Which devices | Yes | Choose: All devices; Company-owned only; Personal (BYOD) only. Starts as: All devices. |
| Device type | Yes | Choose: Every type; ChromeOS; Windows; Mac; iOS; Android; Linux. Starts as: Every type. |
| Show each device's users | Yes | Choose: Devices and their users; Devices only (faster). Starts as: Devices and their users. |
| Repeated records | Yes | Choose: Keep what Google sends; Leave out repeats (GAM 7.49.04 or later). Starts as: Keep what Google sends. |

```
gam [config csv_output_row_filter <Device type>] print devices [<Which devices>] [<Show each device's users>] [<Repeated records>] [todrive]
```

### Device info

Shows one device by its ID (from List devices).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device ID | Yes |  |

```
gam info device <Device ID>
```

### Register a company-owned device (advanced)

Adds a company-owned device to inventory by serial number so it can be managed and later claimed by a user.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Serial number | Yes |  |
| Device type | Yes | Choose: Android; ChromeOS; Google Sync; iOS; Linux; macOS; Windows. |
| Asset tag (optional) |  |  |

```
gam create device serialnumber <Serial number> devicetype <Device type> [assettag <Asset tag>]
```

### Wipe a device (DESTRUCTIVE)

Factory-wipes the WHOLE device (all data, all accounts). Use for a lost company-owned device. Undo: none - the data is gone from the device.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device ID | Yes |  |

```
gam wipe device <Device ID> doit
```

### Cancel a pending device wipe

Cancels a full-device wipe that was requested but has not completed yet.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device ID | Yes |  |

```
gam cancelwipe device <Device ID> doit
```

### Delete a device (DESTRUCTIVE)

Removes the device record from Cloud Identity. Does not wipe the device.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device ID | Yes |  |

```
gam delete device <Device ID> doit
```

## Device users

### List device users (CSV/Sheet)

Prints the per-account device presences (which accounts are signed in on which devices).

Only reads - Results to screen, Google Sheet or CSV.

```
gam print deviceusers [todrive]
```

### Device user info

Shows one device user by its ID (from List device users).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device user ID | Yes |  |

```
gam info deviceuser <Device user ID>
```

### Approve a device user

Approves a pending account presence on a device so it can access data.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device user ID | Yes |  |

```
gam approve deviceuser <Device user ID> doit
```

### Block a device user

Blocks an account's presence on a device from accessing data.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device user ID | Yes |  |

```
gam block deviceuser <Device user ID> doit
```

### Wipe a device user (DESTRUCTIVE)

Wipes ONLY this account's data from the device (a selective wipe). Use for a lost or reassigned device where you keep the hardware record. Undo: none - the data is gone from the device.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device user ID | Yes |  |

```
gam wipe deviceuser <Device user ID> doit
```

### Cancel a pending device-user wipe

Cancels a wipe that was requested but has not completed yet.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device user ID | Yes |  |

```
gam cancelwipe deviceuser <Device user ID> doit
```

### Delete a device user (DESTRUCTIVE)

Removes a user's account from a managed device record. Get the device user ID from 'List device users'.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Device user ID | Yes |  |

```
gam delete deviceuser <Device user ID> doit
```
