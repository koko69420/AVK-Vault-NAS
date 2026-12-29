# AVK-Vault: DIY Enterprise-Grade Home NAS & Self-Hosted Server

[![OS: Debian 13.8](https://img.shields.io/badge/OS-Debian%2013.8%20(Trixie)-A81D33.svg?logo=debian)](https://www.debian.org/)
[![Kernel: 7.3.4](https://img.shields.io/badge/Kernel-7.3.4%2Bdeb13--amd64-FCC624.svg?logo=linux&logoColor=black)](https://www.kernel.org/)
[![NAS: OpenMediaVault 8.8.4](https://img.shields.io/badge/NAS-OpenMediaVault%208.8.4-3B82F6.svg)](https://www.openmediavault.org/)
[![Storage: MergerFS + SnapRAID](https://img.shields.io/badge/Storage-MergerFS%202.42%20%2B%20SnapRAID%2012.4-EA580C.svg)](#5-storage-subsystem-mergerfs-nvme-write-cache--snapraid)
[![Docker: CE 29.10](https://img.shields.io/badge/Docker-CE%2029.10.1-2496ED.svg?logo=docker&logoColor=white)](https://www.docker.com/)
[![CPU: Intel i5-7500 QuickSync](https://img.shields.io/badge/CPU-Intel%20i5--7500%20(QuickSync)-0071C5.svg?logo=intel)](https://www.intel.com/)
[![LAN: 1000BASE-T Gigabit](https://img.shields.io/badge/LAN-1000%20Mb%2Fs%20Full--Duplex-16A34A.svg)](#7-networking-dns-ad-blocking--zero-trust-tailscale-vpn)
[![VPN: Tailscale 1.106](https://img.shields.io/badge/VPN-Tailscale%201.106.4%20Zero--Trust-1F2937.svg?logo=tailscale)](https://tailscale.com/)

A comprehensive, sanitized architectural blueprint, hardware specification, configuration reference, and operational playbook for **`AVK-Vault`** — a self-hosted Network-Attached Storage (NAS) appliance and multi-service home server.

Built on a refurbished enterprise tower desktop for a total investment of **~₹35,000 (~$420 USD)** including the host chassis, RAM, NVMe boot/cache SSD, and **13 TB raw enterprise SATA storage**, `AVK-Vault` delivers **8.2 TiB of usable pooled storage**, snapshot parity protection with automated bit-rot scrubbing, an NVMe-backed write cache, network-wide DNS ad-blocking, smart home automation, self-hosted AI photo management, an automated media pipeline with Intel QuickSync hardware acceleration, and a containerized modded Minecraft server platform — all with **zero vendor lock-in** and **zero public router port forwarding**.

> **Companion Offline Manual:** A publication-grade PDF edition of this documentation with vector architecture diagrams is included at [`AVK-Vault-NAS-Documentation.pdf`](./AVK-Vault-NAS-Documentation.pdf).
>
> **Privacy & Redaction Notice:** All personal names, account identifiers, email addresses, hardware serial numbers, MAC addresses, filesystem/OMV UUIDs, private LAN/Tailscale IP addresses, client hostnames, Tailnet domains, credentials, and private directory names have been removed or masked with `*`. See [Section 16](#16-security-privacy-redaction-notice--license) for details.

---

## Key Metrics at a Glance

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Raw / Usable Storage** | 13.0 TB raw / 8.2 TiB usable | 3× 3.0 TB data HDDs + 1× 4.0 TB parity HDD |
| **Pool Utilization** | ~4.9 TiB used / ~3.4 TiB free (59%) | ~289,384 tracked files in SnapRAID |
| **NVMe Tier** | 256 GB SSD (OS + 150 GB write cache) | Loopback `ext4` image at `/mnt/cache` |
| **Active Workloads** | 13 Docker containers + 1 custom HTTP daemon | ~4.5 GiB aggregate container RAM usage |
| **Host Memory** | 16 GB DDR4-2400 (non-ECC) | ~10 GiB available / page cache under steady load |
| **LAN Throughput** | 1000 Mb/s Full-Duplex (~930 Mbps `iperf3`) | Intel I219-LM (`eno1`), T568A re-crimped cabling |
| **Remote Access** | Tailscale 1.106.4 Zero-Trust Mesh VPN | 4-tier RBAC ACL policy; 0 forwarded router ports |
| **Build Investment** | ~₹35,000 (~$420 USD) | Complete host, RAM, NVMe, and 4 enterprise HDDs |

---

## Table of Contents

1. [Title, Metrics & Executive Summary](#avk-vault-diy-enterprise-grade-home-nas--self-hosted-server)
2. [System Architecture Overview](#2-system-architecture-overview)
3. [Hardware Specification & Telemetry](#3-hardware-specification--telemetry)
4. [Operating System, Partitioning & OpenMediaVault 8](#4-operating-system-partitioning--openmediavault-8)
5. [Storage Subsystem: MergerFS, NVMe Write Cache & SnapRAID](#5-storage-subsystem-mergerfs-nvme-write-cache--snapraid)
6. [File Sharing (Samba), Access Governance & Quotas](#6-file-sharing-samba-access-governance--quotas)
7. [Networking, DNS Ad-Blocking & Zero-Trust Tailscale VPN](#7-networking-dns-ad-blocking--zero-trust-tailscale-vpn)
8. [Docker Container Platform & Service Inventory](#8-docker-container-platform--service-inventory)
9. [Media Ecosystem: Jellyfin QuickSync & Automated \*arr Pipeline](#9-media-ecosystem-jellyfin-quicksync--automated-arr-pipeline)
10. [Self-Hosted Photo & Video Platform: Immich v2 Suite](#10-self-hosted-photo--video-platform-immich-v2-suite)
11. [Smart Home Automation: Home Assistant](#11-smart-home-automation-home-assistant)
12. [Modded Minecraft Server Platform & Direct Mods Distribution](#12-modded-minecraft-server-platform--direct-mods-distribution)
13. [Hardware Vetting, Monitoring & Operational Runbook](#13-hardware-vetting-monitoring--operational-runbook)
14. [Troubleshooting & Engineering Lessons Learned](#14-troubleshooting--engineering-lessons-learned)
15. [Repository Structure & Companion Documentation](#15-repository-structure--companion-documentation)
16. [Security, Privacy Redaction Notice & License](#16-security-privacy-redaction-notice--license)

---

## 2. System Architecture Overview

```mermaid
graph TD
    subgraph Client_Access ["Client Access Layer"]
        LAN["Gigabit Home LAN<br/>192.168.*.*/24 (1000 Mb/s)"]
        WAN["Tailscale Mesh VPN<br/>100.*.*.* (4-Tier Zero-Trust ACLs)"]
    end

    subgraph Host_System ["Host: HP EliteDesk 800 G3 TWR (16 GB DDR4 / i5-7500)"]
        OS["Debian 13.8 Trixie<br/>Kernel 7.3.4+deb13-amd64"]
        OMV["OpenMediaVault 8.8.4-1<br/>Samba 4.22.11 | Avahi | WSDD | Collectd"]
        MODS["mods-downloader.service<br/>Python 3 Direct Stream (:8099)"]

        subgraph Storage_Engine ["Storage & Parity Engine"]
            NVME["256 GB NVMe SSD<br/>OS (/) + 150 GB Write Cache (/mnt/cache)"]
            POOL["MergerFS 2.42 Union Pool<br/>/srv/mergerfs/mainstor (8.2 TiB)"]
            D1[("data1<br/>3.0 TB ext4")]
            D2[("data2<br/>3.0 TB ext4")]
            D3[("data3<br/>3.0 TB ext4")]
            PARITY[("parity<br/>4.0 TB SnapRAID 12.4")]
        end

        subgraph Docker_Platform ["Docker CE 29.10.1 (13 Active Containers)"]
            PIHOLE["Pi-hole v6<br/>DNS :53 | Web :8085"]
            HASS["Home Assistant 2026.9<br/>host net :8123 | D-Bus"]
            JELLY["Jellyfin 10.11.8<br/>Intel QSV (/dev/dri) :8096"]
            ARR["*arr Media Suite<br/>Prowlarr :9696 | Sonarr :8989<br/>Radarr :7878 | FlareSolverr :8191"]
            QBIT["qBittorrent 5.2.0<br/>Web :8080 | P2P :6881"]
            IMMICH["Immich v2.7.5 Suite<br/>Web :2283 | ML | PG14+VectorChord | Valkey 9"]
            MC["NeoForge 26.3 Manager<br/>Game :25565 | Web :8088"]
        end
    end

    LAN -->|"1000BASE-T (eno1)"| OS
    WAN -->|"WireGuard Encrypted"| OS
    OS --- OMV
    OS --- MODS
    NVME -->|"mover.sh (1-min cron, rsync)"| POOL
    POOL --- D1
    POOL --- D2
    POOL --- D3
    D1 -.->|"Daily 03:00 Sync + Scrub"| PARITY
    D2 -.->|"Daily 03:00 Sync + Scrub"| PARITY
    D3 -.->|"Daily 03:00 Sync + Scrub"| PARITY
    ARR --> QBIT
    QBIT -->|"Atomic Hardlinks"| JELLY
    Docker_Platform --- POOL
```

### Core Design Philosophy

| Principle | Architectural Choice | Practical Benefit |
| :--- | :--- | :--- |
| **Zero Vendor Lock-In** | Standard Debian 13 + OpenMediaVault 8 + Docker Compose | Every service is declarative, portable, and inspectable with standard Linux tools |
| **Failure Isolation** | Independent `ext4` data drives instead of striped RAID / ZFS | Losing two drives simultaneously only loses files on those disks; surviving drives mount read/write on any Linux PC |
| **Targeted Spin-Up** | MergerFS JBOD pooling with SnapRAID snapshot parity | Reading a movie spins up one HDD instead of waking the entire array |
| **NVMe Burst Absorption** | 150 GB loopback `ext4` cache branch + parallel `rsync` mover | SMB bursts land at SSD speed and drain asynchronously to the least-full HDD |
| **Zero-Trust Remote Access** | Tailscale WireGuard mesh with default-deny ACLs | No router port forwards, no public IP exposure, strict per-tier port isolation |
| **Zero-Copy Media Pipeline** | Single MergerFS pool shared by qBittorrent, Sonarr, Radarr, and Jellyfin | Instant atomic hardlinks allow continuous seeding without doubling storage use |

---

## 3. Hardware Specification & Telemetry

The platform repurposes an **HP EliteDesk 800 G3 Tower (TWR)** enterprise desktop chosen for tool-less 3.5" drive bays, low idle acoustics, integrated Intel QuickSync transcoding, and native SATA expandability.

### Bill of Materials & Platform Specifications

| Component | Specification | Operational Role & Notes |
| :--- | :--- | :--- |
| **Chassis & System** | HP EliteDesk 800 G3 TWR (Desktop Tower) | Enterprise tool-less tower chassis; BIOS `P01 Ver. 02.06` (`2017-06-09`) |
| **Motherboard** | HP `8298` (KBC Version `06.15`) | Intel 200 Series PCH chipset (`AHCI` SATA, `xHCI` USB 3.0) |
| **Processor (CPU)** | Intel Core i5-7500 @ 3.40 GHz (turbo 3.80 GHz) | 4 cores / 4 threads, 65 W TDP, Intel VT-x enabled, min clock 800 MHz |
| **Integrated GPU** | Intel HD Graphics 630 (rev 04) | QuickSync / VA-API 1.23 hardware media acceleration (`/dev/dri/renderD128`) |
| **Memory (RAM)** | 16 GB (2× 8 GB Samsung DDR4-2400 MT/s) | Non-ECC dual-channel; ~5.2 GiB active use, ~10 GiB available/page cache |
| **Network Interface** | Intel Ethernet Connection (5) I219-LM (`eno1`) | 1000BASE-T full-duplex, Wake-on-LAN `g` enabled, MAC `**:**:**:**:**:**` |
| **Audio / USB** | Intel 200 Series PCH HD Audio & USB 3.0 xHCI | Unused for headless operation; USB root hubs available for expansion |
| **Boot & Cache SSD** | 256 GB (238.5 GiB) Lite-On `CA5-8D256` NVMe | PCIe NVMe SSD; EFI, Debian `/`, Docker data-root, DBs, and 150 GB `/cache.img` |
| **Data Drive 1 (`data1`)** | 3.0 TB (2.7 TiB) HP Enterprise SATA (`MB3000GBUCK`) | 7200 RPM, 3.5", SATA 6.0 Gb/s link, `ext4` with POSIX ACLs & quotas |
| **Data Drive 2 (`data2`)** | 3.0 TB (2.7 TiB) HP Enterprise SATA (`MB3000ECWCT`) | 7200 RPM, 3.5", SATA 3.0 Gb/s link, `ext4` with POSIX ACLs & quotas |
| **Data Drive 3 (`data3`)** | 3.0 TB (2.7 TiB) HP Enterprise SATA (`MB3000EBKAB`) | 7200 RPM, 3.5", SATA 3.0 Gb/s link (Seagate Constellation ES.2), `ext4` |
| **Parity Drive (`parity`)** | 4.0 TB (3.6 TiB) HP Enterprise SATA (`MB4000ECWCU`) | 7200 RPM, 3.5", SATA 3.0 Gb/s link; dedicated SnapRAID parity file |
| **Total Build Cost** | **~₹35,000 (~$420 USD)** | Includes refurbished host, RAM, NVMe SSD, and all 4 enterprise HDDs |

> **Hardware Note:** The NVMe PCI controller reports `Lite-On Technology Corporation CA5-8D512` at the PCI subsystem level while the drive model reports `LITEON CA5-8D256` (256 GB raw capacity). All hardware serial numbers (`********`), Machine ID, Product UUID, and Boot ID are intentionally redacted.

### Live SMART Health & Drive Telemetry

Captured directly via `smartctl -i -H -A` across all five storage devices (zero mutating operations):

| Slot / Role | Device | Model | Capacity | Interface Link | Temp | Power-On Hours | Wear / Realloc / Pending / Uncorr | SMART Health |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **OS / Cache** | `/dev/nvme0n1` | `LITEON CA5-8D256` | 256 GB | PCIe NVMe | 24°C | 673 hrs | 13% used / 0 media errors | `PASSED` |
| **`data1`** | `/dev/sdc` | `MB3000GBUCK` | 3.00 TB | SATA 2.6 @ 6.0 Gb/s | 32°C | 14,456 hrs | 0 / 0 / 0 | `PASSED` |
| **`data2`** | `/dev/sdb` | `MB3000ECWCT` | 3.00 TB | SATA 3.0 @ 3.0 Gb/s | 33°C | 5,793 hrs | 0 / 0 / 0 | `PASSED` |
| **`data3`** | `/dev/sda` | `MB3000EBKAB` | 3.00 TB | SATA 3.0 @ 3.0 Gb/s | 32°C | 26,622 hrs | 0 / 0 / 0 | `PASSED` |
| **`parity`** | `/dev/sdd` | `MB4000ECWCU` | 4.00 TB | SATA 3.0 @ 3.0 Gb/s | 33°C | 5,986 hrs | 0 / 0 / 0 | `PASSED` |

> **Operational Observation:** Linux block device letters (`/dev/sdX`) can shift across reboots; all `/etc/fstab`, MergerFS, SnapRAID, and `smartctl-hdparm` references bind strictly by **filesystem UUID** or **`/dev/disk/by-id/`**. Notice the mapping above reflects the live boot state (`sdc` = `data1`, `sdb` = `data2`, `sda` = `data3`, `sdd` = `parity`).

### CPU Governor & Enterprise HDD Tuning

* **CPU Frequency Scaling:** Active scaling governor is configured to `performance` (`800 MHz` min – `3.80 GHz` max) for responsive SMB encryption, DNS resolution, Docker bursts, and Minecraft tick stability.
* **Disk Parameter Tuning (`smartctl-hdparm.service`):** Executed at startup via `/etc/smartmontools/hdparm.d/` scripts (generated by OMV) for all four enterprise SATA HDDs:
  ```sh
  smartctl --set=aam,254 --set=apm,128 --set=standby,off --set=wcache,on /dev/disk/by-id/ata-<MODEL>_********
  ```
  * `aam,254`: Maximum performance Automatic Acoustic Management.
  * `apm,128`: Balanced Advanced Power Management without aggressive head parking.
  * `standby,off`: Disables firmware idle spin-down timers to prevent excessive load/unload cycles under 24/7 Docker/SnapRAID workloads.
  * `wcache,on`: Enables volatile write cache for sustained sequential throughput.

---

## 4. Operating System, Partitioning & OpenMediaVault 8

### Core Software Platform

| Layer | Software / Version | Configuration Details |
| :--- | :--- | :--- |
| **Operating System** | Debian GNU/Linux `13.8` (`trixie`) | 64-bit `x86_64`, headless server install |
| **Linux Kernel** | `7.3.4+deb13-amd64` (Debian backports) | `PREEMPT_DYNAMIC`, updated from earlier `7.0.x` kernel |
| **NAS Control Plane** | OpenMediaVault `8.8.4-1` | Web GUI on `:80`, SaltStack state deployment |
| **Networking Stack** | `systemd-networkd` + Netplan v2 | DHCPv4 (router static reservation) on `eno1`, IPv6 DHCP off |
| **Time Sync** | `chrony` (`chronyd.service`) | `ntp.service` and `systemd-timesyncd.service` masked |
| **Telemetry / Graphs** | `collectd` + `rrdcached` | Plugins: `cpu`, `df`, `interface`, `load`, `memory`, `rrdcached`, `syslog`, `unixsock`, `uptime` |
| **Scheduled Maintenance** | systemd timers + cron | `fstrim.timer` (weekly SSD TRIM), `e2scrub_all.timer` (weekly ext4 scrub), `apt-daily-upgrade.timer` |
| **Discovery Services** | `avahi-daemon 0.8` + `wsdd-server 0.8` | Zero-conf mDNS (macOS/Linux) and WS-Discovery (Windows 10/11) |
| **SSH Daemon** | OpenSSH on `:22` | Key + password auth enabled (strictly restricted to Admin tier via Tailscale ACLs) |

### Installed OpenMediaVault & OMV-Extras Plugins

| Package | Version | Purpose |
| :--- | :--- | :--- |
| `openmediavault` | `8.8.4-1` | Core web management console, RPC engine, user/share/disk orchestration |
| `openmediavault-omvextrasorg` | `8.0.3` | Enables community plugin repository & Docker/Compose integration |
| `openmediavault-mergerfs` | `8.0.3` | Manages `/srv/mergerfs/mainstor` union mount systemd unit |
| `openmediavault-snapraid` | `8.0.3` | Manages SnapRAID array configuration & diff/scrub rules |
| `openmediavault-compose` | `8.1.22` | Docker Compose integration & backup/update cron hooks |
| `openmediavault-cterm` | `8.0.2` | Browser-based container terminal access |
| `openmediavault-sharerootfs` | `8.0.1-1` | Exposes root filesystem for OMV shared folder references if needed |
| `openmediavault-salt` | `8.1.0` | SaltStack deployment modules for Samba, systemd, and monitoring |

### Partition Layout & Mount Table

| Device / Source | Size | Filesystem | Mount Point | Key Mount Options | Live Usage |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/dev/nvme0n1p1` | 976 MiB | `vfat` | `/boot/efi` | `umask=0077` | <1% used |
| `/dev/nvme0n1p2` | 229.9 GiB | `ext4` | `/` | `errors=remount-ro` | 33 GiB / 226 GiB (16%) |
| `/dev/nvme0n1p3` | 7.7 GiB | `swap` | `[SWAP]` | `sw` | 1.6 GiB used |
| `/cache.img` (`loop0`) | 150 GiB | `ext4` | `/mnt/cache` | `loop,defaults` | 2.9 MiB / 147 GiB (1%) |
| `data1` (`UUID=****-****`) | 2.7 TiB | `ext4` | `/srv/dev-disk-by-uuid-****` | `defaults,nofail,user_xattr,usrquota,grpquota,acl` | 1.7 TiB (61%) |
| `data2` (`UUID=****-****`) | 2.7 TiB | `ext4` | `/srv/dev-disk-by-uuid-****` | `defaults,nofail,user_xattr,usrquota,grpquota,acl` | 1.6 TiB (60%) |
| `data3` (`UUID=****-****`) | 2.7 TiB | `ext4` | `/srv/dev-disk-by-uuid-****` | `defaults,nofail,user_xattr,usrquota,grpquota,acl` | 1.6 TiB (60%) |
| `parity` (`UUID=****-****`) | 3.6 TiB | `ext4` | `/srv/dev-disk-by-uuid-****` | `defaults,nofail,user_xattr,usrquota,grpquota,acl` | 1.7 TiB (46%) |
| `mainstor:<pool-uuid>` | 8.2 TiB | `fuse.mergerfs` | `/srv/mergerfs/mainstor` | See MergerFS policy table below | 4.9 TiB (59%) |

> **System State Note:** `df` reports 3.4 TiB free across the pooled `mainstor` filesystem. `/cache.img` resides on the NVMe root partition (mounted as `/dev/loop0`) so incoming bursts never stall waiting on spinning disks.

---

## 5. Storage Subsystem: MergerFS, NVMe Write Cache & SnapRAID

Instead of rigid hardware RAID or ZFS vdevs, `AVK-Vault` combines **MergerFS `2.42.0`** (for transparent union pooling across independent `ext4` disks) with **SnapRAID `12.4`** (for snapshot parity, silent bit-rot detection, and bulk-delete protection).

```text
               ┌──────────────────────────────────────────────────────────────┐
               │               MergerFS 2.42 Union Pool: mainstor             │
               │        Mount: /srv/mergerfs/mainstor  (8.2 TiB Usable)       │
               │      Branch order: /mnt/cache : data1 : data2 : data3        │
               └───────────────────────────────┬──────────────────────────────┘
                                               │
           ┌───────────────────────────────────┼───────────────────────────────────┐
           │ (1st write branch: ff)            │ (drained every 1 min by mover.sh) │
┌──────────▼──────────┐             ┌──────────▼──────────┐             ┌──────────┴──────────┐
│  /mnt/cache (NVMe)  │             │  data1 / data2 / d3 │             │   Atomic Hardlinks  │
│  150 GB /cache.img  ├────────────►│  3× 3.0 TB ext4     │◄────────────┤  torrents <-> media │
│   (loop0, ext4)     │  rsync -aXR │  usrquota,grpquota  │  same inode │   zero extra space  │
└─────────────────────┘  + lsof chk └──────────┬──────────┘             └─────────────────────┘
                                               │
                                               │ Daily 03:00 AM (snapraid-auto-sync.sh)
                                               │ Delete Guard: abort if removed > 500
                                               ▼
                                    ┌─────────────────────┐
                                    │   parity (4.0 TB)   │
                                    │   snapraid.parity   │
                                    │  + 3× .content DBs  │
                                    └─────────────────────┘
```

### MergerFS `2.42.0` Mount Unit & Runtime Policies

Configured via `/etc/systemd/system/srv-mergerfs-mainstor.mount` (generated by `openmediavault-mergerfs`):

```ini
[Unit]
Description = MergerFS mount for mainstor
After=network-fs.target zfs-mount.target
RequiresMountsFor=/srv/dev-disk-by-uuid-<data1-uuid>

[Mount]
What = mainstor:<pool-uuid>
Where = /srv/mergerfs/mainstor
Type = fuse.mergerfs
Options = branches=/mnt/cache:/srv/dev-disk-by-uuid-<data1-uuid>:/srv/dev-disk-by-uuid-<data2-uuid>:/srv/dev-disk-by-uuid-<data3-uuid>,category.create=ff,minfreespace=4G,fsname=mainstor:<pool-uuid>,defaults,cache.files=off

[Install]
WantedBy=multi-user.target
```

Verified live runtime extended attributes from `/srv/mergerfs/mainstor/.mergerfs`:

| Runtime Option (`user.mergerfs.*`) | Active Value | Engineering Purpose |
| :--- | :--- | :--- |
| `category.create` / `category.search` | `ff` (first found) | Directs all new file writes to `/mnt/cache` first for NVMe speed |
| `category.action` | `epall` (existing path, all) | Ensures `chmod`/`chown`/`unlink`/`rename` propagate consistently |
| `minfreespace` | `4294967296` (4 GiB) | Prevents individual branch exhaustion during large sequential writes |
| `moveonenospc` | `pfrd` | Relocates writes to a disk with space if a target hits `ENOSPC` |
| `cache.files` | `off` | Avoids double page-caching; preserves consistency for SMB & Docker |
| `cache.files.process-names` | `qbittorrent-nox\|rtorrent` | Selective exemption for high-IOPS torrent client processes |
| `cache.attr` / `cache.entry` | `1` / `1` | Short 1-second metadata cache reduces FUSE syscall overhead |
| `inodecalc` | `hybrid-hash` | Deterministic cross-branch inode calculation |
| `async-read` / `parallel-direct-writes` | `true` / `true` | Concurrent I/O across multi-core host and fast NVMe branch |
| `flush-on-close` | `opened-for-write` | Ensures written data flushes cleanly upon file descriptor close |
| `direct-io-allow-mmap` | `true` | Supports memory-mapped files required by SQLite/modern apps |
| `xattr` / `posix-acl` / `allow-idmap` | `passthrough` / `false` / `true` | Passes extended attributes straight to underlying `ext4` branches |
| `link-exdev` / `rename-exdev` | `passthrough` / `passthrough` | Allows applications to handle cross-device fallback cleanly |
| `scheduling-priority` | `-10` | Prioritizes FUSE daemon responsiveness under heavy CPU load |

### NVMe Write Cache & Parallel Cron Mover (`/usr/local/bin/mover.sh`)

To absorb high-speed Gigabit SMB writes without stalling on mechanical HDD seek latencies, `/mnt/cache` sits first in the MergerFS branch list. Incoming files are flushed deterministically every minute via root crontab (`* * * * * /usr/local/bin/mover.sh`).

**6-Stage Safety & Parallel Transfer Pipeline:**
1. **Non-Overlapping Lock:** Acquires an exclusive `flock` on `/var/lock/cache-mover.lock` so slow transfers never stack duplicate mover processes.
2. **Free-Space Snapshot:** Queries available KiB on all three underlying HDDs (`data1`, `data2`, `data3`) into an associative array.
3. **File Discovery & Exclusions:** Walks `/mnt/cache` skipping `.recycle` directories (`-not -path "*/\.recycle/*"`).
4. **Open-File Protection:** Runs `lsof -t "$file"` before queuing and again immediately before moving, ensuring files actively being written over Samba or by containers are never moved mid-write.
5. **Parallel Per-Drive Allocation:** Assigns each eligible file to the drive with the highest remaining projected free space (decrementing its tracked counter after each assignment), then spawns **exactly one background worker per HDD** running:
   ```bash
   rsync -aXR --remove-source-files "$rel_path" "$drive/"
   ```
   Using `-aXR` preserves relative directory trees, permissions, timestamps, ownership, and extended attributes while deleting each source file only after verified transfer.
6. **Delayed Empty Directory Cleanup:** Removes empty directories inside `/mnt/cache` only if untouched for at least 30 minutes (`find /mnt/cache -mindepth 1 -type d -empty -mmin +30 -delete`), avoiding races with active directory creation.

> **Legacy Daemon Note:** An earlier event-driven `inotifywait` service (`cache-mover.service` calling `/usr/local/bin/cache-mover.sh`) remains installed on disk but is intentionally **disabled and inactive**. The cron-driven `mover.sh` replaced it for deterministic locking, `lsof` open-file safety, and parallel per-drive queuing. Manual array rebalancing across disks is also available via `/usr/local/bin/mergerfs.balance`.

### SnapRAID `12.4` Parity & Automated Delete Guard

SnapRAID computes snapshot parity across the three data disks onto the dedicated 4.0 TB parity drive, storing **three redundant `snapraid.content` copies** (one on each data disk) plus a copy inside the pool root.

* **Live Array State:** `289,384` files tracked (`5,243 GB` used / `3,672 GB` free across `data1`–`data3`, ~59% utilization, 186 fragmented files, `0.0 GB` wasted, **0 errors detected**).
* **Configuration Highlights** (`/etc/snapraid.conf`, symlinked from OMV-generated array config):
  * `autosave 10` (saves parity progress every 10 GB)
  * `nohidden` (skips hidden dotfiles/directories)
  * Exclusions: `*.unrecoverable`, `lost+found/`, `aquota.user`, `aquota.group`, `/tmp/`, `.content`, `*.bak`, `/snapraid.conf*`
  * OMV diff config (`/etc/snapraid-diff.conf`): `RUN_SCRUB=true`, `SCRUB_FREQUENCY_IN_DAYS=7`, `SCRUB_PERCENT=100`
* **Automated Daily Sync & Scrub** (`/etc/cron.d/snapraid-auto-sync` -> `0 3 * * * /usr/local/bin/snapraid-auto-sync.sh`):
  1. Checks PID lockfile (`/var/run/snapraid-auto-sync.lock`) to prevent concurrent SnapRAID runs.
  2. Executes `snapraid diff` and parses the `removed` file count.
  3. **500-File Delete Guard:** If `DELETED_COUNT > 500`, the script **aborts automatically (exit code 2)** and logs a warning to `/var/log/snapraid-auto-sync.log` — protecting parity from accidental bulk deletions, ransomware, or an unmounted drive.
  4. Runs `snapraid sync` when within threshold.
  5. Runs an incremental `snapraid scrub -p 12 -o 10` (scrubbing 12% of blocks older than 10 days) to catch silent bit rot early.

### Boot-Order Protection for Docker Mounts

To prevent Docker containers from starting before MergerFS and creating empty bind-mount directories on the root NVMe SSD, a systemd drop-in exists at `/etc/systemd/system/docker.service.d/`:

```ini
[Unit]
After=local-fs.target <data1.mount> <data2.mount> <data3.mount> <parity.mount> srv-mergerfs-mainstor.mount
Wants=local-fs.target <data1.mount> <data2.mount> <data3.mount> <parity.mount> srv-mergerfs-mainstor.mount
```

---

## 6. File Sharing (Samba), Access Governance & Quotas

All network file sharing is consolidated onto **Samba `4.22.11` (SMB/CIFS)** managed via OpenMediaVault 8, with native Linux POSIX ACLs, network recycle bins, macOS Fruit extensions, and zero-conf discovery.

### Samba Global Configuration (`testparm -s --section-name=global`)

| Directive | Value | Purpose |
| :--- | :--- | :--- |
| `access based share enum` | `Yes` | Users only see shares they are explicitly authorized to access |
| `use sendfile` | `Yes` | Zero-copy kernel-to-socket transfers for Gigabit throughput |
| `socket options` | `TCP_NODELAY IPTOS_LOWDELAY` | Reduces latency for small metadata operations and browsing |
| `fruit:aapl` / `fruit:copyfile` | `yes` / `yes` | Optimal macOS Finder metadata, icons, and server-side copy |
| `fruit:nfs_aces` | `no` | Prevents conflicting NFS ACE mappings on macOS clients |
| `map to guest` | `Bad User` | Maps unauthenticated connections cleanly to the guest account (`nobody`) |
| `pam password change` | `Yes` | Synchronizes SMB and Linux PAM passwords |
| `load printers` / `disable spoolss` | `No` / `Yes` | Disables unused print spooling attack surface |
| `log file` / `max log size` | `/var/log/samba/log.%m` / `1000` | Per-client capped log rotation with `syslog` integration |
| `create mask` / `directory mask` | `0777` / `0777` | Base global mask (narrowed per-share by POSIX permissions/ACLs) |

### Anonymized Samba Share Matrix

> All personal user and private collaborative share identifiers below are anonymized.

| Share Label | Pool Path | Auth / Access Tier | Read-Only | Inherit ACLs / EA | Recycle Bin |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`Family`** | `/srv/mergerfs/mainstor/Family/` | Authenticated (`family` group + admins) | No | No / No | Enabled (unlimited size) |
| **`Friends`** | `/srv/mergerfs/mainstor/Friends/` | Authenticated (`friends` group + admin) | No | No / No | Enabled (unlimited size) |
| **`shared-collab-*`** | `/srv/mergerfs/mainstor/<redacted>/` | Restricted (2 specific users only) | No | **Yes / Yes** | Enabled (**4 GiB** max file size) |
| **`personal-user-1`** | `/srv/mergerfs/mainstor/<user-1>/` | Private (Admin-1 only) | No | No / No | Disabled |
| **`personal-user-2`** | `/srv/mergerfs/mainstor/<user-2>/` | Private (Admin-2 only) | No | No / No | Enabled (unlimited size) |
| **`personal-user-3`** | `/srv/mergerfs/mainstor/<user-3>/` | Private (Family-User-1 only) | No | No / No | Enabled (unlimited size) |
| **`personal-user-4`** | `/srv/mergerfs/mainstor/<user-4>/` | Private (Friend-User-1 only; **128 GB quota**) | No | No / No | Enabled (unlimited size) |
| **`personal-user-5`** | `/srv/mergerfs/mainstor/<user-5>/` | Private (Family-User-2 only) | No | No / No | Enabled (unlimited size) |
| **`Guest`** | `/srv/mergerfs/mainstor/Guest/` | **Zero Auth (`guest only = yes`)** | **Yes** | Yes / No | Disabled (`.keep` sentinel preserved) |
| **`jellyfin`** | `/srv/mergerfs/mainstor/jellyfin/` | Private (Admin-1 media library) | No | No / **Yes** | Disabled |
| **`torrents`** | `/srv/mergerfs/mainstor/torrents/` | Private (Admin-1 download ingest) | No | No / **Yes** | Disabled |

### Ext4 Filesystem Quotas

Kernel-level `ext4` user and group quotas (`usrquota,grpquota`) are active across the underlying data drives with a 7-day grace period:
* **Quota-Capped Friend Tier (`Friend-User-1`):** `120 GiB` soft limit (`125,829,120` KiB) / **`128 GiB` hard limit** (`134,217,728` KiB) enforced per drive.
* **Admin & Family Tiers:** Unlimited (`soft=0`, `hard=0`).
* **Shared Drives:** Uncapped to avoid charging collaborative media against individual quotas.

### Protocol Evaluation: NFSv4 vs. Samba

NFSv4 exports with explicit per-share `fsid` values were previously tested via OMV RPC for Linux desktop clients (legacy export entries remain defined in `/etc/exports`). However, coordinating UID/GID permissions across Windows, macOS, and Linux clients added operational friction without outperforming tuned Gigabit Samba (`use sendfile = yes`, `TCP_NODELAY`). Consequently, **`nfs-server` is currently stopped/inactive** and all day-to-day file sharing is standardized on Samba.

---

## 7. Networking, DNS Ad-Blocking & Zero-Trust Tailscale VPN

### Physical Network & Gigabit Troubleshooting Case Study

During initial bring-up, Samba transfers plateaued at ~94 Mbps (~11 MB/s) instead of wire-rate Gigabit speeds:

```mermaid
flowchart LR
    A["Initial Bottleneck<br/>~94 Mbps (~11 MB/s)"] --> B["Diagnostic<br/>ethtool eno1: 100BASE-TX"]
    B --> C["Root Cause<br/>Open/faulty pair in RJ45 plug"]
    C --> D["Remediation<br/>Re-crimped to TIA/EIA T568A"]
    D --> E["Link Restored<br/>1000BASE-T Full-Duplex"]
    E --> F["iperf3 Verified<br/>930 Mbps (~115 MB/s)"]
```

* **Interface:** Intel I219-LM (`eno1`), MAC `**:**:**:**:**:**`, `1000Mb/s` Full-Duplex, Wake-on-LAN `g` supported and active.
* **IP Addressing:** Static DHCP reservation on router (`192.168.*.*`, subnet `192.168.*.*/24`, gateway `192.168.*.1`). Router DHCP pool scoped to `192.168.*.25`–`192.168.*.254` to protect static infrastructure reservations.

### Pi-hole v6 Network-Wide DNS & Port 53 Resolution

* **Versions:** Container image tag `2026.07.2` — Pi-hole Core **`v6.4.3`**, Web **`v6.6`**, FTL **`v6.7`**.
* **Binding:** DNS listening on `0.0.0.0:53` (IPv4 & IPv6, TCP & UDP) with `FTLCONF_dns_listeningMode=ALL`; Web Admin UI on `:8085/admin`.
* **Upstream Resolvers:** Configured with redundant IPv4 + IPv6 public DNS (`1.1.1.1`, `1.0.0.1`, `8.8.8.8`, `8.8.4.4`, `208.67.222.222`, `208.67.220.220`, plus matching IPv6 addresses).
* **Router DNS Policy:** Primary DNS set to the NAS (`192.168.*.*`); secondary DNS intentionally left blank so clients never bypass Pi-hole blocking.
* **Port 53 Conflict Fix:** Debian's `systemd-resolved` stub listener normally holds `127.0.0.53:53`. Resolved cleanly via drop-ins under `/etc/systemd/resolved.conf.d/`:
  * `/etc/systemd/resolved.conf.d/adguardhome.conf` *(legacy filename retained)*: `DNSStubListener=no`
  * `/etc/systemd/resolved.conf.d/99-openmediavault-mdns.conf`: `MulticastDNS=no` (yields mDNS to Avahi)
  * Symlinked `/etc/resolv.conf` -> `/run/systemd/resolve/resolv.conf` (pointing host DNS to `192.168.*.*` with gateway fallback `192.168.*.1`).

### Zero-Trust Remote Access: Tailscale `1.106.4` Mesh VPN

All remote access flows over encrypted WireGuard tunnels using **Tailscale `1.106.4`** (MagicDNS hostname `avk-vault.tail******.ts.net`, IP `100.*.*.*`) with a **default-deny, 4-tier RBAC ACL policy**. Zero ports are forwarded on the home router.

```mermaid
graph LR
    subgraph Clients ["Tailscale Mesh Clients (100.*.*.*)"]
        ADM["Tier 1: group:admin<br/>Admin-1, Admin-2"]
        FAM["Tier 2: group:family_and_immich<br/>Family-User-1, Family-User-2"]
        FRD["Tier 3: group:friends_no_immich<br/>Friend-User-*, autogroup:shared"]
        GST["Tier 4: group:guests<br/>Guest-User-*"]
    end

    subgraph NAS_Ports ["avk-vault Services"]
        MGMT["Admin / Mgmt<br/>SSH :22 | All Ports *"]
        OMV_UI["OMV Password UI<br/>HTTP :80"]
        SMB["Samba File Shares<br/>445, 139, 137, 138"]
        JF["Jellyfin Streaming<br/>HTTP :8096"]
        IMM["Immich Photos<br/>HTTP :2283"]
        MC["Minecraft + Mods DL<br/>25565, 8099"]
    end

    ADM -->|"Full Access (*:*)"| MGMT
    ADM --> OMV_UI
    ADM --> SMB
    ADM --> JF
    ADM --> IMM
    ADM --> MC

    FAM --> OMV_UI
    FAM --> SMB
    FAM --> JF
    FAM --> IMM
    FAM --> MC
    FAM -.->|"Blocked"| MGMT

    FRD --> OMV_UI
    FRD --> SMB
    FRD --> JF
    FRD --> MC
    FRD -.->|"Blocked"| IMM
    FRD -.->|"Blocked"| MGMT

    GST -->|"Read-only Guest share"| SMB
    GST --> MC
    GST -.->|"Blocked"| OMV_UI
    GST -.->|"Blocked"| JF
    GST -.->|"Blocked"| IMM
    GST -.->|"Blocked"| MGMT
```

| Tier / Group | Allowed Ports on `avk-vault` | Explicitly Blocked | Notes |
| :--- | :--- | :--- | :--- |
| **`group:admin`** | `*:*` (all ports & devices) | None | Full SSH, OMV Admin, Docker, storage management |
| **`group:family_and_immich`** | `80`, `445`, `139`, `8096`, `2283`, `25565`, `8099` | `22` (SSH), admin UIs | OMV `:80` used strictly for self-service password change |
| **`group:friends_no_immich` + `autogroup:shared`** | `80`, `445`, `139`, `8096`, `25565`, `8099` | `2283` (Immich), `22` (SSH) | Isolated from personal/family photos |
| **`group:guests`** | `445`, `139`, `137`, `138`, `25565`, `8099` | `80`, `8096`, `2283`, `22` | Samba further restricts guest to read-only `Guest` share only |

<details>
<summary><strong>Click to expand sanitized Tailscale ACL Policy JSON template</strong></summary>

```json
{
	// 1. HOST ALIASES (Masked)
	"hosts": {
		"avk-vault":         "100.*.*.1",
		"workstation-admin": "100.*.*.2",
	},

	// 2. GROUPS & USERS (Anonymized)
	"groups": {
		"group:admin": [
			"admin-1@***.***",
			"admin-2@***.***",
		],
		"group:family_and_immich": [
			"family-1@***.***",
			"family-2@***.***",
		],
		"group:friends_no_immich": [
			"friend-1@***.***",
			"friend-2@***.***",
		],
		"group:guests": [
			"guest-1@***.***",
		],
	},

	// 3. DEFAULT-DENY ACCESS CONTROL RULES
	"acls": [
		// Rule 1: Admins - full network and host control
		{
			"action": "accept",
			"src":    ["group:admin"],
			"dst":    ["*:*"],
		},
		// Rule 2: OMV Web Portal (:80) for self-service password management
		{
			"action": "accept",
			"src":    ["group:admin", "group:family_and_immich", "group:friends_no_immich"],
			"dst":    ["avk-vault:80"],
		},
		// Rule 3: Family - SMB, Jellyfin, Immich (SSH blocked)
		{
			"action": "accept",
			"src":    ["group:family_and_immich"],
			"dst": [
				"avk-vault:445",
				"avk-vault:139",
				"avk-vault:8096",
				"avk-vault:2283",
			],
		},
		// Rule 4: Friends & shared users - OMV, SMB, Jellyfin (Immich & SSH blocked)
		{
			"action": "accept",
			"src":    ["group:friends_no_immich", "autogroup:shared"],
			"dst": [
				"avk-vault:80",
				"avk-vault:445",
				"avk-vault:139",
				"avk-vault:8096",
			],
		},
		// Rule 5: Minecraft server (:25565) & direct mods download (:8099)
		{
			"action": "accept",
			"src":    ["*", "autogroup:shared"],
			"dst": [
				"avk-vault:25565",
				"avk-vault:8099",
				"workstation-admin:*",
			],
		},
		// Rule 6: Guests - read-only Guest SMB share, Minecraft, and mods download only
		{
			"action": "accept",
			"src":    ["group:guests", "guest-1@***.***"],
			"dst": [
				"avk-vault:445",
				"avk-vault:139",
				"avk-vault:137",
				"avk-vault:138",
				"avk-vault:25565",
				"avk-vault:8099",
				"workstation-admin:25565",
			],
		},
	],
}
```

</details>

---

## 8. Docker Container Platform & Service Inventory

* **Engine:** Docker CE `29.10.1`, Compose Plugin `5.8.1`, Buildx `0.39.1`.
* **Daemon Configuration (`/etc/docker/daemon.json`):** `storage-driver: "overlay2"`, `data-root: "/var/lib/docker"`, `log-driver: "json-file"` with log rotation (`max-size: "50m"`, `max-file: "3"`).
* **Permissions Convention:** LinuxServer.io media and *arr containers run with `PUID=1000`, `PGID=100` (`users`), `TZ=Asia/Kolkata`, and `UMASK=002` (where applicable) for clean cross-service write access.

### Complete Active Service Inventory (Bare-Metal + 13 Containers)

| Service | Layer / Image | Version | Ports | Network | Restart Policy | Observed RAM | Role |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **OpenMediaVault** | Bare-metal | `8.8.4-1` | `80/tcp` | Host | systemd | — | NAS control plane, SMART, quotas, Samba |
| **Samba (`smbd`/`nmbd`)** | Bare-metal | `4.22.11` | `445, 139/tcp`, `137, 138/udp` | Host | systemd | — | Multi-tier SMB/CIFS file sharing |
| **`mods-downloader`** | Bare-metal Python 3 | Custom | `8099/tcp` | Host | systemd (`always`) | ~5 MiB | Direct attachment stream for `mods.zip` |
| **`pihole`** | `pihole/pihole:latest` | `2026.07.2` (FTL `6.7`) | `53/tcp+udp`, `8085->80/tcp` | `pihole_default` | `unless-stopped` | ~60 MiB | Network-wide DNS ad & tracker blocker |
| **`homeassistant`** | `ghcr.io/home-assistant/home-assistant:stable` | `2026.9.1` | `8123` (host) | `host` | `unless-stopped` | ~464 MiB | Smart home automation + mDNS/Bluetooth |
| **`jellyfin`** | `lscr.io/linuxserver/jellyfin:latest` | `10.11.8` | `8096/tcp` | `jellyfin_default` | `unless-stopped` | ~626 MiB | Media server w/ Intel QSV (`/dev/dri`) |
| **`prowlarr`** | `lscr.io/linuxserver/prowlarr:latest` | `2.6.5` | `9696/tcp` | `arr` | `unless-stopped` | ~157 MiB | Centralized indexer manager |
| **`sonarr`** | `lscr.io/linuxserver/sonarr:latest` | `4.0.20` | `8989/tcp` | `arr` | `unless-stopped` | ~183 MiB | Automated TV series management |
| **`radarr`** | `lscr.io/linuxserver/radarr:latest` | `6.4.4` | `7878/tcp` | `arr` | `unless-stopped` | ~192 MiB | Automated movie management |
| **`flaresolverr`** | `ghcr.io/flaresolverr/flaresolverr:latest` | `v3.5.2` | `127.0.0.1:8191/tcp` | `arr` | `unless-stopped` | ~390 MiB | Local-only challenge solver proxy for Prowlarr |
| **`qbittorrent`** | `lscr.io/linuxserver/qbittorrent:latest` | `5.2.0` | `8080/tcp`, `6881/tcp+udp` | `qbittorrent_default` | `unless-stopped` | ~38 MiB | BitTorrent download/seeding client |
| **`immich_server`** | `ghcr.io/immich-app/immich-server:v2` | `v2.7.5` | `2283/tcp` | `immich_default` | `always` | ~621 MiB | Photo/video backup API & web UI |
| **`immich_machine_learning`** | `ghcr.io/immich-app/immich-machine-learning:v2` | `v2` | internal | `immich_default` | `always` | ~85 MiB | Face clustering & CLIP semantic search |
| **`immich_postgres`** | `ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0` | PG `14` | internal `5432` | `immich_default` | `always` | ~368 MiB | Vector-enabled relational database (NVMe) |
| **`immich_redis`** | `docker.io/valkey/valkey:9` | `9` | internal `6379` | `immich_default` | `always` | ~16 MiB | Valkey job queue & session cache |
| **`neoforge-mc-manager`** | `neoforge-server-manager:26.3` (local build) | MC `26.3` | `25565/tcp`, `8088/tcp` | `bridge` | `unless-stopped` | ~1.51 GiB | Modded NeoForge server + web dashboard |

> **Future / Inactive Profiles:** `/opt/arr/compose.yaml` also defines `lidarr` (`:8686`) and `lazylibrarian` (`:5299`) under Docker Compose `profiles: [future]`. They are **not currently deployed or running**. Legacy `/root/dd-archive/` and `/root/threadfin/` Compose directories also exist on disk but are retired.

### Persistent Stack Layout & Sizes (`/opt/` & `/root/`)

| Path | Approximate Size | Contents |
| :--- | :--- | :--- |
| `/opt/jellyfin` | ~5.8 GiB | Jellyfin metadata, transcode cache, artwork, SQLite DB |
| `/root/minecraft-neoforge-server` | ~802 MiB | NeoForge 26.3 binaries, 83 mods, worlds, custom web manager |
| `/opt/immich` | ~711 MiB | Compose config, `.env`, and NVMe-backed PostgreSQL database |
| `/opt/pihole` | ~683 MiB | Pi-hole v6 `etc-pihole` gravity DB and query logs |
| `/opt/arr` | ~420 MiB | Prowlarr, Sonarr, and Radarr SQLite DBs and configs |
| `/opt/qbittorrent` | ~51 MiB | qBittorrent state and resume data |
| `/opt/homeassistant` | ~34 MiB | Home Assistant YAML, recorder DB, integrations |
| `/opt/mods-server` | ~8 KiB | Standalone Python 3 download daemon script |

---

## 9. Media Ecosystem: Jellyfin QuickSync & Automated `*arr` Pipeline

### Intel QuickSync Hardware Transcoding (Jellyfin `10.11.8`)

Jellyfin receives direct GPU device pass-through (`/dev/dri:/dev/dri`, exposing `card0` and `renderD128` owned by `root:render`). Verified inside the container via `/usr/lib/jellyfin-ffmpeg/vainfo`:

* **Driver:** `Intel iHD driver for Intel(R) Gen Graphics - 25.4.6` (`VA-API 1.23.0`)
* **Encoding Config:** `<HardwareAccelerationType>qsv</HardwareAccelerationType>`, `<VaapiDevice>/dev/dri/renderD128</VaapiDevice>` (note: `<EnableHardwareEncoding>` and `<EnableTonemapping>` are currently `false` in `encoding.xml`, using QSV decode with software fallback where needed).
* **Verified Profiles:** MPEG-2 (Simple/Main VLD & EncSlice), H.264 (Main/High VLD, EncSlice, FEI, EncSliceLP), and VideoProc acceleration via HD Graphics 630.

### Automated `*arr` Pipeline & Atomic Hardlinks

```mermaid
flowchart LR
    PROW["Prowlarr 2.6.5<br/>(:9696)"] -->|"Indexers"| SONARR["Sonarr 4.0.20<br/>(:8989 TV)"]
    PROW -->|"Indexers"| RADARR["Radarr 6.4.4<br/>(:7878 Movies)"]
    FLARE["FlareSolverr v3.5.2<br/>(127.0.0.1:8191)"] -.->|"Challenge Proxy"| PROW
    SONARR -->|"tv category"| QBIT["qBittorrent 5.2.0<br/>(:8080 / :6881)"]
    RADARR -->|"movie category"| QBIT
    QBIT -->|"Downloads"| TORR["/data/torrents<br/>(MergerFS pool)"]
    TORR -->|"Atomic Hardlink<br/>(Same Device & Inode)"| LIB["/data/jellyfin<br/>(MergerFS pool)"]
    LIB --> JELLY["Jellyfin 10.11.8<br/>(:8096, QSV)"]
    SONARR -.->|"Soft Delete"| RECY["/data/recycle-arr"]
    RADARR -.->|"Soft Delete"| RECY
```

* **DNS Consistency:** Every container on the `arr` bridge network explicitly sets `dns: [192.168.*.*, 1.1.1.1]` so internal/external resolution stays reliable.
* **Local-Only FlareSolverr:** Bound strictly to `127.0.0.1:8191` so it is never exposed on LAN or Tailscale.
* **Wiring Automation (`/root/arr-link.py`):** Python helper script that authenticates to qBittorrent, reads XML API keys from Sonarr/Radarr configs, creates download categories, and links root folders (`/data/jellyfin/tvshows`, `/data/jellyfin/movies`), torrent save paths (`/data/torrents/...`), and recycle staging (`/data/recycle-arr`).
* **Zero-Copy Hardlink Verification:** Because both `/srv/mergerfs/mainstor/torrents` and `/srv/mergerfs/mainstor/jellyfin` sit inside the same MergerFS mount, hardlinks execute instantaneously with identical device ID and inode:
  ```bash
  stat -c "device: %d inode: %i" /srv/mergerfs/mainstor/torrents/sample.mkv
  stat -c "device: %d inode: %i" /srv/mergerfs/mainstor/jellyfin/Movies/sample.mkv
  # Expected: identical device ID and inode number
  ```

---

## 10. Self-Hosted Photo & Video Platform: Immich v2 Suite

The **Immich `v2.7.5`** stack provides private, self-hosted photo/video backup, facial recognition, and CLIP semantic vector search across four orchestrated containers on the isolated `immich_default` network (`restart: always`, all with active healthchecks):

| Container | Image | Purpose & Storage |
| :--- | :--- | :--- |
| **`immich_server`** | `ghcr.io/immich-app/immich-server:v2` | Web UI & mobile backup API on `:2283`; bulk media on `/srv/mergerfs/mainstor/immich` |
| **`immich_machine_learning`** | `ghcr.io/immich-app/immich-machine-learning:v2` | Inference engine for facial clustering & smart search; cached in Docker volume `immich_model-cache` |
| **`immich_postgres`** | `postgres:14-vectorchord0.4.3-pgvectors0.2.0` *(pinned SHA)* | Relational + vector embeddings DB (`--data-checksums`, `shm_size: 128mb`) stored on **NVMe** (`/opt/immich/postgres`) |
| **`immich_redis`** | `docker.io/valkey/valkey:9` *(pinned SHA)* | High-speed job queue and cache (`redis-cli ping` healthcheck) |

### Storage Split Architecture & Bulk Import
* **NVMe for Random I/O:** PostgreSQL data resides on the NVMe SSD (`/opt/immich/postgres`) — keeping thumbnails, API queries, and vector searches fast and complying with Immich's requirement against network/FUSE-backed DBs.
* **HDD Pool for Bulk Media:** Original uploads (`UPLOAD_LOCATION`) write to `/srv/mergerfs/mainstor/immich`, inheriting SnapRAID parity protection and NVMe write caching.
* **CLI Ingest Tool:** `immich-go` is installed at `/usr/local/bin/immich-go` for bulk archive imports.

---

## 11. Smart Home Automation: Home Assistant

* **Container:** `ghcr.io/home-assistant/home-assistant:stable` (`2026.9.1`).
* **Networking:** Runs with `network_mode: host` (listening on `:8123`) so mDNS/Zeroconf, SSDP, and local IoT device discovery function natively without NAT reflection issues.
* **Hardware Integration:** Mounts `/run/dbus:/run/dbus:ro` and `/etc/localtime:/etc/localtime:ro` with `privileged: true` for Bluetooth and host-level integration access.
* **Persistence:** All YAML configurations, automations, and SQLite recorder state persist under `/opt/homeassistant/config` (~34 MiB).

---

## 12. Modded Minecraft Server Platform & Direct Mods Distribution

A custom containerized **NeoForge `26.3` (`26.3.0.95`)** modded Minecraft server built on **`eclipse-temurin:25-jdk` (Java 25)** runs alongside a custom Python 3 Web Management Dashboard and a dedicated bare-metal modpack download daemon.

### Server Runtime & JVM Tuning

* **Container:** `neoforge-mc-manager` (`init: true`, `stop_grace_period: 45s`, `restart: unless-stopped`, game port `:25565`, dashboard `:8088`).
* **Modpack:** **83 NeoForge 26.3 mods** (world-gen via Biomes O' Plenty + TerraBlender, Chunky, FallingTree, Easy Villagers, Waystones, Jade, JEI, Xaero's World Map & Minimap, FerriteCore, Spark, Simple Copper Pipes, Copper Hopper, Diagonal Fences, Construction Sticks, Sticky Redstone, Throwable Torches, and more).
* **Server Settings (`server.properties`):** `gamemode=survival`, `difficulty=normal`, `max-players=20`, `view-distance=10`, `simulation-distance=10`, `pvp=true`, `white-list=false`, `online-mode=false` *(safe only because network entry is gated exclusively by Tailscale ACLs + LAN)*.
* **World Management:** Supports multiple isolated worlds under `/root/minecraft-neoforge-server/worlds/` (e.g., `world-primary`, `world-secondary`, active world configurable via dashboard).
* **G1GC JVM Flags (`user_jvm_args.txt`):**
  ```text
  -Xms2G -Xmx8G
  -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200
  -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC
  -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M
  -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4
  -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90
  -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32
  -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1
  ```

### Graceful Lifecycle Handling (`entrypoint.sh`) & `mcmanager` CLI

The container entrypoint installs `SIGTERM`/`SIGINT` traps that locate the active Java PID, inject `stop\r` into the `screen` session `mcneoserver`, poll up to **40 seconds** for chunk saves to finish cleanly, escalate to `SIGTERM` only if stalled, and then terminate the web dashboard.

A wrapper CLI is installed at `/usr/local/bin/mcmanager`:

| Command | Action |
| :--- | :--- |
| `mcmanager` / `mcmanager start` | Launches or restarts the container via `docker-run.sh` |
| `mcmanager stop` | Gracefully saves world chunks and stops the container |
| `mcmanager restart` | Stops cleanly and relaunches container + web dashboard |
| `mcmanager rebuild` | Rebuilds the Docker image (`docker-run.sh --rebuild`) and restarts |
| `mcmanager status` | Displays container state plus live JSON API status (world, players, RAM, CPU) |
| `mcmanager logs` | Follows `docker logs -f neoforge-mc-manager` |
| `mcmanager console` | Attaches interactively to the `mcneoserver` GNU `screen` session (`Ctrl+A`, `D` to detach) |
| `mcmanager web` | Prints LAN, Tailscale, Minecraft, and mods download URLs |

### Web Management Dashboard API (`:8088`)

Built with Python 3 `ThreadingHTTPServer` (`web/server.py`, zero external dependencies):
* **Monitoring & Console:** `/api/status`, `/api/players`, `/api/console/stream` (Server-Sent Events live log tail), `/api/command`, `/api/players/action`
* **Mods Management:** `/api/mods`, `/api/mods/toggle` (`.jar` ↔ `.jar.disabled`), `/api/mods/upload` (multipart), `/api/mods/delete`
* **Multi-World & Backups:** `/api/worlds`, `/api/worlds/switch`, `/api/worlds/create`, `/api/worlds/rename`, `/api/worlds/delete`, `/api/worlds/<name>/{settings,gamerules,border,live-action,backup}`, `/api/backups`, `/api/backups/download/<file>`, `/api/backups/restore`, `/api/backups/delete`
* **Configuration:** `/api/settings` (`server.properties`), `/api/jvm` (`user_jvm_args.txt`)

### Direct Mods Download Service (`mods-downloader.service`, `:8099`)

A lightweight bare-metal systemd service (`/opt/mods-server/server.py`) uses Python 3's threaded `SimpleHTTPRequestHandler` to serve the client `mods.zip` (~164 MiB) directly from `/srv/mergerfs/mainstor/Guest/mods.zip` with **no web interface** — hitting the URL immediately triggers an attachment download:

```text
HTTP Header: Content-Disposition: attachment; filename="mods.zip"
HTTP Header: Cache-Control: no-cache
Tailscale:   http://avk-vault.tail******.ts.net:8099/mods
LAN:         http://192.168.*.*:8099/mods
```

---

## 13. Hardware Vetting, Monitoring & Operational Runbook

### Pre-Deployment Drive & Memory Vetting Pipeline

Every enterprise HDD and RAM kit passed a structured burn-in procedure before entering production:

```mermaid
flowchart LR
    A["Physical Check<br/>PCB, SATA Pins, Labels"] --> B["SMART Baseline<br/>POH & Error Counters"]
    B --> C["SMART Short Test<br/>smartctl -t short"]
    C --> D["SMART Long Test<br/>smartctl -t long"]
    D --> E["Surface Burn-In<br/>badblocks -wsv"]
    E --> F["RAM Verification<br/>24h Memtest86+"]
    F --> G["Format ext4 & Deploy"]
```

* **Acceptance Gates:** `Reallocated_Sector_Ct` (`ID 5`) = `0`, `Current_Pending_Sector` (`ID 197`) = `0`, `Offline_Uncorrectable` (`ID 198`) = `0`, and `UDMA_CRC_Error_Count` (`ID 199`) monitored for cable integrity.

### Active Background Health & Maintenance

| Service / Cron | Schedule | Purpose |
| :--- | :--- | :--- |
| **`smartd` (`smartmontools`)** | Continuous | Alerts on attributes `5`, `197`, `198`; scheduled long self-test on `data1` |
| **`collectd` + `rrdcached`** | Continuous | Tracks CPU, load, memory, disk usage, network, and uptime graphs in OMV |
| **`snapraid-auto-sync`** | Daily `03:00` | `diff` -> 500-file delete guard -> `sync` -> 12% `scrub` |
| **`mover.sh`** | Every minute (`* * * * *`) | Drains `/mnt/cache` to least-full HDD using `lsof` + parallel `rsync` |
| **`fstrim.timer`** | Weekly (Mon `01:00`) | TRIMs unused blocks on the Lite-On NVMe SSD |
| **`e2scrub_all.timer`** | Weekly (Sun `03:10`) | Online `ext4` metadata integrity check |
| **`openmediavault-samba-recycle`** | Daily | Cleans expired files from SMB `.recycle` folders |
| **`openmediavault-apticron`** | Daily | Checks for Debian/OMV package security updates |

### Common Day-to-Day Administrative Commands

```bash
# Storage & Parity Health
snapraid status
snapraid diff
tail -n 50 /var/log/snapraid-auto-sync.log
getfattr -d /srv/mergerfs/mainstor/.mergerfs

# Drive Health & Quotas
smartctl -H -A /dev/sdX
repquota -a

# Docker Stack Inspection
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker stats --no-stream

# Minecraft Server Operations
mcmanager status
mcmanager console    # Ctrl+A, D to detach safely
mcmanager restart

# Direct Mods Download Service
systemctl status mods-downloader.service
```

---

## 14. Troubleshooting & Engineering Lessons Learned

| Issue Encountered | Root Cause | Verified Solution |
| :--- | :--- | :--- |
| **94 Mbps LAN transfer cap** | Open wire pair in hand-crimped RJ45 forced `eno1` to 100BASE-TX | Re-crimped to TIA/EIA T568A; `ethtool` confirmed 1000BASE-T, `iperf3` reached **930 Mbps** |
| **Pi-hole failed to bind `:53`** | `systemd-resolved` stub listener held `127.0.0.53:53` | Set `DNSStubListener=no` in `/etc/systemd/resolved.conf.d/` and symlinked `resolv.conf` to `/run/systemd/resolve/resolv.conf` |
| **SnapRAID daily sync halted** | Bulk folder cleanup removed >500 files (`1,259` detected) | **Delete Guard worked as designed** — aborted before corrupting parity; run manual `snapraid sync` after verifying deletions |
| **Docker empty bind-mount risk** | Docker could start before MergerFS mounted on reboot | Added systemd drop-in (`/etc/systemd/system/docker.service.d/`) with `After=`/`Wants=` on all HDD mounts + `srv-mergerfs-mainstor.mount` |
| **Minecraft failed to restart on world switch** | Web dashboard slept only 2 seconds after `stop`, while chunk save took ~4.5 s | Patched `stop_server(wait=True, timeout=30)` in `web/server.py` to poll until Java exits cleanly before relaunching |
| **Guest file share isolation** | Needed zero-auth read-only downloads without exposing private shares | Configured `[Guest]` with `guest ok = yes`, `guest only = yes`, `read only = yes`; combined with global `access based share enum = yes`, private shares stay hidden and return `NT_STATUS_ACCESS_DENIED` |

> **Current Maintenance Note:** As of the latest read-only audit, SnapRAID reported a sync paused at 99% after the Delete Guard intentionally aborted a run following a bulk cleanup of `1,259` files (threshold: `500`), and `16,642` files carry zero sub-second timestamps (`snapraid touch` candidate). No modifications were made during this audit.

---

## 15. Repository Structure & Companion Documentation

```text
AVK-Vault-NAS/
├── README.md                        # Comprehensive sanitized architecture & operations manual (this file)
├── AVK-Vault-NAS-Documentation.pdf  # Publication-grade offline PDF manual with vector diagrams
├── timeline_antigravity.txt         # Execution, network debugging, and container deployment log
├── timeline_chatgpt.txt             # Hardware vetting, architecture analysis, and build criteria
└── .gitignore                       # Repository ignore rules
```

---

## 16. Security, Privacy Redaction Notice & License

### Public Privacy & Redaction Standards
This repository is published as an open architectural reference. Before publication, all documentation undergoes a strict automated audit to remove or mask:
* Personal names, usernames, and real-world share names (replaced with generic tier/role labels such as `Admin-1`, `Family-User-*`, `personal-user-*`).
* Email addresses and Tailnet DNS suffixes (`admin-*@***.***`, `avk-vault.tail******.ts.net`).
* Private LAN and Tailscale IP addresses (`192.168.*.*`, `100.*.*.*`).
* Hardware serial numbers, BIOS/Machine/Boot/Product UUIDs, MAC addresses, and disk/OMV/MergerFS UUIDs (`********`, `**:**:**:**:**:**`, `****-****`).
* Client workstation/mobile hostnames, private Minecraft world names, credentials, API keys, tokens, and personal file listings.

### Security Posture Summary
* **No public port forwarding** — external access exists solely through authenticated Tailscale WireGuard tunnels.
* **Least-privilege ACLs** — SSH (`:22`) and OMV administration are blocked from non-admin tiers at the VPN layer.
* **Non-root media containers** — `*arr`, qBittorrent, and Jellyfin run as `PUID=1000`, `PGID=100`.
* **Localhost-only proxy** — FlareSolverr binds exclusively to `127.0.0.1:8191`.
* **Parity ransomware cushion** — SnapRAID's 500-file Delete Guard prevents automated overwriting of parity after sudden mass deletions.

### License
Personal home server architecture, configurations, and technical documentation. Shared publicly for educational and self-hosting reference; no separate OSS license file is currently declared in the repository.
