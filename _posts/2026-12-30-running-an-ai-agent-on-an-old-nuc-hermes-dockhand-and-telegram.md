---
title: "Running an AI Agent on an Old NUC: Hermes, Dockhand, and Telegram"
date: 2026-12-30
categories:
  - Projects
  - Homelab
tags:
  - hermes-agent
  - ai
  - docker
  - dockhand
  - telegram
  - debian
description: >-
  How I set up Hermes Agent in Docker on an old Intel NUC and connected it to
  Telegram, plus the problems I hit along the way.
pin: false
---
I now have an AI agent running on an old Intel NUC, and I talk to it from Telegram on my phone. The setup took one evening.

The agent is Hermes, an open-source project from Nous Research. It isn't a model itself. It connects to one, then adds memory, tools, scheduled jobs, and messaging.

## The goal

I wanted something that could:

- **Keep an eye on my homelab.** Tell me when something is down or a disk is filling up.
- **Do research.** Look things up and cite sources.
- **Act as a general assistant.** Reachable from my phone, not just a terminal.
- **Stay contained.** An agent that can run commands shouldn't have free rein over my server.

## The stack

| Piece | What it does |
| ----------------- | ------------------------------------------------------------------ |
| **Intel NUC** | An older NUC8i5BEH with 8 GB of RAM, running Debian |
| **Hermes Agent** | The agent itself, running in Docker |
| **Dockhand** | A web UI for managing my Docker Compose stacks |
| **ChatGPT Plus** | Provides the model, through a subscription login instead of an API key |
| **Telegram** | How I talk to it |

### Why not a local model?

I looked at running a model locally so I wouldn't have to think about usage caps. Hermes needs a model with at least 64,000 tokens of context, which takes a lot of memory on top of the model itself. That was never going to fit on the NUC.

A separate machine for a decent model started around $2,000 when I looked. At $20 a month for ChatGPT Plus, that hardware would take more than eight years to pay for itself. The NUC only has to run the agent.

## Setting it up

### 1. The sign-in

The setup wizard only has to run once, over SSH:

1. In ChatGPT's **Security settings**, turn on **Device code login**.
2. As root, create the data folder and give it to the user Hermes will run as:

   ```bash
   mkdir -p /opt/hermes/data
   chown -R 1000:1000 /opt/hermes
   ```

3. Back as the normal user, run the wizard and choose the ChatGPT login:

   ```bash
   docker run -it --rm \
     -e HERMES_UID="$(id -u)" -e HERMES_GID="$(id -g)" \
     -v /opt/hermes/data:/opt/data \
     nousresearch/hermes-agent:stable setup
   ```

4. Run the same command without `setup` to test a chat before going further.

### 2. The stack

With the sign-in working, I created the stack in Dockhand:

```yaml
services:
  hermes:
    image: nousresearch/hermes-agent:stable
    container_name: hermes
    restart: unless-stopped
    command: gateway run
    environment:
      - HERMES_UID=1000
      - HERMES_GID=1000
    volumes:
      - /opt/hermes/data:/opt/data
    shm_size: "1g"
    mem_limit: 4g
    cpus: 2
```

The left side of the volume line is the folder on the NUC, and the right side is where Hermes sees it. Settings, logins, and memory all live there, so the container can be replaced without losing anything.

There's no `ports` section because Telegram doesn't need one. Hermes connects out to Telegram, so nothing has to be opened on my network.

### 3. Telegram

1. Message **@BotFather**, send `/newbot`, and copy the token.
2. Message **@userinfobot** to get your numeric user ID.
3. Run the messaging wizard, then paste in both:

   ```bash
   docker exec -it -u hermes hermes hermes gateway setup
   ```

4. Restart the container and say hello to the bot.

That command looks like a typo, but it isn't. The first `hermes` is the user, the second is the container, and the third is the program.

### 4. The limits

I set some boundaries before giving it anything useful to do:

- **Only I can talk to it.** The bot accepts messages from my Telegram ID and nobody else's.
- **It asks before risky commands.** I tested this by telling it to create a folder and delete it with `rm -rf`. It stopped and asked first.
- **It can't control Docker.** I didn't mount the Docker socket, because that's effectively root access to the whole machine.

## What broke (and how I fixed it)

Nothing here was serious, but these are the parts worth writing down.

### No sudo on Debian

My first commands failed with `sudo: command not found`. Debian doesn't set up `sudo` if you give root a password during install.

The catch is that Docker creates a missing volume folder on its own, but root owns it. The fix was to switch to root with `su -`, create the folder, and set the owner before signing in.

### Telegram warnings that weren't a problem

After connecting Telegram, the logs showed two warnings about fallback IPs and connection attempt 1 of 8. It looked like it was failing. It was just still connecting, and the bot answered about a minute later.

### Copying from the wrong place

I exported the memory Claude had built up about my setup so Hermes could use it as reference. My first `scp` failed with `No such file or directory` because the folder wasn't at the path I gave it. This finds it:

```bash
find ~ -iname '*claude-memory*' 2>/dev/null
```

The bigger lesson is to **read an export before handing it over**. Anything Hermes reads also goes to the model provider.

## What's next

Next is homelab monitoring, starting with read-only. The NUC will write a small status report covering disk space, failed services, and stopped containers. Hermes will read it and message me if something looks wrong.

If that goes well, I might let it restart a container or two, with my approval. I'll write up how it goes, including whatever breaks.
