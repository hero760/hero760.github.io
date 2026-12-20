---
title: "Homelab Rebuild, Part 1: Stream, Don't Store"
date: 2026-12-19
categories:
  - Projects
  - Homelab
tags:
  - homelab
  - debian
  - docker
  - jellyfin
  - caddy
  - nuc
  - raid
description: >-
  A power event took out my 20 TB RAID-0 media server. Here's what I learned and
  why I rebuilt it smaller, as a low-power Debian and Docker box on an Intel
  NUC.
pin: false
---
My homelab has gone through a few versions over the years. The last one ended badly. This post covers how I got here, what went wrong, and why the new version is deliberately smaller.

## How it evolved

The lab has been through several platforms:

1. **Alpine Linux** on its own: lightweight, and a good teacher.
2. **A Proxmox VM**: virtualization flexibility I didn't end up needing much.
3. **Bare-metal Ubuntu Server**: simpler, and running Docker Compose directly on the host.

Each move was about removing layers I wasn't getting value from. That theme comes back later.

## The RAID-0 decision

The last build was a full-size desktop with two 10 TB spinning drives. I set them up as a striped pool (RAID-0) so I could use all 20 TB.

I knew the trade-off. A stripe has no redundancy, so losing either drive means losing everything. My reasoning was that the data was media, and media is replaceable. I'd rather have the capacity than spend half of it on a mirror.

Then a power event took out **both** drives.

The data loss turned out to matter less than I expected, which partly proved my original reasoning right. The real lesson was about hardware: **spinning disks don't handle sudden power loss well.** I had no UPS and nothing to shut the system down cleanly, so the drives took the full hit.

I chose not to rebuild it. Before buying replacement drives, I wanted to rethink what the lab was actually for.

## The rethink: stream, don't store

Looking back, most of that build existed to *store* things: big drives, a big case, and a big power draw running around the clock. What I actually wanted out of it was *access* to media and services.

So the new design flips the priority:

- **No bulk storage role.** The server isn't a NAS anymore.
- **Small and low-power.** It runs on an Intel NUC (NUC8i5BEH, Core i5-8259U) instead of a full desktop. I haven't measured it, but a mini PC with an SSD draws far less than a tower with spinning disks running all day.
- **Streaming-focused.** The services are about serving and accessing media, not hoarding it.

If spinning disks ever come back into the setup, they come with a UPS that can tell the server power has dropped and shut it down automatically. I'm not learning that one twice.

## Picking the OS

I looked at a few options before settling:

- **IncusOS:** an interesting immutable OS, but it's built around Incus, and I wanted a plain Docker host.
- **Fedora CoreOS:** a strong container-first design, but its provisioning workflow was more setup than I wanted for one box.
- **Debian:** stable, well-documented, and boring in the best way.

Debian won. It runs on bare metal on the NUC, with Docker installed from **Docker's official apt repository** rather than the distro package, so I get current releases straight from Docker.

## The foundation

A few small decisions to keep things tidy from day one:

```bash
# Give the box a role-based name
sudo hostnamectl set-hostname homelab

# One home for every Compose project, owned by my user
sudo mkdir -p /opt/docker
sudo chown blitz:blitz /opt/docker

```

- **The hostname describes the role,** so it'll still make sense if the hardware changes again.
- **All Compose projects live under** `/opt/docker`, owned by my regular user, so day-to-day work doesn't need `sudo`.
- **The server sits on its own server VLAN** on my UniFi network, separate from personal and IoT devices.

On top of that foundation, the first services are **Jellyfin** for media and **Caddy** as a reverse proxy providing HTTPS on the local network.

## What I took away

- **RAID-0 is a capacity decision, not a storage strategy.** It's fine when the data is truly disposable. Just accept upfront that you'll lose all of it at once.
- **Power protection is part of the storage design.** A UPS with automatic shutdown isn't optional once spinning disks are involved.
- **Losing the old build was a chance to rethink it.** Instead of rebuilding the same thing, I asked what the lab was actually for, and the answer was smaller than I expected.

## What's next

- **Config backups:** keeping Compose files and service settings in a Git repo, so a dead box costs me an afternoon instead of a rebuild from memory.
- **Monitoring and alerts:** basic uptime checks, so I find out a service is down before I go to use it.
- **Keeping it patched:** automatic security updates for Debian with `unattended-upgrades`, plus a plan for updating containers, so the server doesn't drift out of date.
- **Hardening access:** key-only SSH, no root login, and host firewall rules that back up the VLAN separation.