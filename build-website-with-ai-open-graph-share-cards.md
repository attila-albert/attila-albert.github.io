---
layout: default
title: "Built a website with AI? Make your links look right when people share them: an Open Graph pass in five prompts"
description: "You built a website with AI, it looks great, and you paste the link into a group chat. What shows up is a bare URL. Or a preview with the wrong title, some"
---

# Built a website with AI? Make your links look right when people share them: an Open Graph pass in five prompts

*By Daniel Okafor, NBT*

You built a website with AI, it looks great, and you paste the link into a group chat. What shows up is a bare URL. Or a preview with the wrong title, someone else's image, or a "Vite + React" placeholder that the agent never replaced.

That preview is the first thing most people see of your site, often before they ever visit it. It's controlled by a few lines in your page's `<head>`, mostly from the Open Graph protocol. AI site builders and coding agents often skip them, or fill them with template leftovers.

This article is a focused pass: what the tags are, five prompts to get your agent to add them properly, and how to check the result. Tag definitions come from the Open Graph protocol site (ogp.me), read on 6 December 2026. If you haven't built the site yet, start with our step-by-step guide to [build a website with AI](https://www.ninjabuilder.app/blog/build-a-website-with-ai), then come back for this pass before you share it.

## What Open Graph is, in one paragraph

Open Graph is a set of `<meta>` tags that tell apps how to show your page as a "rich object" when someone shares it. According to ogp.me, every page needs four properties:

- `og:title`: the title as it should appear, e.g. "Marta's Pottery Studio".
- `og:type`: the kind of object. For most pages that's `website`.
- `og:image`: the URL of an image that represents the page.
- `og:url`: the page's canonical URL, used as its permanent ID.

The site lists more as optional but generally recommended. The useful ones for a small site are `og:description` (a one-to-two-sentence description), `og:site_name` and `og:locale`. For images there are extra properties: `og:image:width`, `og:image:height`, `og:image:type` and `og:image:alt`. The spec says that if a page sets `og:image`, it *should* set `og:image:alt`.

Here's what a complete set looks like for the home page of an example site, a made-up pottery studio:

```html
<meta property="og:title" content="Marta's Pottery Studio — Wheel classes in Leeds" />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://martaspottery.com/" />
<meta property="og:image" content="https://martaspottery.com/og/home.jpg" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta property="og:image:alt" content="Hands shaping a clay bowl on a pottery wheel" />
<meta property="og:description" content="Small-group wheel-throwing classes for beginners, evenings and weekends." />
<meta property="og:site_name" content="Marta's Pottery Studio" />
<meta property="og:locale" content="en_GB" />
```

The width and height above are an example. Use your image's real pixel size, whatever it is.

## Prompt 1: Audit what's there

Agents are good at finding what's missing when you give them a precise list. Start with an audit, not a fix:

```text
List every page in this site. For each one, show the <title>, meta description
and any og: tags currently in its <head>, as a table. Flag pages where tags are
missing, duplicated, point to localhost or an example domain, or still contain
template text. Don't change anything yet.
```

The flags in that prompt are the common AI-built failures. Look out for `og:url` set to `http://localhost:5173`, an `og:image` path that 404s, and the same title on every page.

## Prompt 2: Add the tags, once, in the right place

```text
Add Open Graph tags to every page: og:title, og:type (website), og:url,
og:image, og:image:alt, og:description, og:site_name and og:locale (en_GB).
Use absolute URLs starting with https://martaspottery.com. Put them in the
shared layout or head component so each page passes its own title,
description and image. Don't hard-code the same values on every page.
```

Two details matter. **Absolute URLs:** `og:url` is defined as the canonical URL, and a relative image path is a common reason previews show no image. **One shared component:** if your framework has a layout or head component, the tags belong there, with values per page. Otherwise the next page the agent adds will lack them.

## Prompt 3: Make the share images

Every page needs an image, but they don't all need a unique one. A sensible split for a small site:

- Home page and your two or three most important pages: their own image.
- Everything else: one branded fallback image.

```text
Create a folder public/og/. Make a share image for the home page using the hero
photo with the studio name over it, and one fallback image with the logo on the
brand background. Keep text large and away from the edges. Write a real
og:image:alt for each that describes what's in the image, not a caption.
```

That last instruction comes straight from the spec, which describes `og:image:alt` as "a description of what is in the image (not a caption)". It's what screen-reader users hear, so write it like alt text.

## Prompt 4: Keep it consistent with the rest of the head

Open Graph tags sit next to your normal `<title>` and meta description, and they can drift apart:

```text
For each page, make og:title match the page's <title> (without the
" | Site name" suffix) and og:description match the meta description. If a
page has no meta description, write one under 160 characters from the
page's content. Show me the table again.
```

Now every page tells one consistent story, whether a search engine or a chat app is reading it.

## Prompt 5: Check it like a stranger would

Ask the agent to verify against the deployed site, not the source:

```text
After I deploy, fetch https://martaspottery.com/ and two inner pages with
curl. Print the og: tags you find in the returned HTML, then request each
og:image URL and report its HTTP status and content type.
```

This catches the most common failure on AI-built single-page apps. The tags exist in a JavaScript component, but the HTML the server returns doesn't contain them, because the app adds them in the browser. A preview fetcher that doesn't run JavaScript never sees them. If curl shows no tags, ask the agent to render the head at build time (prerendering or server rendering, depending on your framework).

Then do the human check: paste the link into the apps your visitors actually use and look at the preview.

## A one-minute checklist

- [ ] Four required tags on every page: title, type, image, url
- [ ] Absolute `https://` URLs, no localhost
- [ ] `og:image:alt` that describes the image
- [ ] Titles and descriptions unique per page and matching the normal head tags
- [ ] Tags present in the HTML the server returns (check with curl)
- [ ] Every `og:image` URL returns 200

Twenty minutes of this, and the first thing people see of your site looks like you meant it.
