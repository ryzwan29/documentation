---
sidebar_position: 1
title: Introduction to Jellyfin
description: What Jellyfin is, what problems it solves, and how it compares to other media servers.
tags: [jellyfin, media-server, self-hosted]
---

# Introduction to Jellyfin

Jellyfin is a free, open-source, self-hosted **media server**. It organizes your movies, TV series, anime, music, and photos into a library with posters, descriptions, and subtitles, and streams them to any device you own. It is a private alternative to Netflix or Plex, running on infrastructure that you control.

This page explains what Jellyfin is, what problems it solves, its main features and concepts, and how it compares to other solutions.

## What is Jellyfin?

Jellyfin scans folders of video files, matches each file to online metadata, and presents the result as a browsable library. When you press play, the server sends the video to your device, converting it on the fly when the device cannot play the original format.

Some quick facts:

- Open source, licensed under GPL-2.0.
- Started in 2018 as a fork of Emby, after Emby moved to a closed-source model.
- Written mainly in C# on .NET, with a web interface and clients for most platforms.
- No account with the vendor, no telemetry, and no paid tier. Every feature is included.
- Self-hosted: you run it yourself (VM, container, or bare metal) and the media stays on your own storage.
- Extensible through plugins, for example SSO, extra metadata sources, and Trakt sync.

## The problem it solves

Without a media server, a growing collection becomes hard to use:

- Files sit in folders with inconsistent names, and finding something to watch means browsing a file manager.
- Each device needs its own copy, or you copy files around on USB drives.
- A TV or phone may not support the codec or container of a file, so it simply does not play.
- Subtitles and audio tracks have to be picked by hand every time.
- Nobody remembers which episode of a series they watched last.

Putting Jellyfin in the middle changes this:

- The library is organized with posters, plot summaries, cast, and season and episode lists.
- Every device streams from one central copy.
- The server transcodes when needed, so one file plays on a phone, a TV, or a browser.
- Audio and subtitle preferences are remembered per user.
- Each user has their own watch history, continue-watching list, and permissions.

## Core features

| Feature | What it does |
| --- | --- |
| **Libraries** | Movies, TV shows, music, books, photos, and home videos, each with its own metadata rules. |
| **Metadata and artwork** | Fetches posters, descriptions, and cast from online providers (TMDB, TVDB, and others) and stores them with the library. |
| **Streaming and transcoding** | Direct play when the client supports the file, otherwise transcoding with CPU or hardware acceleration (VAAPI, Quick Sync, NVENC). |
| **Subtitles** | Embedded tracks, external `.srt` files next to the video, and a subtitle search plugin. |
| **Multi-user** | Separate accounts with their own watch state, library access, and parental controls. |
| **Clients** | Web, Android, Android TV, iOS, Roku, Kodi, and many more. |
| **Live TV and DVR** | Optional, with a tuner or IPTV source. |
| **Plugins** | SSO, Trakt, extra metadata, and more, installed from a catalog. |
| **API** | A REST API and API keys for scripts, dashboards, and automation tools. |

## Key concepts

- **Server**: the Jellyfin application that scans, serves, and transcodes the media.
- **Library**: a collection of folders of one content type, such as Movies or Shows. The content type decides how files are matched.
- **Metadata**: titles, posters, descriptions, and episode lists downloaded from online providers.
- **Direct play**: the client plays the file as it is. This is the cheapest option for the server.
- **Transcoding**: the server converts video or audio to a format the client can play. This uses CPU or GPU.
- **User**: an account with its own watch history and library permissions.
- **API key**: a token that lets another application, such as Sonarr or a monitoring exporter, talk to Jellyfin.
- **Plugin**: an extension installed from the catalog, for example the SSO plugin.
- **Quick Connect**: a short code that signs a new device in using a session that is already logged in.

## How playback works

This is a simplified view of what happens when you press play.

1. The client asks the server for the file and reports which formats it can play.
2. The server compares the codecs and container of the file with what the client supports.
3. If everything is supported, the server streams the file as it is (direct play).
4. If something is not supported, the server starts a transcode and streams the converted result.
5. The server records your position, so the item shows up in **Continue Watching** on every device.

Direct play is the goal. Choosing a client that supports your usual formats, and keeping files in common codecs such as H.264 and AAC, keeps the server load low.

## How does it compare to other solutions?

There is no single best choice. It depends on how much you value openness, polish, and cost.

| Solution | Type | Notes |
| --- | --- | --- |
| **Jellyfin** | Open source, self-hosted | Fully free, no account, no paid tier. Hardware transcoding included. Client apps are less polished than commercial ones. |
| **Plex** | Commercial, self-hosted server | Very polished apps and a large ecosystem. Some features (remote streaming on some clients, hardware transcoding) need a paid pass, and an account with the vendor is required. |
| **Emby** | Commercial, source-available | The project Jellyfin forked from. Some features need Emby Premiere. |
| **Kodi** | Open source, local player | Excellent as a player on a single device, but it is not a streaming server by itself. |
| **Netflix, Disney+, and others** | Commercial SaaS | Huge catalogs, but you only rent access and titles come and go. |
| **Synology Video Station / NAS vendor apps** | NAS vendor software | Convenient if you already own the hardware, but tied to that vendor. |

**When Jellyfin is a good fit**

- You have your own media collection and want one private place to watch it.
- You want no subscription, no account, and no telemetry.
- You want SSO with an identity system you already run, such as Keycloak.
- You enjoy automating the library with tools such as Sonarr and Radarr.

**When it might not be the right fit**

- If you do not want to operate a server, a streaming service or a managed option is easier.
- If you want the most polished client apps on every platform, a commercial server may feel smoother.
- If your clients cannot direct play your files and you have no hardware transcoding, playback can stutter.

## Common use cases

- **Family media server**: one library for the household, with a separate profile per person.
- **Anime and TV collection**: series with seasons and episodes, subtitles, and multiple audio tracks.
- **Home movie archive**: personal videos and photos, available on every device.
- **Automated library**: new episodes and movies arrive automatically through the [Arr stack](./arr-stack/introduction.md).
- **Centralized login**: connect Jellyfin to Keycloak so the same account works across your tools.

## Deployment overview

Jellyfin is a single application, so it can be run in several ways:

- **Container**: the official `jellyfin/jellyfin` Docker image. This is the approach used in this documentation.
- **Package**: native packages for Debian, Ubuntu, Fedora, and Windows or macOS installers.
- **Kubernetes**: via community Helm charts.
- **Storage**: local disk, NFS, SMB, or iSCSI. The server only needs read access to the media folders.
- **Transcoding**: CPU only for light use, or pass a GPU (`/dev/dri`) to the container for hardware acceleration.
- **Reverse proxy**: put Nginx Proxy Manager, Traefik, or Caddy in front of it for HTTPS.

:::warning
Jellyfin has its own accounts and can be exposed to the internet, so treat it like any other public service. Use HTTPS, strong passwords for every user, keep the server updated, and do not expose the admin dashboard more widely than needed.
:::

## What's next

The following pages in this section walk through installing Jellyfin, signing in with Google through Keycloak, and building the Arr stack that fills the library automatically.