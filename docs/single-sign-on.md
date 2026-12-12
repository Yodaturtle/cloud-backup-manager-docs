# Single sign-on

Cloud Backup Manager signs users in through an identity provider with
OpenID Connect (authorization code flow with PKCE). Three provider profiles
are available under *Settings → Single sign-on*:

| Profile | Input | Notes |
|---|---|---|
| Keycloak | server address and realm | groups (full paths), client roles and realm roles; optional directory access |
| Microsoft Entra ID | directory (tenant) ID | single tenant only; groups by object ID, app roles |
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
matching permission applies. Groups can include their subgroups. With
directory access (Keycloak: service account with `query-groups` or
`view-users` and `view-clients`, `view-realm` for realm roles), groups and
roles are offered for selection and stay linked when they are renamed.
Status: *Linked* (found at the provider), *Name only* (entered by hand, not
checked), *Orphaned* (no longer found).

## Accounts

- Accounts are linked by provider and subject (Entra: tenant and object
  ID), never by user name.
- **Create accounts at the first sign-in**: an account is created when a
  mapping matches; a taken user name gets a number appended.
- **Link existing accounts by e-mail address**: only with a verified
  address and exactly one matching local account.
- Name, e-mail address and permission of linked accounts are managed by the
  provider and are updated at every sign-in and during the session.
- The **emergency administrator** is a local administrator that is never
  linked to the provider. It is set on installation and can be moved to
  another local administrator under *Settings → Users*.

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
