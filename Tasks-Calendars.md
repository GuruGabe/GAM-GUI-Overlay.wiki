Calendar sharing, events, calendar lists, out-of-office and handing over meetings.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Calendar sharing**

- [Who can access a calendar? (sharing)](#who-can-access-a-calendar-sharing)
- [Grant calendar access](#grant-calendar-access)
- [Change calendar access level](#change-calendar-access-level)
- [Remove calendar access (DESTRUCTIVE)](#remove-calendar-access-destructive)
- [Who can access a user's calendar? (ACLs) - CSV/Sheet](#who-can-access-a-users-calendar-acls---csvsheet)
- [Export calendar sharing (CSV/Sheet)](#export-calendar-sharing-csvsheet)
- [Bulk GRANT calendar access from a CSV](#bulk-grant-calendar-access-from-a-csv)
- [Bulk REMOVE calendar access from a CSV (DESTRUCTIVE)](#bulk-remove-calendar-access-from-a-csv-destructive)

**Events**

- [List events](#list-events)
- [Calendar events - one attendee per row (CSV)](#calendar-events---one-attendee-per-row-csv)
- [Event details](#event-details)
- [Add event](#add-event)
- [Update event(s) (advanced)](#update-events-advanced)
- [Change an attendee domain on events (e.g. after a domain rename) (DESTRUCTIVE)](#change-an-attendee-domain-on-events-eg-after-a-domain-rename-destructive)
- [Delete event(s) (DESTRUCTIVE)](#delete-events-destructive)
- [Move event(s) to another calendar (advanced)](#move-events-to-another-calendar-advanced)
- [Import an event by iCalUID (advanced)](#import-an-event-by-icaluid-advanced)
- [Purge specific events permanently (DESTRUCTIVE)](#purge-specific-events-permanently-destructive)

**Leaving staff &amp; cleanup**

- [Delete a user's own future events (DESTRUCTIVE)](#delete-a-users-own-future-events-destructive)
- [Remove a person from future events (DESTRUCTIVE)](#remove-a-person-from-future-events-destructive)
- [Move a user's events to another calendar (e.g. a leaving staff member)](#move-a-users-events-to-another-calendar-eg-a-leaving-staff-member)
- [Transfer a calendar to another user](#transfer-a-calendar-to-another-user)
- [Swap an attendee on events (replace one person with another) (DESTRUCTIVE)](#swap-an-attendee-on-events-replace-one-person-with-another-destructive)
- [Remove an event from EVERYONE's calendar (phishing invite) (DESTRUCTIVE)](#remove-an-event-from-everyones-calendar-phishing-invite-destructive)
- [Wipe ALL events from a calendar (DESTRUCTIVE)](#wipe-all-events-from-a-calendar-destructive)
- [Empty a calendar's trash (DESTRUCTIVE)](#empty-a-calendars-trash-destructive)

**A user's calendar list (subscribe, show / hide)**

- [List a user's calendars (CSV/Sheet)](#list-a-users-calendars-csvsheet)
- [Calendar info (in a user's list)](#calendar-info-in-a-users-list)
- [Add a calendar to a user's list](#add-a-calendar-to-a-users-list)
- [Show / hide or recolor a calendar in a user's list](#show--hide-or-recolor-a-calendar-in-a-users-list)
- [Remove a calendar from a user's list](#remove-a-calendar-from-a-users-list)
- [Bulk show/hide calendars in a user's list from a CSV](#bulk-showhide-calendars-in-a-users-list-from-a-csv)
- [BULK: subscribe many users to a calendar](#bulk-subscribe-many-users-to-a-calendar)
- [BULK: unsubscribe many users from a calendar (DESTRUCTIVE)](#bulk-unsubscribe-many-users-from-a-calendar-destructive)
- [BULK: show / hide / recolor a calendar for many users](#bulk-show--hide--recolor-a-calendar-for-many-users)

**Secondary calendars &amp; settings**

- [Create a secondary calendar (for a user)](#create-a-secondary-calendar-for-a-user)
- [Modify a calendar's settings (advanced)](#modify-a-calendars-settings-advanced)
- [Delete a secondary calendar (DESTRUCTIVE)](#delete-a-secondary-calendar-destructive)
- [Show a user's calendar settings](#show-a-users-calendar-settings)
- [Show a user's calendar settings (timezone etc) - CSV/Sheet](#show-a-users-calendar-settings-timezone-etc---csvsheet)

**Out of office, working location &amp; focus time**

- [Show a user's out-of-office / working location / focus time](#show-a-users-out-of-office--working-location--focus-time)
- [Show out-of-office / working location / focus time](#show-out-of-office--working-location--focus-time)
- [Create an out-of-office block](#create-an-out-of-office-block)
- [Set a user's working location](#set-a-users-working-location)
- [Create focus time](#create-focus-time)
- [Remove out-of-office / working location / focus time (DESTRUCTIVE)](#remove-out-of-office--working-location--focus-time-destructive)

---

## Calendar sharing

### Who can access a calendar? (sharing)

Lists the sharing (ACL) entries. Calendar ID is usually an email.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar ID (usually an email address) | Yes | *Pick...* lists them. |

```
gam calendars <Calendar ID> show acls
```

### Grant calendar access

Shares a calendar with a person, group, or the whole domain at the chosen level.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar ID (usually an email address) | Yes | *Pick...* lists them. |
| Access level | Yes | Choose: See only free/busy (hide details); See all event details; Make changes to events; Make changes and manage sharing. |
| Share with (email, or group:addr / domain:dom / domain / default) | Yes |  |

```
gam calendars <Calendar ID> add acls <Access level> <Share with> sendnotifications false
```

### Change calendar access level

Changes an existing sharing entry to a different access level.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar ID | Yes | *Pick...* lists them. |
| New access level | Yes | Choose: See only free/busy (hide details); See all event details; Make changes to events; Make changes and manage sharing. |
| Who (email / group:addr / domain:dom) | Yes |  |

```
gam calendars <Calendar ID> update acls <New access level> <Who>
```

### Remove calendar access (DESTRUCTIVE)

Revokes a person's, group's, or domain's access to the calendar. Undo: grant it again (Grant calendar access).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar ID | Yes | *Pick...* lists them. |
| Who to remove (email / group:addr / domain:dom) | Yes |  |

```
gam calendars <Calendar ID> delete acls <Who to remove>
```

### Who can access a user's calendar? (ACLs) - CSV/Sheet

Starts from the PERSON: lists who has been granted access to a user's calendar and at what level - useful for checking who can see, for example, an administrator's or principal's calendar. Leave the calendar as 'primary' for their main calendar, or enter another calendar ID they own.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Calendar (usually 'primary') | Yes | Starts as: primary. |

```
gam user <User email> print calendaracls <Calendar> [todrive]
```

### Export calendar sharing (CSV/Sheet)

Prints all sharing (ACL) entries for a calendar.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Calendar ID | Yes | *Pick...* lists them. |

```
gam calendars <Calendar ID> print acls [todrive]
```

### Bulk GRANT calendar access from a CSV

Shares EVERY calendar listed in a CSV with one person, group, or domain at the chosen level, in one run. The CSV needs a column of calendar IDs. FIRST pick the Domain at the top that owns these calendars. Test on a one-row CSV first.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| CSV file of calendar IDs | Yes | *Browse...* picks the file. |
| Column name holding the calendar ID | Yes | Starts as: calendarId. |
| Access level | Yes | Choose: See only free/busy (hide details); See all event details; Make changes to events; Make changes and manage sharing. |
| Share with (email / group:addr / domain:dom / domain / default) | Yes |  |

```
gam calendars csvfile <CSV file of calendar IDs>:<Column name holding the calendar ID> add acls <Access level> <Share with> sendnotifications false
```

### Bulk REMOVE calendar access from a CSV (DESTRUCTIVE)

Removes ONE person's, group's, or domain's access from EVERY calendar listed in a CSV. The CSV needs a column of calendar IDs; the 'calendarId' column produced by 'List a user's calendars' works as-is. FIRST pick the Domain at the top that owns these calendars. TEST on a one-row CSV before running the whole list - removing access cannot be undone except by re-granting it. NOTE: Google will NOT let you remove your OWN access ('Cannot change your own access level') - only another owner can remove you. To just get calendars out of your own list, use 'Bulk show/hide calendars' below instead.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| CSV file of calendar IDs | Yes | *Browse...* picks the file. |
| Column name holding the calendar ID | Yes | Starts as: calendarId. |
| Who to remove (your email / group:addr / domain:dom) | Yes |  |

```
gam calendars csvfile <CSV file of calendar IDs>:<Column name holding the calendar ID> delete acls <Who to remove>
```

## Events

### List events

Prints events; use dates to narrow the window (YYYY-MM-DD).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar ID | Yes | *Pick...* lists them. |
| After date (optional) |  |  |
| Before date (optional) |  |  |

```
gam calendars <Calendar ID> print events [after <After date>] [before <Before date>] fields summary,start,end
```

### Calendar events - one attendee per row (CSV)

Lists events on the calendars you pick with ONE ROW PER ATTENDEE (event, start, organizer, then the attendee's email, name and answer) - easy to filter in Excel. Optionally only attendees in some domains (e.g. outside guests) or some addresses. Read-only.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Calendar (primary, or a calendar ID) | Yes | Starts as: primary. |
| From (now, or a date like 2026-09-01) | Yes | Starts as: now. |
| Until (blank = no end, or a date like 2027-06-01) |  |  |
| Only attendees in these domains (blank = every attendee) |  |  |
| Only these attendees, comma separated (blank = every attendee) |  |  |
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Event details

Shows everything about one event - attendees and their responses, times, Meet link, and so on. Get the event ID from 'List events'.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar owner | Yes | *Pick...* lists them. |
| Calendar (usually 'primary') | Yes | Starts as: primary. |
| Event ID | Yes |  |

```
gam user <Calendar owner> info events <Calendar> eventid <Event ID>
```

### Add event

Adds an event to a calendar. Put the time and attendees in the advanced box, e.g. start 2027-06-01T09:00:00-05:00 end 2027-06-01T10:00:00-05:00 attendee jsmith@ex.com (times need a time zone: Z for UTC or an offset like -05:00). For an all-day event: start allday 2027-06-01 end allday 2027-06-02.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar ID | Yes | *Pick...* lists them. |
| Event title (summary) | Yes |  |
| Time / attendees (advanced) |  |  |

```
gam calendars <Calendar ID> add event summary <Event title>
```

### Update event(s) (advanced)

Changes events. In the advanced box, name the event(s) then the changes, e.g. eventid &lt;id&gt; summary "New title" or query "old title" location "Room 5".

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar ID | Yes | *Pick...* lists them. |
| Event selector + changes (see example) | Yes |  |

```
gam calendars <Calendar ID> update events
```

### Change an attendee domain on events (e.g. after a domain rename) (DESTRUCTIVE)

Changes attendees' addresses from one domain to another on events - e.g. after your domain is renamed, or a partner organization changes its domain - so invitations keep reaching people. Only the primary calendars in the scope, only events from a date on (default now) that have an attendee in the old domain and that the calendar's owner organized (nobody else can change an event's guest list). Attendees get no email about it unless you choose to tell them. Needs GAM 7.51 or newer. Undo: run it again with the two domains swapped (same scope and date).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Old domain e.g. oldname.org | Yes |  |
| New domain e.g. newname.org | Yes |  |
| From (now, or a date like 2026-12-01) | Yes | Starts as: now. |
| Tell the attendees | Yes | Choose: No - change quietly; Yes - send everyone an update; Only people outside your domain. Starts as: No - change quietly. |
| Calendars of | Yes | Choose: All users; Specific domain(s); An OU and its sub-OUs; A group; One user. |
| Scope value (domain(s)/OU/group/user; blank for All) |  |  |

```
gam <the target you chose> update events primary after <From> matchfield attendeesdomainlist <Old domain> matchfield organizerself true mapattendeedomain <Old domain> <New domain> sendupdates <Tell the attendees>
```

### Delete event(s) (DESTRUCTIVE)

Deletes the events you select (they go to the calendar's trash). Say which events, e.g. query "Fire Drill" or eventid &lt;id&gt; - this task refuses to run without a selection, because GAM would otherwise delete EVERY event on the calendar. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar ID | Yes | *Pick...* lists them. |
| Which events (required) e.g. query "Fire Drill" | Yes |  |

```
gam calendars <Calendar ID> delete events
```

### Move event(s) to another calendar (advanced)

Moves events to a different calendar. In the advanced box: name the event(s) then the destination, e.g. eventid &lt;id&gt; to othercal@example.com or query "Fire Drill" to othercal@example.com. Undo: move them back the same way.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Source calendar ID | Yes | *Pick...* lists them. |
| Event selector + 'to &lt;calendar&gt;' (see example) | Yes |  |

```
gam calendars <Source calendar ID> move events
```

### Import an event by iCalUID (advanced)

Imports an event into a calendar, keyed by its iCalUID (used when migrating events). Put the event details in the Event details box, e.g. summary "Board Meeting" start 2027-01-05T09:00:00-06:00 end 2027-01-05T10:00:00-06:00 (times need a time zone: Z for UTC or an offset like -06:00)

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar owner | Yes | *Pick...* lists them. |
| Calendar (usually 'primary') | Yes | Starts as: primary. |
| iCalUID | Yes |  |
| Event details (required, see example) | Yes |  |

```
gam user <Calendar owner> import event <Calendar> icaluid <iCalUID>
```

### Purge specific events permanently (DESTRUCTIVE)

Permanently deletes the events you select, skipping the calendar's trash so they cannot be restored. You MUST say which events, e.g. query "Old Meeting" or eventid &lt;id&gt; - this task refuses to run without a selection, because GAM would otherwise purge EVERY event on the calendar.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar owner | Yes | *Pick...* lists them. |
| Calendar (usually 'primary') | Yes | Starts as: primary. |
| Which events (required) e.g. query "Old Meeting" | Yes |  |

```
gam user <Calendar owner> purge events <Calendar>
```

## Leaving staff &amp; cleanup

### Delete a user's own future events (DESTRUCTIVE)

Deletes the meetings a person ORGANIZED on their primary calendar from a date on (default: now) - e.g. for staff who have left, so their meetings stop appearing for everyone. Use Preview (dry run) first. Was Ross Scroggs' DeleteFutureEvents.py (GAM-Scripts) - GAM does it now.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email (the organizer) | Yes | *Pick...* lists them. |
| From (now, or a date like 2026-12-01) | Yes | Starts as: now. |

```
gam user <User email> delete events primary after <From> matchfield organizeremail <User email> doit
```

### Remove a person from future events (DESTRUCTIVE)

Takes one attendee off every future event on the primary calendars in the scope (from a date on, default now) - e.g. a former employee still invited to recurring meetings. Was Ross Scroggs' DeleteCalendarAttendees.py (GAM-Scripts) - GAM does it now.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Attendee to remove (email) | Yes |  |
| From (now, or a date like 2026-12-01) | Yes | Starts as: now. |
| Calendars of | Yes | Choose: All users; Specific domain(s); An OU and its sub-OUs; A group. |
| Scope value (domain(s)/OU/group; blank for All) |  |  |

```
gam <the target you chose> update events primary after <From> matchfield attendees <Attendee to remove> removeattendee <Attendee to remove>
```

### Move a user's events to another calendar (e.g. a leaving staff member)

Moves the events a user ORGANIZED from their main calendar to another calendar - e.g. a new calendar their manager or replacement owns, before the account is removed. FIRST give this user 'Make changes to events' access to the destination calendar (Grant calendar access) - Google requires it. Only regular events move (not out-of-office, focus time or working location). Attendees keep the event; it now lives on the new calendar. Undo: move them back the same way (as the destination calendar's owner).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User whose events move | Yes | *Pick...* lists them. |
| Destination calendar ID | Yes |  |
| Which events |  | Choose: Upcoming only (from today); All, past and upcoming. Starts as: Upcoming only (from today). |
| Only events they organized |  | Choose: Yes (others would fail); No - try every event. Starts as: Yes (others would fail). |
| Email the attendees about it? |  | Choose: No; Yes. Starts as: No. |

```
gam user <User whose events move> move events primary [after <Which events>] eventtypes default [matchfield organizerself <Only events they organized>] destination <Destination calendar ID> [<Email the attendees about it?>]
```

### Transfer a calendar to another user

Transfers ownership of a user's SECONDARY calendar to another user (the new owner gets full control). Primary calendars cannot be transferred.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar ID to transfer | Yes |  |
| New owner email | Yes | *Pick...* lists them. |

```
gam calendars <Calendar ID to transfer> transfer ownership <New owner email>
```

### Swap an attendee on events (replace one person with another) (DESTRUCTIVE)

Finds the events on a user's calendar that include one attendee and replaces that attendee with another - e.g. a new hire takes over a departing employee's recurring meetings. Test on one calendar first. Undo: swap them back the same way.

**Asks "Are you sure?" first** - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar owner | Yes | *Pick...* lists them. |
| Calendar (usually 'primary') | Yes | Starts as: primary. |
| Attendee to replace (old) | Yes |  |
| New attendee | Yes |  |

```
gam user <Calendar owner> update calattendees <Calendar> matchfield attendees <Attendee to replace> replace <Attendee to replace> <New attendee> doit
```

### Remove an event from EVERYONE's calendar (phishing invite) (DESTRUCTIVE)

Deletes a calendar event from the PRIMARY calendar of every user (or a narrower scope) - built for a phishing or spam calendar invite. It matches by the ORGANIZER'S email (the address that sent the invite, typed in full - only that exact address matches), so it clears every copy of that invite at once. This cannot be undone. Default scope is ALL users; narrow it to run faster.

**Asks "Are you sure?" first** - Has *Preview (dry run)*.

| Box | Required | What to enter |
|---|---|---|
| Organizer/sender email of the invite | Yes |  |
| Scope | Yes | Choose: All users; Specific domain(s); An OU and its sub-OUs; A group. |
| Scope value (domain(s)/OU/group; blank for All) |  |  |

```
gam <the target you chose> delete events primary matchfield organizeremail <Organizer/sender email of the invite> doit
```

### Wipe ALL events from a calendar (DESTRUCTIVE)

Deletes EVERY event on the calendar. The calendar itself remains. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar ID | Yes | *Pick...* lists them. |

```
gam calendars <Calendar ID> wipe events
```

### Empty a calendar's trash (DESTRUCTIVE)

Permanently removes events already in the calendar's trash.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Calendar ID | Yes | *Pick...* lists them. |

```
gam calendars <Calendar ID> empty calendartrash
```

## A user's calendar list (subscribe, show / hide)

### List a user's calendars (CSV/Sheet)

Prints the calendars in a user's calendar list.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Which calendars (optional) |  | Choose: All they can see; Only secondary calendars they own (GAM 7.46.08+); Only calendars from our organization (GAM 7.48.15+). Starts as: All they can see. |

```
gam user <User email> print calendars [<Which calendars>] [todrive]
```

### Calendar info (in a user's list)

Shows the settings of one calendar as it appears in a user's list.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Calendar ID | Yes | *Pick...* lists them. |

```
gam user <User email> info calendars <Calendar ID>
```

### Add a calendar to a user's list

Subscribes a user to another calendar (adds it to their list). Optionally set it shown/hidden right away, and give it a friendlier name in their list (handy for imported calendars with long names; only the owner can rename the calendar itself).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Calendar ID to add | Yes | *Pick...* lists them. |
| Name shown in their list (optional - e.g. Bell Schedule) |  |  |
| Show in their calendar list? |  | Choose: (blank); Yes - show it; No - leave unshown. |
| Hide from their list? |  | Choose: (blank); Yes - hide it; No - keep visible. |

```
gam user <User email> add calendars <Calendar ID to add> [selected <Show in their calendar list?>] [hidden <Hide from their list?>] [summary <Name shown in their list>]
```

### Show / hide or recolor a calendar in a user's list

Changes how a calendar appears in a user's list: show it or not, hide it or not, its color (the 24 named colors Google Calendar offers) and the name it shows under (only in THEIR list).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Calendar ID | Yes | *Pick...* lists them. |
| Name shown in their list (optional - e.g. Bell Schedule) |  |  |
| Show in their calendar list? |  | Choose: (blank); Yes - show it; No - leave unshown. |
| Hide from their list? |  | Choose: (blank); Yes - hide it; No - keep visible. |
| Color (optional) |  | Choose: (blank); Tomato; Flamingo; Tangerine; Pumpkin; Mango; Banana; Citron; Avocado; Pistachio; Basil; Eucalyptus; Sage; Peacock; and 11 more. |

```
gam user <User email> update calendars <Calendar ID> [selected <Show in their calendar list?>] [hidden <Hide from their list?>] [color <Color>] [summary <Name shown in their list>]
```

### Remove a calendar from a user's list

Unsubscribes the user from a calendar (removes it from their list). Does NOT delete the calendar. Undo: add it back (Add a calendar to a user's list).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Calendar ID | Yes | *Pick...* lists them. |

```
gam user <User email> delete calendars <Calendar ID>
```

### Bulk show/hide calendars in a user's list from a CSV

Shows or hides MANY calendars in one user's list at once by looping over a CSV of calendar IDs - the reliable way to declutter. Example: you were added as owner to hundreds of Classroom calendars and Google won't let you drop your own ownership; set Hide = Yes and Show = No to get them all out of your list (reversible any time). This changes ONLY how the calendars look in THAT user's list - it does not touch ownership or anyone else. Runs fine under the default account (it acts as the user you name). The CSV needs a column of calendar IDs; set the column name below to match your file ('calendarId' in 'List a user's calendars'). MAKE SURE the CSV does not include the user's OWN primary calendar, or it will be hidden too.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| User email (whose list) | Yes | *Pick...* lists them. |
| CSV file of calendar IDs | Yes | *Browse...* picks the file. |
| Column name holding the calendar ID | Yes | Starts as: calendarId. |
| Show in their list? |  | Choose: (blank); Yes - show it; No - leave unshown. |
| Hide from their list? |  | Choose: (blank); Yes - hide it; No - keep visible. |
| Color (optional) |  | Choose: (blank); Tomato; Flamingo; Tangerine; Pumpkin; Mango; Banana; Citron; Avocado; Pistachio; Basil; Eucalyptus; Sage; Peacock; and 11 more. |

```
gam csv <CSV file of calendar IDs> gam user <User email> update calendars ~<Column name holding the calendar ID> [selected <Show in their list?>] [hidden <Hide from their list?>] [color <Color>]
```

### BULK: subscribe many users to a calendar

Adds a shared calendar to the calendar list of every user in the chosen scope - e.g. subscribe all staff to the district events calendar. Enter the calendar's ID (usually its email address). Optionally give it a friendlier name in their lists.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Calendar ID to add (usually an email) | Yes | *Pick...* lists them. |
| Name shown in their list (optional - e.g. Bell Schedule) |  |  |
| Show in their calendar list? |  | Choose: (blank); Yes - show it; No - leave unshown. |
| Hide from their list? |  | Choose: (blank); Yes - hide it; No - keep visible. |

```
gam <the target you chose> add calendars <Calendar ID to add> [selected <Show in their calendar list?>] [hidden <Hide from their list?>] [summary <Name shown in their list>]
```

### BULK: unsubscribe many users from a calendar (DESTRUCTIVE)

Removes a calendar from the calendar list of every user in the chosen scope. Does NOT delete the calendar itself - it just unsubscribes them. Undo: BULK: subscribe many users to a calendar (same scope).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Calendar ID to remove (usually an email) | Yes | *Pick...* lists them. |

```
gam <the target you chose> delete calendars <Calendar ID to remove>
```

### BULK: show / hide / recolor a calendar for many users

Changes how a calendar appears in the lists of every user in the chosen scope - show it, hide it, or set its color. Handy after subscribing a group to a calendar, to make sure it is visible for everyone. Can also rename it in their lists.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Target users by | Yes | Choose: An OU (users directly in it); An OU and all its sub-OUs; A group's members; A user query (e.g. orgUnitPath=/Students); A CSV column of emails (file:column); A single user (email); ALL users in the domain. |
| Scope value - email / OU path / group / query / file:column (blank only for ALL) |  |  |
| Calendar ID | Yes | *Pick...* lists them. |
| Name shown in their list (optional - e.g. Bell Schedule) |  |  |
| Show in their calendar list? |  | Choose: (blank); Yes - show it; No - leave unshown. |
| Hide from their list? |  | Choose: (blank); Yes - hide it; No - keep visible. |
| Color (optional) |  | Choose: (blank); Tomato; Flamingo; Tangerine; Pumpkin; Mango; Banana; Citron; Basil; Sage; Peacock; Cobalt; Blueberry; Lavender; and 3 more. |

```
gam <the target you chose> update calendars <Calendar ID> [selected <Show in their calendar list?>] [hidden <Hide from their list?>] [color <Color>] [summary <Name shown in their list>]
```

## Secondary calendars &amp; settings

### Create a secondary calendar (for a user)

Creates a new calendar the user owns. Add description/location/timezone in the advanced box, e.g. description "Team" timezone America/Chicago.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email (owner) | Yes | *Pick...* lists them. |
| Calendar name (summary) | Yes |  |

```
gam user <User email> create calendar summary <Calendar name>
```

### Modify a calendar's settings (advanced)

Changes a calendar the user owns: summary/description/location/timezone. Put the changes in the advanced box, e.g. summary "New name" timezone America/Chicago.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email (owner) | Yes | *Pick...* lists them. |
| Calendar ID | Yes | *Pick...* lists them. |
| Settings to change (see example) |  |  |

```
gam user <User email> modify calendars <Calendar ID>
```

### Delete a secondary calendar (DESTRUCTIVE)

Permanently DELETES a calendar the user owns (not just unsubscribes). Primary calendars cannot be deleted.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email (owner) | Yes | *Pick...* lists them. |
| Calendar ID to delete | Yes |  |

```
gam user <User email> remove calendars <Calendar ID to delete>
```

### Show a user's calendar settings

Shows the user's Calendar app settings (time zone, working hours, etc.).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> show calsettings
```

### Show a user's calendar settings (timezone etc) - CSV/Sheet

Prints a user's calendar settings - time zone, date/time format, week start day, working hours, and more. Handy when someone reports their calendar is in the wrong time zone.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print calsettings [todrive]
```

## Out of office, working location &amp; focus time

### Show a user's out-of-office / working location / focus time

Shows a user's Calendar status entries. Pick which kind: out-of-office (when they are away), working location (home/office/where they are working from), or focus time (blocks marked heads-down).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Which | Yes | Choose: Out of office; Working location; Focus time. Starts as: Out of office. |

```
gam user <User email> print <Which>
```

### Show out-of-office / working location / focus time

Lists a user's out-of-office, working-location, or focus-time entries between two dates.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Which | Yes | Choose: Out of office; Working location; Focus time. |
| Start date (YYYY-MM-DD) | Yes |  |
| End date (YYYY-MM-DD) | Yes |  |

```
gam user <User email> show <Which> range <Start date> <End date>
```

### Create an out-of-office block

Adds an Out of office entry to a user's calendar for a date range and, optionally, auto-declines invitations during it.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Start date (YYYY-MM-DD) | Yes |  |
| End date (YYYY-MM-DD) | Yes |  |
| Decline invitations during it? | Yes | Choose: No; Decline new invitations; Decline all (new and existing). |
| Decline message (optional) |  |  |

```
gam user <User email> create outofoffice range <Start date> <End date> declinemode <Decline invitations during it?> [declinemessage <Decline message>] noreminders
```

### Set a user's working location

Sets where a user is working - home, an office, or a custom place - for a date range. Coworkers see it in Calendar.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Location type | Yes | Choose: Home; Office; Custom place. |
| Office or place name (not needed for Home) |  |  |
| Start date (YYYY-MM-DD) | Yes |  |
| End date (YYYY-MM-DD) | Yes |  |

```
gam user <User email> create workinglocation <Location type> [<Office or place name>] range <Start date> <End date> noreminders
```

### Create focus time

Blocks focus time on a user's calendar between two times on one day and optionally declines meetings during it. Enter the times in your local time; GAMGUI converts them to UTC for Google.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Date (YYYY-MM-DD or MM-DD-YYYY) | Yes |  |
| Start time, your local time (e.g. 9:00 AM or 09:00) | Yes |  |
| End time, your local time (e.g. 11:00 AM or 11:00) | Yes |  |
| Decline meetings during it? | Yes | Choose: No; Decline new invitations; Decline all (new and existing). |

```
gam user <User email> create focustime timerange <date and time> <date and time> declinemode <Decline meetings during it?> noreminders
```

### Remove out-of-office / working location / focus time (DESTRUCTIVE)

Removes a user's out-of-office, working-location, or focus-time entries within a date range. Undo: create them again.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Which | Yes | Choose: Out of office; Working location; Focus time. |
| Start date (YYYY-MM-DD) | Yes |  |
| End date (YYYY-MM-DD) | Yes |  |

```
gam user <User email> delete <Which> range <Start date> <End date>
```
