Delegates, forwarding, automatic replies, signatures, filters, labels, and finding or moving messages.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Delegates (mailbox access)**

- [Show delegates](#show-delegates)
- [Add delegate](#add-delegate)
- [Remove delegate](#remove-delegate)
- [Export delegates (whole domain)](#export-delegates-whole-domain)
- [BULK: add a delegate to many mailboxes](#bulk-add-a-delegate-to-many-mailboxes)
- [BULK: remove a delegate from many mailboxes (DESTRUCTIVE)](#bulk-remove-a-delegate-from-many-mailboxes-destructive)

**Forwarding**

- [Enable forwarding](#enable-forwarding)
- [Turn forwarding on (after registering)](#turn-forwarding-on-after-registering)
- [Turn forwarding off](#turn-forwarding-off)
- [Show forwarding addresses](#show-forwarding-addresses)
- [Forwarding address info](#forwarding-address-info)
- [Delete a forwarding address (DESTRUCTIVE)](#delete-a-forwarding-address-destructive)
- [Export forwarding addresses (whole domain)](#export-forwarding-addresses-whole-domain)
- [Is mail being auto-forwarded out? (security check)](#is-mail-being-auto-forwarded-out-security-check)
- [Check auto-forwarding for EVERYONE (security sweep) - CSV/Sheet](#check-auto-forwarding-for-everyone-security-sweep---csvsheet)
- [BULK: turn OFF auto-forwarding for many users (security)](#bulk-turn-off-auto-forwarding-for-many-users-security)

**Vacation / auto-reply**

- [Show a mailbox's vacation / auto-reply](#show-a-mailboxs-vacation--auto-reply)
- [Set vacation responder](#set-vacation-responder)
- [Vacation responder off](#vacation-responder-off)
- [Who has auto-reply ON? (whole domain) - CSV/Sheet](#who-has-auto-reply-on-whole-domain---csvsheet)
- [BULK: set vacation / auto-reply for many users](#bulk-set-vacation--auto-reply-for-many-users)
- [BULK: turn OFF vacation / auto-reply for many users](#bulk-turn-off-vacation--auto-reply-for-many-users)
- [Plain-text vacation replies to HTML - find, convert, put back (workflow)](#plain-text-vacation-replies-to-html---find-convert-put-back-workflow)

**Signatures &amp; send-as addresses**

- [Show a user's signature](#show-a-users-signature)
- [Set signature](#set-signature)
- [BULK: set email signature for many users](#bulk-set-email-signature-for-many-users)
- [Show send-as addresses](#show-send-as-addresses)
- [Send-as info](#send-as-info)
- [Add send-as address](#add-send-as-address)
- [Update send-as (name / signature) (advanced)](#update-send-as-name--signature-advanced)
- [Delete send-as address](#delete-send-as-address)

**Filters**

- [Show filters](#show-filters)
- [Gmail filter details](#gmail-filter-details)
- [Create filter](#create-filter)
- [Delete filter](#delete-filter)
- [Gmail filters that forward mail outside your domains (workflow)](#gmail-filters-that-forward-mail-outside-your-domains-workflow)

**Labels**

- [Show labels](#show-labels)
- [Labels with message counts - CSV/Sheet](#labels-with-message-counts---csvsheet)
- [Count matching messages per label - CSV/Sheet](#count-matching-messages-per-label---csvsheet)
- [Create label](#create-label)
- [Rename a Gmail label](#rename-a-gmail-label)
- [Rename or merge labels by pattern (advanced)](#rename-or-merge-labels-by-pattern-advanced)
- [Delete label](#delete-label)
- [Delete labels whose name matches a pattern (DESTRUCTIVE)](#delete-labels-whose-name-matches-a-pattern-destructive)
- [Delete ALL of a user's labels (DESTRUCTIVE)](#delete-all-of-a-users-labels-destructive)

**Messages in a mailbox**

- [Search messages (preview)](#search-messages-preview)
- [Who sends the most mail - messages per sender (CSV)](#who-sends-the-most-mail---messages-per-sender-csv)
- [Trash messages (DESTRUCTIVE)](#trash-messages-destructive)
- [Restore (untrash) messages](#restore-untrash-messages)
- [Mark messages as spam (DESTRUCTIVE)](#mark-messages-as-spam-destructive)
- [Add or remove a label on matching messages](#add-or-remove-a-label-on-matching-messages)
- [Forward matching messages to someone](#forward-matching-messages-to-someone)
- [Export matching messages to .eml files](#export-matching-messages-to-eml-files)
- [Copy email attachments to the user's Google Drive](#copy-email-attachments-to-the-users-google-drive)
- [Import a message from a file into a mailbox](#import-a-message-from-a-file-into-a-mailbox)
- [Archive messages into a Google Group](#archive-messages-into-a-google-group)
- [Copy all mail to another user (workflow)](#copy-all-mail-to-another-user-workflow)

**Send mail &amp; drafts**

- [Send an email as a user](#send-an-email-as-a-user)
- [BULK: email many users (one message each)](#bulk-email-many-users-one-message-each)
- [Create a draft in a user's mailbox](#create-a-draft-in-a-users-mailbox)

**Mailbox settings (IMAP, POP, language)**

- [Turn IMAP on/off](#turn-imap-onoff)
- [Turn POP on/off](#turn-pop-onoff)
- [Export IMAP access status (whole domain) - CSV/Sheet](#export-imap-access-status-whole-domain---csvsheet)
- [Export POP access status (whole domain) - CSV/Sheet](#export-pop-access-status-whole-domain---csvsheet)
- [Set mailbox language](#set-mailbox-language)
- [Show a user's language setting - CSV/Sheet](#show-a-users-language-setting---csvsheet)
- [Show a user's Gmail profile (message/thread counts) - CSV/Sheet](#show-a-users-gmail-profile-messagethread-counts---csvsheet)

---

## Delegates (mailbox access)

### Show delegates

Lists who can open this mailbox as a delegate.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |

```
gam user <Mailbox> show delegates
```

### Add delegate

Gives another user full mailbox access without sharing the password.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Delegate email | Yes | *Pick...* lists them. |

```
gam user <Mailbox> add delegate <Delegate email>
```

### Remove delegate

Revokes delegate access. Undo: add them back (Add delegate).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Delegate email | Yes | *Pick...* lists them. |

```
gam user <Mailbox> delete delegate <Delegate email>
```

### Export delegates (whole domain)

Prints every mailbox's delegates across the domain to CSV/Sheet.

Only reads - Results to screen, Google Sheet or CSV.

```
gam all users print delegates [todrive]
```

### BULK: add a delegate to many mailboxes

Gives one person delegate access (they can read/send as the mailbox) to every mailbox in the chosen scope - e.g. give a front-office assistant access to a set of shared mailboxes.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Delegate email (who gets access) | Yes | *Pick...* lists them. |

```
gam <the target you chose> delegate to <Delegate email>
```

### BULK: remove a delegate from many mailboxes (DESTRUCTIVE)

Removes one person's delegate access from every mailbox in the chosen scope - e.g. revoking a departing assistant's access everywhere at once. Undo: BULK: add a delegate to many mailboxes (same scope).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Delegate email (whose access to remove) | Yes | *Pick...* lists them. |

```
gam <the target you chose> delete delegate <Delegate email>
```

## Forwarding

### Enable forwarding

Registers the destination and turns forwarding on; a copy stays in the mailbox (keep).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Forward to | Yes |  |

```
gam user <Mailbox> add forwardingaddress <Forward to>
```

### Turn forwarding on (after registering)

Second step: activates forwarding to an already-registered address.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Forward to | Yes |  |

```
gam user <Mailbox> forward on keep <Forward to>
```

### Turn forwarding off

Stops forwarding for the mailbox.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |

```
gam user <Mailbox> forward off
```

### Show forwarding addresses

Lists the forwarding addresses registered on a mailbox.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |

```
gam user <Mailbox> show forwardingaddresses
```

### Forwarding address info

Shows the status (pending/accepted) of one registered forwarding address.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Forwarding address | Yes |  |

```
gam user <Mailbox> info forwardingaddress <Forwarding address>
```

### Delete a forwarding address (DESTRUCTIVE)

Removes a registered forwarding address from a mailbox. If it was the active forwarding target, forwarding stops. Undo: add it again (Enable forwarding) - an outside address may have to confirm again.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Forwarding address | Yes |  |

```
gam user <Mailbox> delete forwardingaddress <Forwarding address>
```

### Export forwarding addresses (whole domain)

Prints every mailbox's registered forwarding addresses across the domain to CSV/Sheet - useful for spotting unexpected auto-forwarding.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Show whether each address is turned on (optional, GAM 7.46.08+) |  | Choose: No; Yes. Starts as: No. |

```
gam all users print forwardingaddresses [<Show whether each address is turned on>] [todrive]
```

### Is mail being auto-forwarded out? (security check)

Shows whether a mailbox has automatic forwarding turned ON and, if so, where it sends copies. Compromised accounts are often set to quietly forward a copy of every email to an outside address - this is the fastest way to check one mailbox.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |

```
gam user <Mailbox> show forward
```

### Check auto-forwarding for EVERYONE (security sweep) - CSV/Sheet

Prints the auto-forwarding setting for every mailbox in the domain - who has forwarding ON and the destination. Run this after a phishing incident to catch any account quietly forwarding mail to an outsider.

Only reads - Results to screen, Google Sheet or CSV.

```
gam all users print forward [todrive]
```

### BULK: turn OFF auto-forwarding for many users (security)

Turns automatic forwarding OFF for every mailbox in the chosen scope - the remediation step after a phishing incident, to stop any accounts quietly forwarding mail out. Pair it with 'Check auto-forwarding for EVERYONE' to find them first.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |

```
gam <the target you chose> forward off
```

## Vacation / auto-reply

### Show a mailbox's vacation / auto-reply

Shows whether a mailbox has an out-of-office / vacation auto-reply turned on and its message - handy when someone reports odd auto-replies or you are cleaning up after an account issue.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |

```
gam user <Mailbox> show vacation
```

### Set vacation responder

Turns on an automatic reply. Dates are YYYY-MM-DD (Google's format).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Subject | Yes |  |
| Message | Yes |  |
| Start date YYYY-MM-DD (optional) |  |  |
| End date YYYY-MM-DD (optional) |  |  |

```
gam user <Mailbox> vacation on subject <Subject> message <Message> [startdate <Start date YYYY-MM-DD>] [enddate <End date YYYY-MM-DD>]
```

### Vacation responder off

Turns the automatic reply off.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |

```
gam user <Mailbox> vacation off
```

### Who has auto-reply ON? (whole domain) - CSV/Sheet

Prints every mailbox that currently has a vacation / out-of-office auto-reply turned ON, with the reply message - useful for catching stale auto-replies or an auto-reply an attacker set on a compromised account.

Only reads - Results to screen, Google Sheet or CSV.

```
gam all users print vacation enabledonly [todrive]
```

### BULK: set vacation / auto-reply for many users

Turns ON an out-of-office auto-reply with the same subject and message for every mailbox in the chosen scope - e.g. a summer-break reply for all staff. Add startdate &lt;date&gt; enddate &lt;date&gt; in the advanced box to limit when it runs.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Subject | Yes |  |
| Message (HTML allowed) | Yes |  |

```
gam <the target you chose> vacation on subject <Subject> message <Message>
```

### BULK: turn OFF vacation / auto-reply for many users

Turns the auto-reply OFF for every mailbox in the chosen scope - e.g. clear the summer reply for all staff when school resumes.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |

```
gam <the target you chose> vacation off
```

### Plain-text vacation replies to HTML - find, convert, put back (workflow)

Finds vacation / auto-replies saved as plain text and turns them into HTML (line breaks kept) - subject, dates and on/off stay as they are. The report keeps each original, so 'Put back' undoes it.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| What to do | Yes | Choose: Find plain-text replies (read-only report); Convert the replies listed in a report to HTML; Put the original plain text back (same report). |
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Which replies (for Find) | Yes | Choose: Only replies that are switched on; Every saved reply, on or off. |
| Report file (for Convert / Put back - the Vacation-PlainText-...csv) |  | *Browse...* picks the file. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

## Signatures &amp; send-as addresses

### Show a user's signature

Shows a user's current Gmail signature.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> show signature
```

### Set signature

Replaces the mailbox signature (plain text or HTML).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Signature text | Yes |  |

```
gam user <Mailbox> signature <Signature text>
```

### BULK: set email signature for many users

Sets the SAME email signature on every mailbox in the chosen scope - e.g. roll out a district-standard footer to all staff. You can use HTML. To personalize per user, write {NAME} in the signature and put replace NAME field:name.fullname in the advanced box (GAM's Tag Replace wiki lists the fields), or point at a file with file C:\\sig.html instead of typing text.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Signature text (HTML allowed) | Yes |  |

```
gam <the target you chose> signature <Signature text>
```

### Show send-as addresses

Lists the mailbox's send-as identities.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |

```
gam user <Mailbox> show sendas
```

### Send-as info

Shows the settings of one send-as identity (name, signature, verified).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Send-as address | Yes |  |

```
gam user <Mailbox> info sendas <Send-as address>
```

### Add send-as address

Adds a 'send mail as' identity to the mailbox.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Send-as address | Yes |  |
| Display name | Yes |  |

```
gam user <Mailbox> add sendas <Send-as address> name <Display name>
```

### Update send-as (name / signature) (advanced)

Changes an existing send-as identity: its display name, and (in the advanced box) its signature or default flag, e.g. signature "..." or default or replyto boss@ex.com.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Send-as address | Yes |  |
| Display name | Yes |  |

```
gam user <Mailbox> update sendas <Send-as address> name <Display name>
```

### Delete send-as address

Removes a 'send mail as' identity. Undo: add it again (Add send-as address).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Send-as address | Yes |  |

```
gam user <Mailbox> delete sendas <Send-as address>
```

## Filters

### Show filters

Lists a mailbox's Gmail filters and their IDs.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |

```
gam user <Mailbox> show filters
```

### Gmail filter details

Shows one Gmail filter in full - its criteria and actions. Get the ID from 'Show filters'.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Filter ID | Yes |  |

```
gam user <User email> info filters <Filter ID>
```

### Create filter

Creates a Gmail filter. Fill any of the criteria (from / subject / words), and it applies the chosen label. For other actions (archive, markread, star, trash, forward) use the advanced box.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| From (optional) |  |  |
| Subject contains (optional) |  |  |
| Has the words (optional) |  |  |
| Apply label | Yes |  |

```
gam user <Mailbox> create filter [from <From>] [subject <Subject contains>] [haswords <Has the words>] label <Apply label>
```

### Delete filter

Deletes a filter by its ID (get the ID from Show filters). Undo: create it again (Create filter) - note its settings first (Gmail filter details).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Filter ID | Yes |  |

```
gam user <Mailbox> delete filters <Filter ID>
```

### Gmail filters that forward mail outside your domains (workflow)

Finds every Gmail filter that FORWARDS mail to an address outside your domains - a common sign of a taken-over account, or of mail leaving the district. The report lists each filter (who, what it matches, where it forwards). To remove them: delete the rows to KEEP from the report, then run this again with 'Delete the filters listed in a report' (you type DELETE first; the report stays as the record).

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| What to do | Yes | Choose: Find them (read-only report); Delete the filters listed in a report (DESTRUCTIVE). Starts as: Find them (read-only report). |
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Your own domains, comma separated (forwards to these are fine) |  |  |
| Folder for the report | Yes | Starts as: C:\\GAMExports. |
| Delete: the report file (Gmail-OutsideForwardFilters-...csv) |  | *Browse...* picks the file. |

## Labels

### Show labels

Lists the mailbox's Gmail labels.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |

```
gam user <Mailbox> show labels
```

### Labels with message counts - CSV/Sheet

Every Gmail label in the mailbox with its ID and how many messages (and unread messages) it holds - Gmail's own counts, so it is quick even for a big mailbox.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Which labels |  | Choose: All labels (INBOX, SPAM... too); Only the labels the user made. Starts as: All labels (INBOX, SPAM... too). |

```
gam user <Mailbox> print labels [onlyuser <Which labels>] showcounts [todrive]
```

### Count matching messages per label - CSV/Sheet

For the messages a search finds (e.g. everything from one sender), how many are in each label - one label per row. Reads each matching message, so narrow the search for a big mailbox. Needs GAM 7.48.25 or newer (label IDs: 7.48.26).

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. after:2026/10/01 has:attachment |  |  |
| Max messages to read (blank = all that match) |  |  |
| Show label IDs too |  | Choose: No - names only; Yes - names and IDs (GAM 7.48.26+). Starts as: No - names only. |

```
gam user <Mailbox> print messages query <search from the From / Subject boxes> [max_to_print <Max messages to read>] showlabels countsonly oneitemperrow [<Show label IDs too>] [todrive]
```

### Create label

Creates a Gmail label in the mailbox.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Label name | Yes |  |

```
gam user <Mailbox> create label <Label name>
```

### Rename a Gmail label

Renames one label in a mailbox; messages keep the label under its new name.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Current label name | Yes |  |
| New label name | Yes |  |

```
gam user <Mailbox> update labelsettings <Current label name> name <New label name>
```

### Rename or merge labels by pattern (advanced)

Renames every label whose name matches a pattern (a regular expression); %s in the replacement is the matched part. Add merge in the advanced box to merge into labels that already exist. Example: pattern ^Old/(.\*)$ replacement New/%s

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Match pattern (regex) e.g. ^Old/(.\*)$ | Yes |  |
| Replacement e.g. New/%s | Yes |  |

```
gam user <Mailbox> update labels search <Match pattern> replace <Replacement>
```

### Delete label

Deletes a Gmail label from the mailbox. Messages that had the label are NOT deleted; they only lose the label. Undo: create the label again and add it back to the messages.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Label name | Yes |  |

```
gam user <Mailbox> delete label <Label name>
```

### Delete labels whose name matches a pattern (DESTRUCTIVE)

Deletes every label of the mailbox whose name matches a regular expression - e.g. ^Old/ for 'Old' and everything under it. The messages are NOT deleted; they just lose that label. Use Show labels first to see what matches.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Label names matching (regular expression, e.g. ^Old/) | Yes |  |

```
gam user <Mailbox> delete labels regex:<Label names matching>
```

### Delete ALL of a user's labels (DESTRUCTIVE)

Deletes every label the user made (Inbox, Sent and the other system labels stay). The messages are NOT deleted; they just lose their labels.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |

```
gam user <Mailbox> delete labels --ALL_LABELS--
```

## Messages in a mailbox

### Search messages (preview)

Shows matching messages WITHOUT touching them. Always run this before any delete. Fill in the sender, subject words or Message-ID (More search words take any Gmail search).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. after:2026/10/01 has:attachment |  |  |

```
gam user <Mailbox> show messages query <search from the From / Subject boxes>
```

### Who sends the most mail - messages per sender (CSV)

For the mailbox(es) you pick: every sender address with how many of the matching messages came from it, most first - e.g. what is filling an inbox, or which outside sender mails the district most. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Which messages (Gmail search) | Yes | Starts as: in:inbox. |
| Most messages to read per mailbox (blank = all that match) |  | Starts as: 5000. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Trash messages (DESTRUCTIVE)

Moves matching messages to Trash (recoverable \~30 days). The max limit is a seatbelt against a bad query.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. after:2026/10/01 has:attachment |  |  |
| Max messages to trash | Yes | Starts as: 25. |

```
gam user <Mailbox> trash messages query <search from the From / Subject boxes> max_to_trash <Max messages to trash> doit
```

### Restore (untrash) messages

Moves matching messages OUT of the Trash and back into the mailbox - e.g. undo an accidental cleanup. Fill in the sender, subject words or Message-ID; GAMGUI searches only the Trash (in:trash is added).

Makes a change - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. after:2026/10/01 has:attachment |  |  |
| Max messages to restore | Yes | Starts as: 100. |

```
gam user <Mailbox> untrash messages query <search from the From / Subject boxes> max_to_untrash <Max messages to restore> doit
```

### Mark messages as spam (DESTRUCTIVE)

Moves every message that matches a Gmail query into Spam.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. after:2026/10/01 has:attachment |  |  |
| Max messages to mark | Yes | Starts as: 25. |

```
gam user <Mailbox> spam messages query <search from the From / Subject boxes> max_to_spam <Max messages to mark> doit
```

### Add or remove a label on matching messages

Adds a label to, or removes one from, every message that matches a Gmail query. Tips: to mark messages READ, remove the label UNREAD; to archive them, remove the label INBOX.

Makes a change - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. after:2026/10/01 has:attachment |  |  |
| Action | Yes | Choose: Add this label; Remove this label; Add this label - by its label ID (quicker; GAM 7.48.25+); Remove this label - by its label ID (quicker; GAM 7.48.25+). |
| Label name e.g. Newsletters, UNREAD, INBOX (or its ID for the 'by its label ID' choices - 'Labels with message counts' shows the IDs) | Yes |  |
| Max messages to change | Yes | Starts as: 100. |

```
gam user <Mailbox> modify messages query <search from the From / Subject boxes> max_to_modify <Max messages to change> doit <Action> <Label name>
```

### Forward matching messages to someone

Forwards every message that matches a Gmail query to another address - e.g. send a departed user's invoices to the business office.

Makes a change - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox (forward FROM) | Yes | *Pick...* lists them. |
| Forward TO (email) | Yes |  |
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. after:2026/10/01 has:attachment |  |  |
| Max messages to forward | Yes | Starts as: 25. |

```
gam user <Mailbox> forward messages to <Forward TO> query <search from the From / Subject boxes> max_to_forward <Max messages to forward> doit
```

### Export matching messages to .eml files

Saves every message that matches a Gmail query as a .eml file in a folder on this PC - handy for an investigation or a records request.

Makes a change - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. after:2026/10/01 has:attachment |  |  |
| Folder on this PC to save into | Yes | Starts as: C:\\GAMExports. |
| Max messages to export | Yes | Starts as: 100. |

```
gam user <Mailbox> export messages query <search from the From / Subject boxes> max_to_export <Max messages to export> doit targetfolder <Folder on this PC to save into>
```

### Copy email attachments to the user's Google Drive

Finds the messages that match the search and copies their attachments into the SAME user's Google Drive: the top of their My Drive (leave both place boxes blank), a folder they can add files to (its folder ID - works for a folder in a Shared Drive too), or the top of a Shared Drive they can add files to. The messages are not changed. Run 'Search messages (preview)' first to see what matches; the max is a seatbelt. The name pattern copies only some attachments; GAM matches it from the START of the name (e.g. .\*\\.pdf$ for PDF files, invoice.\* for names that start with invoice; upper / lower case do not matter). Uploading to a Shared Drive works best with GAM 7.52.03 or newer (older GAMs stop on some upload errors).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox (the files go to this user's Drive) | Yes | *Pick...* lists them. |
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. after:2026/10/01 has:attachment |  |  |
| Max messages to read | Yes | Starts as: 50. |
| Only attachments whose names match (optional pattern, from the start) e.g. .\*\\.pdf$ |  |  |
| Folder ID to put them in (optional - blank = top of their My Drive) |  |  |
| OR a Shared Drive (optional - Pick... fills in its ID; files go to its top level) |  | *Pick...* lists them. |

```
gam user <Mailbox> show messages query <search from the From / Subject boxes> max_to_show <Max messages to read> [attachmentnamepattern <Only attachments whose names match>] uploadattachments [parentid <Folder ID to put them in>] [shareddriveparentid <OR a Shared Drive>]
```

### Import a message from a file into a mailbox

Imports a message saved as an .eml file (e.g. from 'Export matching messages') into a mailbox - useful for restoring a message. Optionally put it under a label.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox to import into | Yes | *Pick...* lists them. |
| Message file (.eml) | Yes | *Browse...* picks the file. |
| Label to add (optional) |  |  |

```
gam user <Mailbox to import into> import message emlfile <Message file> [addlabel <Label to add>]
```

### Archive messages into a Google Group

Copies messages that match a Gmail query from a mailbox into a Google Group's archive - e.g. move an old shared mailbox's history into a collaborative-inbox group.

Makes a change - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Group email | Yes | *Pick...* lists them. |
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. before:2026/01/01 |  |  |
| Max messages | Yes | Starts as: 1000. |

```
gam user <Mailbox> archive messages <Group email> query <search from the From / Subject boxes> max_to_archive <Max messages> doit
```

### Copy all mail to another user (workflow)

Copies the mail of one mailbox into another - e.g. a departing staff member's mail into the mailbox of the person taking over. GAM saves each message as a .eml file, then imports each one into the target under one label (blank = 'Mail from &lt;source name&gt;'); the source's labels become its sublabels (Inbox, Sent and Drafts too), unread and starred stay, and nothing lands in the target's inbox. The source mailbox is not changed; a suspended or archived source is switched on for the copy and set back. The .eml files hold the mail itself - they are deleted when every message was copied. A big mailbox takes a long time (one Gmail call per message), and running it again copies the messages again. Asks Yes / No first.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Copy the mail of (source mailbox) | Yes | *Pick...* lists them. |
| Into this mailbox (target) | Yes | *Pick...* lists them. |
| Which messages (Gmail search; blank = all except spam and trash) |  |  |
| Label for the copied mail (blank = Mail from &lt;source name&gt;) |  |  |
| Folder for the record and the working files | Yes | Starts as: C:\\GAMExports. |

## Send mail &amp; drafts

### Send an email as a user

Sends an email FROM a user's mailbox to one or more recipients (comma separated). Add html in the advanced box for an HTML body, or cc / bcc addresses.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Send FROM (mailbox) | Yes | *Pick...* lists them. |
| Send TO (email, or several comma separated) | Yes |  |
| Subject | Yes |  |
| Message | Yes |  |

```
gam user <Send FROM> sendemail to <Send TO> subject <Subject> message <Message>
```

### BULK: email many users (one message each)

Sends the same message TO every user in the chosen scope, FROM an address you pick - e.g. an announcement to all staff. Add html in the advanced box for an HTML body.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Send FROM (address) | Yes |  |
| Subject | Yes |  |
| Message | Yes |  |

```
gam <the target you chose> sendemail from <Send FROM> subject <Subject> message <Message>
```

### Create a draft in a user's mailbox

Puts a ready-to-send draft in a user's Drafts folder (they review and send it themselves).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| To (email) | Yes |  |
| Subject | Yes |  |
| Message | Yes |  |

```
gam user <Mailbox> draft message to <To> subject <Subject> message <Message>
```

## Mailbox settings (IMAP, POP, language)

### Turn IMAP on/off

Enables or disables IMAP access for the mailbox.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| IMAP (mail apps such as Outlook or Apple Mail) | Yes | Choose: Turn IMAP on (allow mail apps); Turn IMAP off (block mail apps). Starts as: Turn IMAP on (allow mail apps). |

```
gam user <Mailbox> imap <IMAP>
```

### Turn POP on/off

Enables or disables POP access for the mailbox.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| POP (older mail apps that download mail) | Yes | Choose: Turn POP on (allow); Turn POP off (block). Starts as: Turn POP on (allow). |

```
gam user <Mailbox> pop <POP>
```

### Export IMAP access status (whole domain) - CSV/Sheet

Prints whether IMAP is enabled for every mailbox in the domain - a security-posture check, since IMAP is a common way older/less-secure mail clients (and some attackers) keep connecting to a mailbox.

Only reads - Results to screen, Google Sheet or CSV.

```
gam all users print imap [todrive]
```

### Export POP access status (whole domain) - CSV/Sheet

Prints whether POP is enabled for every mailbox in the domain - the POP companion to the IMAP report above, for the same security review.

Only reads - Results to screen, Google Sheet or CSV.

```
gam all users print pop [todrive]
```

### Set mailbox language

Sets the Gmail display language, e.g. en, es, fr.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| Language code e.g. en, es | Yes |  |

```
gam user <Mailbox> language <Language code>
```

### Show a user's language setting - CSV/Sheet

Shows the account's language setting - handy when a user reports their account is showing the wrong language and you want to confirm what it is set to before changing it.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print language [todrive]
```

### Show a user's Gmail profile (message/thread counts) - CSV/Sheet

Shows account-level Gmail info for a mailbox - total message and thread counts and the email address - a quick way to gauge how full a mailbox is or confirm the account is active.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |

```
gam user <Mailbox> print gmailprofile [todrive]
```
