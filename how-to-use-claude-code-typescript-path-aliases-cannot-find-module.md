---
layout: default
title: "How to use Claude Code when '@/lib/db' works in the editor but fails at runtime: fix TypeScript path aliases"
description: "Claude Code tidies up your imports. Instead of `../../../lib/db`, files now say:"
---

# How to use Claude Code when "@/lib/db" works in the editor but fails at runtime: fix TypeScript path aliases

*By Daniel Okafor, NBT*

Claude Code tidies up your imports. Instead of `../../../lib/db`, files now say:

```ts
import { db } from '@/lib/db';
```

The editor is happy, the type checker is happy, and then you run the app or the tests:

```
Error: Cannot find module '@/lib/db'
```

or, from Vite or Jest, `Failed to resolve import "@/lib/db"`. The agent tries again, changes some imports back, adds a different config, and you end up with half the files on one style and half on another.

The cause is simple once you see it: `paths` in `tsconfig.json` only tells the TypeScript compiler how to *check* types. It doesn't rewrite the import in the JavaScript output, and it doesn't tell Node, your bundler or your test runner anything. Every tool that resolves modules needs to know about the alias. This guide shows how to set it up once, per tool, and how to keep Claude Code from undoing it.

## Step 1: Find which tool is failing

Read the error carefully. The tool name is usually in the stack trace or the message:

- `node dist/server.js` fails: Node is resolving the compiled output.
- `tsx`, `ts-node` or `node --experimental-strip-types` fails: a TypeScript runner.
- `vite` or `vitest` says "Failed to resolve import": Vite's resolver.
- `jest` says "Cannot find module": Jest's resolver.
- `next build` fails: Next.js reads `paths` itself, so check the config file location.

Ask Claude Code to report the exact command and the tool before changing anything. A good prompt:

```
"@/lib/db" fails with Cannot find module when I run `npm test`.
Before editing anything, tell me which tool resolves modules in that
command, and every place in this repo that defines import aliases.
```

## Step 2: Define the alias once in tsconfig.json

The TypeScript side looks like this:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  }
}
```

Newer TypeScript versions don't require `baseUrl` for `paths`; if your setup already works without it, leave it out. Keep one alias (`@/` for `src/`) unless you have a strong reason for more. Every extra alias is another thing each tool must learn.

## Step 3: Teach the bundler (Vite and Vitest)

Vite doesn't read `tsconfig.json` paths by default. Either add the alias by hand:

```ts
// vite.config.ts
import { fileURLToPath, URL } from 'node:url';

export default {
  resolve: {
    alias: { '@': fileURLToPath(new URL('./src', import.meta.url)) },
  },
};
```

or use the `vite-tsconfig-paths` plugin so Vite reads `paths` from tsconfig and you only maintain one list. Vitest uses the Vite config, so this fixes tests too.

## Step 4: Teach Jest

Jest has its own resolver and its own setting:

```js
// jest.config.js
module.exports = {
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
  },
};
```

The pattern is a regular expression, which is why it looks different from the tsconfig glob. `ts-jest` also has a helper that builds this mapping from your tsconfig if you'd rather not keep two copies.

## Step 5: Teach Node for compiled output

This is the case that surprises people most. `tsc` compiles `import { db } from '@/lib/db'` to JavaScript that still says `'@/lib/db'`. Node has never heard of it. You have three reasonable options:

**Use Node's own subpath imports.** Node supports an `imports` field in `package.json` where keys start with `#`:

```json
{
  "imports": {
    "#lib/*": "./dist/lib/*.js"
  }
}
```

Then import `#lib/db` in your code. Recent TypeScript versions understand `imports` with the right `moduleResolution` setting (such as `nodenext` or `bundler`), so the editor, the compiler and Node all agree with no extra tools. You may need conditions to point at `src` during development and `dist` in production; check the Node and TypeScript docs for your versions.

**Rewrite paths at build time** with a tool such as `tsc-alias`, which runs after `tsc` and turns aliases into relative paths in the output.

**Bundle the server** with esbuild, tsup or similar, which resolve the alias while bundling, so the output has no aliases left.

Pick one. Don't let Claude Code stack two of them.

## Step 6: Teach TypeScript runners

`tsx` reads `paths` from tsconfig on its own. `ts-node` needs the `tsconfig-paths` package registered, for example `ts-node -r tsconfig-paths/register src/server.ts`. If you're starting fresh, `tsx` is the simpler choice for scripts.

## Step 7: Check every tool in one go

Add a single command that exercises each resolver, and have Claude Code run it after any change to imports or config:

```json
{
  "scripts": {
    "check:imports": "tsc --noEmit && vitest run && npm run build && node dist/server.js --help"
  }
}
```

Adjust it to your project: the point is that type checking, tests, the build and actually running the output all happen, because each one resolves modules differently. Passing `tsc --noEmit` alone proves only that the types line up.

## Step 8: Write the rule into CLAUDE.md

Without a rule, the next session may "fix" a resolution error by converting imports back to relative paths, or invent a second alias. Put the decision where Claude Code reads it at the start of every session:

```
## Imports
- Use "@/..." for anything under src/. No other aliases.
- The alias is defined in tsconfig.json (paths), vite.config.ts (via
  vite-tsconfig-paths) and jest.config.js (moduleNameMapper).
  Change all three together, or none.
- If a module can't be found, run `npm run check:imports` and report which
  tool failed. Do not rewrite imports to relative paths.
```

## A short checklist

- `paths` affects type checking only; each other tool needs to be told.
- Read which tool failed before changing anything.
- One alias, defined once in tsconfig, mirrored or read by each tool.
- Vite: `resolve.alias` or `vite-tsconfig-paths`. Jest: `moduleNameMapper`.
- Node output: subpath imports, `tsc-alias`, or a bundler; pick one.
- One script that type-checks, tests, builds and runs the output.
- Write the rule into CLAUDE.md.

If you're newer to the tool, it helps to see the whole workflow, from the first prompt to reviewing changes. This walkthrough shows [how to use Claude Code, starting with the basics](https://www.ninjabuilder.app/blog/what-is-claude-code).
