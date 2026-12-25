---
sidebar_position: 1
title: Introduction to the Arr Stack
description: What the Arr stack is, which tools it contains, and how a request becomes a file in your Jellyfin library.
tags: [arr, sonarr, radarr, automation, jellyfin]
---

# Introduction to the Arr Stack

The "Arr stack" is a group of small, single-purpose applications that automate a media library. You ask for a title, and the stack finds it, downloads it, renames it, files it in the right folder, and tells Jellyfin to scan it. It is built around **Sonarr** for TV series and **Radarr** for movies.

This page explains what each tool does, how they work together, and what to decide before you install them.

:::warning
These tools automate downloading. Only use sources and content that you have the right to access. What is legal depends on your country and on where the content comes from, and that responsibility is yours.
:::

## The problem it solves

Without automation, keeping a library up to date is manual work:

- You check every week whether a new episode was released.
- You search for the file, download it, and move it into the right folder.
- File names differ between releases, so you rename them by hand to make Jellyfin match them.
- You forget which seasons you already have, or download the same episode twice.
- Family members ask you to add something, and you are the bottleneck.

With the Arr stack:

- New episodes are found and downloaded as soon as they are released.
- Files are renamed and placed in a consistent folder layout.
- Quality is chosen by rules (a profile) instead of by hand.
- People request a title from a web page, and you only approve it, or not even that.
- Jellyfin is told about new files right away.

## The components

| Tool | Role |
| --- | --- |
| **Jellyfin** | The media server that plays the library. It is already installed (see [Install Jellyfin](../install-jellyfin.md)). |
| **Seerr** | A request page. People search for a title and click **Request**. It replaces Jellyseerr, which was deprecated in February 2026. |
| **Sonarr** | Manages TV series: tracks seasons and episodes, searches for new ones, and imports finished downloads. |
| **Radarr** | The same as Sonarr, but for movies. |
| **Prowlarr** | Holds your list of indexers (search sources) in one place and syncs it to Sonarr and Radarr. |
| **qBittorrent** | The download client that does the actual downloading and seeding. |
| **Bazarr** | Downloads subtitles for the titles that Sonarr and Radarr manage. |

Anime does not need a separate tool. Sonarr handles anime series and Radarr handles anime movies, with different settings (see [Anime and Seasons](./anime-setup.md)).

## How a request becomes a file

![Flowchart](img/media-automation-flowchart.png)

1. A user requests a title in Seerr.
2. Seerr sends the request to Sonarr or Radarr, with the right folder and quality profile.
3. Sonarr or Radarr asks Prowlarr to search every indexer, then picks the best release by the quality profile.
4. The release is sent to qBittorrent with a category (`sonarr` or `radarr`).
5. When the download finishes, Sonarr or Radarr **imports** it: it renames the file and links it into the library folder.
6. Sonarr or Radarr tells Jellyfin to scan, and the title appears.
7. Bazarr sees the new file and searches for subtitles in your language.

## Key concepts

- **Indexer**: a search source that lists available releases. Prowlarr manages them for all apps.
- **Download client**: the program that downloads the file. Here it is qBittorrent.
- **Quality profile**: a ranked list of acceptable qualities (for example 1080p over 720p) that decides which release is chosen and when to upgrade.
- **Custom format**: an extra rule with a score, for example to prefer releases with certain audio or to avoid others.
- **Root folder**: the library folder where a title is stored, such as `/data/Video/Anime/Anime Series`.
- **Category**: a label on a torrent in qBittorrent, so each app only sees its own downloads.
- **Import**: moving a finished download into the library with a clean name.
- **Hardlink**: a second name for the same file on disk. See below.
- **Monitored**: only monitored episodes and movies are searched for.

## Why hardlinks matter

A torrent should keep **seeding** after it finishes, but the library needs a clean copy with a proper name. Copying the file would use double the storage. A **hardlink** gives the same physical file two names: one in `downloads/` (for seeding) and one in `Video/` (for Jellyfin). The data exists once on disk. Deleting one name leaves the other intact.

Hardlinks only work when both names are on the **same filesystem and the same mount**, and when every container sees them through the same path. This is why the install guide mounts `/mnt/jellyfin` once, as `/data`, in every container. If you ignore this, imports silently fall back to copying and the disk fills up twice as fast.

## How does it compare to other approaches?

| Approach | Notes |
| --- | --- |
| **Arr stack** | Fully automatic and rule-based. Several containers to configure, but each tool is simple and replaceable. |
| **Manual download and rename** | No setup, but every title is hand work, and file names rarely match what Jellyfin expects. |
| **Streaming services** | No storage and no setup, but you only rent access and titles come and go. |
| **Single all-in-one apps** | Fewer parts, but less flexible and less widely documented than the Arr tools. |

**When it is a good fit**

- You already run Jellyfin and want new episodes without checking every week.
- Several people ask for titles and you want a request page instead of chat messages.
- You want one consistent folder layout and naming scheme.

**When it might not be the right fit**

- If your library is small and rarely changes, the setup effort is not worth it.
- If you cannot run several containers on a server with enough storage, start with just Sonarr and Radarr.

## Deployment overview

- **One compose file** runs all tools in `/opt/arr`, so containers reach each other by name (`sonarr`, `radarr`, `qbittorrent`).
- **One storage mount** (`/mnt/jellyfin`) is mounted as `/data` in qBittorrent, Sonarr, Radarr, and Bazarr.
- **Jellyfin runs separately**, on its own VM in this documentation, so Seerr and the Arr apps reach it by IP address.
- **Only Seerr is published** through the reverse proxy. Sonarr, Radarr, Prowlarr, qBittorrent, and Bazarr stay on the local network or behind a VPN.

:::warning
Sonarr, Radarr, Prowlarr, and qBittorrent hold API keys and download credentials, so never expose them to the internet without authentication. Set **Authentication** to **Forms** with **Required for all** in each app, or keep them reachable only from your LAN or VPN.
:::

## What's next

The following pages build the stack step by step:

1. [Install the Arr Stack](./install-arr-stack.md): folders, Docker Compose, and the first start.
2. [qBittorrent and Prowlarr](./configure-qbittorrent-prowlarr.md): downloads and indexers.
3. [Sonarr and Radarr](./configure-sonarr-radarr.md): libraries, naming, and Jellyfin integration.
4. [Seerr](./seerr.md): the request page and the public domain.
5. [Subtitles with Bazarr](./bazarr-subtitles.md): automatic subtitles in your language.
6. [Anime and Seasons](./anime-setup.md): anime settings, season mismatches, and importing an existing library.
7. [Troubleshooting](./troubleshooting.md): common errors and fixes.