Authorize GAM, change what it is allowed to do, and check that it still works. Several of these open a terminal window because GAM asks questions there.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Create / authorize a GAM admin account](#create--authorize-a-gam-admin-account)
- [Update / add scopes to a GAM account](#update--add-scopes-to-a-gam-account)
- [Who is GAM authorized as? (oauth info)](#who-is-gam-authorized-as-oauth-info)
- [Check service account (domain-wide delegation)](#check-service-account-domain-wide-delegation)
- [Show GAM's service-account keys](#show-gams-service-account-keys)
- [Rotate GAM's service-account key (DESTRUCTIVE)](#rotate-gams-service-account-key-destructive)

---

### Create / authorize a GAM admin account

Authorizes the account GAM runs as - use it to set up GAM for a new admin, or to re-authorize. Opens a browser: sign in as the account GAM should act as, then choose the scopes it needs. To set up a SEPARATE account, first pick its config section in the Domain dropdown at the top. Runs in its own console window. TIP: on the scope menu, select only what the account's admin role actually needs, then press c.

Opens its own terminal window.

| Box | Required | What to enter |
|---|---|---|
| Admin email to authorize (optional) |  | *Pick...* lists them. |

```
gam oauth create [admin <Admin email to authorize>]
```

### Update / add scopes to a GAM account

Re-runs authorization to ADD or refresh OAuth scopes for the current account - for example after a role gained Vault or Chrome rights and GAM started getting permission errors. Opens a browser; sign in as the same account. Runs in its own console window.

Opens its own terminal window.

| Box | Required | What to enter |
|---|---|---|
| Admin email (optional) |  | *Pick...* lists them. |

```
gam oauth update [admin <Admin email>]
```

### Who is GAM authorized as? (oauth info)

Shows which account GAM is currently authorized as, and its scopes. Read-only.

Only reads.

| Box | Required | What to enter |
|---|---|---|
| Show the details of every permission (scope)? |  | Choose: No; Yes - list every scope. Starts as: No. |

```
gam oauth info [<Show the details of every permission>]
```

### Check service account (domain-wide delegation)

Verifies the service account can act as users for the scopes GAM needs - the check to run after setting up domain-wide delegation.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Any user email to test as | Yes | *Pick...* lists them. |

```
gam user <Any user email to test as> check serviceaccount
```

### Show GAM's service-account keys

Lists the private keys on GAM's service account. The key this PC uses is marked usedToAuthenticateThisRequest: True. User keys are GAM's; system keys belong to Google Cloud.

Only reads.

| Box | Required | What to enter |
|---|---|---|
| Which keys | Yes | Choose: User keys (GAM's); All keys; System keys. |

```
gam show sakeys <Which keys>
```

### Rotate GAM's service-account key (DESTRUCTIVE)

Creates a new private key for GAM's service account and writes it into oauth2service.json. Choose what happens to the OLD keys: keep them (safest - other admins or PCs that share this service account keep working), replace only this PC's key, or delete every other key (anyone else using a copy of the old file is locked out). If your oauth2service.json lives on a shared folder, everyone using that folder gets the new key automatically. COPY oauth2service.json SOMEWHERE SAFE FIRST: with GAM older than 7.55, if your organization blocks key uploads, GAM empties the key in that file, and the two replace choices still delete the old keys (GAM issue #2075).

**Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| Old keys | Yes | Choose: Keep all existing keys; Replace only the key this PC uses; Delete every other key. |
| Key size | Yes | Choose: 2048 bit (GAM default); 3072 bit (GAM 7.56.03 or newer); 4096 bit. |

```
gam rotate sakey <Old keys> localkeysize <Key size>
```
