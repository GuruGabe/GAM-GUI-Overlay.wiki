Google Analytics accounts and properties, and Looker Studio assets.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Google Analytics**

- [List a user's Google Analytics accounts - CSV/Sheet](#list-a-users-google-analytics-accounts---csvsheet)
- [List a user's Analytics account summaries - CSV/Sheet](#list-a-users-analytics-account-summaries---csvsheet)
- [List a user's Analytics properties - CSV/Sheet](#list-a-users-analytics-properties---csvsheet)
- [List a user's Analytics data streams - CSV/Sheet](#list-a-users-analytics-data-streams---csvsheet)

**Tag Manager**

- [List a user's Tag Manager accounts - CSV/Sheet](#list-a-users-tag-manager-accounts---csvsheet)
- [List Tag Manager containers - CSV/Sheet](#list-tag-manager-containers---csvsheet)
- [List Tag Manager workspaces - CSV/Sheet](#list-tag-manager-workspaces---csvsheet)
- [List Tag Manager tags - CSV/Sheet](#list-tag-manager-tags---csvsheet)
- [List Tag Manager user permissions - CSV/Sheet](#list-tag-manager-user-permissions---csvsheet)

**Data Studio (Looker Studio)**

- [List a user's Data Studio (Looker Studio) permissions - CSV/Sheet](#list-a-users-data-studio-looker-studio-permissions---csvsheet)
- [Show a user's Data Studio (Looker Studio) assets](#show-a-users-data-studio-looker-studio-assets)
- [Share Data Studio (Looker Studio) assets with someone](#share-data-studio-looker-studio-assets-with-someone)
- [Remove Data Studio (Looker Studio) sharing (DESTRUCTIVE)](#remove-data-studio-looker-studio-sharing-destructive)

**Search Console, Business Profile &amp; YouTube**

- [List a user's Search Console sites - CSV/Sheet](#list-a-users-search-console-sites---csvsheet)
- [List a user's verified web resources - CSV/Sheet](#list-a-users-verified-web-resources---csvsheet)
- [List a user's Business Profile accounts - CSV/Sheet](#list-a-users-business-profile-accounts---csvsheet)
- [List a user's YouTube channels - CSV/Sheet](#list-a-users-youtube-channels---csvsheet)

---

## Google Analytics

### List a user's Google Analytics accounts - CSV/Sheet

Prints the Google Analytics accounts a user has access to.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print analyticaccounts [todrive]
```

### List a user's Analytics account summaries - CSV/Sheet

Prints a summarized view of a user's Analytics accounts and their properties.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print analyticaccountsummaries [todrive]
```

### List a user's Analytics properties - CSV/Sheet

Prints the Google Analytics properties a user can access.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print analyticproperties [todrive]
```

### List a user's Analytics data streams - CSV/Sheet

Prints the data streams under a user's Analytics properties.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print analyticdatastreams [todrive]
```

## Tag Manager

### List a user's Tag Manager accounts - CSV/Sheet

Prints the Google Tag Manager accounts a user has access to (use the advanced box / GAM directly to drill into containers and workspaces).

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print tagmanageraccounts [todrive]
```

### List Tag Manager containers - CSV/Sheet

Prints the containers in a Tag Manager account. Account looks like accounts/123456 (from 'List a user's Tag Manager accounts').

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Account e.g. accounts/123456 | Yes |  |

```
gam user <User email> print tagmanagercontainers <Account> [todrive]
```

### List Tag Manager workspaces - CSV/Sheet

Prints the workspaces in a container. Container looks like accounts/123456/containers/7890.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Container e.g. accounts/123456/containers/7890 | Yes |  |

```
gam user <User email> print tagmanagerworkspaces <Container> [todrive]
```

### List Tag Manager tags - CSV/Sheet

Prints the tags in a workspace. Workspace looks like accounts/123456/containers/7890/workspaces/1.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Workspace e.g. accounts/123456/containers/7890/workspaces/1 | Yes |  |

```
gam user <User email> print tagmanagertags <Workspace> [todrive]
```

### List Tag Manager user permissions - CSV/Sheet

Prints who has access to a Tag Manager account and at what level.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |
| Account e.g. accounts/123456 | Yes |  |

```
gam user <User email> print tagmanagerpermissions <Account> [todrive]
```

## Data Studio (Looker Studio)

### List a user's Data Studio (Looker Studio) permissions - CSV/Sheet

Prints who has access to a user's Data Studio assets (called Looker Studio until 2026) - a sharing audit for reports and data sources.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print datastudiopermissions [todrive]
```

### Show a user's Data Studio (Looker Studio) assets

Lists a user's Data Studio reports and data sources.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> show datastudioassets
```

### Share Data Studio (Looker Studio) assets with someone

Grants viewer or editor access to a user's Data Studio reports / data sources whose title matches. Who looks like user:a@example.com, group:team@example.com, or domain:example.com (comma separated).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Asset owner email | Yes | *Pick...* lists them. |
| Asset type | Yes | Choose: Reports; Data sources; Both. |
| Asset title (which assets) | Yes |  |
| Role | Yes | Choose: Viewer; Editor. |
| Who e.g. user:a@example.com | Yes |  |

```
gam user <Asset owner email> add datastudiopermissions assettype <Asset type> title <Asset title> role <Role> <Who>
```

### Remove Data Studio (Looker Studio) sharing (DESTRUCTIVE)

Removes someone's access to a user's Data Studio reports / data sources whose title matches. Undo: Share Data Studio (Looker Studio) assets with someone.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Asset owner email | Yes | *Pick...* lists them. |
| Asset type | Yes | Choose: Reports; Data sources; Both. |
| Asset title (which assets) | Yes |  |
| Who e.g. user:a@example.com | Yes |  |

```
gam user <Asset owner email> delete datastudiopermissions assettype <Asset type> title <Asset title> role any <Who>
```

## Search Console, Business Profile &amp; YouTube

### List a user's Search Console sites - CSV/Sheet

Prints the sites a user has in Google Search Console (Webmaster Tools) and their permission level.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print webmastersites [todrive]
```

### List a user's verified web resources - CSV/Sheet

Prints the sites and domains a user has verified with Google Site Verification.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print webresources [todrive]
```

### List a user's Business Profile accounts - CSV/Sheet

Prints the Google Business Profile (Maps / Search listing) accounts a user can manage.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print businessprofileaccounts [todrive]
```

### List a user's YouTube channels - CSV/Sheet

Prints the YouTube channels associated with a user's account.

Only reads - Can *Run for each CSV row* - Results to screen, Google Sheet or CSV.

| Box | Required | What to enter |
|---|---|---|
| User email | Yes | *Pick...* lists them. |

```
gam user <User email> print youtubechannels [todrive]
```
