# Settings

*Settings* is available to administrators. Changes to security-relevant
areas ask for a confirmation of your identity.

![General settings](images/settings-general.png)

| Tab | Content |
|---|---|
| General | application name, public address, time zone, default language, defaults for new jobs, concurrent backups |
| Sign-in | password rules, sessions, sign-in throttling, step-up validity |
| Single sign-on | OpenID Connect (see below) |
| Users | accounts, roles, password resets, ending sessions |
| Security | trusted proxies, admin-rights durations, allowed private targets |
| Storage | warning thresholds for free space, default encryption |
| Retention | retention periods of all stored data |
| E-mail | delivery (see [E-mail and notifications](email.md)) |
| Notifications | recipients and events |
| GDPR | privacy report |
| System | version, self-test, recovery bundle |

## Single sign-on

Sign-in through an identity provider with OpenID Connect (code flow with
PKCE), tested with Keycloak. Accounts are created at the first sign-in;
application roles follow rules on groups, client roles or realm roles. With
read access for the client's service account, groups and roles are offered
from the provider's directory and stay assigned when they are renamed.
Back-channel and RP-initiated logout are supported. The local sign-in is
always available at `/login?local=1`.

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
