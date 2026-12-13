# E-mail and notifications

## E-mail delivery

*Settings → E-mail* configures how the application sends mail.

![E-mail settings](images/settings-mail.png)

| Field | Meaning |
|---|---|
| Operating mode | **Off**, **Simulation** (mails are only logged) or **Live** |
| Sender address and name | the From header; optional reply address |
| Delivery method | **SMTP**, **Microsoft 365 (application)** via Microsoft Graph, or **Microsoft account (connected)** |

*Live* can only be selected after **Check connection** succeeded for the
saved settings. Saving does not activate anything; every change of the
connection data requires a new check.

- **SMTP:** server, port, STARTTLS or SSL/TLS, optional sign-in. Without
  encryption a warning is shown, and sign-in requires encryption.
- **Microsoft 365 (application):** tenant, client ID and secret. The panel
  *Set up at the provider* shows the steps, including how to restrict the
  application to the sender mailbox in Exchange Online.
- **Microsoft account (connected):** sign in once with a Microsoft account;
  delivery through Microsoft Graph or SMTP with OAuth2. The connection is
  renewed automatically; an expired connection is shown with a banner.

Secrets are stored encrypted, can come from environment variables and may
carry an expiry date; a reminder appears 30 days before.

**Send test mail …** always sends a real message after confirmation.
**Open mail log** lists every message without content: time, trigger,
recipients, subject, status, attempts and server response. Failed
deliveries are retried after 1, 5 and 30 minutes from an encrypted queue.

## Notifications

*Settings → Notifications* selects recipients and events: failed backups,
missing backups, changed host keys, helper updates, low repository space,
failed or overdue verifications, failed restores and changed Docker
configurations. Each problem is reported once; an all-clear message follows
when it is resolved.

![Notifications](images/settings-notifications.png)

## Backup reports by e-mail

*Settings → Report mails* sends the [backup reports](backup-jobs.md) by
e-mail, through the same delivery as all other mails (mail log, simulation
mode):

| Setting | Options |
|---|---|
| Recipients | one address per line |
| After each run | no mail · only with warnings or failures · always |
| Summary | off · daily · weekly (weekday), at a full hour in the default time zone |
| Selected jobs only | limits both kinds of mail to the chosen jobs |

The summary covers the period up to its scheduled time: counts per result,
one line per job with its last run, and all failures and warnings with a
link to the report. Scheduled jobs without any run in the period are listed
as *No run*. After a downtime the latest missed summary is sent once.
**Send test report …** sends the summary of the latest period at once,
after a confirmation.

