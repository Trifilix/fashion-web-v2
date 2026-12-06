<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

# AGENTS.md — Clothing Showcase Website

Instructions for AI coding agents working in this repository. Read this file and `DESIGN.md` before changing code. The product spec lives in `../SPEC.md`.

## What this project is

A showcase site for one clothing brand. It presents collections and sends customers to **Shopee** to buy.

- There is **no** cart, checkout, payment, stock sync, CMS, admin panel or login. Do not add them.
- Every purchase CTA is an outbound link to Shopee.
- UI language is Thai only (v1). All UI strings live in `src/i18n/`.

## Stack

| Area | Choice |
|---|---|
| Framework | Next.js 16 (App Router, `cacheComponents: true`) |
| Language | TypeScript (strict) |
| Styling | Tailwind CSS v4 (tokens in `src/app/globals.css` `@theme`) |
| Fonts | `next/font/google`: IBM Plex Sans Thai + IBM Plex Serif |
| Images | `next/image` (AVIF + WebP) |
| Analytics | `@vercel/analytics` + optional GA4 (`shopee_click` event) |
| Hosting | Vercel (production from `main`, preview per PR) |

## Commands

```bash
npm install            # install dependencies
npm run dev            # dev server at http://localhost:3000
npm run build          # production build (must pass before you finish)
npm run start          # serve the production build
npm run lint           # ESLint
npm run typecheck      # tsc --noEmit
npm run placeholders   # generate missing placeholder images in public/images
```

## Environment variables

Copy `.env.example` to `.env.local`.

| Name | Required | Purpose |
|---|---|---|
| `NEXT_PUBLIC_SITE_URL` | yes (prod) | Absolute site URL for metadata, sitemap, OG |
| `NEXT_PUBLIC_SHOPEE_STORE_URL` | yes | Shopee store link in header and footer |
| `NEXT_PUBLIC_GA_ID` | no | GA4 measurement ID. GA loads only when set |

## Folder structure

```
src/
  app/
    layout.tsx                 Root layout: fonts, Header, Footer, analytics
    page.tsx                   Home
    collections/page.tsx       All collections
    collections/[slug]/page.tsx  Collection detail (SSG via generateStaticParams)
    sitemap.ts, robots.ts      SEO routes
    not-found.tsx
    globals.css                Design tokens (Tailwind @theme)
  components/                  Presentational components (server by default)
  data/
    types.ts                   Collection and Product types
    collections.ts             Collection data  <- edit to add collections
    products.ts                Product data     <- edit to add products
    index.ts                   Query helpers (getCollections, getProductsByCollection, ...)
  i18n/                        UI strings (th.ts). Add en.ts later
  lib/                         site config, Shopee URL builder, formatting, analytics
public/images/                 Static images (collections/, products/, brand/)
scripts/generate-placeholders.mjs
```

## How to add or edit products

1. Add images to `public/images/products/` (portrait 4:5, at least 1200 px tall, JPG or WebP).
2. Add an entry to `src/data/products.ts`. `collection` must match a `Collection.slug`.
3. `images[0]` is the main image. `images[1]` (optional) shows on hover.
4. Set `featured: true` to show it on the home page (keep 4–8 featured items).
5. Run `npm run build` to check that types and pages still compile.

New collection: add it to `src/data/collections.ts` with a unique `slug` and `order`. The page is generated automatically.

## Coding rules

- **Server Components by default.** Add `"use client"` only for interactivity (category filter, click tracking).
- **SSG everywhere.** Dynamic routes export `generateStaticParams`. Do not use request-time APIs (`cookies`, `headers`, `searchParams`, `new Date()` during render) in pages.
- **`params` is a Promise.** Always `const { slug } = await params`.
- **Images:** always `next/image` with real `alt` text and a correct `sizes`. Use `preload` (not the deprecated `priority`) on the home hero only.
- **Shopee links:** always build with `buildShopeeUrl()` from `src/lib/shopee.ts` (adds UTM params). Render through `ShopeeLink` so the `shopee_click` event fires. Links open with `target="_blank" rel="noopener noreferrer"`.
- **Strings:** no hard-coded Thai UI copy in components. Add keys to `src/i18n/th.ts`. Product and collection names stay in `src/data/`.
- **Styling:** use the tokens from `DESIGN.md` (`bg-surface`, `text-ink`, `text-muted`, ...). No raw hex values in components. No new colors without updating `DESIGN.md`.
- **Accessibility:** keyboard reachable, visible focus ring, contrast at least 4.5:1, one `h1` per page, `aria-pressed` on filter toggles.
- **Data access:** pages call helpers in `src/data/index.ts`, never import raw arrays directly. This keeps a later CMS swap to one file.
- Keep components small and typed. No `any`. No new dependencies without a clear reason.

## Definition of done

- [ ] `npm run lint`, `npm run typecheck` and `npm run build` pass with no errors.
- [ ] Every route in the build output is static (○ or ●).
- [ ] New UI follows `DESIGN.md` and works at 360 px, 768 px and 1280 px widths.
- [ ] Every image has meaningful `alt` text and a `sizes` value.
- [ ] Shopee links carry UTM params and fire `shopee_click`.
- [ ] No new hard-coded UI strings outside `src/i18n/`.
- [ ] Lighthouse 90 or higher in every category on mobile for changed pages.
