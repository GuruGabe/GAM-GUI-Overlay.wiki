What to do when somebody else got into an account: contain, collect evidence, clean up.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Respond to a compromised account (guided)](#respond-to-a-compromised-account-guided)
- [Compromised account checklist (steps GAM cannot do)](#compromised-account-checklist-steps-gam-cannot-do)
- [Trace an IP address - every account it touched, in every log (CSV)](#trace-an-ip-address---every-account-it-touched-in-every-log-csv)
- [Who clicked a phishing link (Gmail log) - CSV](#who-clicked-a-phishing-link-gmail-log---csv)
- [Suspicious sign-ins - whole domain (CSV/Sheet)](#suspicious-sign-ins---whole-domain-csvsheet)
- [Sign-ins from outside your countries - whole domain (CSV)](#sign-ins-from-outside-your-countries---whole-domain-csv)
- [Google Takeout exports - whole domain (CSV/Sheet)](#google-takeout-exports---whole-domain-csvsheet)
- [Password, recovery and 2SV changes - whole domain (CSV/Sheet)](#password-recovery-and-2sv-changes---whole-domain-csvsheet)
- [Lock out several compromised accounts at once (DESTRUCTIVE)](#lock-out-several-compromised-accounts-at-once-destructive)
- [Sign out many users at once (revoke sessions)](#sign-out-many-users-at-once-revoke-sessions)

---

### Respond to a compromised account (guided)

One run for an account someone else got into. 1) CONTAIN: blocks sign-in with a password nobody can type and signs the account out everywhere (revokes every session cookie). 2) EVIDENCE (read-only, saved to a timestamped folder under Logs): account details incl. recovery email/phone, Gmail filters, forwarding, delegates, send-as, vacation reply, app passwords, OAuth app access, mobile devices, mail sent recently, drafts, mail moved to the Trash, Google Sites, links clicked, and the sign-in (IP address), account-change, Takeout, SSO, contacts, device, Drive and Gmail logs - then FINDINGS: every sign-in IP address with its country and whether Google flagged it suspicious. 3) REMOVE FOOTHOLDS: app passwords, backup codes and every app's access; optionally IMAP/POP and 2-Step Verification. 4) Optionally SUSPEND (last - GAM cannot remove backup codes from a suspended user). 5) Shows the checklist of steps GAM cannot do (saved passwords in the browser, malware scan, re-enrolling 2SV...). If a phishing email started it, fill in its From / Subject and GAMGUI offers to open the Full incident-response workflow to remove it from every mailbox. Choose 'Only collect the evidence' to change nothing.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Compromised account | Yes | *Pick...* lists them. |
| What to do with the account | Yes | Choose: Lock it out but keep it active (sign-in blocked, mail still arrives) - recommended; Lock it out AND suspend it (also stops new mail); Only collect the evidence - change nothing (read-only). |
| Remove app passwords, backup codes and every app's access | Yes | Choose: Yes - remove them (recommended); No - leave them. |
| Turn off IMAP and POP (attackers use them to download mail) | Yes | Choose: Yes - turn them off (recommended); No - leave them as they are. |
| Turn off 2-Step Verification so the user re-enrolls (not possible where 2-Step Verification is enforced) | Yes | Choose: No - leave 2-Step Verification as it is; Yes - the attacker may have added their own phone or key. |
| Days of sign-in and activity logs to collect | Yes | Starts as: 30. |
| Phishing email that started it - From address (optional) |  |  |
| Phishing email - Subject words (optional) |  |  |

### Compromised account checklist (steps GAM cannot do)

Shows the checklist only - nothing runs. The user and their devices (saved passwords, Chrome sync, malware, 2-Step Verification), what to investigate in the Admin console, stopping the spread (link-blocking rule, Drive trust rule), notifying people, and settings to harden afterwards.

Guided task (several steps).

### Trace an IP address - every account it touched, in every log (CSV)

For one or more IP addresses (e.g. the odd ones in a compromised account's SignInIPs.csv): every account that address signed in to, and what it did - sign-ins, SSO sign-ins to other systems, Takeout exports, Drive and Gmail activity, app authorizations, account changes and Admin console actions. One CSV per log plus a list of the accounts it touched. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| IP address(es), comma separated (up to 5) | Yes |  |
| Days to look back (1-180; the Gmail log keeps 30) | Yes | Starts as: 30. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Who clicked a phishing link (Gmail log) - CSV

Everyone who clicked a link in a phishing email (Gmail log: 'link in message body clicked' and 'link in an attachment preview clicked'), found by the email's subject words or its Message-ID. For each click: who, when, from which IP address. Anyone listed should be locked out and change their password. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Subject words (any part of the subject) |  |  |
| Message-ID (exact - better than the subject) |  |  |
| Days to look back (1-30) | Yes | Starts as: 7. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Suspicious sign-ins - whole domain (CSV/Sheet)

Every sign-in Google flagged as suspicious, for the whole domain, with the account, time, IP address and country. Read-only.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Days to look back | Yes | Starts as: 7. |

```
gam report login user all filter is_suspicious==true start -<Days to look back>d [todrive]
```

### Sign-ins from outside your countries - whole domain (CSV)

Every successful sign-in from a country other than yours (e.g. US) in the last few days, for every account - with the IP address, country and whether Google flagged it - plus one row per account. A classic sign of a taken-over account. Read-only (on a big domain the sign-in log is large; keep the days small).

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Your countries - two-letter codes, comma separated | Yes | Starts as: US. |
| Days to look back (1-30) | Yes | Starts as: 3. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Google Takeout exports - whole domain (CSV/Sheet)

Every Google Takeout (download all my data) event in the domain - a compromised account mass-exporting mail and files shows up here. Read-only.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Days to look back | Yes | Starts as: 30. |

```
gam report takeout user all start -<Days to look back>d [todrive]
```

### Password, recovery and 2SV changes - whole domain (CSV/Sheet)

Every password, recovery email / phone and 2-Step Verification change in the domain (the user accounts log) - attackers change these to keep the account. Read-only.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Days to look back | Yes | Starts as: 7. |

```
gam report useraccounts user all start -<Days to look back>d [todrive]
```

### Lock out several compromised accounts at once (DESTRUCTIVE)

For several accounts at once (a CSV of the people who clicked, a group, an OU...): saves a record of them, then - after you type LOCK - blocks sign-in with a password nobody can type and signs them out everywhere; optionally suspends them too. Give each a new password later (Users &gt; Reset password).

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Also suspend them | Yes | Choose: No - lock them out, mail still arrives; Yes - also suspend (stops new mail too). |
| Folder for the record | Yes | Starts as: C:\\GAMExports. |

### Sign out many users at once (revoke sessions)

Signs the chosen users out of every web and device session (resets their sign-in cookies) - e.g. after shortening the session length, or for everyone who clicked a phishing link. They sign in again with their password.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |

```
gam <the target you chose> signout
```
