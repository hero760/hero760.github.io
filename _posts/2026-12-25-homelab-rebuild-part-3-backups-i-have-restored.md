---
title: "Homelab Rebuild, Part 3: Backups I've Actually Restored"
date: 2026-12-25
categories:
  - Projects
  - Homelab
tags:
  - homelab
  - backups
  - restic
  - dockhand
  - docker
  - filen
  - debian
description: >-
  I wanted homelab backups that a compromised server couldn't erase. Here's the
  design I landed on, what went wrong along the way, and how I tested it by
  rebuilding in an empty VM.
pin: false
---

My last server ran on a RAID-0 pool, and a power event took it out. I'd accepted that risk because the media was replaceable. The configuration behind a homelab isn't, at least not without a lot of rework.

The new server doesn't store media, so what's left to protect is small: app data, Compose files, and secrets. The Compose files are already in Git. This project covered the rest, and it wasn't finished until I'd rebuilt from the backup on an empty machine.

## What I was protecting against

A dead drive is the easy case. The one I cared about more was someone getting into the server and doing damage, because a server that can write to its own backups can usually delete them too.

That ruled out the obvious design. My cloud storage is Filen, and connecting the server to it directly would have meant putting full account access on the very machine I was worried about. I also looked at Cloudflare R2 and Backblaze B2. Both could have worked, but each one added more keys to protect and another bill to watch. It was getting complicated for a few gigabytes.

## The design: pull, don't push

My desktop already syncs with Filen, so I let it do the work:

1. **Dockhand** backs up every stack to a local folder on the server every week. It uses restic underneath, so the backups are encrypted and deduplicated.
2. **My desktop** connects to the server and pulls down anything new.
3. **Filen** syncs that folder off-site.

The server has no Filen credentials, and it never connects to the desktop. The desktop always starts the connection. The desktop's SSH key is restricted on the server side, so all it can do is read the backup folder:

```text
restrict,command="/usr/bin/rrsync -ro /opt/backups" ssh-ed25519 AAAA...
```

The pull uses `rsync --ignore-existing`, so it only adds files. It never overwrites or deletes what's already there. If someone wiped or scrambled the backups on the server, the copies I'd already pulled wouldn't change.

A systemd timer runs the pull 10 minutes after I log in and every 6 hours after that. The desktop isn't always on, and that's fine. It catches up the next time it is.

There are trade-offs:

- **The desktop copy only grows.** Dockhand prunes old backups on the server, but the pull never deletes, so I have to keep an eye on the size.
- **It doesn't keep the data private from an intruder.** The server has to hold the backup password to do its job. This design protects the backups from being destroyed, not from being read.

## What went wrong

### The backup that backed itself up

One snapshot came out at 16 GB, when all of my app data was about 3 GB. Dockhand's own stack mounts the whole Docker folder, and I'd put the backup folder inside it. Every run was backing up the previous backups, and through two different mounts.

I moved the backups to `/opt/backups`, outside anything being backed up. The same snapshot dropped to about 2 GB.

### The right password, rejected

When I went to check the desktop's copy of the backup, restic refused the password. The password was fine. A restic repository keeps its key in a small `keys` folder, and that folder was missing from the desktop copy. Without it, no password works. Another pull brought it back, and the backup opened.

I don't know for certain why it went missing. I had just deleted and recreated that folder while Filen was syncing it, so that's my main suspect.

## The test that mattered

Seeing files in a backup isn't the same as recovering from one. I wanted to know if I could lose the server completely and come back, so I built an empty Debian VM on my desktop and tried it using the desktop's copy of the backup.

I hit a couple of snags before the restore even started:

- **The VM had no network.** My desktop's firewall was blocking the virtual network, so it needed its own rules.
- **I'd installed a desktop environment but no SSH server.** That's an easy box to miss in the Debian installer.

From there the plan was simple: restore the Docker folder with restic, then start Dockhand on top of its old data. It came up and my alerts started arriving. After that, I got the media stack back too.

I wrote the whole process up as a rebuild guide, so next time I'm following steps instead of working them out.

## What I took away

- **A backup isn't done until you've restored it.** The missing key folder and the oversized snapshot both showed up because I went looking, not because anything reported an error.
- **Let the safer machine do the reaching.** Pulling instead of pushing meant the server never needed my cloud storage login.
- **Keep backups outside of what you're backing up.** It sounds obvious, and I still did it.

## What's next

- **Home Assistant:** setting it up on the server and bringing my smart home devices into it.
- **Hardening access:** key-only SSH, no root login, and host firewall rules.
