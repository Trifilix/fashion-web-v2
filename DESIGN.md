# DESIGN.md — Design System

Direction: **modern, minimal, editorial.** The clothes are the colour. The interface stays quiet: warm off-white paper, near-black ink, generous whitespace, thin hairlines, and one restrained accent for sale prices.

Tokens are defined once in `src/app/globals.css` (`@theme`) and used through Tailwind utilities. Do not use raw hex values in components.

## 1. Colour tokens

| Token | Hex | Tailwind | Use |
|---|---|---|---|
| `surface` | `#FAF9F6` | `bg-surface` | Page background |
| `surface-alt` | `#F1EFEA` | `bg-surface-alt` | Image placeholders, section bands |
| `ink` | `#141414` | `text-ink`, `bg-ink` | Body text, headings, primary buttons |
| `muted` | `#5F5D58` | `text-muted` | Secondary text, captions (6.4:1 on surface) |
| `line` | `#E3E0D9` | `border-line` | Hairlines, card borders, dividers |
| `accent` | `#9A3412` | `text-accent` | Sale price, sale badge (6.6:1 on surface) |
| `on-ink` | `#FAF9F6` | `text-on-ink` | Text on `ink` backgrounds |

Rules:
- Text contrast is at least 4.5:1. `muted` is the lightest allowed colour for text on `surface`.
- Never put text directly on a photo. Use a scrim (`from-ink/70`) or place text beside the image.
- The accent appears only for sale information. It is not a decoration colour.

## 2. Typography

Thai first. Thai script needs taller line height and must never be letter-spaced.

| Role | Family | Weight | Size (mobile / desktop) | Line height |
|---|---|---|---|---|
| Display (hero) | IBM Plex Sans Thai | 500 | 36 / 64 px | 1.2 |
| H1 | IBM Plex Sans Thai | 500 | 30 / 44 px | 1.25 |
| H2 | IBM Plex Sans Thai | 500 | 22 / 28 px | 1.35 |
| Body | IBM Plex Sans Thai | 400 | 16 px | 1.7 |
| Small / caption | IBM Plex Sans Thai | 400 | 14 px | 1.6 |
| Eyebrow (Latin only) | IBM Plex Sans Thai | 500 | 12 px, uppercase, `tracking-[0.2em]` | 1.4 |
| Price | IBM Plex Sans Thai | 500 | 15 px, `tabular-nums` | 1.4 |
| Brand wordmark | IBM Plex Serif | 500 | 20 px, `tracking-[0.08em]` | 1 |

- Loaded with `next/font/google`, subsets `thai` + `latin`, `display: swap`.
- CSS variables: `--font-sans` (Plex Sans Thai) and `--font-serif` (Plex Serif).
- Apply letter spacing and uppercase only to Latin text (eyebrows, wordmark). Never to Thai.
- Max reading width for paragraphs: `max-w-prose` (about 65 characters).

## 3. Spacing and layout

- Base unit 4 px (Tailwind default scale).
- Container: `max-w-7xl mx-auto px-5 md:px-8`.
- Section vertical rhythm: `py-16 md:py-24`.
- Grid gaps: products `gap-x-4 gap-y-10 md:gap-x-6 md:gap-y-14`. Collections `gap-6 md:gap-8`.
- Product grid: 2 columns on mobile, 3 at `md`, 4 at `lg`.
- Image ratios: product `4/5`, collection card `3/4`, collection header `16/9` (mobile `4/3`), hero full width at `85svh`.
- Radius: `0` for images and cards (editorial look). `rounded-full` only for icon buttons and filter chips.

## 4. Components

**Header** — sticky, `bg-surface/90` with backdrop blur, bottom hairline. Wordmark left. Nav (หน้าแรก, คอลเลกชัน) and the Shopee icon button right. Height 64 px.

**Footer** — `border-t border-line`, three link groups (Shopee, Instagram, LINE), copyright in `text-muted text-sm`.

**Button**
- Primary: `bg-ink text-on-ink`, height 44 px, `px-6`, uppercase is not used for Thai labels. Hover: `bg-ink/85`.
- Secondary: `border border-ink text-ink`, hover inverts to primary.
- Minimum touch target 44 × 44 px.

**Collection card** — image `3/4`, name below (H2 size scaled down to 18 px), product count in `text-muted`. Hover: image scales to 1.03 over 700 ms.

**Product card** — image `4/5` on `surface-alt`. On hover the second image fades in (opacity, 500 ms). Below the image: name (2 lines max), price, and a full-width secondary button "ซื้อบน Shopee". The whole card is one link to Shopee. Sale: accent price plus struck-through `compareAtPrice` in `text-muted`. Sold out: image at 60% opacity, "สินค้าหมด" badge, no link.

**Badge** — `text-xs px-2 py-1 bg-surface text-ink` on the image's top-left corner. Sale badge uses `text-accent`.

**Filter chips** — `rounded-full border border-line px-4 h-9 text-sm`. Active: `bg-ink text-on-ink border-ink`. Uses `aria-pressed`.

**Focus ring** — `outline-2 outline-offset-2 outline-ink` on every interactive element (`:focus-visible`).

## 5. Motion

- Durations: 150 ms (colour/hover), 500 ms (image swap), 700 ms (image zoom).
- Easing: `ease-out` for entering, `ease-in-out` for image swap.
- Only animate `opacity` and `transform`.
- Respect `prefers-reduced-motion`: disable zoom and fades (handled globally in `globals.css`).

## 6. Imagery

- Product photos: plain, light, consistent backgrounds; garment centred; portrait 4:5.
- Hero and collection covers: lookbook or model shots, natural light.
- Every image needs descriptive Thai `alt` text (for example "เสื้อเชิ้ตลินินสีครีม แขนยาว").

## 7. Don'ts

- Don't add gradients, drop shadows, glassmorphism or rounded image corners.
- Don't use more than one accent colour, or use the accent for anything except sale info.
- Don't letter-space or uppercase Thai text.
- Don't place text over photos without a scrim.
- Don't add carousels or auto-playing motion on the home page. They hurt LCP and attention.
- Don't use emoji as icons. Use the inline SVG icons in `src/components/icons.tsx`.
- Don't introduce a second sans-serif family.
