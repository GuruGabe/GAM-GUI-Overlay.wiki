Courses, teachers, students, guardians, class content and closing the school year.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Courses**

- [List courses (by teacher)](#list-courses-by-teacher)
- [Course info](#course-info)
- [Create a course](#create-a-course)
- [Bulk create courses from a CSV](#bulk-create-courses-from-a-csv)
- [Update course details (advanced)](#update-course-details-advanced)
- [Change course owner](#change-course-owner)
- [Add course alias](#add-course-alias)
- [Remove course alias](#remove-course-alias)
- [Delete course (DESTRUCTIVE)](#delete-course-destructive)

**End of year**

- [Archive course](#archive-course)
- [Archive ALL active Classrooms (end of year) (DESTRUCTIVE)](#archive-all-active-classrooms-end-of-year-destructive)
- [Reactivate (restore) an archived course](#reactivate-restore-an-archived-course)

**Teachers &amp; students**

- [List course participants](#list-course-participants)
- [Add teacher to course](#add-teacher-to-course)
- [Remove teacher from course](#remove-teacher-from-course)
- [Add student to course](#add-student-to-course)
- [Remove student from course](#remove-student-from-course)
- [Count courses per student or teacher (CSV/Sheet)](#count-courses-per-student-or-teacher-csvsheet)
- [Show a user's Classroom profile (CSV/Sheet)](#show-a-users-classroom-profile-csvsheet)

**Add or sync from a group / OU / CSV**

- [Add students from a group (adds only - no removals)](#add-students-from-a-group-adds-only---no-removals)
- [Add students from an OU (adds only - no removals)](#add-students-from-an-ou-adds-only---no-removals)
- [Bulk add students from a CSV (adds only)](#bulk-add-students-from-a-csv-adds-only)
- [Sync students from a group (DESTRUCTIVE)](#sync-students-from-a-group-destructive)
- [Sync students from an OU (DESTRUCTIVE)](#sync-students-from-an-ou-destructive)
- [Add teachers from a group (adds only - no removals)](#add-teachers-from-a-group-adds-only---no-removals)
- [Add teachers from an OU (adds only - no removals)](#add-teachers-from-an-ou-adds-only---no-removals)
- [Bulk add teachers from a CSV (adds only)](#bulk-add-teachers-from-a-csv-adds-only)
- [Sync teachers from a group (DESTRUCTIVE)](#sync-teachers-from-a-group-destructive)
- [Sync teachers from an OU (DESTRUCTIVE)](#sync-teachers-from-an-ou-destructive)

**Course invitations**

- [Invite a user to a course (invitation)](#invite-a-user-to-a-course-invitation)
- [Accept a course invitation for a user](#accept-a-course-invitation-for-a-user)
- [Cancel a user's course invitation](#cancel-a-users-course-invitation)
- [List pending Classroom invitations (CSV/Sheet)](#list-pending-classroom-invitations-csvsheet)

**Guardians**

- [List guardians](#list-guardians)
- [Invite guardian](#invite-guardian)
- [Bulk invite guardians from a CSV](#bulk-invite-guardians-from-a-csv)
- [Cancel a pending guardian invitation](#cancel-a-pending-guardian-invitation)
- [Remove a guardian link (DESTRUCTIVE)](#remove-a-guardian-link-destructive)
- [Sync a student's guardians - exact match (DESTRUCTIVE)](#sync-a-students-guardians---exact-match-destructive)
- [Remove a student's guardians (DESTRUCTIVE)](#remove-a-students-guardians-destructive)

**Class content (work, topics, announcements)**

- [List coursework/assignments (CSV/Sheet)](#list-courseworkassignments-csvsheet)
- [List student work submissions (CSV/Sheet)](#list-student-work-submissions-csvsheet)
- [List course materials (CSV/Sheet)](#list-course-materials-csvsheet)
- [List topics (CSV/Sheet)](#list-topics-csvsheet)
- [Create a course topic](#create-a-course-topic)
- [Delete a course topic (DESTRUCTIVE)](#delete-a-course-topic-destructive)
- [List announcements (CSV/Sheet)](#list-announcements-csvsheet)
- [Post an announcement to a class](#post-an-announcement-to-a-class)
- [Edit or publish an announcement](#edit-or-publish-an-announcement)
- [Delete an announcement (DESTRUCTIVE)](#delete-an-announcement-destructive)

**Student groups**

- [List student groups (CSV/Sheet)](#list-student-groups-csvsheet)
- [List student-group members in a course - CSV/Sheet](#list-student-group-members-in-a-course---csvsheet)
- [Create a student group](#create-a-student-group)
- [Rename a student group](#rename-a-student-group)
- [Add members to a student group](#add-members-to-a-student-group)
- [Remove a member from a student group](#remove-a-member-from-a-student-group)
- [Sync a student group's members (exact match) (DESTRUCTIVE)](#sync-a-student-groups-members-exact-match-destructive)
- [Delete a student group (DESTRUCTIVE)](#delete-a-student-group-destructive)
- [Delete all student groups in a course (DESTRUCTIVE)](#delete-all-student-groups-in-a-course-destructive)

---

## Courses

### List courses (by teacher)

Prints courses; give a teacher email to see just theirs.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Teacher email (optional) |  |  |

```
gam print courses [teacher <Teacher email>] [todrive]
```

### Course info

Shows one course's details (owner, state, section, enrollment codes).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID (find it with List courses) | Yes | *Pick...* lists them. |

```
gam info course <Course ID>
```

### Create a course

Creates a new Google Classroom. The owner (primary teacher) defaults to the account GAM runs as unless you set one.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course name | Yes |  |
| Section (optional) |  |  |
| Room (optional) |  |  |
| Subject (optional) |  |  |
| Grade level(s) (optional) e.g. 9th Grade or 9-12 |  |  |
| Owner/teacher email (optional) |  | *Pick...* lists them. |

```
gam create course name <Course name> [section <Section>] [room <Room>] [subject <Subject>] [levels <Grade level(s)>] [owner <Owner/teacher email>]
```

### Bulk create courses from a CSV

Creates many Google Classrooms in ONE pass from a CSV - the start-of-year way to stand up a whole campus of courses. The CSV needs a course-name column and a teacher/owner-email column; column names are case-sensitive.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Course-name column header | Yes | Starts as: Name. |
| Owner-email column header | Yes | Starts as: Owner. |

```
gam csv <CSV file> gam create course name ~<Course-name column header> owner ~<Owner-email column header>
```

### Update course details (advanced)

Changes a course's name/section/room/description/subject/grade levels. Put the changes in the advanced box, e.g. name "Algebra I" section "1st Period" room "B12" levels "9th Grade".

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID (find it with List courses) | Yes | *Pick...* lists them. |
| Changes (see example) |  |  |

```
gam update course <Course ID>
```

### Change course owner

New owner must already be a teacher in the course (use Add teacher first). Old owner remains a teacher.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID (find it with List courses) | Yes | *Pick...* lists them. |
| New owner email | Yes | *Pick...* lists them. |

```
gam update course <Course ID> owner <New owner email>
```

### Add course alias

Adds an alias (friendly ID) to a course, e.g. d:MATH101.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Alias e.g. d:MATH101 | Yes |  |

```
gam courses <Course ID> add alias <Alias>
```

### Remove course alias

Removes an alias (friendly ID) from a course - the counterpart to 'Add course alias'. Enter the same alias form, e.g. d:MATH101. Undo: add it again (Add course alias).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Alias e.g. d:MATH101 | Yes |  |

```
gam course <Course ID> delete alias <Alias>
```

### Delete course (DESTRUCTIVE)

Deletes an archived course. Undo: none in GAM - archive it instead if it only needs to be hidden.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID (find it with List courses) | Yes | *Pick...* lists them. |

```
gam delete course <Course ID>
```

## End of year

### Archive course

Archives a course (required before deleting).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID (find it with List courses) | Yes | *Pick...* lists them. |

```
gam update course <Course ID> status archived
```

### Archive ALL active Classrooms (end of year) (DESTRUCTIVE)

End-of-year cleanup: finds EVERY active Google Classroom, shows you the count and a sample, asks you to type ARCHIVE, then archives them all. Archived classes are hidden but NOT deleted (teachers and students can still open them). Run AFTER the school year ends and BEFORE new classes are created, so you do not archive next year's courses. The full list is saved to the Logs folder as a record.

Guided task (several steps) - **Asks "Are you sure?" first**.

### Reactivate (restore) an archived course

Sets an archived course back to ACTIVE so teachers and students can use it again - the counterpart to 'Archive course'. Useful if a course was archived by mistake.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID (find it with List courses) | Yes | *Pick...* lists them. |

```
gam update course <Course ID> status active
```

## Teachers &amp; students

### List course participants

Prints students and teachers across courses.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print course-participants [todrive]
```

### Add teacher to course

Adds a co-teacher to a course by course ID.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID (find it with List courses) | Yes | *Pick...* lists them. |
| Teacher email | Yes | *Pick...* lists them. |

```
gam course <Course ID> add teachers <Teacher email>
```

### Remove teacher from course

Removes a co-teacher from a course. Undo: add them back (Add teacher to course).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Teacher email | Yes | *Pick...* lists them. |

```
gam course <Course ID> remove teachers <Teacher email>
```

### Add student to course

Adds a student to a course by course ID.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID (find it with List courses) | Yes | *Pick...* lists them. |
| Student email | Yes | *Pick...* lists them. |

```
gam course <Course ID> add students <Student email>
```

### Remove student from course

Removes a student from a course. Undo: add them back (Add student to course).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Student email | Yes | *Pick...* lists them. |

```
gam course <Course ID> remove students <Student email>
```

### Count courses per student or teacher (CSV/Sheet)

Prints how many courses each student (or each teacher) is enrolled in - useful for spotting students in no classes, teachers with an unusual load, or checking enrollment during rollover.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Count for | Yes | Choose: Each student; Each teacher. Starts as: Each student. |

```
gam print course-counts <Count for> [todrive]
```

### Show a user's Classroom profile (CSV/Sheet)

Prints a user's Google Classroom profile - their Classroom user ID, name, and whether they can be a teacher or student - useful when Classroom will not let you add someone to a course and you need to check their profile.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print classroomprofile [todrive]
```

## Add or sync from a group / OU / CSV

### Add students from a group (adds only - no removals)

Adds every member of a Google Group to the course as students. Unlike 'Sync students from a group', this only ADDS - it never removes anyone already in the course. Good for topping up a roster.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Group email | Yes | *Pick...* lists them. |

```
gam courses <Course ID> add students group <Group email>
```

### Add students from an OU (adds only - no removals)

Adds every user in an OU to the course as students. Only ADDS - never removes anyone already enrolled. (For an exact match that also removes, use 'Sync students from an OU'.)

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| OU path e.g. /Students/Grade9 | Yes | *Pick...* lists them. |

```
gam courses <Course ID> add students ou <OU path>
```

### Bulk add students from a CSV (adds only)

Adds students to the course from a CSV column of email addresses in ONE pass - only ADDS, never removes. Enter the CSV and the column header that holds the student emails.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| CSV file | Yes | *Browse...* picks the file. |
| Email column header | Yes | Starts as: email. |

```
gam courses <Course ID> add students csvfile <CSV file>:<Email column header>
```

### Sync students from a group (DESTRUCTIVE)

Makes the course's students EXACTLY match a Google Group's members: missing students are added and anyone else is REMOVED. Undo: none in GAM - list the students first (List course participants).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Group email | Yes | *Pick...* lists them. |

```
gam course <Course ID> sync students group <Group email>
```

### Sync students from an OU (DESTRUCTIVE)

Makes the course's students EXACTLY match the users in an OU: missing students are added and anyone else is REMOVED. Undo: none in GAM - list the students first (List course participants).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| OU path e.g. /Students/Grade9 | Yes | *Pick...* lists them. |

```
gam course <Course ID> sync students ou <OU path>
```

### Add teachers from a group (adds only - no removals)

Adds every member of a Google Group to the course as co-teachers. Only ADDS - never removes existing teachers.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Group email | Yes | *Pick...* lists them. |

```
gam courses <Course ID> add teachers group <Group email>
```

### Add teachers from an OU (adds only - no removals)

Adds every user in an OU to the course as co-teachers. Only ADDS - never removes existing teachers.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| OU path e.g. /Staff/FSHS | Yes | *Pick...* lists them. |

```
gam courses <Course ID> add teachers ou <OU path>
```

### Bulk add teachers from a CSV (adds only)

Adds co-teachers to the course from a CSV column of email addresses in ONE pass - only ADDS, never removes.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| CSV file | Yes | *Browse...* picks the file. |
| Email column header | Yes | Starts as: email. |

```
gam courses <Course ID> add teachers csvfile <CSV file>:<Email column header>
```

### Sync teachers from a group (DESTRUCTIVE)

Makes the course's teachers EXACTLY match a Google Group's members: missing teachers are added and anyone else is REMOVED. Undo: none in GAM - list the teachers first (List course participants).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Group email | Yes | *Pick...* lists them. |

```
gam course <Course ID> sync teachers group <Group email>
```

### Sync teachers from an OU (DESTRUCTIVE)

Makes the course's teachers EXACTLY match the users in an OU: missing teachers are added and anyone else is REMOVED. Undo: none in GAM - list the teachers first (List course participants).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| OU path e.g. /Staff/FSHS | Yes | *Pick...* lists them. |

```
gam course <Course ID> sync teachers ou <OU path>
```

## Course invitations

### Invite a user to a course (invitation)

Sends a Classroom INVITATION the user must accept, instead of adding them directly - use this when a direct add is not allowed (for example inviting someone as a co-teacher who must confirm). Pick the role.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email to invite | Yes | *Pick...* lists them. |
| Course ID | Yes | *Pick...* lists them. |
| Role | Yes | Choose: Student; Teacher; Owner (becomes the class owner). Starts as: Student. |

```
gam user <User email to invite> create classroominvitation courses <Course ID> role <Role>
```

### Accept a course invitation for a user

Accepts a pending Classroom invitation on a user's behalf - handy when a user cannot or will not click the emailed invite themselves.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Course ID | Yes | *Pick...* lists them. |

```
gam user <User email> accept classroominvitation courses <Course ID>
```

### Cancel a user's course invitation

Withdraws a pending Classroom invitation for a user (before they accept it) - for example if you invited the wrong person or to the wrong role. Undo: invite them again.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Course ID | Yes | *Pick...* lists them. |

```
gam user <User email> delete classroominvitation courses <Course ID>
```

### List pending Classroom invitations (CSV/Sheet)

Prints outstanding Classroom invitations that have not been accepted yet - students or teachers who were invited to a class but have not joined. Narrow in the advanced box, e.g. course &lt;id&gt; or teacher &lt;email&gt; or student &lt;email&gt;.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print classroominvitations [todrive]
```

## Guardians

### List guardians

Prints guardian links and/or pending invitations. 'Show student emails' adds each student's email address next to the student ID - the list to send to a campus or import elsewhere.

Only reads - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Show | Yes | Choose: Accepted guardians and pending invitations; Accepted guardians only; Pending invitations only. |
| Student email addresses | Yes | Choose: Show student emails (slower - looks each student up); Student IDs only. |

```
gam print guardians <Show> [<Student email addresses>] [todrive]
```

### Invite guardian

Invites a parent/guardian email to follow a student's Classroom summaries. The guardian must accept the emailed invitation.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Guardian email | Yes |  |
| Student email | Yes |  |

```
gam create guardian <Guardian email> <Student email>
```

### Bulk invite guardians from a CSV

Invites many parent/guardian links in ONE pass from a CSV - the fast way to onboard guardians at the start of the year. The CSV needs a guardian-email column and a student-email column; each guardian must still accept the emailed invitation. Column names are case-sensitive.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| CSV file | Yes | *Browse...* picks the file. |
| Guardian-email column header | Yes | Starts as: Guardian. |
| Student-email column header | Yes | Starts as: Student. |

```
gam csv <CSV file> gam create guardian ~<Guardian-email column header> ~<Student-email column header>
```

### Cancel a pending guardian invitation

Cancels a guardian invitation that has not been accepted yet. Get the invitation ID from List guardians. Undo: invite them again.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Student email | Yes | *Pick...* lists them. |
| Guardian invitation ID | Yes |  |

```
gam user <Student email> cancel guardianinvitations <Guardian invitation ID>
```

### Remove a guardian link (DESTRUCTIVE)

Removes an ACCEPTED guardian from a student (stops the summaries). Use Cancel guardian invitation instead for a still-pending invite. Undo: invite the guardian again (they must accept again).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Student email | Yes | *Pick...* lists them. |
| Guardian email | Yes |  |

```
gam user <Student email> delete guardians <Guardian email>
```

### Sync a student's guardians - exact match (DESTRUCTIVE)

Makes a student's guardians EXACTLY match the list you give (comma separated): missing guardians are invited and anyone else is removed. Undo: invite the removed guardians again (they must accept again).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Student email | Yes | *Pick...* lists them. |
| Guardian email(s), comma separated | Yes |  |

```
gam user <Student email> sync guardians <Guardian email(s)>
```

### Remove a student's guardians (DESTRUCTIVE)

Removes a student's guardians and/or pending guardian invitations. Undo: invite the guardians again (they must accept again).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Student email | Yes | *Pick...* lists them. |
| Remove | Yes | Choose: Accepted guardians; Pending invitations; Both. |

```
gam user <Student email> clear guardians <Remove>
```

## Class content (work, topics, announcements)

### List coursework/assignments (CSV/Sheet)

Prints the coursework (assignments/questions) across courses.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print course-work [todrive]
```

### List student work submissions (CSV/Sheet)

Prints student coursework submissions across courses (who turned in what, state, and grade). Narrow it in the advanced box, e.g. course &lt;id&gt; to a single class, since a whole-domain pull can be large.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print course-submissions [todrive]
```

### List course materials (CSV/Sheet)

Prints the materials (attachments, links, files) posted to courses. Narrow it in the advanced box, e.g. course &lt;id&gt;.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print course-materials [todrive]
```

### List topics (CSV/Sheet)

Prints the topics (unit headings) across courses.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print course-topics [todrive]
```

### Create a course topic

Adds a topic (a unit/section heading that assignments can be filed under) to a course.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Topic name e.g. Unit 1 | Yes |  |

```
gam course <Course ID> create topic <Topic name>
```

### Delete a course topic (DESTRUCTIVE)

Removes a topic from a course by its topic ID (find it with 'List topics'). Assignments filed under it are not deleted, just un-filed.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Topic ID (from List topics) | Yes |  |

```
gam course <Course ID> delete topic <Topic ID>
```

### List announcements (CSV/Sheet)

Prints the stream announcements across courses.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print course-announcements [todrive]
```

### Post an announcement to a class

Posts an announcement to a course's stream. Enter the message text. Add 'state draft' in the advanced box to save it as a draft instead of posting immediately, or 'scheduledtime &lt;time&gt;' to schedule it.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Announcement text | Yes |  |

```
gam course <Course ID> create announcement text <Announcement text>
```

### Edit or publish an announcement

Changes an existing announcement by its ID (find it with 'List announcements'). Enter new text to edit it, and/or add 'state published' in the advanced box to publish a draft.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Announcement ID (from List announcements) | Yes |  |
| New text (optional) |  |  |

```
gam course <Course ID> update announcement <Announcement ID> [text <New text>]
```

### Delete an announcement (DESTRUCTIVE)

Removes an announcement from a course's stream by its ID (find it with 'List announcements') - use this to pull down a post made in error. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Announcement ID (from List announcements) | Yes |  |

```
gam course <Course ID> remove announcement <Announcement ID>
```

## Student groups

### List student groups (CSV/Sheet)

Prints Classroom student groups across courses.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print course-studentgroups [todrive]
```

### List student-group members in a course - CSV/Sheet

Prints the members of every student group in a course.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Course ID or alias | Yes | *Pick...* lists them. |

```
gam print course-studentgroup-members course <Course ID or alias> [todrive]
```

### Create a student group

Creates a named student group inside a course (for organizing group work). Add members afterward with 'Add members to a student group'.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Group title e.g. Group A | Yes |  |

```
gam create course-studentgroups course <Course ID> title <Group title>
```

### Rename a student group

Changes the title of a course student group. Get the student-group ID from 'List student groups'.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Student-group ID (from List student groups) | Yes |  |
| New title | Yes |  |

```
gam update course-studentgroups <Course ID> <Student-group ID> title <New title>
```

### Add members to a student group

Adds a student (or a whole Google Group's members) to a course student group. Get the student-group ID from 'List student groups'. For one student enter their email; for a whole group enter group &lt;email&gt; and for an OU enter ou &lt;path&gt;.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Student-group ID (from List student groups) | Yes |  |
| Member - a student email, or group &lt;email&gt; or ou &lt;path&gt; | Yes |  |

```
gam create course-studentgroup-members <Course ID> <Student-group ID>
```

### Remove a member from a student group

Removes a student (or a whole Google Group's members) from a course student group. The student stays in the course; only their spot in the group is removed. For one student enter their email; for a whole group enter group &lt;email&gt; and for an OU enter ou &lt;path&gt;. Undo: add them back (Add members to a student group).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Student-group ID (from List student groups) | Yes |  |
| Member - a student email, or group &lt;email&gt; or ou &lt;path&gt; | Yes |  |

```
gam delete course-studentgroup-members <Course ID> <Student-group ID>
```

### Sync a student group's members (exact match) (DESTRUCTIVE)

Makes a student group's members EXACTLY match a source: missing members are added and anyone else is REMOVED. Enter the source as group &lt;email&gt; or ou &lt;path&gt; (or a single email). Undo: none in GAM - list the members first (List student-group members in a course).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Student-group ID (from List student groups) | Yes |  |
| Source - group &lt;email&gt; or ou &lt;path&gt; | Yes |  |

```
gam sync course-studentgroup-members <Course ID> <Student-group ID>
```

### Delete a student group (DESTRUCTIVE)

Deletes a course student group by its ID (find it with 'List student groups'). The students themselves stay in the course; only the grouping is removed. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID | Yes | *Pick...* lists them. |
| Student-group ID (from List student groups) | Yes |  |

```
gam delete course-studentgroups <Course ID> <Student-group ID>
```

### Delete all student groups in a course (DESTRUCTIVE)

Removes every student group from a course (students stay enrolled). Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Course ID or alias | Yes | *Pick...* lists them. |

```
gam clear course-studentgroups course <Course ID or alias>
```
