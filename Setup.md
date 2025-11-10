# Setup Guide

Instructions for configuring the homelab CoreOS mini PC after installation.

## Table of Contents
- [Prerequisites](#prerequisites)
- [1. User Setup](#1-user-setup)
- [2. Directory Structure](#2-directory-structure)
- [3. WireGuard Configuration](#3-wireguard-configuration)
- [4. NFS Mounts Setup](#4-nfs-mounts-setup)
- [5. Container Setup](#5-container-setup)
  - [Option A: Podman Compose (Recommended)](#option-a-podman-compose-recommended)
  - [Option B: Docker](#option-b-docker)
- [6. Service Deployment](#6-service-deployment)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites
- Installed CoreOS system with Ignition config (see main README)  
- SSH access as `core`  
- Network access to file server (for NFS)  
- WireGuard endpoint details (if using VPN)

---

## 1. User Setup
You can use `core`, but it's cleaner to create a dedicated container user.
```bash
sudo useradd -m -s /bin/bash dockeruser
sudo usermod -aG wheel dockeruser
sudo usermod -aG docker dockeruser  # only if using Docker
sudo passwd dockeruser
sudo su - dockeruser
```

---

## 2. Directory Structure

Keep compose files and persistent data organized.
```bash
mkdir -p ~/compose/{media,web,cloud}
mkdir -p ~/appdata/{plex,jellyfin,overseerr,wizarr,nextcloud,immich,postgres,redis}
```

### Recommended Layout
```
/home/dockeruser/
├── compose/
│   ├── media/
│   ├── web/
│   └── cloud/
└── appdata/
    ├── plex/
    ├── jellyfin/
    ├── overseerr/
    ├── wizarr/
    ├── nextcloud/
    ├── immich/
    ├── postgres/
    └── redis/
```

You can also combine all services into one `compose/docker-compose.yml` if preferred.

---

## 3. WireGuard Configuration

WireGuard provides VPN connectivity for remote access and VPS tunneling.

### Setup

Config lives in `/etc/wireguard/wg0.conf`.

If using bundled scripts:
```bash
cd /usr/share/wireguard-setup
./generate-keys.sh
./apply-config.sh
```

Check your interface name and update in `/etc/wireguard/wg0.conf`:
```bash
ip link show
sudo nano /etc/wireguard/wg0.conf
# Replace eth0 with actual interface in PostUp/PostDown lines
```

Export peer configs:
```bash
./export-peer-configs.sh --endpoint your.public.ip:51820 \
    --allowed-ips 10.253.0.0/24 --dns 1.1.1.1
```

Deploy:
```bash
sudo cp wg0.conf /etc/wireguard/
sudo chmod 600 /etc/wireguard/wg0.conf
sudo systemctl enable --now wg-quick@wg0
sudo wg show
```

**Default network:**

- Server: `10.253.0.1/24`
- Peers: LAN Desktop `.6`, VPS `.8`, iPhone `.9`, Laptop `.11`

Manual setup alternative:
```bash
wg genkey | sudo tee /etc/wireguard/server_private.key | wg pubkey | sudo tee /etc/wireguard/server_public.key
sudo nano /etc/wireguard/wg0.conf
```

---

## 4. NFS Mounts Setup

Access your NAS shares.
```bash
sudo mkdir -p /mnt/nas-{media,nextcloud,immich,photos}
```

Example systemd mount file (`/etc/systemd/system/mnt-nas-media.mount`):
```ini
[Unit]
Description=NFS mount for media
After=network-online.target
Before=docker.service

[Mount]
What=192.168.7.10:/mnt/storage/Media
Where=/mnt/nas-media
Type=nfs
Options=ro,hard,intr,rsize=131072,wsize=131072,tcp,timeo=600,retrans=2,_netdev

[Install]
WantedBy=multi-user.target
```

Enable mounts:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now mnt-nas-media.mount
df -h | grep nas
```

Or use `/etc/fstab`:
```bash
192.168.7.10:/mnt/storage/Media /mnt/nas-media nfs defaults,ro,_netdev 0 0
sudo mount -a
```

---

## 5. Container Setup

### Option A: Podman Compose (Recommended)

CoreOS includes Podman by default.

Install Compose:
```bash
sudo rpm-ostree install podman-compose
sudo systemctl reboot
```

Example compose file (`~/compose/media/docker-compose.yml`):
```yaml
version: "3.9"
services:
  plex:
    image: lscr.io/linuxserver/plex:latest
    network_mode: host
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/New_York
    volumes:
      - /home/dockeruser/appdata/plex:/config
      - /mnt/nas-media:/media:ro
    devices:
      - /dev/dri:/dev/dri
    restart: unless-stopped
```

Start stack:
```bash
cd ~/compose/media
podman-compose up -d
```

Create user service for autostart:
```bash
mkdir -p ~/.config/systemd/user
nano ~/.config/systemd/user/podman-compose-media.service
```
```ini
[Unit]
Description=Podman Compose - Media Stack
After=network-online.target mnt-nas-media.mount

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/home/dockeruser/compose/media
ExecStart=/usr/local/bin/podman-compose up -d
ExecStop=/usr/local/bin/podman-compose down

[Install]
WantedBy=default.target
```
```bash
systemctl --user enable --now podman-compose-media
sudo loginctl enable-linger dockeruser
```

---

### Option B: Docker

Install:
```bash
sudo rpm-ostree install docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl reboot
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

Run:
```bash
cd ~/compose/media
docker compose up -d
```

Create a service:
```bash
sudo nano /etc/systemd/system/docker-compose-media.service
```
```ini
[Unit]
Description=Docker Compose - Media Stack
After=docker.service mnt-nas-media.mount

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/home/dockeruser/compose/media
ExecStart=/usr/bin/docker compose up -d
ExecStop=/usr/bin/docker compose down

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl enable --now docker-compose-media
```

---

## 6. Service Deployment

Deploy everything:
```bash
cd ~/compose/{media,web,cloud}
podman-compose up -d
```

Verify:
```bash
podman ps  # or docker ps
```

Access:

- Plex → `http://<ip>:32400/web`
- Jellyfin → `http://<ip>:8096`
- Overseerr → `http://<ip>:5055`
- Nextcloud → `http://<ip>:8080`
- Immich → `http://<ip>:2283`

---

## Troubleshooting

### NFS
```bash
ping 192.168.7.10
sudo mount -t nfs 192.168.7.10:/mnt/storage/Media /mnt/nas-media
journalctl -u mnt-nas-media.mount -f
```

### WireGuard
```bash
sudo wg show
journalctl -u wg-quick@wg0 -f
sudo systemctl restart wg-quick@wg0
```

### Containers
```bash
podman logs <name>
podman-compose down && podman-compose up -d
```

### Permissions
```bash
sudo chown -R 1000:1000 ~/appdata
sudo semanage fcontext -a -t container_file_t "~/appdata(/.*)?"
sudo restorecon -Rv ~/appdata
```

### Updates
```bash
sudo rpm-ostree rollback
sudo systemctl reboot
```

---

## Next Steps

1. Configure web UIs
2. Set up Nginx Proxy Manager via VPS tunnel
3. Add SSL certificates
4. Schedule backups for appdata
5. (Optional) Monitoring + Fail2ban

For more info, see the [main README](https://github.com/zoro11031/homelab-coreos-minipc#).