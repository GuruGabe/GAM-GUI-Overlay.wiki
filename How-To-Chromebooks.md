![Chromebook tasks in GAMGUI](images/chromebooks.png)

## Find a Chromebook

- [Device info by serial](Tasks-Chromebooks#device-info-by-serial) shows everything about one device.
- [Who used this Chromebook last?](Tasks-Chromebooks#who-used-this-chromebook-last) answers the most common question.
- [Find devices (query)](Tasks-Chromebooks#find-devices-query) searches, for example `location:Cart5` or
  `user:jsmith`.

Click **Pick...** next to a serial number box and type the start of a serial number, an asset tag
or a user's address, then click **Search**.

## Move, disable or change a Chromebook

- [Move device to OU](Tasks-Chromebooks#move-device-to-ou) moves one. [BULK: move devices to an OU](Tasks-Chromebooks#bulk-move-devices-to-an-ou) moves an
  OU, a search or a list of serial numbers.
- [Disable / re-enable device](Tasks-Chromebooks#disable--re-enable-device) locks a lost or stolen device. It shows the message from
  your Admin console settings.
- [Update device](Tasks-Chromebooks#update-device-asset-tag--user--location--notes) sets the asset tag, user, location and notes.
  [BULK: update asset tags from a CSV](Tasks-Chromebooks#bulk-update-asset-tags-from-a-csv) does it from a spreadsheet.

## Reset Chromebooks

| Task | What is erased | Stays enrolled? |
|---|---|---|
| [Wipe users from device](Tasks-Chromebooks#wipe-users-from-device-destructive) | Everything people saved on it, and their profiles | Yes |
| [Powerwash device](Tasks-Chromebooks#powerwash-device-destructive) | Everything | Yes. It must be connected to Wi-Fi again |

Both have bulk versions. **Preview (dry run)** on the bulk versions shows how many devices they would
reset.

The device does the command the next time it is online.
[Get the result of a device command](Tasks-Chromebooks#get-the-result-of-a-device-command) shows whether it did.

## Retire Chromebooks

[Retire Chromebooks: wipe, then deprovision](Tasks-Chromebooks#retire-chromebooks-wipe-then-deprovision-destructive) does the steps in the right order. A
deprovisioned device cannot be wiped remotely any more, so the wipe has to come first.

1. Choose the devices: serial numbers, an OU, a search, a CSV file or a Google Sheet.
2. Click **Run**, read the summary and type `RETIRE`.
3. GAMGUI sends the powerwash first, and then deprovisions only the devices that accepted it.
4. Devices Google refused are listed and saved to a CSV file in *Logs*. The usual reason is an
   earlier command that is still waiting. When that has run, start the task again with this file.

A device that is switched off powerwashes itself the next time it is online.

> [!WARNING]
> Deprovisioning gives up the device's management license and removes its policies. To manage the
> device again, someone has to enroll it by hand.

## Move student Chromebooks up a grade every summer

GAMGUI has two windows for this, one for each way of arranging the OUs.

**Your OUs are named for the graduating class** - *Class of 2031* - and sit under a grade or campus.
Use [Move 'Class of' Chromebook OUs up a grade](Tasks-Chromebooks#move-class-of-chromebook-ous-up-a-grade-yearly-rollover).

![The rollover window for Class of OUs](images/classof.png)

**Your OUs are named for the grade** - *Grade 5* - and the Chromebooks move from one to the next. Use
[Move Chromebooks up a grade in grade-named OUs](Tasks-Chromebooks#move-chromebooks-up-a-grade-in-grade-named-ous-yearly-rollover).

![The rollover window for grade-named OUs](images/gradeou.png)

In both:

1. Click **Run** to open the window. It changes nothing.
2. Choose the OU to look under, then click **Find class OUs** or **Find grade OUs**.
3. Check what it found, and choose the school year.
4. Read the list of everything it would do.
5. When it is right, click **Run...** in that window and type `ROLLOVER`.

A record of the steps is saved. If something stops it, open the window again: it does only what is
still left. The grade window never moves the same Chromebooks twice.

## Reports

- [Export devices to CSV/Sheet](Tasks-Chromebooks#export-devices-to-csvsheet) - the whole fleet
- [Auto-Update Expiration (AUE) dates](Tasks-Chromebooks#auto-update-expiration-aue-dates---csvsheet) - when each model stops getting updates
- [ChromeOS version report](Tasks-Chromebooks#chromeos-version-report-patch-compliance---csvsheet) - devices that are behind
- [Devices needing attention](Tasks-Chromebooks#devices-needing-attention---csvsheet) - old, full or not seen for a while

## Chrome policies, browsers and extensions

![Chrome policy tasks in GAMGUI](images/chromepolicy.png)

- [Show Chrome policies for an OU](Tasks-Chrome-Browsers-and-Policies#show-chrome-policies-for-an-ou---csvsheet) lists what is set.
- [Set a Chrome policy for an OU](Tasks-Chrome-Browsers-and-Policies#set-a-chrome-policy-for-an-ou) changes one. Find its exact name with
  [Look up Chrome policy schemas](Tasks-Chrome-Browsers-and-Policies#look-up-chrome-policy-schemas).
- [Which devices have an app / extension installed](Tasks-Chrome-Browsers-and-Policies#which-devices-have-an-app--extension-installed---csvsheet) helps when an
  extension turns out to be harmful.
