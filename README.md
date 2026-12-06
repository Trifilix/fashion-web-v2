# Plain Thread — Clothing Showcase

Showcase website for a single clothing brand. Collections link straight to Shopee. Built with Next.js (App Router), TypeScript and Tailwind CSS. See `../SPEC.md`, `AGENTS.md` and `DESIGN.md`.

## Quick start

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000.

## Edit content

- Collections: `src/data/collections.ts`
- Products: `src/data/products.ts` (the `shopeeUrl` values are mock links — replace them)
- Brand name and social links: `src/lib/site.ts`
- UI text: `src/i18n/th.ts`
- Images: `public/images/`. The current images are generated placeholders. Replace them with real photos using the same file names. Run `npm run placeholders` to create placeholders for any new image paths.

## Scripts

`dev`, `build`, `start`, `lint`, `typecheck`, `placeholders`.

## Deploy

Import the repo into Vercel. Set `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_SHOPEE_STORE_URL` and optionally `NEXT_PUBLIC_GA_ID`. Production deploys from `main`; every PR gets a preview deploy.
