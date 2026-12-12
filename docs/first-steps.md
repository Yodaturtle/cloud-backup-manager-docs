# First steps

## Setup wizard

On the first visit the setup wizard opens. It

1. asks for the language,
2. creates the first administrator (password; add a passkey later),
3. asks for the public address and the time zone,
4. checks the repository storage and the master key,
5. shows **ten recovery codes once** – store them with the master key.

![Sign-in](images/login.png)

After the setup the overview asks you to confirm that the master key and
the recovery codes are stored safely.

## From server to first backup

1. **Servers → Add server:** name, host name and SSH port, then the SSH user
   with password or key. Confirm the host key after comparing the
   fingerprint.
2. **Request admin rights** for the server (sudo, su or root password). The
   password stays in memory only and expires automatically.
3. **Install the remote helper.** The wizard uploads it, verifies the
   checksums, creates the sudo rule and runs a test transfer.
4. **Backup → Create backup job:** choose the server, pick sources in the
   file browser or the Docker tab, set schedule and retention.
5. Run the job with **Back up now** or wait for the schedule.

![Overview after the first backups](images/dashboard-dark.png)

## Roles

| Role | Can |
|---|---|
| Administrator | everything, including settings, servers, jobs and restores |
| Operator | start backups and work with restore points |
| Viewer | read-only access |

Sensitive actions (credentials, restores, settings) ask for a fresh
confirmation of your identity (step-up).
