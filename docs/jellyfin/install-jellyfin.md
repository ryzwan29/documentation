---
sidebar_position: 2
title: Install Jellyfin
description: Install Jellyfin with Docker Compose on Ubuntu, add libraries, and publish it behind Nginx Proxy Manager.
tags: [jellyfin, docker]
---

# Install Jellyfin

This guide installs Jellyfin on an Ubuntu server using Docker Compose, with the media folders mounted from your storage. By the end you will have a running Jellyfin instance with your libraries added, reachable through an HTTPS domain.

## Prerequisites

- An Ubuntu server (22.04 or newer) with `sudo` access.
- At least 2 vCPU and 4 GB of RAM. More CPU or a GPU helps when several people stream at once.
- Your media available as a mounted path on this server, for example `/mnt/jellyfin` (local disk, NFS, or iSCSI).
- Docker and Docker Compose. Follow the Docker section of [Install Nextcloud](../nextcloud/install-nextcloud.md) if they are not installed yet.
- A hostname for Jellyfin (for example `movie.rizwan.my.id`) and a reverse proxy such as Nginx Proxy Manager for HTTPS.
- Port `8096` reachable from the reverse proxy.

## Plan the media layout

Jellyfin reads each library from folders. Keep one folder per content type, and use the same layout that Sonarr and Radarr will produce later, so the [Arr stack](./arr-stack/introduction.md) can write into it without changes.

```
/mnt/jellyfin/
└── Video/
    ├── Anime/
    │   ├── Anime Movies/
    │   └── Anime Series/
    └── Movie/
        ├── Movies/
        └── Series/
```

Inside a series folder, use one folder per season:

```
Anime Series/
└── Classroom of the Elite (2017)/
    └── Season 04/
        └── Classroom of the Elite - S04E01.mkv
```

:::info
Folder and file names matter. Jellyfin matches a title from the folder name, and episodes from the `S01E01` pattern. Adding the release year in parentheses, as in `Name (2017)`, helps it pick the right match.
:::

Check that the media path is mounted and readable before you continue:

```bash
ls /mnt/jellyfin/Video
df -h /mnt/jellyfin
```

## Configuration

### Create the working directory

```bash
sudo mkdir -p /opt/jellyfin/data/{config,cache}
sudo chown -R 1000:1000 /opt/jellyfin
cd /opt/jellyfin
```

The container runs as UID `1000` in this guide, so that user must own the `config` and `cache` folders and be able to read the media.

### Create the Docker Compose file

```bash
nano /opt/jellyfin/docker-compose.yml
```

```yaml
services:
  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    user: 1000:1000
    restart: unless-stopped
    ports:
      - "8096:8096"
      - "7359:7359/udp"
    environment:
      - JELLYFIN_PublishedServerUrl=https://movie.rizwan.my.id
    volumes:
      - ./data/config:/config
      - ./data/cache:/cache
      - /mnt/jellyfin/Video/Anime/Anime Movies:/anime-movies
      - /mnt/jellyfin/Video/Anime/Anime Series:/anime-series
      - /mnt/jellyfin/Video/Movie/Series:/series
      - /mnt/jellyfin/Video/Movie/Movies:/movies
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

A few notes on this file:

- `user: 1000:1000` runs Jellyfin as an unprivileged user instead of root. Files in `./data` must be owned by the same user.
- `JELLYFIN_PublishedServerUrl` is the public URL that Jellyfin advertises to clients. Replace it with your own domain.
- Port `7359/udp` lets clients on the local network discover the server automatically.
- Jellyfin only needs to read the media folders. The paths on the right (`/movies`, `/anime-series`, and so on) are what you will pick when you add libraries.
- `./data/config` holds the database, users, and settings. This is the folder to back up.
- Pin the image to a specific version instead of `latest` once the setup is stable, and read the release notes before every upgrade.

### Hardware transcoding (optional)

If the server has a GPU, pass it to the container so transcoding does not use the CPU. This example is for an AMD GPU with VAAPI. Find the group ID of the render device first:

```bash
getent group render
ls -l /dev/dri
```

Then add these lines to the `jellyfin` service. Merge the new `environment` entry into the existing `environment` list instead of adding a second one:

```yaml
    group_add:
      - "105"            # replace with the GID of the render group
    devices:
      - /dev/dri:/dev/dri
    environment:
      - LIBVA_DRIVER_NAME=radeonsi
```

Enable it later in **Dashboard → Playback → Transcoding**, choose **VAAPI**, and set the device to `/dev/dri/renderD128`.

:::tip
Intel GPUs use `Intel QuickSync (QSV)` or VAAPI, and NVIDIA GPUs need the NVIDIA container toolkit and `NVENC`. The Jellyfin hardware acceleration documentation lists the exact steps per vendor.
:::

## Start Jellyfin

Validate the file first. This prints the resolved config and catches typos:

```bash
cd /opt/jellyfin
docker compose config
```

Then start the container in the background:

```bash
docker compose up -d
docker compose logs -f jellyfin
```

When the logs show that the server has started and is listening, press `Ctrl+C` to stop following (the container keeps running). Check the status:

```bash
docker compose ps
```

## Run the setup wizard

Open Jellyfin in your browser. Until the reverse proxy is ready, use the server IP:

```
http://<server-ip>:8096
```

The wizard asks for the following:

1. **Display language**: pick your language.
2. **Create the admin user**: choose a username and a strong password. This account has full control over the server.
3. **Add media libraries**: click **Add Media Library** for each folder in the table below.
4. **Preferred metadata language**: choose the language and country you want titles and descriptions in.
5. **Remote access**: leave **Allow remote connections** on, since clients reach the server through the reverse proxy.

| Content type | Display name | Folder (inside the container) |
| --- | --- | --- |
| Movies | Movies | `/movies` |
| Shows | Series | `/series` |
| Movies | Anime Movies | `/anime-movies` |
| Shows | Anime Series | `/anime-series` |

:::warning
Use the **Shows** content type for series and anime series, and **Movies** for everything else. A wrong content type makes Jellyfin match titles badly and mix up seasons.
:::

### Library settings worth changing

Open **Dashboard → Libraries**, click a library, and review:

- **Real time monitoring**: this watches the folder for new files. It often does not work on NFS or iSCSI mounts, so also rely on scheduled scans (**Dashboard → Scheduled Tasks → Scan Media Library**) or on Sonarr and Radarr telling Jellyfin about new files.
- **Metadata downloaders**: keep the providers you trust, and move your preferred one to the top.
- **Prefer embedded titles over filenames**: leave off unless your files carry good titles.

## Publish with Nginx Proxy Manager

Create a proxy host in Nginx Proxy Manager.

| Field | Value |
| --- | --- |
| Domain Names | `movie.rizwan.my.id` |
| Scheme | `http` |
| Forward Hostname / IP | IP of the Jellyfin server |
| Forward Port | `8096` |
| Websockets Support | **On** |
| Block Common Exploits | On |
| SSL | Request a certificate, enable **Force SSL** and **HTTP/2** |

Websockets are required for playback sync and the remote control features.

Then tell Jellyfin to trust the proxy so it records the real client IP address. In **Dashboard → Networking**, add the IP address of the Nginx Proxy Manager server to **Known proxies**, and save.

:::tip
Leave **Base URL** empty in Jellyfin's network settings. Setting it is only needed when you serve Jellyfin under a sub path such as `/jellyfin`.
:::

## Set playback preferences

These settings are per user, so every account sets its own. Open the avatar menu, then **Settings → Playback**, and choose for example:

- **Preferred audio language**: `Japanese` for anime.
- **Subtitle language preference**: `Indonesian`.
- **Subtitle mode**: `Always`, so subtitles in your language show automatically.

If subtitles do not show up, make sure the track you want is not marked **Forced**, **SDH**, or **Dubtitle**. Those track types are explained in [Subtitles with Bazarr](./arr-stack/bazarr-subtitles.md).

## Monitoring (optional)

The `jellyfin_exporter` publishes Jellyfin statistics (activity, storage, transcoding) for Prometheus or VictoriaMetrics.

1. In Jellyfin, open **Dashboard → API Keys** and create a key named `exporter`.
2. Put the key in a `.env` file next to the compose file:

```bash
echo 'JELLYFIN_TOKEN=paste-the-api-key-here' > /opt/jellyfin/.env
chmod 600 /opt/jellyfin/.env
```

3. Add the exporter to the compose file:

```yaml
  jellyfin_exporter:
    image: rebelcore/jellyfin-exporter:latest
    container_name: jellyfin_exporter
    restart: unless-stopped
    command:
      - '--jellyfin.address=http://jellyfin:8096'
      - '--jellyfin.token=${JELLYFIN_TOKEN}'
      - '--collector.activity'
      - '--collector.storage'
      - '--collector.tasks'
      - '--collector.transcoding'
    ports:
      - "9594:9594"
```

4. Start it and add a scrape job:

```bash
docker compose up -d jellyfin_exporter
```

```yaml
scrape_configs:
  - job_name: jellyfin
    static_configs:
      - targets: ['<jellyfin-server-ip>:9594']
```

:::info
Only the API key is a secret, so only that value lives in `.env`. Everything else is written directly in the compose file.
:::

## Day-to-day operations

### Stop, start, and restart

```bash
cd /opt/jellyfin
docker compose stop
docker compose start
docker compose restart jellyfin
```

### Update Jellyfin

1. Back up the config folder (see below).
2. Read the release notes of the version you are moving to.
3. Pull the new image and recreate the container:

```bash
cd /opt/jellyfin
docker compose pull
docker compose up -d
docker compose logs -f jellyfin
```

### Back up Jellyfin

Everything that is not media lives in `./data/config` (users, watch history, library settings, plugins). Stop the container so the database is consistent, then archive it:

```bash
cd /opt/jellyfin
docker compose stop jellyfin
sudo tar czf jellyfin-config-$(date +%F).tar.gz data/config
docker compose start jellyfin
```

Store the archive somewhere other than this server. The media itself should be covered by your storage backups.

### Remove everything

This deletes the container and its settings, but **not** the media folders:

```bash
cd /opt/jellyfin
docker compose down
sudo rm -rf data
```

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| Cannot reach the page | Check `docker compose ps`, then the firewall. With UFW: `sudo ufw allow 8096/tcp`. |
| Library is empty | The folder is not mounted into the container, or the path in the library does not match the container path. Check with `docker exec jellyfin ls /movies`. |
| `Permission denied` or files not found | The user `1000` cannot read the media. Check ownership with `ls -ln /mnt/jellyfin/Video`. |
| Wrong posters or wrong series matched | Wrong content type, or the folder name is unclear. Add the year to the folder name, then use **Identify** on the item. |
| New files do not appear | Real time monitoring does not work on network storage. Run **Scan Media Library**, or connect Sonarr and Radarr to Jellyfin. |
| Playback stutters or buffers | The server is transcoding on CPU. Check the playback info on the player, use a client that can direct play, or enable hardware transcoding. |
| Video does not play behind the proxy | Websockets are off in Nginx Proxy Manager, or the proxy IP is missing from **Known proxies**. |
| An embedded subtitle does not show | The default subtitle mode hides it. Pick the track manually, or set **Subtitle mode** to `Always`. |
| An external subtitle is missing | Jellyfin has not rescanned the folder. Use **Refresh metadata → Scan for new and updated files** on the title. |

## What's next

Continue with [Jellyfin Google Login (Keycloak SSO)](./jellyfin-google-keycloak.md) to sign in with Google, or build the library automation in the [Arr stack](./arr-stack/introduction.md).