Find, move, disable, reset and retire ChromeOS devices, with reports and the yearly rollover.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Look up a device**

- [Device info by serial](#device-info-by-serial)
- [Who used this Chromebook last?](#who-used-this-chromebook-last)
- [Find devices (query)](#find-devices-query)
- [Count devices in a scope](#count-devices-in-a-scope)
- [Device telemetry (battery, storage, CPU, memory)](#device-telemetry-battery-storage-cpu-memory)
- [Get the result of a device command](#get-the-result-of-a-device-command)
- [Download device files (logs / screenshots)](#download-device-files-logs--screenshots)

**Change one device**

- [Move device to OU](#move-device-to-ou)
- [Update device (asset tag / user / location / notes)](#update-device-asset-tag--user--location--notes)
- [Disable / re-enable device](#disable--re-enable-device)

**Remote commands (one device)**

- [Reboot device](#reboot-device)
- [Take a screenshot](#take-a-screenshot)
- [Set device volume](#set-device-volume)
- [Wipe users from device (DESTRUCTIVE)](#wipe-users-from-device-destructive)
- [Powerwash device (DESTRUCTIVE)](#powerwash-device-destructive)

**Bulk changes (many devices)**

- [BULK: move devices to an OU](#bulk-move-devices-to-an-ou)
- [BULK: set device fields (asset tag / user / location / notes)](#bulk-set-device-fields-asset-tag--user--location--notes)
- [BULK: update asset tags from a CSV](#bulk-update-asset-tags-from-a-csv)
- [BULK: disable / re-enable devices](#bulk-disable--re-enable-devices)
- [BULK: reboot devices](#bulk-reboot-devices)
- [BULK: wipe users from devices (DESTRUCTIVE)](#bulk-wipe-users-from-devices-destructive)
- [BULK: powerwash devices (DESTRUCTIVE)](#bulk-powerwash-devices-destructive)

**Retire devices**

- [Retire Chromebooks: wipe, then deprovision (DESTRUCTIVE)](#retire-chromebooks-wipe-then-deprovision-destructive)
- [Deprovision device (retire) (DESTRUCTIVE)](#deprovision-device-retire-destructive)
- [BULK: deprovision devices (retire) (DESTRUCTIVE)](#bulk-deprovision-devices-retire-destructive)

**Yearly OU rollover (end of school year)**

- [Move 'Class of' Chromebook OUs up a grade (yearly rollover)](#move-class-of-chromebook-ous-up-a-grade-yearly-rollover)
- [Move Chromebooks up a grade in grade-named OUs (yearly rollover)](#move-chromebooks-up-a-grade-in-grade-named-ous-yearly-rollover)

**Reports**

- [Export devices to CSV/Sheet](#export-devices-to-csvsheet)
- [Device activity report](#device-activity-report)
- [Telemetry report (battery/CPU/network/storage) - CSV/Sheet](#telemetry-report-batterycpunetworkstorage---csvsheet)
- [Devices needing attention - CSV/Sheet](#devices-needing-attention---csvsheet)
- [ChromeOS version report (patch compliance) - CSV/Sheet](#chromeos-version-report-patch-compliance---csvsheet)
- [Device counts (by OU / model / version) - CSV/Sheet](#device-counts-by-ou--model--version---csvsheet)
- [Auto-Update Expiration (AUE) dates - CSV/Sheet](#auto-update-expiration-aue-dates---csvsheet)
- [Check serial number validity (enrollable?) - CSV/Sheet](#check-serial-number-validity-enrollable---csvsheet)
- [List enrolled Chrome BROWSERS (not Chromebooks) - CSV/Sheet](#list-enrolled-chrome-browsers-not-chromebooks---csvsheet)

---

## Look up a device

### Device info by serial

Full detail for one Chromebook found by its serial number.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Serial number | Yes | *Pick...* lists them. |

```
gam cros_sn <Serial number> info
```

### Who used this Chromebook last?

Shows recent users and networks for a device.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Serial number | Yes | *Pick...* lists them. |

```
gam cros_sn <Serial number> info recentusers lastknownnetwork
```

### Find devices (query)

Prints devices matching a query, e.g. sync:.. \| status:provisioned \| asset\_id:12345 \| user:jsmith. See the CrOS query help.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Query e.g. status:deprovisioned | Yes |  |

```
gam print cros query <Query> [todrive]
```

### Count devices in a scope

Shows how many Chromebooks match - an OU, a query, or serial numbers.

Only reads.

| Box | Required | What to enter |
|---|---|---|
| Target devices by | Yes | Choose: Serial numbers (comma separated); An OU (devices directly in it); An OU and all its sub-OUs; A device query (e.g. location:Cart5); Serial numbers in a CSV file (its path below); Serial numbers in a Google Sheet (its address below); ALL managed devices. |
| Scope value - serials / OU path / query / CSV file / Sheet address (blank only for ALL) |  | *Browse...* picks the file. |
| Column with the serial numbers (CSV / Sheet only; deviceId for device IDs) |  | Starts as: serialNumber. |
| Account that can open the Sheet (Sheet only - blank = the account GAM signs in as) |  |  |

```
gam <the target you chose> show count
```

### Device telemetry (battery, storage, CPU, memory)

Shows a Chromebook's telemetry - battery health, storage, CPU, memory, network, and more. Limit it with field names in the advanced box, e.g. batteryinfo batterystatusreport

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Serial number | Yes |  |

```
gam info crostelemetry <Serial number>
```

### Get the result of a device command

Shows the status and result of a remote command (reboot, screenshot, powerwash...) sent to a Chromebook. The command ID is printed when the command is sent.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Serial number | Yes | *Pick...* lists them. |
| Command ID | Yes |  |

```
gam cros_sn <Serial number> getcommand commandid <Command ID>
```

### Download device files (logs / screenshots)

Downloads the files a Chromebook has uploaded (support logs, screenshots) into a folder on this PC - the newest one per device by default. Works on one device or a whole scope.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target devices by | Yes | Choose: Serial numbers (comma separated); An OU (devices directly in it); An OU and all its sub-OUs; A device query (e.g. location:Cart5); Serial numbers in a CSV file (its path below); Serial numbers in a Google Sheet (its address below); ALL managed devices. |
| Scope value - serials / OU path / query / CSV file / Sheet address (blank only for ALL) |  | *Browse...* picks the file. |
| Column with the serial numbers (CSV / Sheet only; deviceId for device IDs) |  | Starts as: serialNumber. |
| Account that can open the Sheet (Sheet only - blank = the account GAM signs in as) |  |  |
| How many of the newest files per device | Yes | Starts as: 1. |
| Folder on this PC | Yes | Starts as: C:\\GAMExports. |

```
gam <the target you chose> get devicefile select last <How many of the newest files per device> targetfolder <Folder on this PC>
```

## Change one device

### Move device to OU

Moves a Chromebook to another OU so different policies apply.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Serial number | Yes | *Pick...* lists them. |
| New OU path e.g. /Students/Building1 | Yes | *Pick...* lists them. |

```
gam cros_sn <Serial number> update ou <New OU path>
```

### Update device (asset tag / user / location / notes)

Sets the device's annotated fields. Leave a field blank to leave it unchanged.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Serial number | Yes | *Pick...* lists them. |
| Asset tag (optional) |  |  |
| Assigned user (optional) |  |  |
| Location (optional) |  |  |
| Notes (optional) |  |  |

```
gam cros_sn <Serial number> update [asset <Asset tag>] [user <Assigned user>] [location <Location>] [notes <Notes>]
```

### Disable / re-enable device

Disable locks a lost or stolen Chromebook; re-enable releases it.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Serial number | Yes | *Pick...* lists them. |
| What to do | Yes | Choose: Disable (lock the device); Re-enable (unlock it). Starts as: Disable (lock the device). |

```
gam cros_sn <Serial number> update action <What to do>
```

## Remote commands (one device)

### Reboot device

Remotely reboots an enrolled, online Chromebook.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Serial number | Yes | *Pick...* lists them. |

```
gam cros_sn <Serial number> issuecommand command reboot doit
```

### Take a screenshot

Captures a screenshot from an enrolled, online Chromebook.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Serial number | Yes | *Pick...* lists them. |

```
gam cros_sn <Serial number> issuecommand command take_a_screenshot doit
```

### Set device volume

Sets the speaker volume (0-100) on an enrolled, online Chromebook.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Serial number | Yes | *Pick...* lists them. |
| Volume 0-100 | Yes | Starts as: 50. |

```
gam cros_sn <Serial number> issuecommand command set_volume <Volume 0-100> doit
```

### Wipe users from device (DESTRUCTIVE)

Removes all user profiles from the device but keeps enrollment.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Serial number | Yes | *Pick...* lists them. |

```
gam cros_sn <Serial number> issuecommand command wipe_users doit
```

### Powerwash device (DESTRUCTIVE)

Factory-resets the Chromebook remotely. All local data is wiped. The device stays enrolled. Undo: none - the local data is gone.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Serial number | Yes | *Pick...* lists them. |

```
gam cros_sn <Serial number> issuecommand command remote_powerwash times_to_check_status 10 doit
```

## Bulk changes (many devices)

### BULK: move devices to an OU

Moves MANY Chromebooks into a different OU at once - e.g. re-homing a whole cart or a campus of devices at the start of the year. Choose which devices with the scope dropdown, then the destination OU.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target devices by | Yes | Choose: Serial numbers (comma separated); An OU (devices directly in it); An OU and all its sub-OUs; A device query (e.g. location:Cart5); Serial numbers in a CSV file (its path below); Serial numbers in a Google Sheet (its address below); ALL managed devices. |
| Scope value - serials / OU path / query / CSV file / Sheet address (blank only for ALL) |  | *Browse...* picks the file. |
| Column with the serial numbers (CSV / Sheet only; deviceId for device IDs) |  | Starts as: serialNumber. |
| Account that can open the Sheet (Sheet only - blank = the account GAM signs in as) |  |  |
| Destination OU path e.g. /Chromebooks/FSHS/Library | Yes | *Pick...* lists them. |

```
gam <the target you chose> update ou <Destination OU path>
```

### BULK: set device fields (asset tag / user / location / notes)

Sets the annotated fields on MANY Chromebooks at once - e.g. stamp a whole cart with the same location. Leave a field blank to leave it unchanged. (To set a DIFFERENT asset tag per device, use the CSV task below instead.)

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target devices by | Yes | Choose: Serial numbers (comma separated); An OU (devices directly in it); An OU and all its sub-OUs; A device query (e.g. location:Cart5); Serial numbers in a CSV file (its path below); Serial numbers in a Google Sheet (its address below); ALL managed devices. |
| Scope value - serials / OU path / query / CSV file / Sheet address (blank only for ALL) |  | *Browse...* picks the file. |
| Column with the serial numbers (CSV / Sheet only; deviceId for device IDs) |  | Starts as: serialNumber. |
| Account that can open the Sheet (Sheet only - blank = the account GAM signs in as) |  |  |
| Asset tag (optional) |  |  |
| Assigned user (optional) |  |  |
| Location (optional) |  |  |
| Notes (optional) |  |  |

```
gam <the target you chose> update [asset <Asset tag>] [user <Assigned user>] [location <Location>] [notes <Notes>]
```

### BULK: update asset tags from a CSV

Reads a CSV with a serial-number column and an asset-tag column and stamps each device with its tag in ONE pass - the fast way to import an inventory spreadsheet. Column names are case-sensitive; defaults are 'SerialNumber' and 'AssetTag'.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Serial-number column header | Yes | Starts as: SerialNumber. |
| Asset-tag column header | Yes | Starts as: AssetTag. |

```
gam csv <CSV file> gam update cros cros_sn ~<Serial-number column header> asset ~<Asset-tag column header>
```

### BULK: disable / re-enable devices

Disable locks MANY lost or stolen Chromebooks at once (e.g. a whole cart or query); re-enable releases them. Choose the devices with the scope dropdown.

**Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Target devices by | Yes | Choose: Serial numbers (comma separated); An OU (devices directly in it); An OU and all its sub-OUs; A device query (e.g. location:Cart5); Serial numbers in a CSV file (its path below); Serial numbers in a Google Sheet (its address below); ALL managed devices. |
| Scope value - serials / OU path / query / CSV file / Sheet address (blank only for ALL) |  | *Browse...* picks the file. |
| Column with the serial numbers (CSV / Sheet only; deviceId for device IDs) |  | Starts as: serialNumber. |
| Account that can open the Sheet (Sheet only - blank = the account GAM signs in as) |  |  |
| What to do | Yes | Choose: Disable (lock the device); Re-enable (unlock it). Starts as: Disable (lock the device). |

```
gam <the target you chose> update action <What to do>
```

### BULK: reboot devices

Remotely reboots MANY enrolled, online Chromebooks at once - e.g. a whole cart. Offline devices are skipped.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| Target devices by | Yes | Choose: Serial numbers (comma separated); An OU (devices directly in it); An OU and all its sub-OUs; A device query (e.g. location:Cart5); Serial numbers in a CSV file (its path below); Serial numbers in a Google Sheet (its address below); ALL managed devices. |
| Scope value - serials / OU path / query / CSV file / Sheet address (blank only for ALL) |  | *Browse...* picks the file. |
| Column with the serial numbers (CSV / Sheet only; deviceId for device IDs) |  | Starts as: serialNumber. |
| Account that can open the Sheet (Sheet only - blank = the account GAM signs in as) |  |  |

```
gam <the target you chose> issuecommand command reboot doit
```

### BULK: wipe users from devices (DESTRUCTIVE)

Removes all user profiles from MANY devices at once but keeps them enrolled - e.g. clearing a cart between users. Local user data on each device is lost.

**Asks "Are you sure?" first** - Has *Preview (dry run)*.

| Box | Required | What to enter |
|---|---|---|
| Target devices by | Yes | Choose: Serial numbers (comma separated); An OU (devices directly in it); An OU and all its sub-OUs; A device query (e.g. location:Cart5); Serial numbers in a CSV file (its path below); Serial numbers in a Google Sheet (its address below); ALL managed devices. |
| Scope value - serials / OU path / query / CSV file / Sheet address (blank only for ALL) |  | *Browse...* picks the file. |
| Column with the serial numbers (CSV / Sheet only; deviceId for device IDs) |  | Starts as: serialNumber. |
| Account that can open the Sheet (Sheet only - blank = the account GAM signs in as) |  |  |

```
gam <the target you chose> issuecommand command wipe_users doit
```

### BULK: powerwash devices (DESTRUCTIVE)

Factory-resets MANY enrolled Chromebooks at once. All local data on each device is wiped; the devices stay enrolled. Use the scope dropdown to pick which devices. Undo: none - the local data is gone.

**Asks "Are you sure?" first** - Has *Preview (dry run)*.

| Box | Required | What to enter |
|---|---|---|
| Target devices by | Yes | Choose: Serial numbers (comma separated); An OU (devices directly in it); An OU and all its sub-OUs; A device query (e.g. location:Cart5); Serial numbers in a CSV file (its path below); Serial numbers in a Google Sheet (its address below); ALL managed devices. |
| Scope value - serials / OU path / query / CSV file / Sheet address (blank only for ALL) |  | *Browse...* picks the file. |
| Column with the serial numbers (CSV / Sheet only; deviceId for device IDs) |  | Starts as: serialNumber. |
| Account that can open the Sheet (Sheet only - blank = the account GAM signs in as) |  |  |

```
gam <the target you chose> issuecommand command remote_powerwash times_to_check_status 10 doit
```

## Retire devices

### Retire Chromebooks: wipe, then deprovision (DESTRUCTIVE)

One step for devices leaving the district: sends a remote POWERWASH (factory reset) to each device, then DEPROVISIONS it (removes it from management and frees its license) - in that order, because a deprovisioned device no longer takes commands. Devices that are off powerwash when they next come online. Only the devices whose powerwash Google ACCEPTS are deprovisioned; a device Google refuses (for example one that still has a command pending) is listed and saved to a CSV to retire later. Cannot be undone without re-enrolling. Not offered for ALL devices.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Target devices by | Yes | Choose: Serial numbers (comma separated); An OU (devices directly in it); An OU and all its sub-OUs; A device query (e.g. location:Cart5); Serial numbers in a CSV file (its path below); Serial numbers in a Google Sheet (its address below). |
| Serials / OU path / query / CSV file / Sheet address | Yes | *Browse...* picks the file. |
| Column with the serial numbers (CSV / Sheet only; deviceId for device IDs) |  | Starts as: serialNumber. |
| Account that can open the Sheet (Sheet only - blank = the account GAM signs in as) |  |  |

### Deprovision device (retire) (DESTRUCTIVE)

Removes the Chromebook from management (retiring it / disposal). This frees the license. It cannot be undone without re-enrolling. To ALSO wipe it, run 'Powerwash device' FIRST - once it is deprovisioned it no longer takes commands. A device that is off powerwashes when it next comes online.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Serial number | Yes | *Pick...* lists them. |

```
gam cros_sn <Serial number> update action deprovision_retiring_device acknowledge_device_touch_requirement
```

### BULK: deprovision devices (retire) (DESTRUCTIVE)

Removes MANY Chromebooks from management at once (retiring / disposal), freeing their licenses - e.g. deprovisioning an end-of-life model. This CANNOT be undone without re-enrolling each device. Add 'maxtodeprov &lt;number&gt;' in the advanced box to cap how many it will touch as a safety limit. To ALSO wipe them, run 'BULK: powerwash devices' on the same devices FIRST - deprovisioned devices no longer take commands; devices that are off powerwash when they next come online.

**Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Target devices by | Yes | Choose: Serial numbers (comma separated); An OU (devices directly in it); An OU and all its sub-OUs; A device query (e.g. location:Cart5); Serial numbers in a CSV file (its path below); Serial numbers in a Google Sheet (its address below); ALL managed devices. |
| Scope value - serials / OU path / query / CSV file / Sheet address (blank only for ALL) |  | *Browse...* picks the file. |
| Column with the serial numbers (CSV / Sheet only; deviceId for device IDs) |  | Starts as: serialNumber. |
| Account that can open the Sheet (Sheet only - blank = the account GAM signs in as) |  |  |

```
gam <the target you chose> update action deprovision_retiring_device acknowledge_device_touch_requirement
```

## Yearly OU rollover (end of school year)

### Move 'Class of' Chromebook OUs up a grade (yearly rollover)

For districts that keep a Chromebook OU per graduating class (e.g. 'Class of 27', 'Class of 2027', with extras like 'Class of 27 Bluetooth'). Opens a window that FINDS those OUs and how they are arranged (which campus or grade OU holds which grade), then shows exactly what will happen for the school year you pick: each class moves to the OU for its new grade, the new incoming class is created (with the same extras), and graduated classes are left alone or moved where you say. Nothing changes until you click Run there and type ROLLOVER. Safe to run again - it only does what is still left.

Guided task (several steps).

### Move Chromebooks up a grade in grade-named OUs (yearly rollover)

For districts whose Chromebook OUs are named for a GRADE ('Grade 5', '5th Grade', 'Kindergarten') instead of a class year. Opens a window that finds those OUs and counts the Chromebooks in each, then moves the Chromebooks up one grade - highest grade first, graduated seniors' Chromebooks to an OU you pick. It never moves two grades at once, never mixes two grades in one OU, and remembers which steps finished so a step is never run twice. Nothing changes until you click Run there and type ROLLOVER.

Guided task (several steps).

## Reports

### Export devices to CSV/Sheet

Prints the fleet with the most useful fields.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print cros fields serialnumber,ou,status,lastsync,annotateduser,annotatedassetid [todrive]
```

### Device activity report

Prints recent-user and network activity for the fleet.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print crosactivity [todrive]
```

### Telemetry report (battery/CPU/network/storage) - CSV/Sheet

Prints hardware telemetry for the fleet: battery health, CPU/memory use, network signal, storage, and more. Great for spotting devices with dying batteries or low disk space. Send it to the screen, a Google Sheet, or a CSV.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print crostelemetry [todrive]
```

### Devices needing attention - CSV/Sheet

Prints the Chromebooks Google flags as needing attention (for example not syncing or with an unsupported OS) - a quick daily/weekly health check for the fleet.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print chromeneedsattn [todrive]
```

### ChromeOS version report (patch compliance) - CSV/Sheet

Prints how many devices are on each ChromeOS version - useful for checking the fleet is up to date and spotting devices stuck on an old build.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print chromeversions [todrive]
```

### Device counts (by OU / model / version) - CSV/Sheet

Prints a summary count of Chromebooks broken down by organizational unit, model, and ChromeOS version - a quick way to size the fleet per campus or see how many of each model you have.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print chromedevicecounts [todrive]
```

### Auto-Update Expiration (AUE) dates - CSV/Sheet

Prints the Auto-Update Expiration date for each Chromebook model in the fleet - the date after which Google stops shipping ChromeOS updates for that model. Essential for planning device retirement and budgeting replacements before models go end-of-life.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print chromeaues [todrive]
```

### Check serial number validity (enrollable?) - CSV/Sheet

Checks Chromebook serial numbers and reports whether Google recognizes each one as a valid, enrollable device - handy when receiving new devices or chasing down a serial that will not enroll. Enter one serial or several separated by commas.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Serial number(s), comma separated | Yes | *Pick...* lists them. |

```
gam print chromesnvalidity cros_sn <Serial number(s)> [todrive]
```

### List enrolled Chrome BROWSERS (not Chromebooks) - CSV/Sheet

Prints Chrome browsers enrolled in Chrome Browser Cloud Management - the managed Chrome on Windows/Mac PCs, which is separate from the Chromebook devices above. Only returns rows if your organization enrolls browsers in CBCM. If this fails with a permission error after updating to GAM 7.49.00: run 'gam oauth update' once and tick 'Chrome Management API - Browsers'.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print browsers [todrive]
```
