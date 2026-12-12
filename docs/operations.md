# Operations

## Updating

```bash
docker compose pull && docker compose up -d
```

Database migrations run on start; a copy of the database is written first.
If the servers page reports outdated helpers, update them there (needs admin
rights for the server).

## Backup of the backup host

Keep three things in separate places:

1. the master key,
2. the **recovery bundle** (*Settings → System*), a database snapshot
   without the key,
3. a copy of the repository volume.

With these, a new host can restore every job. The recovery guide of each
job lists the steps.

## Rotating the master key

```bash
docker compose stop cloud-backup-manager
head -c 32 /dev/urandom > app_master_key_new
chmod 0400 app_master_key_new && sudo chown 10001:10001 app_master_key_new
docker compose run --rm -v "$PWD/app_master_key_new:/run/secrets/app_master_key_new:ro" \
  cloud-backup-manager rotate-master-key --new-key-file /run/secrets/app_master_key_new
sudo mv secrets/app_master_key app_master_key_old       # destroy after a successful start
sudo mv app_master_key_new secrets/app_master_key
docker compose up -d
```

Recovery codes are invalidated by a rotation; users create new ones. Create
a new recovery bundle afterwards.

## Sign-in log for fail2ban

With `APP_AUTH_LOG_FILE=/data/logs/auth.log` every sign-in event is written
as one line:

```text
2026-01-01T12:00:00+01:00 auth_failed ip=203.0.113.5 user="alice" method=password reason=invalid_credentials
```

Filter:

```ini
failregex = ^\S+ (auth_failed|auth_throttled|token_invalid) ip=<HOST> 
```

The file is reopened when it was moved, so external log rotation works.

## Health checks

`GET /health` and `GET /ready` need no sign-in. The container has a built-in
health check.
