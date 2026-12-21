Information about your organization and its general settings.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Customer info](#customer-info)
- [Instance info](#instance-info)
- [Update customer settings (advanced)](#update-customer-settings-advanced)

---

### Customer info

Shows the account's customer settings (language, phone, address, alternate email).

Only reads.

```
gam info customer
```

### Instance info

Shows service/domain instance information.

Only reads.

```
gam info instance
```

### Update customer settings (advanced)

Changes account-wide customer settings. Put changes in the advanced box, e.g. language en \| phone 432-555-0100 \| alternateemail admin@backupdomain.com.

Makes a change.

| Box | Required | What to enter |
|---|---|---|
| Settings to change |  |  |

```
gam update customer
```
