![Gmail tasks in GAMGUI](images/gmail.png)

## Forward someone's mail

Google wants the address registered before it can be used, so there are two steps.

1. [Enable forwarding](Tasks-Gmail#enable-forwarding) registers the address.
2. [Turn forwarding on](Tasks-Gmail#turn-forwarding-on-after-registering) starts the forwarding.

[Turn forwarding off](Tasks-Gmail#turn-forwarding-off) stops it.

## Let someone read another mailbox

[Add delegate](Tasks-Gmail#add-delegate) gives a person access to a mailbox without the password. They open it from
the account picture in their own Gmail. [Show delegates](Tasks-Gmail#show-delegates) lists who has access, and
[Remove delegate](Tasks-Gmail#remove-delegate) ends it.

## Set an automatic reply

1. Open [Set vacation responder](Tasks-Gmail#set-vacation-responder).
2. Enter the mailbox, the subject and the message.
3. Dates are optional, in the form `YYYY-MM-DD`.
4. Click **Run**.

[Vacation responder off](Tasks-Gmail#vacation-responder-off) turns it off. For everyone in an OU, such as a summer message, use
[BULK: set vacation / auto-reply for many users](Tasks-Gmail#bulk-set-vacation--auto-reply-for-many-users).

## Set signatures

[Set signature](Tasks-Gmail#set-signature) sets one. [BULK: set email signature for many users](Tasks-Gmail#bulk-set-email-signature-for-many-users) gives an OU, a
group or everyone the same signature.

## Find a message

[Search messages (preview)](Tasks-Gmail#search-messages-preview) searches one mailbox and changes nothing. Fill in one or more of
**From**, **Subject** and **Message-ID**. Put anything else, such as `before:2026/01/01` or
`has:attachment`, in **More search words**.

The same boxes are on the tasks that act on messages. Search first, then use the same words there.

## Get back deleted mail

[Restore (untrash) messages](Tasks-Gmail#restore-untrash-messages) takes messages out of the Trash. It works for about 30 days,
while they are still there.

## Move mail between mailboxes

- [Forward matching messages to someone](Tasks-Gmail#forward-matching-messages-to-someone) forwards the messages a search finds.
- [Export matching messages to .eml files](Tasks-Gmail#export-matching-messages-to-eml-files) saves them as files.
- [Copy all mail to another user](Tasks-Gmail#copy-all-mail-to-another-user-workflow) copies a whole mailbox, or the part you choose, into
  another person's mailbox, with its labels.
- [Copy email attachments to the user's Google Drive](Tasks-Gmail#copy-email-attachments-to-the-users-google-drive) collects attachments in a folder.

## Tidy up labels

[Rename a Gmail label](Tasks-Gmail#rename-a-gmail-label) renames one. [Rename or merge labels by pattern](Tasks-Gmail#rename-or-merge-labels-by-pattern-advanced) changes many.
[Delete label](Tasks-Gmail#delete-label) removes a label; the messages stay.

## Send a message to everyone in an OU or group

1. Open [BULK: email many users](Tasks-Gmail#bulk-email-many-users-one-message-each).
2. Choose who receives it, who it is from, the subject and the message.
3. Send it to one test account first.

Each person gets a separate message. Google limits how many messages one account can send in a day,
so for very large announcements a group is better.

## Check where mail is going

- [Check auto-forwarding for EVERYONE](Tasks-Gmail#check-auto-forwarding-for-everyone-security-sweep---csvsheet) lists every mailbox that forwards its mail.
- [Gmail filters that forward mail outside your domains](Tasks-Gmail#gmail-filters-that-forward-mail-outside-your-domains-workflow) finds filters that do the same more
  quietly.
- [Export delegates (whole domain)](Tasks-Gmail#export-delegates-whole-domain) shows who can read whose mailbox.

To remove a harmful message from every mailbox, see
[Compromised accounts and phishing](How-To-Compromised-Accounts-and-Phishing).
