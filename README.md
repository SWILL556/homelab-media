# homelab-media

Self-hosted media server for my household, running on **Proxmox VE** in my homelab.
Family members stream on phones and TVs and can request new titles from an app; requests are downloaded, organized and made available automatically.

## Architecture

```
            Home LAN 192.168.10.0/24  (TP-Link BE400 router, Pi-hole DNS .11/.21)
                                   |
          pve2 - Proxmox VE 9.2 (Dell OptiPlex 7060 Micro, i3-8100T, 16 GB RAM)
             +---------------------+-----------------------------+
             |                                                   |
  CT 202 jellyfin (.22)                            VM 204 media-stack (.24)
  unprivileged LXC                                 Debian 13 + Docker Compose
  /dev/dri/renderD128 -> Intel QSV                 +- gluetun (WireGuard VPN, kill switch,
  /data/media  (read-only bind mount)              |   |        port forwarding)
             |                                     |   +- qBittorrent (network_mode: service:gluetun)
             |                                     +- Prowlarr / Radarr / Sonarr (automation)
             |                                     +- Seerr (request portal)
             |                                                   |
             +------------------+--------------------------------+
                                |  virtio-fs / bind mounts
         /mnt/data  - WD 8 TB, ext4 (one filesystem -> hardlinks)
             +- torrents/     download client
             +- media/        movies/, tv/   (Jellyfin libraries)
         /mnt/backup - WD 4 TB, ext4 (reserved for backups)
```

## Tech used

| Area | Technology |
|---|---|
| Virtualization | Proxmox VE 9.2, unprivileged LXC, KVM VM, virtio-fs, QEMU guest agent |
| Media server | Jellyfin with Intel Quick Sync (QSV) hardware transcoding |
| Containers | Docker, Docker Compose |
| Networking | Static IPs, Pi-hole DNS, WireGuard VPN (Gluetun), container network namespaces |
| Automation | Prowlarr, Radarr, Sonarr, Seerr |
| Storage | ext4 on USB drives, fstab by UUID with `nofail`, hardlinks |
| Linux | Debian 13, systemd, permissions/ownership (UID/GID 1000) |

## What I verified

- **Hardware transcoding:** Jellyfin transcode log shows `h264_qsv` with `scale_vaapi` (GPU, not CPU).
- **VPN kill switch:** with the VPN container stopped, the download client has **no network at all**.
- **Hardlinks:** an imported file and its download share the **same inode** (link count 2), so imports use zero extra disk space.
- **Resilience:** drives mount by UUID with `nofail`; host survives reboots with a drive unplugged.
- **End to end:** a request from a phone was downloaded, imported and playable in Jellyfin without manual steps.
- **Family safety:** non-admin accounts; child profile limited by parental rating.

## Repository layout

```
compose/compose.yaml     Docker Compose stack (VM 204)
compose/.env.example     Required secrets (placeholders only)
docs/design.md           Design decisions and why
docs/build-record.md     Build steps B0-B6 with evidence
docs/tickets/            Troubleshooting tickets
```

## Security notes

- Secrets live only in `.env` on the server (`chmod 600`) and are excluded by `.gitignore`.
- Admin web UIs are LAN-only; remote access is planned via Tailscale (no port forwarding on the router).

## Status

Built December 2026 and in daily family use. Next: remote access (Tailscale), backups to `/mnt/backup`, monitoring.
