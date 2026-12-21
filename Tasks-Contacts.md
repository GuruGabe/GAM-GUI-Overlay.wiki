Shared contacts for the domain, people's own contacts and contact delegates.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Domain shared contacts**

- [List domain shared contacts](#list-domain-shared-contacts)
- [List domain contacts - People API (CSV/Sheet)](#list-domain-contacts---people-api-csvsheet)
- [Contact info](#contact-info)
- [Create shared contact (advanced)](#create-shared-contact-advanced)
- [Update shared contact (advanced)](#update-shared-contact-advanced)
- [BULK: import shared contacts from a CSV](#bulk-import-shared-contacts-from-a-csv)
- [Delete shared contact (DESTRUCTIVE)](#delete-shared-contact-destructive)

**A user's contacts**

- [List a user's personal contacts (CSV/Sheet)](#list-a-users-personal-contacts-csvsheet)
- [List a user's contact groups (CSV/Sheet)](#list-a-users-contact-groups-csvsheet)
- [Create a contact group (for a user)](#create-a-contact-group-for-a-user)
- [Delete a contact group (DESTRUCTIVE)](#delete-a-contact-group-destructive)
- [Remove duplicate personal contacts (DESTRUCTIVE)](#remove-duplicate-personal-contacts-destructive)
- [Replace a domain in a user's contacts](#replace-a-domain-in-a-users-contacts)
- [Remove old addresses from users' contacts - find, delete (workflow)](#remove-old-addresses-from-users-contacts---find-delete-workflow)

**'Other contacts' (auto-saved addresses)**

- [List a user's 'Other contacts' (CSV/Sheet)](#list-a-users-other-contacts-csvsheet)
- [Copy or move 'Other contacts' into My Contacts](#copy-or-move-other-contacts-into-my-contacts)
- [Remove a bad address from EVERYONE's 'Other contacts' (DESTRUCTIVE)](#remove-a-bad-address-from-everyones-other-contacts-destructive)
- [Remove a person from everyone's contacts (DESTRUCTIVE)](#remove-a-person-from-everyones-contacts-destructive)
- [Clean up users' contacts - departed accounts, a name or addresses - find, clean (workflow)](#clean-up-users-contacts---departed-accounts-a-name-or-addresses---find-clean-workflow)

**Contact delegates**

- [List a user's contact delegates - CSV/Sheet](#list-a-users-contact-delegates---csvsheet)
- [Add a contact delegate](#add-a-contact-delegate)
- [Remove a contact delegate (DESTRUCTIVE)](#remove-a-contact-delegate-destructive)

---

## Domain shared contacts

### List domain shared contacts

Prints the domain's shared (external) contacts.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print contacts [todrive]
```

### List domain contacts - People API (CSV/Sheet)

Prints the domain's directory contacts using the newer People API. Use this if 'List domain shared contacts' is missing newer entries.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print domaincontacts [todrive]
```

### Contact info

Shows one shared contact by its ID.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Contact ID | Yes |  |

```
gam info contacts <Contact ID>
```

### Create shared contact (advanced)

Creates a domain shared contact. Put the details in the advanced box, e.g. name "Jane Vendor" email work jane@vendor.com primary organization work "Vendor Inc" primary (double quotes around text with spaces).

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| Contact details (see example) |  |  |

```
gam create contact
```

### Update shared contact (advanced)

Changes a domain shared contact by ID. Put the changes in the advanced box, e.g. name "Jane Vendor" email work jane@vendor.com primary organization work "Vendor Inc" primary (double quotes around text with spaces).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Contact ID | Yes |  |
| Changes (see example) |  |  |

```
gam update contacts <Contact ID>
```

### BULK: import shared contacts from a CSV

Creates many domain shared contacts in ONE pass from a CSV - e.g. import a board, vendor, or partner directory so it shows up in everyone's auto-complete. The CSV needs first-name, last-name, and email columns; column names are case-sensitive. Add more fields (organization, phone) in the advanced box with tilde columns, e.g. organization \~Company.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| First-name column header | Yes | Starts as: First. |
| Last-name column header | Yes | Starts as: Last. |
| Email column header | Yes | Starts as: Email. |

```
gam csv <CSV file> gam create contact givenname ~<First-name column header> familyname ~<Last-name column header> email work ~<Email column header> primary
```

### Delete shared contact (DESTRUCTIVE)

Deletes a domain shared contact by ID. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Contact ID | Yes |  |

```
gam delete contacts <Contact ID>
```

## A user's contacts

### List a user's personal contacts (CSV/Sheet)

Prints the contacts saved in one user's own Google Contacts.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print contacts [todrive]
```

### List a user's contact groups (CSV/Sheet)

Prints the contact groups (labels) in one user's Google Contacts.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print contactgroups [todrive]
```

### Create a contact group (for a user)

Creates a new contact group (label) in a user's Google Contacts.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Group name | Yes |  |

```
gam user <User email> create contactgroup name <Group name>
```

### Delete a contact group (DESTRUCTIVE)

Deletes a contact group (label) from a user's Google Contacts. The contacts themselves are not deleted.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Contact group name or ID | Yes |  |

```
gam user <User email> delete contactgroups <Contact group name or ID>
```

### Remove duplicate personal contacts (DESTRUCTIVE)

Removes duplicate email addresses from a user's personal contacts. Add matchtype in the advanced box to count only same-type (work/home) addresses as duplicates. Undo: none in GAM - export the contacts first (List a user's personal contacts).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> dedup contacts
```

### Replace a domain in a user's contacts

Changes an old email domain to a new one in every one of a user's personal contacts - e.g. after an organization renames its domain.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Old domain e.g. oldname.org | Yes |  |
| New domain e.g. newname.org | Yes |  |

```
gam user <User email> replacedomain contacts domain <Old domain> <New domain>
```

### Remove old addresses from users' contacts - find, delete (workflow)

Finds the contacts in users' own Contacts that hold an old address - e.g. staff who left, listed from their OU - as a report you check; then deletes the contacts in that report after you type DELETE. Google Contacts' 'Undo changes' can bring them back for 30 days.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| What to do | Yes | Choose: Find them (read-only report); Delete the contacts listed in a report (DESTRUCTIVE). |
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Old addresses come from | Yes | Choose: Users in an OU (e.g. staff who left); A CSV column of addresses (file:column); These addresses (comma separated). |
| OU path / file:column / addresses (for Find) |  |  |
| Report file (for Delete - the Old-Contacts-...csv) |  | *Browse...* picks the file. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

## 'Other contacts' (auto-saved addresses)

### List a user's 'Other contacts' (CSV/Sheet)

Prints the auto-collected 'Other contacts' (people a user has emailed but never saved) for one user.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print othercontacts [todrive]
```

### Copy or move 'Other contacts' into My Contacts

Takes the auto-saved 'Other contacts' (people the user emailed) and copies them into My Contacts, or moves them (removing them from Other contacts). Optional query narrows which ones.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Action | Yes | Choose: Copy; Move. |
| Query (optional) e.g. a name or domain |  |  |

```
gam user <User email> <Action> othercontacts [query <Query>]
```

### Remove a bad address from EVERYONE's 'Other contacts' (DESTRUCTIVE)

Removes an auto-collected 'Other contact' matching an email from EVERY user (or a narrower scope) - for example, scrub a fraudulent or spoofed address so it stops auto-completing in everyone's Compose box after a phishing incident. Matches by an email pattern. Default scope is ALL users. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Email to remove e.g. fakeuser@baddomain.com | Yes |  |
| Scope | Yes | Choose: All users; Specific domain(s); An OU and its sub-OUs; A group. |
| Scope value (domain(s)/OU/group; blank for All) |  |  |

```
gam <the target you chose> delete othercontacts emailmatchpattern <Email to remove>
```

### Remove a person from everyone's contacts (DESTRUCTIVE)

Takes one person's address out of everyone's contacts - for staff or students who left: their entries in Other contacts (the addresses Gmail saves by itself) are deleted, and the address is taken out of contacts people saved themselves (a saved contact left with no address is deleted; one that also has, say, a home address keeps it). Exact address only, plus the account's aliases while it still exists. Google is searched once per user and address, so a whole domain takes a few minutes. Delete user, Suspend user and the staff hand-off can do this too. You type REMOVE to confirm. Undo: none in GAM - the run's output lists every entry it changed.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Address(es) to remove (comma separated) | Yes | *Pick...* lists them. |
| Also their aliases (read from the account while it still exists) | Yes | Choose: Yes; No. Starts as: Yes. |
| Whose contacts | Yes | Choose: Every user (ALL); An OU and all its sub-OUs; An OU (users directly in it); A group's members; A single user (email). Starts as: Every user (ALL). |
| OU path / group / user (blank for every user) |  |  |

### Clean up users' contacts - departed accounts, a name or addresses - find, clean (workflow)

Finds entries in users' contacts that point to people who are gone - addresses in your own domains that are no longer an active user, alias or group (suspended accounts count as gone) - or Other contacts with a name such as 'Unknown Unknown', or the addresses you list. Reads both the Other contacts Gmail saves by itself and the contacts users saved. The result is a report you check (delete the rows to keep); Clean then deletes those Other contacts and takes the listed addresses out of the saved contacts (a saved contact left with no address is deleted), after you type CLEAN. Reading every user's contacts takes a while in a big domain. Undo: none in GAM - the report keeps every name and address.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| What to do | Yes | Choose: Find them (read-only report); Clean the contacts listed in a report (DESTRUCTIVE). |
| Look for | Yes | Choose: Departed accounts - suspended or deleted (found automatically); A name in Other contacts (e.g. Unknown Unknown); These addresses (comma separated). |
| The name / the addresses (for those two choices) |  |  |
| Whose contacts | Yes | Choose: Every user (ALL); An OU and all its sub-OUs; An OU (users directly in it); A group's members; A single user (email). Starts as: Every user (ALL). |
| OU path / group / user (blank for every user) |  |  |
| Report file (for Clean - the Contacts-Cleanup-...csv) |  | *Browse...* picks the file. |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

## Contact delegates

### List a user's contact delegates - CSV/Sheet

Prints who can manage a user's Contacts on their behalf.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print contactdelegates [todrive]
```

### Add a contact delegate

Lets another user manage this user's Contacts (e.g. an assistant).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Delegate email | Yes | *Pick...* lists them. |

```
gam user <User email> create contactdelegate <Delegate email>
```

### Remove a contact delegate (DESTRUCTIVE)

Stops another user from managing this user's Contacts. Undo: Add a contact delegate.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Delegate email | Yes | *Pick...* lists them. |

```
gam user <User email> delete contactdelegate <Delegate email>
```
