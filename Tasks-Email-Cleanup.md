Find a harmful message in every mailbox and remove it.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Search mailboxes (preview)](#search-mailboxes-preview)
- [Find &amp; PERMANENTLY delete a message from ONLY the mailboxes that have it](#find--permanently-delete-a-message-from-only-the-mailboxes-that-have-it)
- [Full incident-response workflow](#full-incident-response-workflow)
- [Trash from mailboxes (DESTRUCTIVE)](#trash-from-mailboxes-destructive)
- [Delete from mailboxes (DESTRUCTIVE)](#delete-from-mailboxes-destructive)
- [Delete from ONE mailbox (DESTRUCTIVE)](#delete-from-one-mailbox-destructive)

---

### Search mailboxes (preview)

Searches mailboxes for matching messages and lists from/to/subject/message-id/date. Read-only. Default scope is ALL mailboxes; narrow it with the Search scope box (a domain, an OU + its sub-OUs, or a group) to run faster. Fill in the sender, the subject words and/or the Message-ID - GAMGUI writes the Gmail search for you.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. after:2026/10/01 has:attachment |  |  |
| Search scope | Yes | Choose: All mailboxes; Specific domain(s); An OU and its sub-OUs; A group. |
| Scope value (domain(s)/OU/group; blank for All) |  |  |
| Speed: parallel threads (blank = config default) |  |  |

```
gam [config num_threads <Speed>] <the target you chose> print messages query <search from the From / Subject boxes> headers from,to,subject,message-id,date
```

### Find &amp; PERMANENTLY delete a message from ONLY the mailboxes that have it

Two-phase and fast: searches mailboxes for a message, shows how many matched, then - after you type DELETE to confirm - PERMANENTLY DELETES it (NOT recoverable, it does not go to Trash) from ONLY the mailboxes that actually had it (every other mailbox is skipped, so it is far quicker than scanning the whole domain again). Built for malicious/phishing mail. This is the lightweight targeted version of the full incident workflow: no Drive sweep, no audit reports. Tip: the exact Message-ID (its own box) is the most precise. Evidence is saved to a timestamped folder under Logs.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. after:2026/10/01 has:attachment |  |  |
| Search scope | Yes | Choose: All mailboxes; Specific domain(s); An OU and its sub-OUs; A group. |
| Scope value (domain(s)/OU/group; blank for All) |  |  |
| Speed: parallel threads (blank = config default) |  |  |
| Max per mailbox (seatbelt) | Yes | Starts as: 5000. |

### Full incident-response workflow

Runs the complete phishing cleanup in four phases: 1) searches mailboxes for messages matching From + Subject and saves the evidence CSV, 2) shows you the hit count and requires typing DELETE to continue, 3) deletes matches - by exact Message-ID when available (precise), otherwise by the From+Subject query, 4) pulls Gmail and Drive audit reports for the lookback window. Default scope is ALL mailboxes; narrow it (a domain, an OU + sub-OUs, or a group) to run faster. All evidence lands in a timestamped Incident folder under Logs. Canceling at the DELETE prompt keeps the evidence and deletes nothing.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| From address e.g. attacker@evil.com | Yes |  |
| Subject text e.g. Compensation Review &amp; Bonus (no quotes needed) | Yes |  |
| Also sweep Drive for the attachment | Yes | Choose: No - skip Drive (default); Yes - auto-detect the attachment name from the emails; Yes - use the filename I enter below. |
| Attachment filename(s) to remove from Drive (comma separated; for the 'use the filename' option) |  |  |
| Search scope | Yes | Choose: All mailboxes; Specific domain(s); An OU and its sub-OUs; A group. |
| Scope value (domain(s)/OU/group; blank for All) |  |  |
| Speed: parallel threads (blank = config default) |  |  |
| Audit lookback days | Yes | Starts as: 30. |
| Max delete per mailbox (seatbelt) | Yes | Starts as: 5000. |

### Trash from mailboxes (DESTRUCTIVE)

Moves matching messages to Trash (recoverable for \~30 days). Run the search preview first and check the hit count. Default scope is ALL mailboxes - narrow it to run faster. The max limit stops a bad query from running away.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. after:2026/10/01 has:attachment |  |  |
| Max per mailbox | Yes | Starts as: 5000. |
| Search scope | Yes | Choose: All mailboxes; Specific domain(s); An OU and its sub-OUs; A group. |
| Scope value (domain(s)/OU/group; blank for All) |  |  |
| Speed: parallel threads (blank = config default) |  |  |

```
gam [config num_threads <Speed>] <the target you chose> trash messages query <search from the From / Subject boxes> max_to_trash <Max per mailbox> doit
```

### Delete from mailboxes (DESTRUCTIVE)

Permanently deletes matching messages - no trash, no recovery. For phishing incident response. ALWAYS run the search preview first. Default scope is ALL mailboxes - narrow it to run faster. Prefer the exact Message-ID when you have one (paste it in its box) - far more precise than from+subject matching.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. after:2026/10/01 has:attachment |  |  |
| Max per mailbox | Yes | Starts as: 5000. |
| Search scope | Yes | Choose: All mailboxes; Specific domain(s); An OU and its sub-OUs; A group. |
| Scope value (domain(s)/OU/group; blank for All) |  |  |
| Speed: parallel threads (blank = config default) |  |  |

```
gam [config num_threads <Speed>] <the target you chose> delete messages query <search from the From / Subject boxes> max_to_delete <Max per mailbox> doit
```

### Delete from ONE mailbox (DESTRUCTIVE)

Permanently deletes matching messages from a single mailbox.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Mailbox | Yes | *Pick...* lists them. |
| From address e.g. attacker@evil.com |  |  |
| Subject words e.g. Compensation Review &amp; Bonus (no quotes needed) |  |  |
| Message-ID (optional - the most precise) e.g. CAB1x2y3@mail.example.com |  |  |
| More Gmail search words (optional, advanced) e.g. after:2026/10/01 has:attachment |  |  |
| Max to delete | Yes | Starts as: 100. |

```
gam user <Mailbox> delete messages query <search from the From / Subject boxes> max_to_delete <Max to delete> doit
```
