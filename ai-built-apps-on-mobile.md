---
layout: default
title: Why AI-built apps break on phones, and how to check
---

# Why AI-built apps break on phones, and how to check

Agents usually build and test at desktop width, because that is the window they see. The result looks great on a laptop and falls apart on a phone: text overflowing cards, buttons hidden under the keyboard, menus that cannot be closed. Most of it is easy to catch if you know where to look.

## The usual suspects

- **`100vh` layouts.** On mobile browsers the address bar changes the visible height, so full-height sections jump or get cut off. Dynamic viewport units (`100dvh`) fix most cases.
- **Inputs that zoom the page.** iOS zooms into any input with a font size under 16 px. Use 16 px or larger for form fields.
- **Hover-only actions.** Edit and delete buttons that appear on hover never appear on touch screens.
- **Fixed widths.** A table or code block with a fixed width pushes the whole page sideways.
- **Tiny tap targets.** Icons smaller than about 44 px are hard to hit with a thumb.
- **The notch and home bar.** Content under the safe areas gets hidden; padding with `env(safe-area-inset-*)` helps.
- **Long real data.** A name like "Maximiliana Featherstonehaugh-Smith" or a 40-character email breaks layouts that looked fine with "Jo".

## A five-minute phone check

1. Open the page at 375 px wide (a small phone) and at 768 px (tablet).
2. Tab through every form field and open the on-screen keyboard if you can.
3. Try every menu, dialog and dropdown, then close it again.
4. Replace sample text with the longest realistic values you can think of.
5. Rotate to landscape once.

Better still, open it on a real phone over your local network. Simulators miss touch and keyboard behaviour.

## Make the agent check

Add a line to your project rules: every UI change must be checked at phone and desktop widths before it is called done. Agents that can drive a browser can take screenshots at both sizes and compare. Ask for worst-case data in those screenshots, not friendly samples.

## Build it in from the start

Tell the agent at the first prompt that phones matter. "Mobile-first, works one-handed" changes the layout decisions it makes, which is cheaper than retrofitting later.

Desktop builders help here too: [Ninja Builder](https://ninjabuilder.app) has a live preview you can resize to phone width and click on to point the agent at a broken element, plus skills that stress-test a page with long and empty data. However you test, test at the size most of your users will see.

*Written by Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app). Back to the [guides index](./).*
