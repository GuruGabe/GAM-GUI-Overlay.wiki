Check GAM's version, its authorization and the connection to Google.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [GAM version](#gam-version)
- [GAM version (extended)](#gam-version-extended)
- [Domain info](#domain-info)
- [OAuth info](#oauth-info)
- [Check service account](#check-service-account)

---

### GAM version

Version, config file, and customer info.

Only reads.

```
gam version
```

### GAM version (extended)

Version plus the active config file, section (domain), and paths - handy for confirming which tenant you are pointed at.

Only reads.

```
gam version extended
```

### Domain info

Read-only summary of the Workspace domain.

Only reads.

```
gam info domain
```

### OAuth info

Which admin GAM runs as and the granted scopes.

Only reads.

```
gam oauth info
```

### Check service account

Verifies the service account can access the scopes needed to act as users (domain-wide delegation health check).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Any user email to test as | Yes | *Pick...* lists them. |

```
gam user <Any user email to test as> check serviceaccount
```
