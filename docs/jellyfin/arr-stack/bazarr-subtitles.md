---
sidebar_position: 7
title: Subtitles with Bazarr
description: Connect Bazarr to Sonarr and Radarr, create a language profile, add subtitle providers, and handle embedded and hardcoded subtitles correctly.
tags: [arr, bazarr, subtitles, jellyfin]
---

# Subtitles with Bazarr

Bazarr is the subtitle companion of Sonarr and Radarr. It looks at every series and movie they manage, finds the ones that are missing a subtitle in your language, searches subtitle providers, and saves the result as an `.srt` file next to the video. Jellyfin picks that file up automatically.

This guide sets Bazarr up for **Indonesian** subtitles. It also explains the cases that cause the most confusion: subtitles that are already inside the video, and subtitles that are burned into the picture.

## Prerequisites

- The stack is running with the `bazarr` container (see [Install the Arr Stack](./install-arr-stack.md)).
- Sonarr and Radarr are configured (see [Sonarr and Radarr](./configure-sonarr-radarr.md)).
- Bazarr mounts `/mnt/jellyfin` as `/data`, exactly like Sonarr and Radarr. Bazarr writes the `.srt` file next to the video, so it must see the same path.
- An account for each subtitle provider that needs one.

Open Bazarr on `http://<arr-server-ip>:6767`. First set a username and password under **Settings → General → Security**.

## What Bazarr can and cannot do

| Situation | What happens |
| --- | --- |
| The video has no subtitle in your language | Bazarr searches providers and downloads one. |
| The video has your language **as a separate track inside the file** (soft subtitle) | Bazarr can detect it and skip the search, if embedded subtitles are enabled and indexed. |
| The text is **burned into the picture** (hardcoded subtitle) | Nothing detects it. It is only pixels, so Bazarr thinks there is no subtitle. |
| No provider has a subtitle for the title | Nothing is downloaded. Bazarr keeps retrying on a schedule. |

## Connect to Sonarr and Radarr

Go to **Settings → Sonarr**:

| Field | Value |
| --- | --- |
| Enabled | On |
| Address | `sonarr` |
| Port | `8989` |
| API Key | the Sonarr API key |

Click **Test**, then **Save**. Do the same in **Settings → Radarr** with `radarr`, port `7878`, and the Radarr API key.

Bazarr syncs with both every hour. To force a sync, open **System → Tasks** and run **Sync with Sonarr** or **Sync with Radarr**.

## Create the language profile

A **language profile** says which languages you want and how.

1. Go to **Settings → Languages**.
2. Under **Languages Filter**, enable `Indonesian` (and `English` if you want it as a fallback).
3. Under **Languages Profiles**, click **Add New Profile**.

| Field | Value |
| --- | --- |
| Name | `indo` |
| Language | `Indonesian` |
| Subtitles Type | `Normal or hearing-impaired` |
| Search only when | `Always` |
| Cutoff | `Indonesian` |
| Must contain / Must not contain | leave empty |
| Use Original Format | Off |

Leave **Must contain** empty. If you fill it, subtitles without those words are dropped and you find nothing.

To use English as a fallback, add `English` to the profile and keep **Cutoff** at `Indonesian`. Bazarr then takes English while no Indonesian exists and upgrades to Indonesian when one appears.

4. Under **Default Language Profiles For Newly Added Shows/Movies**, enable **Series** and **Movies** and choose `indo`.

## Add subtitle providers

Go to **Settings → Providers → +**.

### OpenSubtitles.com

Use an account from `opensubtitles.com` (not the older `.org`).

| Field | Value |
| --- | --- |
| Username | the account username (not the email) |
| Password | the account password |
| Use Hash | **On**, so subtitles are matched to your exact release |
| Include AI translated subtitles | Off |
| Include machine translated subtitles | Off |

Leave the two translation options off until you know you need them. A subtitle from a person is nearly always better than a machine translation.

The free account has a **daily download quota**. When it is used up, Bazarr waits for the next day.

### Other providers

Add two or three more so you do not depend on one source. Coverage for a given title differs a lot between providers, and Indonesian subtitles for new anime are often scarce. Open **Settings → Providers** and add the providers that list Indonesian. Some need an account or API key.

:::warning
Some providers need extra integrations or support only a few languages. For example, **AnimeTosho** needs an AniDB API client and does not provide Indonesian subtitles. Do not spend time on it for this setup.
:::

## Check embedded subtitles first

Many releases already contain subtitle tracks inside the video file, including Indonesian. If Bazarr does not know about them, it searches providers for every episode and wastes quota.

1. Go to **Settings → Subtitles** and enable the options that use embedded subtitles (the wording differs between versions, look for **Use embedded subtitles** or **Treat embedded subtitles as downloaded**).
2. Keep the option that ignores embedded ASS subtitles **off**, because fansub releases often use that format. Ignoring PGS and VobSub is fine, because those are images.
3. Go to **System → Tasks** and run **Index All Existing Episodes Subtitles** and **Index All Existing Movies Subtitles**.
4. Open **Wanted → Series**. Episodes that have an embedded Indonesian track should disappear from the list.

To check a single file, list its subtitle tracks with `ffprobe` from the Jellyfin container:

```bash
docker exec jellyfin /usr/lib/jellyfin-ffmpeg/ffprobe -v error -select_streams s \
  -show_entries stream=index,codec_name:stream_tags=language,title -of csv=p=0 \
  "/anime-series/Name (2024)/Season 01/Name - S01E01.mkv"
```

Each line is `index,codec,language,title`. To show only clean Indonesian tracks (no Forced, SDH, or Dubtitle), filter the result:

```bash
docker exec jellyfin /usr/lib/jellyfin-ffmpeg/ffprobe -v error -select_streams s \
  -show_entries stream=index,codec_name:stream_tags=language,title -of csv=p=0 \
  "/anime-series/Name (2024)/Season 01/Name - S01E01.mkv" \
| grep -iE '^[0-9]+,[^,]*,(ind|id|indo|indonesian|indonesia)(,|$)' \
| grep -viE 'forced|sdh|dubtitle|hearing'
```

### What the track labels mean

| Label | Meaning |
| --- | --- |
| *(none)* | A normal, full subtitle. This is the one you want. |
| `Forced` | Only translates foreign-language lines, signs, or songs. Not meant for watching a whole episode. |
| `SDH` | Subtitles for the deaf and hard of hearing. They add sound descriptions such as `[door slams]`. |
| `Dubtitle` | A subtitle that matches an English dub, so its text can differ from the Japanese audio. |

`subrip` in the output is just the codec name for plain-text `.srt` subtitles. It is the format Bazarr and Jellyfin read easily.

### If the language tag is `und`

When a track has no language tag, or `und`, Bazarr cannot tell that it is Indonesian even though the text is. Set the tag with `mkvpropedit` (from `mkvtoolnix`). It changes only the metadata and does not rewrite the file:

```bash
mkvpropedit "file.mkv" --edit track:s1 --set language=ind
```

`s1` is the first subtitle track. Use the order from the `ffprobe` output.

## Hardcoded subtitles

If the subtitles are burned into the video, `ffprobe` shows **no** subtitle tracks and the text still appears when you switch Jellyfin's subtitles to **Off**. Bazarr cannot detect this, so those titles stay in **Wanted** forever and keep using provider quota.

Tell Bazarr to leave them alone by giving them no language profile:

1. Open **Series → Mass Edit** (or **Movies → Mass Edit**).
2. Select the titles that have hardcoded subtitles. Do **not** select the ones with soft subtitles that you still want searched.
3. Set **Languages Profile** to **None** and save.

The titles leave **Wanted** and Bazarr stops searching for them.

:::warning
Do not assign the `indo` profile to every title at once on a library that already has subtitles. Bazarr then searches for hundreds of episodes in one go and uses up the provider quota. Assign it per series, or index embedded subtitles first and check **Wanted** before you start searching.
:::

## Make Jellyfin see new subtitles

Bazarr writes a file such as `Name - S01E01.id.srt` next to the video. Jellyfin only notices it after its next scan, and on network storage that is not instant.

- Refresh a single title: open it in Jellyfin, then **⋮ → Refresh metadata → Scan for new and updated files**.
- Or run **Dashboard → Libraries → Scan All Libraries**.
- Optional: in Bazarr, if your version has a Jellyfin or Emby notification setting, point it at the Jellyfin server so it refreshes after every download.

Then check the playback settings of the user: **Subtitle language** `Indonesian` and **Subtitle mode** `Always` (see [Install Jellyfin](../install-jellyfin.md)).

## Controlling what runs

Under **System → Tasks**, the default schedule searches for missing subtitles every few hours and upgrades existing subtitles twice a day. If you are cleaning up the library, pause the automatic searches under **Settings → Scheduler** until **Wanted** looks right, then turn them back on.

| Task | Use |
| --- | --- |
| Index All Existing Episodes Subtitles | Re-reads the subtitle tracks inside the files. Run it after changing embedded subtitle settings. |
| Search for Missing Series Subtitles | Downloads subtitles for everything in **Wanted**. Uses provider quota. |
| Upgrade Previously Downloaded Subtitles | Looks for better versions. Not needed at first. |
| Sync with Sonarr / Radarr | Imports new titles from the apps. |

## Verify

1. Open **Series**, choose a title, and open an episode.
2. Run **Manual Search**, filtered to Indonesian. If a provider has one, download it.
3. Confirm the `.id.srt` file exists:

```bash
ls "/mnt/jellyfin/Video/Anime/Anime Series/Name (2024)/Season 01/"
```

4. Scan the title in Jellyfin and check that **Indonesian** appears in the subtitle menu.

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| Hundreds of episodes in **Wanted** | The profile was assigned to everything, embedded subtitles are not indexed, or the titles have hardcoded subtitles. See the sections above. |
| Bazarr keeps searching although the video has Indonesian subtitles | The track is tagged `und`, embedded subtitles are disabled, or the index task has not run. |
| The provider quota is used up | Wait for the daily reset, and pause **Search for Missing** while you clean up **Wanted**. |
| No result in manual search | No provider has an Indonesian subtitle for that title yet. Add English as a fallback in the profile and try again later. |
| The subtitle is on disk but not in Jellyfin | Jellyfin has not rescanned. Use **Refresh metadata** on the title. |
| Wrong or out-of-sync subtitle | Turn on **Use Hash** for OpenSubtitles.com, or search manually and pick another file. |
| The track plays the Forced version | In Jellyfin, pick the track without a label manually, and set **Subtitle mode** to `Always`. |