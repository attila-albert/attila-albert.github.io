---
layout: default
title: "Built a website with AI? Add a second language without confusing Google: a step-by-step hreflang guide"
description: "Asking an AI agent to translate your site is the easy part. It will happily produce a German or Spanish copy of every page in minutes. The part it often ge"
---

# Built a website with AI? Add a second language without confusing Google: a step-by-step hreflang guide

*By Elena Novak, NBT*

Asking an AI agent to translate your site is the easy part. It will happily produce a German or Spanish copy of every page in minutes. The part it often gets wrong, unless you ask, is telling search engines that those pages are translations of each other. Without that, Google may show the English page to Spanish speakers, or treat the copies as unrelated pages competing for the same searches.

The fix is a set of `hreflang` annotations. This guide shows the URL layout to choose, the exact prompt to give your agent, how to check the output, and the mistakes that make Google ignore the whole thing. The rules come from Google Search Central's page "Tell Google about localized versions of your page", fetched on 6 December 2026. If you're still at the stage of building the site, see our guide to [build a website with AI](https://www.ninjabuilder.app/blog/build-a-website-with-ai) first.

## Step 1: give each language its own URL

Each language version needs its own address. The usual layouts are a folder per language (`example.com/es/`), a subdomain (`es.example.com`) or a separate domain. For a small AI-built site, folders are the simplest: one site, one host, one deploy.

One thing Google's page points out: the names in your URLs (`es`, `de`, `en-gb`) aren't what tells Google who a page is for. You have to map each version explicitly, which is what the rest of this guide does.

Decide the layout before you prompt, and write it down:

```text
/            English (default)
/es/         Spanish
/about/      English about page
/es/about/   Spanish about page
```

## Step 2: know the three rules that matter

Google's page has more detail, but three rules cause most of the problems.

**Every version lists every version, including itself.** For each page, the `<head>` contains one `<link rel="alternate" hreflang="..." href="..." />` element per language variant, and Google says the set of links is identical on every version of that page.

**Links must go both ways.** If the English page points to the Spanish one, the Spanish page must point back. Google states that if two pages don't both point to each other, the tags are ignored. This is to stop another site claiming to be a translation of yours.

**URLs must be fully qualified.** Write `https://example.com/es/`, not `/es/`.

There's also an optional fourth: an `x-default` entry for visitors whose language you don't cover. Google says it was designed for language-selector pages and works best with those, but pointing it at your default language is common.

## Step 3: get the language codes right

Codes use the ISO 639-1 language code (`en`, `es`, `de`), optionally followed by an ISO 3166-1 Alpha 2 region code (`en-GB`, `es-MX`). Google's page lists the common slips:

- A region on its own isn't valid. `GB` alone means nothing; it must be `en-GB`.
- Codes outside those standards aren't supported. Google gives `es-419` as an example.
- Reserved region codes such as `EU`, `UN` or `UK` are ignored. For the United Kingdom, the correct code is `GB`.

If you have one Spanish version for everyone, use plain `es`. Only add regions when you actually have different pages per region.

## Step 4: the prompt

Give your agent the layout and the rules in one message. Being explicit prevents the most common output, which is links on the English pages and nothing on the translations.

```text
Add a Spanish version of the site under /es/, mirroring every English
page. Then add hreflang annotations:
- In the <head> of EVERY page, English and Spanish, add one
  <link rel="alternate" hreflang="..." href="..."> for each language
  version of that page, including the page itself.
- Use hreflang="en" and hreflang="es", plus hreflang="x-default"
  pointing to the English version.
- Use full https URLs on https://example.com.
- Set <html lang="en"> or <html lang="es"> on each page.
- Add a visible language switcher in the header linking to the
  other version of the same page, not to the home page.
List the files you changed when you're done.
```

Replace the domain with yours. If your site uses a template or layout file, ask the agent to generate the links in the template from the page path, so new pages get them automatically.

## Step 5: check the result

Open two matching pages, for example `/about/` and `/es/about/`, view the source, and compare the `<head>` sections. You should see:

```html
<link rel="alternate" hreflang="en" href="https://example.com/about/" />
<link rel="alternate" hreflang="es" href="https://example.com/es/about/" />
<link rel="alternate" hreflang="x-default" href="https://example.com/about/" />
```

on both pages, identical. Then check one edge case: a page that exists only in English. It should not link to a Spanish URL that returns a 404.

You can also ask the agent to do the comparison:

```text
For every page, check that its hreflang set is identical to the set on
each page it links to, that every link has a return link, and that
every URL returns 200. Report problems as a list; don't fix yet.
```

## Step 6: choose where the annotations live

Google accepts three equivalent methods: `<link>` tags in the HTML `<head>`, HTTP headers, or your XML sitemap. For a static site, HTML tags are the easiest to check by eye.

If your pages are numerous or your template makes the head hard to edit, the sitemap route works too. Each URL gets its own `<url>` entry with a `<loc>`, plus `<xhtml:link rel="alternate" hreflang="...">` children for every version including itself, and the sitemap declares the `xmlns:xhtml="http://www.w3.org/1999/xhtml"` namespace. Pick one method and stick with it; mixing them adds places for mistakes.

## What hreflang doesn't do

Two clarifications from Google's page save a lot of guessing. First, Google doesn't use `hreflang` or the HTML `lang` attribute to detect what language a page is in; it works that out from the content. So the translation itself has to be real. Second, translated pages are only treated as duplicates if the main content stays untranslated. A Spanish page with an English body and a Spanish menu isn't a Spanish page.

## The checklist

1. One URL per language, chosen up front.
2. Every page lists all its versions, including itself.
3. Every link has a return link.
4. Full `https://` URLs.
5. Valid codes: `es`, `en-GB`, never `UK` or a region alone.
6. A language switcher that links to the same page in the other language.
7. Pages that exist in only one language don't point at missing translations.

Translation is the step an AI does in minutes. These seven checks are what make the second language actually show up for the people who read it.
