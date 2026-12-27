---
title: "Homelab Rebuild, Part 4: Home Assistant on a Locked-Down VLAN"
date: 2026-12-27
categories:
  - Projects
  - Homelab
tags:
  - homelab
  - home-assistant
  - docker
  - macvlan
  - unifi
  - vlan
  - caddy
description: >-
  Home Assistant needs to reach everything. My server VLAN isn't allowed to
  reach anything. Here's how I gave one container its own way out without
  opening the door for the rest.
pin: false
---

Home Assistant was next on my homelab list. Running the container was the easy part. The hard part was where it had to live.

My server sits on its own VLAN, and that VLAN can only answer. Other networks can start a connection to it, but it can't start one to them. My smart home gear is on a separate IoT VLAN. Home Assistant works by reaching out to devices, so on my network it would have come up healthy and controlled nothing.

## One container, one exception

My first plan was to let Home Assistant share the server's IP address. The problem is that a firewall rule only sees the IP. If I let the server's address into the IoT VLAN, every container on that box gets in too.

So I gave Home Assistant its own address with a Docker macvlan network. To the rest of the network, it looks like a separate device plugged into the switch. Now the firewall rule can be narrow: this one address can start connections to IoT, and everything else on the server stays locked down.

The container joins two networks. Macvlan is its way out to the house, and a regular Docker network connects it to Caddy, my reverse proxy. Here's the networking part, with example names and addresses:

```yaml
services:
  homeassistant:
    image: ghcr.io/home-assistant/home-assistant:stable
    networks:
      ha_macvlan:
        ipv4_address: 192.168.50.11
        gw_priority: 1
      proxy: {}

networks:
  ha_macvlan:
    driver: macvlan
    driver_opts:
      parent: eno1
    ipam:
      config:
        - subnet: 192.168.50.0/24
          gateway: 192.168.50.1
  proxy:
    external: true
```

The line that's easy to miss is `gw_priority: 1`. With two networks, the container has two possible ways out. This makes macvlan the default, so traffic leaves from the address the firewall rule expects.

## The macvlan catch

A Docker host can't talk directly to its own macvlan containers. The Linux kernel blocks that path, even though both are on the same machine.

That matters for the reverse proxy. My first draft of the Caddy config pointed at Home Assistant's new IP, which would have run straight into that block. It needed the container name instead, so the traffic stays on the Docker network they share:

```text
reverse_proxy homeassistant:8123
```

Home Assistant also has to be told to trust the proxy. With both in place, it loads over HTTPS by name, like my other services.

## What went wrong

### Found, but not reachable

Home Assistant started suggesting devices almost right away, so I assumed it had access. Then I tried to ping the IoT VLAN from inside the container and got nothing.

Discovery and access are two different things. Devices announce themselves over mDNS, and those announcements were making it across VLANs. Actually controlling a device takes a direct connection, and that's the firewall's call.

### The Apple TV that did nothing

I picked the Apple TV, started pairing, and no PIN ever showed up. The log had the answer:

```text
TimeoutError: [Errno 110] Connect call failed
```

The address next to that error wasn't an IoT address. My Apple TVs had been sitting on a different VLAN, so a rule for IoT was never going to help them. I moved them to where they belonged, the connection opened, and pairing worked. The Denon receiver paired after that.

### Every device on the network

Then I added the UniFi Network integration, and it pulled in every single device on my network. That was far more than I wanted in Home Assistant, so I disabled it.

UniFi Protect stayed, because I want the cameras. It was chaotic in its own way, with a pile of entities for each camera, but that's a cleanup job and not a reason to drop it.

## What I took from this

- **Give the exception to the smallest thing you can.** One container needed access, so one container got it.
- **Showing up in a list doesn't mean it's connected.** Discovery made it look like the network side was finished when it wasn't.
- **Read the address in the error, not just the error.** The timeout looked like a firewall problem. The IP showed me the devices were on the wrong network.
- **Check what an integration brings with it.** Some add one device. Some add everything they can see.

## What's next

- **Camera alerts on the TV:** when a camera detects motion, I want a pop-up on my Apple TVs that says which camera it was. This is the first big automation I'm after, and I'm working on it now.
- **Lights:** they aren't in Home Assistant yet.
- **Cleanup:** trimming the camera entities down to the ones I'll use.
