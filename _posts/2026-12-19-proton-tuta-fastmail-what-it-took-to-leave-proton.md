---
title: "Proton → Tuta → Fastmail: What It Took to Leave Proton"
date: 2026-12-19
categories:
  - Projects
  - Privacy
tags:
  - email
  - fastmail
  - proton
  - tuta
  - filen
  - cloudflare
  - dns
  - migration
description: >-
  Why sending from aliases pushed me off Proton, the month I spent on Tuta, and
  the export problems I hit moving my mail and files to Fastmail and Filen.
pin: false
---
For a long time my setup was the privacy-stack starter kit: Proton Mail as my mailbox, SimpleLogin handling aliases, and Proton Drive for files and photos, all sitting behind my two custom domains with DNS on Cloudflare. On paper it was everything I wanted. In practice, one part of it wore me down every day, and fixing it ended up turning into a full migration.

This post covers why I left, the detour I took, and the problems I ran into getting my data out.

## Why I left Proton

Receiving mail through aliases was never the problem. **Sending** was.

Replying from an alias meant going through SimpleLogin's reverse aliases: the message went to a SimpleLogin-generated address first, and SimpleLogin relayed it to the actual recipient. That works fine for one or two aliases. Once you have dozens, and especially once several of them overlap with the same contacts, keeping track of who's who in the mail client turns into a mess. Every outbound email took more thought than it should have.

I wanted something simpler: one mailbox, my own domains, and the ability to send from any address without a relay in the middle. And I wanted to keep the things that got me into Proton in the first place, which were independent providers that don't run on a surveillance business model.

## Detour: about a month on Tuta

Tuta was the obvious first stop. It gets mentioned alongside Proton in almost every privacy discussion, and its encryption story is strong.

### Getting the mail out

Proton's export tool gave me roughly 2,200 messages as `.eml` files, each paired with a `.metadata.json`. Tuta's importer choked when I selected the whole set at once. A test batch of 200 went through fine, so I split the remaining messages into chunks of about 200 and imported them one batch at a time. It was tedious, but it was reliable.

### Calendars that broke the standard

Proton's calendar exports turned out to break the iCalendar standard (RFC 5545). Event times carried **both** a `TZID` parameter **and** a trailing `Z`, which tells the importer the time is local to a named time zone and in UTC at the same time:

```text
# What Proton exported (invalid)
DTSTART;TZID=America/Chicago:20260301T090000Z

# What it should be
DTSTART;TZID=America/Chicago:20260301T090000

```

Tuta rejected them. The fix was a small script that strips the trailing `Z` whenever a `TZID` is present, run against each exported calendar. I also had to pin the Python `icalendar` library to an older version (5.0.13), because a newer release introduced a regression that broke the script.

### Why it didn't stick

Tuta works, but after a month it still felt dated and unpolished. The bigger issue was aliases: every address I wanted to send from had to be added to the account by hand. For someone whose whole setup is "every service gets its own address," that defeated the purpose.

## Landing on Fastmail

Fastmail came up constantly in the same Reddit threads that recommended Tuta, so it was the natural next thing to try. It clicked right away.

The feature that sold me is small but it changed everything. **While writing an email, I can type any address on my domain into the From field and send as it.** There's no pre-registration and no reverse alias. Combined with a catch-all on my domain, that means:

- Every service gets its own unique address, made up on the spot when I sign up.
- Replies come from that same address, straight from my mailbox.
- SimpleLogin is no longer needed, so I dropped it.

The move itself was uneventful: mail and calendars came across cleanly. After the Tuta experience, that was a welcome change.

## DNS: doing it right across two domains

Each provider change meant redoing SPF, DKIM, and DMARC on Cloudflare for both domains. A few lessons stuck with me:

- **Cloudflare appends the root domain for you.** In the Name field you only enter the part before it, or you end up with records like `selector._domainkey.example.com.example.com`.
- **DKIM CNAMEs must be DNS-only** (grey cloud). If you proxy them through Cloudflare, the mail provider can't verify them.
- **DMARC relaxed alignment won't bridge unrelated domains.** `aspf=r` lets a subdomain align with its parent domain, but my two domains belong to separate organizations as far as DMARC is concerned. Each one needs its own correctly aligned records. Neither can borrow from the other.

I also set up a separate break-glass admin login for Cloudflare, so a broken mail setup can't lock me out of DNS while I'm in the middle of changing it.

## Storage: Proton Drive → Filen

For files and photos I moved to Filen, mostly for practical reasons: it's inexpensive and the storage limits are generous.

This was the part where trusting the tools would have cost me data.

**The CLI quietly skipped videos.** Proton's `proton-drive` CLI looked like the clean, scriptable way out. Its photo download skipped every video file, about 300 `.mov` files, without any error or warning. I only noticed because I compared file counts: the CLI export had 7,763 files, while Proton's web-based export had 8,082. The web export was a superset of the CLI download, so that became the export I trusted.

**The storage numbers didn't add up.** Even with matching files, Proton reported about 2.73 GB more storage than what actually landed in Filen. The cause turned out to be revision history: Proton counts every stored version of a file toward your total, while the export only contains the current version. Once I knew that, the gap was explained and nothing was missing.

The CLI also *copied* rather than moved, which was the right default for a migration. It just meant the originals stayed on Proton until I'd verified everything.

## Where things ended up

- **Mail and calendars:** Fastmail, with a catch-all across my domains and per-service addresses
- **Aliases:** handled natively by Fastmail; SimpleLogin retired
- **Files and photos:** Filen, fully migrated and verified
- **Proton:** account closed

## What I took away

- **Verify exports yourself.** File counts caught a silent gap that no tool reported.
- **Small batches beat "select all."** When an importer fails on a big job, try a few hundred items before assuming it's broken.
- **"Privacy-friendly" isn't the only requirement.** Tuta checked every box on paper. Fastmail won on whether it fit the way I actually use email every day.
- **Know what your storage numbers are counting.** Revision history can make two "identical" libraries look gigabytes apart.

## What's next

My recovery setup is next on the list. I want to revisit it so it doesn't share dependencies with the thing it's meant to protect. A break-glass account is only useful if it still works when everything else has broken.