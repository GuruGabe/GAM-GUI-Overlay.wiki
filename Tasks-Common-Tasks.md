The tasks used most, collected in one place. Most are also in their own section.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Create user](#create-user)
- [Reset password](#reset-password)
- [Suspend / unsuspend user](#suspend--unsuspend-user)
- [Move user to OU](#move-user-to-ou)
- [User info](#user-info)
- [Add group member](#add-group-member)
- [List group members](#list-group-members)
- [Export users to CSV/Sheet](#export-users-to-csvsheet)

---

### Create user

The same task as in **Users**: [Create user](Tasks-Users#create-user).

### Reset password

The same task as in **Users**: [Reset password](Tasks-Users#reset-password).

### Suspend / unsuspend user

The same task as in **Users**: [Suspend / unsuspend user](Tasks-Users#suspend--unsuspend-user).

### Move user to OU

The same task as in **Users**: [Move user to OU](Tasks-Users#move-user-to-ou).

### User info

The same task as in **Users**: [User info](Tasks-Users#user-info).

### Add group member

Adds one address to a group with the chosen role.

Makes a change - Has *Preview (dry run)* - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| Role | Yes | Choose: Member; Manager (can manage the members); Owner (full control of the group). Starts as: Member. |
| Member email | Yes | *Pick...* lists them. |

```
gam update group <Group email> add <Role> <Member email>
```

### List group members

Shows the full roster of a group.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |

```
gam print group-members group <Group email>
```

### Export users to CSV/Sheet

The same task as in **Users**: [Export users to CSV/Sheet](Tasks-Users#export-users-to-csvsheet).
