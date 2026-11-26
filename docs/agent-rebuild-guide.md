# Agent rebuild guide

Use this guide to build a new media home lab with the same operating model as this one.

This guide is a blueprint, not a disk image. Do not copy host names, IP addresses, API keys, WireGuard files, Plex tokens, or tracker credentials from another system.

## 1. Target state

Build a Linux host that provides these functions:

- encrypted mirrored media storage
- Plex Media Server
- Sonarr, Radarr, Prowlarr, Bazarr, and Seerr
- qBittorrent behind WireGuard
- a small health check for storage failures

The data path must stay the same in every download client and Arr application:

```text
qBittorrent -> /data/torrents/complete
Sonarr/Radarr -> /data/torrents/complete
Sonarr/Radarr libraries -> /data/media/...
Plex libraries -> /mnt/das/data/media/...
```

Use one Docker network for the Arr applications. The VPN container must provide the `qbittorrent` network alias. Sonarr and Radarr then keep one stable download-client host name.

## 2. Inputs the implementing agent must collect

Stop before deployment if any required value is missing.

| Input | Required value |
|---|---|
| Host | Linux distribution, static LAN address, timezone, and SSH access |
| Storage | Two or more disks of the intended capacity and a backup plan |
| Identity | The host UID and GID for media ownership |
| VPN | WireGuard configuration and a forwarded torrent port, if the provider supports it |
| Plex | Plex account or claim method and library owner |
| Indexers | Prowlarr indexer accounts or public indexer choices |
| Notifications | Alert destination for disk or RAID failures |
| Secrets | A secret manager for passwords, API keys, recovery passphrases, and tokens |

Do not put any of these values in Git. Use `.env` files with restrictive permissions or a secret manager.

## 3. Architecture

```text
internet
  |
WireGuard
  |
wireguard-qb container ---- arr-stack Docker network ---- Sonarr/Radarr
  |                                                      |
qBittorrent                                                Prowlarr
  |
/mnt/das/data/torrents
  |
Sonarr/Radarr import
  |
/mnt/das/data/media ---- Plex Media Server ---- LAN clients
```

Plex runs on the host in the reference setup. The other media applications run in Docker Compose. Running Plex in Docker also works, but the agent must document the changed paths and hardware-transcoding access.

## 4. Build order

Run the phases in this order. Do not start the application stack until the storage checks pass.

### Phase 1: Prepare the host

1. Install the current supported Linux release.
2. Install `docker`, Docker Compose, `mdadm`, `cryptsetup`, `smartmontools`, `curl`, and `jq`.
3. Create one non-root media account.
4. Record that account's numeric UID and GID.
5. Configure automatic security updates.
6. Configure a firewall that allows only SSH, Plex LAN access, and selected web interfaces on the LAN.
7. Configure backups for application configuration and the documentation repository.

Do not expose Arr or qBittorrent web interfaces to the public internet.

### Phase 2: Build encrypted mirrored storage

The reference design uses this stack:

```text
disk partitions -> mdadm RAID1 -> LUKS -> ext4 -> /mnt/das/data
```

1. Confirm the target disks with `lsblk -o NAME,SIZE,MODEL,SERIAL`.
2. Create one Linux RAID partition on each target disk.
3. Create the RAID1 array with `mdadm`.
4. Format the completed array with LUKS.
5. Store the recovery passphrase in the secret manager.
6. Open the LUKS device as `nas_crypt`.
7. Create an ext4 filesystem on `/dev/mapper/nas_crypt`.
8. Mount it at `/mnt/das/data`.
9. Configure `/etc/crypttab`, `/etc/fstab`, and initramfs support for automatic boot recovery.
10. Reboot once and confirm that the array mounts without manual repair.

Do not run formatting commands until the agent has shown the exact target devices and received explicit confirmation.

Create this directory structure after the mount works:

```text
/mnt/das/data/
  torrents/incomplete/
  torrents/complete/
  media/Movies/
  media/TV Shows/
  media/Kids TV/
```

Set ownership so the media account can write all torrent and media directories. Use the same numeric UID and GID in every container.

### Phase 3: Create Docker networks and application directories

1. Create `/opt/compose/arr-stack/`.
2. Create subdirectories for `sonarr`, `radarr`, `prowlarr`, `bazarr`, and `seerr`.
3. Create the Arr Compose network by starting the Arr stack once.
4. Create `/home/<media-user>/services/vpn-qb/` for WireGuard.
5. Create `/home/<media-user>/downloads/qbittorrent/config/` for qBittorrent state.

Use the sanitized examples in `compose/` as a starting point. Replace all host paths, ports, and user IDs for the new host.

### Phase 4: Deploy the VPN downloader

The downloader is the privacy boundary. Configure it before adding indexers or media requests.

1. Add the WireGuard configuration as a secret file with mode `600`.
2. Start the WireGuard container on the Arr network.
3. Give the WireGuard container the network alias `qbittorrent`.
4. Start qBittorrent in the WireGuard network namespace.
5. Bind qBittorrent to `wg0`.
6. Set qBittorrent temporary downloads to `/data/torrents/incomplete`.
7. Set qBittorrent completed downloads to `/data/torrents/complete`.
8. Configure the VPN kill switch to reject non-VPN Internet egress.
9. Add a LAN route exception only for the local management subnet.
10. Configure the VPN provider's forwarded TCP and UDP torrent port in qBittorrent.

Run these tests before connecting Sonarr or Radarr:

1. Confirm the public IP inside the qBittorrent network namespace is the VPN IP.
2. Stop WireGuard and confirm that external traffic fails.
3. Restart WireGuard and confirm that external traffic uses the VPN IP again.
4. Confirm the qBittorrent Web UI remains reachable from the LAN.
5. Confirm the media UID can create and delete a test file in `/data/torrents/incomplete`.

The implementation fails if traffic continues when `wg0` is down.

### Phase 5: Deploy the Arr stack

Start Prowlarr, Sonarr, Radarr, Bazarr, and Seerr with `restart: unless-stopped`.

Give Sonarr and Radarr both of these mounts:

```text
host /mnt/das/data -> container /data
host /mnt/das/data/torrents/complete -> container /downloads
```

The full `/data` mount keeps download paths consistent for imports and hard links.

Configure the applications in this order:

1. Add indexers in Prowlarr.
2. Add Sonarr and Radarr as Prowlarr applications.
3. Add qBittorrent to Sonarr and Radarr with host name `qbittorrent`.
4. Map qBittorrent categories to Sonarr and Radarr.
5. Add Sonarr root folders for TV and kids TV.
6. Add the Radarr root folder for movies.
7. Configure quality profiles and custom formats.
8. Add Sonarr and Radarr to Seerr.

Use hard links or atomic moves for imports. Do not copy a completed torrent into the library when a hard link works.

### Phase 6: Configure Plex

Install Plex Media Server on the host or deploy it with documented equivalent mounts.

Create these libraries:

- Movies: `/mnt/das/data/media/Movies`
- TV: `/mnt/das/data/media/TV Shows`
- Kids TV: `/mnt/das/data/media/Kids TV`

Set the Plex preferred network interface to the host's active LAN interface. Add the LAN access URL. Test playback from at least one real client.

Prefer AC3, EAC3, or AAC audio for broad TV compatibility. Samsung Tizen clients can fail on DTS audio or subtitle-transcode paths.

### Phase 7: Add monitoring and recovery materials

1. Install a SMART and RAID health check.
2. Run it from a systemd timer or cron job.
3. Send failures to the agreed alert destination.
4. Add a daily VPN health check.
5. Restart only the VPN-backed downloader when the WireGuard handshake is stale.
6. Commit sanitized Compose files, scripts, and runbooks to a private documentation repository.

The health check must alert when RAID is degraded, SMART fails, or SMART error attributes rise above zero.

## 5. Required application settings

Use these as the reference policy. The owner can change them before deployment.

| Area | Reference choice |
|---|---|
| Storage | mdadm RAID1, LUKS, ext4 |
| Movie target | 1080p by default; use 4K only when requested |
| TV target | 1080p by default; use 4K only when requested |
| Download client | qBittorrent through WireGuard only |
| qBittorrent binding | `wg0` |
| qBittorrent paths | `/data/torrents/incomplete` and `/data/torrents/complete` |
| Arr download host | `qbittorrent` on the shared Docker network |
| Movie library path | `/data/media/Movies` |
| TV library path | `/data/media/TV Shows` |
| Kids TV library path | `/data/media/Kids TV` |
| Import method | hard link when possible |
| Public exposure | none for Arr and qBittorrent |

## 6. Acceptance tests

The agent must report each result before declaring the build complete.

### Storage

- `mdadm --detail` reports a clean array with all members active.
- `cryptsetup status nas_crypt` reports an active mapping.
- `/mnt/das/data` mounts after a reboot.
- The media UID can write to every required directory.

### Networking

- The downloader reports the VPN public IP.
- The kill switch blocks Internet traffic when WireGuard stops.
- The qBittorrent Web UI works from the LAN.
- Arr applications resolve `qbittorrent` on the shared Docker network.

### Media flow

- A test movie reaches qBittorrent from Radarr.
- Radarr imports it into the Movies folder.
- Plex scans it and plays it on a LAN client.
- A test episode follows the same path through Sonarr.
- The torrent and library copy share an inode when hard links are expected.

### Recovery

- A reboot restores storage and containers.
- A stale-handshake simulation triggers the downloader recovery check.
- The documentation repository contains no secrets.

## 7. Common failures

### qBittorrent stays at `downloading metadata`

Check the WireGuard handshake first. If it is stale, recreate only the WireGuard and qBittorrent services. Do not restart Plex or the Arr stack for this condition.

### qBittorrent reports permission denied

Check ownership of `/mnt/das/data/torrents/incomplete`. The qBittorrent container user must write to that directory.

### Arr cannot import a completed download

Compare the path inside qBittorrent with the path inside Sonarr or Radarr. Both applications must see the same `/data/torrents/complete` files.

### Plex can browse but does not play on a TV

Check the Plex preferred network interface. Then test with subtitles disabled. Treat Samsung Tizen subtitle and audio transcoding as a client compatibility problem before changing the server.

### A movie request grabs 4K when 1080p is wanted

Use an HD 1080p quality profile for the movie before the first search. If a 4K item already entered the queue, remove that exact queue item from the client, then search again after the removal completes.

## 8. Handoff package

Give the friend these files and no secrets:

- this guide
- `home-lab-runbook.md`
- sanitized Compose examples
- the health-check example
- a blank `.env.example` that lists required variables without values

Keep the real values in their own secret manager. The implementing agent must ask for each secret at the point of use and must not place it in chat, command output, or Git.
