---
title: "Homelab Rebuild, Part 2: Hands-Off Updates with Dockhand"
date: 2026-12-20
categories:
  - Projects
  - Homelab
tags:
  - homelab
  - docker
  - docker-compose
  - dockhand
  - telegram
  - debian
description: >-
  I didn't want to manage container updates by hand. Here's how I compared
  Docker management UIs, why I picked Dockhand, and how I set it up to update
  everything automatically and ping me on Telegram when something breaks.
pin: false
---
With the homelab rebuilt on an Intel NUC running Debian, everything lives in Docker Compose under `/opt/docker`. The thing I wanted to stop doing was updates. Pulling new images, recreating containers, keeping track of what's stale: I didn't want any of it on my plate unless something actually broke. Since I also plan to add a second machine eventually, it made sense to pick a management UI that handles updates and can grow to more than one host.

## The wish list

I kept it short:

1. **Auto-updates (the main goal)** – I don't want to babysit image updates unless I really have to. Updates should just happen, and I should only hear about it when something breaks.
2. **Notifications** – tell me about updates and failures, ideally over **Telegram** (Discord as a fallback).
3. **Multi-host** – manage more than one Docker host from one place once the second computer shows up.
4. **Compose from the UI** – deploy and edit Compose stacks from the interface, not just poke at individual containers.

## What I looked at

Portainer is the default answer, and Portainer CE still works, but it mostly gets maintenance rather than new features these days. The newer field turned out to be crowded:

| Tool | Strengths | Trade-offs |
|---|---|---|
| **Portainer CE** | The incumbent, mature | Feature development is focused on paid tiers |
| **Dockge** | Dead simple, Compose files stay plain YAML on disk | Compose-only, and it hasn't been tagging releases |
| **Komodo** | Built for many servers and Git-driven deploys | Heavier (MongoDB + agents) than one or two hosts need |
| **Arcane** | Fully open source, single binary, multi-host | Young project, config changes between versions |
| **Dockhand** ✅ | Auto-updates, notifications, multi-host agent, Compose editor | Source-available license (free for homelab use) | 

Dockhand checked every box: a Hawser agent for additional hosts, a Compose stack editor, scheduled per-container auto-updates, and a notification system that can send to Telegram. Its Business Source License only bites if you sell it as a hosted service, which doesn't apply to a homelab.

## Deployment decisions

### Same paths inside and outside the container

The one gotcha I read about before deploying: when Dockhand adopts an existing Compose stack, mismatched paths can make bind mounts resolve to the wrong place. The fix is to mount directories at the *same* path inside the container as on the host, so Dockhand's view of the filesystem matches reality:

```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
  - /opt/dockhand/data:/opt/dockhand/data
  - /opt/docker:/opt/docker
```

### No published ports

The homelab is LAN-only with Caddy handling local HTTPS, so Dockhand doesn't publish a port at all. It joins the existing Docker network that Caddy is already on, and Caddy reverse-proxies to it. One thing worth checking: Compose usually prefixes network names with the project name, so I confirmed the real name with `docker inspect caddy` before marking it `external: true`.

### Turn on authentication first

Dockhand ships with authentication **off**, which means anyone who can reach it controls Docker. Enabling auth and creating the admin account was the very first thing I did after it came up, before adding the local Docker socket as the first "environment."

## Telegram notifications

Setting up a bot through @BotFather was quick, but the first test failed with:

```
Telegram error 400: Bad Request: chat not found
```

The cause was the chat ID. To find the right one, I sent the bot a message, then opened `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` in a browser. The response includes `"chat":{"id":...}`, which is your personal Telegram user ID. With that in the notification URL, the next test went through. Dockhand talked to Telegram directly using an Apprise-style `tgram://` URL, so no separate Apprise container was needed.

A few hardening steps for a notification-only bot:

- The **token** is the real secret; whoever holds it controls the bot. It stays out of Git.
- Group joins are disabled in BotFather so nobody can add the bot elsewhere.
- The username is non-obvious. Strangers can still find and message it, but a send-only bot doesn't respond to anything.

I originally planned to run **Diun** alongside Dockhand for "update available, not yet applied" alerts, since I wasn't sure Dockhand covered that. Once it was running, I found that Dockhand reports available updates on its own, so Diun didn't make the cut. One less container.

## Update strategy

Dockhand can auto-update containers per container on a cron schedule, skip pinned or local images, and optionally block an update if the new image has critical vulnerabilities.

I went all in: **every container is set to auto-update**. The point of the wish list was not having to manage updates by hand, so the safety net is the alerting rather than holding updates back. If an update fails or a container goes unhealthy afterward, Telegram tells me, and that's when I step in. Scheduled image pruning cleans up the old images that pile up from all those updates.

## A short 1Password detour

I also tried keeping secrets in 1Password with a service account instead of a plaintext `.env`. Compose `.env` values become `op://vault/item/field` references, and it turns out Dockhand has a built-in 1Password secret provider that resolves those references at deploy time. It worked, but I decided it wasn't worth it for this setup and removed it: purged the CLI and its apt repo, deleted the token, and revoked the service account in 1Password. Deleting the token from the server doesn't stop it working; revoking it does.

# What I took away
 
- **Pick the tool by the job you want gone.** Every option could start and stop containers. What separated them was how well they took updates off my hands.
- **Alerting is what makes auto-updates safe.** Updating everything automatically is only comfortable because I hear about it the moment something fails.
- **Check what's built in before adding more containers.** Both Apprise and Diun turned out to be unnecessary once I saw what Dockhand already did.


## What's next
 
- **Config backups:** getting Compose files and service settings into a Git repo.
- **Monitoring:** uptime checks beyond what Dockhand reports, so I know a service is down before I go to use it.
- **Hardening access:** key-only SSH, no root login, and host firewall rules.
- **The second host:** adding it to Dockhand through the Hawser agent when it arrives.
