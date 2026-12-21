Chat spaces, their members and messages.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Spaces**

- [List all Chat spaces (admin) - CSV/Sheet](#list-all-chat-spaces-admin---csvsheet)
- [List the Chat spaces a user is in - CSV/Sheet](#list-the-chat-spaces-a-user-is-in---csvsheet)
- [Chat space info (admin)](#chat-space-info-admin)
- [Create a Chat space](#create-a-chat-space)
- [Rename or describe a Chat space](#rename-or-describe-a-chat-space)
- [Delete a Chat space (admin) (DESTRUCTIVE)](#delete-a-chat-space-admin-destructive)

**Space members**

- [List members of a Chat space (admin) - CSV/Sheet](#list-members-of-a-chat-space-admin---csvsheet)
- [Add a member to a Chat space (admin)](#add-a-member-to-a-chat-space-admin)
- [Change a member's role in a Chat space (admin)](#change-a-members-role-in-a-chat-space-admin)
- [Remove a member from a Chat space (admin) (DESTRUCTIVE)](#remove-a-member-from-a-chat-space-admin-destructive)

**Messages**

- [List messages in a Chat space - CSV/Sheet](#list-messages-in-a-chat-space---csvsheet)
- [Search a user's Chat messages - CSV/Sheet](#search-a-users-chat-messages---csvsheet)
- [Chat message details](#chat-message-details)
- [Post a message in a Chat space (as a user)](#post-a-message-in-a-chat-space-as-a-user)
- [Post a message as the GAM Chat bot](#post-a-message-as-the-gam-chat-bot)
- [Edit a Chat message](#edit-a-chat-message)
- [Delete a Chat message (DESTRUCTIVE)](#delete-a-chat-message-destructive)

**Status &amp; custom emoji**

- [Show a user's Chat status - CSV/Sheet](#show-a-users-chat-status---csvsheet)
- [Set a user's Chat status](#set-a-users-chat-status)
- [List custom Chat emoji - CSV/Sheet](#list-custom-chat-emoji---csvsheet)
- [Add a custom Chat emoji](#add-a-custom-chat-emoji)
- [Delete a custom Chat emoji (DESTRUCTIVE)](#delete-a-custom-chat-emoji-destructive)

---

## Spaces

### List all Chat spaces (admin) - CSV/Sheet

Prints every Chat space (type SPACE) in the organization, using an admin's Chat admin access. Requires GAM's Chat bot (gam setup chat). Optional query narrows it - see Google's spaces.search reference.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Admin email | Yes | *Pick...* lists them. |
| Query (optional) |  |  |

```
gam user <Admin email> print chatspaces asadmin [query <Query>] [todrive]
```

### List the Chat spaces a user is in - CSV/Sheet

Prints the spaces, group chats, and direct messages a user belongs to.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print chatspaces [todrive]
```

### Chat space info (admin)

Shows one Chat space's details and settings, using admin access.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Admin email | Yes | *Pick...* lists them. |
| Space e.g. spaces/AAAAxxxx | Yes |  |

```
gam user <Admin email> info chatspace asadmin <Space>
```

### Create a Chat space

Creates a named Chat space owned by a user, optionally adding members right away.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Owner email | Yes | *Pick...* lists them. |
| Space name | Yes |  |
| Description (optional) |  |  |
| Add members (optional) |  | Choose: (blank); These users (comma separated); A group's members; An OU's users. |
| Users / group email / OU path (optional) |  |  |

```
gam user <Owner email> create chatspace type space displayname <Space name> [description <Description>] [members <Add members> <Users / group email / OU path>]
```

### Rename or describe a Chat space

Changes a space's name and/or description (as a space manager).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email (a manager of the space) | Yes | *Pick...* lists them. |
| Space e.g. spaces/AAAAxxxx | Yes |  |
| New name (optional) |  |  |
| New description (optional) |  |  |

```
gam user <User email> update chatspace <Space> [displayname <New name>] [description <New description>]
```

### Delete a Chat space (admin) (DESTRUCTIVE)

Deletes a Chat space and all of its messages, using admin access. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Admin email | Yes | *Pick...* lists them. |
| Space e.g. spaces/AAAAxxxx | Yes |  |

```
gam user <Admin email> delete chatspace asadmin <Space>
```

## Space members

### List members of a Chat space (admin) - CSV/Sheet

Prints the members of any Chat space, using an admin's Chat admin access. Space looks like spaces/AAAAxxxx (from 'List all Chat spaces').

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Admin email | Yes | *Pick...* lists them. |
| Space e.g. spaces/AAAAxxxx | Yes |  |

```
gam user <Admin email> print chatmembers asadmin <Space> [todrive]
```

### Add a member to a Chat space (admin)

Adds a user or a group to a Chat space with the role you pick, using admin access (members must be in your organization).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Admin email | Yes | *Pick...* lists them. |
| Space e.g. spaces/AAAAxxxx | Yes |  |
| Role | Yes | Choose: Member; Manager. |
| Add | Yes | Choose: A user; A group. |
| User or group email | Yes | *Pick...* lists them. |

```
gam user <Admin email> create chatmember asadmin <Space> role <Role> <Add> <User or group email>
```

### Change a member's role in a Chat space (admin)

Makes a space member a manager, owner, or plain member, using admin access.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Admin email | Yes | *Pick...* lists them. |
| Space e.g. spaces/AAAAxxxx | Yes |  |
| New role | Yes | Choose: Manager; Owner; Member. |
| Member email | Yes | *Pick...* lists them. |

```
gam user <Admin email> update chatmember asadmin <Space> role <New role> user <Member email>
```

### Remove a member from a Chat space (admin) (DESTRUCTIVE)

Removes a user or a group from a Chat space, using admin access. Undo: add them back (Add a member to a Chat space).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Admin email | Yes | *Pick...* lists them. |
| Space e.g. spaces/AAAAxxxx | Yes |  |
| Remove | Yes | Choose: A user; A group. |
| User or group email | Yes | *Pick...* lists them. |

```
gam user <Admin email> delete chatmember asadmin <Space> <Remove> <User or group email>
```

## Messages

### List messages in a Chat space - CSV/Sheet

Prints the messages in a space, read as a user who is a MEMBER of it (discovery / records requests). Optional date range e.g. start 2027-01-01 end 2027-01-31 in the advanced box.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email (a member of the space) | Yes | *Pick...* lists them. |
| Space e.g. spaces/AAAAxxxx | Yes |  |

```
gam user <User email> print chatmessages <Space> [todrive]
```

### Search a user's Chat messages - CSV/Sheet

Searches the Chat messages a user can see for keywords (comma separated). Needs GAM 7.48.17 or newer - older GAM only runs it with Developer Preview settings in gam.cfg (developer\_preview\_apis = chat and a developer\_preview\_api\_key) and otherwise stops with 'Developer Preview is required for this command'.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Keywords (comma separated) | Yes |  |

```
gam user <User email> print chatsearchmessages keywords <Keywords> [todrive]
```

### Chat message details

Shows one Chat message in full (sender, text, attachments, thread). Message looks like spaces/AAAAxxxx/messages/yyyy.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email (a member of the space) | Yes | *Pick...* lists them. |
| Message name | Yes |  |

```
gam user <User email> info chatmessage name <Message name>
```

### Post a message in a Chat space (as a user)

Posts a text message in a space as the user you enter (they must be a member).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Post as (user email) | Yes | *Pick...* lists them. |
| Space e.g. spaces/AAAAxxxx | Yes |  |
| Message | Yes |  |

```
gam user <Post as> create chatmessage <Space> text <Message>
```

### Post a message as the GAM Chat bot

Posts a text message in a space as GAM's Chat bot - handy for automated announcements. The bot must have been added to the space.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Space e.g. spaces/AAAAxxxx | Yes |  |
| Message | Yes |  |

```
gam create chatmessage <Space> text <Message>
```

### Edit a Chat message

Replaces the text of a message the user posted. Message looks like spaces/AAAAxxxx/messages/yyyy.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email (who posted it) | Yes | *Pick...* lists them. |
| Message name | Yes |  |
| New text | Yes |  |

```
gam user <User email> update chatmessage name <Message name> text <New text>
```

### Delete a Chat message (DESTRUCTIVE)

Deletes one Chat message the user posted. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email (who posted it) | Yes | *Pick...* lists them. |
| Message name | Yes |  |

```
gam user <User email> delete chatmessage name <Message name>
```

## Status &amp; custom emoji

### Show a user's Chat status - CSV/Sheet

Prints a user's Chat availability (active, away, do not disturb) and custom status.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print chatavailability [todrive]
```

### Set a user's Chat status

Sets a user to Away, or to Do not disturb / Active for a number of SECONDS (e.g. 3600 = one hour).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Status | Yes | Choose: Away; Do not disturb (needs seconds); Active (needs seconds). |
| For how many seconds (Do not disturb / Active) |  |  |

```
gam user <User email> update chatavailability <Status> [ttl <For how many seconds>]
```

### List custom Chat emoji - CSV/Sheet

Prints the organization's custom Chat emoji.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print chatemojis [todrive]
```

### Add a custom Chat emoji

Uploads an image as a custom emoji. The name must start and end with colons, lowercase, e.g. :team-spirit:

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email (the emoji's creator) | Yes | *Pick...* lists them. |
| Emoji name e.g. :team-spirit: | Yes |  |
| Folder with the image | Yes |  |
| Image file name e.g. team.png | Yes |  |

```
gam user <User email> create chatemoji <Emoji name> sourcefolder <Folder with the image> filename <Image file name>
```

### Delete a custom Chat emoji (DESTRUCTIVE)

Deletes a custom emoji. Use its name from 'List custom Chat emoji' (customEmojis/...). Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Emoji e.g. customEmojis/abc | Yes |  |

```
gam user <User email> delete chatemoji <Emoji>
```
