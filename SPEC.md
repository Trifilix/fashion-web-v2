# Clothing Showcase Website — Spec

## 1. Overview
A showcase website for a single clothing brand. It presents the brand's collections and sends customers to **Shopee** to buy.
The site has no cart, checkout, or user accounts. Every purchase CTA links out to Shopee.

**Style:** modern but minimal
**Stack:** Next.js (App Router) + TypeScript + Tailwind CSS

**Required docs (create these first, before any code):**
- `AGENTS.md`: instructions for AI coding agents (stack, commands, folder structure, coding rules, definition of done)
- `DESIGN.md`: the design system (color tokens, typography with Thai support, spacing, components, motion, and don'ts) following a modern-minimal direction

## 2. Goals / Non-goals
**Goals**
- Present the brand and its collections beautifully, with fast load times
- Every product reaches its Shopee listing in 1–2 clicks
- Products can be added or edited by changing a single data file

**Non-goals (v1)**
- No e-commerce: cart, payment, or stock sync
- No CMS or admin panel
- No login

## 3. Sitemap
```
/                         Home
/collections              All collections
/collections/[slug]       Products in a collection → Shopee links
```

## 4. Pages

### 4.1 Home (`/`)
| Section | Content |
|---|---|
| Header | Logo, nav (Home, Collections), Shopee store icon link |
| Hero | One large image, short tagline, "View Collection" CTA |
| Featured Collections | 2–3 collection cards (image + name) |
| Featured Products | Grid of 4–8 items where `featured: true` |
| Brand Story | 2–3 lines of copy + image (optional) |
| Footer | Shopee, IG, LINE, copyright |

### 4.2 Collections (`/collections`)
- Grid of collection cards sorted by `order`
- Each card shows a cover image, name, and product count

### 4.3 Collection Detail (`/collections/[slug]`)
- Header: collection name, description, cover image
- Product grid: 2 columns (mobile) / 3–4 columns (desktop)
- **Product card:** image (swaps to the second image on hover, if one exists), name, price (฿), "Buy on Shopee" button
  - Opens in a new tab: `target="_blank" rel="noopener noreferrer"`
  - Appends UTM params: `?utm_source=website&utm_medium=referral&utm_campaign={collectionSlug}`
- Optional client-side category filter (tops / bottoms / ...)

> No product detail page in v1. Cards link straight to Shopee.

## 5. Data Model
Stored as static TypeScript in `src/data/`. This keeps it type-safe and easy to move to a CMS later.

```ts
type Collection = {
  slug: string;            // "summer-2026"
  name: string;
  description?: string;
  coverImage: string;      // /images/collections/summer-2026.jpg
  order: number;
};

type Product = {
  id: string;
  name: string;
  collection: string;      // Collection.slug
  category?: string;
  price: number;           // THB
  compareAtPrice?: number; // original price, if on sale
  images: string[];        // [0] = main, [1] = hover
  shopeeUrl: string;
  featured?: boolean;
  soldOut?: boolean;
};
```

## 6. Non-functional Requirements
- **Rendering:** SSG for every page (`generateStaticParams`)
- **Performance:** Lighthouse ≥ 90 in every category; LCP < 2.5s on 4G
- **Images:** `next/image`, WebP/AVIF, correct `sizes`, `priority` on the hero only
- **Responsive:** mobile-first (most traffic will likely come from IG/LINE on phones)
- **SEO:** Metadata API, OG image per collection, `sitemap.ts`, `robots.ts`
- **A11y:** alt text on every image, contrast ≥ 4.5:1, keyboard navigable
- **Analytics:** track Shopee button clicks (GA4 or a Vercel Analytics event named `shopee_click`)
- **i18n:** Thai only in v1. Keep UI strings separate so English can be added later.

## 7. Deployment
- Vercel, deploying from `main`, with a preview deploy for each PR
- ENV: `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_SHOPEE_STORE_URL`, `NEXT_PUBLIC_GA_ID` (optional)

## 8. Milestones
1. Write `AGENTS.md` + `DESIGN.md`; set up the project, design tokens, and layout (Header/Footer)
2. Data layer + mock data
3. Home page
4. Collections + Collection detail
5. SEO, analytics, image optimization
6. QA (mobile, Lighthouse), deploy

## 9. Open Questions
- Do the brand name, logo, and brand colors already exist?
- Roughly how many collections and products are there? (Over ~100 products → consider a CMS.)
- Are lookbook or model photos available for the hero?
- Should LINE OA / IG links be included?