![Report tasks in GAMGUI](images/reports.png)

## Choosing a report

| To find out... | Use |
|---|---|
| Who changed something in the Admin console | [Admin activity (7 days)](Tasks-Reports#admin-activity-7-days) |
| Who signed in, from where | [Login activity (3 days)](Tasks-Reports#login-activity-3-days) |
| Failed sign-ins | [Failed sign-in attempts (7 days)](Tasks-Reports#failed-sign-in-attempts-7-days) |
| What happened to a file | [Drive activity (7 days)](Tasks-Reports#drive-activity-7-days) |
| Which apps people connected | [Token (OAuth) activity (7 days)](Tasks-Reports#token-oauth-activity-7-days) |
| Anything else in Google's logs | [Activity report (advanced)](Tasks-Reports#activity-report-advanced) |
| Storage and last sign-in per person | [ALL users - usage &amp; activity report](Tasks-Reports#all-users---usage--activity-report-csvsheet) |
| Numbers over time | [Usage report - users over a date range](Tasks-Reports#usage-report---users-over-a-date-range---csvsheet) |

[Activity report (advanced)](Tasks-Reports#activity-report-advanced) covers every log Google offers. Choose the log, the period, and
if you like one person or one kind of event. The Gmail log keeps 30 days; most others keep about six
months.

## Things to know

- **Usage reports are a few days behind.** Google needs that time to make them. If a day is not
  ready, GAM says so; choose an earlier one.
- **Times** are in UTC unless `timezone` in your `gam.cfg` says otherwise.
- **Large reports** are easier in a Google Sheet or CSV file. See [Saving results](Saving-Results).

## Every morning, automatically

The [Report builder](Report-Builder) makes one script that runs a set of reports. Windows Task
Scheduler or cron starts it.

## Reports in other sections

The search box finds more. Type `report`, `CSV` or a subject. Useful ones:

- [Suspended users report](Tasks-Users#suspended-users-report---csvsheet)
- [Show license counts](Tasks-Licenses#show-license-counts)
- [Shared Drive members outside your domains](Tasks-Shared-Drives#shared-drive-members-outside-your-domains-csvsheet)
- [2-Step Verification (2SV) enrollment report](Tasks-Security#2-step-verification-2sv-enrollment-report---csvsheet)
- [Security settings by OU](Tasks-Access-and-Identity-SSO-CAA-Policies#security-settings-by-ou---2-step-verification-passwords-sessions-csv)
