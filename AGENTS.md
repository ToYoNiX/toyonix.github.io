# AGENTS.md

Read this before changing anything. It explains what this repo is, the platform rules it must
follow, and (at the bottom) what this particular app does.

## What this repo is

One app in the **toyonix** platform: a family of static sites that look and behave as one.

- It is deployed to GitHub Pages at `https://toyonix.github.io/<repo-name>/`. **The repo name
  is the URL and the app id.** Renaming the repo changes the URL and breaks links.
  (`toyonix.github.io` itself is the root site at `/`.)
- It is a **Next.js App Router site, statically exported**. There is no server.
- The look, the shared header/nav/footer, the theme, storage, and all lint/format/TS configs
  come from the npm package **`@toyonix/web-kit`**. The deploy and CI steps come from
  reusable workflows in the `ToYoNiX/web-kit` repo.
- It was created from the `web-starter` template. Template files were copied once and are
  never synced, which is why almost everything lives in the kit instead.

## Hard constraints (static export on GitHub Pages)

Not available: API routes / route handlers with request-time logic, server actions,
middleware/proxy, ISR, `cookies()` / `headers()`, `rewrites` / `redirects` / `headers` in
next.config, dynamic routes without `generateStaticParams`, next/image optimization.

Anything dynamic happens in the browser, against an external service if needed.

## Where code belongs

- **Shared look and behavior go in the kit, not here.** Never copy or fork kit components or
  styles into this repo. If something reusable is missing, it should be added to
  `@toyonix/web-kit` (a PR to `ToYoNiX/web-kit`), then used here.
- App-specific pages, components, and logic live in this repo.

## Using the kit

- **Layout:** `app/layout.tsx` wraps every page in `<AppShell>` and puts `<ThemeScript>` in
  `<head>`. Keep both. Pass app-local links through `AppShell`'s `nav` prop.
- **Components:** import from `@toyonix/web-kit/react` (`Button`, `Card`, `CardGrid`,
  `Display`, `Prose`, `Field`, `Input`, `Dialog`, `Tabs`, …). Only import from the
  documented entry points; deep imports into the kit are lint errors.
- **Colors and fonts:** use the kit's tokens only, via Tailwind (`bg-surface`, `text-text-muted`,
  `text-accent-text`, `border-border`, `font-serif`, `font-mono`) or CSS variables
  (`var(--tx-accent)`). Tailwind's default palette is removed on purpose; don't hard-code
  colors.
- **Links:** in-app links use `next/link` (basePath is handled). Links to other toyonix
  apps use `<AppLink app="gen">` or `appHref("gen")`, never `next/link`. Raw in-app URLs
  (`fetch`, `<a href>`, assets in `public/`) go through `withBasePath()`.
- **Storage:** all toyonix apps share one origin. Use `storage` from
  `@toyonix/web-kit/storage` (`storage.app`, `storage.session`); IndexedDB names via
  `dbName()`; cookies with `Path=cookiePath()`. Direct `localStorage`, `sessionStorage`,
  `indexedDB`, and `document.cookie` are lint errors. Never store secrets in the browser.
- **Site identity:** title and description live in the `"toyonix"` field of `package.json`
  (read by `site.ts` and by the root site's nav). `status` is `live`, `beta`, or `archived`.

## Commands

```sh
nix develop   # dev shell: Node 24, npm, gh
npm ci
npm run dev          # http://localhost:3000/<repo-name>/
npm run check        # format, lint, typecheck, build: what CI runs
npm run preview      # serve the static export from ./out
npm run kit:update   # pull the newest compatible @toyonix/web-kit
```

The toolchain comes from `flake.nix`. To run one command without entering the shell, use
`nix develop -c <command>`, e.g. `nix develop -c npm run check`.

## Dependencies and deploys

- `package-lock.json` is committed, so everything is reproducible, except `@toyonix/web-kit`,
  which CI and deploys float to the newest version in range (`npm update @toyonix/web-kit`).
  A kit release redeploys every site.
- Pushing to `main` deploys. PRs run CI (format, lint, typecheck, build).
- A failed deploy leaves the previous version live.

## Do not modify

- `.github/workflows/deploy.yml` (its file name is how the kit redeploys this site) and
  `ci.yml`, beyond what the kit's docs say.
- The `withWebKit()` call in `next.config.ts`: never set `output`, `basePath`, or
  `trailingSlash` yourself.
- `eslint.config.mjs`, `prettier.config.mjs`, and the `extends` in `tsconfig.json`. To change
  a rule for every site, change the kit. Disable a rule locally only with a comment
  explaining why.

---

## This app: the root site

This repo is **`toyonix.github.io`, the root site** served at `/`. It's the landing page and
portfolio, and it **publishes `/registry.json`**, the list of apps that drives the shared nav
in every toyonix app.

- **Purpose:** landing page + portfolio for Assem Mohamed, and the front door to every app.
- **Content:** all landing copy is in `content.ts`; `app/page.tsx` is layout only.
- **Latest notes:** `components/LatestNotes.tsx` reads `/notes/feed.json` (JSON Feed, published
  by the notes app) **in the browser**, starting from a snapshot taken at build time
  (`lib/notes-feed.ts`). Publishing a note never requires redeploying root. The section hides
  itself when there are no notes. Pages caches files up to ~10 minutes, so new notes can take
  that long to appear.
- **Registry:** `lib/registry.ts` builds it at build time with `buildRegistry()` from
  `@toyonix/web-kit/registry/build`: public repos owned by `ToYoNiX` with the `toyonix-site`
  topic, using each repo's `"toyonix"` package.json field. `app/registry.json/route.ts`
  writes it to `out/registry.json`. The layout's shared nav uses the same
  data; the landing page has no app list. A repo with an invalid or reserved slug fails the build on purpose.
- **Local builds:** without a token the GitHub API is rate-limited; use
  `GITHUB_TOKEN=$(gh auth token) npm run build`. Offline, dev falls back to an empty registry.

Root-only rules:

- Root owns `/` and only the paths in the kit's `RESERVED_SLUGS`. Never add a top-level page
  here whose path could be an app's repo name; add it to `RESERVED_SLUGS` in the kit first.
- Never register a service worker (it would control every app on the origin), and never set
  cookies at `Path=/` outside the kit.
- Root redeploys update every app's nav at runtime (they fetch `/registry.json`), so a new app
  repo appears everywhere once root is redeployed (web-kit's `sync-sites` does this first).
- `deploy.yml` and the Pages source ("GitHub Actions") must stay as they are. The old Hugo site
  is preserved on the `gh-pages` branch as a rollback.
