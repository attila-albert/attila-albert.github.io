---
layout: default
title: "Your AI code editor added an environment variable and Vite says it's undefined: prefixes, restarts, modes and build-time values"
description: "You ask your editor's AI to read the API address from an environment variable. It adds a line to `.env` and a line to the code. You reload the page and the"
---

# Your AI code editor added an environment variable and Vite says it's undefined: prefixes, restarts, modes and build-time values

*By Priya Raman, NBT*

You ask your editor's AI to read the API address from an environment variable. It adds a line to `.env` and a line to the code. You reload the page and the value is `undefined`. The request goes to `undefined/users`, or the map stays grey because the key is missing.

This happens a lot in Vite projects, and the cause is almost always one of six things. Here they are in the order to check them.

## Step 1: Check how the code reads the variable

Vite doesn't use `process.env` in browser code. It uses `import.meta.env`:

```js
// Works in Vite browser code
const api = import.meta.env.VITE_API_URL;

// undefined in the browser (or "process is not defined")
const api = process.env.VITE_API_URL;
```

AI tools trained on lots of Create React App and Node code often write `process.env.REACT_APP_...` by habit. If the project started on Create React App and moved to Vite, old lines like that may still be around:

```bash
grep -rn "process.env" src/
```

## Step 2: Check the prefix

Only variables that start with `VITE_` are passed to browser code:

```
# .env
VITE_API_URL=https://api.example.com   # available as import.meta.env.VITE_API_URL
API_URL=https://api.example.com        # NOT available in the browser
```

This is on purpose: it stops server secrets in the same `.env` from ending up in the JavaScript bundle that anyone can download. Which leads to an important rule: anything with `VITE_` is public. Never put a secret key behind that prefix just to make it "work". If the browser needs to call a service that requires a secret, the call belongs on a server.

## Step 3: Restart the dev server

Vite reads `.env` files when the dev server starts. Changing `.env` while it's running doesn't update the values. Stop it and run `npm run dev` again.

AI editors that edit the file and then reload the browser tab miss this constantly. If you let the agent run the dev server in the background, tell it to restart after any change to `.env` files.

## Step 4: Check where the .env file is, and which one is loaded

Vite looks for `.env` files in the project root, next to `vite.config.js` (or in the folder set by `envDir` in the config). A `.env` inside `src/` is ignored. In a monorepo, the root of the Vite app isn't necessarily the root of the repository.

Vite also loads files by mode:

| File | Loaded when |
|---|---|
| `.env` | always |
| `.env.local` | always, ignored by Git by convention |
| `.env.development` | `vite` (dev server) |
| `.env.production` | `vite build` |
| `.env.[mode].local` | that mode, local only |

More specific files win. So a value can be correct in `.env` and still be overridden by an empty line in `.env.development.local` that someone created months ago. List them all:

```bash
ls -la .env*
```

## Step 5: Remember values are baked in at build time

In a production build, Vite replaces `import.meta.env.VITE_API_URL` with the actual string while building. The built files contain the value; they don't read anything at runtime.

That means:

- Setting the variable in your host's dashboard after the build changes nothing. It has to be set where `vite build` runs.
- A Docker image built once and run in staging and production has the same value in both.
- If you need one build for several environments, load a small `config.json` at startup, or have the server inject the values into the HTML.

Most "it works locally but not on the host" reports for Vite apps come from this step.

## Step 6: Check TypeScript isn't hiding the problem

In TypeScript projects, `import.meta.env.VITE_API_URL` may be typed as `any` or `string`, so a typo like `VITE_API_ULR` compiles fine and is `undefined` at runtime. Declare your variables:

```ts
// src/vite-env.d.ts
interface ImportMetaEnv {
  readonly VITE_API_URL: string;
}
interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

Now a typo is a type error. Add a runtime check too, so a missing value is loud:

```ts
const api = import.meta.env.VITE_API_URL;
if (!api) throw new Error('VITE_API_URL is not set');
```

## Step 7: Check vite.config.js is not reading it wrong

Inside `vite.config.js` itself, `import.meta.env` isn't filled from your `.env` files yet. If the config needs a value (for a proxy target, say), use `loadEnv`:

```js
import { defineConfig, loadEnv } from 'vite';

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '');
  return {
    server: { proxy: { '/api': env.API_TARGET } },
  };
});
```

## Step 8: Write the rules down for the AI

A short block in your project instructions prevents most of these:

```
Env variables (Vite):
- Browser code reads import.meta.env.VITE_*; never process.env.
- VITE_ values are public. Secrets never get the VITE_ prefix.
- Add new variables to .env.example and src/vite-env.d.ts.
- Restart the dev server after changing any .env file.
- Production values must be set where `vite build` runs.
```

Different editors handle project instructions, background dev servers and restarts differently, which matters for exactly this kind of problem. If you're weighing them, this overview of [AI code editor choices for Vite projects](https://www.ninjabuilder.app/blog/cursor-alternatives) and other setups is a starting point.

## Checklist

- `import.meta.env`, not `process.env`.
- `VITE_` prefix, and nothing secret behind it.
- Restart the dev server.
- `.env` in the Vite root; check mode and `.local` files.
- Build-time values: set them where the build runs.
- Type the variables and fail loudly when missing.
- `loadEnv` inside `vite.config.js`.
