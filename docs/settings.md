# Settings

*Settings* is available to administrators. Changes to security-relevant
areas ask for a confirmation of your identity.

![General settings](images/settings-general.png)

| Tab | Content |
|---|---|
| General | application name, public address, time zone, default language, defaults for new jobs, concurrent backups |
| Sign-in | password rules, sessions, sign-in throttling, step-up validity |
| Single sign-on | OpenID Connect (see [Single sign-on](single-sign-on.md)) |
| Users | accounts, roles, password resets, ending sessions |
| Security | trusted proxies, admin-rights durations, allowed private targets |
| Storage | warning thresholds for free space, default encryption |
| Retention | retention periods of all stored data |
| E-mail | delivery (see [E-mail and notifications](email.md)) |
| Notifications | recipients and events |
| GDPR | privacy report |
| System | version, self-test, recovery bundle |

## Single sign-on

Sign-in through Keycloak, Microsoft Entra ID or another OpenID Connect
provider – see [Single sign-on](single-sign-on.md).

![Single sign-on](images/settings-sso.png)

## Retention

Every kind of stored data has its own period, and every period can be set to
*Permanent*. Ordinary logs default to 90 days. A daily cleanup applies the
periods; **Clean up now** starts it immediately.

![Retention](images/settings-retention.png)

## GDPR – privacy report

The privacy report lists every kind of data the application stores or
processes – content, accounts, logs, technical data and transfers – with
purpose, storage location and the retention periods currently set. It
contains no personal data and can be exported as Markdown.

![Privacy report](images/settings-privacy.png)

## Audit log

*Audit log* records sign-ins, changes and actions with user, source address
and result.

![Audit log](images/audit-log.png)
