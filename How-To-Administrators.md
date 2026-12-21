## Set up an administrator

[Set up an administrator](Tasks-Users#set-up-an-administrator-account-roles-ous) does it in one window.

![Setting up an administrator](images/admin_setup.png)

1. **The admin's account.** Choose *The account already exists* or *Create the account now*. For a new
   one, **Generate** makes a password; copy it before you close the window.
2. **Admin roles.** Click a role to tick it. You can tick several, and make a new custom role here.
3. **Where the roles apply.** *The whole organization*, or *Only these OUs*. A campus technician
   might get the help desk role for one campus only.
4. **Optional.** Enter a date to end the access by itself, and tick the box if the person will run
   GAM too: GAMGUI then shows them how to set it up.
5. **Show the commands** lets you read everything first. Then click **Run**.

Google allows only some roles to be limited to an OU. If a role cannot be, GAMGUI says so.

## Give a role for a limited time

[Assign a TEMPORARY admin role (whole domain)](Tasks-Admin-Roles-and-Privileges#assign-a-temporary-admin-role-whole-domain) is meant for contractors
and one-time jobs.

![Assigning a temporary admin role](images/tempadmin.png)

Enter the date on which it should end, or a time from now such as `+7d`. Google removes the role
itself.

## Make your own role

[Create custom admin role](Tasks-Admin-Roles-and-Privileges#create-custom-admin-role) makes a role from the privileges you pick. Give
as few as the job needs.

## Review who has power

Run [Admin role review](Tasks-Admin-Roles-and-Privileges#admin-role-review---every-role-2-step-verification-suspended-last-sign-in-csv) a few times a year. It lists every
administrator, Super Admins first, and points out:

- administrators without 2-Step Verification
- suspended accounts that still hold a role
- administrators who have not signed in for a long time
- having fewer than two Super Admins, which leaves no way in if one is locked out

[Remove admin assignment](Tasks-Admin-Roles-and-Privileges#remove-admin-assignment-destructive) takes a role away.

## Sign-in rules

The *Access & Identity* section has single sign-on, Context-Aware Access and Cloud Identity policies.

![Access and identity tasks](images/identity.png)

> [!WARNING]
> A mistake in single sign-on or Context-Aware Access can lock everyone out, including you. Test
> each change on one OU or group with a test account, and keep one Super Admin that can sign in
> without it.
