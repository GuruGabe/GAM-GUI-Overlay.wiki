## Someone got into an account

[Respond to a compromised account](Tasks-Compromised-Account#respond-to-a-compromised-account-guided) does the urgent steps in the right order.

1. Type the address in **Compromised account**.
2. Choose what to do with the account. To look without changing anything, choose the option that only
   collects the evidence.
3. If you know which message started it, fill in its **From** address or **Subject**.
4. Click **Run** and confirm.

What it does:

1. **Contains it.** Blocks sign-in with a password nobody knows, and signs the account out everywhere.
2. **Collects evidence.** Filters, forwarding, delegates, app access, sent mail, sign-ins with their
   countries, and more go to a folder in *Logs*. Then it shows the findings.
3. **Removes the attacker's ways back in.** App passwords, backup codes and app access; IMAP, POP and
   2-Step Verification if you choose so.
4. **Shows a checklist** of what GAM cannot do, such as scanning the computer.

When the person is ready, set a new password with [Reset password](Tasks-Users#reset-password) and have them turn on
2-Step Verification again. Remove any harmful filter or forwarding address the findings show.

## Several accounts at once

[Lock out several compromised accounts at once](Tasks-Compromised-Account#lock-out-several-compromised-accounts-at-once-destructive) takes a group, an OU or a CSV
of addresses. Type `LOCK` to confirm.

## Find out how far it went

- [Trace an IP address](Tasks-Compromised-Account#trace-an-ip-address---every-account-it-touched-in-every-log-csv) shows every account an address touched.
- [Who clicked a phishing link](Tasks-Compromised-Account#who-clicked-a-phishing-link-gmail-log---csv) lists the people who opened it.
- [Sign-ins from outside your countries](Tasks-Compromised-Account#sign-ins-from-outside-your-countries---whole-domain-csv) finds other suspicious sign-ins.
- [Google Takeout exports](Tasks-Compromised-Account#google-takeout-exports---whole-domain-csvsheet) shows whether data was downloaded.

## Remove a phishing message from every mailbox

![The email cleanup tasks](images/phishing.png)

Work from the lightest tool to the heaviest.

1. **Look.** [Search mailboxes (preview)](Tasks-Email-Cleanup#search-mailboxes-preview) shows which mailboxes have it. Nothing is
   changed.
2. **Delete.** [Find &amp; PERMANENTLY delete a message](Tasks-Email-Cleanup#find--permanently-delete-a-message-from-only-the-mailboxes-that-have-it) searches, shows the number, and
   after you type `DELETE` removes it from only the mailboxes that have it.
3. **For a real incident,** [Full incident-response workflow](Tasks-Email-Cleanup#full-incident-response-workflow) also finds
   conversations and Drive copies, collects who opened it, and saves a report.

The most precise search is the **Message-ID**. In Gmail, open the message, choose **Show original**
and copy the Message ID line. If you search by subject, use enough words that no ordinary message
matches.

**Max per mailbox** is a safety limit. If GAM finds more messages than that in a mailbox, it does
nothing there.

> [!CAUTION]
> Messages removed with a *delete* task are gone for good; they do not go to the Trash. If you are not
> sure, use [Trash from mailboxes](Tasks-Email-Cleanup#trash-from-mailboxes-destructive) first. If the message matters for an
> investigation, keep a copy with [Export matching messages to .eml files](Tasks-Gmail#export-matching-messages-to-eml-files) before you
> delete it.

## Remove a harmful file or invitation

- [PERMANENTLY delete a file from EVERYONE's Drive](Tasks-Drive#permanently-delete-a-file-from-everyones-drive-by-name-or-id) removes a file your users own.
- [Remove access to an OUTSIDE file](Tasks-Drive#remove-access-to-an-outside-file-not-owned-by-us---by-name-or-id) takes your users off a file somebody else owns.
- [Remove an event from EVERYONE's calendar](Tasks-Calendars#remove-an-event-from-everyones-calendar-phishing-invite-destructive) removes a calendar invitation.

## Check a mailbox

[Mailbox takeover audit (one user)](Tasks-Security#mailbox-takeover-audit-one-user) looks at the four places attackers hide: filters,
forwarding, send-as addresses and delegates. It only reads.
