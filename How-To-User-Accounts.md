![Managing accounts in GAMGUI](images/people.png)

## Create an account

1. Open [Create user](Tasks-Users#create-user).
2. Type the new address, first name and last name.
3. Leave **Password** blank for a strong random one. GAMGUI shows it once, in its own window with a
   **Copy** button. It is never written to the log.
4. Choose whether the person must change it at the first sign-in.
5. Click **Browse OUs...** and pick the organizational unit.
6. Click **Run**.

For a list of people, use [BULK: create users from a CSV](Tasks-Users#bulk-create-users-from-a-csv), or **Run for each CSV row...** on
this task. See [Doing it for many at once](Many-at-Once).

## Reset a password

1. Open [Reset password](Tasks-Users#reset-password) and enter the address.
2. Type a password, or leave the box blank for a random one that is shown once.
3. Choose whether it must be changed at the next sign-in. Choose *No* for accounts that cannot
   change their own password, such as young students.
4. Optionally enter an address that should receive the new password.
5. Click **Run**.

If you think someone else has the old password, use
[Respond to a compromised account](How-To-Compromised-Accounts-and-Phishing) instead. A new password
alone does not remove an attacker's app access or mail rules.

## Suspend, archive or delete?

| | Sign-in | Data | License | Use it for |
|---|---|---|---|---|
| **Suspend** | Blocked | Kept | Still used | Short absences, investigations |
| **Archive** | Blocked | Kept | Moves to a cheaper Archived User license | People who left but whose data you must keep |
| **Delete** | Gone | Deleted after 20 days | Freed | After the data has been handed over |

- [Suspend / unsuspend user](Tasks-Users#suspend--unsuspend-user) can also move the account to another OU in the same step.
- [Archive / unarchive user](Tasks-Users#archive--unarchive-user) needs Archived User licenses for your edition.
- [Delete user](Tasks-Users#delete-user-destructive) asks first. [Undelete user](Tasks-Users#undelete-user) brings an account back within 20 days.
- Google blocks new mail to a suspended account. If mail should keep reaching a replacement, keep the
  account active and locked with the hand-off below.

## When a staff member leaves

[Staff departure hand-off](Tasks-Users#staff-departure-hand-off-mailbox-calendar-drive-destructive) does the whole job in one run.

![The staff departure hand-off](images/handoff.png)

1. Enter the leaving person and the person taking over.
2. Leave each step on *Yes*, or switch off the ones you do not want: access to the mailbox, calendar
   access, forwarding new mail, an automatic reply, transferring the Drive files, removing the
   account from its groups.
3. Choose what happens to the old account:
   - **Kept ACTIVE but locked** - a new random password, signed out everywhere, app passwords
     removed. Forwarding and the automatic reply keep working, but the license is still used.
   - **Suspended** - nobody can sign in, but Google blocks new mail, so forwarding and the automatic
     reply stop.
   - **Put back the way it was.**
4. Read the commands in the preview, click **Run** and type `HANDOFF`.
5. Read the summary. Every step says *OK* or *FAILED*.

Drive files keep moving in the background; Google emails the new owner when it is done. Check that
before you delete the account.

To move their meetings as well, see [Calendars](How-To-Calendars#hand-over-someones-meetings).

## Move people to another OU

- One person: [Move user to OU](Tasks-Users#move-user-to-ou).
- Many: [BULK: move users to an OU](Tasks-Users#bulk-move-users-to-an-ou-by-ou--group--query--csv), by OU, group, search or CSV column.

The OU decides which settings and apps apply, so check the path before you run it.

## Change names, addresses and details

- [Rename user (display name)](Tasks-Users#rename-user-display-name) changes the first and last name.
- [Change primary email](Tasks-Users#change-primary-email) changes the address. Google keeps the old one as an alias.
- [Update job info](Tasks-Users#update-job-info-title--department) sets the title and department.
- [Update user - any attribute](Tasks-Users#update-user---any-attribute-advanced) accepts any GAM user option.
- [Create alias](Tasks-Aliases#create-alias) adds an extra address, and [Move an alias to another user or group](Tasks-Aliases#move-an-alias-to-another-user-or-group)
  moves one.

## Look someone up

- [User info](Tasks-Users#user-info) shows the OU, aliases, groups, licenses and status.
- [What is this address?](Tasks-Aliases#what-is-this-address) tells you whether an address is a user, a group or an alias.
- [What groups is a user in?](Tasks-Groups#what-groups-is-a-user-in-their-memberships---csvsheet) lists memberships.

## Set profile photos

[Set a user's profile photo from a file](Tasks-Users#set-a-users-profile-photo-from-a-file) takes one picture. For a whole OU use
[BULK: set profile photos from a folder](Tasks-Users#bulk-set-profile-photos-from-a-folder), with each picture named after the address, such as
`jsmith@example.com.jpg`.

## Find accounts to clean up

- [Deprovision candidates](Tasks-Users#deprovision-candidates-accounts-suspended-or-archived-for-a-while---csvsheet) lists accounts that have been suspended or archived for longer
  than the time you choose, with the date.
- [Dormant / never-signed-in users report](Tasks-Users#dormant--never-signed-in-users-report---csvsheet) finds accounts nobody uses.

## Personal accounts on your domain

Someone may already have a personal Google account with an address in your domain.
[Can this address be invited?](Tasks-Users#can-this-address-be-invited-unmanaged-account-check) checks, and
[Invite an unmanaged account to join the organization](Tasks-Users#invite-an-unmanaged-account-to-join-the-organization) invites it in.
