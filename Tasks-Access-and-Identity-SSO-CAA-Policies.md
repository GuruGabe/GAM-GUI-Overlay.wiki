Single sign-on, Context-Aware Access, Cloud Identity policies and allowlisted domains.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Context-Aware Access levels**

- [List Context-Aware Access levels - CSV/Sheet](#list-context-aware-access-levels---csvsheet)
- [Create a CAA level - allowed IP ranges](#create-a-caa-level---allowed-ip-ranges)
- [Create a CAA level - allowed countries](#create-a-caa-level---allowed-countries)
- [Create a CAA level - custom rule (advanced)](#create-a-caa-level---custom-rule-advanced)
- [Change a CAA level's rule](#change-a-caa-levels-rule)
- [Delete a CAA level (DESTRUCTIVE)](#delete-a-caa-level-destructive)

**Single sign-on (SAML SSO)**

- [List inbound SSO profiles - CSV/Sheet](#list-inbound-sso-profiles---csvsheet)
- [SSO profile info](#sso-profile-info)
- [Create a SAML SSO profile](#create-a-saml-sso-profile)
- [Update an SSO profile](#update-an-sso-profile)
- [Delete an SSO profile (DESTRUCTIVE)](#delete-an-sso-profile-destructive)
- [List SSO signing certificates](#list-sso-signing-certificates)
- [Add an SSO signing certificate](#add-an-sso-signing-certificate)
- [Delete an SSO signing certificate (DESTRUCTIVE)](#delete-an-sso-signing-certificate-destructive)
- [List SSO assignments - CSV/Sheet](#list-sso-assignments---csvsheet)
- [Turn on SSO (or off) for an OU](#turn-on-sso-or-off-for-an-ou)
- [Turn on SSO (or off) for a group](#turn-on-sso-or-off-for-a-group)
- [Remove an SSO assignment (DESTRUCTIVE)](#remove-an-sso-assignment-destructive)

**Policies &amp; data protection (DLP)**

- [List Cloud Identity policies - CSV/Sheet](#list-cloud-identity-policies---csvsheet)
- [Security settings by OU - 2-Step Verification, passwords, sessions (CSV)](#security-settings-by-ou---2-step-verification-passwords-sessions-csv)
- [Cloud Identity policy info](#cloud-identity-policy-info)
- [Edit a DLP detector's URL or word list](#edit-a-dlp-detectors-url-or-word-list)
- [Create or update a Cloud Identity policy from JSON](#create-or-update-a-cloud-identity-policy-from-json)
- [Delete a Cloud Identity policy (DESTRUCTIVE)](#delete-a-cloud-identity-policy-destructive)

**Allowlisted domains**

- [List allowlisted domains - CSV/Sheet](#list-allowlisted-domains---csvsheet)
- [Add allowlisted domains](#add-allowlisted-domains)
- [Remove an allowlisted domain (DESTRUCTIVE)](#remove-an-allowlisted-domain-destructive)

---

## Context-Aware Access levels

### List Context-Aware Access levels - CSV/Sheet

Prints your Context-Aware Access (CAA) access levels - the rules (IP ranges, countries, device state) that apps can require.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print caalevels [todrive]
```

### Create a CAA level - allowed IP ranges

Creates an access level that matches users coming from the IP ranges you list (comma separated, e.g. 203.0.113.0/24,198.51.100.0/24). Assign it to apps in the Admin console.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Level name e.g. CORP\_IPS | Yes |  |
| IP ranges (CIDR, comma separated) | Yes |  |
| Description (optional) |  |  |

```
gam create caalevel <Level name> [description <Description>] basic condition ipsubnetworks <IP ranges> endcondition
```

### Create a CAA level - allowed countries

Creates an access level that matches users in the countries you list (two-letter codes, comma separated, e.g. US,CA).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Level name e.g. CORP\_COUNTRIES | Yes |  |
| Country codes e.g. US,CA | Yes |  |
| Description (optional) |  |  |

```
gam create caalevel <Level name> [description <Description>] basic condition regions <Country codes> endcondition
```

### Create a CAA level - custom rule (advanced)

Creates an access level from a custom CEL expression, e.g. requiring a managed browser. See Google's custom access level reference.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Level name | Yes |  |
| CEL expression | Yes |  |
| Description (optional) |  |  |

```
gam create caalevel <Level name> [description <Description>] custom <CEL expression>
```

### Change a CAA level's rule

Replaces an access level's rule. Put the new rule in the box, e.g. basic condition regions US,CA,MX endcondition or custom "&lt;CEL expression&gt;"

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Level name | Yes |  |
| New rule (required, see example) | Yes |  |

```
gam update caalevel <Level name>
```

### Delete a CAA level (DESTRUCTIVE)

Deletes an access level. Apps that required it stop checking it. Undo: none in GAM - note its rule first (List Context-Aware Access levels).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Level name | Yes |  |

```
gam delete caalevel <Level name>
```

## Single sign-on (SAML SSO)

### List inbound SSO profiles - CSV/Sheet

Prints your third-party identity-provider (SAML / OIDC) SSO profiles - e.g. Okta, Entra ID (Azure AD), ClassLink.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print inboundssoprofiles [todrive]
```

### SSO profile info

Shows one SSO profile's settings (entity ID, sign-in / sign-out URLs).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Profile display name or ID | Yes |  |

```
gam info inboundssoprofile <Profile display name or ID>
```

### Create a SAML SSO profile

Creates a SAML SSO profile for a third-party identity provider. Get the entity ID and URLs from your IdP. Then add its certificate ('Add an SSO signing certificate') and assign it ('Turn on SSO for an OU / group').

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Profile name e.g. Okta | Yes |  |
| IdP entity ID | Yes |  |
| Sign-in page URL | Yes |  |
| Sign-out page URL (optional) |  |  |
| Change-password URL (optional) |  |  |

```
gam create inboundssoprofile saml name <Profile name> entityid <IdP entity ID> loginurl <Sign-in page URL> [logouturl <Sign-out page URL>] [changepasswordurl <Change-password URL>]
```

### Update an SSO profile

Changes an SSO profile. Put the changes in the box, e.g. loginurl https://idp.example.com/sso entityid https://idp.example.com

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Profile display name or ID | Yes |  |
| Changes (required, see example) | Yes |  |

```
gam update inboundssoprofile <Profile display name or ID>
```

### Delete an SSO profile (DESTRUCTIVE)

Deletes an SSO profile. Make sure no OU or group still uses it, or those users could lose their way to sign in. Undo: none in GAM.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Profile display name or ID | Yes |  |

```
gam delete inboundssoprofile <Profile display name or ID>
```

### List SSO signing certificates

Shows the identity-provider signing certificates on your SSO profiles (check expiration dates before they break sign-in).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Profile (optional, blank = all) |  |  |

```
gam show inboundssocredentials [profile <Profile>]
```

### Add an SSO signing certificate

Uploads your identity provider's signing certificate (a PEM file) to an SSO profile - e.g. when the IdP rotates its certificate.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Profile display name or ID | Yes |  |
| Certificate file (.pem) | Yes | *Browse...* picks the file. |

```
gam create inboundssocredential profile <Profile display name or ID> pemfile <Certificate file>
```

### Delete an SSO signing certificate (DESTRUCTIVE)

Removes a signing certificate from an SSO profile. Use the full name from 'List SSO signing certificates' (inboundSamlSsoProfiles/.../idpCredentials/...). Undo: add it again (Add an SSO signing certificate) - keep the file.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Certificate name | Yes |  |

```
gam delete inboundssocredential <Certificate name>
```

### List SSO assignments - CSV/Sheet

Prints which OUs and groups use which SSO profile (or have SSO off).

Only reads - Results to screen, Google Sheet or CSV.

```
gam print inboundssoassignments [todrive]
```

### Turn on SSO (or off) for an OU

Sets how users in an OU sign in: through a SAML SSO profile, or with Google (SSO off). Test with a small OU first.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| OU path | Yes | *Pick...* lists them. |
| Sign-in mode | Yes | Choose: SAML SSO with a profile; SSO off (Google sign-in); Use the domain-wide SAML setting. |
| SSO profile (only for 'SAML SSO with a profile') |  |  |

```
gam create inboundssoassignment ou <OU path> mode <Sign-in mode> [profile <SSO profile>]
```

### Turn on SSO (or off) for a group

Sets how members of a group sign in. The rank decides which group wins when a user is in more than one (1 = highest).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group email | Yes | *Pick...* lists them. |
| Rank (1 = highest priority) | Yes | Starts as: 1. |
| Sign-in mode | Yes | Choose: SAML SSO with a profile; SSO off (Google sign-in); Use the domain-wide SAML setting. |
| SSO profile (only for 'SAML SSO with a profile') |  |  |

```
gam create inboundssoassignment group <Group email> rank <Rank> mode <Sign-in mode> [profile <SSO profile>]
```

### Remove an SSO assignment (DESTRUCTIVE)

Removes an OU's or group's SSO assignment so it inherits again. Examples: orgunit:/Students or group:staff@example.com

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Assignment e.g. orgunit:/Students | Yes |  |

```
gam delete inboundssoassignment <Assignment>
```

## Policies &amp; data protection (DLP)

### List Cloud Identity policies - CSV/Sheet

Prints the Admin console settings Google exposes through the Cloud Identity Policy API (security, Gmail, Drive, DLP rules...): one row for each OU or group that sets its own value - OUs that are not listed inherit from their parent. 'Security' covers 2-Step Verification, passwords, session length and account recovery. A custom filter typed below replaces the choice. Only these OUs is a pattern for the whole OU path, e.g. .\*Student.\* or /High School.\* . Needs the Cloud Identity Policy permission (see the GAM wiki page Cloud-Identity-Policies).

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| Which settings | Yes | Choose: Security (2-Step Verification, passwords, sessions, recovery); 2-Step Verification only; Gmail; Drive and Docs; Data protection (DLP) rules; Google Chat; Google Meet; Classroom; Gemini and AI apps; Takeout (people downloading their data); Third-party app access; Every setting (slowest). Starts as: Security (2-Step Verification, passwords, sessions, recovery). |
| Custom filter (optional - replaces the choice above) |  |  |
| Only these OUs (optional) e.g. .\*Student.\* |  |  |

```
gam print policies [filter <Which settings>] [filter <Custom filter>] [ou <Only these OUs>] [todrive]
```

### Security settings by OU - 2-Step Verification, passwords, sessions (CSV)

Every OU's security settings in plain words - including the ones it inherits from a parent OU: whether people may turn on 2-Step Verification and whether it is required (and since when), which 2-Step Verification methods are allowed, the new-user grace period, password rules, how long a sign-in lasts, less secure apps and account recovery. Shows which settings each OU sets itself and points out where 2-Step Verification is not required or cannot be turned on, less secure apps and weak passwords. Two read-only GAM commands, one CSV. Needs the Cloud Identity Policy permission (see the GAM wiki page Cloud-Identity-Policies).

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Folder for the results | Yes | Starts as: C:\\GAMExports. |

### Cloud Identity policy info

Shows one policy in full. Use its name from 'List Cloud Identity policies' (policies/...). Tip: add formatjson in the advanced box and save the output as a template for 'Create or update a policy from JSON'.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Policy name e.g. policies/abc123 | Yes |  |

```
gam info policies <Policy name>
```

### Edit a DLP detector's URL or word list

Opens a window listing your data-protection detectors (Security &gt; Access and data control &gt; Data protection &gt; Manage detectors). Pick a URL list or word list, edit it one entry per line, and save - you see what is added and removed before anything changes, and the old version is saved to the Records folder (put it back with 'Create or update a Cloud Identity policy from JSON'). Needs GAM 7.46+ and the Cloud Identity Policy permission (see the GAM wiki page Cloud-Identity-Policies).

Guided task (several steps).

### Create or update a Cloud Identity policy from JSON

Creates a new policy, or updates an existing one, from a JSON file (easiest: export an existing policy with 'Cloud Identity policy info' + formatjson, edit it, then load it here). Optionally aim it at an OU or a group.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Action | Yes | Choose: Update an existing policy; Create a new policy. |
| JSON file | Yes | *Browse...* picks the file. |
| Apply to (optional) |  | Choose: (blank); An OU; A group. |
| OU path or group email (optional) |  | *Pick...* lists them. |

```
gam <Action> policy json file <JSON file> [<Apply to> <OU path or group email>]
```

### Delete a Cloud Identity policy (DESTRUCTIVE)

Deletes a policy so the OU or group inherits again.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Policy name e.g. policies/abc123 | Yes |  |

```
gam delete policies <Policy name>
```

## Allowlisted domains

### List allowlisted domains - CSV/Sheet

Prints the domains on your Cloud Identity allowlist.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print allowlisteddomains [todrive]
```

### Add allowlisted domains

Adds one or more domains (comma separated) to the allowlist.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Domain(s), comma separated | Yes |  |

```
gam create allowlisteddomains <Domain(s)>
```

### Remove an allowlisted domain (DESTRUCTIVE)

Removes a domain from the allowlist. Use its ID from 'List allowlisted domains'. Undo: Add allowlisted domains.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Allowlisted domain ID | Yes |  |

```
gam delete allowlisteddomains <Allowlisted domain ID>
```
