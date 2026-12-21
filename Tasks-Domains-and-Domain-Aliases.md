Add, verify and remove the domains of your organization.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [List domains](#list-domains)
- [Domain info](#domain-info)
- [Add secondary domain](#add-secondary-domain)
- [Get a domain verification token](#get-a-domain-verification-token)
- [Verify a domain](#verify-a-domain)
- [List verified sites and domains](#list-verified-sites-and-domains)
- [Make a domain the primary domain (DESTRUCTIVE)](#make-a-domain-the-primary-domain-destructive)
- [Delete domain (DESTRUCTIVE)](#delete-domain-destructive)
- [List domain aliases](#list-domain-aliases)
- [Domain alias info](#domain-alias-info)
- [Add domain alias](#add-domain-alias)
- [Delete domain alias (DESTRUCTIVE)](#delete-domain-alias-destructive)

---

### List domains

Prints all domains in the account.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print domains [todrive]
```

### Domain info

Shows details for a domain. Leave blank to show the primary domain.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Domain name (optional) |  |  |

```
gam info domain [<Domain name>]
```

### Add secondary domain

Adds a secondary domain. You must still verify ownership (DNS) in the Admin console before it can be used.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Domain name to add | Yes |  |

```
gam create domain <Domain name to add>
```

### Get a domain verification token

Gets the DNS record (or file) Google needs to prove you own a domain - the first step after 'Add a domain'. Put the record it prints in your DNS, then run 'Verify a domain'.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Domain | Yes |  |

```
gam create verify <Domain>
```

### Verify a domain

Asks Google to check the verification record you added. Pick the method you used.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Domain | Yes |  |
| Verification method | Yes | Choose: DNS TXT record; DNS CNAME record; HTML file on the website; Meta tag on the website. |

```
gam update verify <Domain> <Verification method>
```

### List verified sites and domains

Shows the sites and domains GAM's admin has verified with Google Site Verification.

Only reads.

```
gam info verify
```

### Make a domain the primary domain (DESTRUCTIVE)

Changes the organization's PRIMARY domain to another verified domain - a major change (it affects the admin console, new accounts, and more). Read Google's guidance on changing the primary domain first.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Domain (must already be verified) | Yes |  |

```
gam update domain <Domain> primary
```

### Delete domain (DESTRUCTIVE)

Removes a secondary domain from the account. Undo: add and verify it again.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Domain name | Yes |  |

```
gam delete domain <Domain name>
```

### List domain aliases

Prints all domain aliases.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print domainaliases [todrive]
```

### Domain alias info

Shows a domain alias's details and verification status.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Domain alias | Yes |  |

```
gam info domainalias <Domain alias>
```

### Add domain alias

Adds a domain alias that mirrors addresses of an existing domain.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| New domain alias | Yes |  |
| Existing (target) domain | Yes |  |

```
gam create domainalias <New domain alias> <Existing>
```

### Delete domain alias (DESTRUCTIVE)

Removes a domain alias. Undo: add it again (Add domain alias).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Domain alias | Yes |  |

```
gam delete domainalias <Domain alias>
```
