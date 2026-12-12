# Cloud Backup Manager

Cloud Backup Manager is self-hosted, **file-based backup software for Linux
servers** – in the cloud, in your own rack or at home. It backs up files and
directories of any Linux server over SSH and keeps them in an encrypted,
deduplicated repository on the backup host. On top of that it has
first-class support for **Docker**: compose stacks, volumes and databases in
containers are backed up consistently, and stacks are followed when they
change.

![Overview](images/dashboard.png)

## Highlights

- **SSH only.** No agent listens on your servers and no port has to be
  opened besides SSH. Host keys are verified strictly.
- **Minimal rights.** A small helper is installed once. Day-to-day backups
  run through one narrow sudo rule; setup tasks need a short-lived admin
  session whose password is never stored.
- **Consistent backups.** Stop containers or whole compose projects during
  the backup, or run commands before and after it, for example a database
  dump.
- **Efficient storage.** Incremental transfer, content-addressed storage,
  one complete manifest per restore point, optional encryption at rest.
- **Easy restore.** Whole jobs, sources or single files – to the original
  server or another one, with a preview of every change.
- **Operations built in.** E-mail notifications, audit log, job health,
  recovery guide per job and a privacy report of all stored data.

## How it works

```text
 Linux servers                         Backup host (Docker)
 ┌──────────────────┐   SSH only     ┌─────────────────────────────┐
 │ backup-runner     │◄──────────────│ Cloud Backup Manager         │
 │ (sudo rule)       │  encrypted    │  web UI · scheduler · engine │
 │ files · volumes   │──packages────►│  repository (deduplicated,   │
 │ databases         │               │  optionally encrypted)       │
 └──────────────────┘               └─────────────────────────────┘
```

The backup host connects to each server, starts the runner, which collects
the changed data into an encrypted package, downloads it, verifies it and
stores it as a new restore point. Only then does the server mark the
changes as transferred (two-phase commit).

!!! note "Developed with AI"
    Cloud Backup Manager – code, tests and this handbook – was written by an
    AI assistant (Anthropic's Claude) from a written specification and
    reviewed and operated by the author. It went through an AI-assisted
    security review; it has not been audited by an independent security
    firm.

## License

GNU General Public License v3.0 or later. Source code, issues and releases:
[github.com/yodaturtle/cloud-backup-manager](https://github.com/yodaturtle/cloud-backup-manager).
