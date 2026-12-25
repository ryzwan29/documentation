---
sidebar_position: 6
title: Seerr Google Login (Keycloak SSO)
description: Add "Login with Google" to Seerr with OpenID Connect and Keycloak, so users who sign in to Jellyfin through SSO can also request titles.
tags: [arr, seerr, keycloak, sso, jellyfin]
---

# Seerr Google Login (Keycloak SSO)

This guide connects Seerr to Keycloak with OpenID Connect (OIDC), so users sign in with their Google account. Seerr never talks to Google directly: it talks to Keycloak, and Keycloak handles Google as an identity provider.

```
Seerr  ->  Keycloak (realm: homelab)  ->  Google
```

## Why Seerr needs its own SSO

If Jellyfin users sign in through the [Jellyfin SSO plugin](../jellyfin-google-keycloak.md), they have no Jellyfin password. Seerr's **Jellyfin sign-in** asks for exactly that password, so those users cannot sign in to Seerr with it. Adding OIDC to Seerr lets the same people use the same Google login on the request page.

:::warning
OIDC is **not** in the stable Seerr image yet. At the time of writing (November 2026), Seerr `3.5.2` has no OpenID Connect option, and the `settings.json` block in this guide is ignored by it. This guide uses the `preview-new-oidc` image, which is experimental. Back up the Seerr config before you switch, and expect rough edges. When OIDC ships in a stable release, switch back to the stable tag.
:::

## Prerequisites

Complete these guides first. The Keycloak ones are done once for the whole realm, not per application.

| Guide | What it gives you |
| --- | --- |
| [Install Keycloak](../../keycloak/install-keycloak.md) | A running Keycloak at `https://auth.rizwan.my.id`. |
| [Realm, Groups and Users](../../keycloak/realm-groups-users.md) | The `homelab` realm and users with a **local password** and the same **email** as their Google account. |
| [Google Identity Provider](../../keycloak/google-identity-provider.md) | The `google` identity provider in the realm. |
| [Account Linking](../../keycloak/account-linking.md) | The flow that links a Google login to the local user. |
| [Seerr](./seerr.md) | Seerr running and published at `https://req-movie.rizwan.my.id`. |

You also need the Seerr **administrator** account, and shell access to the arr server.

## Create the Keycloak client

Create the client as described in [Create an OIDC Client](../../keycloak/create-oidc-client.md), using these values.

| Field | Value |
| --- | --- |
| Client ID | `seerr` |
| Client authentication | `On` |
| Standard flow | `On` |
| Direct access grants | `Off` |
| Root URL | `https://req-movie.rizwan.my.id` |
| Home URL | `https://req-movie.rizwan.my.id` |
| Valid redirect URIs | `https://req-movie.rizwan.my.id/login?provider=keycloak&callback=true` |
| Valid post logout redirect URIs | `https://req-movie.rizwan.my.id/*` |
| Web origins | `https://req-movie.rizwan.my.id` |

The word `keycloak` in the redirect URI is the **slug** of the provider. It must be identical to the `slug` that you set in Seerr later.

Open the **Credentials** tab and copy the **Client secret**. Copy it exactly, without a space or a line break at the end.

:::tip
Seerr only needs the standard scopes `openid`, `profile`, and `email`. You do not need to add the `groups` scope that the Jellyfin client uses.
:::

## Switch Seerr to the preview image

Back up the Seerr config first. The preview build can change the database in ways that the stable build cannot read.

```bash
cd /opt/arr
docker compose stop seerr
sudo cp -a ./data/seerr ./data/seerr.bak
```

Open `/opt/arr/docker-compose.yml` and change the Seerr image. Keep the old line as a comment so you can switch back.

```yaml
  seerr:
#    image: ghcr.io/seerr-team/seerr:latest
    image: seerr/seerr:preview-new-oidc
    init: true
    container_name: seerr
    environment:
      - TZ=Asia/Jakarta
      - PORT=5055
      - LOG_LEVEL=debug
    volumes:
      - ./data/seerr:/app/config
    ports:
      - "5055:5055"
    healthcheck:
      test: wget --no-verbose --tries=1 --spider http://localhost:5055/api/v1/settings/public || exit 1
      start_period: 20s
      timeout: 3s
      interval: 15s
      retries: 3
    restart: unless-stopped
```

`LOG_LEVEL=debug` is optional. It prints more detail about failed logins, which helps while you test. Remove it when the login works.

Pull the image and start Seerr once, so it creates its files and migrates the config:

```bash
docker compose pull seerr
docker compose up -d seerr
docker compose logs seerr | tail -20
```

The log should show a `develop-...` version and `Server ready on port 5055`. Then stop Seerr again, because you edit `settings.json` while it is stopped:

```bash
docker compose stop seerr
```

## Trust the reverse proxy

Seerr is behind Nginx Proxy Manager and sees plain HTTP. Without proxy support it builds an `http://` redirect URI, and Keycloak rejects it. Start Seerr, sign in with your local or Jellyfin administrator account, and set two things:

1. **Settings → Network → Enable Proxy Support**: On.
2. **Settings → General → Application URL**: `https://req-movie.rizwan.my.id`.

Save, and stop Seerr again before the next step.

## Add the provider

Open the settings file:

```bash
sudo nano /opt/arr/data/seerr/settings.json
```

Add an `oidc` block as a new top-level key, next to the other blocks such as `network` and `migrations`. Put a comma after the block above it, and keep the final closing brace of the file.

```json
  "migrations": [
    "0007_migrate_arr_tags",
    "0008_migrate_blacklist_to_blocklist"
  ],
  "oidc": {
    "providers": [
      {
        "slug": "keycloak",
        "name": "Login with Google",
        "issuerUrl": "https://auth.rizwan.my.id/realms/homelab",
        "clientId": "seerr",
        "clientSecret": "<client-secret>",
        "newUserLogin": true
      }
    ]
  }
}
```

| Field | Value |
| --- | --- |
| `slug` | `keycloak`. Part of the redirect URI. It must match the Keycloak client. |
| `name` | The text on the login button. |
| `issuerUrl` | The realm URL. Seerr adds `/.well-known/openid-configuration` itself. |
| `clientId` | The Keycloak client ID, `seerr`. |
| `clientSecret` | The secret from the **Credentials** tab. |
| `newUserLogin` | `true` creates a Seerr account on the first login. `false` only lets users who are already linked sign in. |

:::warning
A missing comma or brace stops Seerr from starting, with `SyntaxError: Expected ',' or '}' after property value in JSON` in the log. Check the file before you start the container:

```bash
jq . /opt/arr/data/seerr/settings.json > /dev/null && echo ok
```

Edit the file only while Seerr is stopped. Seerr rewrites `settings.json` while it runs and can overwrite your change.
:::

Start Seerr:

```bash
cd /opt/arr
docker compose up -d seerr
```

## Check that Seerr reads the provider

Seerr lists its OIDC providers on a public endpoint. Open this address in a browser:

```
https://req-movie.rizwan.my.id/api/v1/settings/public
```

The response must contain the provider:

```json
"openIdProviders": [
  {
    "slug": "keycloak",
    "name": "Login with Google"
  }
]
```

If `openIdProviders` is missing, Seerr is not reading the block. See [Troubleshooting](#troubleshooting).

## Link the administrator account

Link your own account before other people sign in, so Seerr does not create a second account for you.

1. Sign in with the existing administrator account.
2. Open **Profile → Settings → Linked Accounts**.
3. Click **Link Account** and choose **Login with Google**.
4. Sign in on Keycloak. The account now shows as linked.

Other existing Seerr users can do the same. Users who have no Seerr account yet do not need this step, because `newUserLogin` creates it.

## Set permissions before others log in

With `newUserLogin` on, everyone who can sign in to Keycloak gets a Seerr account with the **Default Permissions**. Set them first, under **Settings → Users**, as described in [Permissions for users](./seerr.md#permissions-for-users). For a normal request-only user, give **Request** and leave out **Manage Requests**, **Manage Users**, and **Admin**.

:::tip
**Auto-Approve** sends a request straight to Sonarr or Radarr, and qBittorrent starts downloading without anyone looking at it. A request for a long series can use a lot of disk space. If you are not sure, give **Auto-Approve Movies** only, or set a request limit under **Settings → Users**.
:::

## Test the login

1. Open `https://req-movie.rizwan.my.id` in a private window.
2. Click **Login with Google**.
3. On the Keycloak page, choose Google and sign in.
4. On the first login, Keycloak may ask for the **local password** of the user to link the Google account (see [Account Linking](../../keycloak/account-linking.md)). Later logins skip this.
5. You are redirected back to Seerr and signed in. A new user appears under **Settings → Users**.

Do not log out of the administrator session until a second account has signed in successfully.

## Optional: close the old login methods

When SSO works for everyone, you can switch off the paths that no longer help. Go to **Settings → Users**:

- Turn off **Enable New Jellyfin Sign-In**, so people are not created through the Jellyfin password form.
- Keep **Enable Local Sign-In** on for the administrator. It is your way in if Keycloak is down.

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| No **Login with Google** button, and `openIdProviders` is missing | You are still on the stable image, which ignores the block, or the block is not inside the root object of `settings.json`. Check with `docker compose ps` that the image is `seerr/seerr:preview-new-oidc`, and validate the file with `jq`. |
| Seerr does not start, and the log shows `SyntaxError` | A missing comma or closing brace in `settings.json`. Run `jq .` on the file and fix the line it reports. |
| `Invalid parameter: redirect_uri` on the Keycloak page | The redirect URI that Seerr sends is not in the client. Read the `redirect_uri` parameter in the browser address bar and compare it with the Keycloak client. The usual causes are `http://` instead of `https://` (turn on **Enable Proxy Support** and set **Application URL**), or a `slug` that is not the same as in the URI. |
| `Authorization with Login with Google failed`, and the log shows `server responded with an error in the response body` | Keycloak refused the token request. The most common cause is a wrong **client secret**. Copy it again from the **Credentials** tab, and check that **Client authentication** is On. For the exact reason, enable **Save events** in Keycloak (Realm settings → Events) and read the error in **Events**. |
| Login works but Seerr created a second account | The account was not linked first. Delete the extra user in **Settings → Users**, then link the account under **Profile → Settings → Linked Accounts**. |
| A new user has more rights than expected | **Default Permissions** only apply to new users and were changed after the account was created. Edit the user under **Users → (user) → Permissions**. |

## What's next

Continue with [Subtitles with Bazarr](./bazarr-subtitles.md).