---
sidebar_position: 5
title: Seerr
description: Set up Seerr as the request page for Jellyfin, connect Sonarr and Radarr, fix anime seasons with the TVDB provider, and publish it behind Nginx Proxy Manager.
tags: [arr, seerr, jellyfin]
---

# Seerr

Seerr is the request page of the stack. Users search for a movie or series, click **Request**, and Seerr passes the request to Sonarr or Radarr. It also shows which titles are already in the Jellyfin library, so people do not request things that exist.

:::info
Seerr is the successor of Jellyseerr and Overseerr. Jellyseerr was deprecated on February 14, 2026 and no longer gets bug fixes or security updates. Its Jellyfin login also fails on newer Jellyfin versions. Always use Seerr for new installs, and follow the [Seerr migration guide](https://docs.seerr.dev/migration-guide/) if you are moving from Jellyseerr.
:::

## Prerequisites

- The stack is running with the `seerr` container (see [Install the Arr Stack](./install-arr-stack.md)).
- Sonarr and Radarr are configured and their API keys are at hand (see [Sonarr and Radarr](./configure-sonarr-radarr.md)).
- A Jellyfin **administrator** account.
- Optional, for the public domain: Nginx Proxy Manager and a hostname such as `request.rizwan.my.id`.

## Run the setup wizard

Open `http://<arr-server-ip>:5055` and choose **Use your Jellyfin account**.

### Connect to Jellyfin

| Field | Value |
| --- | --- |
| Jellyfin URL | the IP address of the Jellyfin server |
| Port | `8096` |
| Use SSL | Off |
| URL Base | leave empty |
| Email Address | your email address |
| Username / Password | the Jellyfin **administrator** account |

Use the IP address and port rather than the public domain. Seerr and Jellyfin are on different VMs, and a direct connection is faster and skips the reverse proxy and its access rules.

:::warning
The first account that signs in becomes the Seerr administrator, so use the Jellyfin admin account.
:::

### Sync the libraries

1. Click **Sync Libraries**. Your Jellyfin libraries appear.
2. **Switch on** every library that Seerr should check. If a library stays off, Seerr does not know what is in it and people can request titles that already exist.
3. Click **Start Scan** for a first full scan. It runs in the background.
4. Under **Jellyfin Settings**, set **External URL** to `https://movie.rizwan.my.id`. The **Play on Jellyfin** button then opens the public address instead of the LAN IP.

Leave the **API key** as generated, and leave **Forgot Password URL** empty unless you have your own reset page. Click **Save Changes**, then **Next**.

## Add Sonarr

Go to **Settings → Services → Add Sonarr Server**. Fill in the connection fields first and click **Test**. The profile and folder lists appear only after a successful test.

| Field | Value |
| --- | --- |
| Default Server | **On** |
| 4K Server | Off |
| Server Name | `Sonarr` |
| Hostname or IP Address | `sonarr` |
| Port | `8989` |
| Use SSL | Off |
| API Key | the Sonarr API key |
| URL Base | leave empty |

After the test, set the defaults:

| Field | Value |
| --- | --- |
| Quality Profile | `HD-1080p` or your own profile |
| Root Folder | `/data/Video/Movie/Series` |
| Series Type | `Standard` |
| Anime Quality Profile | your anime profile |
| Anime Root Folder | `/data/Video/Anime/Anime Series` |
| Anime Series Type | `Anime` |
| Season Folders | **On** |
| Monitor New Seasons | `All`, or `None` for manual control |
| External URL | leave empty |
| Enable Scan | Off (Seerr already reads the Jellyfin library) |
| Enable Automatic Search | **On** |
| Tag Requests | Off |

The anime fields are what send anime requests to the anime folder and give them absolute numbering. Without **Anime Series Type** set to `Anime`, anime is numbered the standard way and often fails to match releases.

## Add Radarr

Go to **Settings → Services → Add Radarr Server** and use the same procedure.

| Field | Value |
| --- | --- |
| Default Server | **On** |
| Server Name | `Radarr` |
| Hostname or IP Address | `radarr` |
| Port | `7878` |
| Use SSL | Off |
| API Key | the Radarr API key |
| Quality Profile | `HD-1080p` or your own profile |
| Root Folder | `/data/Video/Movie/Movies` |
| Minimum Availability | `Released` |
| Enable Scan | Off |
| Enable Automatic Search | **On** |

`Released` stops Radarr from grabbing a movie before a proper release exists. `In Cinemas` often finds low-quality recordings.

### Send anime movies and other folders to the right place

Radarr has no anime fields in Seerr, and a server has only one default root folder. There are two ways to handle the other folders:

- **Advanced request**: an administrator opens the request dialog's advanced options and picks the root folder (for example `/data/Video/Anime/Anime Movies`) per request.
- **A second Radarr server**: add the same Radarr again with a different name and root folder, for example `Radarr Anime` with `/data/Video/Anime/Anime Movies`, and set **Default Server** to Off. People then choose the server when they request. The same trick works for `Drama Indo` and `Animasi Indri`.

## Fix anime season problems with TVDB

Seerr reads its season and episode data from **TMDB** by default, while Sonarr uses **TVDB**. For anime the two often group episodes differently. TMDB may show one long season where TVDB has several, so you cannot request season 3 of a series that Sonarr already tracks as three seasons.

Seerr can use TVDB for series, which makes it consistent with Sonarr:

1. Open **Settings → Metadata Providers**.
2. Set the provider for **Series** and **Anime** to **TheTVDB**.
3. Save, then restart Seerr:

```bash
cd /opt/arr
docker compose restart seerr
```

4. Open the title again. The seasons now match Sonarr.

:::warning
This feature is marked experimental. If a title looks wrong, switch back to TMDB for it, or report it to the Seerr project. Requests that already exist are not changed, only how titles are shown from now on.
:::

## Permissions for users

Go to **Settings → Users**. **Default Permissions** only apply to **new** users, so edit existing users individually under **Users → (user) → Permissions**.

| Permission | What it allows |
| --- | --- |
| **Request** (or Request Movies, Request Series) | Submit requests. |
| **Auto-Approve** (or per type) | Requests go straight to Sonarr or Radarr without waiting for you. |
| **Advanced Requests** | Shows the destination server, quality profile, root folder, and tags in the request dialog. |
| **Manage Requests** | Approve and decline other people's requests. Requests of this user are auto-approved. |
| **Admin** and **Manage Users** | Full control. Do not give these to normal users. |

For a trusted family member who should be able to choose a folder, give **Request**, **Auto-Approve**, and **Advanced Requests**.

:::tip
Users with **Advanced Requests** can choose any quality profile, including very large ones such as Ultra-HD. Keep that permission for people you trust, or remove profiles you never want from Sonarr and Radarr.
:::

## Publish with Nginx Proxy Manager

Only Seerr needs a public address, because it is the page that users open. Create a proxy host:

| Field | Value |
| --- | --- |
| Domain Names | `request.rizwan.my.id` |
| Scheme | `http` |
| Forward Hostname / IP | IP of the arr server |
| Forward Port | `5055` |
| Websockets Support | **On** |
| Block Common Exploits | On |
| SSL | Request a certificate, enable **Force SSL** and **HTTP/2** |

Then open **Settings → General** in Seerr and set **Application URL** to `https://request.rizwan.my.id`, so links in notifications and emails are correct.

On the arr server, allow port `5055` only from the proxy (see the firewall section of [Install the Arr Stack](./install-arr-stack.md)). Sonarr, Radarr, Prowlarr, qBittorrent, and Bazarr stay private.

## Verify

1. Request a movie from the Seerr page.
2. In Radarr, open **Activity → Queue**. The release should appear.
3. When it finishes, the title shows up in Jellyfin and Seerr marks it **Available**.

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| Jellyfin login fails | You are on Jellyseerr with a newer Jellyfin. Move to Seerr. |
| **Sync Libraries** shows nothing | The signed-in account is not a Jellyfin administrator, or the Jellyfin URL is wrong. Test the address with `curl -I http://<jellyfin-ip>:8096/System/Info/Public` from the arr server. |
| **Test** fails for Sonarr or Radarr | Wrong hostname or API key. The hostnames are `sonarr` and `radarr` because Seerr shares the compose network. |
| The profile or folder lists are empty after a successful test | Sonarr or Radarr has no root folder or quality profile yet. Add them first. |
| An anime has only one season | Seerr is using TMDB. Switch the series provider to TVDB (above). |
| A title is requested twice | The library is not synced, or a library is switched off in the Jellyfin settings of Seerr. |
| A request stays pending | The user has no **Auto-Approve** permission. Approve it from **Requests**. |
| `Permission denied` on start | `./data/seerr` is not owned by UID `1000`. Run `sudo chown -R 1000:1000 /opt/arr/data/seerr`. |

## What's next

Continue with [Subtitles with Bazarr](./bazarr-subtitles.md).