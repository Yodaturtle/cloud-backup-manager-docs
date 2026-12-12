# Security model

## Servers

- All remote access is SSH with strict host-key checking; it cannot be
  disabled.
- The SSH user needs no rights beyond the generated sudo rule for the
  runner. The runner accepts only fixed sub-commands and IDs. Paths and
  commands live in root-owned job definitions, installed in a privileged
  session and checked by hash on every run.
- Backup packages are encrypted on the server to the transport key of the
  installation, which is pinned in every job definition. A compromised SSH
  account cannot redirect backup data.
- Privileged passwords are held in memory only.

## Backup host

- Credentials are encrypted at rest with keys derived from the master key.
  Repository encryption uses a key per job, wrapped with the master key.
- The container runs as an unprivileged user; the image contains the static
  binary, CA certificates and time zone data only.
- Outgoing connections to the identity provider and the mail server are
  refused for private and local addresses unless explicitly allowed.

## Web interface

- `__Host-` cookies (HttpOnly, Secure, SameSite=Strict), a CSRF token per
  session plus a custom request header, a strict Content Security Policy and
  role checks for every endpoint.
- Passkeys, passwords (Argon2id) and one-time recovery codes; sign-in
  throttling per account and address.
- Sensitive actions require a fresh confirmation (step-up).

## Not covered

A compromised backup host (it holds the master key in memory), a
compromised administrator account, or a target server that reads the data
it backs up itself.

## Reporting vulnerabilities

Use **Security → Report a vulnerability** in the GitHub repository. Please
do not open public issues for security problems.
