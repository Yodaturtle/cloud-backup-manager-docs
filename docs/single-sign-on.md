# Single sign-on

Cloud Backup Manager signs users in through an identity provider with
OpenID Connect (authorization code flow with PKCE). Three provider profiles
are available under *Settings → Single sign-on*:

| Profile | Input | Notes |
|---|---|---|
| Keycloak | server address and realm | groups (full paths), client roles and realm roles; optional directory |
| Microsoft Entra ID | directory (tenant) ID | single tenant only; groups by object ID, app roles; optional directory |
| OpenID Connect (generic) | issuer address | groups or roles from a configurable claim |

## Addresses at the provider

The settings page shows every address to register at the provider, each with
a copy button:

| Purpose | Address |
|---|---|
| Redirect URI | `https://<public address>/auth/oidc/callback` |
| Post-logout redirect | `https://<public address>/logged-out` |
| Back-channel logout | `https://<public address>/auth/oidc/backchannel-logout` |
| Front-channel logout | `https://<public address>/auth/oidc/frontchannel-logout` |
| Local sign-in | `https://<public address>/login?local=1` |

The public address under *Settings → General* has to be set first.

## Saving is not activating

Saved settings are checked before the binding becomes active:

1. **Check connection** – discovery document, client credentials (client
   credentials grant) and, if enabled, directory access.
2. **Test sign-in** – opens the provider in a new window and shows the
   received groups and roles, the matching mappings, the resulting
   permission and what would happen to the local account. Nothing is
   signed in or created. Required when the client credentials cannot be
   checked (no service account).
3. Tick **Binding active** and save.

When the connection data of an active binding change and the check fails,
the page asks whether to keep the binding active or to deactivate it.

| Status | Meaning |
|---|---|
| Not set up | connection data incomplete |
| Saved, not active | complete but not activated |
| Active | sign-in through the provider is offered |
| Active – last check failed | the last check after a change failed |

## Permissions

Without a matching mapping there is no access. A mapping assigns
*Administrator*, *Operator* or *Viewer* to a group or role; the highest
matching permission applies. Groups can include their subgroups. Status:
*Linked* (found in the directory), *Name only* (entered by hand, not
checked), *Orphaned* (no longer found). Mappings entered by name are linked
when the directory has exactly one entry with that name.

## Directory

With **Read directory**, groups and roles are offered for selection, stay
linked when they are renamed, and accounts can be pre-created and checked.
**Synchronize directory** (next to the permissions) runs the comparison
now; **Automatic synchronization** repeats it at the set interval.

| Provider | Read access of the client |
|---|---|
| Keycloak | service account with `view-users`, `view-clients` (and `view-realm` for realm roles) of `realm-management` |
| Entra ID | Microsoft Graph application permissions `User.Read.All`, `GroupMember.Read.All`, `Application.Read.All` with admin consent |

In Entra ID, a token with too many groups (group overage) is completed from
the directory; without directory mode such a sign-in is refused.

## Accounts

- Accounts are linked by provider and subject (Entra: tenant and object
  ID), never by user name.
- **Create accounts at the first sign-in**: an account is created when a
  mapping matches; a taken user name gets a number appended.
- **Link existing accounts by e-mail address**: only with a verified
  address and exactly one matching local account.
- Name, e-mail address and permission of linked accounts are managed by the
  provider and are updated at every sign-in, during the session and at every
  synchronization.
- The **emergency administrator** is a local administrator that is never
  linked to the provider. It is set on installation and can be moved to
  another local administrator under *Settings → Users*.

### Pre-create accounts

**Pre-create accounts …** (directory mode) lists the members of all or of
selected mappings with name, user name, e-mail address, permission and
status: *New*, *Will be linked* (local account with the same verified
e-mail address, if linking by e-mail is on) or *Already exists*. Accounts
disabled at the provider are not listed. Selected accounts are created after
a confirmation; they carry the link to the provider at once and sign in
through it only.

### Orphaned accounts

An account of the provider is orphaned when it was deleted there (found by
the synchronization) or when no mapping matched any more at its last sign-in,
session check or synchronization. It loses access at once and is marked
*No access* under *Settings → Users*. Local accounts and the emergency
administrator are never orphaned. When the account is back in the directory
or matches again, the orphaned state ends.

**Check orphaned accounts …** lists them with reason, orphaned since and last
sign-in (directory mode: after a fresh synchronization); selected accounts
are deleted after a confirmation. **Delete orphaned accounts automatically**
(off by default) deletes accounts orphaned for the set number of days
without interruption, checked at every synchronization and at least daily.
Audit records keep the account name.

## Sessions and logout

- Sessions are checked at the provider regularly; a disabled account or a
  removed permission ends the session.
- **Maximum session duration** (advanced settings) limits a session
  regardless of activity.
- Back-channel logout (Keycloak, generic) and front-channel logout (Entra,
  generic) end sessions when the user signs out at the provider.
- **Also sign out at the provider** ends the provider session on logout
  (RP-initiated logout).

## Client secret from the environment

`APP_SSO_CLIENT_SECRET` (or `APP_SSO_CLIENT_SECRET_FILE`) takes precedence
over a secret stored in the settings. The settings page then shows that the
secret comes from the environment.

## Upgrading from versions before 0.23

Existing bindings keep working on their previous addresses
(`/api/v1/auth/oidc/…`). The settings page shows the new addresses; enter
them at the provider and click **Switch to the new addresses**.
