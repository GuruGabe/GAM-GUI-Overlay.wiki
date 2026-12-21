Managed Chrome browsers and profiles, extensions and Chrome policies.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Chrome browsers**

- [Chrome browser info](#chrome-browser-info)
- [Move Chrome browsers to an OU](#move-chrome-browsers-to-an-ou)
- [Update a Chrome browser's asset ID / location / notes / user](#update-a-chrome-browsers-asset-id--location--notes--user)
- [Delete a Chrome browser (DESTRUCTIVE)](#delete-a-chrome-browser-destructive)

**Browser enrollment tokens**

- [Create a browser enrollment token](#create-a-browser-enrollment-token)
- [List browser enrollment tokens - CSV/Sheet](#list-browser-enrollment-tokens---csvsheet)
- [Revoke a browser enrollment token (DESTRUCTIVE)](#revoke-a-browser-enrollment-token-destructive)

**Managed Chrome profiles**

- [List managed Chrome profiles - CSV/Sheet](#list-managed-chrome-profiles---csvsheet)
- [Chrome profile info](#chrome-profile-info)
- [Send a command to a Chrome profile (clear cache / cookies)](#send-a-command-to-a-chrome-profile-clear-cache--cookies)
- [Show a Chrome profile's command results](#show-a-chrome-profiles-command-results)
- [Delete a managed Chrome profile (DESTRUCTIVE)](#delete-a-managed-chrome-profile-destructive)

**Apps &amp; extensions**

- [List installed Chrome apps &amp; extensions - CSV/Sheet](#list-installed-chrome-apps--extensions---csvsheet)
- [Chrome extensions on managed browsers - which machines have each (CSV)](#chrome-extensions-on-managed-browsers---which-machines-have-each-csv)
- [Which devices have an app / extension installed - CSV/Sheet](#which-devices-have-an-app--extension-installed---csvsheet)
- [Chrome app / extension info](#chrome-app--extension-info)

**Chrome policies**

- [Show Chrome policies for an OU - CSV/Sheet](#show-chrome-policies-for-an-ou---csvsheet)
- [Set a Chrome policy for an OU](#set-a-chrome-policy-for-an-ou)
- [Remove a Chrome policy from an OU (inherit again) (DESTRUCTIVE)](#remove-a-chrome-policy-from-an-ou-inherit-again-destructive)
- [Look up Chrome policy schemas](#look-up-chrome-policy-schemas)
- [Chrome policy schema details](#chrome-policy-schema-details)
- [Upload a wallpaper / avatar image for Chrome policy](#upload-a-wallpaper--avatar-image-for-chrome-policy)

**Networks &amp; versions**

- [Create a Chrome network (Wi-Fi / Ethernet / VPN) from JSON](#create-a-chrome-network-wi-fi--ethernet--vpn-from-json)
- [Delete a Chrome network (DESTRUCTIVE)](#delete-a-chrome-network-destructive)
- [Chrome version history - CSV/Sheet](#chrome-version-history---csvsheet)

---

## Chrome browsers

### Chrome browser info

Shows one managed Chrome browser (machine name, OS, Chrome version, last user, policies). Get its ID from 'List enrolled Chrome BROWSERS (not Chromebooks)' under Chromebooks. If this fails with a permission error after updating to GAM 7.49.00: run 'gam oauth update' once and tick 'Chrome Management API - Browsers'.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Browser ID (browserPermanentId column; deviceId before GAM 7.49) | Yes | *Pick...* lists them. |
| Detail | Yes | Choose: Basic; Full; Annotated fields only (asset ID, location, notes, user). |

```
gam info browser <Browser ID> <Detail>
```

### Move Chrome browsers to an OU

Moves managed Chrome browsers to another OU so different policies apply. Pick them by browser IDs (comma separated), a browser query, or the OU they are in now. If this fails with a permission error after updating to GAM 7.49.00: run 'gam oauth update' once and tick 'Chrome Management API - Browsers'.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Move TO this OU | Yes | *Pick...* lists them. |
| Pick browsers by | Yes | Choose: Browser IDs (comma separated); A browser query (e.g. machine\_name:LAB-\*); The OU they are in now. |
| Browser IDs / query / current OU | Yes |  |

```
gam move browsers ou <Move TO this OU> <Pick browsers by> <Browser IDs / query / current OU>
```

### Update a Chrome browser's asset ID / location / notes / user

Sets the annotated fields on a managed Chrome browser (the same fields as a Chromebook's asset tag and location). Fill in only what you want to change. If this fails with a permission error after updating to GAM 7.49.00: run 'gam oauth update' once and tick 'Chrome Management API - Browsers'.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Browser ID (browserPermanentId column; deviceId before GAM 7.49) | Yes | *Pick...* lists them. |
| Asset ID (optional) |  |  |
| Location (optional) |  |  |
| Notes (optional) |  |  |
| User (optional) |  |  |

```
gam update browser <Browser ID> [assetid <Asset ID>] [location <Location>] [notes <Notes>] [user <User>]
```

### Delete a Chrome browser (DESTRUCTIVE)

Removes a browser from Chrome Browser Cloud Management. It stops receiving your policies until it is enrolled again. If this fails with a permission error after updating to GAM 7.49.00: run 'gam oauth update' once and tick 'Chrome Management API - Browsers'.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Browser ID (browserPermanentId column; deviceId before GAM 7.49) | Yes | *Pick...* lists them. |

```
gam delete browser <Browser ID>
```

## Browser enrollment tokens

### Create a browser enrollment token

Creates a token used to enroll Chrome browsers into management (deployed to machines by GPO/registry or MDM). Browsers enrolled with it land in the OU you choose. Treat the token like a password. The token does not expire - revoke it when it is no longer needed (GAM 7.49.01 removed the 'expire' option). If this fails with a permission error after updating to GAM 7.49.00: run 'gam oauth update' once and tick 'Chrome Management API - Enrollment Tokens'.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| OU for enrolled browsers (optional, blank = top level) |  | *Pick...* lists them. |

```
gam create browsertoken [ou <OU for enrolled browsers>]
```

### List browser enrollment tokens - CSV/Sheet

Prints your Chrome browser enrollment tokens with their OU, state, and expiration. If this fails with a permission error after updating to GAM 7.49.00: run 'gam oauth update' once and tick 'Chrome Management API - Enrollment Tokens'.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print browsertokens [todrive]
```

### Revoke a browser enrollment token (DESTRUCTIVE)

Revokes an enrollment token so it can no longer enroll browsers (already-enrolled browsers stay enrolled). Use the token's permanent ID from 'List browser enrollment tokens'. If this fails with a permission error after updating to GAM 7.49.00: run 'gam oauth update' once and tick 'Chrome Management API - Enrollment Tokens'.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Token permanent ID | Yes |  |

```
gam revoke browsertoken <Token permanent ID>
```

## Managed Chrome profiles

### List managed Chrome profiles - CSV/Sheet

Prints managed Chrome profiles (a signed-in work profile in Chrome on any computer) with user, OS, Chrome version, and last activity. Optional filter e.g. osPlatformType=WINDOWS

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Filter (optional) |  |  |

```
gam print chromeprofiles [filter <Filter>] [todrive]
```

### Chrome profile info

Shows one managed Chrome profile. Use the profile ID from 'List managed Chrome profiles'.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Profile ID | Yes |  |

```
gam info chromeprofile <Profile ID>
```

### Send a command to a Chrome profile (clear cache / cookies)

Sends a remote command to a managed Chrome profile: clear its cache, clear its cookies, or check for extension updates.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Profile ID | Yes |  |
| Command | Yes | Choose: Clear cache; Clear cookies; Check for extension updates. |

```
gam create chromeprofilecommand <Profile ID> <Command>
```

### Show a Chrome profile's command results

Shows the remote commands sent to a Chrome profile and their results.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Profile ID | Yes |  |

```
gam show chromeprofilecommands <Profile ID>
```

### Delete a managed Chrome profile (DESTRUCTIVE)

Deletes a managed Chrome profile record.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Profile ID | Yes |  |

```
gam delete chromeprofile <Profile ID>
```

## Apps &amp; extensions

### List installed Chrome apps &amp; extensions - CSV/Sheet

Prints every Chrome app and extension installed on managed devices and browsers, with install counts and permissions - a quick extension audit. Optionally limit it to an OU and its sub-OUs.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| OU (optional, includes sub-OUs) |  | *Pick...* lists them. |

```
gam print chromeapps [ou_and_children <OU>] [todrive]
```

### Chrome extensions on managed browsers - which machines have each (CSV)

For Chrome browsers managed with Chrome Browser Cloud Management (Windows / Mac, not Chromebooks): every extension, how many machines have it, how it got there (forced by policy, added by the user, sideloaded), its permissions and the machine names. Pick 'Sideloaded' to find extensions installed outside the Web Store. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Browsers in OU (blank = every managed browser) |  | *Pick...* lists them. |
| Which extensions | Yes | Choose: Every extension; Not installed by policy (users added them, or sideloaded); Sideloaded / developer installs only. |
| Rows | Yes | Choose: One row per extension; One row per extension version. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Which devices have an app / extension installed - CSV/Sheet

Prints the devices and browsers that have one app or extension installed - e.g. find every machine with a risky extension.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| App / extension ID | Yes |  |
| Type | Yes | Choose: Extension; Chrome app; Theme; Hosted app; Android app. |
| OU (optional, includes sub-OUs) |  | *Pick...* lists them. |

```
gam print chromeappdevices appid <App / extension ID> apptype <Type> [ou_and_children <OU>] [todrive]
```

### Chrome app / extension info

Shows details about an app or extension from the Chrome Web Store, Google Play, or a web app (name, permissions, publisher).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Where it comes from | Yes | Choose: Chrome Web Store (extension / app); Google Play (Android app); Web app. |
| App / extension ID | Yes |  |

```
gam info chromeapp <Where it comes from> <App / extension ID>
```

## Chrome policies

### Show Chrome policies for an OU - CSV/Sheet

Prints the Chrome policies that apply to an OU (the settings under Devices &gt; Chrome). Optional filter narrows it, e.g. chrome.users.\* or chrome.devices.\*

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| OU path | Yes | *Pick...* lists them. |
| Filter (optional) e.g. chrome.users.\* |  |  |

```
gam print chromepolicies ou <OU path> [filter <Filter>] [todrive]
```

### Set a Chrome policy for an OU

Sets one Chrome policy setting for an OU. Find the schema and field names with 'Look up Chrome policy schemas'. Example: schema chrome.users.UserPrintersAllowed field userPrintersAllowed value false. Add more field value pairs in the advanced box.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Policy schema e.g. chrome.users.UserPrintersAllowed | Yes |  |
| Field e.g. userPrintersAllowed | Yes |  |
| Value e.g. false | Yes |  |
| OU path | Yes | *Pick...* lists them. |

```
gam update chromepolicy <Policy schema> <Field> <Value> ou <OU path>
```

### Remove a Chrome policy from an OU (inherit again) (DESTRUCTIVE)

Deletes an OU's own setting for a Chrome policy so it inherits the parent OU's value again.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Policy schema e.g. chrome.users.UserPrintersAllowed | Yes |  |
| OU path | Yes | *Pick...* lists them. |

```
gam delete chromepolicy <Policy schema> ou <OU path>
```

### Look up Chrome policy schemas

Lists the Chrome policy schemas (the names used by 'Set a Chrome policy'). Optional filter e.g. chrome.users.\* or chrome.devices.\*

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Filter (optional) e.g. chrome.users.\* |  |  |

```
gam show chromeschemas [filter <Filter>]
```

### Chrome policy schema details

Shows one Chrome policy schema: its fields, allowed values, and description.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Policy schema e.g. chrome.users.UserPrintersAllowed | Yes |  |

```
gam info chromeschema <Policy schema>
```

### Upload a wallpaper / avatar image for Chrome policy

Uploads an image for a Chrome wallpaper or avatar policy. GAM prints a value to use when you set the matching policy.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Image for | Yes | Choose: User wallpaper; User avatar; Sign-in screen wallpaper; Managed guest wallpaper; Managed guest avatar. |
| Image file | Yes | *Browse...* picks the file. |

```
gam create chromepolicyimage <Image for> <Image file>
```

## Networks &amp; versions

### Create a Chrome network (Wi-Fi / Ethernet / VPN) from JSON

Creates a managed network for an OU from a JSON file that describes it (the same settings as Devices &gt; Networks in the Admin console).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| OU path | Yes | *Pick...* lists them. |
| Network name | Yes |  |
| JSON file | Yes | *Browse...* picks the file. |

```
gam create chromenetwork <OU path> <Network name> json file <JSON file>
```

### Delete a Chrome network (DESTRUCTIVE)

Deletes a managed network from an OU. Undo: create it again from its JSON.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| OU path | Yes | *Pick...* lists them. |
| Network ID | Yes |  |

```
gam delete chromenetwork <OU path> <Network ID>
```

### Chrome version history - CSV/Sheet

Prints Google's Chrome version history for a platform and channel - useful when planning updates or checking what is current.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Platform | Yes | Choose: Windows 64-bit; Windows 32-bit; Mac; Mac (Apple silicon); Linux; Android; iOS; All. |
| Channel | Yes | Choose: Stable; Beta; Dev; Canary. |

```
gam print chromehistory versions platform <Platform> channel <Channel> [todrive]
```
