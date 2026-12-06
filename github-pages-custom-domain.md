---
layout: default
title: "Host an AI-built website free on GitHub Pages with your own domain"
description: "Publish a static site on GitHub Pages, add a custom domain with the exact DNS records, and turn on HTTPS."
---

# Host an AI-built website free on GitHub Pages with your own domain

*By Elena Novak, NBT*

Building a website with AI is now the easy part. An agent can produce a good-looking static site in an afternoon. Then comes the question every guide skips: where does it live, and how do you get `www.yourname.com` to point at it without paying for hosting?

For a static site (HTML, CSS, JavaScript, or the output of a static site generator), GitHub Pages is free and dependable, and it supports custom domains with HTTPS. This post walks through publishing, DNS and HTTPS step by step, with the exact records. Facts are from GitHub's Pages documentation, checked on 6 December 2026.

## First: is GitHub Pages right for your site?

| Your site | GitHub Pages? |
|---|---|
| Portfolio, landing page, docs, blog, event page | Yes |
| Built with a static generator (Astro, Hugo, Eleventy, Jekyll, Vite build) | Yes |
| Needs a server, database, log-ins or form handling on the server | No; Pages serves files only |
| An online shop or a site mainly for commercial transactions | No; GitHub's terms don't allow it |

Limits to know: a published site can be at most 1 GB, there's a soft bandwidth limit of 100 GB a month, deployments time out after 10 minutes, and branch-based builds have a soft limit of 10 per hour (custom GitHub Actions workflows don't). On GitHub Free, the repository must be **public**. Private repositories can publish Pages only on paid GitHub plans, and the site itself is public either way.

## Step 1: get the site into a repository

If your AI agent built the site, ask it:

> Make sure the finished static site is in a folder called `site/` (or the build outputs to `dist/`). Add a `.gitignore` for `node_modules` and `.env`. Then create a public GitHub repository and push it.

Before pushing, check that no API keys are in the files. The site and repository will be public.

## Step 2: turn on Pages

1. In the repository, open **Settings → Pages**.
2. Under the build and deployment source, choose either:
   - **Deploy from a branch**: pick the branch and folder (`/` or `/docs`). Simplest for plain HTML.
   - **GitHub Actions**: for sites with a build step. GitHub offers starter workflows for common generators.
3. Wait for the first deployment, then open the `https://<user>.github.io/<repo>/` link shown on the page.

If the site loads but styles and images are missing, the usual cause is absolute paths (`/style.css`) on a project site served under `/<repo>/`. Ask the agent to "make all asset paths relative, or set the base path to `/<repo>/`". The custom domain in the next steps also fixes this, because the site then sits at the root.

## Step 3: add the domain on GitHub first

GitHub's docs are clear about the order: **add the custom domain in the repository before you change DNS**. Pointing DNS at GitHub first can let someone else claim your domain on their own Pages site. GitHub also recommends verifying the domain in your account settings to prevent takeovers.

1. **Settings → Pages → Custom domain**: enter `www.example.com` (or `example.com`) and click **Save**.
2. If you publish from a branch, this creates a commit adding a `CNAME` file to that branch. If you publish with a custom Actions workflow, no file is created and none is needed.

If your agent rebuilds the site locally and pushes the build output, pull that commit first. Otherwise the next push can drop the `CNAME` file.

## Step 4: create the DNS records

At your domain registrar or DNS provider:

**For `www` (recommended):** a `CNAME` record:

| Type | Name | Value |
|---|---|---|
| CNAME | www | `<user>.github.io` |

Point it at `<user>.github.io` itself, without the repository name.

**For the bare domain (`example.com`):** four `A` records:

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

Optionally, add IPv6 `AAAA` records: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`. If your provider supports `ALIAS` or `ANAME` records, you can use one pointing to `<user>.github.io` instead of the `A` records.

**Set up both.** When you configure records for both the apex and `www`, GitHub redirects between them automatically. If the custom domain is `www.example.com`, then `example.com` redirects to it, and the other way round.

## Step 5: check the records

DNS changes can take up to 24 hours to spread. Check them from your terminal:

```bash
dig www.example.com +noall +answer -t CNAME
dig example.com +noall +answer -t A
```

The A query should list the four `185.199.x.153` addresses. `dig` isn't included in Windows. Use PowerShell instead:

```powershell
Resolve-DnsName example.com -Type A
```

## Step 6: turn on HTTPS

Once DNS resolves, go back to **Settings → Pages** and tick **Enforce HTTPS**. GitHub provides the certificate. If the box is greyed out, DNS is usually still propagating or a record is wrong. Wait and check again.

Then fix **mixed content**: if any page still loads an image, script or stylesheet over `http://`, browsers may block it. Ask your agent:

> Search the site for any `http://` URLs in src, href or CSS url() and change them to `https://` or relative paths.

## Step 7: a short publish routine

From now on, updating the site is:

1. Ask the agent for the change and check it locally.
2. Commit and push.
3. Wait for the Pages deployment (see the **Actions** tab), then reload the live site.

Keep one rule: the live site is built only from what's in the repository. If something works locally but not live, the difference is almost always a file that wasn't committed or a path that only works on your machine.

## Troubleshooting

| Problem | Likely cause |
|---|---|
| 404 at the custom domain | `CNAME` file missing from the published branch, or the domain wasn't saved in Settings |
| "Enforce HTTPS" unavailable | DNS not propagated yet, or wrong records |
| Styles missing on `github.io/<repo>` | Absolute asset paths on a project site |
| Domain shows someone else's site | DNS was set before the domain was added to your repository; add and verify it |

For the building part, from prompt to finished pages, see our guide on how to [build a website with AI](https://www.ninjabuilder.app/blog/build-a-website-with-ai).

Disclosure: we make Ninja Builder, a desktop app that builds sites with Claude. Its own publish button uses Vercel or Cloudflare, so GitHub Pages is the route to take when you want the site to live in your own repository. Every step above works whatever tool built the site.
