# Installation

## Requirements

| Component | Requirement |
|---|---|
| Backup host | Docker Engine with Compose v2, amd64 or arm64, enough disk space for the repository |
| Access | HTTPS through a reverse proxy (required for passkeys) |
| Servers to back up | Linux, amd64 or arm64, OpenSSH, `sudo`; root access once for the helper installation |
| Docker on servers | Optional, only for the Docker features |

## Install with Docker Compose

The image is published for amd64 and arm64 as
`ghcr.io/yodaturtle/cloud-backup-manager`.

```bash
mkdir cloud-backup-manager && cd cloud-backup-manager
curl -fsSLO https://raw.githubusercontent.com/yodaturtle/cloud-backup-manager/main/compose.example.yml
mv compose.example.yml compose.yml

# Master key: 32 random bytes. It encrypts every stored credential.
mkdir -p secrets
head -c 32 /dev/urandom > secrets/app_master_key
chmod 0400 secrets/app_master_key
sudo chown 10001:10001 secrets/app_master_key   # user of the container

docker compose up -d
```

!!! warning "Keep the master key safe"
    Without the master key the stored credentials cannot be read. Keep a copy
    outside the backup host, together with the recovery codes.

The application listens on `127.0.0.1:8080`. Publish it through a reverse
proxy with HTTPS and set the public address (see below). Do not make it
reachable from the internet before the setup wizard is completed.

## Storage for the repository

By default the repository lives in a Docker volume. To use a dedicated disk
or a NAS mount, bind the `repository` volume to a directory, as shown in
`compose.example.yml`. The container user (UID 10001) needs write access.

## Environment variables

Infrastructure values come from the environment; everything else is set in
the UI. Values from the environment lock the matching fields in the UI.

| Variable | Default | Meaning |
|---|---|---|
| `APP_LISTEN_ADDR` | `:8080` | Listen address |
| `APP_DATA_DIR` | `/data` | Database, repository, logs, cache |
| `APP_MASTER_KEY_FILE` | `/run/secrets/app_master_key` | Master key (32 raw bytes, hex or base64) |
| `APP_EXTERNAL_URL` | – | Public address, e.g. `https://backup.example.org` |
| `APP_TRUSTED_PROXIES` | – | CIDRs whose `X-Forwarded-For` is trusted |
| `APP_OUTBOUND_ALLOW` | – | Private addresses/CIDRs the identity provider and mail server may use |
| `APP_TIMEZONE` | `UTC` | Default time zone |
| `APP_LOG_LEVEL` | `info` | `debug`, `info`, `warning`, `error` |
| `APP_AUTH_LOG_FILE` | – | Optional sign-in log for fail2ban |
| `APP_MAIL_SMTP_PASSWORD` | – | SMTP password (also `…_FILE`) |
| `APP_MAIL_APP_SECRET` | – | Client secret for Microsoft 365 (also `…_FILE`) |
| `APP_MAIL_ACCOUNT_SECRET` | – | Client secret for a connected Microsoft account (also `…_FILE`) |

`GET /health` and `GET /ready` are unauthenticated endpoints for health
checks and reverse proxies.

## Build from source

Clone the repository, enable the `build:` section in `compose.example.yml`
and run `docker compose up -d --build`. The image builds the web interface,
the server and the helpers for amd64 and arm64; no tests run during the
build.
