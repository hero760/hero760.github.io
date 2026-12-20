---
title: "Building This Blog: GitHub Pages, Chirpy, and a CMS"
date: 2026-12-18
categories:
  - Projects
  - Blog
tags:
  - github-pages
  - dns
  - cloudflare
  - pages-cms
  - chirpy
  - jekyll
description: >-
  How I set up this blog with GitHub Pages, the Chirpy theme, and Pages CMS,
  plus the problems I hit along the way.
pin: false
---
Every homelab project I've done has lived in scattered notes, terminal history, and memory. This blog fixes that. It's where I'll document what I build, why I made the choices I did, and what broke along the way.

For the first post, it makes sense to document the blog itself.

## The goal

I wanted something that was:

- **Low effort to maintain.** No servers to patch, no database to back up.
- **Free to host.**
- **Easy to write in.** I want to spend time on content, not fighting tooling.
- **Mine.** On my own domain, with content stored as plain files I control.

## The stack

| Piece | What it does |
| ------------------- | ----------------------------------------------------------------------------------------------------------- |
| **GitHub Pages** | Free static site hosting, built and deployed by GitHub Actions |
| **Jekyll + Chirpy** | Static site generator and theme built for technical writing: dark mode, categories, tags, table of contents |
| **Pages CMS** | A web-based editor that commits posts straight to the GitHub repo |
| **Cloudflare DNS** | Points a subdomain of my own domain at GitHub Pages |

Every post is a Markdown file in a Git repository. Every save is a commit, and every commit triggers a build. If something goes wrong, the full history is right there.

## Setting it up

### 1. The site

Chirpy provides a starter template, so getting a working site took minutes:

1. Create a new repository from the Chirpy Starter template.
2. In **Settings → Pages**, set the source to **GitHub Actions**.
3. Edit `_config.yml` with the site title, tagline, avatar, and URL.

From then on, every push runs a GitHub Actions workflow that builds the site and deploys it.

### 2. The editor

Writing posts by hand in Git works, but I wanted something closer to a normal editor. Pages CMS gives you a form-based UI on top of the repo: title, date, tags, cover image, body. Saving commits the file back to GitHub.

It's configured with a single `.pages.yml` file at the repo root that describes the content. The core of mine looks like this:

```yaml
media:
  input: assets/img/posts
  output: /assets/img/posts

content:
  - name: posts
    label: Posts
    type: collection
    path: _posts
    filename: "{year}-{month}-{day}-{primary}.md"
    fields:
      - name: title
        type: string
        required: true
      - name: date
        type: date
      - name: categories
        type: string
        list: true
      - name: tags
        type: string
        list: true
      - name: body
        type: rich-text
```

Pages CMS also has an auto-configure option. It picked up Chirpy's sidebar pages and data files, but missed the posts collection and media settings, so I added those myself.

### 3. The domain

The site started at the default `github.io` address. To move it to my own domain:

1. Add the custom domain in the repository's **Settings → Pages**.
2. In Cloudflare, create a `CNAME` record pointing the subdomain at the `github.io` address, with the proxy turned off (DNS only).
3. Wait for GitHub to verify DNS and issue an HTTPS certificate, then turn on **Enforce HTTPS**.
4. Update `url:` in `_config.yml`.

I used a subdomain rather than the bare domain so it wouldn't interfere with the email records already on it.

## What broke (and how I fixed it)

The setup wasn't completely smooth. These are the problems worth writing down.

### Push blocked by email privacy

My first push from GitHub Desktop was rejected because the commits "contain an email address marked as private." My email wasn't in any file. It was in the **commit metadata**, taken from my local Git config.

The fix was to switch Git to my GitHub-provided noreply address and re-stamp the unpushed commits:

```bash
git config --global user.email "ID+username@users.noreply.github.com"
git rebase -r origin/main --exec "git commit --amend --no-edit --reset-author"
```

I also set `user.name` to my handle, since the author name is published on every commit too.

### Third-party app permissions

The Pages CMS sign-in screen made it look like the app wanted access to my entire GitHub account. That screen only authorizes sign-in. The real access is set when you **install** the GitHub App, and there you can pick **Only select repositories**. Mine can only touch the blog repo, and I can manage that anytime under GitHub's **Settings → Applications**.

### Changes not showing up

After publishing or deleting a post, the site kept showing old content until I cleared my browser cache. The cause was Chirpy's **PWA offline cache**: a service worker that stores pages locally so the site loads fast and works offline.

Turning off the offline cache in `_config.yml` fixed it:

```yaml
pwa:
  enabled: true
  cache:
    enabled: false
```

The old service worker still had to be removed from my browser by hand (DevTools → Application → Service workers → Unregister).

### Slow page loads

After that, pages took about 1.5 seconds to load in my normal browser but were fast in a private window. DevTools showed every file coming from local cache in 0 ms. The delay wasn't the network at all; it was leftover site data in my browser profile. Clearing the site's data completely fixed it.

### DNS check failing

GitHub's custom domain check failed even though `dig` showed the record resolving correctly to GitHub's IPs:

```bash
dig blog.example.com +short @1.1.1.1
```

My best explanation: I saved the domain on GitHub before creating the DNS record, so GitHub's first lookup got a "does not exist" answer, and DNS resolvers can cache that negative answer for a while. The lesson is to **create the DNS record first, then add the domain on GitHub**. I haven't confirmed that's exactly what happened.

## What's next

This blog will grow alongside my projects. As I work on things around my tech, whether that's homelab builds, learning projects, or full rebuilds and overhauls, I'll write up what I set out to do, the major problems I ran into, and how I solved them.

The aim isn't polished tutorials. It's an honest record of real projects: the decisions, the dead ends, and the fixes that worked.