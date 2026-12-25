---
sidebar_position: 4
title: Sonarr and Radarr
description: Configure root folders, naming, the qBittorrent download client, and the Jellyfin connection in Sonarr and Radarr.
tags: [arr, sonarr, radarr, jellyfin]
---

# Sonarr and Radarr

This guide configures Sonarr (TV series and anime series) and Radarr (movies). The two apps have almost the same settings, so the steps are written once and the differences are listed per app. By the end a request ends up as a correctly named file in the Jellyfin library.

## Prerequisites

- The stack is running (see [Install the Arr Stack](./install-arr-stack.md)).
- qBittorrent has the `sonarr` and `radarr` categories (see [qBittorrent and Prowlarr](./configure-qbittorrent-prowlarr.md)).
- Prowlarr has at least one indexer.
- A Jellyfin API key. Create one in Jellyfin under **Dashboard → API Keys**.

Open Sonarr on `http://<arr-server-ip>:8989` and Radarr on `http://<arr-server-ip>:7878`. Where a step says "Sonarr" the same page exists in Radarr, unless noted.

:::tip
Click **Show Advanced** at the top of a settings page if a field from this guide is missing. Several options are hidden until then.
:::

## Secure the app and get the API key

1. Go to **Settings → General → Security**.
2. Set **Authentication** to `Forms` and **Authentication Required** to `Enabled for all`, and create a username and password.
3. Copy the **API Key**. Prowlarr and Seerr need it.

## Set the root folders

Go to **Settings → Media Management → Root Folders → Add Root Folder**. The paths are the ones the container sees, so they start with `/data`, not `/mnt/jellyfin`.

Sonarr:

| Root folder | Use |
| --- | --- |
| `/data/Video/Movie/Series` | TV series |
| `/data/Video/Anime/Anime Series` | Anime series |

Radarr:

| Root folder | Use |
| --- | --- |
| `/data/Video/Movie/Movies` | Movies |
| `/data/Video/Anime/Anime Movies` | Anime movies |

## Set up media management

On the same page, review these options:

| Option | Value |
| --- | --- |
| Rename Episodes (Sonarr) / Rename Movies (Radarr) | **On** |
| Replace Illegal Characters | **On** |
| Use Hardlinks instead of Copy | **On** |
| Import Extra Files | Off, unless you want extra files next to the video |

If you turn **Rename** off, files keep the long release names and Jellyfin matches them badly.

### Episode naming (Sonarr)

Under **Episode Naming**, use the same format for all three episode types:

```
{Series CleanTitleWithoutYear} - S{season:00}E{episode:00}
```

Set the folder formats:

| Field | Value | Result |
| --- | --- | --- |
| Series Folder Format | `{Series TitleYear}` | `Classroom of the Elite (2017)` |
| Season Folder Format | `Season {season:00}` | `Season 01`, `Season 02`, and so on |
| Specials Folder Format | `Season 00` | `Season 00` |

A finished episode ends up as:

```
Anime Series/
└── Classroom of the Elite (2017)/
    └── Season 04/
        └── Classroom of the Elite - S04E01.mkv
```

:::info
`{Series Title}` would add the year a second time for titles that already include it in the metadata, which produces names such as `Name (2026) - S01E01`. `{Series CleanTitleWithoutYear}` avoids that. The folder keeps the year through `{Series TitleYear}`.
:::

Season folders must be enabled when you add a series (the **Season Folder** option), otherwise all episodes land directly in the series folder.

The naming rules apply to **new imports only**. For files that are already in the library, use **Preview Rename** on the series page.

## Add the download client

Go to **Settings → Download Clients → + → qBittorrent**.

| Field | Value |
| --- | --- |
| Name | `qBittorrent` |
| Host | `qbittorrent` |
| Port | `8080` |
| Use SSL | Off |
| Username / Password | the qBittorrent credentials |
| Category | `sonarr` (in Sonarr) or `radarr` (in Radarr) |

Click **Test**, then **Save**.

Then, at the bottom of **Settings → Download Clients**, under **Completed Download Handling**, turn **Remove Completed** on if you want the apps to remove finished torrents from qBittorrent once seeding limits are reached. The files in the library stay, because they are hardlinks.

## Quality profiles

Go to **Settings → Profiles**. The default profiles (for example `HD-1080p`) are fine to start. Later you can create a separate profile for anime and add **custom formats** with scores to prefer certain releases. The [TRaSH Guides](https://trash-guides.info/) publish ready-made profiles and custom formats that you can import.

## Connect to Jellyfin

Library folders on NFS or iSCSI mounts often do not notify Jellyfin about new files. Let Sonarr and Radarr tell it directly.

Go to **Settings → Connect → + → Emby / Jellyfin**:

| Field | Value |
| --- | --- |
| Name | `Jellyfin` |
| Notification Triggers | `On Import`, `On Upgrade`, `On Rename`, `On Series Delete` / `On Movie Delete` |
| Host | the IP address of the Jellyfin server |
| Port | `8096` |
| Use SSL | Off |
| API Key | the Jellyfin API key |
| Update Library | **On** |

Use the **IP address** of Jellyfin, not its public domain. The Jellyfin server is a different VM, so the container name does not work, and the direct address is faster than going through the reverse proxy.

## Test the whole flow

1. In Radarr, click **Add New**, search for a movie, choose the root folder and quality profile, and keep **Start search for missing movie** on.
2. Open **Activity → Queue**. The release should appear and then show as downloading in qBittorrent.
3. When the download finishes, the item shows `Importing` and then disappears from the queue.
4. Check **Activity → History** for an `Imported` event.
5. Check that it is a hardlink. The first column is the inode number and it must be the same for both names:

```bash
ls -li /mnt/jellyfin/downloads/radarr/<torrent-folder>/ "/mnt/jellyfin/Video/Movie/Movies/<movie-folder>/"
```

6. Open Jellyfin. The movie appears without a manual scan.

If the inode numbers differ, the import copied the file instead of linking it. See the troubleshooting table.

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| `No files found are eligible for import` | The path qBittorrent reports does not exist for Sonarr or Radarr. Both must mount `/mnt/jellyfin` as `/data`, and qBittorrent's save path must start with `/data/downloads`. |
| Import keeps failing with a permission error | `/mnt/jellyfin/downloads` or the library is not writable by UID `1000`. Run `sudo chown -R 1000:1000 /mnt/jellyfin/downloads`. |
| Files are copied instead of hardlinked | `downloads` and `Video` are on different filesystems, or **Use Hardlinks instead of Copy** is off. Check with `df`. |
| A release is rejected | Open **Activity → Queue** and hover the warning icon, or use **Interactive Search** to see why (quality, size, language, or score). |
| Nothing is found for a title | No indexer has it, or Prowlarr is not synced. Check **Settings → Indexers**. |
| A title appears in Jellyfin only after a manual scan | The Jellyfin connection is missing or **Update Library** is off. |
| Names still contain the release name | **Rename** is off, or the title was imported before you set the naming. Use **Preview Rename**. |

## What's next

Continue with [Seerr](./seerr.md) to add the request page.