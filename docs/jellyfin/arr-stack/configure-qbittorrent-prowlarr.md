---
sidebar_position: 3
title: qBittorrent and Prowlarr
description: Configure the download client with categories and save paths, then connect Prowlarr to Sonarr and Radarr.
tags: [arr, qbittorrent, prowlarr]
---

# qBittorrent and Prowlarr

This guide configures the two tools that sit at the edges of the stack: **qBittorrent**, which downloads the files, and **Prowlarr**, which holds the list of indexers and shares it with Sonarr and Radarr. Do these before Sonarr and Radarr, because they need both.

## Prerequisites

- The stack is running (see [Install the Arr Stack](./install-arr-stack.md)).
- You can open qBittorrent on port `8080` and Prowlarr on port `9696`.

## Configure qBittorrent

Open `http://<arr-server-ip>:8080` and log in as `admin` with the temporary password from `docker logs qbittorrent`.

### Change the password

Go to **Tools → Options → WebUI**, set a new username and password under **Authentication**, and click **Save**.

### Set the default save path

Go to **Tools → Options → Downloads** and set:

| Field | Value |
| --- | --- |
| Default Torrent Management Mode | `Automatic` |
| Default Save Path | `/data/downloads` |
| Keep incomplete torrents in | leave off |

:::info
The path is `/data/downloads` because that is how the container sees `/mnt/jellyfin/downloads`. Sonarr and Radarr mount the same `/mnt/jellyfin` as `/data`, so all three see the same path. Do not use a path that only qBittorrent knows about, or imports will fail.
:::

### Create the categories

Categories keep each app's downloads separate and decide where files are saved. In the left panel, right-click **Categories → Add category** and create two:

| Category | Save path |
| --- | --- |
| `sonarr` | `/data/downloads/sonarr` |
| `radarr` | `/data/downloads/radarr` |

### Seeding limits (optional)

Under **Tools → Options → BitTorrent**, set **Seeding Limits** (for example a ratio of `1.0`, or a number of minutes) and choose what happens when the limit is reached. Later, Sonarr and Radarr can remove finished torrents for you (see [Sonarr and Radarr](./configure-sonarr-radarr.md)).

:::warning
Some private trackers require a minimum ratio or seeding time. Never delete those torrents earlier than the tracker allows.
:::

## Configure Prowlarr

Open `http://<arr-server-ip>:9696`.

### Secure Prowlarr

Go to **Settings → General → Security**, set **Authentication** to `Forms` and **Authentication Required** to `Enabled for all`, and create a username and password. Copy the **API Key** from the same page. You will not need Prowlarr's own key for the connections below, but you will need the keys of Sonarr and Radarr.

### Add indexers

An **indexer** is a search source. Without at least one, Sonarr and Radarr cannot find anything.

1. Go to **Indexers → Add Indexer**.
2. Filter the list by **Protocol** (torrent or usenet), **Language**, and **Privacy**.
3. Pick an indexer, fill in its form, click **Test**, then **Save**.

| Privacy | What it means |
| --- | --- |
| Public | No account needed. Coverage and quality vary. |
| Semi-private | Free account or registration required. |
| Private | Invite or membership required, and usually a minimum seeding ratio. |

:::warning
Choose indexers that you are allowed to use and that offer content you have the right to access. This documentation does not recommend specific indexers.
:::

Use the same **Test** button on every indexer. A failing test usually means the site is blocked by Cloudflare, down, or needs a login.

### Connect Prowlarr to Sonarr and Radarr

Go to **Settings → Apps → +** and add each app. You need the API key of the target app, which is in its **Settings → General → Security** page. Set up Sonarr and Radarr first (see [Sonarr and Radarr](./configure-sonarr-radarr.md)) if you do not have the keys yet, then come back to this step.

For Sonarr:

| Field | Value |
| --- | --- |
| Name | `Sonarr` |
| Sync Level | `Full Sync` |
| Prowlarr Server | `http://prowlarr:9696` |
| Sonarr Server | `http://sonarr:8989` |
| API Key | the API key of Sonarr |
| Sync Categories | keep the defaults, and keep the anime categories selected if you want anime releases |

For Radarr:

| Field | Value |
| --- | --- |
| Name | `Radarr` |
| Sync Level | `Full Sync` |
| Prowlarr Server | `http://prowlarr:9696` |
| Radarr Server | `http://radarr:7878` |
| API Key | the API key of Radarr |

Click **Test**, then **Save**. Prowlarr now pushes every indexer to both apps, so you never add an indexer in Sonarr or Radarr by hand.

:::info
**Full Sync** keeps the indexers of the remote app identical to Prowlarr. Changes you make to the indexers inside Sonarr or Radarr are overwritten on the next sync, so always edit indexers in Prowlarr. Use **Add and Remove Only** if you want to tweak them locally.
:::

Use the container names (`prowlarr`, `sonarr`, `radarr`) and **not** public domains. All three containers share one compose network, so the names resolve directly and traffic never leaves the server.

### Use tags to limit an indexer (optional)

If an indexer should only reach one app, give it a **Tag** in Prowlarr and add the same tag to the matching app under **Settings → Apps**. An app with a tag only receives indexers that have the same tag. Use this with care, because a forgotten tag makes an indexer silently disappear from an app.

## Verify

1. In Prowlarr, open **Indexers** and check that every indexer shows no error icon.
2. In Sonarr and Radarr, open **Settings → Indexers**. The indexers from Prowlarr appear there with names like `MyIndexer (Prowlarr)`.
3. In Prowlarr, open **System → Status** and confirm there are no health warnings.

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| `Prowlarr URL is invalid, Sonarr cannot connect to Prowlarr` | Sonarr cannot reach `http://prowlarr:9696`. Check that both containers are in the same compose project and running. Test with `docker exec sonarr curl -sI http://prowlarr:9696`. |
| `Could not resolve host` | The containers are on different networks. Keep all services in the one compose file, or use the server IP address instead of the names. |
| Test fails with an API key error | The API key field holds the wrong key. Use the key of the **target** app (Sonarr or Radarr), not Prowlarr's. |
| Indexer test fails | The site is down or blocked, or a login is required. Check **System → Logs** in Prowlarr. |
| qBittorrent shows `Unauthorized` from Sonarr | The username or password in the download client does not match qBittorrent. |
| Indexers missing in Sonarr or Radarr | Sync level, tags, or categories exclude them. Press **Sync App Indexers** in Prowlarr's **Settings → Apps**. |

## What's next

Continue with [Sonarr and Radarr](./configure-sonarr-radarr.md).