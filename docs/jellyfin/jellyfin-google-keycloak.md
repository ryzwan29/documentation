---
sidebar_position: 3
title: Jellyfin Google Login (Keycloak SSO)
description: Add "Login with Google" to Jellyfin using the SSO-Auth plugin and Keycloak as the OpenID Connect provider.
tags: [jellyfin, keycloak, sso]
---

# Jellyfin Google Login (Keycloak SSO)

This guide connects Jellyfin to Keycloak with the **SSO-Auth** plugin, so users sign in with their Google account. Jellyfin never talks to Google directly: it talks to Keycloak (OIDC), and Keycloak handles Google as an identity provider.

```
Jellyfin  ->  Keycloak (realm: homelab)  ->  Google
```

:::info
Jellyfin has no built-in OpenID Connect support, so this uses a community plugin. The plugin works in the Jellyfin **web interface** and in clients that support Quick Connect. Native apps that only show a username and password form cannot start the SSO flow by themselves, so sign in once in the web interface and use **Quick Connect** to authorize them.
:::

## Prerequisites

Complete these guides first. Each one is done once for the whole realm, not per application.

| Guide | What it gives you |
| --- | --- |
| [Install Keycloak](../keycloak/install-keycloak.md) | A running Keycloak at `https://auth.rizwan.my.id`. |
| [Realm, Groups and Users](../keycloak/realm-groups-users.md) | The `homelab` realm, groups, and local users with a **local password** and the same **email** as their Google account. |
| [Google Identity Provider](../keycloak/google-identity-provider.md) | The `google` identity provider in the realm. |
| [Account Linking](../keycloak/account-linking.md) | The `first-broker-login-homelab` flow, so a Google login links to the local user. |
| [Groups Client Scope](../keycloak/groups-client-scope.md) | The `groups` client scope and mapper. |

You also need Jellyfin installed and reachable at `https://movie.rizwan.my.id` (see [Install Jellyfin](./install-jellyfin.md)), and an admin account that can open the Jellyfin dashboard.

## Create the Keycloak client

Create the client as described in [Create an OIDC Client](../keycloak/create-oidc-client.md), using these values. The provider name in the redirect URIs (`keycloak`) must match the **provider name** that you enter in the plugin later.

| Field | Value |
| --- | --- |
| Client ID | `jellyfin` |
| Client authentication | `On` |
| Standard flow | `On` |
| Direct access grants | `Off` |
| Root URL | `https://movie.rizwan.my.id` |
| Home URL | `https://movie.rizwan.my.id` |
| Valid redirect URIs | `https://movie.rizwan.my.id/sso/OID/redirect/keycloak` and `https://movie.rizwan.my.id/sso/OID/r/keycloak` |
| Valid post logout redirect URIs | `https://movie.rizwan.my.id/*` |
| Web origins | `https://movie.rizwan.my.id` |

Then copy the **Client secret** from the **Credentials** tab, and assign the `groups` scope to the client as **Default**.

:::tip
The plugin documentation asks you to add **both** the `/redirect/` and the `/r/` paths. Add both so the login works from every client. If you use the Jellyfin Android app, also add `org.jellyfin.mobile://login-callback` as a redirect URI.
:::

## Install the SSO-Auth plugin

1. Open **Dashboard → Plugins → Repositories** and click **+**.
2. Fill in the repository:
   - **Repository Name**: `Jellyfin SSO`
   - **Repository URL**:

```
https://raw.githubusercontent.com/9p4/jellyfin-plugin-sso/manifest-release/manifest.json
```

3. Open **Dashboard → Plugins → Catalog**, find **SSO Authentication**, and install the newest version.
4. Restart Jellyfin so the plugin loads:

```bash
cd /opt/jellyfin
docker compose restart jellyfin
```

:::warning
The catalog only lists plugin versions that are built for your Jellyfin version. If the plugin does not appear, check the project's releases page for a build that matches your server version before upgrading Jellyfin.
:::

## Register the provider

Open **Dashboard → Plugins → SSO-Auth** and add a new provider with these values. Field labels can differ slightly between plugin versions.

| Field | Value |
| --- | --- |
| Name of the OID Provider | `keycloak` |
| OID Endpoint | `https://auth.rizwan.my.id/realms/homelab` |
| OpenID Client ID | `jellyfin` |
| OID Secret | the client secret from Keycloak |
| Enabled | On |
| Enable Authorization by Plugin | On |
| Enable All Folders | On, or pick the libraries users may see |
| Roles | leave empty to allow every authenticated user, or list allowed Keycloak groups |
| Admin Roles | `/family-groups/admin` |
| Role Claim | `groups` |
| Request Additional Scopes | `groups` |
| Scheme Override | `https` |

What the important fields do:

| Field | Purpose |
| --- | --- |
| Name of the OID Provider | Becomes part of the URLs (`/sso/OID/redirect/keycloak`). It must match the Keycloak redirect URIs. |
| OID Endpoint | The realm URL. The plugin adds `/.well-known/openid-configuration` itself. |
| Role Claim and Admin Roles | Users whose `groups` claim contains `admins` become Jellyfin administrators. |
| Scheme Override | Jellyfin sits behind a TLS reverse proxy and sees plain HTTP. This makes the plugin build `https://` redirect URLs. |

Click **Save**.

:::warning
With **Enable Authorization by Plugin** on, the plugin sets library access and the admin flag from the token each time a user signs in, so changes you make by hand on those users can be overwritten. Manage access through Keycloak groups instead.
:::

## Add the login button

Jellyfin's login page has no SSO button by default. Add one through the login disclaimer.

1. Open **Dashboard → General → Branding**.
2. Paste this into **Login disclaimer**:

```html
<form action="https://movie.rizwan.my.id/sso/OID/start/keycloak">
  <button class="raised block emby-button button-submit">
    Login with Google
  </button>
</form>
```

3. Save, then reload the login page.

## Test the login

1. Open `https://movie.rizwan.my.id` in a private window.
2. Click **Login with Google**.
3. On the Keycloak page, choose Google and sign in.
4. On the first login, Keycloak asks for the **local password** of the user to link the Google account (see [Account Linking](../keycloak/account-linking.md)). Later logins skip this.
5. You are redirected back to Jellyfin and the user is created automatically.

Then open **Dashboard → Users** and check that the new user exists, and that members of `admins` have administrator rights.

:::tip
Keep the local Jellyfin admin account as a break-glass login, and do not remove password login until SSO is stable. The normal login form still works next to the SSO button.
:::

## Sign in on TVs and apps

Apps that cannot start the SSO flow use **Quick Connect**:

1. Open the Jellyfin web interface, signed in through SSO.
2. Go to **Settings → Quick Connect** and keep the page open.
3. On the app, choose **Quick Connect** and enter the code it shows.

Quick Connect must be enabled by an administrator in **Dashboard → General**.

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| The SSO plugin is not in the catalog | The plugin build does not support your Jellyfin version, or the repository URL is wrong. Check the URL and the plugin releases page. |
| No login button on the login page | The login disclaimer was not saved, or the browser cached the page. Save again and hard refresh. |
| `Invalid parameter: redirect_uri` | The redirect URI in Keycloak must match `https://movie.rizwan.my.id/sso/OID/redirect/keycloak` exactly, including the provider name. |
| The redirect URL uses `http://` | Set **Scheme Override** to `https` in the provider settings. |
| `invalid_client` or unauthorized | Wrong client secret. Paste the secret again from the Keycloak **Credentials** tab. |
| Login works but the user is not an admin | The `groups` scope is not assigned to the client, or `Role Claim` and `Admin Roles` do not match your group names. Check the token as in [Groups Client Scope](../keycloak/groups-client-scope.md). |
| `Invalid username or password` on first Google login | The user has no local password in Keycloak, or the wrong one was entered. See [Account Linking](../keycloak/account-linking.md). |
| A user cannot see any library | **Enable All Folders** is off and no folder is selected, or the user is not in an allowed role. |
| The web login works but an app does not | Native apps need Quick Connect. See the section above. |

For details, read the Jellyfin log:

```bash
docker logs --tail 50 jellyfin
```