# Design decisions

Status: approved 2026-11-20, all decisions verified in the build (2026-12-12).

## Requirements

- One app on every family device (phones, Fire TV) to watch the library.
- Family can **request** a movie/show; it is found, downloaded, organized and shown in the library with no manual steps.
- Hardware transcoding on a low-power box.
- Download traffic must never leave the house outside the VPN.
- Nothing exposed to the internet.
- Child profile limited to age-appropriate content.

## Hardware

| Item | Detail |
|---|---|
| Host | Dell OptiPlex 7060 Micro (`pve2`), i3-8100T with UHD 630 iGPU, 16 GB RAM, 512 GB SSD |
| Media drive | WD 8 TB (USB) -> `/mnt/data` |
| Backup drive | WD 4 TB (USB) -> `/mnt/backup` |
| Network | 192.168.10.0/24, static IPs, Pi-hole DNS (.11 / .21) |

## Decisions

| # | Decision | Why | Alternatives considered |
|---|---|---|---|
| M1 | The Proxmox host owns both drives: ext4, mounted by **UUID** with `nofail` | One owner = no two systems writing the same disk. UUIDs survive device renaming (sdb/sdc swapped between reboots once). `nofail` keeps the host booting if a USB drive is missing. | Passing the USB drive into a guest (ties storage to one guest); NTFS/exFAT (no Linux permissions or hardlinks) |
| M2 | Jellyfin in an **unprivileged LXC** (CT 202) with the iGPU render node passed through; media mounted **read-only** | LXC shares the host kernel, so GPU passthrough is just a device node (`/dev/dri/renderD128`). Unprivileged = container root is not host root. Read-only = the player can never delete media. | Jellyfin in a VM (needs full PCI passthrough of the iGPU, loses it for the host); Plex/Emby (hardware transcoding behind a paywall) |
| M3 | Download/automation stack in a **VM** (VM 204) running **Docker Compose**; storage shared with **virtio-fs** | Docker inside an unprivileged LXC needs extra nesting tweaks; a VM is the supported, isolated path. virtio-fs exposes the same ext4 filesystem, so **hardlinks** work between `torrents/` and `media/`. | Docker in LXC; NFS/SMB share (hardlinks don't work across a network share) |
| M4 | **Only the download client uses the VPN.** It shares the Gluetun container's network namespace (`network_mode: service:gluetun`) | If the VPN drops, the client has **no network at all** (kill switch by design, not by firewall rules). Automation apps stay on the LAN so they reach each other and Jellyfin directly. | Whole-VM VPN (breaks LAN access); VPN on the router (affects the whole house) |
| M5 | **Nothing exposed to the internet**; remote access later via Tailscale | No open ports on the router = much smaller attack surface. Tailscale gives encrypted access to the LAN for family devices only. | Router port forwarding to Jellyfin; reverse proxy with public DNS |
| M6 | **Guest ID follows the IP** (CT 202 = .22, VM 204 = .24) | Easy to remember and troubleshoot: see the IP, know the guest. | Random IDs |
| M7 | **Build in small verified stages** (B0-B6), each with evidence before moving on | Problems are caught at the stage that caused them. | Build everything, then debug |

## Folder layout (single filesystem -> hardlinks)

```
/mnt/data                (host)   = /data (VM 204)   ; /data/media read-only in CT 202
+- torrents/
|  +- movies/  tv/  incomplete/     download client writes here
+- media/
   +- movies/  tv/                  Radarr/Sonarr hardlink imports here; Jellyfin reads here
```

A **hardlink** is a second name for the same file on disk. The download keeps seeding from `torrents/` while the library uses `media/`, and the file only takes space once.

## Request flow

```
Family device (Moonfin app)
   -> Jellyfin (CT 202) + Moonbase plugin
      -> Seerr (request portal)
         -> Radarr (movies) / Sonarr (TV)
            -> Prowlarr (indexer manager)
            -> qBittorrent (inside Gluetun VPN namespace)
         <- completed download hardlinked into /data/media
   <- Radarr/Sonarr notify Jellyfin -> library refresh -> playable
```

## Security

- Secrets (VPN key) only in `.env` on the server, `chmod 600`, never committed.
- Family accounts are non-admin and cannot delete media.
- Child profile: parental rating limit, unrated content blocked, no request access (the request portal's discovery view is not filtered by Jellyfin parental controls).
- Admin UIs are LAN-only.

## Future work

- Remote access with Tailscale.
- Backups of app configs and Proxmox guests to `/mnt/backup`.
- HDR tone mapping (OpenCL), drive spin-down, monitoring.
