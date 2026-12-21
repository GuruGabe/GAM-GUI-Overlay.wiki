2-Step Verification, backup codes, app access, the Alert Center and encryption certificates.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Sign-in, 2-Step Verification &amp; app access**

- [Sign user out everywhere](#sign-user-out-everywhere)
- [Turn 2-Step Verification OFF (DESTRUCTIVE)](#turn-2-step-verification-off-destructive)
- [2-Step Verification (2SV) enrollment report - CSV/Sheet](#2-step-verification-2sv-enrollment-report---csvsheet)
- [Generate backup codes](#generate-backup-codes)
- [Show backup codes](#show-backup-codes)
- [Delete a user's backup codes (DESTRUCTIVE)](#delete-a-users-backup-codes-destructive)
- [Show app passwords (ASPs)](#show-app-passwords-asps)
- [Delete all app passwords (DESTRUCTIVE)](#delete-all-app-passwords-destructive)
- [Show OAuth tokens](#show-oauth-tokens)
- [Revoke one app's access](#revoke-one-apps-access)
- [Deprovision (offboarding)](#deprovision-offboarding)

**Mailbox checks**

- [Mailbox takeover audit (one user)](#mailbox-takeover-audit-one-user)
- [Show mailbox rules (Gmail filters)](#show-mailbox-rules-gmail-filters)
- [List email monitors on a mailbox](#list-email-monitors-on-a-mailbox)
- [Create an email monitor (copy a mailbox's mail) (DESTRUCTIVE)](#create-an-email-monitor-copy-a-mailboxs-mail-destructive)
- [Delete an email monitor (DESTRUCTIVE)](#delete-an-email-monitor-destructive)

**Alert Center**

- [Show security &amp; admin alerts - CSV/Sheet](#show-security--admin-alerts---csvsheet)
- [Alert details](#alert-details)
- [Rate an alert (feedback)](#rate-an-alert-feedback)
- [List alert feedback - CSV/Sheet](#list-alert-feedback---csvsheet)
- [Delete an alert](#delete-an-alert)
- [Restore a deleted alert](#restore-a-deleted-alert)
- [Show Alert Center settings](#show-alert-center-settings)
- [Send alerts to a Pub/Sub topic](#send-alerts-to-a-pubsub-topic)
- [Stop sending alerts to Pub/Sub](#stop-sending-alerts-to-pubsub)

**S/MIME certificates**

- [List a user's S/MIME certificates - CSV/Sheet](#list-a-users-smime-certificates---csvsheet)
- [Upload an S/MIME certificate](#upload-an-smime-certificate)
- [Make an S/MIME certificate the default](#make-an-smime-certificate-the-default)
- [Delete an S/MIME certificate (DESTRUCTIVE)](#delete-an-smime-certificate-destructive)

**Client-side encryption (CSE)**

- [List a user's CSE identities - CSV/Sheet](#list-a-users-cse-identities---csvsheet)
- [List a user's CSE key pairs - CSV/Sheet](#list-a-users-cse-key-pairs---csvsheet)
- [Create a CSE key pair (advanced)](#create-a-cse-key-pair-advanced)
- [Enable or disable a CSE key pair](#enable-or-disable-a-cse-key-pair)
- [Permanently destroy a CSE key pair (DESTRUCTIVE)](#permanently-destroy-a-cse-key-pair-destructive)
- [Create a CSE identity from a key pair](#create-a-cse-identity-from-a-key-pair)
- [Delete a CSE identity (DESTRUCTIVE)](#delete-a-cse-identity-destructive)

---

## Sign-in, 2-Step Verification &amp; app access

### Sign user out everywhere

Kills all web and device sessions. First move for a compromised account.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> signout
```

### Turn 2-Step Verification OFF (DESTRUCTIVE)

Disables the user's 2SV enrollment (e.g. when they lost their device and need to re-enroll). Reduces account security until re-enrolled.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> turnoff2sv
```

### 2-Step Verification (2SV) enrollment report - CSV/Sheet

Lists every user with whether 2-Step Verification is ENROLLED and whether it is ENFORCED for them - the report to run for a security review or to find accounts that still need 2FA turned on.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print users fields primaryemail,name,orgunitpath,suspended,isenrolledin2sv,isenforcedin2sv [todrive]
```

### Generate backup codes

Creates a fresh set of 2SV backup codes for the user.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> update backupcodes
```

### Show backup codes

Shows the user's current 2SV backup codes.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> show backupcodes
```

### Delete a user's backup codes (DESTRUCTIVE)

Invalidates all of a user's 2-Step Verification backup codes (e.g. after they were exposed). Undo: generate new ones (Generate backup codes) - the old codes never work again.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> delete backupcodes
```

### Show app passwords (ASPs)

Lists the user's application-specific passwords. Attackers sometimes create one to keep mailbox access after a password reset.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> show asps
```

### Delete all app passwords (DESTRUCTIVE)

Revokes every application-specific password for the user. Undo: none in GAM - the user creates new app passwords.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> delete asps all
```

### Show OAuth tokens

Lists third-party apps this user has granted access to. A malicious OAuth app is another common attacker foothold.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print tokens
```

### Revoke one app's access

Deletes the OAuth grant for a specific client ID (from Show tokens). Undo: the user signs in to the app again and gives it access.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Client ID (copy from Show OAuth tokens) | Yes |  |

```
gam user <User email> delete tokens clientid <Client ID>
```

### Deprovision (offboarding)

Deletes app passwords, backup codes, and OAuth tokens; optionally also signs out and disables 2SV. If your domain ENFORCES 2-Step Verification, the 2SV part fails (exit 50) - everything else is still done. Undo: none for the removed app passwords, backup codes and app access - the user sets them up again.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> deprovision popimap signout turnoff2sv
```

## Mailbox checks

### Mailbox takeover audit (one user)

One-click READ-ONLY check of the four places an email attacker hides after phishing an account: Gmail filters/rules, forwarding addresses, send-as identities, and mailbox delegates. Nothing is changed - it just shows you all four so you can spot anything the user did not set up themselves. Run this first on any suspected compromised account.

Only reads.

| Box | Required | What to enter |
|---|---|---|
| Mailbox e.g. user@example.com | Yes |  |

### Show mailbox rules (Gmail filters)

Lists every Gmail filter (rule) on a mailbox with its conditions and actions. Attackers who phish an account often add a rule that auto-deletes or forwards incoming mail to hide their tracks. Watch for actions like trash/delete, forward to an OUTSIDE address, or skip-inbox combined with mark-as-read.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox e.g. user@example.com | Yes | *Pick...* lists them. |

```
gam user <Mailbox> show filters
```

### List email monitors on a mailbox

Shows email monitors (the Email Audit API): mailboxes whose mail is being copied to another address.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Monitored mailbox | Yes |  |

```
gam audit monitor list <Monitored mailbox>
```

### Create an email monitor (copy a mailbox's mail) (DESTRUCTIVE)

Copies a user's incoming and outgoing mail to another address until the end time (Email Audit API) - for a legal or HR investigation. Use only with proper authorization. Enter the end in your local time; GAMGUI converts it to UTC for Google. With no end date GAM's default applies (30 days from now).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox to monitor | Yes |  |
| Send copies to | Yes |  |
| End date (optional, YYYY-MM-DD or MM-DD-YYYY) |  |  |
| End time, your local time (optional; blank = midnight) |  |  |

```
gam audit monitor create <Mailbox to monitor> <Send copies to> [end <date and time>]
```

### Delete an email monitor (DESTRUCTIVE)

Stops copying a mailbox's mail to the destination address. Undo: create it again (Create an email monitor).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Monitored mailbox | Yes |  |
| Destination address | Yes |  |

```
gam audit monitor delete <Monitored mailbox> <Destination address>
```

## Alert Center

### Show security &amp; admin alerts - CSV/Sheet

Prints the alerts Google raised for the domain (suspicious logins, leaked passwords, malware/phishing, device compromise, and more) - the same alerts shown in the Admin console Alert Center. Narrow them in the advanced box, e.g. filter "createTime &gt;= 2026-09-01T00:00:00Z" (see the GAM wiki for filter fields).

Only reads - Results to screen, Google Sheet or CSV.

```
gam print alerts [todrive]
```

### Alert details

Shows the full details of one Alert Center alert. Get the alert ID from 'Show security &amp; admin alerts'.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Alert ID | Yes |  |

```
gam info alert <Alert ID>
```

### Rate an alert (feedback)

Tells Google how useful an alert was.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Alert ID | Yes |  |
| Rating | Yes | Choose: Very useful; Somewhat useful; Not useful. |

```
gam create alertfeedback <Alert ID> <Rating>
```

### List alert feedback - CSV/Sheet

Prints the feedback given on alerts, optionally for one alert.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Alert ID (optional) |  |  |

```
gam print alertfeedback [alertid <Alert ID>] [todrive]
```

### Delete an alert

Deletes (dismisses) an Alert Center alert. It can be brought back with 'Restore a deleted alert'.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Alert ID | Yes |  |

```
gam delete alert <Alert ID>
```

### Restore a deleted alert

Brings back an Alert Center alert that was deleted.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Alert ID | Yes |  |

```
gam undelete alert <Alert ID>
```

### Show Alert Center settings

Shows where Alert Center sends alert notifications (a Cloud Pub/Sub topic), if anywhere.

Only reads.

```
gam show alertsettings
```

### Send alerts to a Pub/Sub topic

Sends Alert Center notifications to a Google Cloud Pub/Sub topic (for a SIEM or ticketing integration). Format: projects/&lt;project&gt;/topics/&lt;topic&gt;

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Pub/Sub topic | Yes |  |

```
gam update alertsettings <Pub/Sub topic>
```

### Stop sending alerts to Pub/Sub

Clears the Alert Center Pub/Sub notification setting. Undo: Send alerts to a Pub/Sub topic.

**Asks "Are you sure?" first**.

```
gam clear alertsettings
```

## S/MIME certificates

### List a user's S/MIME certificates - CSV/Sheet

Prints the S/MIME certificates on a user's mailbox (for signed and encrypted email).

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print smimes [todrive]
```

### Upload an S/MIME certificate

Uploads a user's S/MIME certificate (a .p12 / .pfx file) and makes it their default. The certificate password is masked in GAMGUI's log file.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Certificate file (.p12 / .pfx) | Yes | *Browse...* picks the file. |
| Certificate password (if it has one) |  |  |

```
gam user <User email> add smime file <Certificate file> [password <Certificate password>] default
```

### Make an S/MIME certificate the default

Picks which of a user's S/MIME certificates Gmail uses. Get the ID from 'List a user's S/MIME certificates'.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Certificate ID | Yes |  |

```
gam user <User email> update smime default id <Certificate ID>
```

### Delete an S/MIME certificate (DESTRUCTIVE)

Removes one S/MIME certificate from a user's mailbox. Undo: upload it again (Upload an S/MIME certificate) - keep the file.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Certificate ID | Yes |  |

```
gam user <User email> delete smime id <Certificate ID>
```

## Client-side encryption (CSE)

### List a user's CSE identities - CSV/Sheet

Prints a user's Gmail client-side encryption (CSE) identities.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print cseidentities [todrive]
```

### List a user's CSE key pairs - CSV/Sheet

Prints a user's Gmail client-side encryption key pairs and their state.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print csekeypairs [todrive]
```

### Create a CSE key pair (advanced)

Creates a Gmail CSE key pair for a user from their certificate folder and wrapped-private-key folder, and adds a CSE identity for it. See the GAM wiki 'Users - Gmail - Client Side Encryption' for the file layout.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Certificate folder on this PC | Yes |  |
| Wrapped private key folder on this PC | Yes |  |

```
gam user <User email> create csekeypair incertdir <Certificate folder on this PC> inkeydir <Wrapped private key folder on this PC> addidentity
```

### Enable or disable a CSE key pair

Turns a user's CSE key pair on or off.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Action | Yes | Choose: Disable; Enable. |
| Key pair ID | Yes |  |

```
gam user <User email> <Action> csekeypair <Key pair ID>
```

### Permanently destroy a CSE key pair (DESTRUCTIVE)

OBLITERATES a CSE key pair. Mail encrypted only with it can never be decrypted again. Disable it first and make sure it is no longer needed.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Key pair ID | Yes |  |

```
gam user <User email> obliterate csekeypair <Key pair ID>
```

### Create a CSE identity from a key pair

Creates a Gmail CSE identity that uses an existing key pair.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Key pair ID | Yes |  |

```
gam user <User email> create cseidentity primarykeypairid <Key pair ID>
```

### Delete a CSE identity (DESTRUCTIVE)

Deletes a user's Gmail CSE identity. Undo: create it again (Create a CSE identity from a key pair).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> delete cseidentity
```
