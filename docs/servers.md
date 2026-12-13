# Servers

![Servers](images/servers.png)

The server list shows status, address, operating system and the last
contact. **Check all** checks every server in the background.

## Connection

- Password or SSH key (OpenSSH, PEM or PuTTY `.ppk`, optionally with
  passphrase). Credentials are stored encrypted and never shown again.
- Host keys are checked strictly. A changed host key blocks the server until
  an administrator has checked and trusted the new key.
- **Test connection** and **Check status** report operating system, kernel,
  architecture, Docker, systemd, sudo and clock difference.

![Server detail](images/server-detail.png)

## Remote helper

The helper consists of two small static programs:

- `backup-runner` – started by the normal SSH user through one narrow
  `NOPASSWD` sudo rule. It accepts only fixed sub-commands and IDs.
- `backup-admin` – used only inside a privileged session for setup tasks
  such as the file browser, Docker discovery, job installation and
  restores.

The tab **Remote helper** shows the installed version. After an update of
the application, outdated helpers are reported; update them there, or all
at once with **Update all helpers** in the server list. It processes the
servers one after another; a server without active admin rights asks for
them in the same dialog and can be skipped.

## Admin rights

Setup tasks need a privileged session (sudo with the SSH user or another
user, su with the root password, or a direct root sign-in). The password is
held in memory only. The session ends after 60 minutes of inactivity, after
four hours at the latest, or when you sign out (configurable under
*Settings → Security*).
