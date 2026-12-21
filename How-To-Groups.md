![Group tasks in GAMGUI](images/groups.png)

## Create a group and add people

1. [Create group](Tasks-Groups#create-group) makes it.
2. [Add member](Tasks-Groups#add-member) adds one person. [BULK: add members to a group](Tasks-Groups#bulk-add-members-to-a-group-from-a-group--ou--csv---adds-only) adds everyone in
   an OU, another group or a CSV column.
3. [Change a group's settings](Tasks-Groups#change-a-groups-settings) sets who can join, see the members, read the conversations
   and post.

## Add, or synchronize?

| | Adds missing people | Removes people who are not in the source |
|---|---|---|
| **BULK: add members** | Yes | No |
| **Sync group from OU** and **Sync group members from a CSV** | Yes | **Yes** |

[Sync group from OU](Tasks-Groups#sync-group-from-ou-destructive) is right for a group that must always match an OU. Use **Preview (dry
run)** first: it lists who would be removed.

## Members who leave by themselves

[Add a member who expires on a date](Tasks-Groups#add-a-member-who-expires-on-a-date) is made for contractors and substitutes. Enter the
date, or a time from now such as `+90d`, and Google removes the person then.

## See who is really in a group

- [List members](Tasks-Groups#list-members) shows the direct members.
- [List EVERYONE in a group, including nested groups](Tasks-Groups#list-everyone-in-a-group-including-nested-groups---csvsheet) follows groups inside groups and lists
  each person once.
- [Is a user in a group?](Tasks-Groups#is-a-user-in-a-group-check-membership) answers it for one person.

## Decide who can post

[Who can post - every group](Tasks-Groups#who-can-post---every-group---csvsheet) makes a list of all groups. To change many at once:

1. Send that report to a Google Sheet.
2. Change the *whoCanPostMessage* column.
3. Run [BULK: change who can post - from a Google Sheet](Tasks-Groups#bulk-change-who-can-post---from-a-google-sheet) with that Sheet.

[Group settings - every group](Tasks-Groups#group-settings---every-group---csvsheet) and [BULK: change group settings - from a Google Sheet](Tasks-Groups#bulk-change-group-settings---from-a-google-sheet)
do the same for the other settings.

## Members outside your organization

[Let a group have outside (external) members](Tasks-Groups#let-a-group-have-outside-external-members) allows them and says who may add them.
[Block outside (external) members in a group](Tasks-Groups#block-outside-external-members-in-a-group) turns it off.
[Group members outside your domains](Tasks-Groups#group-members-outside-your-domains---one-per-row-csvsheet) lists the ones you have now.

## Find groups nobody uses

- [Empty groups](Tasks-Groups#empty-groups---no-members-managers-or-owners-csvsheet) lists groups without members.
- [Last message sent to each group](Tasks-Groups#last-message-sent-to-each-group---find-unused-groups-csv) shows how long each one has been quiet.

## Security groups and dynamic groups

[Create a security group](Tasks-Groups#create-a-security-group) makes a group that can be used to control access.
[Create a dynamic group](Tasks-Groups#create-a-dynamic-group-members-by-query) makes one whose members come from a search, such as everyone in a
department. Dynamic groups need an edition that includes them.
