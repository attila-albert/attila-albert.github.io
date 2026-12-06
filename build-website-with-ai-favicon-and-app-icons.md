---
layout: default
title: "Built a website with AI? Get the favicon right for browser tabs, phones and Google results"
description: "AI site builders and coding agents are good at pages and surprisingly sloppy about icons. You get a site that looks finished, with a framework's default lo"
---

# Built a website with AI? Get the favicon right for browser tabs, phones and Google results

*By Tomás Herrera, NBT*

AI site builders and coding agents are good at pages and surprisingly sloppy about icons. You get a site that looks finished, with a framework's default logo in the browser tab. Or the icon works in Chrome but a phone's home screen shows a blurry screenshot. Or Google's search results show a grey globe next to your name.

This is a short pass you can hand to your agent: one source image, a handful of files, a few lines of HTML and a manifest, and a check at the end. The rules come from Google Search Central's "Define a favicon to show in search results" (last updated 27 October 2026) and MDN's "Web application manifest" page, both read on 6 December 2026. If you're still at the stage of choosing how to [build a website with AI](https://www.ninjabuilder.app/blog/build-a-website-with-ai), start there.

## What Google needs, in plain words

Google's favicon guidelines boil down to this:

- **Square.** A 1:1 aspect ratio, at least 8×8 pixels. Google recommends going larger than 48×48 so it looks good everywhere.
- **Linked from the home page** with a `<link>` tag in the `<head>`. Google reads `rel="icon"` (and the older `shortcut icon`), plus `apple-touch-icon` and `apple-touch-icon-precomposed`.
- **A supported format.** The page lists BMP, GIF, ICO, PNG, JPEG, PPM and TIFF.
- **Crawlable.** Googlebot must be able to fetch the home page, and Googlebot-Image the icon file. Neither can be blocked in `robots.txt`.
- **Stable.** Don't keep changing the favicon's URL.
- **One per site**, where a site means a hostname. `www.example.com` and `blog.example.com` can have different icons. `example.com/blog` can't have its own.
- **Patience.** Google says recrawling can take from several days to several weeks. You can ask for the home page to be indexed again with the URL Inspection tool in Search Console.

Google also warns that a favicon isn't guaranteed to show even when you follow every rule. Following them is still the only way to get a chance.

## The files to ask for

Start from one square source image, ideally 512×512 or larger, with the logo centred and some padding around it. Small icons lose thin details, so a simple mark usually works better than a full wordmark.

```text
Using logo-source.png (square), create these files in the site's public
root folder:
- favicon.ico containing 16x16, 32x32 and 48x48
- icon-192.png and icon-512.png (square, solid background, no transparency
  at the corners)
- apple-touch-icon.png at 180x180, solid background
Don't stretch the logo. Keep at least 10% padding on every side.
Show me all of them side by side when you're done.
```

The solid background matters on phones and in search results. A transparent icon can end up on a white or black tile, and a logo that was dark on transparent disappears on the dark one.

## The HTML

```text
Add these to the <head> of every page (or the shared layout), using
root-relative paths:
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/icon-192.png" type="image/png" sizes="192x192">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
Remove any framework default icons and any old icon links so there's
only one set.
```

Google only requires the tag on the home page, but putting it in the shared layout keeps every page's tab consistent. It also stops a forgotten default icon from turning up on some inner page.

## The manifest

The web app manifest is a small JSON file that tells browsers and phones your site's name, icons and colours. They use it when someone adds the site to a home screen or installs it as an app. MDN's example includes `name`, `short_name`, `icons` with 192×192 and 512×512 images, `start_url`, `display` and `theme_color`. A version for a normal website:

```json
{
  "name": "Your Site Name",
  "short_name": "YourSite",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ],
  "start_url": "/",
  "display": "browser",
  "theme_color": "#0f172a",
  "background_color": "#ffffff"
}
```

Keep `short_name` short, because it's what appears under the icon on a home screen. MDN notes that the `.webmanifest` extension is the one in the spec, and the server should send the file as `application/manifest+json`. Most hosts get this right, and the check below will show you if yours doesn't.

## Check it before you call it done

Ask the agent to verify, then look yourself:

```text
After deploying, check the live site:
1. curl -I each icon URL and the manifest. All should return 200, and the
   manifest's Content-Type should be application/manifest+json.
2. Confirm robots.txt doesn't block any of these files or the home page.
3. Fetch the live home page HTML and list every <link rel="icon">,
   apple-touch-icon and manifest tag you find. There should be exactly one set.
Report anything that doesn't match.
```

Then the human checks:

1. **Tabs.** Open the site in two browsers, in light and dark mode. Is the icon sharp and visible in both?
2. **Phone.** Add the site to your home screen. Is the icon crisp, with no white corners, and is the label your `short_name`?
3. **Hard refresh.** Browsers cache favicons stubbornly. If you still see the old one, try a private window before blaming the code.
4. **Search Console.** Request indexing of the home page, then check back in a week or two.

## Mistakes I'd ask the agent to look for

- An icon at a path that only exists in development, such as `/src/assets/logo.svg`, which isn't there after the build.
- Two different favicons, one from the framework template and one you added, so browsers pick whichever comes first.
- A non-square source image squashed into a square.
- The favicon URL changed in every deploy because of a hashed filename. Google asks for a stable URL, so keep the favicon at a fixed path.
- Icons blocked by an overly broad `robots.txt` rule such as `Disallow: /*.png`.

None of this takes long, and it's the kind of detail that makes an AI-built site look like someone finished it. Give the agent the list, check the live result, and the icon will be right everywhere it shows up.
