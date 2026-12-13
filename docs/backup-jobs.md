# Backup jobs

![Backup jobs](images/jobs.png)

A backup job defines which data of a server is backed up, when, and how
many restore points are kept.

## Wizard

The wizard has five steps: **General**, **Sources**, **Schedule**,
**Options** and **Review**.

### Sources

The file browser shows the server's directories with owner, mode and size.
Select folders or files; for each source you can set

- sub-folders on or off, exclusion patterns (`*` and `**`),
- whether read errors fail the run (critical) or skip the file,
- what happens if the source is missing (fail or warn),
- following symbolic links and staying on the same file system.

System areas such as `/proc`, `/sys` and `/dev` are skipped automatically.

![Sources step](images/job-wizard-sources.png)

### Schedule

Manual, daily, weekly, monthly or a cron expression, with time zone. The
next executions are shown right away. Daylight saving time changes are
handled.

![Schedule step](images/job-wizard-schedule.png)

### Options

| Option | Meaning |
|---|---|
| Restore points | Number of points kept; pinned points do not count |
| Compression | fast, balanced or maximum |
| Change detection | balanced (size and time) or strict (always checksum) |
| Bandwidth limit | MB/s, 0 = unlimited |
| Priority on the source server | CPU and I/O priority of the runner |
| Warning when a backup is missing | hours after the planned run |
| Encryption in the repository | per-job key, encrypted with the master key |

## Job overview

![Job detail](images/job-detail.png)

The job page shows the last and next run, data volumes, change rate and the
restore points. **Back up now**, **Test restore**, **Recovery guide**,
**Edit**, **Disable** and **Delete** are at the top.

A missing source is reported as a warning in the first run. While it stays
missing, later runs only note it and the job page lists it under *Sources
not found*.

## Runs

Every run has a page with phases, data figures and a timeline.

![Backup run](images/run-detail.png)

Runs are queued per server and globally; running backups can be cancelled.
Connection losses are retried automatically.

## Backup reports

Every finished run leaves a report under *Backup → Reports*: result,
trigger, times, data figures, the sources of the job at that time and the
complete timeline. Reports have their own retention period (*Settings →
Retention → Backup reports*, default 730 days, can be set to *Permanent*)
and stay when the run, its restore point or the job is deleted.

- Filter by job, result and period; search; sort every column.
- **Download (HTML)** saves a single report as a self-contained page for
  archiving or printing.
- **Export overview** saves the filtered list with the counts per result.
- The job page links to its reports.
- Reports can also be sent by e-mail, see [E-mail and notifications](email.md).

